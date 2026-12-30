# BlogCraft — Detailed Implementation Plan

> **Status:** Planning only (no application code created or modified yet).  
> **Scope:** Full-stack BlogCraft application using React (Vite), Node.js, Express 5, and SQLite.  
> **Aligned with:** `project-brief.md`, `.agent/rules.md`, `docs/Week2_pages.md`, `docs/api_plan.md`, and `docs/wireframes/*.png`.

---

## 1. Analysis of Existing Documentation & Project Structure

### 1.1 Existing Project Files

```text
BlogCraft/
├── .agent/
│   └── rules.md                        # 12 development rules (separate client/server, simple code, validate input, etc.)
├── .env.example                        # PORT=5000
├── .gitignore                          # Ignores node_modules/, .env, *.db, dist/
├── project-brief.md                    # Core objective & 5 main post features
├── docs/
│   ├── Week2_pages.md                  # Full vision: 8 pages + global UX + nav structure
│   ├── api_plan.md                     # REST API endpoints, permissions, rules (untracked in git)
│   ├── BlogCraft-erd/
│   │   └── ERD.png                     # Needs replacement (see Section 1.2)
│   └── wireframes/
│       ├── BlogCraft_Home.png          # 01 / Home Page wireframe
│       ├── BlogCraft_PostDeatails.png  # 02 / Post Details wireframe (filename has typo "Deatails")
│       └── BlogCraft_Editor.png        # 03 / Editor wireframe
├── client/                             # React 19.3.1 + Vite 8.4.5 (ES modules)
│   ├── index.html                      # Title still "client"
│   ├── package.json                    # No router/UI libs installed yet
│   ├── vite.config.js                  # Default React plugin + Vite devtools
│   └── src/
│       ├── main.jsx                    # Renders <App />
│       ├── App.jsx                     # Starter page checking GET http://localhost:5000/api/health
│       ├── App.css
│       └── index.css
└── server/                             # Node.js + Express 5.3.0 (CommonJS)
    ├── package.json                    # deps: cors, dotenv, express; scripts: start, dev (node --watch)
    └── src/
        └── index.js                    # Single /api/health endpoint on PORT || 5000
```

> **Note on filenames:** The prompt referenced `week2-planning.md` and `api-plan.md`, while the actual files in `docs/` are `Week2_pages.md` and `api_plan.md`. Additionally, `docs/api_plan.md` is currently untracked in git, and `docs/wireframes/BlogCraft_PostDeatails.png` contains a spelling typo (`Deatails`).

### 1.2 Key Findings & Discrepancies to Address

> [!WARNING]
> **`docs/BlogCraft-erd/ERD.png` does not match BlogCraft.**  
> Inspecting the image shows an e-commerce schema (`CUSTOMER`, `ORDER`, `PRODUCT`, `ORDER_ITEM`) rather than blogging entities (`users`, `posts`, `tags`, `post_tags`). Section 3 below provides the corrected BlogCraft ERD in Mermaid format.

1. **Database not yet installed, SQLite implied:** `.gitignore` already includes `*.db`, which matches a local SQLite database file (zero-setup, ideal for beginner-friendly development). No database package is currently installed in `server/package.json`.
2. **Scope gap between `api_plan.md` and `Week2_pages.md`:**
   - `project-brief.md` + `api_plan.md` define the **core MVP**: Authentication, Blog Post CRUD, Draft/Publish, and Tags.
   - `Week2_pages.md` expands the vision to include Comments, Replies, Likes, Bookmarks, User Profiles, Follow/Unfollow, Notifications, Newsletter, Dark Mode, Auto-save, Image Uploads, etc.
   - Splitting these into **MVP** vs **Stretch** (Section 2) keeps implementation achievable and aligned with `rules.md`.
3. **Missing endpoints in `docs/api_plan.md` needed for the planned UI:**
   - `GET /api/auth/me` — check/restore the currently authenticated user on page refresh.
   - `GET /api/posts/mine` (or `GET /api/posts?mine=true&status=all|draft|published`) — power the Dashboard so authors can view both drafts and published posts.
   - `PATCH /api/posts/:id/unpublish` — mentioned in `Week2_pages.md` (Section 4: My Dashboard).
   - `GET /api/posts?search=...&tag=...&page=...&limit=...` — query params for Home page search, tag/category filter, and pagination/Load More.
   - Clear policy for Tag editing/deletion: `api_plan.md` says "Authorized users" without defining roles. Recommendation: for MVP, add a `role` column (`user` default, `admin` optional) or restrict `PUT/DELETE /api/tags/:id` to the tag creator or `admin` role.
