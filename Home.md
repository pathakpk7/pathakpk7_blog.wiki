# 🌐 ThePathak.tech — Complete Engineering & Architecture Wiki

> **Technology • Science • Code • Ideas • Words**  
> *Editorial Philosophy: Interpretation over repetition.*  
> **Platform URL:** [https://thepathak.tech](https://thepathak.tech) • **Author:** [Prasoon Pathak](https://www.prasoonpathak7.me/) • **License:** MIT

---

## 📑 Table of Contents

1. [Executive Summary & Platform Overview](#1-executive-summary--platform-overview)
2. [Complete Technology Stack & Dependencies](#2-complete-technology-stack--dependencies)
3. [System Architecture & Data Flow](#3-system-architecture--data-flow)
4. [Database Architecture & Complete Prisma Schema](#4-database-architecture--complete-prisma-schema)
5. [Writer Studio CMS (Authoring Environment)](#5-writer-studio-cms-authoring-environment)
6. [Reader Experience & Editorial Design](#6-reader-experience--editorial-design)
7. [Activity Feeds & Dual Timestamp Engine](#7-activity-feeds--dual-timestamp-engine)
8. [Authentication, RBAC & Security Model](#8-authentication-rbac--security-model)
9. [REST API Endpoints & Server Actions](#9-rest-api-endpoints--server-actions)
10. [Local Development, Seeding & Deployment](#10-local-development-seeding--deployment)
11. [Environment Variables Reference](#11-environment-variables-reference)

---

## 1. Executive Summary & Platform Overview

**ThePathak.tech** is a modern, database-backed digital publication, intellectual essay outlet, and integrated Content Management System (CMS). Built with **Next.js 15 (App Router)**, **React 19**, **Tailwind CSS v4**, **Prisma ORM**, **Neon PostgreSQL**, and **Auth.js v5**, it unifies long-form editorial journalism, interactive coding tutorials, scientific inquiries, and creative literature into a unified platform.

### Core Pillars:
- **Server-First Rendering**: Built entirely on React Server Components (RSC) and Next.js Server Actions for speed, SEO, and zero client bundle bloat.
- **Desktop-Class CMS**: A built-in authoring studio (`/studio`) equipped with a LeetCode-style draggable resizer, Tiptap rich-text editor, Shiki code syntax highlighter, and workflow lifecycles.
- **Real-Time Reader Telemetry**: Dual relative/exact interaction timestamps, reader claps, threaded discussions, reading history, and instant fuzzy search.
- **Enterprise-Grade Security**: Strict Role-Based Access Control (RBAC), bcrypt password hashing, HTTP-only JWT sessions, and parameterized database queries.

---

## 2. Complete Technology Stack & Dependencies

| Layer | Technology | Version | Purpose & Architectural Role |
| :--- | :--- | :--- | :--- |
| **Framework** | [Next.js](https://nextjs.org/) | `15.1.x` | App Router, Server Actions, route handlers, metadata generation |
| **UI Library** | [React](https://react.dev/) | `19.0.0` | React Server Components, concurrent rendering, `useTransition` |
| **Language** | [TypeScript](https://www.typescriptlang.org/) | `5.7.x` | Strict typing, interface contracts, compile-time safety |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) | `v4.0.x` | CSS-first configuration, theme variables, modern styling |
| **Animation** | [Framer Motion](https://www.framer.com/motion/) | `12.4.x` | Smooth layout transitions, modals, notifications |
| **Database** | [Neon PostgreSQL](https://neon.tech/) | Serverless | Cloud PostgreSQL with connection pooling & autoscaling |
| **ORM** | [Prisma](https://www.prisma.io/) | `v6.3.x` | Type-safe database queries, schema migrations, client generator |
| **Authentication** | [Auth.js](https://authjs.dev/) | `5.0.0-beta.25`| Session tokens, credentials provider, `@auth/prisma-adapter` |
| **Rich Text** | [Tiptap](https://tiptap.dev/) | `2.11.x` | Headless ProseMirror-based WYSIWYG editor engine |
| **Syntax Highlighting** | [Shiki](https://shiki.style/) / Lowlight | `3.1.x` | TextMate grammar-driven code block syntax rendering |
| **Icons** | [Lucide React](https://lucide.dev/) | `0.475.x` | SVG iconography suite |
| **Data Validation** | [Zod](https://zod.dev/) | `3.24.x` | Runtime schema validation for forms, APIs, and Server Actions |
| **Theming** | [next-themes](https://github.com/pacocoursey/next-themes) | `0.4.x` | Flash-free Dark/Light/System theme provider |
| **Date Utilities** | [date-fns](https://date-fns.org/) | `4.1.x` | Date arithmetic and formatting |

---

## 3. System Architecture & Data Flow

```
                                 ┌─────────────────────────────────┐
                                 │    Client Browser / Mobile      │
                                 └────────────────┬────────────────┘
                                                  │
                                                  ▼
                                 ┌─────────────────────────────────┐
                                 │   Next.js 15 App Router Edge    │
                                 └────────┬───────────────┬────────┘
                                          │               │
                     ┌────────────────────┴──┐         ┌──┴────────────────────┐
                     │ Public Reader Portal  │         │   Writer Studio CMS   │
                     │  - SSR / SSG Articles │         │  - Draggable Resizer  │
                     │  - Instant Search     │         │  - Tiptap & Shiki     │
                     │  - Claps & Comments   │         │  - Post Lifecycles    │
                     │  - Activity Bell      │         │  - Telemetry Reports  │
                     └────────────┬──────────┘         └──┬────────────────────┘
                                  │                       │
                                  └───────────┬───────────┘
                                              │
                                              ▼
                                 ┌─────────────────────────────────┐
                                 │   Prisma ORM Query Client       │
                                 └────────┬───────────────┬────────┘
                                          │               │
                         ┌────────────────┴──┐         ┌──┴────────────────────┐
                         │ Pooled Connection │         │   Direct Connection   │
                         │ (Runtime Queries) │         │ (Migrations / Seeds)  │
                         └────────┬──────────┘         └──┬────────────────────┘
                                  │                       │
                                  └───────────┬───────────┘
                                              ▼
                                 ┌─────────────────────────────────┐
                                 │    Neon PostgreSQL Database     │
                                 └─────────────────────────────────┘
```

### Rendering Breakdown:
1. **Server Components (Default)**: Articles, section homepages, archive lists, and static informational pages render on the server, streaming raw HTML with zero extra client JS.
2. **Client Components (`"use client"`)**: Isolated specifically to interactive islands (Tiptap Editor, Studio Split Resizer, Notification Bell dropdown, Reader Reaction triggers).
3. **Server Actions (`app/actions/*`)**: Mutative database operations (e.g., publishing posts, posting comments, liking articles) invoke server functions directly with automated Next.js cache revalidation via `revalidatePath()`.

---

## 4. Database Architecture & Complete Prisma Schema

The data layer uses **Neon PostgreSQL** configured with both a pooled connection (`DATABASE_URL`) for serverless app execution and a direct compute connection (`DIRECT_URL`) for Prisma migrations and seeding.

### Core Data Models:

```prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}

generator client {
  provider = "prisma-client-js"
}

enum Role {
  USER
  ADMIN
}

enum PostStatus {
  DRAFT
  REVIEW
  SCHEDULED
  PUBLISHED
  ARCHIVED
}

enum ContentType {
  ARTICLE
  ESSAY
  TUTORIAL
  GUIDE
  NOTE
  POEM
  SHAYARI
  QUOTE
  SHORT_STORY
  MICROFICTION
  SHORT_PROSE
}

enum CommentStatus {
  PENDING
  APPROVED
  REJECTED
  SPAM
  DELETED
}

model User {
  id                 String             @id @default(cuid())
  name               String?
  email              String?            @unique
  emailVerified      DateTime?
  image              String?
  passwordHash       String?
  role               Role               @default(USER)
  createdAt          DateTime           @default(now())
  updatedAt          DateTime           @updatedAt

  accounts           Account[]
  sessions           Session[]
  profile            Profile?
  posts              Post[]             @relation("AuthorPosts")
  likes              Like[]
  bookmarks          Bookmark[]
  history            ReadingHistory[]
  comments           Comment[]
  commentLikes       CommentLike[]
  notifications      Notification[]     @relation("UserNotifications")
  actorNotifications Notification[]     @relation("ActorNotifications")
  views              PostView[]

  @@map("users")
}

model Post {
  id             String         @id @default(cuid())
  title          String
  slug           String         @unique
  content        String         @db.Text
  excerpt        String?        @db.Text
  coverImage     String?
  status         PostStatus     @default(DRAFT)
  contentType    ContentType    @default(ARTICLE)
  readingTime    Int            @default(1)
  viewsCount     Int            @default(0)
  likesCount     Int            @default(0)
  commentsCount  Int            @default(0)
  publishedAt    DateTime?
  scheduledFor   DateTime?
  createdAt      DateTime       @default(now())
  updatedAt      DateTime       @updatedAt

  authorId       String
  author         User           @relation("AuthorPosts", fields: [authorId], references: [id], onDelete: Cascade)

  categoryId     String?
  category       Category?      @relation(fields: [categoryId], references: [id], onDelete: SetNull)

  tags           PostTag[]
  comments       Comment[]
  likes          Like[]
  bookmarks      Bookmark[]
  history        ReadingHistory[]
  views          PostView[]

  @@index([slug])
  @@index([status, publishedAt])
  @@map("posts")
}

model Category {
  id          String   @id @default(cuid())
  name        String   @unique
  slug        String   @unique
  description String?
  posts       Post[]

  @@map("categories")
}

model Tag {
  id    String    @id @default(cuid())
  name  String    @unique
  slug  String    @unique
  posts PostTag[]

  @@map("tags")
}

model PostTag {
  postId String
  tagId  String
  post   Post   @relation(fields: [postId], references: [id], onDelete: Cascade)
  tag    Tag    @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@id([postId, tagId])
  @@map("post_tags")
}

model Comment {
  id        String        @id @default(cuid())
  content   String        @db.Text
  status    CommentStatus @default(APPROVED)
  createdAt DateTime      @default(now())
  updatedAt DateTime      @updatedAt

  postId    String
  post      Post          @relation(fields: [postId], references: [id], onDelete: Cascade)

  userId    String
  user      User          @relation(fields: [userId], references: [id], onDelete: Cascade)

  parentId  String?
  parent    Comment?      @relation("CommentReplies", fields: [parentId], references: [id], onDelete: Cascade)
  replies   Comment[]     @relation("CommentReplies")

  likes     CommentLike[]

  @@map("comments")
}

model Like {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  postId    String
  userId    String
  post      Post     @relation(fields: [postId], references: [id], onDelete: Cascade)
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([postId, userId])
  @@map("likes")
}

model Bookmark {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  postId    String
  userId    String
  post      Post     @relation(fields: [postId], references: [id], onDelete: Cascade)
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([postId, userId])
  @@map("bookmarks")
}

model Notification {
  id        String   @id @default(cuid())
  type      String
  read      Boolean  @default(false)
  createdAt DateTime @default(now())

  userId    String
  user      User     @relation("UserNotifications", fields: [userId], references: [id], onDelete: Cascade)

  actorId   String?
  actor     User?    @relation("ActorNotifications", fields: [actorId], references: [id], onDelete: SetNull)

  postId    String?
  commentId String?

  @@map("notifications")
}
```

---

## 5. Writer Studio CMS (Authoring Environment)

The **Writer Studio** (`/studio`) is a dedicated author workspace built for high-throughput editorial writing.

```
┌────────────────────────────────────────────────────────────────────────┐
│ StudioHeader (Brand, Write Button, Search, Notifications, Toggle Icon) │
├─────────────────┬───┬──────────────────────────────────────────────────┤
│                 │   │                                                  │
│  StudioSidebar  │ ░ │               Main Studio Workspace              │
│  (Nav Links,    │ ░ │  - Tiptap Rich-Text WYSIWYG & MDX Editor         │
│   Drafts,       │ ░ │  - Shiki Multi-Language Code Highlighting        │
│   Categories,   │ ░ │  - Real-Time Reading Duration Computation        │
│   Taxonomy)     │ ░ │  - Post Status Transitions (Draft -> Publish)    │
│                 │   │                                                  │
└─────────────────┴───┴──────────────────────────────────────────────────┘
                    ▲
             LeetCode-Style
             Draggable Gutter
```

### Key CMS Capabilities:
1. **LeetCode-Style Free-Flow Draggable Resizer**:
   - Resizable horizontal divider gutter with cursor `col-resize`.
   - Free dragging from left to right between `180px` and `460px`.
   - Active drag flags disabling transitions during movement for 60fps responsiveness.
   - Threshold snap-collapse when dragged under `90px`.
   - Double-click to toggle/reset to `260px` default.
   - Persistent width stored in browser `localStorage`.
2. **Single Icon Toggle**:
   - Single top header icon button (`PanelLeftClose` / `PanelLeftOpen`) without text clutter.
3. **Tiptap + Shiki Rich-Text Engine**:
   - Block formatting (H1, H2, H3, Blockquotes, Ordered/Unordered Lists).
   - Code blocks with syntax highlighting across 30+ languages via Lowlight & Shiki.
   - Dynamic reading time estimator (`Math.ceil(words / 200)`).
   - In-line image uploading with captioning and alt tags.
4. **Editorial Lifecycle Tracking**:
   - `DRAFT` ➔ `REVIEW` ➔ `SCHEDULED` ➔ `PUBLISHED` ➔ `ARCHIVED`.

---

## 6. Reader Experience & Editorial Design

- **Discovery Sections**: Dedicated portals for `/technology`, `/science`, `/coding`, `/ideas`, `/creative`, and `/notes`.
- **Instant Search Engine**: Dynamic `/search` route with client-side fuzzy searching across article titles, excerpts, tags, and categories.
- **Fluid Reading Experience**: Table of contents auto-generation, reading duration badges, responsive typography scale, and image zoom.
- **Theming**: Dark, Light, and System themes powered by `next-themes` and Tailwind CSS v4 variables with zero layout shifts.

---

## 7. Activity Feeds & Dual Timestamp Engine

All notification feeds, activity modals, and comment threads use a dual-timestamp format:

### Relative Time Calculation (`lib/utils.ts`):
- `< 45 seconds`: *"a moment ago"*
- `< 45 minutes`: *"X mins ago"*
- `< 22 hours`: *"X hours ago"*
- `< 26 days`: *"X days ago"*
- `> 26 days`: Formatted date (e.g., *"Oct 1, 2026"*)

```typescript
export function formatRelativeTime(date: Date | string | number): string {
  const d = new Date(date);
  const now = new Date();
  const diffInSeconds = Math.floor((now.getTime() - d.getTime()) / 1000);
  
  if (diffInSeconds < 45) return "a moment ago";
  if (diffInSeconds < 2700) return `${Math.max(1, Math.round(diffInSeconds / 60))} mins ago`;
  if (diffInSeconds < 79200) return `${Math.round(diffInSeconds / 3600)} hours ago`;
  if (diffInSeconds < 2246400) return `${Math.round(diffInSeconds / 86400)} days ago`;
  return d.toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric" });
}

export function formatDateTime(date: Date | string | number): string {
  return new Date(date).toLocaleString("en-US", {
    month: "short",
    day: "numeric",
    year: "numeric",
    hour: "numeric",
    minute: "2-digit",
    hour12: true,
  });
}
```

### Notification Center:
- **Unread Counter Badge**: Shows live count of pending interactions.
- **Batch Modals**: Combines multiple likes/claps on an article (e.g. *"Alex and 4 others clapped"*), with an interactive list of all interactors and their timestamps.
- **Optimistic State Updates**: Instantly marks notifications as read without whole-page refreshes.

---

## 8. Authentication, RBAC & Security Model

Authentication is powered by **Auth.js v5 (NextAuth.js)** configured in `lib/auth.ts`:

- **Credentials Provider**: Authenticates using email and password, verified via `bcryptjs.compare()` against stored `passwordHash`.
- **RBAC**:
  - `USER`: Can read, like, bookmark, comment, and edit personal profile.
  - `ADMIN`: Full access to the `/studio` routes, post authoring, comment moderation, and analytics.
- **Route Guarding**: Next.js middleware protects `/studio/*` and redirects non-admin users to `/login`.
- **SQL & XSS Protection**: Parameterized queries via Prisma and input sanitization via Zod validation.

---

## 9. REST API Endpoints & Server Actions

### REST API Handlers (`app/api/*`):
* `GET /api/search?q={query}`: Fuzzy search across posts, categories, and tags.
* `GET /api/profile/check-username?username={name}`: Verifies username availability.
* `GET /api/users/mentionable`: Returns lightweight user list for `@mentions`.

### Server Actions (`app/actions/*`):
* **Post Actions (`posts.ts`)**:
  * `createPost(data)`: Creates a new post in `DRAFT` state.
  * `updatePost(id, data)`: Modifies post content, cover image, category, and tags.
  * `publishPost(id)`: Sets post status to `PUBLISHED` and updates `publishedAt`.
  * `schedulePost(id, scheduledDate)`: Sets status to `SCHEDULED`.
  * `deletePost(id)`: Permanently deletes a post and cascades relations.
* **Reader Actions (`reactions.ts`)**:
  * `toggleLike(postId)`: Increments/decrements like counter.
  * `toggleBookmark(postId)`: Adds/removes post from personal library.
* **Comment Actions (`comments.ts`)**:
  * `createComment(postId, content, parentId)`: Submits reader comments or nested replies.
  * `moderateComment(commentId, status)`: Approves, rejects, or flags comments as spam.

---

## 10. Local Development, Seeding & Deployment

### Quick Start:

```bash
# 1. Clone repository
git clone https://github.com/pathakpk7/pathakpk7_blog.git
cd pathakpk7_blog

# 2. Install dependencies
npm install

# 3. Setup environment variables
cp .env.example .env.local

# 4. Synchronize database schema
npm run db:push

# 5. Seed categories, tags, sample posts, and admin account
npm run db:seed

# 6. Start local development server with Turbopack
npm run dev
```

### Production Deployment (Vercel):
1. Import repository at [vercel.com/new](https://vercel.com/new).
2. Add environment variables in **Project Settings -> Environment Variables**.
3. Deploy! Vercel automatically runs `npm run build` (`prisma generate && next build`).

---

## 11. Environment Variables Reference

| Variable | Required | Description | Example |
| :--- | :---: | :--- | :--- |
| `DATABASE_URL` | **Yes** | Connection-pooled database URL for runtime app queries | `postgresql://user:pass@ep-pooler.neon.tech/neondb?sslmode=require` |
| `DIRECT_URL` | **Yes** | Direct connection URL for Prisma CLI migrations & seeds | `postgresql://user:pass@ep-direct.neon.tech/neondb?sslmode=require` |
| `AUTH_SECRET` | **Yes** | 32+ character random string for signing JWT tokens | `openssl rand -base64 32` |
| `AUTH_URL` | **Yes** | Public canonical URL of your website | `https://thepathak.tech` *(or `http://localhost:3000`)* |
| `AUTH_TRUST_HOST` | **Yes** | Set to `true` when deployed behind reverse proxies / Vercel | `true` |
| `AUTH_GOOGLE_ID` | *No* | Google OAuth Client ID | `client-id.apps.googleusercontent.com` |
| `AUTH_GOOGLE_SECRET` | *No* | Google OAuth Client Secret | `GOCSPX-secret` |
| `AUTH_GITHUB_ID` | *No* | GitHub OAuth Client ID | `Iv1.xxxxxxxxxxxx` |
| `AUTH_GITHUB_SECRET`| *No* | GitHub OAuth Client Secret | `github-client-secret` |

---

<div align="center">
  <sub>© 2026 <strong>ThePathak.tech</strong> • Built by <a href="https://www.prasoonpathak7.me/">Prasoon Pathak</a> • Licensed under MIT</sub>
</div>
