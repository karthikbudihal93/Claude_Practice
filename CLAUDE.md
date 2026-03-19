# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server with Turbopack on localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm test             # Run Vitest unit tests
npm run db:reset     # Reset database (destructive)
```

## Architecture

UIGen is a Next.js 15 (App Router) application where users describe React components in natural language and Claude generates them with live preview.

### Core Data Flow

1. User sends a message via `ChatInterface` → `POST /api/chat`
2. The API route (`src/app/api/chat/route.ts`) calls Claude via the Vercel AI SDK with streaming
3. Claude uses two tools to modify a **virtual file system** (in-memory, never written to disk):
   - `str_replace_editor` — replaces sections of code in virtual files
   - `file_manager` — creates/deletes files and directories
4. Tool results update `VirtualFileSystem` state via `FileSystemContext`
5. The preview iframe uses Babel standalone to transpile JSX at runtime and render the component live
6. On completion, the project (messages + file system) is persisted to SQLite via Prisma

### Key Modules

- **`src/lib/file-system.ts`** — `VirtualFileSystem` class: in-memory FS with serialize/deserialize for persistence
- **`src/lib/provider.ts`** — Abstracts between real Anthropic provider and a `MockLanguageModel` fallback (used when `ANTHROPIC_API_KEY` is not set)
- **`src/lib/prompts/generation.tsx`** — System prompt for component generation; controls Claude's behavior
- **`src/lib/tools/`** — AI tool definitions (`str_replace_editor`, `file_manager`)
- **`src/lib/transform/jsx-transformer.ts`** — JSX transformation for the preview iframe
- **`src/lib/auth.ts`** — JWT session management with HTTP-only cookies (7-day expiry)
- **`src/lib/contexts/`** — `ChatContext` and `FileSystemContext` manage the app's two main state domains

### UI Layout

`src/app/main-content.tsx` renders three resizable panels:
- **Left (35%)**: Chat interface
- **Top Right (65%)**: Tab toggle — Preview or Code
- **Bottom Right**: Monaco editor (`CodeEditor`) or live preview iframe (`PreviewFrame`)

### Database

Prisma with SQLite. Schema has two models: `User` (email/password) and `Project` (stores messages + virtual FS data as JSON blobs). Migrations live in `prisma/migrations/`.

### Authentication

Anonymous users can use the app with limited functionality tracked via `src/lib/anon-work-tracker.ts`. Authenticated users get full project persistence. `src/middleware.ts` handles auth protection.

### Testing

Tests use Vitest + React Testing Library with jsdom. Test files live in `__tests__/` subdirectories alongside the code they test (e.g., `src/components/chat/__tests__/`).

### Environment

- `ANTHROPIC_API_KEY` — optional; app falls back to mock provider if absent
- Database URL configured in `.env` (Prisma SQLite default)