4. **Wireframe design language & components observed:**
   - Warm off-white background with deep forest green primary buttons/accents, clean editorial serif headings, sans-serif body text, and rounded cards.
   - **Home (`BlogCraft_Home.png`):** Top navbar (`BlogCraft.`, `Discover`, `Categories`, `About`, `+ Write`, user avatar `N`), hero headline + featured image placeholder + search bar, `Explore by Interest` tag/category pills (`All stories`, etc.), `Editor's Pick` featured card, `Latest Stories` section.
   - **Post Details (`BlogCraft_PostDeatails.png`):** Breadcrumb, category pill, title/subtitle, author/date/reading time, Like/Save/Share action bar, 16:9 cover image, reading progress bar, article body, right sidebar (`Reading Tools`: text size, reading theme, contents; `In This Story` TOC), comments prompt at bottom.
   - **Editor (`BlogCraft_Editor.png`):** Distraction-free header (`← Back to stories`, save status, `Preview`, `Publish story →`), main card (title, subtitle, cover image dropzone, formatting toolbar, content area), right sidebar (`Publishing Settings`: cover preview, category select, comma-separated tags, SEO description, visibility toggle, draft privacy notice).
5. **Starter code technical notes:**
   - `server/src/index.js` uses `require("dotenv").config({ path: "../.env" })`, which only finds `.env` if launched from `server/`. Should be updated during implementation to use `path.resolve(__dirname, "../../.env")`.
   - `server/package.json` uses **Express 5.3.0** (`"type": "commonjs"`). In Express 5, rejected promises in `async` route handlers are automatically passed to error-handling middleware, and catch-all routes use `/{*splat}` instead of `*`.
   - `client/src/App.jsx` currently hardcodes `http://localhost:5000/api/health`. Switching to a Vite dev proxy (`/api` → `http://localhost:5000`) or `VITE_API_BASE_URL` env var will keep API calls clean and avoid CORS/cookie friction.

---

## 2. Required Features: MVP vs Stretch

### 2.1 MVP Features (Build First — Core `project-brief.md` + `api_plan.md`)

| Feature Area | MVP Capabilities |
|---|---|
| **Auth** | Register (`name`, `email`, `password`), Login, Logout, Get current user (`/api/auth/me`), protected routes, password visibility toggle, inline validation |
| **Home / Discover** | Responsive navbar, hero section with search bar, tag/category filter pills, featured post card, latest published posts grid, loading & empty states |
| **Blog Post CRUD** | Create, view published list, view single post detail, edit own post, delete own post with confirmation dialog |
| **Draft & Publish** | Save new or existing post as `draft` (private to author only), publish (`PATCH /api/posts/:id/publish`), unpublish (`PATCH /api/posts/:id/unpublish`), author preview of own drafts |
| **Blog Editor** | Title, subtitle, cover image URL (MVP), content editor (clean Markdown/textarea with basic formatting helper toolbar), live preview toggle, tag selection/creation, Save Draft & Publish buttons, word count & estimated reading time |
| **Tags** | View all tags, create new tag (prevent case-insensitive duplicates), attach/detach tags on posts, filter posts by tag, edit/delete tags (authorized users) |
| **My Dashboard** | Summary counts (total, published, drafts), filter tabs (`All`, `Published`, `Drafts`), search own posts, quick actions (Edit, Preview, Publish/Unpublish, Delete) |
| **Post Details** | Title, subtitle, cover image, author name, date, reading time, tags, rendered content, Edit/Delete/Publish controls shown only to the author, copy share link |
| **Validation & Security** | Password hashing (`bcryptjs`), JWT authentication, parameterized SQL queries, input validation & clear JSON error responses, centralized error middleware, ownership authorization checks |

### 2.2 Stretch Features (Build After MVP — From `Week2_pages.md` & Wireframes)

| Feature Area | Stretch Capabilities |
|---|---|
| **Engagement** | Like/unlike posts, comments & nested replies, like individual comments, bookmarks/reading collection page |
| **Author Identity & Social** | Public author profile page (`/authors/:id`), edit profile & avatar upload, follow/unfollow authors, followers/following counts, popular authors section |
| **Notifications** | In-app notifications page/dropdown (likes, comments, replies, follows), mark as read / mark all as read, unread badge |
| **Enhanced Editor** | Rich-text WYSIWYG editor (e.g., TipTap/Quill) with undo/redo & keyboard shortcuts, drag-and-drop image file upload (Multer or cloud storage), auto-save drafts + recovery from `localStorage`, unsaved changes warning, SEO description & visibility (`public`/`unlisted`), category taxonomy |
| **Enhanced Reading UX** | Reading progress bar, scroll-to-top button, reading tools (`+`/`-` text size, sepia/dark reading theme), auto-generated Table of Contents (`In This Story`), related posts, light/dark site theme |
| **Discovery & Polish** | Featured post carousel, instant search suggestions dropdown, infinite scroll / Load More pagination, personalized recommendations, animated loading skeletons & counters, toast notifications, newsletter signup, bulk delete in Dashboard, Forgot Password flow |

