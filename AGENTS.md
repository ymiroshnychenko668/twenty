# Twenty: правила форка WebPlatform

## Пріоритетні правила WebPlatform

Цей блок має пріоритет над upstream-настановами нижче та локальними звичаями.
Він діє в усьому репозиторії та його вкладених сабмодулях.

- **Мова.** Ніколи не пишіть російською, незалежно від мови запиту або наявного
  контенту. Використовуйте українську для текстів користувачеві та англійську для
  ідентифікаторів і технічних матеріалів; це стосується також UI, документації,
  коментарів, prompts, прикладів і test fixtures.
- **Завершення роботи.** `main` — спільна інтеграційна гілка та джерело staging
  для UAT. Завершуйте готові й перевірені зміни злиттям у `main` відповідного
  репозиторію. Перед злиттям перевіряйте успіх обов’язкового CI для точного
  commit SHA; зберігайте чинні перевірки, coverage thresholds і межі довіри.
  Пропущені, скасовані чи невдалі jobs не є успіхом.
- **Очищення.** Після підтвердженого злиття видаляйте власні локальні й віддалені
  робочі гілки та тимчасові worktree через `git worktree remove` і
  `git worktree prune`. Спершу перевірте, що коміти є в `main` і немає незбережених
  змін. Зберігайте чужу й незавершену роботу; не використовуйте force для обходу
  перевірки. Наприкінці перевірте `git worktree list`; незавершені гілки, PR,
  worktree та блокування CI/доступу/конфліктів явно назвіть із наступним кроком.
- **Сабмодулі.** Спершу зливайте й публікуйте зміни в `main` вкладеного
  репозиторію, потім оновлюйте точний gitlink SHA у батьківському й зливайте його.
  Підтримуйте ці самі правила в `AGENTS.md` кожного вкладеного сабмодуля.
- **Інструкції та skills.** `AGENTS.md` — єдине джерело правил; `CLAUDE.md`
  підключає його через `@AGENTS.md`. Проєктні skills підтримуйте одночасно в
  `.agents/skills/<name>/` та `.claude/skills/<name>/`: однакові `name` і
  `description`, побайтно однакові scripts та reference assets; відрізнятися
  можуть лише власні шляхи й інструкції для інструмента. Codex UI metadata
  зберігайте в `agents/openai.yaml`. Нові skills і зміни обох копій додавайте
  одним комітом; перед злиттям порівнюйте їхні списки. Процедури репозиторію
  не повинні залежати від особистих чи системних skills.
- **Автотести.** Unit, integration і browser/e2e запускайте лише через GitHub
  Actions на довірених self-hosted раннерах у Proxmox. Команди тестів нижче —
  довідка для цих jobs; локальний запуск не замінює CI. Перевіряйте фактичні
  результати для commit SHA, що зливається.
- **Власники коду.** Native Twenty data, правила та API належать відповідним
  модулям Twenty. У батьківському WebPlatform нейтральний CRM workflow належить
  `payload-crm`, а Twenty REST protocol і mapping — `payload-twenty`.
  Не дублюйте цю бізнес-логіку в зовнішньому CRM runtime; взаємодійте через
  публічні контракти. Локальна композиція процесів належить host застосунку.

---

# CLAUDE.md

Twenty is an open-source CRM — an Nx / Yarn 4 monorepo. Main packages: `twenty-front` (React 18, Jotai, Linaria, Vite), `twenty-server` (NestJS, TypeORM, PostgreSQL, Redis, GraphQL), `twenty-shared` (isomorphic types/utils), `twenty-ui`, `twenty-sdk` (application definitions and runtime), `twenty-cli` (standalone CLI), `twenty-e2e-testing` (Playwright).

Match the surrounding code — the adjacent files in the directory you are editing beat any written rule, including for file naming, which varies by area. For product UI usage, `DESIGN.md` takes precedence over older screens; code remains the source of truth for values and component APIs.

## House rules

Where this repo differs from your defaults:

- Short-form `//` comments, never JSDoc blocks; comment only WHY (a constraint the code cannot express, still true for a reader who never saw your change), never WHAT.
- Types over interfaces (except when extending third-party interfaces); string literals over enums (except GraphQL enums); no `any`; descriptive generics (`TData`, not `T`).
- Named exports only. Functional components only.
- Prefer event handlers over `useEffect` for state updates.
- No abbreviations in names (`fieldMetadata`, not `fm`); constants in SCREAMING_SNAKE_CASE; component props types suffixed `Props`.
- Use existing guards and helpers before writing your own: `isDefined`, `isNonEmptyArray`, `isPlainObject`, … from `twenty-shared/utils`; `isNonEmptyString`, `isString`, `isNull`, `isObject`, … from `@sniptt/guards`. Reimplementing an existing util is the most common AI-authored defect here.
- Lingui for user-facing strings, `doNotTranslate()` from `twenty-shared/i18n` for text that must stay as written (error diagnostics, protocol tokens); Linaria (zero-runtime, styled-components pattern) for twenty-front styling.
- Before building or changing UI in `twenty-front` or `twenty-ui`, read `DESIGN.md` at the repo root.
- For Twenty product concepts, consult `packages/twenty-ui/src/icon/icon-dictionary.md` and use the canonical icon.
- Import icons from `twenty-ui/icon`, never directly from `@tabler/icons-react`; action and status concepts should use their action or status icons.
- Test behavior, not implementation: query by user-visible text/roles, `@testing-library/user-event` for interactions.

