# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run setup` — one-time install + `prisma generate` + `prisma migrate dev`. Run before first `dev`.
- `npm run dev` — Next 15 with Turbopack on port 3000.
- `npm run dev:daemon` — same, backgrounded with output to `logs.txt`.
- `npm run build` / `npm start` — production build / serve.
- `npm run lint` — `next lint` (extends `next` config).
- `npm test` — Vitest (jsdom). Run a single file: `npx vitest run src/lib/__tests__/file-system.test.ts`. Filter by name: `npx vitest -t "creates a file"`.
- `npm run db:reset` — `prisma migrate reset --force` (drops the SQLite db).
- **Do not run `npm audit fix`** — deps are pinned to compatible versions; bumping breaks the app (see [README.md:26](README.md#L26)).

## Environment

- `ANTHROPIC_API_KEY` is optional. If missing or equal to `your-api-key-here`, [src/lib/provider.ts](src/lib/provider.ts) falls back to `MockLanguageModel`, which streams canned `counter` / `form` / `card` components. Real provider model is `claude-haiku-4-5`.
- `JWT_SECRET` defaults to `"development-secret-key"` in [src/lib/auth.ts:6-8](src/lib/auth.ts#L6-L8) — set it for any non-local deployment.
- Node 25+ requires the [node-compat.cjs](node-compat.cjs) shim (loaded from [next.config.ts](next.config.ts)) to delete the experimental `globalThis.localStorage` so SSR `typeof localStorage === "undefined"` checks behave.

## Architecture

This is an AI-driven React component generator. Nothing the AI writes ever touches disk — files live in an in-memory virtual file system, are persisted as JSON on the `Project` row, and are rendered in a sandboxed iframe via Babel + import maps.

### The generation loop

1. [src/components/chat/ChatInterface.tsx](src/components/chat/ChatInterface.tsx) uses `@ai-sdk/react`'s `useChat` (wired in [src/lib/contexts/chat-context.tsx](src/lib/contexts/chat-context.tsx)) and POSTs to [src/app/api/chat/route.ts](src/app/api/chat/route.ts) with `{ messages, files: fileSystem.serialize(), projectId }`.
2. The route reconstructs a `VirtualFileSystem`, prepends [src/lib/prompts/generation.tsx](src/lib/prompts/generation.tsx) as the system message (with Anthropic ephemeral cache control), and calls `streamText` with two tools:
   - `str_replace_editor` ([src/lib/tools/str-replace.ts](src/lib/tools/str-replace.ts)) — Anthropic-style `view`/`create`/`str_replace`/`insert` operations on the VFS.
   - `file_manager` ([src/lib/tools/file-manager.ts](src/lib/tools/file-manager.ts)) — `rename` / `delete`.
3. `maxSteps` is **40 for the real model, 4 for the mock** to prevent the canned stream from looping.
4. `onToolCall` in the chat context replays each tool call against the **client-side** VFS via `handleToolCall` in [src/lib/contexts/file-system-context.tsx](src/lib/contexts/file-system-context.tsx), so the editor / preview update live as the model streams.
5. `onFinish` writes the new `messages` and serialized VFS back to the `Project` row — but only if `projectId` is set **and** the user has a session.

### The two file systems

There is one `VirtualFileSystem` class ([src/lib/file-system.ts](src/lib/file-system.ts)) instantiated independently on the server (per request) and on the client (per `FileSystemProvider`). They stay in sync because every tool call is executed in both places. `serialize()` / `deserializeFromNodes()` is the wire format. The server-side instance is throwaway; the canonical state lives on the client until `onFinish` flushes it to Prisma.

### Preview pipeline

[src/components/preview/PreviewFrame.tsx](src/components/preview/PreviewFrame.tsx) calls [createImportMap](src/lib/transform/jsx-transformer.ts) on every refresh, which:

- Picks an entry point (`/App.jsx` preferred; falls back to `App.tsx`, `index.jsx`, `/src/App.jsx`, then any `.jsx`/`.tsx`).
- Runs each `.js{,x}` / `.ts{,x}` file through `@babel/standalone` with the `react` (automatic runtime) and `typescript` presets.
- Wraps each transformed module in a `Blob` URL and registers it in an import map under every alias the model might use: absolute path, no-leading-slash, `@/...`, with and without extension.
- Resolves bare imports (anything not starting with `.`, `/`, or `@/`) to `https://esm.sh/<pkg>`. React itself is pinned to `esm.sh/react@19`.
- Generates placeholder modules for unresolved local imports so a half-written project still renders.
- Inlines `.css` imports as collected `<style>` blocks (Tailwind itself is loaded via `cdn.tailwindcss.com`, not the project's PostCSS).
- The HTML is dropped into the iframe via `srcdoc` with `sandbox="allow-scripts allow-same-origin allow-forms"` (same-origin is required for the import map blob URLs to load).

The `@/` alias the LLM is told to use (see generation prompt) is purely a preview-pipeline convention — it maps to root, **not** to `/src/` like the Next app does.

### Auth & persistence

- Sessions are JWTs (`jose`) in an httpOnly cookie. [src/lib/auth.ts](src/lib/auth.ts) exposes `createSession` / `getSession` (server components) and `verifySession` (Edge middleware).
- [src/middleware.ts](src/middleware.ts) only gates `/api/projects` and `/api/filesystem` — note that `/api/chat` is **not** protected; it just no-ops the persistence step when there's no session.
- Prisma schema ([prisma/schema.prisma](prisma/schema.prisma)) is intentionally minimal: `User`, and `Project` whose `messages` and `data` are stringified JSON. The generated client is emitted to **`src/generated/prisma`** (not `node_modules`), so import it as `@/generated/prisma`.
- Anonymous users get the same UI but their work is mirrored to `sessionStorage` by [src/lib/anon-work-tracker.ts](src/lib/anon-work-tracker.ts); on sign-up/sign-in the client can hand that state to a freshly created project.
- `/` ([src/app/page.tsx](src/app/page.tsx)) redirects authed users to their most recent project, creating an empty one if none exists. `/[projectId]` redirects unauthed users to `/`.

## Conventions

- TypeScript path alias: `@/*` → `./src/*` ([tsconfig.json](tsconfig.json)).
- shadcn/ui (`new-york` style, `neutral` base, lucide icons) — see [components.json](components.json). Add new primitives under [src/components/ui/](src/components/ui/).
- Tests live in `__tests__` folders next to their subject and use `@testing-library/react` under jsdom — see [vitest.config.mts](vitest.config.mts).
- The generation prompt includes a "debug mode" line that tells the model to follow user instructions verbatim. Be aware when modifying it.