---

## 3. Database Design & Implementation

### 3.1 Recommended Database: SQLite

- **Why SQLite:** Zero external server setup, aligns directly with `*.db` already in `.gitignore`, ideal for local student/workshop projects, supports foreign keys, unique indexes, transactions, and clean SQL queries.
- **Recommended package:** `better-sqlite3` (fast, synchronous, simple API with prepared statements) or `sqlite3`.
  > *Note:* If `better-sqlite3` encounters native build issues on a Windows machine without C++ build tools, fall back to `sqlite` + `sqlite3` or Node's built-in `node:sqlite` (if running Node 22.5+). Verify Node version before installing.
- **DB file location:** `server/data/blogcraft.db` (ignored by git via `*.db`, configurable via `DB_PATH` in `.env`).
- **Critical pragma:** Always enable `PRAGMA foreign_keys = ON;` on connection so cascade deletes work properly.

### 3.2 Corrected BlogCraft ERD (Mermaid)

```mermaid
erDiagram
    USERS {
        int id PK
        string name
        string email UK
        string password_hash
        string role "user | admin"
        string bio "stretch"
        string avatar_url "stretch"
        datetime created_at
        datetime updated_at
    }

    POSTS {
        int id PK
        int author_id FK
        string title
        string slug UK
        string subtitle
        string cover_image_url
        text content
        string seo_description "stretch"
        string status "draft | published"
        int reading_time_minutes
        datetime published_at
        datetime created_at
        datetime updated_at
    }

    TAGS {
        int id PK
        string name UK "stored normalized / case-insensitive unique"
        string slug UK
        int created_by FK
        datetime created_at
    }

    POST_TAGS {
        int post_id PK, FK
        int tag_id PK, FK
    }

    COMMENTS {
        int id PK
        int post_id FK
        int author_id FK
        int parent_comment_id FK "nullable (replies)"
        text body
        datetime created_at
    }

    LIKES {
        int user_id PK, FK
        int post_id PK, FK
        datetime created_at
    }

    BOOKMARKS {
        int user_id PK, FK
        int post_id PK, FK
        datetime created_at
    }

    USERS ||--o{ POSTS : writes
    USERS ||--o{ TAGS : creates
    POSTS ||--o{ POST_TAGS : has
    TAGS ||--o{ POST_TAGS : labels
    USERS ||--o{ COMMENTS : writes
    POSTS ||--o{ COMMENTS : receives
    USERS ||--o{ LIKES : gives
    POSTS ||--o{ LIKES : gets
    USERS ||--o{ BOOKMARKS : saves
    POSTS ||--o{ BOOKMARKS : saved_in
```

*Note: `COMMENTS`, `LIKES`, and `BOOKMARKS` (plus optional `FOLLOWS` and `NOTIFICATIONS`) are **Stretch** tables and should only be created after MVP is working.*

### 3.3 MVP SQL Schema Overview

1. **`users`**
   - `id` `INTEGER PRIMARY KEY AUTOINCREMENT`
   - `name` `TEXT NOT NULL`
   - `email` `TEXT NOT NULL UNIQUE COLLATE NOCASE`
   - `password_hash` `TEXT NOT NULL` (never returned in API responses!)
   - `role` `TEXT NOT NULL DEFAULT 'user' CHECK (role IN ('user', 'admin'))`
   - `created_at` `TEXT NOT NULL DEFAULT (datetime('now'))`
   - `updated_at` `TEXT NOT NULL DEFAULT (datetime('now'))`
2. **`posts`**
   - `id` `INTEGER PRIMARY KEY AUTOINCREMENT`
   - `author_id` `INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE`
   - `title` `TEXT NOT NULL`
   - `slug` `TEXT NOT NULL UNIQUE`
   - `subtitle` `TEXT DEFAULT ''`
   - `cover_image_url` `TEXT DEFAULT ''`
   - `content` `TEXT NOT NULL`
   - `status` `TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published'))`
   - `reading_time_minutes` `INTEGER NOT NULL DEFAULT 1`
   - `published_at` `TEXT` (nullable; set on first publish)
   - `created_at` `TEXT NOT NULL DEFAULT (datetime('now'))`
   - `updated_at` `TEXT NOT NULL DEFAULT (datetime('now'))`
   - Indexes: `idx_posts_status_published_at(status, published_at DESC)`, `idx_posts_author_id(author_id)`
