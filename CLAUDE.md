# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

The import above pulls in the project-wide agent guidelines (code quality,
TypeScript-only rule for new code, performance hot paths, commit/PR
conventions). Read it — those rules are binding. The sections below add the
practical commands and architectural map a fresh session needs.

## Common commands

Node 22+ is required (`engines.node: >=22`, `.nvmrc` pins the dev version).
The repo is an npm workspaces monorepo; root scripts orchestrate the workspaces.

| Task | Command |
| --- | --- |
| Install (root + all workspaces) | `npm install` |
| Build server only | `npm run build` (TS project references via `tsc --build`) |
| Build everything (workspaces + docs) | `npm run build:all` |
| Continuous TS rebuild | `npm run watch` (run in root or a specific `packages/*`) |
| Format + autofix lint | `npm run format` (= `prettier --write` + `eslint --fix`) |
| CI-style check (no writes) | `npm run ci-lint` |
| Full test suite (what CI runs) | `npm test` (build → mocha → ci-lint → workspace tests) |
| Server tests only, no build/lint | `npm run test-only` |
| Single test file | `NODE_ENV=test npx mocha test/<file>.ts` (mocha auto-loads `ts-node/register` via `.mocharc.js`) |
| Filter by test name | `NODE_ENV=test npx mocha 'test/**/*.[jt]s' --grep "<pattern>"` |
| Per-workspace tests | `npm run test:admin-ui` / `test:server-api` / `test:streams` |
| Start the server | `npm start` (runs `bin/signalk-server`, requires `npm run build` first) |
| Sample data run | `bin/nmea-from-file` or `bin/n2k-from-file` |

The `signalk-server` binary loads `./dist`, so an unbuilt tree won't start —
run `npm run build` (or `build:all` for the admin UI) before `npm start`.

Mocha config lives in `.mocharc.js`: it registers `ts-node`, accepts `.ts`,
`.tsx`, and `.js`, and uses a 20s timeout. Tests live in `test/` (server
integration/unit) and `packages/*/src/**/*.test.ts` or `packages/*/test/`
(per-workspace). The root `npm test` covers all of them; the per-workspace
scripts are useful when iterating on one package.

## Repository layout

This is an npm workspaces monorepo. Top-level pieces:

- `src/` — the server (TypeScript, compiles to `dist/`). `index.js` at the
  repo root just re-exports `./dist`.
- `bin/` — CLI entry points (`signalk-server`, `signalk-server-setup`,
  `signalk-generate-token`, plus sample-data launchers like `nmea-from-file`).
- `packages/` — published workspaces:
  - `server-api` (`@signalk/server-api`) — public TypeScript API surface for
    plugins (delta types, provider interfaces, etc.). Import from here, not
    from `src/`, when adding plugin-facing types.
  - `streams` (`@signalk/streams`) — the pipe-element library used by data
    providers (NMEA0183/2000 parsers, file/serial/tcp/udp sources).
  - `server-admin-ui` — React/Vite admin web app (the legacy version is in
    `packages/server-admin-ui` and is **not actively maintained** — eslint
    explicitly ignores it; check before editing).
  - `server-admin-ui-dependencies`, `resources-provider-plugin`,
    `typedoc-theme`, `assemblyscript-plugin-sdk` — supporting workspaces.
- `test/` — server-level mocha tests (mix of `.js` and `.ts`).
- `docs/` — user and developer docs (the developer-facing index is
  `docs/develop/README.md`; plugin and REST API guides under
  `docs/develop/plugins/` and `docs/develop/rest-api/`).
- `samples/`, `settings/` — sample NMEA data and example settings files used
  by the `bin/*-from-file` launchers and tests.

## High-level architecture

Signal K Server's job is to ingest marine data from many sources, normalise
it into Signal K **deltas**, maintain a current full-tree model, and fan
those deltas out to subscribers (WebSocket clients, plugins, REST consumers).
Understanding the path a delta takes is the key to navigating `src/`.

### Startup

1. `bin/signalk-server` → `dist/index.js` (built from `src/index.ts`).
2. `src/index.ts` constructs `Server`, which wires up Express + helmet +
   compression, loads `SecurityConfig`, then composes the central `app` object
   that mixes `ServerApp`, `WithConfig`, `SignalKMessageHub`, `PluginManager`,
   `WithSecurityStrategy`, `IRouter`, `WithWrappedEmitter`, and
   `WithProviderStatistics` (see `src/app.ts` for the type).
3. The same `app` instance is passed everywhere — to APIs, plugins, providers,
   and interfaces. Anything you add that needs server services hangs off this
   composed type.

### Ingestion → fan-out pipeline

