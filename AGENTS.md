# Working on this repo

Read the README for layout and commands. These rules come from Simon and apply to all code.

## What this is

Kept: a booking platform for anything. A library lends books, an office lends laptops, a holiday
company lets houses: the platform doesn't know or care. What can be booked is **metadata**, not code.

- A **resource type** (Book, Computer, House) defines the attributes its resources have
  (name, kind, required, options), stored as data.
- A **resource** is one bookable thing of a type, with its attribute values in a JSONB column,
  validated in the service against the type's definitions.
- A **booking** reserves a resource for a time range. Postgres guarantees no overlaps
  (an exclusion constraint on a `tstzrange`), not application code.

Never add a table, column, enum or component for one specific kind of thing ("house bedrooms",
"book ISBN"). If a kind of thing needs something the metadata can't express, extend the metadata
model and ask first.

There is no realtime layer: no WebSockets, no pub/sub, no live events. Clients read over REST and
refetch through TanStack Query.

### Monorepo

One pnpm workspace (`pnpm-workspace.yaml`: `apps/*`, `packages/*`), orchestrated by Turborepo.
Packages are named `@kept/<name>` and depend on each other with `workspace:*`.

| Path                 | Package           | Kind                                                 |
| -------------------- | ----------------- | ---------------------------------------------------- |
| `apps/api`           | `@kept/api`       | Backend: NestJS 11 HTTP server                       |
| `apps/frontend`      | `@kept/frontend`  | Frontend: Next.js 16 web app (React 19)              |
| `packages/contracts` | `@kept/contracts` | Zod schemas and DTO types; used by both apps         |
| `packages/db`        | `@kept/db`        | Prisma 7 schema, migrations and the generated client |

- `apps/` are deployables; `packages/` are libraries built to `dist/` and consumed by the apps.
  Turbo runs `^build` first, so `dev`, `typecheck` and `test` always see built packages.
- Only the API imports `@kept/db`. The frontend never touches the database; it talks to the API.
- Tooling lives at the root: Biome (lint + format), `tsconfig.base.json`, one `.env`.
  Postgres 17 and Redis 7 run via `docker-compose.yml`.

### Backend (`apps/api`)

A stateless NestJS 11 server on the Fastify adapter, run as ESM on Node 24 (SWC in dev),
serving the REST API on `:4000`.

- Postgres through Prisma (`@kept/db`, `@prisma/adapter-pg`) is the source of truth.
- Redis (ioredis) is shared state between instances: rate limits and short-lived caches only.
  Nothing lives only in Redis.
- Auth: short-lived JWT access tokens + rotating refresh tokens in an httpOnly,
  `SameSite=Strict` cookie.
- One NestJS module per domain under `src/` (auth, resource-types, resources, bookings, ...);
  shared infrastructure in `src/infra`, small helpers in `src/common`, env in `src/config`.
- Tests: Vitest end-to-end against the real Postgres (`kept_test`) and Redis.

### Frontend (`apps/frontend`)

A Next.js 16 App Router app on `:3000`, rendered server-first with client leaves.

- Route groups in `app/`: `(auth)` for login/register, `(app)` for the signed-in app.
- Locally the app answers on `kept.local` too (`allowedDevOrigins` in `next.config.ts`); add
  `127.0.0.1 kept.local` to the hosts file and open `http://kept.local:3000`.
- Server state in TanStack Query; the API client in `lib/api/` is the only thing that calls `fetch`.
- Styling: Tailwind 4 tokens + SCSS.

## Which rules win

1. What Simon says in the conversation.
2. This file.
3. The existing code. When code breaks a rule here, follow the rule in new code and mention the
   mismatch; don't spread the old pattern.

## How to work

### Before writing code

- Read the files next to where you'll work: a module of the same kind, a hook of the same
  shape. Copy their structure, naming and import style instead of inventing a new one.
  `src/health/` is the reference module until a real domain exists.
- Next.js 16 differs from what you know. Before using a Next.js API (routing, metadata,
  caching, `next/navigation`, config), read the guide in `apps/frontend/node_modules/next/dist/docs/`.
- Look for an existing building block first: `components/ui/`, `hooks/dom/`, `lib/format/`,
  `src/common/`. Extend it rather than writing a second one.