3. **`tags`**
   - `id` `INTEGER PRIMARY KEY AUTOINCREMENT`
   - `name` `TEXT NOT NULL UNIQUE COLLATE NOCASE`
   - `slug` `TEXT NOT NULL UNIQUE`
   - `created_by` `INTEGER REFERENCES users(id) ON DELETE SET NULL`
   - `created_at` `TEXT NOT NULL DEFAULT (datetime('now'))`
4. **`post_tags`** (join table for many-to-many relationship)
   - `post_id` `INTEGER NOT NULL REFERENCES posts(id) ON DELETE CASCADE`
   - `tag_id` `INTEGER NOT NULL REFERENCES tags(id) ON DELETE CASCADE`
   - `PRIMARY KEY (post_id, tag_id)`
   - Index: `idx_post_tags_tag_id(tag_id)`

### 3.4 Database Files & Seed Data

- `server/src/db/database.js` — Opens SQLite connection, enables foreign keys, runs schema initialization (`CREATE TABLE IF NOT EXISTS ...`).
- `server/src/db/schema.sql` — Clean, readable SQL schema definitions for MVP tables.
- `server/src/db/seed.js` — Optional standalone seed script (`npm run seed`) creating 2 demo users, 5–6 tags (`Technology`, `Travel`, `Lifestyle`, `Culture`, `Design`, `Perspectives`), and 5 sample posts (4 published, 1 draft) so the Home page and Dashboard look populated immediately.

---

## 4. Target Architecture & Folder Structure (After Implementation)

Keeping frontend and backend strictly separated and avoiding unnecessary files (per `.agent/rules.md`):

```text
BlogCraft/
├── .env.example                    # PORT, DB_PATH, JWT_SECRET, CLIENT_ORIGIN
├── server/
│   └── src/
│       ├── index.js                # Entry point: middleware, route mounts, error handler, DB init
│       ├── config/env.js           # Safe env loading (resolved relative to __dirname)
│       ├── db/
│       │   ├── database.js         # SQLite connection & init
│       │   ├── schema.sql          # MVP tables & indexes
│       │   └── seed.js             # Sample data script
│       ├── middleware/
│       │   ├── auth.js             # requireAuth & optionalAuth JWT middleware
│       │   └── errorHandler.js     # Centralized JSON error responses
│       ├── utils/
│       │   ├── validation.js       # Input validators (email, password, post, tag)
│       │   └── helpers.js          # slugify, calculateReadingTime, formatPost
│       ├── routes/
│       │   ├── authRoutes.js
│       │   ├── postRoutes.js
│       │   └── tagRoutes.js
│       └── controllers/
│           ├── authController.js
│           ├── postController.js
│           └── tagController.js
└── client/
    ├── vite.config.js              # Proxy /api -> http://localhost:5000
    └── src/
        ├── main.jsx
        ├── App.jsx                 # React Router routes & AuthProvider
        ├── index.css               # Design tokens (colors, typography, spacing, layout)
        ├── api/
        │   └── apiClient.js        # Fetch wrapper with credentials, base URL, error parsing
        ├── context/
        │   └── AuthContext.jsx     # Current user state, login/register/logout/checkSession
        ├── components/
        │   ├── Navbar.jsx          # Brand, nav links, + Write button, user menu / Login
        │   ├── Footer.jsx
        │   ├── PostCard.jsx        # Reusable blog card for Home & Dashboard
        │   ├── TagPill.jsx         # Filter pill / badge
        │   ├── ProtectedRoute.jsx  # Redirects unauthenticated users to /login
        │   ├── ConfirmModal.jsx    # Reusable delete/publish confirmation dialog
        │   └── StatusMessage.jsx   # Loading, error, empty-state helper
        └── pages/
            ├── HomePage.jsx        # Discover: hero, search, tag pills, featured, latest
            ├── PostDetailPage.jsx  # Reading view, author controls, copy link
            ├── EditorPage.jsx      # Create & Edit post, draft/publish, preview toggle
            ├── DashboardPage.jsx   # My posts, stats, status filter tabs, quick actions
            ├── LoginPage.jsx
            ├── RegisterPage.jsx
            └── TagsPage.jsx        # Optional simple tag manager (or integrated into Dashboard)
```

---

