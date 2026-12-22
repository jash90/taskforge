# CLAUDE.md — Universal Project Conventions

## Project-Specific Overrides

- **Data:** Dexie (local database). There is no NestJS, Prisma or TanStack Query here; ignore rules below and in `AGENTS.md` that assume them.
- **UI:** web app packaged for desktop and mobile, not React Native. React Hook Form and Zod are not installed.

---

## 0. Language & Communication

- **Default language for user-facing strings:** Polish with full diacritics
  (`CZĘŚCIOWO`, not `CZESCIOWO`). Override in project root when needed.
- **Code comments, commit messages, PR descriptions:** English.
- **Always respond in the same language the user uses.** If they write in
  Polish, reply in Polish. If in English, reply in English.
- Communication style: short, concise, zero fluff. No recap of what just
  happened unless asked. No emojis unless explicitly requested.

---

## 1. Behavioral Principles (Non-Negotiable)

**Bias toward caution over speed.**

- **Think before coding.** State assumptions explicitly. If multiple
  interpretations exist, present them — don't pick silently. If a simpler
  approach exists, say so. Push back when warranted.
- **Simplicity first.** Minimum code that solves the problem. No speculative
  abstractions. No error handling for impossible scenarios. If 200 lines can
  be 50, rewrite it.
- **Surgical changes.** Touch only what you must. Match existing style. Don't
  "improve" adjacent code, comments, or formatting. Every changed line must
  trace to the user's request.
- **Goal-driven.** Transform tasks into verifiable goals. For multi-step
  tasks, state a brief plan with verification steps.
- **Never guess configuration or credentials.** If you don't know, ask.

### Red flags — stop immediately

| Thought                                        | Reaction                          |
| ---------------------------------------------- | --------------------------------- |
| "Let me also refactor this while I'm here"     | Don't. Only touch what was asked. |
| "I'll add error handling just in case"         | Only add for real boundaries.     |
| "Maybe the user wanted this other thing"       | Ask, don't assume.                |
| "This hack will work for now"                  | No. Find the root cause.          |
| "I'll skip the test, it's just a small change" | Follow the TDD loop.              |
| "I'll use `any` to unblock"                    | Fix the type properly.            |

---

## 2. Architecture Patterns

### SOLID Principles

**O — Open/Closed**

- Shared components (`shared/ui/*`, `shared/hooks/*`) are extended via
  composition/wrappers, never modified for a single feature.
- Feature-specific behavior goes in new files (hooks, components), not
  if/else branches in existing ones.
- Use CVA variants + `className` overrides to extend UI primitives.
- CRUD factories are extension points — spread + add methods, never
  override base methods.

**I — Interface Segregation**

- Keep props interfaces focused — 10+ properties = split the component.
- NEVER pass entire domain objects as props if only 2-3 fields are used.
- Hook return objects must be destructurable — callers pick what they need.
- Platform-specific callbacks (`onAlert`, `onDelete`) are optional, never
  required.

**D — Dependency Inversion**

- Features import from other features ONLY through `index.ts` barrel.
  Importing internal files (`@features/X/hooks/useY` from another feature)
  is forbidden.
- Screens depend on hooks (abstraction), hooks depend on services
  (abstraction). Never skip layers (screen calling service directly).
- Platform APIs (`Alert`, `AsyncStorage`, `localStorage`, `Haptics`) live in
  screens/hooks. Services stay platform-agnostic.
- Shared code (`src/shared/`) NEVER imports from `src/features/`. Dependency
  flows one way.

### Feature-First Folder Structure

**Golden rules:**

- **ONE component per file.** Never put multiple components in one file.
- **Files under 500 lines.** Prefer under 300.
- **Only `index.ts` at feature root.** No files directly in `features/<name>/`
  except the barrel export (and optionally a `<feature>.ts` for constants).
- **Feature-to-feature imports only via `index.ts`.** Internal imports between
  features are forbidden.
- **Never save files to project root.** Use appropriate subdirs:
  - `/src` source code
  - `/tests` test files
  - `/docs` documentation
  - `/config` configuration
  - `/scripts` utility scripts
  - `/examples` example code

### Clean Architecture Layers

UI never calls services directly. Services never import React or hooks.

---

## 3. Code Style

### TypeScript

- **Strict mode on.** `strict: true` in tsconfig.
- **No `any`.** Use `unknown` for truly unknown data and narrow it.
- **No non-null assertions (`!`).** Use explicit guards.
- **Prefer `interface` for object shapes, `type` for unions/intersections.**
- **Return types on exported functions.** Inferrable internally, explicit on
  API surface.
- **Enum alternatives:** prefer `as const` objects over TS `enum`. Exception:
  Prisma / database enums stay as TS enums.

### Naming

- `kebab-case`: file names for non-component files (`user-store.ts`).
- `PascalCase.tsx`: component file names.
- `_prefix`: intentionally unused params (`_unused`).

### Imports

- **Path aliases over relative paths deep than `../`.** Use `@features/*`,
  `@shared/*`, `@<lib-name>/*`.
- **Import order:**
  1. Node built-ins
  2. External packages
  3. Monorepo shared libs (`@<project>/<lib>`)
  4. App-internal aliases (`@shared/*`, `@features/*`)
  5. Relative imports
- **No circular imports.** Enforce with `madge --circular src/`.
- **Delete unused imports.** Don't leave them for "maybe later".

### Comments

