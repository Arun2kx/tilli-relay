# Relay

A **curl-first API development tool** with Postman-like UX — built to replace Postman for internal team use while remaining compatible with Postman collections.

Relay treats curl as the **single source of truth**. Every API request is represented as a valid curl command. The UI exists only to construct, visualize, and edit curl. Execution always runs the curl command itself, server-side, via `child_process.execFile`.

---

## Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Framework | Next.js (App Router) | 16.x |
| UI Library | React | 19.x |
| Language | TypeScript | 6.x |
| Database | PostgreSQL | 16 (Alpine) |
| ORM | Drizzle ORM + drizzle-kit | 0.45.x |
| Session Store | Redis (via ioredis) | 7 (Alpine) |
| Styling | Tailwind CSS | 4.x |
| Code Editor | Monaco Editor | 4.x |
| Auth | bcryptjs (password hashing), custom cookie sessions | — |
| Unit Tests | Vitest | 4.x |
| E2E Tests | Playwright | 1.60.x |
| Containerization | Docker Compose | — |

---

## Features

- **Request Builder** — Method, URL, headers, params, body (JSON/text/form-data), auth (None/Basic/Bearer/API Key)
- **Curl Panel** — Monaco editor with bidirectional sync between UI fields and curl command
- **Response Viewer** — JSON tree view + raw view, headers table, execution history, syntax highlighting
- **Sidebar** — Folders, collections, requests tree with drag-and-drop and context menus
- **Multi-Tab Editing** — Work on multiple requests simultaneously
- **Environments** — Create/manage environments with `{{variable}}` substitution, encrypted secret variables
- **Request History** — Per-request execution history with replay support
- **Teams & Collaboration** — Create teams, invite members, RBAC (owner/editor/viewer), activity logs
- **Workspace Switching** — Isolated personal and team workspaces
- **Sharing** — Generate expiring share links for requests
- **Search** — `Ctrl+K` overlay search across requests, collections, and folders
- **Postman Import** — Import Postman Collection v2.1 JSON with nested folder support
- **File Upload** — Form-data file attachment support
- **Theming** — Dark, light, and system theme with full CSS variable system
- **Security** — Curl sanitizer, SSRF protection, IDOR protection, rate limiting, encrypted secrets

---

## Getting Started

### Prerequisites

- Node.js >= 18
- Docker & Docker Compose
- npm

### 1. Clone the repository

```bash
git clone https://github.com/Arun2kx/tilli-relay.git
cd tilli-relay
```

### 2. Set up environment variables

```bash
cp .env.example .env
```

The default `.env` connects to the Dockerized PostgreSQL and Redis:

```
DATABASE_URL="postgresql://relay:relay@localhost:5433/relay"
REDIS_URL="redis://localhost:6379"
JWT_SECRET="change-me-in-production"
```

### 3. Start PostgreSQL and Redis

```bash
docker compose up -d
```

### 4. Install dependencies

```bash
npm install
```

### 5. Run database migrations

```bash
npm run db:migrate
```

### 6. Start the development server

```bash
npm run dev
```

The app will be available at **http://localhost:3003**

### Production Build

```bash
npm run build
npm run start
```

---

## Project Structure

```
tilli-relay/
├── src/
│   ├── app/
│   │   ├── layout.tsx                # Root layout
│   │   ├── page.tsx                  # Main workspace (client component)
│   │   ├── login/page.tsx            # Login/signup page
│   │   ├── globals.css               # Theme CSS variables, Tailwind
│   │   └── api/                      # Next.js API routes
│   │       ├── auth/                 # Login, signup, logout, session
│   │       ├── requests/             # CRUD for saved requests
│   │       ├── collections/          # CRUD + export for collections
│   │       ├── folders/              # CRUD for folders
│   │       ├── environments/         # CRUD for environments
│   │       ├── variables/            # CRUD for environment variables
│   │       ├── execute/              # POST — runs curl server-side
│   │       ├── history/              # CRUD for execution history
│   │       ├── teams/                # CRUD + members + activity
│   │       ├── share/                # Create/resolve shared request links
│   │       ├── upload/               # File upload for form-data
│   │       └── import/postman/       # Postman Collection JSON import
│   ├── components/                   # React UI components
│   ├── hooks/                        # Custom React hooks
│   └── lib/
│       ├── curl/
│       │   ├── builder.ts            # UI state → curl string
│       │   ├── parser.ts             # curl string → UI state
│       │   ├── sanitizer.ts          # Whitelist validation, security gate
│       │   └── executor.ts           # child_process.execFile + timeout
│       ├── db.ts                     # Drizzle client + PostgreSQL
│       ├── redis.ts                  # Redis client (ioredis)
│       ├── schema.ts                 # Drizzle schema definitions
│       └── auth.ts                   # Session management
├── drizzle/                          # Migration SQL files
├── e2e/                              # Playwright E2E tests
├── docker-compose.yml                # PostgreSQL + Redis containers
└── package.json
```

---

## Architecture

```
Browser  →  Next.js Server (port 3003)
                  ↓
            API Routes execute curl via child_process.execFile
                  ↓
            PostgreSQL (port 5433) — users, requests, collections
            Redis (port 6379) — sessions
```

### Core Principle

> curl is the source of truth. The UI builds curl commands, the server executes them directly — no intermediate request objects.

### Data Flow

```
UI Fields  →  builder.ts  →  curl string  →  CurlPanel (Monaco)
CurlPanel  →  parser.ts   →  UI Fields (reverse sync)

[Save]   → stores { name, curl } in PostgreSQL
[Send]   → sanitizer validates → executor runs curl → returns response
[Import] → Postman JSON → converts to curl → creates records
```

---

## Database

The database stores **curl commands**, not abstract request objects. Method, URL, headers, auth, and body are all derivable from the curl string.

### Core Tables

- `users` — id, email, passwordHash
- `teams` — id, name, slug
- `team_members` — teamId, userId, role (owner/editor/viewer)
- `requests` — id, name, curl, userId, teamId
- `collections` — id, name, description, userId, teamId
- `folders` — id, name, userId, teamId
- `environments` — id, name, userId, teamId
- `environment_variables` — id, key, value (encrypted), environmentId
- `history_entries` — id, userId, method, url, curl, statusCode, timeMs, response

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server (port 3003) |
| `npm run build` | Production build |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm test` | Run unit tests (Vitest) |
| `npm run test:e2e` | Run E2E tests (Playwright) |
| `npm run db:generate` | Generate migration SQL from schema changes |
| `npm run db:migrate` | Apply migrations to PostgreSQL |
| `npm run db:studio` | Open Drizzle Studio |

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Enter` | Send request |
| `Ctrl+S` | Save request |
| `Ctrl+K` | Search |
| `Ctrl+N` | New tab |
| `Ctrl+Shift+E` | Environments panel |
| `Ctrl+\` | Toggle sidebar |

---

## Security

- Curl command sanitization with whitelisted flags
- Protocol restrictions (HTTP/HTTPS only)
- Shell operator blocking (`;`, `\|`, `&&`, backticks, `$()`)
- SSRF protection for internal network requests
- IDOR protection — all resources scoped to authenticated user/team
- Rate limiting on authentication endpoints
- Encrypted storage for secret environment variables
- Server-side execution only via `execFile` (no shell involved)

---

## Contributors

**Tilli Team**

---

## License

ISC