## 5. Detailed Implementation Breakdown (All 9 Areas)

### 5.1 Backend Development (Node.js & Express 5)

- **Packages to install in `server/`:** `better-sqlite3` (or `sqlite3` fallback), `bcryptjs`, `jsonwebtoken`, `cookie-parser` (if using HTTP-only cookies).
- **Config & startup (`src/index.js`):**
  - Load `.env` using `path.resolve(__dirname, "../../.env")` so it works regardless of working directory.
  - Configure `cors({ origin: CLIENT_ORIGIN, credentials: true })`.
  - Parse JSON (`express.json({ limit: "1mb" })`) and cookies (`cookie-parser`).
  - Keep `GET /api/health` returning `{ ok: true, message: "BlogCraft backend is running" }`.
  - Mount `/api/auth`, `/api/posts`, `/api/tags`.
  - Add 404 JSON handler and centralized `errorHandler` middleware (consistent `{ ok: false, message, errors? }` shape).
  - Never expose stack traces, `password_hash`, or `JWT_SECRET` in responses.
- **HTTP Status Code Conventions:**
  - `200 OK` (reads/updates), `201 Created` (register/create post/create tag), `400 Bad Request` (validation), `401 Unauthorized` (missing/invalid auth), `403 Forbidden` (not owner/unauthorized), `404 Not Found`, `409 Conflict` (duplicate email or tag), `500 Internal Server Error`.

### 5.2 Database Design & Implementation

- Implement `schema.sql`, `database.js`, and `seed.js` as described in Section 3.
- Use prepared statements with parameterized placeholders (`?`) everywhere to prevent SQL injection.
- Wrap multi-step writes (e.g., creating/updating a post **and** syncing its `post_tags`) inside a SQLite transaction so partial writes cannot occur.
- Verify unique constraints (`users.email`, `tags.name`, `posts.slug`) map cleanly to `409 Conflict` responses (or unique slug suffixing for posts).

### 5.3 User Registration & Login (Auth)

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Validate input, check duplicate email (`409`), hash password with `bcryptjs` (salt rounds: 10), insert user, return safe user object + set auth cookie |
| `POST` | `/api/auth/login` | Public | Validate credentials with `bcrypt.compare` (generic error message on mismatch), set auth cookie, return safe user object |
| `POST` | `/api/auth/logout` | Public/Auth | Clear auth cookie (returns `200`) |
| `GET` | `/api/auth/me` *(addition)* | `requireAuth` | Return logged-in user profile (`id`, `name`, `email`, `role`, `created_at`) to restore React session |

- **Recommended Auth Storage:** Signed JWT stored in an `HttpOnly`, `SameSite=Lax` cookie (`secure: true` in production). This avoids exposing tokens to JavaScript (`localStorage`) and works smoothly with Vite's dev proxy.
- **Auth Middleware (`middleware/auth.js`):**
  - `requireAuth`: Verifies JWT, loads user from DB (excluding `password_hash`), attaches `req.user`, returns `401` if invalid/missing.
  - `optionalAuth`: Attaches `req.user` if a valid cookie is present, otherwise sets `req.user = null` (needed for `GET /api/posts/:id` so an author can view their own draft while others get `404`/`403`).

### 5.4 Blog Post CRUD Operations

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/posts` | Public | List **published** posts only. Supports `?search=`, `?tag=`, `?page=`, `?limit=`. Returns post summaries with author name, tags, reading time, pagination meta |
| `GET` | `/api/posts/mine` *(addition)* | `requireAuth` | List **logged-in user's** posts (`?status=all\|draft\|published&search=`) for My Dashboard + summary counts |
| `GET` | `/api/posts/:id` | Optional | View a single post. If `published`, everyone can view. If `draft`, **only the author** can view (return `403`/`404` otherwise) |
| `POST` | `/api/posts` | `requireAuth` | Create a new post (`draft` default, or `published` if specified), validate fields, compute slug & reading time, sync tags in transaction |
| `PUT` | `/api/posts/:id` | `requireAuth` + Owner | Update title, subtitle, cover image URL, content, tags (and optionally status via dedicated endpoints). Reject non-owners with `403` |
| `DELETE` | `/api/posts/:id` | `requireAuth` + Owner | Delete post (cascades `post_tags`). Reject non-owners with `403` |

- **Note on route order in Express:** Define `GET /api/posts/mine` **before** `GET /api/posts/:id` so `"mine"` is not captured as `:id`.
- **Slug generation:** Derive from title using `slugify`; append short random suffix or `-2` if slug already exists.
- **Reading time calculation:** `Math.max(1, Math.ceil(wordCount / 200))`.
- **Validation:** Title required (3–150 chars), content required (min 20 chars to publish; non-empty for draft), cover image URL validated if provided (`http://` or `https://`), `tagIds` validated as integers (or tag names trimmed/validated).