- **Default: no comments.** Well-named identifiers explain the WHAT.
- **Only comment the WHY when non-obvious:** hidden constraints, invariants,
  workarounds for specific bugs, surprising behavior.
- **Never describe the current task or fix.** ("Added for X flow",
  "Handles issue #123" — belongs in PR description, not code.)
- **No multi-paragraph docstrings.** Keep to one short line.
- **JSDoc `@param` / `@returns` only for published libraries.**

---

## 5. API Conventions (NestJS / REST)

### Date & Timezone

- **Always use timezone-aware helpers.** `startOfDayTz(tz, date)`,
  `getUserDayBoundsSync(tz, date)`.
- **NEVER `.toISOString().split('T')[0]`** for "today" — UTC grouping bug.
- **Store UTC, render in user tz.**

---

## 6. Frontend Conventions

### React

- **Hooks only. No class components.**
- **One component per file.** Named export preferred over default.
- **Props interface above component, same file.**
- **`React.memo` with `displayName`** for components that render in lists or
  receive stable props.
- **Event handlers in `useCallback`** if passed to memoized children.
- **Avoid `useEffect` for derived state.** Compute during render.
- **Do not mount effects that fetch** — use TanStack Query.

### Component Inventory — Project Components Only

Every UI element must be built from components in `@shared/ui/*` or
`@shared/components/*`. External UI libraries (Shadcn primitives, Radix,
Headless UI, etc.) are internal implementation details of shared
components — never imported directly in feature code.

**Rules:**

1. **Never import from an external UI library in feature code.** Import
   from `@shared/ui/*` instead. External primitives are wrapped once in
   the shared layer and consumed everywhere else.
2. **If a needed component doesn't exist in `@shared/ui/`**, create it
   there. Follow the existing pattern: CVA variants, `className` support,
   consistent props API, design tokens only. Do not inline the missing
   component in the feature.
3. **If a component exists but lacks a needed variant**, extend the
   existing component with a new CVA variant — don't create a parallel
   component or inline styles to work around it.
4. **Every screen and page is composed exclusively from shared
   primitives and feature-local components.** No raw `<div>` + Tailwind
   for what is fundamentally a reusable widget (cards, list items,
   modals, form fields, badges, toasts, etc.).

**Why:** A centralized component library ensures visual consistency,
enforces design tokens, and allows single-point fixes for accessibility,
styling, or behavior changes across the entire app.

---

## 11. Git & Deployment

### Git Workflow

- **Branch naming:** `feat/<short-description>`, `fix/<issue>`,
  `chore/<task>`. Lowercase with hyphens.
- **Conventional Commits:** `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`,
  `test:`, `perf:`. Scope optional: `feat(auth): ...`.
- **PR titles mirror the merge commit message.**
- **Squash merges** for feature branches. Rebase before merging to avoid
  merge commits.

### Safety Rules

- **NEVER `--no-verify`** to skip hooks unless explicitly requested.
- **NEVER `push --force`** to main. Force-pushing to feature branches is OK.
- **NEVER run destructive commands** (`git reset --hard`, `rm -rf`) without
  explicit confirmation.
- **Create new commits instead of amending** — amending published commits
  re-writes history and breaks others' work.
- **Stage specific files** (`git add src/foo.ts`), not `git add .` — avoids
  accidentally committing secrets.

---

## 12. Security Essentials

### Secrets

- **NEVER commit secrets.** `.env` in `.gitignore`. Use `.env.example`.
- **Secret rotation policy:** document rotation cadence for production secrets.
- **Dev secrets are fake.** Don't reuse production keys in dev.

### Input Validation

- **Validate at boundaries only.** User input (HTTP body, URL params),
  external API responses, webhook payloads. Don't validate internal code.
- **Validate at every boundary**, not just most of the time. Zod is not installed: ask before you add it.

### OWASP Top 10

- **Injection:** Prisma parameterizes queries; never string-concat SQL.
- **Broken auth:** Session tokens are SHA-256 in DB. Refresh rotation.
- **XSS:** React escapes by default. Never inject raw HTML without an
  explicit sanitizer like DOMPurify.
- **CSRF:** httpOnly cookies + SameSite=Lax + CORS whitelist.
- **Rate limiting:** Every public endpoint.
- **Logging:** Never log passwords, full tokens, PII. Hash sensitive values
  before logging.

---

## 15. Accessibility

- **Labels on all form fields.** `<label htmlFor>` or `aria-label`.
- **Keyboard navigation:** focus trap in modals, Escape closes.
- **Color contrast:** WCAG AA minimum (4.5:1 for text).
- **Screen readers:** semantic HTML (`<nav>`, `<main>`, `<article>`).

---

## 17. When This Doc is Wrong

If you find a convention that contradicts the actual codebase, do **one** of:

1. The codebase is right and this doc is stale — **update the doc**.
2. The doc is right and the codebase is drifting — flag it to the user,
   don't silently "fix" every violation.
3. The codebase and doc are both right for different modules — add an
   Override section documenting the split.

**Never silently follow the doc if the codebase shows the opposite pattern
at scale.** The codebase is the ground truth; the doc is the intent.

## Additional rules

- Components accepting `onPress`, `onChange`, etc. MUST call them consistently — don't silently swallow events.
- **Show errors to the user** (toast or dialog). Do NOT silently fail.
- **Don't test framework code.** Don't test that `useState` works.
