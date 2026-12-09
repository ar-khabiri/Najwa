# MyChat (نجوى)

<p align="center">
  <img src="./assets/Screenshot.png" alt="Project Preview" width="100%" />
</p>

<p align="center">
  An Arabic-first, real-time messaging PWA built with React 19, TypeScript, Express 5, Socket.io, and MongoDB—engineered for 3-tier transport resilience and session-based security.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/Socket.io-Realtime-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.io" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose%209-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/TanStack%20Query-Server%20State-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack Query" />
  <img src="https://img.shields.io/badge/Zustand-Client%20State-443E38?style=flat-square" alt="Zustand" />
  <img src="https://img.shields.io/badge/Vite-8%20PWA-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Vitest-Tested-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
</p>

## Live Demo

> Live deployment link placeholder — add your production URL here.

## Overview

MyChat (نجوى) is a full-stack, real-time messaging application designed from the ground up for Arabic Right-to-Left (RTL) users. It supports direct and group conversations, live typing indicators, presence tracking, monotonic read receipts, and background Web Push notifications as an installable Progressive Web App. Rather than assuming a stable WebSocket connection, the client and server are architected around transport failover, idempotent message delivery, and strict session-backed JWT authentication.

## Features

* **Session-Backed Authentication & Refresh Rotation:** Uses `argon2id` password hashing (with timing-attack equalization via a dummy hash for unknown emails), `HS256` JWTs signed with `jose`, in-memory-only access tokens, and `HttpOnly` rotating refresh cookies stored as `SHA-256` digests in MongoDB. Presenting an outdated token version triggers immediate session revocation.
* **Multi-Device Session Management:** Enforces a configurable active session cap per user (default `3`), returning `409 MAX_SESSIONS_REACHED` with active device metadata so users can revoke a specific session or all sessions inline during login, or rename and terminate sessions from `/settings/security`.
* **Ephemeral Demo Workspace & Automated Cleanup:** `POST /api/auth/demo` provisions sequentially numbered Arabic demo accounts (`حساب تجريبي +N`) pre-seeded with direct and group conversations and a 120-minute TTL. A 5-minute background sweeper and MongoDB TTL indexes cascade-delete expired users, sessions, messages, and orphaned conversations while disconnecting active sockets.
* **Direct & Group Conversations with Role Controls:** Enforces single-thread 1:1 chats via a partial unique `directKey` index with per-user hide/restore semantics (`hiddenFor`). Group chats support up to 100 participants with `admin`/`member` permissions, last-admin protection, and automatic promotion of the oldest member if the last admin leaves.
* **3-Tier Transport Resilience & Idempotent Outbox:** Sends messages over Socket.io first (8s ack timeout) and seamlessly falls back to REST `POST` with the exact same `clientId` UUID. Transient network or `5xx` failures enqueue into an in-memory FIFO outbox that flushes automatically upon reconnect or browser `online` recovery, while backend `clientId` deduplication prevents duplicate bubbles.
* **Virtualized Infinite Timeline & Monotonic Read Receipts:** Uses cursor-based pagination (`_id < cursor` with `limit + 1` lookahead) paired with `react-virtuoso` for smooth scrolling across large histories. Read receipts update `participants.$.lastReadMessageId` atomically with MongoDB `$max`, broadcast `message:read_update` in real time, and sync total unread counts to `document.title`.
* **Scoped Presence & Typing Indicators:** Tracks multi-tab socket connections per user on the server and broadcasts `user:status` (`online`/`offline`) strictly to direct-conversation counterparts. Typing events (`typing:start`/`typing:stop`) are guarded by server-side room membership with a 2s sender idle timeout and 5s receiver auto-expiry.
* **Web Push Notifications & Workbox PWA:** Implements VAPID-authenticated Web Push via `web-push` with non-blocking post-message fan-out and automatic cleanup of `404`/`410` stale endpoints. The custom Service Worker (`sw.ts`) suppresses OS notifications when an app tab is already visible and deep-links notification clicks directly to `/conversations/:id`.
* **Compressed, Magic-Byte-Validated Avatars:** Downscales user and group avatars on the client via `<canvas>` (max 256px / 2 MB, preserving animated GIFs) and verifies raw binary uploads (`express.raw`) on the server by inspecting PNG, JPEG, WebP, and GIF magic bytes rather than trusting `Content-Type` headers.

## Tech Stack