### Order of work for a feature

Always build from the contract outwards. Nothing is faked in the frontend while an endpoint is
missing, and there is no sample data anywhere.

1. `packages/contracts`: request schema (Zod) and response type.
2. `packages/db`: schema change and migration (`pnpm db:migrate`), if the data model changes.
3. `apps/api`: repository → service → controller, plus an e2e test in `apps/api/test/`.
4. `apps/frontend/lib/api/<feature>/`: the `*.api.ts` functions and `*.keys.ts` key factory.
5. `apps/frontend/hooks/<feature>/`: data hooks and the component's view hook.
6. `apps/frontend/components/<feature>/` and `scss/components/<feature>/`.
7. Route in `app/` last.

### Scope

- Do what was asked. Don't refactor, rename or reformat unrelated code along the way; mention
  what you noticed instead.
- Ask before: adding a dependency, a migration that drops or rewrites data, changing the
  metadata model, or a design that needs a new colour.
- Don't commit or push unless asked.

### Before you finish

`pnpm lint && pnpm typecheck && pnpm test` must pass (`pnpm infra:up` first). If something fails,
fix it or say plainly what fails and why.

Don't test the frontend in a browser. No browser tools, screenshots, Playwright or other
browser tests, and don't start the dev server to click through a change. Simon checks the UI
himself; verification stops at lint, typecheck and the API tests.

## Code style (all code)

Think and write like a senior developer with 20+ years of Next.js and NestJS experience. Performance
is the first design constraint: availability search, resource listings and creating a booking are
hot paths and must stay one query each where possible.
The code should read as if an experienced developer wrote it by hand: tidy, easy to follow,
nothing clever. Someone opening a file for the first time should see at a glance what it does.

Nobody should be able to tell the code was written by an AI. Leave out the tells:

- No comments that restate the code, number the steps (`// 1. Validate input`) or explain what a
  well-named function already says. No section banners, no emoji, no "Note:" or "Important:".
- No defensive noise: no `try/catch` that only logs and rethrows, no null checks on values the
  types already guarantee, no fallbacks for cases that can't happen.
- No speculative code: no options, parameters, helpers or abstractions nothing uses yet, no
  "for future use", no `TODO`s, placeholders or commented-out code left behind.
- No generic names (`data`, `result`, `item`, `handleData`, `processInput`, `utils.ts`,
  `helpers.ts`); name things after what they are in the domain.
- No redundant type annotations TypeScript can infer, no `as` casts to silence the compiler,
  no `console.log` left in.
- Match the surrounding code exactly: same patterns, same naming, same level of detail. A new
  file should look like it was written by the same person as the file next to it.
- Commit messages, PR descriptions and comments are short and plain, as a developer writes them.

- Object-oriented where there is behaviour and state to hold together: the backend is classes
  (modules, controllers, services, repositories, guards) with dependencies injected through the
  constructor; frontend infrastructure such as `ApiClient` and `ApiError` are classes too. React
  components and hooks stay functions, as React requires.
- Small, single-purpose files. One class, hook or component per file, named after what it
  exports (`use-booking-form.ts` exports `useBookingForm`; `bookings.service.ts` exports
  `BookingsService`). File names are `kebab-case`.
- Plain, descriptive names (`resourceTypeId`, `startsAt`), not abbreviations or clever ones.
- Short functions. Several clear lines beat one dense chained expression.
- Comments only where the _why_ isn't obvious: one-line `/** … */` on a non-obvious function,
  a short line above a surprising branch. No comments that narrate the code, no JSDoc on
  everything.
- Strict TypeScript, no `any`. `import type` for type-only imports. Prefer `unknown` + narrowing,
  and let the return type come from `@kept/contracts` where one exists.
- A few constants at the top of a file are fine. When there get to be many, move them to a
  `*.constants.ts` file (or the logic into a hook). Constants are `SCREAMING_SNAKE_CASE`.
- Barrel files (`index.ts`) only at package boundaries (`packages/*`), never inside apps.
- Biome formats everything; don't hand-format against it.
- The repo, code and comments are English. UI copy is Danish, as in the design.

## Shared contracts (`packages/contracts`)

