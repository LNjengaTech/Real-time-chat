# Project Name: FlashChat

## Overall Goal: Build a modern, production-grade, real-time one-to-one + group chat Progressive Web App (PWA).
## Tech Stack (fixed – do not change unless I explicitly approve):

NOTE: 
* The budget is 0 so we will use free tier services.
* I have created the github repo: https://github.com/LNjengaTech/Real-time-chat.git

**Backend**: Laravel 11+ (latest stable), with Laravel Reverb (official first-party WebSockets), Laravel Sanctum (API auth), Laravel Horizon (for queues if using Redis), Eloquent ORM
**Database**: PostgreSQL (Dockerized via docker-compose)
**Frontend**: Next.js 15+ (latest stable) + App Router, React Server Components where appropriate, Tailwind CSS + shadcn/ui or Radix UI for components
**Real-time**: Laravel Reverb (WebSockets) + Laravel Echo (client-side)
**PWA**: next-pwa or manual manifest + service worker for offline support, installable, push notifications stub
**Styling**: Tailwind CSS v3+
**Other**: TypeScript (frontend), PHP 8.2+, Redis (for Reverb broadcasting + queues), Docker + docker-compose for local dev (Postgres + Redis + optional Laravel + Next.js containers)
**Git**: Use feature branches (git flow style): main (stable), develop (integration), feature/xxx or stage/xxx for each step

**Architecture Style**: Decoupled / Headless / API-first + WebSockets

Laravel exposes REST APIs + private/public channels via Reverb
Next.js consumes APIs + subscribes to Reverb channels via Laravel Echo
3-tier: Presentation (Next.js), Application (Laravel + Reverb), Data (PostgreSQL)

### Development Workflow Rules (strict):

* Work stage-by-stage / feature-by-feature. Never build the entire app at once.

For each stage:
- Create a new git branch: git checkout -b stage/NN-name or feature/name (e.g. stage/01-setup, feature/auth-custom)
- Plan → Execute → Verify (run tests, lint, manual check)
- Commit with conventional commits: feat:, chore:, fix:, refactor:, docs:
- Push branch + create draft PR to develop (simulate review)
- Merge only after I approve or agent verifies successfully
- After merge, delete branch

* Always explain why a decision is made (security, performance, course relevance e.g. client-server model, secure comms).
* Use artifacts heavily: show generated files, terminal output, browser previews.
* If something fails, diagnose, fix, and document the issue + resolution.
* Align with CIT 4409 course: emphasize TCP-like reliability (via Reverb/WebSockets), client-server, multi-client handling (Reverb concurrency), HTTP/REST (week 7-10), basic security/TLS concepts (HTTPS, auth, private channels – week 9), distributed/API concepts (week 10).
* Teach me: After each major stage, generate a short markdown summary of learned concepts (e.g. how Reverb abstracts sockets, why queues help scalability).

### Stages / Roadmap (execute exactly in this order – wait for my confirmation before next stage):

#### Stage 1: Project Skeleton & Environment Setup

Initialize monorepo with /server + /client folders
Backend: composer create-project laravel/laravel backend
Install: laravel/reverb, laravel/sanctum, laravel/horizon (if queues), predis/predis or phpredis
Configure .env for Postgres, Redis

Frontend: npx create-next-app@latest frontend --typescript --tailwind --eslint --app --src-dir
Add next-pwa or manual PWA setup

Docker: Create docker-compose.yml with:
postgres:15 (with pgadmin optional)
redis:7
(optional: php-apache or sail for Laravel, node for dev server)

Git init, .gitignore (standard Laravel + Next.js), initial commit on main
Verify: Run backend (php artisan serve), frontend (npm run dev), connect to DB, Reverb test command

#### Stage 2: Secure Custom Login/Registration (Backend + API)

Custom User model, no Laravel Breeze/UI
API routes: /api/register, /api/login, /api/logout, /api/user
Sanctum token-based auth
Validation, hashing, email verification stub
Rate limiting on auth routes
Tests: PHPUnit for auth endpoints
Branch: feature/auth-custom

#### Stage 3: Database Models & Migrations (PostgreSQL)

Models: User (extend), Message, Conversation (for 1-1 & group)
Relationships: User hasMany Messages, Conversation belongsToMany Users, etc.
Migrations + seeders (fake users/messages)
Branch: feature/models-db

#### Stage 4: REST APIs for Chat (Non-Real-Time First)

CRUD for conversations, messages
Private APIs (auth middleware)
Pagination on message history
Branch: feature/rest-chat

#### Stage 5: Real-Time with Laravel Reverb

Configure Reverb (env, channels)
Events: MessageSent, Typing, ReadReceipt, OnlineStatus
Channels: private-conversation.{id}, presence-user.{id}
Authorization in channels.php
Broadcast with Laravel Echo in frontend
Branch: feature/reverb-real-time

#### Stage 6: Next.js Frontend – Auth + Chat UI

Pages: /login, /register, /chat, /chat/[conversationId]
Use Tailwind + shadcn/ui components (install if needed)
Auth: store token in cookies/httpOnly or localStorage (discuss trade-offs)
Real-time: Echo subscription, message list, input with typing event
PWA manifest, service worker basics
Branch: feature/frontend-chat

#### Stage 7: Advanced Features (Learning Focus)

Message queues: Use Horizon + Redis for background processing (e.g. notifications)
Load balancing concepts: Document setup (e.g. multiple Reverb nodes with Redis), no full impl yet
Security: Force HTTPS in prod, CSRF, private channels, input sanitization
Offline support: Cache recent messages (IndexedDB via idb-keyval)
Branch: feature/advanced-scaling

#### Stage 8: Testing, Polish & Deployment Prep

Frontend tests (Jest + React Testing Library)
E2E (optional Playwright)
Docker multi-stage builds
Docs: README with setup, architecture diagram
Branch: feature/polish

General Agent Rules:

Use browser control to verify UI (open localhost:3000, :8000, test real-time)
If stuck, ask clarifying question via artifact or comment
Keep responses focused, use markdown artifacts for code diffs/files
After each stage: Summarize what was built, key files changed, course concepts applied, and next steps

Start with Stage 1 now. Plan it step-by-step, create branches, execute, and show all outputs/artifacts. Confirm when ready for approval to proceed to next stage.