**Frontend**
* React 19, TypeScript (Strict), Vite 8, React Router 8
* Tailwind CSS v4 (logical RTL utilities), shadcn/ui (`@base-ui/react`), Lucide React, Sonner
* TanStack Query (server state & REST fallback polling), Zustand (in-memory auth, outbox, drafts, connection, presence, typing)
* Axios (single-flight refresh interceptors), Socket.io Client, `react-virtuoso`, `date-fns` (`ar` locale), Zod, `vite-plugin-pwa` (Workbox)

**Backend & Database**
* Node.js (`>=24 <25`, ESM), Express 5, TypeScript, Socket.io
* MongoDB, Mongoose 9
* `jose` (JWT), `argon2` (Argon2id), Zod v4 (request & env validation), `web-push` (VAPID)
* `pino` & `pino-http` (structured logging with header redaction), `helmet`, `cors`, `express-rate-limit`, `cookie-parser`

**Quality, Testing & API Documentation**
* Vitest, React Testing Library, MSW (Mock Service Worker), custom `FakeSocket` harness
* ESLint, Prettier (`prettier-plugin-tailwindcss`), Husky, `lint-staged`
* Automated OpenAPI 3.0.3 generation (`generate-openapi.ts` + static Redoc `docs.html`)

## Architecture

```text
+-----------------------------------------------------------------------+
|                       React 19 PWA Frontend                           |
|  UI Features (Auth, Chat, Conversations, Settings) + react-virtuoso   |
|         |                             |                     |         |
|  TanStack Query Cache        Zustand In-Memory Stores    Workbox SW   |
|  (conversations, msgs)    (auth, outbox, drafts, typing) (push/cache) |
|         |                             |                               |
|  Axios httpClient <------ Resilience Layer ------> Socket.io Client   |
|  (single-flight refresh)  (8s timeout + FIFO outbox) (WS -> polling)  |
+---------|---------------------------------------------------|---------+
          | HTTPS REST (/api/*)                               | WSS (/socket.io)
          v                                                   v
+-----------------------------------------------------------------------+
|                    Node.js / Express 5 + Socket.io                    |
|  Security (helmet, cors, rate-limit, pino-http) + JWT/Session Auth    |
|                                   |                                   |
|  Domain Modules:  auth (sessions, demo) | conversations | messages    |
|                   push (VAPID fan-out)  | users         | health      |
|                                   |                                   |
|  Socket Rooms: user:<id> (fan-out) | conversation:<id> (read/typing)  |
+-----------------|-------------------------------------------|---------+
                  |                                           |
                  v                                           v
     +-------------------------+                 +-------------------------+
     |    MongoDB (Mongoose)   |                 |   Browser Push Service  |
     | User, Session, Message, |                 |    (web-push / VAPID)   |
     | Conversation, PushSub   |                 +-------------------------+
     +-------------------------+
```

### Key Architectural & Performance Decisions

* **In-Memory Access Tokens & Single-Flight Refresh:** Access tokens are held exclusively in a non-persisted Zustand store to eliminate `localStorage` XSS exposure, while refresh tokens live in `HttpOnly`, `SameSite=Lax` cookies scoped to `/api/auth`. A dedicated interceptor-free `refreshClient` paired with a shared `refreshInFlight` promise coalesces concurrent `401` responses into a single rotation call and avoids infinite retry loops.
* **Dual-Room Socket Topology:** `message:new`, `user:status`, and conversation membership events emit to each participant's personal `user:${userId}` room so the sidebar, previews, and unread counters stay current without joining every conversation room. High-frequency, view-scoped events (`user:typing`, `message:read_update`) emit only to `conversation:${conversationId}` rooms joined via `useConversationRoom`.
* **3-Tier Connectivity Failover & Idempotent Reconciliation:** If Socket.io disconnects for more than 5 seconds (or `navigator.onLine` is false), `RealtimeProvider` activates REST fallback mode—enabling background polling (5s for active messages, 20s for conversations), hiding live typing/presence indicators, and routing sends/reads through HTTP. A `WeakMap` binds a single UUID `clientId` across `onMutate` and `mutationFn` so optimistic bubbles reconcile cleanly whether confirmed via WebSocket ack, `message:new` broadcast, or REST retry.
* **Route-Level Code Splitting & Virtualized Lists:** All primary pages (`LoginPage`, `RegisterPage`, `ChatWorkspacePage`, `SecuritySettingsPage`) are lazily loaded via `React.lazy` and `Suspense`, reducing the initial client bundle from >950 kB to <275 kB. Combining `react-virtuoso` with `_id < cursor` pagination keeps DOM node count constant and avoids MongoDB `skip()` degradation on long threads.
* **Pragmatic Trade-Offs (Presence, Outbox, and Avatars):** Online presence is tracked in an in-memory `Map<userId, Set<socketId>>` and avatars are stored as Base64 data URLs inside MongoDB documents (capped at 2 MB after client downscaling and server magic-byte verification). Both choices keep the deployment self-contained with zero external Redis or object-storage dependencies for single-instance operation, while the in-memory outbox/drafts stores prioritize simplicity over persistence across full browser reloads.
* **Automated OpenAPI Synchronization:** `backend/scripts/generate-openapi.ts` introspects the live Express 5 router stack and converts backend Zod v4 schemas via `z.toJSONSchema()` into `backend/docs/openapi.yaml`, preventing API documentation drift from runtime validation rules.