Request schemas, DTO types and shared limits live here. Change them here first; the build then
breaks everywhere they're used, which is the point.

- `src/schemas.ts`, grouped by feature under `// --- <feature>` headers:
  - Request bodies are Zod schemas named `<Action><Thing>Body` (`CreateBookingBody`,
    `UpdateResourceBody`).
  - Query strings are `<Thing>Query` (`ResourceQuery`, `AvailabilityQuery`), built on `PageQuery`.
  - Responses are plain interfaces named `<Thing>Dto` (`BookingDto`) or a domain name
    (`Page<T>`).
  - Enums are a `const` tuple plus a type: `ATTRIBUTE_KINDS` / `AttributeKind`.
  - Limits shared by client and server are constants here (`PAGE_LIMIT_MAX`, `ATTRIBUTE_TEXT_MAX`).
- Attribute definitions and values are described by schemas here too, so the API can validate a
  resource's attributes and the frontend can render a form for any type from the same definitions.
- Trim and bound every string in a schema (`z.string().trim().min(1).max(5000)`); IDs are `z.uuid()`;
  times are ISO strings (`z.iso.datetime({ offset: true })`).

## Backend rules (`apps/api`, NestJS)

### Module layout

One module per domain, each part in its own file (see `src/health/`):

```
src/<domain>/
  <domain>.module.ts
  <domain>.controller.ts
  <domain>.service.ts
  <domain>.repository.ts
  <domain>.constants.ts      # when there are constants
  dto/<domain>.dto.ts        # createZodDto wrappers only
```

Shared infrastructure (Prisma, Redis, rate limiter) lives in `src/infra`, small helpers like
`toPage` in `src/common`. Imports are relative with a `.js` suffix (ESM).

### Controllers: thin

- Routes only: decorators, parameters, one service call, typed return (`Promise<BookingDto>`).
- Protected routes use `@UseGuards(JwtAuthGuard)` and get the user with `@UserId()`.
- Path IDs go through `ParseUUIDPipe`. Bodies and queries are DTOs from `dto/`.
- No `if`s, no Prisma, no mapping in a controller.

### Validation

DTOs are `class XDto extends createZodDto(XBody) {}` over a schema from `@kept/contracts`.
Never class-validator, never a schema defined only in the API. A resource's attribute values are
validated in the service against its type's definitions.

### Services: the logic

- Business rules, permissions and mapping rows to DTOs live here.
- Throw Nest exceptions (`NotFoundException`, `ForbiddenException`, `ConflictException` for an
  overlapping booking). Something the viewer isn't allowed to see is `NotFoundException`, so it
  doesn't leak that it exists.
- Side effects such as mail happen after the response: `setImmediate(() => void …)`.
  The request never waits for them, and their failure never fails the request.

### Repositories: the only place that touches Prisma

- Plain Prisma calls for simple reads and writes.
- On hot paths (availability, listings, booking), `$queryRaw`/`$executeRaw` tagged templates when
  one query replaces several round trips. Cast parameters (`${id}::uuid`). Never `$queryRawUnsafe`.
- Overlaps are caught by the exclusion constraint: insert and map the constraint violation to
  `ConflictException`. Never check-then-insert.
- A write that moves a counter does it in the same `$transaction`. Counters are denormalized;
  never `COUNT(*)` on a read path.
- Keyset pagination: `WHERE id < $cursor ORDER BY id DESC`, fetch `limit + 1` rows and turn them
  into a page with `toPage`. Never OFFSET. IDs are UUIDv7.

### Database

- Edit `packages/db/prisma/schema.prisma`, then `pnpm db:migrate`.
- Exclusion constraints, partial and GIN indexes, CHECK constraints and anything else Prisma can't
  express go by hand into the migration SQL, with a comment saying why.
- Every query on a hot path has an index that serves it; say which one when you add the query.
  Filtering on attributes uses a GIN index on the JSONB column.

### Tests

- One e2e file per domain: `apps/api/test/<domain>.e2e.test.ts`, against the real Postgres and
  Redis (`pnpm infra:up` first). Tests run on the `kept_test` database; migrations are applied
  to it before the run.