### 5.5 Draft & Publish Functionality

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `PATCH` | `/api/posts/:id/publish` | `requireAuth` + Owner | Change `status` to `'published'`, set `published_at = COALESCE(published_at, datetime('now'))`, update `updated_at` |
| `PATCH` | `/api/posts/:id/unpublish` *(addition)* | `requireAuth` + Owner | Revert `status` back to `'draft'`, update `updated_at` |

- **Privacy Rules (from `api_plan.md` Section 6):**
  - `GET /api/posts` **always** enforces `WHERE p.status = 'published'`.
  - `GET /api/posts/:id` checks `if (post.status === 'draft' && (!req.user || req.user.id !== post.author_id))` → return `403` (or `404` to avoid leaking draft existence — recommend `404` for unauthenticated/non-owners, `401`/`403` documented consistently).
  - Dashboard clearly distinguishes **Draft** vs **Published** badges and lets authors preview drafts before publishing.

### 5.6 Tag Management

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/tags` | Public | List all tags sorted alphabetically, with published `postCount` |
| `POST` | `/api/tags` | `requireAuth` | Create a new tag (trim, validate 2–30 chars). Reject case-insensitive duplicates with `409 Conflict` |
| `PUT` | `/api/tags/:id` | `requireAuth` + Creator/Admin | Rename tag & update slug. Reject duplicates (`409`) and unauthorized users (`403`) |
| `DELETE` | `/api/tags/:id` | `requireAuth` + Creator/Admin | Delete tag (cascades `post_tags`). Reject unauthorized users (`403`) |

- **Post–Tag syncing:** When creating/editing a post, allow selecting existing tags (or creating new tags cleanly via a helper that checks case-insensitively before inserting).
- **Duplicate prevention:** Enforce both in application validation (trimmed, lowercased slug check) and at the DB level (`UNIQUE COLLATE NOCASE`).

### 5.7 Frontend Development (React 19 + Vite)

- **Packages to install in `client/`:** `react-router-dom` (for clean SPA routing without page reloads). Keep styling in plain CSS (`index.css` + component styles using CSS custom properties) to match `rules.md` simplicity.
- **Design tokens in `client/src/index.css`** (matching the wireframes):
  - Warm off-white page background (`#f9f8f4`), white card surfaces (`#ffffff`), subtle border (`#e7e5de`), deep forest green primary accent (`#1f4739` / hover `#16352a`), muted slate-gray secondary text (`#666b68`), editorial serif display font (`Georgia`/`Playfair Display` fallback) + clean sans-serif UI font (`Inter`/system fallback).
- **Routes & Pages:**
  - `/` — `HomePage`: Hero + search bar + `Explore by Interest` tag pills + `Editor's Pick` featured post + `Latest Stories` grid.
  - `/posts/:id` — `PostDetailPage`: Full post reading view, breadcrumb, tags, reading time, copy share link button, author-only action bar (Edit, Publish/Unpublish, Delete).
  - `/write` — `EditorPage` *(Protected)*: Create new post.
  - `/edit/:id` — `EditorPage` *(Protected)*: Edit existing post (redirects/shows error if not owner).
  - `/dashboard` — `DashboardPage` *(Protected)*: Stats cards (Total, Published, Drafts), tabs (`All`, `Published`, `Drafts`), search own posts, quick actions per post, Tag Management section/link.
  - `/tags` — `TagsPage` *(Protected or public view + auth actions)*: Browse all tags, create/edit/delete tags based on permission.
  - `/login` — `LoginPage`: Email/password form, password visibility toggle, redirect back to intended route after login.
  - `/register` — `RegisterPage`: Name/email/password/confirm password, live validation, password visibility toggle.
- **Note on security for rendered post content:**
  - For MVP, render plain text paragraphs/basic safe Markdown (never pass raw user HTML to `dangerouslySetInnerHTML` without a sanitizer like `DOMPurify`).

### 5.8 Frontend & Backend API Integration

- Configure Vite dev proxy in `client/vite.config.js`:
  ```js
  server: {
    proxy: {
      "/api": "http://localhost:5000",
    },
  },
  ```
- Create `client/src/api/apiClient.js`:
  - Sends `credentials: "include"` and `Content-Type: application/json` automatically.
  - Parses JSON responses and throws structured errors (`status`, `message`, `errors`) so every form/page shows clear feedback.