```
provider (pipeElements) ──► handleMessage(delta)
                              │
                              ├─► DeltaChain (mutating handlers, including security)
                              │
                              ├─► FullSignalK (full-model snapshot, REST GET source)
                              │
                              ├─► DeltaCache  ──► REST `*/values` and replay
                              │
                              ├─► StreamBundle (per-path Bacon-style streams)
                              │
                              └─► SubscriptionManager ──► per-client callbacks
                                                          │
                                                          └─► WS / TCP interfaces
                                                              (BackpressureManager
                                                               throttles slow clients)
```

Key files for each stage:

- **Providers** — `src/pipedproviders.ts` builds a `PipedProvider` from a
  config of `pipeElements` (each is a class from `@signalk/streams` or a
  custom one). The terminal element calls `app.handleMessage(id, delta)`.
- **Delta chain / mutation** — `src/deltachain.ts`, `src/deltaeditor.ts`.
  Security (`src/security.ts`, `src/tokensecurity.ts`) plugs in here.
- **Full model** — `FullSignalK` from `@signalk/signalk-schema`, owned by the
  `Server` and exposed via `app.signalk`.
- **Delta cache** — `src/deltacache.ts` (last-value cache; serves
  `signalk/v1/api/.../values`).
- **Stream bundle** — `src/streambundle.ts` exposes per-path observable
  streams; `src/subscriptionmanager.ts` filters them per client subscription.
- **Interfaces (output)** — `src/interfaces/`:
  - `ws.ts` — Signal K v1 WebSocket (Primus + plain `ws`)
  - `tcp.ts`, `nmea-tcp.ts` — TCP servers
  - `rest.js` — REST endpoints walking the full model
  - `plugins.ts` — plugin loader
  - `wasm.ts` — WASM plugin host
  - `appstore.js`, `webapps.js`, `mfd_webapp.ts`, `applicationData.js`,
    `unitpreferences-api.js`, `playground.js`, `logfiles.js` — admin/UI
    surface
- **Backpressure** — `src/BackpressureManager.ts` drops/queues per slow WS
  client to keep the fan-out path bounded.

### v2 REST APIs

`src/api/` hosts the v2 APIs (`autopilot`, `course`, `history`,
`notifications`, `radar`, `resources`, `weather`, plus `discovery`, `apps`,
`security`, `streams`). `src/api/index.ts` exports `startApis(app)` which
mounts each one under `/signalk/v2/api/...` and registers OpenAPI docs via
`src/api/swagger.ts`. v2 endpoints are operation-oriented (issue commands)
rather than just exposing the data tree — see `docs/develop/README.md` for
the design rationale.

Provider patterns referenced from `AGENTS.md`
(`ResourceProvider`, `WeatherProvider`, `AutopilotProvider`,
`HistoryProvider`) are defined in `@signalk/server-api` (the
`packages/server-api` workspace). Plugins register themselves via
`app.register*Provider(...)`.

### Plugins and webapps

Plugins are NPM packages with the `signalk-node-server-plugin` keyword.
`src/interfaces/plugins.ts` discovers them under the user's settings
directory (`~/.signalk/node_modules` by default), instantiates them with the
shared `app`, and manages their lifecycle (start/stop, config schema,
status). `src/wasm/` + `src/interfaces/wasm.ts` provide the same lifecycle
for WASM plugins. Webapps (NPM keyword `signalk-webapp`) are static bundles
served by `src/interfaces/webapps.js`.

When extending plugin-facing functionality, add types/interfaces to
`packages/server-api/src/`, not to `src/`. Plugins import from
`@signalk/server-api`, so types put elsewhere aren't visible to them.

### Settings

The user's data lives outside the repo at `~/.signalk/` (or
`$SIGNALK_NODE_CONFIG_DIR`): `settings.json`, `defaults.json`,
`security.json`, plugin configs under `plugin-config-data/`, installed
plugins under `node_modules/`. Tests use fixtures under
`test/server-test-config/` and `test/plugin-test-config/`.

## Conventions worth knowing before editing

- **TypeScript for new code.** A lot of existing files are still `.js`
  (notably parts of `src/interfaces/` and many tests). Don't convert
  opportunistically — `AGENTS.md` forbids drive-by refactors. New files: TS.
- **The `app` object is the dependency-injection seam.** Don't reach for
  module-level singletons; accept the composed `app` type and use the
  capability interfaces declared in `src/app.ts` and `@signalk/server-api`.
- **Hot-path discipline (see `AGENTS.md` § Performance).** Anything touching
  `streambundle`, `subscriptionmanager`, `deltacache`, `BackpressureManager`,
  or `interfaces/ws.ts` runs per-delta per-client. Guard `debug()` args,
  build objects in final shape, avoid lodash on these paths.
- **ESLint ignores.** `packages/server-admin-ui` (legacy), `**/dist`,
  `**/public`, AssemblyScript sources, and generated WASM bindings are
  excluded — see `eslint.config.js` for the full list before assuming a file
  is lint-clean.
- **Never bump version numbers.** `package.json` versions across the
  workspaces are managed by maintainers at release time (also stated in
  `AGENTS.md` and `CONTRIBUTING.md`).