- Use the helpers in `test/support/` (`startTestApp`, `resetDb`, and more as they're needed),
  and grow them rather than repeating setup in a test.
- Test through HTTP like a client would: status code plus `toMatchObject` on the body. Cover the
  happy path, validation, permissions/visibility, overlaps and counter changes.
- Every new endpoint gets tests in the same change.

## Frontend rules (`apps/frontend`, Next.js App Router)

### Where files go: by kind first, then by feature

There is no `features/` folder.

| Kind                   | Path                                                    |
| ---------------------- | ------------------------------------------------------- |
| Routes                 | `app/(group)/<route>/page.tsx`                          |
| Components             | `components/<feature>/<name>.tsx`                       |
| Shared building blocks | `components/ui/`                                        |
| Hooks                  | `hooks/<feature>/use-<name>.ts`                         |
| Generic DOM hooks      | `hooks/dom/`                                            |
| Types                  | `types/<feature>.ts`                                    |
| Constants              | `constants/<feature>/<feature>.constants.ts`            |
| Plain helpers          | `lib/<feature>/<name>.ts`                               |
| API calls + query keys | `lib/api/<feature>/<feature>.{api,keys}.ts`             |
| Styles                 | `scss/components/<feature>/<name>.scss`                 |
| Env                    | `config/env.ts`, the only file that reads `process.env` |

A component folder holds only `.tsx` files. Imports use the `@/` alias.

### Routes

`page.tsx` is a Server Component that exports `metadata` (`title: "<Page> · Kept"`) and renders
one component from `components/`. No logic, no fetching, no markup beyond that.

### Components: presentational

- A component calls **one** view hook, `use<Component>()` from `hooks/<feature>/`, and only
  renders what it returns. No `useState`, no queries or mutations side by side, no derived
  values or multi-line handlers in the component body. Inline wiring like
  `onClick={() => remove(item.id)}` in a list is fine.
- Server Components by default; `"use client"` only on the leaves that need state or events.
- Props are typed inline for one or two props, otherwise with an `interface <Name>Props`.
- Import the component's stylesheet as the last import:
  `import "@/scss/components/bookings/booking-card.scss";`.
- Resources are rendered from their type's attribute definitions (one attribute field and one
  attribute value component per attribute kind), never with a component per kind of thing.

### Hooks

Most of the frontend's logic lives in hooks; components only render.

- Few states per file. A hook that needs more than two or three `useState` calls is split into
  smaller hooks with one concern each (`useBookingFilters`, `useBookingSelection`), or holds
  related fields in one `useReducer`. A view hook composes those hooks; it doesn't grow into a
  pile of state.
- The view hook owns state, queries, mutations, infinite-scroll sentinels, derived labels and
  handlers, and returns a flat object of what the component needs.
- Data hooks wrap TanStack Query: `useApi()` for the client, functions from `lib/api/`, keys from
  the feature's key factory. Never build a query key inline.
- Use `select` to subscribe to the slice a component needs.
- After a mutation, write the server's answer into the cache and invalidate the lists it affects.
  Cancelling a booking is optimistic: `onMutate` cancels and snapshots, `onError` rolls back.
  Creating a booking is not: wait for the server, because it can be refused for an overlap.
- Memoize only where it prevents a real re-render. No effects for derived state. Use
  `useEffectEvent` for handlers inside effects and `useSyncExternalStore` for external stores.

### API layer

- `lib/api/api-client.ts` is the one `fetch` wrapper: base URL, JSON, typed errors (`ApiError`).
- `lib/api/<feature>/<feature>.api.ts`: one function per endpoint, taking the `ApiClient` first
  (`fetchBookings(client, query)`, `createBooking(client, body)`), typed with contract types.
- `lib/api/<feature>/<feature>.keys.ts`: the key factory (`all`, `lists()`, `list(...)`, `detail(id)`).
- Components never call the API; hooks do.

## Design rules