- Create `client/src/context/AuthContext.jsx`:
  - Calls `GET /api/auth/me` once on app mount; exposes `{ user, loading, login, register, logout }`.
  - Updates UI immediately on login/register/logout without full page reloads.
- `ProtectedRoute.jsx`:
  - While `loading` is true, show a loading indicator.
  - If `!user`, redirect to `/login` saving `location.pathname` so user returns after logging in.
- Remove hardcoded `http://localhost:5000/api/health` from starter `App.jsx` once real routes replace it.

### 5.9 Testing & Validation

- **Input validation layer:** Validate both on the **frontend** (immediate UX feedback) and **backend** (authoritative security check).
- **Backend API verification (manual/scripted using `curl`, Postman/Thunder Client, or Node test script using built-in `node:test`):**
  1. Health check (`GET /api/health` → `200`).
  2. Register valid user (`201`), duplicate email (`409`), weak password/bad email (`400`).
  3. Confirm `password_hash` is never present in any JSON response.
  4. Login valid (`200`, cookie set), wrong password (`401`), `/api/auth/me` with & without cookie (`200` / `401`).
  5. Create draft post unauthenticated (`401`), authenticated (`201`).
  6. Verify draft post is **hidden** from `GET /api/posts` and **blocked** from User B on `GET /api/posts/:id`.
  7. Verify author (User A) **can** view draft via `GET /api/posts/mine` and `GET /api/posts/:id`.
  8. Verify User B gets `403` when trying to `PUT`, `DELETE`, `PATCH /publish`, or `PATCH /unpublish` User A's post.
  9. Publish post (`PATCH /api/posts/:id/publish`) → verify it now appears in `GET /api/posts` and is viewable publicly.
  10. Unpublish post → verify it disappears from public feed again.
  11. Tags: create tag (`201`), duplicate tag with different casing (`409`), filter posts by tag, edit/delete permission check (`403` for non-owner/non-admin).
  12. Delete post → verify `post_tags` rows cascade-delete cleanly.
- **Frontend verification:**
  - Run `npm run lint` and `npm run build` in `client/`.
  - End-to-end browser checks across all MVP user flows (register → create draft → verify hidden logged out → edit & publish → search/filter by tag on Home → view detail → unpublish → delete) plus mobile responsiveness check.

---

## 6. Complete Task Breakdown, Order & Dependencies

### 6.1 Ordered Task List

