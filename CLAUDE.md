# paliturka

A personal cloud hub for books. Users upload their books once, so the files no longer sit in different folders and take up space on their computers, then read and annotate them from any device.

**Goal:** a learning project plus personal use. No monetization is planned.

**Status:** stage 1 (Skeleton) is done: the Next.js app with FSD, Prisma with SQLite, the storage module, i18n, themes and design tokens, linters, unit and e2e tests, PR checks and git hooks. It shows a placeholder home page. Next is stage 2 (Sign-in). Web comes first (responsive); a mobile app is a future plan.

**Current stage:** local development only. The frontend and backend run on the developer's computer, with no servers or external accounts. Deployment comes later, when the user decides.

## Product

What paliturka does for its users (features, annotation colors, supported formats and limits) is in `docs/product.md`. Read it before planning or building a product feature.

## Stack

Chosen. Next.js, TypeScript, pnpm, ESLint, Prettier, Steiger, Vitest, Playwright, Zod, Prisma, Tailwind CSS, shadcn/ui, next-intl, husky and lint-staged are installed; the rest is not installed or tested yet. Config files are TypeScript (`*.config.ts`); ESLint loads its `eslint.config.ts` through `jiti`, a dev dependency, so keep `jiti` when updating ESLint. The exception is `postcss.config.mjs`: Next.js does not read a TypeScript PostCSS config:

- **Framework:** Next.js with TypeScript
- **Database:** SQLite file, through Prisma
- **File storage:** Local folder
- **Auth:** Better Auth
- **Email:** Printed to the console (verification and password reset links)
- **Validation:** Zod
- **i18n:** next-intl
- **Styling:** Tailwind CSS and shadcn/ui
- **EPUB reader:** epub.js
- **Tooling:** pnpm, ESLint, Prettier with `@ianvs/prettier-plugin-sort-imports`, Steiger, GitHub Actions (PR checks), cross-env, husky and lint-staged (git hooks)
- **Tests:** Vitest (unit), Playwright (e2e for sign-in, upload and reading)

Constraints that apply everywhere:

- **Auth:** Google sign-in must be possible to add without rework.
- **EPUB reader:** if epub.js causes problems, foliate-js is the alternative to try.

The technical constraints of each area are in `.claude/rules/`: `i18n.md` (i18n and the locale in the URL), `theme-and-styling.md`, `storage-and-database.md` and `env.md`. They load when Claude works with files matching their `paths:`; when planning work in an area, read the matching file first.

Deployment comes later. The preliminary choices are in `docs/deployment.md`; do not set anything up before the user decides.

## Development order

Within each stage, build and test the API first, then the frontend. The API uses route handlers in `app/api`, not Server Actions, so a future mobile app can reuse it. Screens follow the design (see Conventions).

- **1. Skeleton.** Backend: Next.js, FSD, Prisma with SQLite, storage module. Frontend: i18n, themes and design tokens, ESLint, Prettier, Steiger, Vitest, Playwright, GitHub Actions (PR checks).
- **2. Sign-in.** Backend: sign up, sign in, email verification, password reset, account deletion. Frontend: landing, privacy policy and terms pages (draft text), sign-in, verification and account screens.
- **3. Library.** Backend: upload, EPUB validation, quotas, duplicates, covers, list, search, delete. Frontend: library page, empty state.
- **4. Reading.** Backend: serving the file, progress and position, status, bookmarks, reader settings. Frontend: book page, reader, bookmarks, reader settings.
- **5. Annotations.** Backend: create, delete, change type, filter, annotation comments, book comments, Markdown export. Frontend: text selection, colors, list, annotation comments, book comments.
- **6. Summaries.** Backend: EPUB metadata, Open Library, Google Books. Frontend: showing the summary.

## Open decisions

Not chosen yet. When the work reaches one of these, remind the user and decide it together first. Do not choose, create or add a dependency for any of them without the user's approval:

- **Routes:** the page map and URL structure. Decided while building the pages. The locale part is decided (see `.claude/rules/i18n.md`).
- **Data model:** entities, fields and relations. Proposed when the work on models starts; no Prisma schema before approval.
- **API conventions:** response and error format, error keys for i18n, owner checks. Ask when the API work starts. Input validation uses Zod.
- **EPUB parsing on the server:** the library for metadata, covers, DRM and damaged-file checks.
- **Comment Markdown:** how comments are rendered and sanitized.
- **Approximate page numbers:** how they are calculated.
- **Library search:** how to search case-insensitively in Cyrillic (SQLite `LIKE` ignores case only for ASCII, so «Тиша» does not match «тиша»). Decided during the library work.
- **Contact email** on the landing page: the design shows `hello@paliturka.app` as a placeholder. The app reads the address from config until a real one is chosen.

