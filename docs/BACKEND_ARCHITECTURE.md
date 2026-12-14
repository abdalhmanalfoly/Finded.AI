# Finded.AI — Backend Architecture Guide

> **Status:** Documentation derived from the repository source on 2026-12-15 (`main` at `1444024`).  
> This document describes the actual implementation in code and SQL migrations. Where runtime/deployment state cannot be proven from the repository alone, it is marked **Unverified**.

## 1. Introduction

### Project purpose
Finded.AI is a lost-and-found web application. People can report lost or found items, browse public reports, receive explainable match suggestions, send contact requests, chat after approval, and use moderation/privacy tools. The product goal is to help owners and finders reconnect safely without exposing private contact details by default.

### Backend responsibilities
The backend is responsible for:
- User authentication and session identity (Supabase Auth).
- Persistent data storage (PostgreSQL).
- Authorization and data access control (Row Level Security + column/table grants + SQL functions).
- File storage for report photos (Supabase Storage, private bucket).
- Business workflows (report CRUD, matching, contact requests, messaging, notifications, moderation, retention, export/delete).
- Realtime delivery for notifications and chat messages (Supabase Realtime / Postgres changes).
- Optional AI matching pipelines (Edge Functions + DB jobs/embeddings).

### Technology overview
| Layer | Technology (actual) |
|---|---|
| Frontend | React 18, Vite 5, React Router 6, Tailwind CSS 3 (`frontend/`) |
| Backend platform | Supabase (no custom Express/Node backend server in this repo) |
| Database | PostgreSQL with `pg_trgm` and `pgvector` extensions (`supabase/migrations/`) |
| Auth | Supabase Auth (email/password, JWT) |
| Data access | `@supabase/supabase-js` from browser (`frontend/src/lib/supabase.js`) |
| Storage | Supabase Storage bucket `item-images` (private after migration 008) |
| Realtime | Supabase Realtime `postgres_changes` subscriptions |
| Server-side compute | SQL functions/triggers + Supabase Edge Functions (Deno) |
| AI provider (Nemotron path) | OpenRouter embeddings endpoint, model `nvidia/nemotron-3.5-embed-8b:free` |

### High-level architecture
The browser runs a React SPA. It uses the Supabase public/anon key and the signed-in user's JWT. The database enforces authorization; the browser does not hold a service-role key. There is no repository-managed custom API server between the frontend and Supabase.

## 2. Architecture Overview

### Actual architecture
- **React frontend** (`frontend/src/*`): renders pages, validates forms, calls the service layer.
- **Service boundary** (`frontend/src/services/itemsService.js`, `frontend/src/services/sampleService.js`): selects Supabase implementation when `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are configured; otherwise uses local sample data (`isConfigured` in `frontend/src/lib/supabase.js`).
- **Supabase client** (`frontend/src/lib/supabase.js`): creates one browser client with anon key only.
- **Supabase Auth**: handles sign up/in/out, password reset, session JWT. Frontend listens with `onAuthStateChange` (`frontend/src/context/AuthContext.jsx`).
- **PostgreSQL**: stores domain data, runs matching/guards, exposes RPCs.
- **RLS + grants**: primary authorization boundary.
- **Storage**: private report photos; access via signed URLs.
- **Realtime**: notifications/messages table changes.
- **Database functions/triggers**: profile creation, rate/abuse limits, matching, contact workflow, admin actions, AI job queue.
- **Edge Functions**: `embed-image` (optional image-vector path) and `nemotron-match` (Nemotron document embedding + retrieval path).

### Important clarification
**This project does not contain a custom Express/Node backend server.** The backend platform is Supabase. Node is used for frontend tooling/tests and small helper scripts; Deno is used for Edge Functions.

```mermaid
flowchart LR
  U[User browser] --> FE[React SPA<br/>Vite + React Router]
  FE -->|anon key + user JWT| SB[(Supabase)]
  subgraph SB[Supabase project]
    AUTH[Auth]
    PG[(PostgreSQL<br/>tables, RLS, grants, RPCs, triggers)]
    ST[Storage<br/>item-images private bucket]
    RT[Realtime<br/>postgres_changes]
    EF1[Edge Function<br/>nemotron-match]
    EF2[Edge Function<br/>embed-image]
  end
  FE --> AUTH
  FE -->|PostgREST / RPC| PG
  FE -->|upload / signed URLs| ST
  FE -->|subscribe notifications/messages| RT
  FE -->|functions.invoke| EF1
  FE -->|functions.invoke| EF2
  EF1 -->|service role| PG
  EF1 -->|service role| ST
  EF1 -->|HTTPS embeddings API| OR[OpenRouter / Nemotron]
  EF2 -->|service role| PG
  EF2 -->|service role| ST
  EF2 -->|HTTPS EMBEDDING_URL| EMB[Configured image-embedding provider]
