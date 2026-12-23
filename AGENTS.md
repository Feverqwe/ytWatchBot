# Repository guide

## Project overview

`ytWatchBot` is a long-running Node.js/TypeScript Telegram bot. It watches YouTube channels,
stores subscriptions and pending notifications in MariaDB, receives YouTube WebSub pushes, and
sends new-video notifications through Telegram.

The process has several cooperating loops rather than a request/response-only lifecycle. Keep
database state transitions, retry behavior, and concurrency limits intact when changing a flow.

## Sibling repository contract

- `ytWatchBot` and the adjacent `../twiMonBot` checkout are sibling projects maintained together.
  `ytWatchBot` owns YouTube video discovery/delivery behavior; `twiMonBot` owns multi-provider
  livestream monitoring behavior.
- Reusable infrastructure belongs under `src/shared/`. Every path and file below that directory
  must remain byte-for-byte identical in both repositories. Never add project-name checks or
  divergent implementations inside `shared`; expose stable project-specific inputs from outside.
- When changing a shared file, apply the same change to the corresponding sibling path in the same
  work session. Add/update relevant tests in both repositories and run `npm run shared:check` from
  either checkout before handoff.
- A reusable change outside `src/shared/` requires reviewing the sibling implementation and either
  moving the common part into `shared` or documenting why domain behavior must remain separate.
  Do not blindly copy provider, checker, sender, database, migration, configuration, or locale
  dictionary logic when their video/stream semantics differ.
- Shared dependency changes must be reflected in both `package.json` and lockfiles.
- Create Git commits only when the user explicitly requests them. Implementation, validation,
  and deployment requests do not by themselves authorize commits.
  When commits are requested, create them separately in each repository and report both commit
  IDs. Preserve unrelated local changes.
- If the sibling checkout is unavailable, `shared:check` may skip. In that case, do not claim the
  shared trees are synchronized; call out that sibling verification is still required.

## Repository map

- `src/main.ts` wires the application together and starts it as a module side effect.
- `src/chat/` and `src/shared/router.ts` implement Telegram commands and callback-query routing.
  Keep `src/chat/index.ts` as a pure entry point containing only re-exports; put lifecycle and
  route-registration logic in the other `src/chat/` modules.
- `src/checker.ts` discovers videos and creates per-chat delivery queue entries.
- `src/sender.ts` and `src/chatSender.ts` drain that queue and handle Telegram failures.
- `src/db/` contains Sequelize models, associations, and persistence operations.
- `src/shared/migrator.ts` and `src/migrations/` contain the Umzug runner and ordered schema changes.
- `src/shared/webServer.ts` manages the Express/HTTP lifecycle; `src/ytPubSub.ts` registers the
  WebSub callback and manages subscription renewal.
- `src/services/youtube.ts` is the YouTube Data API adapter.
- `src/shared/` contains infrastructure kept byte-identical with `twiMonBot`; `src/tools/`
  contains project-specific helpers.
- `src/locale/` contains the English and Russian user-facing message dictionaries.

More specific instructions live in `src/AGENTS.md`, `src/shared/AGENTS.md`,
`src/tools/AGENTS.md`, and `src/services/AGENTS.md`.

## Setup and commands

- Keep directory `index.ts` files declarative: `src/chat/index.ts` must only expose exports and must
  not contain application logic.

- Use the latest Node.js LTS release for the container runtime. Keep the major version in
  `.nvmrc` and `package.json` aligned with the Dockerfile.
- Install exact dependencies with `npm ci`.
- Use `example.env` as the list of supported environment variables. Never commit real tokens,
  chat IDs, callback secrets, or database credentials.
- `npm run typescript:check` performs the fastest repository-wide correctness check.
- `npm run lint` checks ESLint and Prettier; `npm run lint:fix` applies automatic fixes.
- `npm run shared:check` verifies that `src/shared/` matches the sibling repository.
- `npm run build` deletes `dist` and compiles the project.
- Run deterministic unit tests with `npm test -- --runInBand`. The test script enables Node's VM
  module support so Jest can load the same ESM dependencies as the CommonJS application build.

For ordinary TypeScript changes, run `npm run typescript:check` and `npm run lint`. Run a full
build when changing configuration, startup, imports, or emitted runtime behavior. Integration
testing needs disposable Telegram/YouTube credentials and MariaDB; do not point automated checks
at the production bot or database.

## Code conventions

- Follow `.prettierrc.json`: single quotes, no bracket spacing, trailing commas, 100-column width.
- Preserve the existing style of extensionless relative imports and default exports for the main
  class/function in a file.
- Prefer small focused changes over opportunistic rewrites of the large legacy modules.
- Use `getDebug('app:...')` for diagnostic output and `LogFile` only for the existing durable
  operational audit streams. Do not log secrets or full Telegram/YouTube credentials.
- Keep user-visible text in the locale dictionary and access it through `Locale.m`; keep all locale
  dictionaries key-compatible.
- Treat dates stored by Sequelize as `Date` values and preserve the code's explicit seconds,
  minutes, hours, and days conversions.
- Do not edit generated `dist/`, installed `node_modules/`, runtime `log/`, or local `.env` files.

## Change checklist

- Trace a change end to end: Telegram route -> DB subscription -> checker queue -> sender, or
  WebSub callback -> channel dirty state -> checker.
- Preserve idempotency. Scheduled jobs and WebSub deliveries can repeat, and overlapping work is
  intentionally guarded by `promiseLimit`, `getInProgress`, throttles, unique keys, and
  transactions.
- Consider cleanup and retry paths whenever adding persistent state.
- Update `example.env` and `appConfig.ts` together for configuration changes.
- Update this guide when commands, layout, runtime requirements, or architectural boundaries
  change.
