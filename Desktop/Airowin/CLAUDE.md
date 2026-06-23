# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo structure

Airowin is a monorepo with two independent workspaces — each has its own `package.json`, `node_modules`, and build pipeline:

- `client/` — React 19 + Vite 7 + TypeScript frontend
- `server/` — Express 5 + TypeScript REST API, deployed to Google Cloud Run

All npm commands must be run from the relevant workspace directory (`cd client` or `cd server`), not from the repo root.

**Default rule: do not touch the server unless the task explicitly requires it.**

## Commands

### Client (`cd client`)

```
npm run dev          # Vite dev server with HMR
npm run build        # tsc + vite build
npm run lint         # ESLint
npm run preview      # Preview production build
```

### Server (`cd server`)

```
npm run dev          # tsx watch mode
npm run build        # tsc to dist/
npm start            # Run compiled server
npm run email:dev    # React Email preview server
```

### Database (from `server/`)

Prisma manages the PostgreSQL schema. After editing `prisma/schema.prisma`:
```
npx prisma migrate dev   # Create and apply a migration
npx prisma generate      # Regenerate client after schema change
```
`src/generated/` is Prisma client output — never hand-edit it.

## Architecture

### Auth flow

Firebase Authentication is used end-to-end. The client uses Firebase SDK for login (Google OAuth, email link). Every API request carries a Firebase ID token; the server's `firebaseAuth` middleware in `src/middleware/` verifies it via Firebase Admin SDK before any route handler runs.

Local dev bypass: set `VITE_USE_MOCK_AUTH=true` (client) and `USE_MOCK_AUTH=true` (server) to skip Firebase entirely. The mock user is in `server/src/auth/`.

### Client state model

- **Remote/server state** → Redux Toolkit slices in `src/store/`
- **Transient UI state** → `useState` / `useReducer` — do not put it in Redux

API clients and Zod schemas live in `src/lib/`. The `cn()` utility is exported from `src/lib/utils.ts`.

### Server layering

Routes (`src/routes/`) wire URLs to controllers. Controllers (`src/controllers/`) are thin: validate with Zod, call services, return responses. Business logic belongs in services (`src/services/`). The error middleware shapes all error responses — throw typed errors rather than writing ad-hoc response logic in controllers.

### Styling

Tailwind v4 with CSS-based config. Theme tokens (colors, spacing, etc.) are declared in `client/src/index.css` under `@theme`. There is **no `tailwind.config.js`** — add new design tokens directly in `index.css`.

shadcn/ui components live in `src/components/ui/` and are generated — do not hand-edit them. Path aliases: `@/components`, `@/lib`, `@/hooks`.

### Forms

Always React Hook Form + Zod + shadcn's `<Form>` primitives. Validation schemas go alongside the component or in `src/lib/schemas/`. One `<Form>` per page section; do not nest forms.

## Key constraints

- No raw SQL in the server — Prisma only, unless truly unavoidable.
- No `window.location` for in-app navigation — use React Router's `<Link>` / `useNavigate`.
- No new state libraries on the client (no Zustand, Jotai, Recoil).
- TypeScript strict mode on both sides. No `any` without a justifying comment.
- Never log secrets, tokens, or full request bodies in the server.
- Do not add routes outside `src/routes/` or bypass the auth middleware.
- Do not commit `.env` files or generated Prisma client diffs.