## Folder Structure

```text
.
├── backend/
│   ├── docs/
│   │   └── openapi.yaml              # Generated OpenAPI 3.0.3 specification
│   ├── scripts/
│   │   ├── check-env.ts              # Pre-build environment & secrets validator
│   │   └── generate-openapi.ts       # Express 5 + Zod v4 OpenAPI generator
│   ├── src/
│   │   ├── config/                   # Zod env schema, parsed config, JWT constants
│   │   ├── infrastructure/           # MongoDB, Socket.io server, handshake auth, presence
│   │   ├── modules/
│   │   │   ├── auth/                 # Auth routes/service/tokens + demo/ + sessions/
│   │   │   ├── conversations/        # Direct/group conversations, roles, user search
│   │   │   ├── messages/             # Cursor pagination, idempotency, push fan-out
│   │   │   ├── push/                 # VAPID subscription CRUD & web-push delivery
│   │   │   └── users/                # User Mongoose model & TTL index
│   │   ├── routes/                   # API router aggregator & /health, /ready
│   │   ├── shared/middleware/        # Avatar raw upload, error handler, rate limits, pino
│   │   ├── types/                    # Typed Socket.io event contracts
│   │   ├── app.ts                    # Express application factory
│   │   └── server.ts                 # HTTP/Socket bootstrap, demo sweeper, graceful shutdown
│   └── tests/                        # Vitest integration/unit suites (auth, chat, push, socket)
├── frontend/
│   ├── public/                       # PWA icons, screenshots, robots.txt, llms.txt
│   └── src/
│       ├── app/                      # Providers, router, route guards, session bootstrap
│       ├── components/               # Theme provider/toggle & shadcn/ui primitives
│       ├── features/
│       │   ├── auth/                 # Login, register, security settings, sessions, demo login
│       │   ├── chat/                 # ChatWorkspace, Virtuoso pane, composer, cache, unread title
│       │   ├── connection/           # RealtimeProvider, room hook, connectivity banner
│       │   ├── conversations/        # Sidebar, dialogs, group management, cache helpers
│       │   └── notifications/        # Push subscription hook, card, iOS PWA helpers
│       ├── lib/
│       │   ├── api/                  # Axios client, error normalizer, domain API services
│       │   └── socket/               # Socket singleton, handlers, resilience & outbox flush
│       ├── stores/                   # Zustand stores (auth, connection, drafts, outbox, presence, typing)
│       ├── test/                     # Vitest + RTL + MSW + FakeSocket test suites
│       ├── types/                    # Frontend TypeScript types & mirrored Zod schemas
│       ├── main.tsx                  # React entry point & Service Worker registration
│       └── sw.ts                     # Workbox precaching, push handler & notification click routing
└── docs/                             # Project map & per-feature technical specifications
```

## Roadmap

* **Horizontal Realtime Scaling:** Add a Redis Socket.io adapter and shared presence store to support multi-instance deployments, plus an initial online-status snapshot for direct counterparts on connect.
* **Persistent Outbox & Drafts:** Persist `useOutboxStore` and `useDraftStore` to IndexedDB or `localStorage` so queued offline messages and unsent drafts survive full page reloads.
* **External Media Storage:** Offload user/group avatars from MongoDB Base64 data URLs to object storage (e.g., S3/R2) and introduce media/file message attachments.
* **Session Revocation Socket Sync:** Immediately disconnect active Socket.io connections for revoked sessions on password change and wire a client listener for Service Worker `PUSH_SUBSCRIPTION_CHANGED` messages.
* **Shared Type Contracts:** Adopt generated API clients from `openapi.yaml` (or a shared workspace types package) to remove manual Zod/type mirroring between frontend and backend, and remove the unused legacy `backend/swagger.ts`.

## Environment Variables

### Backend (`backend/.env`)