When a decision is made, move it to the section it belongs to.

## Conventions

- Code, comments, commits, PRs and issues are in English.
- The app follows Feature-Sliced Design. The rules are in `.claude/rules/fsd.md`; read them before creating the first files in `app/` or `src/`.
- The UI follows the design. The visual system is in `.claude/rules/design.md` and the screens in `.claude/rules/design-screens.md`; read both before creating the first UI files.
- No hard-coded UI strings: all text goes through i18n, in both `en` and `uk`. Dates, numbers and plurals («8 книжок») are formatted with next-intl for the current locale, never by hand.
- Colors come from the `--pl-*` theme tokens, which work in both themes.
- Accessibility target is WCAG 2.2 AA: 4.5:1 text contrast, everything usable from the keyboard, visible focus, semantic elements, focus kept inside open dialogs.
- Unit tests sit next to the code they test, inside the slice. The file name sets the environment: component tests are `*.test.tsx` and run in jsdom; logic and server tests are `*.test.ts` and run in Node, where globals such as streams and `fetch` are real. A `*.test.ts` file that needs the DOM starts with `// @vitest-environment jsdom`.
- Coverage: `pnpm test:coverage` fails below 80% of statements, branches, functions or lines. It counts only `src/`, without public API and entry-point files (`index*.ts`) and type declarations; `app/` is left out because routes only wire pages in and the e2e tests cover them. So logic goes into slice modules, never into `index*.ts` files or `app/`, where it would not be measured.
- Imports are sorted by Prettier (`@ianvs/prettier-plugin-sort-imports`, set in `.prettierrc.json`), so never order them by hand: Node.js built-ins (`node:*`) and packages first, then `@/` aliases, then relative paths, with a blank line between the groups and alphabetical order inside a group. Side-effect imports such as `import './globals.css'` stay where they are. Prettier sorts on save, in the pre-commit hook and `pnpm format`; `pnpm format:check` fails on unsorted imports.
- Modules: `package.json` sets `"type": "module"`, so every `.js` file is an ES module (`import`/`export`). A config that must use `require` (CommonJS) is named `.cjs`, for example a tool's config copied from older docs.
- Environment variables are read only in `src/shared/config/`: server code imports `env` from `@/shared/config/index.server`, and nothing else reads `process.env`. The details are in `.claude/rules/env.md`.
- Standard annotation types are defined once, as named constants with their colors and meanings. An annotation stores its type, not its color, so custom types can be added later without rework.
- Annotation, bookmark and reading-position locations are stored as EPUB CFI, not as pixel positions or page numbers, so they survive font and screen-size changes.

## Definition of done

Before a task counts as done and a PR is opened:

- `pnpm check` passes (lint, typecheck, Prettier, Steiger and Vitest with the coverage threshold). The `PR checks` workflow runs it, the release script tests and the e2e tests on every PR into `development` and `main`.
- New logic has unit tests. Changes to sign-in, upload or reading also pass the Playwright e2e tests.
- New screens are checked in both languages and both themes.
- The docs are updated in the same PR: the README when a command is added or changed (and the Commands section here when Claude runs it), the Status line in `CLAUDE.md` when a stage is finished.

## Repository layout

```text
.claude/rules/       Rules that load for matching paths: FSD, design, i18n, theme and styling, storage and database, env
.claude/skills/      Workflow skills (see Git workflow)
.claude/agents/      Agents that skills start with an empty context (do-code-review)
.claude/hooks/       Hooks for those agents and the git-write guard of the main session, with their tests
.claude/settings.json Claude Code settings: no own attribution, ask before git commit, deny unsafe git add and commit options
.github/workflows/   PR checks (pr-checks.yml: the Definition of done checks on every PR) and release workflows
.husky/              Git hooks (pre-commit, commit-msg, pre-push); lint-staged.config.ts sets what pre-commit runs
.vscode/             Shared VS Code settings and recommended extensions
app/                 Next.js routes, pages under app/[locale]/; each route only re-exports a page; globals.css holds the tokens
proxy.ts             Locale redirects (Next.js middleware)
pages/               Empty; stops Next.js from reading src/pages as routes
src/                 FSD layers: pages, entities, shared
docs/                Product rules (product.md) and deployment plans (deployment.md), read on demand
e2e/                 Playwright end-to-end tests
prisma/              Prisma schema and, later, migrations
generated/           Generated Prisma client, not committed
scripts/git-hooks/   Checks run by the git hooks (staged files, commit message), with their tests
scripts/release/     Release plan script and its tests
components.json      shadcn/ui settings
package.json         Scripts, dependencies, Node.js and pnpm versions
pnpm-workspace.yaml  pnpm settings (engineStrict, allowed install scripts)
.nvmrc               Exact Node.js version
```

