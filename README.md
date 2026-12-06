# Inkmesh: Backend Microservices

**The NestJS microservices behind Inkmesh, a real-time collaborative fiction-writing platform. They hold the business logic, the PostgreSQL data layer (Drizzle ORM), Google Drive storage and in-memory caching for live editing sessions.**

![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-C5F74F?logo=drizzle&logoColor=black)
![Google Drive API](https://img.shields.io/badge/Google_Drive_API-4285F4?logo=googledrive&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?logo=pnpm&logoColor=white)

> **Inkmesh is a full-stack project split across four repositories:**
> [client](https://github.com/FenrisuIven/client_inkmesh) · [api](https://github.com/FenrisuIven/api_inkmesh) · **services** (this repo) · [contracts](https://github.com/FenrisuIven/contracts_inkmesh)

---

## Highlights

- **Six microservices on TCP transport:** documents, projects, drafts, users, characters and chat rooms. Each one listens on its own port and answers message patterns (`@MessagePattern`) sent from the API gateway.
- **Write-behind caching for real-time editing:**
  - **Drafts** are kept in memory as Quill Deltas. Incoming edits are merged in with `Delta.compose`, and a scheduled job saves changed drafts to PostgreSQL **every 10 seconds**.
  - **Documents** open an editing session cached in memory. Changed sessions are saved to **Google Drive every 5 minutes**, and idle sessions are cleared out of memory.
  - The result is fast edits without a database or Drive call on every keystroke.
- **Automatic chat archiving:** a scheduled job archives a project's chat room after 15 minutes of inactivity, and a new room is created for the next conversation.
- **Clean data layer:**
  - repository pattern with a shared `BaseRepository`
  - PostgreSQL **schemas** for each domain (`projects`, `characters`, `chats`, `junctions`, `users`)
  - many-to-many link tables and a `project_role` enum (Owner / Moderator / Writer)
  - versioned SQL migrations with **drizzle-kit**
- **Cloud storage:** the Google Drive API (OAuth2 with a refresh token) stores document content and character images in a folder per project or character.
- **Consistent error handling:** a global RPC exception filter sends errors back to the gateway in one standard format.
- **Database docs:** a DBML schema diagram is generated from the Drizzle schema.

## Services

| Service | Port | Responsibility |
|---|---|---|
| Documents | 4002 | Create documents, cache editing sessions, apply diff-based sync, save to Google Drive |
| Projects | 4003 | Projects, membership, linking characters to projects |
| Drafts | 4004 | Shared real-time draft: Delta merging in memory and regular saves to the database |
| Users | 4005 | Sync Auth0 users, look up members, check project roles |
| Characters | 4006 | Character CRUD, visibility, image galleries on Google Drive |
| Chat Rooms | 4007 | Message history, active and archived rooms, auto-archiving |

## Data Model

Main entities: **Project**, **Member**, **Document** (with story time period and before/after ordering), **Draft** and **DraftChunk**, **Character**, **ChatRoom**, **Message**. Junction tables link projects to members, characters and documents.

## Tech Stack

| Category | Technologies |
|---|---|
| Framework | NestJS 11 microservices (TCP transport), TypeScript |
| Database | PostgreSQL, Drizzle ORM, drizzle-kit migrations, drizzle-dbml-generator |
| Scheduling | `@nestjs/schedule` (cron jobs for saving and archiving) |
| Storage | Google Drive API (`googleapis`, `google-auth-library`) |
| Real-time data | quill-delta |
| Tooling | ESLint, Prettier, Jest, pnpm workspaces |

## Getting Started

This package is part of a **pnpm workspace** with `@inkmesh/contracts`.

```bash
pnpm install
pnpm start:dev        # starts all six services
```

### Environment variables

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, `GOOGLE_REFRESH_TOKEN` | Google Drive OAuth2 credentials |
| `GOOGLE_DRIVE_FOLDER_ID` | Root Drive folder for project files |

Migrations are in `drizzle/` and are applied with drizzle-kit, or with the `src/db/migrate.ts` script.

## Author

**[Alona Mostova](https://github.com/FenrisuIven)**, Full-Stack Web Developer <!-- TODO: add your name and LinkedIn / portfolio link -->
