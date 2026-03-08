# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (uses Turbopack)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/lib/__tests__/file-system.test.ts

# Reset database
npm run db:reset
```

Dev server runs at http://localhost:3000. Requires `NODE_OPTIONS='--require ./node-compat.cjs'` (handled by scripts).

## Environment

Copy `.env` and set `ANTHROPIC_API_KEY`. Without it, a `MockLanguageModel` is used that returns static hardcoded component code instead of calling Claude.

## Architecture

UIGen is a Next.js 15 (App Router) application where users describe React components in a chat, and an AI generates them with live preview — all without writing files to disk.

### Data flow

1. **User sends chat message** → `ChatContext` (`src/lib/contexts/chat-context.tsx`) calls Vercel AI SDK's `useChat`, which POSTs to `/api/chat`
2. **API route** (`src/app/api/chat/route.ts`) streams back a response from Claude (or mock), using two tools:
   - `str_replace_editor` — create/str_replace/insert operations on files
   - `file_manager` — rename/delete files
3. **Tool calls** are streamed back to the client and handled by `FileSystemContext.handleToolCall` (`src/lib/contexts/file-system-context.tsx`), which mutates the in-memory `VirtualFileSystem`
4. **PreviewFrame** (`src/components/preview/PreviewFrame.tsx`) watches `refreshTrigger` and rebuilds the iframe's `srcdoc` whenever files change, using `createImportMap` + `createPreviewHTML` from the JSX transformer

### Virtual File System

`VirtualFileSystem` (`src/lib/file-system.ts`) is an in-memory tree of `FileNode` objects (file or directory). It has no disk I/O. It serializes to/from plain objects for sending over the wire and storing in the DB.

### Live Preview

`src/lib/transform/jsx-transformer.ts` uses `@babel/standalone` to transpile JSX/TSX on the client. It builds an import map with blob URLs for each file, plus entries for third-party packages via `esm.sh`. The preview iframe includes Tailwind CSS via CDN and renders the entry component (prefers `/App.jsx`).

### Persistence

The database schema is defined in `prisma/schema.prisma` — reference it whenever you need to understand the structure of data stored in the database. Generated client output is at `src/generated/prisma`.

- `Project` model stores `messages` (JSON string) and `data` (serialized VirtualFileSystem as JSON string)
- Projects are only saved when a user is authenticated. Anonymous work is tracked in `sessionStorage` via `src/lib/anon-work-tracker.ts` and can be saved after sign-up

### Auth

JWT-based session auth (`src/lib/auth.ts`) using `jose`. Tokens stored as HttpOnly cookies (`auth-token`). Middleware at `src/middleware.ts` verifies sessions. Passwords hashed with bcrypt.

### AI Provider

`src/lib/provider.ts` exports `getLanguageModel()`: uses `claude-haiku-4-5` via `@ai-sdk/anthropic` when `ANTHROPIC_API_KEY` is set, otherwise falls back to `MockLanguageModel` which streams static component code without any API call.

### Layout

`src/app/main-content.tsx` is the main client component: a resizable split pane with chat on the left and Preview/Code tabs on the right. It wraps everything in `FileSystemProvider` then `ChatProvider`.

- `/` — home page, anonymous users can start immediately
- `/[projectId]` — loads a saved project (requires auth, redirects to `/` otherwise)

### Key directories

- `src/actions/` — Next.js server actions for project CRUD
- `src/components/chat/` — `ChatInterface`, `MessageList`, `MessageInput`, `MarkdownRenderer`
- `src/components/editor/` — `FileTree`, `CodeEditor` (Monaco)
- `src/components/preview/` — `PreviewFrame`
- `src/lib/tools/` — Vercel AI SDK tool definitions (`str-replace.ts`, `file-manager.ts`)
- `src/lib/prompts/` — system prompt for component generation

## Code Style

Use comments sparingly. Only comment complex or non-obvious code.

### Testing

Vitest with jsdom + React Testing Library. Tests live in `__tests__` directories co-located with source. Path aliases (`@/`) work via `vite-tsconfig-paths`.