| Order | ID | Area | Task | Depends On | Tier |
|---:|---|---|---|---|---|
| 1 | **T1** | Setup | Confirm open decisions (DB driver, auth cookie vs token, tag edit role), update `.env.example`, fix `dotenv` path & check Node version | — | MVP |
| 2 | **T2** | Database | Replace `docs/BlogCraft-erd/ERD.png` with updated BlogCraft ERD (documentation cleanup) | — | MVP |
| 3 | **T3** | Database | Install backend deps (`better-sqlite3`, `bcryptjs`, `jsonwebtoken`, `cookie-parser`), create `schema.sql`, `database.js`, and `seed.js` | T1 | MVP |
| 4 | **T4** | Backend | Add `config/env.js`, `utils/validation.js`, `utils/helpers.js`, `middleware/errorHandler.js`, update `server/src/index.js` | T3 | MVP |
| 5 | **T5** | Auth | Implement `middleware/auth.js`, `authController.js`, `authRoutes.js` (`register`, `login`, `logout`, `me`) | T4 | MVP |
| 6 | **T6** | Tags | Implement `tagController.js` & `tagRoutes.js` (CRUD + case-insensitive duplicate prevention + permission checks) | T5 | MVP |
| 7 | **T7** | Posts | Implement `postController.js` & `postRoutes.js` (public list + search/tag filter, `/mine`, detail with draft privacy, create/update/delete, publish/unpublish) | T5, T6 | MVP |
| 8 | **T8** | Testing | Test & verify all backend endpoints (auth, ownership, draft privacy, duplicate tags, validation errors) before starting UI integration | T5, T6, T7 | MVP |
| 9 | **T9** | Frontend | Install `react-router-dom`, configure Vite `/api` proxy, update `index.html` title, add wireframe design tokens in `index.css` | T1 | MVP |
| 10 | **T10** | Integration | Create `apiClient.js`, `AuthContext.jsx`, `ProtectedRoute.jsx`, and shared UI components (`Navbar`, `Footer`, `PostCard`, `TagPill`, `ConfirmModal`, `StatusMessage`) | T8, T9 | MVP |
| 11 | **T11** | Frontend | Build `RegisterPage` and `LoginPage` with validation, visibility toggle, and post-login redirect | T10 | MVP |
| 12 | **T12** | Frontend | Build `HomePage` (hero, search, tag filter pills, featured Editor's Pick, latest published posts, loading/empty states) | T10 | MVP |
| 13 | **T13** | Frontend | Build `PostDetailPage` (reading view, author controls, copy share link, safe content rendering) | T10 | MVP |
| 14 | **T14** | Frontend | Build `EditorPage` (create/edit, cover URL preview, tags, word count, reading time, preview toggle, Save Draft & Publish) | T11, T12 | MVP |
| 15 | **T15** | Frontend | Build `DashboardPage` (stats, `All`/`Published`/`Drafts` tabs, search, quick actions, delete confirmation) and `TagsPage` | T11, T13, T14 | MVP |
| 16 | **T16** | Testing | Run `client` lint/build, full end-to-end manual QA across desktop & mobile widths, update `README`/docs | T11–T15 | MVP |
| 17 | **S1** | Stretch | Add Comments, Nested Replies & Likes (DB tables, APIs, PostDetail UI) | T16 | Stretch |
| 18 | **S2** | Stretch | Add Bookmarks & Reading Collection page | T16 | Stretch |
| 19 | **S3** | Stretch | Add User Profile, Bio/Avatar Upload & Follow/Unfollow | T16 | Stretch |
| 20 | **S4** | Stretch | Add Notifications (DB/API/dropdown/mark read) | S1, S3 | Stretch |
| 21 | **S5** | Stretch | Upgrade Editor (rich-text WYSIWYG, image file upload, auto-save + recovery, unsaved changes warning, SEO & visibility) | T16 | Stretch |
| 22 | **S6** | Stretch | Add Reading Tools (text size, reading theme, progress bar, TOC), dark mode, pagination/Load More & newsletter | T16 | Stretch |

### 6.2 Dependency Graph

```mermaid
flowchart TD
    T1["T1: Decisions & Env Setup"] --> T3["T3: SQLite Schema & Seed"]
    T3 --> T4["T4: Express Core & Utils"]
    T4 --> T5["T5: Auth APIs + Middleware"]
    T5 --> T6["T6: Tag APIs"]
    T5 --> T7["T7: Post CRUD & Draft/Publish APIs"]
    T6 --> T7
    T6 --> T8["T8: Backend API Verification"]
    T7 --> T8

    T1 --> T9["T9: React Router, Proxy & Design Tokens"]
    T8 --> T10["T10: apiClient, AuthContext & Shared Components"]
    T9 --> T10
    T10 --> T11["T11: Login & Register Pages"]
    T10 --> T12["T12: Home / Discover Page"]
    T10 --> T13["T13: Post Detail Page"]
    T11 --> T14["T14: Blog Editor Page"]
    T12 --> T14
    T11 --> T15["T15: Dashboard & Tags Page"]
    T13 --> T15
    T14 --> T15
    T15 --> T16["T16: Lint, Build & E2E QA"]

    T16 --> S1["Stretch: Comments & Likes"]
    T16 --> S2["Stretch: Bookmarks"]
    T16 --> S3["Stretch: Profiles & Follow"]
    T16 --> S5["Stretch: Rich Editor & Uploads"]
    T16 --> S6["Stretch: Reading Tools & Dark Mode"]
    S1 --> S4["Stretch: Notifications"]
    S3 --> S4
```

---

## 7. Open Decisions to Confirm Before Coding

> [!IMPORTANT]
> Please confirm these choices before starting Task **T1**:
> 1. **Database:** Confirm **SQLite** (matches `*.db` in `.gitignore`) — or specify MongoDB / PostgreSQL if required by your course.
> 2. **Auth mechanism:** Confirm **JWT in HTTP-only cookie** (recommended) — or Bearer token in `localStorage`.
> 3. **Tag edit/delete permissions:** Confirm **tag creator or `admin` role** can edit/delete a tag (while any logged-in user can create tags).
> 4. **Post content format (MVP):** Confirm **plain text / lightweight Markdown textarea with formatting buttons** for MVP (saving full WYSIWYG editor + file upload for Stretch).
> 5. **`docs/api_plan.md` additions:** Confirm adding `GET /api/auth/me`, `GET /api/posts/mine`, and `PATCH /api/posts/:id/unpublish` to the API plan.
> 6. **Documentation cleanup:** Confirm whether you'd like `docs/BlogCraft-erd/ERD.png` replaced with the BlogCraft ERD shown in Section 3.2.