```

## 3. Database Architecture

Migrations live in `supabase/migrations/001`-`014`. The schema below reflects those migrations.

### Core tables

| Table | Purpose | Important columns | Relationships / notes |
|---|---|---|---|
| `profiles` | Public-ish account profile linked to auth user | `id` (PK, FK `auth.users`), `display_name`, `avatar_url`, `city`, `role`, `is_suspended`, timestamps | Created by `handle_new_user` trigger on `auth.users`. `role`/`is_suspended` protected by trigger; direct client update limited by grants/RLS. |
| `items` | Lost/found reports | `id`, `user_id`, `type` (`lost/found`), `name`, `category`, `description`, `location_text`, `city`, `latitude/longitude` (007), `event_date/time`, `color`, `brand`, `additional_details`, `status`, `is_hidden`, timestamps | Owner FK to `profiles`. Central entity for images, matches, flags, contact requests. |
| `item_images` | Photo metadata for a report | `id`, `item_id`, `storage_path`, `position`, `created_at` | FK to `items` cascade. Max 3 enforced by trigger. Storage object path stored here. |
| `matches` | Candidate match between one lost and one found item | `id`, `lost_item_id`, `found_item_id`, `score`, `reasons` jsonb, `status` (`suggested/contacted/confirmed`), `dismissed_by` uuid[], `engine` (`rule/ai`), `ai_*`, timestamps | Unique pair (`lost_item_id`,`found_item_id`). AI columns added in 011; reason text rebranded in 014. |
| `contact_requests` | Request to contact item owner | `id`, `match_id`, `item_id`, `requester_id`, `recipient_id`, `message`, `status`, timestamps | Created by RPC `create_contact_request`. Participants only via RLS. |
| `messages` | Chat messages inside accepted request | `id`, `request_id`, `sender_id`, `body`, `created_at` | RLS allows participants; insert allowed only for accepted request participant and not suspended. |
| `notifications` | In-app notifications | `id`, `user_id`, `type`, `title`, `body`, `related_match_id`, `related_request_id`, `is_read`, `created_at` | User can select/update/delete own rows. Realtime published (007). |
| `flags` | User reports/moderation flags | `id`, `reporter_id`, `item_id`, `reported_user_id`, `reason`, `details`, `status`, `resolved_by`, `resolution_note`, timestamps | Insert by authenticated users; admin resolves via RPC. `reported_user_id` filled by trigger (009). |
| `admin_actions` | Audit log for admin/moderation actions | `id`, `admin_id`, `action`, `target_type`, `target_id`, `note`, `created_at` | Inserted by admin/security-definer functions. Select by admins only. |

### AI / embedding tables

| Table | Purpose | Important columns | Notes |
|---|---|---|---|
| `image_embeddings` (007) | Legacy/optional image-only vectors for photo similarity | `image_id` PK/FK `item_images`, `item_id`, `embedding real[]`, `model`, `created_at` | No anon/authenticated grants; service-role stores via `store_image_embedding`. |
| `embedding_attempts` (009) | Rate-limit/attempt tracking for image embedding function | `image_id` PK, `item_id`, `user_id`, `attempts`, `last_attempt` | Service-role-only `claim_embedding_attempt`. |
| `item_embeddings` (011) | Nemotron passage document embeddings | `id`, `item_id`, `image_id` nullable, `embedding_type` (`text/image/multimodal`), `input_mode` (`passage` only), `embedding vector(4096)`, `model_name`, `model_version`, `dimensions`, `content_hash`, `processing_status` | No anon/authenticated grants. Unique content key prevents redundant inserts. No HNSW/IVFFlat index (see AI section). |
| `ai_processing_jobs` (011) | Queue/state for Nemotron processing per item | `item_id` PK, `status` (`queued/processing/done/failed`), `attempts`, `last_error`, timestamps | Enqueued by item/item_image triggers. Claimed/finished by service-role RPCs. |

### Views
- **`public_items`**: safe public projection of active/matched, non-hidden items. Exposes cover path and rounded `approx_lat/approx_lng` (007) instead of exact coordinates. Granted to anon/authenticated.
- **`contact_profiles`** (009): minimal profile view (`id`, `display_name`) visible to self or contact-request counterpart; granted to authenticated.

### Relationship diagram

```mermaid
erDiagram
  auth_users ||--|| profiles : "id"
  profiles ||--o{ items : "user_id"
  items ||--o{ item_images : "item_id"
  items ||--o{ matches : "lost_item_id"
  items ||--o{ matches : "found_item_id"
  items ||--o{ contact_requests : "item_id"
  matches ||--o{ contact_requests : "match_id"
  profiles ||--o{ contact_requests : "requester_id"
  profiles ||--o{ contact_requests : "recipient_id"
  contact_requests ||--o{ messages : "request_id"
  profiles ||--o{ messages : "sender_id"
  profiles ||--o{ notifications : "user_id"
  matches ||--o{ notifications : "related_match_id"
  contact_requests ||--o{ notifications : "related_request_id"
  profiles ||--o{ flags : "reporter_id"
  items ||--o{ flags : "item_id"
  profiles ||--o{ admin_actions : "admin_id"
  item_images ||--o| image_embeddings : "image_id"
  item_images ||--o| embedding_attempts : "image_id"
  items ||--o{ item_embeddings : "item_id"
  item_images ||--o{ item_embeddings : "image_id"
  items ||--o| ai_processing_jobs : "item_id"
```

## 4. Authentication and Authorization

### Supabase Auth
- Frontend uses `supabase.auth.signUp/signInWithPassword/signOut/resetPasswordForEmail/updateUser/getSession/getUser/onAuthStateChange` (`frontend/src/context/AuthContext.jsx`).
- Session JWT is sent automatically by supabase-js to PostgREST/Storage/Functions when present.
- Profile row is loaded from `profiles` by authenticated user id; admin/suspension state comes from profile.

### Identity and JWT
- `auth.uid()` is the canonical user identity in SQL policies/functions.
- Frontend also checks session/user before protected operations (`getMyItems/getItem/uploadImages/createItem` use `me()` / session checks).

### RLS policies (actual)
- **profiles**: select own row or admin (009 removed broad contact-counterpart row access; `contact_profiles` view used instead). Update own/admin; protected trigger prevents role/suspension escalation.
- **items**: owner/admin can select full rows; public reads go through `public_items` view. Insert requires `user_id = auth.uid()` and not suspended. Update/delete constrained to owner (and not suspended for update).
- **item_images**: public select only when item is public (`item_is_public`); owner/admin select own rows; insert/delete require owner and not suspended.
- **matches**: select only by owners of either side; no direct client insert/update policy (managed by functions).
- **contact_requests/messages/notifications/flags/admin_actions**: participant/owner/admin scoped as defined in migrations 002/003.
- **Storage objects**: read allowed for own folder or when object is referenced by a visible `item_images` row (008); insert/update/delete limited to own folder; insert also requires not suspended (009).

### Grants and privilege hardening
- 002 revokes broad privileges then grants least-privilege column/table access.
- 005 revokes direct `is_suspended` update from authenticated (must use audited admin RPC).
- 006/009 add audited RPCs for admin list/close-stale/export/delete.
- 010 restores minimal `INSERT` columns for `items` and `item_images` after hardening regressions; keeps RLS checks.
- 013 grants service_role only `SELECT` on `items`, `item_images`, `item_embeddings` needed by Nemotron function.

### Browser vs backend boundaries
- Browser has only anon key (`VITE_SUPABASE_ANON_KEY`).
- Service-role key is never in frontend code. `.env.example` contains only public vars.
- Edge Functions use `SUPABASE_SERVICE_ROLE_KEY` server-side for controlled RPC/storage operations.
- Security-definer functions set `search_path` and include explicit auth/role checks.

## 5. Storage Architecture

### Bucket
- Bucket: `item-images`.
- Created in 002 as public with MIME/size limits; **made private in 008** (`update storage.buckets set public = false`).
- Allowed MIME types by bucket policy: jpeg/png/webp (DB). Frontend upload allows jpeg/png/webp and <=5MB. Nemotron multimodal check accepts PNG/JPEG only.

### Upload flow (actual)
1. Frontend validates files (type/count/size) before submit (`frontend/src/lib/validation.js`, `frontend/src/pages/ReportForm.jsx`).
2. `createItem` inserts item row first (owner from verified session), then calls `uploadImages` (`frontend/src/services/supabaseService.js`).
3. `uploadImages` gets verified user via `me()`, uploads to path `${uid}/${randomUUID()}.${ext}` in `item-images`, inserts `item_images` row.
4. On upload/insert failure it removes uploaded objects/rows (best-effort rollback) and throws friendly error.
5. After successful image insert it fire-and-forgets `embedItemImages` (`embed-image`) and `requestAiMatching` (`nemotron-match`).

### Private storage and signed URLs
- `mapItems/getItem` resolve image paths through signed URLs using `createSignedUrlCache` (`frontend/src/lib/signedUrls.js`).
- Storage signs URLs only when caller can select the object per policy (008). Hidden/closed/deleted-report photos become inaccessible except owner/admin where policy allows.
- `item_images.storage_path` is indexed (008) for policy lookup.



## 6. Main Backend Workflows

### 6.1 User registration
- **Frontend entry:** `Register.jsx` -> `AuthContext.signUp`.
- **Backend operation:** `supabase.auth.signUp` with `display_name` metadata and email redirect.
- **DB side effects:** `on_auth_user_created` trigger (`001`) inserts `profiles` row.
- **Authz:** Supabase Auth; profile row owned by auth user.
- **Errors:** friendly auth error mapping; single-flight guard prevents duplicate submit.

### 6.2 Authentication
- **Frontend:** `Login.jsx` / `AuthContext.signIn`, `getSession`, `onAuthStateChange`.
- **Backend:** Supabase Auth password/session endpoints.
- **DB:** profile fetch by `id = auth.uid()`.
- **Errors:** invalid credentials/rate limit/network mapped; session restore errors surfaced.

### 6.3 Profile creation / update
- **Creation:** DB trigger `handle_new_user` on `auth.users` insert.
- **Update:** `Profile.jsx` -> `updateProfile` -> `profiles.update` (`display_name`, `city`).
- **Authz:** RLS own-row update + column grants (no role/is_suspended).
- **Privacy tools:** `export_my_data` RPC and `delete_my_account` RPC.

### 6.4 Creating lost/found items
- **Frontend:** `ReportForm.jsx` validates (`validateReport`), submits to `createItem`.
- **Backend:** `items.insert` then optional image uploads.
- **DB:** `items` RLS/grants/triggers (`items_protect_insert` checks daily limit, forces safe defaults). Matching and AI enqueue triggers run after insert.
- **Errors:** permission-specific messages for 42501; rollback on photo failure deletes item.

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser (ReportForm)
  participant S as Supabase Auth
  participant DB as Postgres (items/item_images)
  participant ST as Storage item-images
  participant EF as Edge Function nemotron-match

  B->>S: getSession/getUser (me)
  B->>DB: insert items (owner=user_id, report fields)
  DB-->>DB: RLS + grants + items_protect_insert + triggers
  DB-->>B: item id
  alt files selected
    B->>ST: upload ${uid}/${uuid}.ext
    B->>DB: insert item_images
    DB-->>DB: item_images_limit + RLS
  end
  B->>EF: functions.invoke('nemotron-match',{itemId}) (fire-and-forget)
  B-->>B: navigate to item page
```

### 6.5 Uploading item images
- **Frontend:** `uploadImages` / `ImageUploader`.
- **Backend:** Storage upload + `item_images` insert.
- **Authz:** storage policy own-folder + not suspended; item_images insert requires item owned by auth.uid() and not suspended.
- **Errors:** storage status-aware mapping (401/403/404); cleanup on partial failure.

### 6.6 Finding matching items
- **Rule-based:** `run_matching` trigger/function (`004`, refined `009`, guarded `011`) computes score/reasons and inserts/updates/deletes suggested matches.
- **AI path:** `nemotron-match` Edge Function computes embeddings and calls `persist_ai_matches` RPC (see section 7).
- **Frontend read:** `getMatches()` reads `matches`, resolves visible items, filters dismissed.
- **Authz:** matches selectable only by item owners.

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant DB as Postgres
  participant EF as nemotron-match
  participant OR as OpenRouter

  B->>DB: insert/update item or image
  DB-->>DB: trigger run_matching (rule engine)
  DB-->>DB: trigger enqueue_ai_processing (ai_processing_jobs queued)
  B->>EF: invoke nemotron-match(itemId)
  EF->>DB: claim_ai_job
  EF->>DB: load item/images (service role)
  EF->>OR: POST /api/v1/embeddings (passage/query)
  EF->>DB: store_item_embedding / match_items_by_embedding / persist_ai_matches
  EF->>DB: finish_ai_job(done/failed)
  B->>DB: select matches + related items
  DB-->>B: RLS-filtered match rows
```

### 6.7 Contact requests
- **Frontend:** item/match UI -> `requestContact` -> RPC `create_contact_request`.
- **DB:** validates auth, suspension, item availability, not self, message length, duplicate pending, daily limit, match ownership.
- **Side effects:** inserts contact_request and notification to recipient.
- **Response/cancel:** RPCs `respond_contact_request`, `cancel_contact_request`.

### 6.8 Messaging
- **Frontend:** `sendMessage`/`listMessages` and realtime subscription.
- **DB:** `messages` insert RLS requires accepted request participant and not suspended; trigger `notify_new_message` inserts notification; rate-limit trigger (009) caps 60/hour/sender.
- **Realtime:** client subscribes to `messages` by `request_id`.

### 6.9 Realtime notifications
- **DB publication:** migration 007 adds `notifications` and `messages` to `supabase_realtime` publication when present.
- **Frontend:** `useUnreadCount` subscribes via `subscribeNotifications`; also polls every 2 minutes as fallback.
- **Authz:** RLS still applies to realtime row delivery.

### 6.10 Reporting and moderation
- **Flags:** `createFlag` inserts into `flags`; DB guards prevent self-report, duplicate open report, and daily limit.
- **Admin actions:** `admin_stats`, `admin_set_item_hidden`, `admin_set_user_suspended`, `admin_resolve_flag`, `admin_list_actions`, `close_stale_items`.
- **Audit log:** admin RPCs insert `admin_actions`; flag resolution records note.
- **Frontend:** `Admin.jsx` uses admin service methods and `RequireAdmin` guard.


## 7. AI Matching Architecture

### Implemented components (source)
- **Nemotron Edge Function:** `supabase/functions/nemotron-match/index.ts` + helper `nemotron.mjs`.
- **Model:** `nvidia/nemotron-3.5-embed-8b:free` (`MODEL_ID`); version label `nvidia/nemotron-3.5-embed-8b-20261021`.
- **Provider:** OpenRouter embeddings endpoint `https://openrouter.ai/api/v1/embeddings`.
- **Embedding type:** asymmetric retrieval. Passage documents are embedded/stored; query embedding is computed per request and not stored.
- **Dimensions:** 4096 (`vector(4096)` in DB, validated in function).
- **Content:** `buildPassageText`/`buildQueryText` include only existing report fields (name/category/description/color/brand/additional_details/location/city). No invented attributes.
- **Multimodal documents:** text passage + up to 3 image passages (PNG/JPEG, <=5MB) downloaded from private storage by service role. Image failures do not block text retrieval.
- **Idempotency:** content hash (`model + parts`) checked via `ai_embedding_exists` before API call/store.
- **Queue:** `ai_processing_jobs` enqueued by triggers on item/item_image changes; function claims with `claim_ai_job` (max 3 attempts).
- **Retrieval:** `match_items_by_embedding` performs exact cosine-distance scan (`embedding <=> q`) over ready opposite-type, active/matched, non-hidden, different-owner documents; threshold `ai_match_threshold() = 0.45`.
- **Persistence:** `persist_ai_matches` upserts AI candidates into `matches` as `engine='ai'`, score = round(similarity*100), preserves dismissed/user-acted state for existing non-suggested rows; inserts notifications.
- **Explanations:** migration 014 stores branded reasons: `FindIt AI-powered decision (ranking score, not a probability)`, `Similarity: ...`, `Model: findit.ai & Nemotron (NVIDIA)`.

### Why exact scan (no HNSW/IVFFlat)
Migration 011 states: pgvector HNSW/IVFFlat index limit for `vector` is 2000 dimensions, but this model uses 4096 dimensions. Therefore retrieval uses an exact scan (`ORDER BY min(distance)` over candidate rows). This is a confirmed implementation choice in SQL comments/code.

### Legacy/optional image-embedding path
- `supabase/functions/embed-image` + `image_embeddings`/`embedding_attempts`/`store_image_embedding` implement an older optional image-similarity mechanism.
- Frontend still calls `embed-image` after image upload (fire-and-forget). `getItem` also has retry logic for unembedded images.
- This path is separate from Nemotron `item_embeddings`. Deployment/configuration is **Unverified** from repo alone; README states source-complete but needs deployment/config.

### Status / certainty
| Item | Status |
|---|---|
| Nemotron function and SQL objects in source | Implemented (code/migrations present) |
| Migrations 011-014 applied to project `gtbvqmuuyidmdhgmwsjv` | Confirmed by prior project records in `docs/NEMOTRON_INTEGRATION.md` (not re-verified by this run) |
| `nemotron-match` deployed and secrets present | Confirmed by prior records in `docs/NEMOTRON_INTEGRATION.md`; runtime not re-queried in this task |
| `embed-image` deployed/configured | Unverified |
| OpenRouter key rotation after prior chat exposure | Blocked / user action required (per prior handoff) |

## 8. Database Migrations

Migrations are SQL files applied in filename order (001-014). `supabase/run_local_tests.sh` and CI apply 001-014 to a throwaway Postgres.

- **001 schema:** core tables, constraints, indexes, updated_at, profile-protection and item/image guard triggers, `handle_new_user`.
- **002 security:** RLS enablement/policies, public_items view, grants, storage bucket/policies.
- **003 functions:** contact request/message/notification/moderation RPCs and admin actions.
- **004 matching:** rule-based explainable matching (`compute_match`, `run_matching`, triggers).
- **005 hardening:** revokes direct `is_suspended` updates.
- **006 hardening:** admin audit/list, stale-item close, flag/message abuse guards.
- **007 features:** Arabic-aware normalization, map coords, public_items rounded coords, image_embeddings table/cosine/image_similarity/store_image_embedding, photo-aware matching, realtime publication.
- **008 private images:** makes bucket private, signed-URL-compatible storage SELECT policy.
- **009 scale/privacy:** candidate-limited matching, contact_profiles privacy view, export/delete account, flag reported_user trigger, embedding attempt rate limits, suspended upload guard, optional pg_cron.
- **010 restore insert privilege:** fixes production 42501 by restoring least-privilege INSERT grants/policies for `items` and `item_images`.
- **011 Nemotron:** pgvector, item_embeddings, ai_processing_jobs, queue triggers, service-role RPCs, exact vector retrieval, AI match persistence, rule-engine guardrails.
- **012 origin RPC:** service-role `get_allowed_origin()` Vault fallback for CORS.
- **013 service-role reads:** restores minimal service_role SELECT on items/item_images/item_embeddings after hardening.
- **014 branding:** rebrands AI match reason text only; preserves score/status/dismissal/ai_model.

## 9. Security Architecture

- **Least privilege:** broad grants revoked; column-level grants used for sensitive inserts/updates.
- **RLS everywhere:** all domain tables have RLS; policies align with ownership/admin/participant rules.
- **Public data minimization:** `public_items` exposes safe columns and rounded coordinates; `contact_profiles` exposes only id/display_name.
- **Secrets:** only public Supabase URL/anon key in frontend env. Service-role and provider keys are server-side (Edge secrets/Vault). No provider key in `VITE_`.
- **Storage privacy:** private bucket + signed URLs + object policies tied to visible item ownership/public visibility.
- **Function authorization:** security-definer RPCs validate `auth.uid()`, admin role, ownership, and input bounds; `search_path` pinned.
- **Abuse controls:** report/message/contact/embedding rate limits; daily item limit; duplicate/pending guards.
- **Auditability:** `admin_actions` records admin operations; flags carry resolution metadata.
- **Input validation:** frontend validation (`validation.js`) and DB constraints/checks/triggers.

## 10. Source Code Map

| File | Responsibility |
|---|---|
| `frontend/src/lib/supabase.js` | Creates browser Supabase client from public env vars; exports `isConfigured`. |
| `frontend/src/context/AuthContext.jsx` | Auth/session/profile state; sign up/in/out/reset/update; profile refresh. |
| `frontend/src/services/itemsService.js` | Service boundary (real vs sample). |
| `frontend/src/services/supabaseService.js` | Main backend access layer: items/images/matches/requests/messages/notifications/admin/privacy/realtime. |
| `frontend/src/services/sampleService.js` | Local preview data service used when Supabase not configured. |
| `frontend/src/lib/signedUrls.js` | Signed-URL cache/batching for private storage images. |
| `frontend/src/lib/validation.js` | Client-side report validation rules/limits. |
| `frontend/src/pages/ReportForm.jsx` | Report create/edit UI; calls create/update/upload APIs. |
| `frontend/src/pages/ItemDetails.jsx` | Item display, contact request, flagging, owner actions. |
| `frontend/src/pages/Matches.jsx` / `Dashboard.jsx` / `Requests.jsx` / `Notifications.jsx` | User workflows over matches/requests/messages/notifications. |
| `frontend/src/pages/Admin.jsx` | Admin dashboard actions. |
| `frontend/src/hooks/useUnreadCount.js` | Realtime + polling unread notifications. |
| `supabase/migrations/001_schema.sql` | Base schema, constraints, indexes, triggers. |
| `supabase/migrations/002_security.sql` | RLS, public view, grants, storage setup. |
| `supabase/migrations/003_functions.sql` | Contact/message/notification/admin RPCs. |
| `supabase/migrations/004_matching.sql` | Rule-based matching engine. |
| `supabase/migrations/007_image_ai_arabic_maps_realtime.sql` | Arabic normalization, coords, image embeddings, realtime publication. |
| `supabase/migrations/008_private_images_signed_urls.sql` | Private bucket + signed URL storage policy. |
| `supabase/migrations/009_scale_privacy_hardening.sql` | Candidate-limited matching, privacy/export/delete/rate limits. |
| `supabase/migrations/010_restore_items_insert_privilege.sql` | Fixes missing insert grants/policies. |
| `supabase/migrations/011_nemotron_item_embeddings.sql` | Nemotron pgvector schema, queue, retrieval, AI persistence. |
| `supabase/migrations/012_nemotron_allowed_origin.sql` | Vault CORS origin RPC. |
| `supabase/migrations/013_nemotron_service_role_reads.sql` | Service-role read grants for Nemotron function. |
| `supabase/migrations/014_nemotron_match_reasons.sql` | AI reason branding update (no decision/score/status change). |
| `supabase/functions/nemotron-match/index.ts` | Nemotron Edge Function runtime flow. |
| `supabase/functions/nemotron-match/nemotron.mjs` | Nemotron payload/validation helpers. |
| `supabase/functions/embed-image/index.ts` | Optional image embedding Edge Function. |
| `supabase/tests/*` | SQL security/matching/hardening/Nemotron tests. |
| `scripts/verify-live.mjs` | Read-only live smoke checks (optional gated writes). |

## 11. Local Development and Deployment

### Required tools
- Node.js 20+ (CI uses 22), npm.
- Supabase project (or local Postgres for SQL tests).
- Optional: Supabase CLI for Edge Functions/local workflows.

### Environment variables
Frontend (`frontend/.env.local`, from `frontend/.env.example`):
```dotenv
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```
Never put service-role/provider keys in frontend env.

### Supabase setup
1. Create/configure Supabase project.
2. Apply migrations in order: `001` through `014` (SQL Editor or CLI workflow).
3. Ensure Auth redirect URLs include local/prod URLs used by frontend.
4. Create/configure private `item-images` bucket via migrations/policies (008).
5. Configure Edge Function secrets server-side as needed (`ALLOWED_ORIGIN`, `OPENROUTER_API_KEY`, embed-image vars).

### Edge Function deployment (verified commands from repo docs)
```bash
supabase functions deploy embed-image
supabase functions deploy nemotron-match
```

### Development commands
```bash
cd frontend
npm ci
npm run dev
npm test
npm run build
```

### Verification commands
```bash
node --test supabase/functions/embed-image/embedding.test.mjs
node --test supabase/functions/nemotron-match/nemotron.test.mjs
cd frontend && npm run test:e2e
bash supabase/run_local_tests.sh   # requires local Postgres/pgvector image setup
```

## 12. Troubleshooting

- **`permission denied for table items` (42501) on report submit:** ensure migration 010 applied (restores least-privilege insert grants/policies). See `docs/NEMOTRON_INTEGRATION.md`/`010` comments.
- **Photo upload fails:** check Storage bucket exists (`item-images`), policies/migrations 008-010 applied, file type/size, and user session.
- **Signed image URLs missing:** check `item_images` row exists, object path matches, and storage SELECT policy allows the caller.
- **Nemotron function 502 "Report could not be loaded":** ensure service_role SELECT grants from migration 013 are present.
- **Nemotron CORS/origin errors:** set `ALLOWED_ORIGIN` server-side (project secret or Vault RPC path via migration 012) and redeploy/check function.
- **No AI match created:** check `ai_processing_jobs` status/error, embeddings rows, threshold (`0.45`), opposite-type/cross-owner/public-status constraints.
- **Realtime not updating:** verify table publication includes notifications/messages (migration 007), client subscription, and RLS visibility.

## 13. Contribution Guide

1. Read this document and `docs/SYSTEM_ARCHITECTURE.md` / `docs/DATABASE_SCHEMA.md` first.
2. For backend changes, start from migrations + SQL functions, then service layer, then UI.
3. Preserve RLS/grant boundaries; never move authorization to frontend-only checks.
4. Keep migrations idempotent and ordered; never edit old applied migrations on live projects—add a new migration.
5. Run relevant checks before PR: frontend tests/build, Edge helper tests, SQL suites when local Postgres is available.
6. Do not commit secrets (`.env.local`, service-role keys, provider keys).
7. For AI/storage changes, document runtime/deployment status separately from source implementation.

## Confirmed vs Unverified (important)

**Confirmed from source:**
- No custom backend server; Supabase is backend platform.
- RLS/grants/triggers/functions enforce core rules.
- Private photo storage + signed URLs.
- Rule-based matching and Nemotron AI matching paths exist in code.
- Migrations 001-014 exist and are wired into CI/local SQL runner.

**Unverified from this documentation run (runtime):**
- Current deployed Edge Function versions/config in Supabase runtime (except prior recorded notes in `NEMOTRON_INTEGRATION.md`).
- Whether `embed-image` is deployed/configured in production.
- Live pg_cron schedule enablement.
- Production frontend deployment state.

## Related docs
- [SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md)
- [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md)
- [DATABASE_SETUP.md](./DATABASE_SETUP.md)
- [SECURITY.md](./SECURITY.md)
- [NEMOTRON_INTEGRATION.md](./NEMOTRON_INTEGRATION.md)
- [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)
