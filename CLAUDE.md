# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

AMS (Accommodation Management System): a minesite visitor accommodation app. Visitors apply, a GM approves or rejects, then an approved application gets a bedroom in a house. Built with Next.js 16 (App Router, Turbopack), React 19, TypeScript, Tailwind CSS v4, and MongoDB through Mongoose 9. Deployed on Vercel with functions pinned to `syd1` (`vercel.json`).

## Commands

```bash
npm run dev      # dev server at http://localhost:3000
npm run build    # production build (also type-checks)
npm run lint     # ESLint (flat config, eslint-config-next)
npm run seed     # WIPES houses/bedrooms/residents/bookings/visitorapplications, then loads sample data
```

- Node >= 20.9 (`.nvmrc`). Requires `MONGODB_URI` in `.env.local` (copy `.env.example`).
- There is no test suite. To check a change, run `npm run lint` and `npm run build`.
- `npm run seed` clears the database it points at. Check `MONGODB_URI` before running it.

## Architecture

**Data flow pattern.** Pages are async Server Components that call `connectDB()` and query Mongoose models directly. They use `export const dynamic = "force-dynamic"`, map the `.lean()` docs into plain serializable records (ObjectId → string, Date → ISO string), and pass them to a `"use client"` component in `src/components/`. Client components change data with `fetch()` to `/api/*` route handlers, then call `router.refresh()` to re-run the server page. They do not keep server data in client state. Server Actions are not used.

**Route handlers** (`src/app/api/**/route.ts`) follow one pattern: `await connectDB()`, validate input by hand, and return through `jsonOk` / `jsonError` / `serialize` from `src/lib/api.ts`. Errors come back as `{ error: string }`. Dynamic route `params` is a `Promise` and must be awaited (Next 16).

**`src/lib/`**
- `db.ts`: cached Mongoose connection on `global.mongooseCache`, so it survives hot reload and serverless reuse.
- `models.ts`: all schemas and models, registered with the `models.X || model(...)` guard. Models: `House`, `Bedroom` (belongs to a house; `{houseId, label}` is unique), `VisitorApplication` (embedded `travellers`), plus `Resident` and `Booking`, which have no UI but are still written during allocation.
- `types.ts`: `as const` enum arrays (statuses, departments, visit reasons, and others). Schemas and UI dropdowns both read these, so change values here.
- `applications.ts`: client-safe `ApplicationRecord` type and formatting helpers (dates use `en-AU`).
- `queries.ts`: `getBookableBedrooms()`, which returns bedrooms that are `available` and not tied to a reserved or checked-in booking.
- `bedroom-input.ts`: normalizes and validates bedroom payloads. Houses are created and edited together with their bedrooms through `/api/houses`.

**Application workflow** (state machine in `src/app/api/applications/[id]/route.ts`, driven by `PATCH { action }`):
`submitted` → `approve`/`reject` → `approved` | `rejected` → `allocate` → `allocated`.
Allocation checks that the bedroom belongs to the house and rejects overlapping `reserved`/`checked_in` bookings. It finds or creates a `Resident` for the primary traveller (`VIS-…` employeeId), creates a `Booking`, and stores `houseId`/`bedroomId` on the application. If `accommodationRequired` is false, `allocate` only marks the application complete. Raw `status` updates are rejected on purpose.

**Pages and navigation.** The live pages are `/apply`, `/gm-approval`, `/allocation` and `/properties`, with the nav defined in `src/components/AppShell.tsx`. Each page wraps its content in `<AppShell pathname=...>`. `/`, `/accommodation`, `/houses` and `/bedrooms` are redirect stubs left from renames. Shared UI primitives (`Panel`, `DataTable`, `StatusPill`, `EmptyState`, `StatCard`) live in `src/components/ui.tsx`. The styling is a dark stone/emerald/amber theme built with Tailwind utility classes.

**Imports** use the `@/` alias for `src/`.

## Notes

- The README lists `/api/residents`, `/api/bookings` and `/api/stats`, but those routes were removed. The only API routes are `applications`, `houses` and `bedrooms`.
- `scripts/seed.ts` writes through the raw `db.collection(...)` API, not the Mongoose models. Update it by hand when you change a schema.