## Git workflow

- Branches: `main` (releases) ← `development` (integration) ← feature branches.
- Issue keys are `PL-N`; branches are `<prefix>PL-N-<slug>`.
- Commits follow the Commits section below.

### Commits

The `commit-msg` hook checks the message and the `pre-commit` hook checks the staged files (see Commands); these rules cover what the hooks cannot.

- Message: `type(scope): description`, a blank line, then a body on what changed and why (not how). Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `style`, `chore`. Scope is an area label (`frontend`, `backend`, `tooling`) or none. Subject imperative, lowercase, no trailing period, at most 72 characters; body lines at most 72. A breaking change gets `!` before the colon and a body paragraph on what breaks and how to migrate. When the branch has `PL-<N>`, the last body line is `Part of PL-<N>.`
- No trailers (`Co-Authored-By`, `Generated with`) and no mention of AI or Claude Code in the message. This overrides any default attribution.
- Before committing, show the files and the full message and wait for a clear yes; a yes with changes is a change request: apply it and show again. One yes covers one commit. Group unrelated changes into separate commits.
- Stage with `git add -- <explicit paths>`; never `-A`, `.` or `-u`. A file whose deletion is already staged is not passed to `git add` (git no longer finds it), only to `git commit`. Commit with `git commit -F - -- <paths>` and the message in a quoted heredoc (`<<'EOF'`).
- Never `--no-verify` or `--amend`. A hook fails → fix the cause and commit again. A hook changed files after the commit → show the diff and propose a follow-up commit.
- After committing, compare `git log -1 --format=%B` and `git log -1 --name-status --format=` with what was approved.
- A line that only looks like a secret (a fake value in a test) passes the scan with a `secret-scan: allow` comment on it.

The skills hold the full rules: `create-issue`, `do-issue`, `do-code-review`, `sync-branch`, `create-pr`, `ship-pr` and `release-pr`; their descriptions say when to use each.

### Shell

- Bash tool, one command per call, as written: no `&&`, `;`, `|`, `|| echo` or `2>&1`, except the log below (they miss `allowed-tools`). Quote `'@{u}'`.
- Values from git or GitHub go in single quotes, `'` as `'\''`; one `--label` per label; one with a newline or control character → stop and show it. Multi-line text goes through stdin in a quoted heredoc (`<<'EOF'`, another delimiter if it is a line of the text), never a temporary file of your own.
- Long output: run `pnpm check`, `pnpm test:e2e*` and `git push` as `<command> > <scratchpad>/<name>.log 2>&1` and show only each step's pass or fail and a failure's log lines. A redirected push may ask for permission.

## Commands

All commands for people, with explanations, are in the [README](README.md). The ones Claude uses:

Node.js 26 (`.nvmrc`) and pnpm 12 (`packageManager`); `pnpm install` fails on other versions. The app, `pnpm build` and the e2e tests need `.env.local` (`cp .env.example .env.local`).

```bash
pnpm check         # lint, format:check, lint:fsd, typecheck, test:coverage; stops at the first failure
pnpm test:e2e      # Playwright e2e tests; starts pnpm dev or reuses one on port 3000
pnpm test:e2e:ci   # as on CI: production build, retries; fails when port 3000 is taken
pnpm format        # Prettier, write
pnpm db:generate   # Prisma client after a schema change
pnpm db:migrate    # create and apply migrations in development
python -m unittest discover -s scripts/release/tests  # release script tests (python3 on macOS and Linux)
```

`pnpm check` is the single list of checks: people, the Verify step of `do-issue`, the `PR checks` workflow and the pre-push hook all run it. Add a new check to the `check` script, not to CI, a hook or a skill.

Git hooks (husky, set up by `pnpm install`; CI skips them with `HUSKY=0`): `pre-commit` runs `scripts/git-hooks/check-staged-files.mjs` (blocks local environment and key files and lines that look like secrets), lint-staged (`lint-staged.config.ts`) and `pnpm typecheck`; `commit-msg` runs `scripts/git-hooks/commit-msg.mjs` (the Commits section; merges, reverts and `fixup!` pass); `pre-push` runs `pnpm check`. Never skip a hook with `--no-verify`; a failing hook stops the commit or push: fix the problem and run it again.

`.claude/settings.json` denies `git add -A`, `.` and `-u`, `git commit -a`, `--no-verify` and `--amend`; the PreToolUse hook `.claude/hooks/git-write-guard.mjs` blocks them however they are spelled.
