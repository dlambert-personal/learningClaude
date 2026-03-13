# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # Initial setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server with Turbopack (http://localhost:3000)
npm run build        # Production build
npm run test         # Run Vitest unit tests
npm run test -- --reporter=verbose  # Run tests with verbose output
npm run db:reset     # Reset the SQLite database
```

**Environment:** Add `ANTHROPIC_API_KEY` to `.env` for real AI generation. Without it, the app runs in mock mode returning static code.

## Architecture

UIGen is an AI-powered React component generator. Users describe components in chat; Claude generates code into a virtual file system with a live iframe preview.

### Request Flow

1. User sends a message via `ChatContext` → POST to `/api/chat`
2. The API route streams responses using Vercel AI SDK (`streamText`) with two tools:
   - `str_replace_editor` — creates and edits files in the virtual file system
   - `file_manager` — renames/deletes files
3. Tool call results flow back to the client and are handled by `FileSystemContext`, which updates in-memory state
4. `PreviewFrame` picks up file system changes, transforms JSX via Babel standalone, and renders in an iframe (using esm.sh for React CDN imports)
5. On finish, if authenticated, the entire chat history + serialized file system are persisted to SQLite via Prisma

### Key Abstractions

**VirtualFileSystem** (`src/lib/file-system.ts`) — In-memory tree with no disk I/O. Serializes to/from a flat `Record<string, FileNode>` for API transport and database storage.

**FileSystemContext** (`src/lib/contexts/file-system-context.tsx`) — React context wrapping `VirtualFileSystem`. Handles tool call results from the AI stream and exposes file CRUD to components.

**ChatContext** (`src/lib/contexts/chat-context.tsx`) — Wraps the Vercel AI SDK `useChat` hook, bridging streaming state and the file system context.

**Provider** (`src/lib/provider.ts`) — Returns the Anthropic language model (claude-haiku-4-5) if `ANTHROPIC_API_KEY` is set, otherwise a mock provider.

**JSX Transformer** (`src/lib/transform/jsx-transformer.ts`) — Babel standalone transforms component code to browser-runnable JS for the preview iframe.

### Auth

JWT sessions via httpOnly cookies (`src/lib/auth.ts`). Middleware at `src/middleware.ts` protects `/api/projects` and `/api/filesystem`. Anonymous users can use the app without signing up; their session is transient.

### Database

Prisma with SQLite (`prisma/schema.prisma`). Two models:
- `User` — email + bcrypt password
- `Project` — `messages` (JSON string of chat history) + `data` (JSON string of serialized file system)

### Path Aliases

`@/*` resolves to `./src/*` (configured in `tsconfig.json`).