| Variable | Required | Description |
| :--- | :--- | :--- |
| `MONGODB_URI` | Yes | MongoDB connection string (test databases must end with `_test`) |
| `ACCESS_TOKEN_SECRET` | Yes | HS256 signing secret for access tokens (`>= 32` bytes, distinct from refresh secret) |
| `REFRESH_TOKEN_SECRET` | Yes | HS256 signing secret for refresh tokens (`>= 32` bytes, distinct from access secret) |
| `FRONTEND_URL` | Yes | Allowed CORS origin for HTTP and Socket.io (e.g. `http://localhost:5173`) |
| `JWT_ISSUER` | Yes | Expected JWT `iss` claim (e.g. `my-chat-api`) |
| `JWT_AUDIENCE` | Yes | Expected JWT `aud` claim (e.g. `my-chat-clients`) |
| `PORT` | No | Server port (default: `3000`) |
| `NODE_ENV` | No | Runtime environment (`development`, `production`, `test`) |
| `LOG_LEVEL` | No | Pino log level (`info`, `debug`, `silent`, etc.) |
| `ACCESS_TTL` | No | Access token lifetime in seconds (default: `840` / 14 min) |
| `REFRESH_TTL_SECONDS` | No | Refresh token lifetime in seconds (default: `1209600` / 14 days) |
| `AUTH_LOGIN_RATE_LIMIT` | No | Max failed login attempts per 15-minute window |
| `AUTH_REGISTER_RATE_LIMIT` | No | Max registration/demo requests per 15-minute window |
| `AUTH_REFRESH_RATE_LIMIT` | No | Max failed refresh attempts per 15-minute window |
| `TRUST_PROXY` | No | Express `trust proxy` setting when running behind a reverse proxy |
| `VAPID_PUBLIC_KEY` | No* | VAPID public key for Web Push (*all three `VAPID_*` vars must be set together) |
| `VAPID_PRIVATE_KEY` | No* | VAPID private key for Web Push |
| `VAPID_SUBJECT` | No* | Contact `mailto:` or `https://` URI for VAPID identification |

### Frontend (`frontend/.env`)

| Variable | Required | Description |
| :--- | :--- | :--- |
| `VITE_API_URL` | No | Backend API base URL (leave empty in dev to use Vite `/api` proxy) |
| `VITE_SOCKET_URL` | No | Socket.io server URL (leave empty in dev to use Vite `/socket.io` proxy) |

## Getting Started

### Prerequisites

* **Node.js** `>= 24 < 25`
* **MongoDB** running locally or remotely

### Installation & Local Development

1. **Clone the repository and install dependencies:**

   ```bash
   git clone <your-repo-url>
   cd my-chat
   npm install
   ```

2. **Configure environment variables:**

   Create `backend/.env` (refer to `backend/.env.example` or `backend/.env.test.example`) and `frontend/.env` (refer to `frontend/.env.example`).

3. **Validate backend environment configuration:**

   ```bash
   cd backend
   npm run check:env
   ```

4. **Start the backend and frontend servers:**

   ```bash
   # Terminal 1 — Backend (http://localhost:3000)
   cd backend
   npm run dev

   # Terminal 2 — Frontend (http://localhost:5173)
   cd frontend
   npm run dev
   ```

### Useful Scripts

| Workspace | Command | Description |
| :--- | :--- | :--- |
| `backend` | `npm run dev` | Starts the Express 5 + Socket.io backend in development mode |
| `backend` | `npm run check:env` | Validates required environment variables and secret strength via Zod |
| `backend` | `npm run generate:openapi` | Regenerates `backend/docs/openapi.yaml` from Express routes and Zod schemas |
| `backend` | `npm run test -- --run` | Runs the Vitest backend unit and integration test suites sequentially |
| `frontend` | `npm run dev` | Starts the Vite 8 dev server with `/api` and `/socket.io` proxy |
| `frontend` | `npm run build` | Type-checks and builds code-split production bundles and PWA assets to `dist/` |
| `frontend` | `npm run preview` | Previews the production build locally |
| `frontend` | `npm run test -- --run` | Runs Vitest + React Testing Library + MSW test suites |
| `frontend` | `npm run lint` | Runs ESLint across the frontend codebase |
| `frontend` | `npx tsc -p tsconfig.app.json --noEmit` | Runs strict TypeScript type-checking |

## Author

**Abdelrhman Mohamed** — Full-Stack Developer

* Portfolio: [abdelrhman.online](https://abdelrhman.online)
* GitHub: [github.com/abdelrahmanmohamed-web](https://github.com/abdelrahmanmohamed-web)
* LinkedIn: [linkedin.com/in/abdelrhman-mohammad-683632337](https://www.linkedin.com/in/abdelrhman-mohammad-683632337)