# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude generates and iteratively edits files in a virtual filesystem, with results rendered in an isolated iframe.

## Commands

```bash
npm run setup        # Install deps + initialize SQLite database (run once)
npm run dev          # Start Next.js dev server (Turbopack)
npm run dev:daemon   # Start dev server in background, logs to logs.txt
npm run build        # Production build
npm test             # Run Vitest unit tests
npm run lint         # ESLint
npm run db:reset     # Reset SQLite database
```

**Environment variables** (create `.env`):
- `ANTHROPIC_API_KEY` — required for real AI responses; falls back to `MockLanguageModel` if absent
- `JWT_SECRET` — session signing key (defaults to `"development-secret-key"`)

## Architecture

### Request Flow

1. User sends a message → `ChatContext` (`src/lib/contexts/chat-context.tsx`) calls `POST /api/chat`
2. `/api/chat/route.ts` deserializes the `VirtualFileSystem` from the request, streams a response via Vercel AI SDK (`streamText`), executes file-operation tools, then persists the final filesystem + messages to SQLite via Prisma
3. Tool results (`str_replace_editor`, `file_manager`) are forwarded back to the client through `FileSystemContext` callbacks, which update the in-memory `VirtualFileSystem`
4. `PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) detects filesystem changes, triggers Babel transpilation + importmap generation (`src/lib/transform/jsx-transformer.ts`), and injects the result into an iframe

### Key Layers

| Layer | Location | Responsibility |
|-------|----------|---------------|
| AI API route | `src/app/api/chat/route.ts` | Stream Claude responses, execute file tools, persist to DB |
| Virtual FS | `src/lib/file-system.ts` | In-memory file tree with serialization; no disk I/O |
| AI Tools | `src/lib/tools/str-replace.ts`, `file-manager.ts` | Tool schemas + handlers for `str_replace_editor` and `file_manager` |
| Transform | `src/lib/transform/jsx-transformer.ts` | Babel (JSX/TS) transpilation + esm.sh importmap for browser preview |
| AI Provider | `src/lib/provider.ts` | Selects Anthropic or `MockLanguageModel` based on env |
| State | `src/lib/contexts/` | `ChatContext` (messages, submission), `FileSystemContext` (file ops + tool callbacks) |
| Persistence | `src/actions/`, `prisma/schema.prisma` | JWT auth (server-only via `src/lib/auth.ts`), Prisma/SQLite for Users + Projects |
| UI | `src/components/` | Chat, Monaco code editor, FileTree, Radix UI primitives |

### Virtual Filesystem

`VirtualFileSystem` is the central data model. It is serialized to JSON and passed in every chat request so the server can reconstruct and modify it. After the stream finishes, the updated filesystem is saved to the `Project.data` column. The client and server always operate on deserialized copies — there is no shared mutable state.

### Preview Isolation

`PreviewFrame` runs inside an `<iframe>`. JSX files are transpiled in-browser via Babel Standalone; npm imports are resolved through CDN importmaps pointing at `esm.sh`. This means no bundler runs on the server for previews.

### AI Model

The route uses `claude-haiku-4-5` with prompt caching (`cacheControl: "ephemeral"`) on the system prompt. The system prompt lives in `src/lib/prompts/generation.tsx`.

## Database Schema

For the authoritative database structure — models, fields, relations, and constraints — always refer to `prisma/schema.prisma`. Do not infer schema details from application code alone; the schema file is the single source of truth.

Currently defined models: `User`, `Project` (SQLite via Prisma ORM).

## Code Style

Use comments sparingly. Only add a comment when the **why** is non-obvious — a hidden constraint, a subtle invariant, or a workaround for a specific bug. Do not comment what the code does.

## Tech Stack

- **Next.js 15** (App Router, Turbopack, React 19, TypeScript 5)
- **Vercel AI SDK** (`ai` + `@ai-sdk/anthropic`) for streaming + tool use
- **Prisma** ORM with SQLite (`prisma/schema.prisma`: `User`, `Project`)
- **Monaco Editor** for code editing
- **Tailwind CSS v4** + **Radix UI** for UI
- **Babel Standalone** (browser-side) for JSX transpilation
- **Vitest** for unit tests