The design lives on the Kept design canvas
(https://claude.ai/artifact/SACD4dQWwbCmZZMnH14rd5): booking overview, new booking, invoice,
integrations, new product and login. It is the source of truth for look and copy; where it is
silent, decide in the same spirit and say what you decided.

The app has one look: a light, calm canvas with a dark sidebar rail, deep teal for the one thing
that matters on the screen and mint for the rail's call to action. Everything comes from tokens in
`apps/frontend/app/globals.css` (`@theme`) and the shared components in `components/ui/`. A design
that needs a value with no token gets a new token named after its role; never an arbitrary value.

### Markup and SCSS

- Class names are semantic `snake_case`, prefixed with the component's block:
  `booking_card`, `booking_card_head`, `booking_card_time`. Never utility strings in `className`.
- One `.scss` per component, mirroring the component's path. It starts with
  `@use "../../interaction" as *;` (if it needs mixins), then `@reference "../../../app/globals.css";`.
  The partials in `scss/` hold mixins only; they never `@reference` themselves.
- Nest children under the block with `&_child`, states with `&:focus-visible`, `&[aria-selected="true"]`.
- Style with `@apply` and Tailwind utilities; plain CSS properties only where Tailwind has none
  (the timeline's hour grid is a `background-image`).
- No CSS Modules, no `next/font`, no inline `style` except for values computed at runtime
  (a booking's position on the timeline).

### Colour

Light theme (`color-scheme: light`) with a dark rail. Use the role, not the hex:

| Role                                         | Token                                                                        |
| -------------------------------------------- | ---------------------------------------------------------------------------- |
| Page background                              | `canvas`                                                                     |
| Cards, panels, the invoice paper             | `surface`                                                                    |
| Sunken areas (tab nav, drop zone)            | `surface-sunken`                                                             |
| Selected choice card                         | `surface-selected`                                                           |
| Inputs / segmented and grey pills            | `field` / `field-muted`                                                      |
| Borders (default / inputs / quiet / dashed)  | `line` / `line-strong` / `line-subtle` / `line-dashed`                       |
| Headings and primary text                    | `fg`                                                                         |
| Body text / secondary text                   | `body` / `muted`                                                             |
| Sidebar rail and its parts                   | `rail`, `rail-raised`, `rail-active`, `rail-fg`, `rail-muted`, `rail-strong` |
| Primary action, selection, focus of the page | `brand` (`brand-hover`), text on it `brand-ink`                              |
| Rail call to action, attention badge         | `accent` (`accent-hover`), text on it `accent-ink`                           |
| Confirmed / available                        | `success-soft`, `success-line`, `success-ink`                                |
| Awaiting payment                             | `info-soft`, `info-ink`                                                      |
| Awaiting confirmation                        | `notice-soft`, `notice-ink`                                                  |
| Linked / neutral                             | `neutral-soft`, `neutral-ink`                                                |
| Collisions and warnings                      | `warning-*` (`row`, `soft`, `line`, `control`, `strong`, `ink`, `deep`)      |
| Destructive text action                      | `danger`                                                                     |
| Integration marks                            | `provider-<name>`                                                            |
| Overlays                                     | `scrim` with opacity (`bg-scrim/10`)                                         |

- `brand` is for the primary action on a screen, the selected item and the document heading.
  One primary (brand) button per view; everything else is quiet.
- Opacity modifiers on tokens are fine; a new colour gets a role token.

### Typography

Inter is the body font (`font-sans`); Space Grotesk (`font-display`) sets page headings, stats,
the wordmark and the invoice. Both load from Google Fonts in `globals.css`. Text tokens set size,
line height and weight together; add `font-display` where the design uses Space Grotesk, never
`leading-*` on top of a token.

| Use                                    | Token                            |
| -------------------------------------- | -------------------------------- |
| Page heading (Bookinger, Ny booking)   | `text-page` + `font-display`     |
| Stat numbers                           | `text-stat` + `font-display`     |
| Seller name on the invoice             | `text-document` + `font-display` |
| Heading of a settings panel            | `text-panel` + `font-display`    |
| Wordmark and monograms                 | `text-wordmark` + `font-display` |
| Totals                                 | `text-total`                     |
| Section heading inside a page or panel | `text-section`                   |
| Input text                             | `text-input`                     |
| Labels, buttons, chips                 | `text-label`                     |
| Rail section titles                    | `text-eyebrow` + `uppercase`     |
| Badges, tiny meta                      | `text-2xs`                       |
| Ordinary text and meta                 | `text-sm` / `text-xs`            |

Copy is Danish, sentence case ("Ny booking", "Gem kladde"), short and direct. Use `…` for
in-progress labels ("Gemmer…"). Dates, times and money are formatted with helpers in
`lib/format/` (`da-DK`, money in øre), never inline.

### Space, size and shape

- Spacing uses the Tailwind scale (`gap-3`, `px-4.5`); fixed sizes use the `--spacing-*` and
  `--container-*` tokens (`w-rail`, `h-field`, `h-button`, `h-control`, `min-w-timeline`).
  A `--spacing-*` name must never repeat a `--container-*` name.
- Corners: `rounded-panel` for the rail, `rounded-card` for cards and panels, `rounded-section`
  for stats and alerts, `rounded-field` for inputs and buttons, `rounded-control` for small
  controls and timeline bookings, `rounded-chip` for day-plan blocks, `rounded-paper` for the
  invoice, `rounded-full` for pills and chips.
- Shadows: `shadow-rail` on the rail, `shadow-cta`(`-hover`) only on brand buttons,
  `shadow-paper` on the invoice, `shadow-segment` on the selected segment.

### Layout

- Signed-in pages sit in `AppShell` (`app/(app)/layout.tsx`): the rail on the left, the main
  column beside it. Pages with an aside use a flex-wrap row of a `3 1` main column and a `2 1`
  aside, so the aside drops below the main column when narrow.
- Every page starts with `PageHeader` (back link, title, badge, actions).
- Auth pages (`AuthScreen`) are full width.
- Design for desktop first, then make it work narrower; wide tables and the timeline scroll
  sideways in their own box.

### Interaction and motion

- Everything you can point at has a hover state and a `transition`. Use the mixins from
  `scss/_interaction.scss` (`hover`, `press`, `link`, `disabled`) and `scss/_forms.scss`
  (`field-control`, `field-label`), never a bare `&:hover` on a control.
- Buttons lift on hover (`-translate-y-0.5` + stronger shadow) and press in (`scale-98`).
- Durations and easing come from the theme: write a bare `transition`, never a custom duration.
  `prefers-reduced-motion` is handled once in `globals.css`.
- Every focusable element shows `focus-visible` (outline in `fg`).

### Shared components first

Use `components/ui/` before writing any control: `PrimaryButton`, `GhostButton` (`compact`,
`tone="warning"`), `TextButton` (`tone="danger"`), `IconButton` (`size="small"`), `PrimaryLink`
(`tone="accent"`), `GhostLink` (`external` for API URLs), `BackLink`, `TextField`,
`TextAreaField`, `SelectField` (`inline`), `Checkbox`, `ChoiceCard`, `SelectCard`, `TabList`,
`StatusPill`, `Panel`, `FormError`, `Skeleton`, `Icon`, `BrandMark`.
Never style a raw `<input>` or `<button>` in a feature. If a design needs something they can't
do, extend the shared component.

### Every view has all its states

- **Loading:** a skeleton with the shape of the content (see
  `components/bookings/booking-timeline-skeleton.tsx`), not a spinner on an empty page.
  Buttons show `busy` while their mutation runs.
- **Empty:** one short, friendly sentence in a `<block>_empty` element, saying what will show up
  here or what to do ("Ingen kategorier endnu.").
- **Error:** forms show `FormError`; failed optimistic updates roll back silently.
- **Disabled:** disabled controls look inactive and get no hover.

### Accessibility

- Semantic elements: `<article>` for a booking, `<nav>`, `<table>` for invoice lines,
  `<dl>` for label/value lists, headings in order. A link goes somewhere (`<Link>`), a button
  does something.
- `IconButton` always gets `aria-label`; icons themselves are decorative.
- Toggles set `aria-pressed` or `aria-expanded`/`aria-controls`; tabs and selected items set
  `aria-selected` or `aria-current`. Style those states from the attribute.
- Form fields always have a label (`TextField` gives you one).

### Icons and images

- `<Icon name="…" size="xs|sm|md|lg|xl|xxl|hero" />`, stroke icons on a 24 grid. New icons are
  path data in `components/ui/icon.constants.ts`.
- Images from the API are already WebP: show them with a plain `<img>`, not `next/image`.