## Comment sparingly

Most code is self-explanatory and a comment on it is just noise — cognitive overhead to read and maintenance debt to keep accurate. Only comment code that is genuinely unintuitive or complex: a non-obvious why , a workaround, a subtle invariant, a deliberate deviation from the obvious approach. Do not narrate what the code does — the code already says that. When a comment truly earns its place, keep it as terse as possible. This overrides matching the surrounding file's comment density. Write lean even in a verbose file.

Two or three lines, and a hard ceiling of five. "Terse" is not relative: much of this repo predates the rule and carries paragraph-length comments, so a file you are editing is not evidence of the standard — it is usually the thing the rule exists to stop spreading. If the why will not fit in five lines, the explanation belongs in a module docstring, a README or an ADR, and the comment is one line pointing there.

The same ceiling applies to a comment's neighbours: do not restate one fact in the Dockerfile, the manifest and the code that reads it. Put it once, where a reader hits it first, and let the others be silent.

Docstrings carry the what and the design; they are not exempt from terseness, but they are the right home for anything a comment is too small to hold.

## Commands

```bash
bash packages/twenty-utils/setup-dev-env.sh   # Postgres/Redis + DB init; only for tasks needing a running app
yarn start                                    # front + server + worker

npx jest path/to/file.spec.ts --config=packages/<pkg>/jest.config.mjs   # single test file (preferred)
npx vitest run --root packages/twenty-ui --project unit <file>          # twenty-ui runs on vitest, not jest
npx nx test twenty-server                     # package unit tests (same for twenty-front, ...)
npx nx run twenty-server:test:integration:with-db-reset
npx nx storybook:build twenty-front && npx nx storybook:test twenty-front

npx nx lint:diff-with-main twenty-server      # diff-based lint (fast; add --configuration=fix); run with typecheck after changes
npx nx fmt <pkg>                              # format
npx nx build twenty-shared                    # required before building/testing packages that depend on it
npx nx database:reset twenty-server
npx nx run twenty-front:graphql:generate      # after GraphQL schema changes (--configuration=metadata for metadata schema)
```

## Gotchas

- **`twenty-shared/dist` is per-branch state nothing tracks.** After switching branches or editing `twenty-shared`, run `npx nx build twenty-shared --skip-nx-cache` before trusting any typecheck or test failure in a dependent package.
- **Nx caching can serve a stale pass.** To verify a fix, run `npx tsgo -p tsconfig.json --noEmit` in the package directly rather than `nx typecheck`.
- **Do not commit translation catalogs unless translations are the task.** `lingui extract`/`compile` regenerate `packages/twenty-server/src/engine/core-modules/i18n/locales/*.po` and `locales/generated/*` with thousands of lines of churn as a side effect of touching any `msg` string. The i18n pipeline maintains them; leave them out of your commit.
- **Commit messages must not carry AI attribution.** CI rejects commits containing `@anthropic.com` co-author trailers or "Generated with Claude Code" lines.
- **Upgrade commands** (`packages/twenty-server/src/database/commands/upgrade-version-command/`): add or edit files only under the current `TWENTY_CURRENT_VERSION` directory, with a real epoch-ms timestamp strictly greater than every existing one in that directory — CI enforces both, and the upgrade cursor silently skips a command that sorts before an already-applied one. Instance commands implement `up` and `down`; workspace commands only implement `runOnWorkspace`, since nothing ever runs a `down` on them. Never rewrite committed command logic. Keep command-only helpers and constants in the version folder, never in runtime modules, and never make runtime code branch on migration state. See `packages/twenty-server/docs/UPGRADE_COMMANDS.md`.
- **Entity file changes need a generated instance command**: `npx nx run twenty-server:database:migrate:generate --name <name> --type <fast|slow>` (slow = adds a data-backfill step).
- A read-only Postgres MCP server is configured in `.mcp.json` for inspecting workspace data, metadata, and migration results. Writes go through the CLI commands above.
- E2E login: click "Continue with Email" and use the prefilled credentials.
