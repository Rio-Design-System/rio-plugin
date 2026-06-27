# Rio Designs — Figma Plugin

A Figma plugin (v2.0.0) that imports AI-generated designs from the **Rio Designs** backend
into Figma, exports selected layers back to the backend, manages a UI component library,
prototyping, and points/subscription flows.

The codebase follows **Clean Architecture** (Domain → Application → Infrastructure →
Presentation), and the UI is a **React 19** app bundled into a single `dist/ui.html`.

---

## Table of Contents

1. [Requirements](#requirements)
2. [Project structure](#project-structure)
3. [How the build works](#how-the-build-works)
4. [Running locally (development)](#running-locally-development)
5. [Loading the plugin into Figma](#loading-the-plugin-into-figma)
6. [Configuration — what you can change](#configuration--what-you-can-change)
7. [Building & publishing to Figma production](#building--publishing-to-figma-production)
8. [Common tasks / FAQ](#common-tasks--faq)

---

## Requirements

- **Node.js** ≥ 18 (for ESM/`fs.watch` recursive support and esbuild 0.27).
- **npm** (a `package-lock.json` is committed — use `npm ci` for reproducible installs).
- **Figma desktop app** (plugin development requires the desktop app, not the browser).
- Access to the **Rio backend** (local at `http://localhost:5000`, or the deployed Cloud Run URL).

Install dependencies once:

```bash
npm install      # or: npm ci   (clean, lockfile-exact install)
```

---

## Project structure

```
rio-plugin/
├── build.js                 # esbuild build script (UI + plugin code)
├── manifest.json            # Figma plugin manifest (id, name, entry points, permissions)
├── package.json             # scripts & dependencies
├── tsconfig.json            # TS config + path aliases (@domain, @application, …)
├── .env                     # DEV env  → BACKEND_URL=http://localhost:5000
├── .env.production          # PROD env → BACKEND_URL=https://…run.app
├── dist/                    # build output: code.js + ui.html  (git-ignored)
└── src/
    ├── main.ts              # plugin sandbox entry point (wires everything together)
    ├── domain/              # entities, value-objects, interfaces (pure business logic)
    ├── application/         # use-cases + services (import/export, access control, parsing)
    ├── infrastructure/      # Figma API adapters: node repo, creators, exporters, mappers
    ├── shared/              # constants (plugin-config, access-control) + shared types
    └── presentation/
        ├── handlers/        # plugin-message.handler.ts (sandbox ↔ UI messaging)
        └── ui/              # React app: screens, sections, hooks, context, styles, assets
```

Two separate bundles are produced:

| Bundle | Entry | Output | Runs in |
|--------|-------|--------|---------|
| Plugin code | `src/main.ts` | `dist/code.js` | Figma plugin **sandbox** (no DOM) |
| UI | `src/presentation/ui/index.tsx` | `dist/ui.html` | Figma plugin **iframe** (React + DOM) |

---

## How the build works

Everything is driven by [`build.js`](build.js) using **esbuild**. There is no webpack/vite.

1. It reads an env file (`.env` for dev, `.env.production` for prod) and injects
   `BACKEND_URL` into the code via esbuild `define` (`process.env.BACKEND_URL`).
2. **UI build**: bundles the React `index.tsx` + all CSS into JS/CSS in memory, then inlines
   both into `ui.html` (Figma requires a single self-contained HTML file — no external assets).
   Images (png/svg/jpg…) are inlined as `dataurl`.
3. **Code build**: bundles `src/main.ts` → `dist/code.js`.
4. In **prod** mode it minifies and **drops all `console.*`** calls; in dev it keeps a sourcemap.

---

## Running locally (development)

```bash
npm run dev        # watch mode: rebuilds dist/ on every change, uses .env (localhost:5000)
```

Other scripts:

```bash
npm run build:local   # one-off dev build (uses .env)
npm run build         # production build (uses .env.production, minified, no console)
npm run clean         # remove dist/
npm run rebuild       # clean + production build
```

> **Note:** there is no live-reload inside Figma. After a rebuild, re-run the plugin in Figma
> (or use Figma's "Hot reload plugin" option, see below) to pick up the new `dist/`.

---

## Loading the plugin into Figma

1. Open the **Figma desktop app**.
2. Menu → **Plugins → Development → Import plugin from manifest…**
3. Select this project's [`manifest.json`](manifest.json).
4. Run it via **Plugins → Development → Rio Designs**.
5. (Optional) Enable **Plugins → Development → Hot reload plugin** so Figma re-reads `dist/`
   automatically when `npm run dev` rebuilds.

---

## Configuration — what you can change

This is the part to read **before changing anything**. Settings are grouped by how often /
safely they can change.

### 1. Backend URL — **change per environment, not in code**

Set in the env files (these are the source of truth, injected at build time):

- [`.env`](.env) → `BACKEND_URL=http://localhost:5000` (development)
- [`.env.production`](.env.production) → `BACKEND_URL=https://rio-back-end-...run.app` (production)

The fallback lives in [`src/shared/constants/plugin-config.ts`](src/shared/constants/plugin-config.ts)
(`ApiConfig.BASE_URL`). **Prefer editing the `.env` files** — only touch the fallback if you
need to change the default-when-unset value.

> ⚠️ `.env` and `.env.production` are git-ignored. If you clone fresh, you must recreate them,
> or the build fails with `❌ Environment file … not found!`.

### 2. Access control (allow-list) — `src/shared/constants/access-control.ts`

[`ALLOWED_USER_IDS`](src/shared/constants/access-control.ts) is a hard-coded array of Figma
user IDs allowed to use the plugin. **To grant/revoke access, add/remove an ID here and rebuild.**
This is gated client-side; sensitive operations should also be enforced by the backend.

### 3. Plugin window & defaults — `src/shared/constants/plugin-config.ts`

Safe to tune:

- `PluginConfig.UI_WIDTH` / `UI_HEIGHT` — plugin window size (400×700).
- `Defaults` — default node size, stroke, opacity, corner radius, font size, spacing, padding.
- `PageArrangement.SPACING` — gap between imported pages.
- `defaultModel` / `defaultDesignSystem` — fallback AI model & design system.
- `MAX_PAYLOAD_BYTES` — max JSON body for backend requests (5 MB). Changing this **must match**
  the backend's limit, otherwise large saves will fail server-side.

### 4. Timing, API paths, message types — `src/presentation/ui/utils/constants.ts`

- `POLLING_INTERVAL_MS`, `*_TIMEOUT_MS` — polling/timeout tuning (safe).
- `API_PATHS` — backend route paths. **Only change these if the backend routes change** —
  they must stay in sync with the server.
- `MESSAGE_TYPES` — sandbox ↔ UI message names. Change only with the matching handler in
  [`plugin-message.handler.ts`](src/presentation/handlers/plugin-message.handler.ts).

### 5. Manifest — `manifest.json`

- `name` (`"Rio Designs"`) and `id` (`"1607375783904843279"`) — **do NOT change `id`** once
  published; it ties to the published plugin on Figma. Changing it creates a different plugin.
- `networkAccess.allowedDomains` — currently `"*"`. For a stricter/safer production release,
  consider restricting this to the actual backend domain(s).
- `permissions` — `currentuser`, `activeusers`.

---

## Building & publishing to Figma production

### Step 1 — Produce a production build

```bash
npm run rebuild      # clean + npm run build  (uses .env.production, minified)
```

Confirm the console prints the **production** backend URL:

```
🔧 Production 🚀  · API: https://rio-back-end-...run.app
```

This writes `dist/code.js` and `dist/ui.html`. These are the files Figma actually ships.

### Step 2 — Verify in Figma desktop

Import/run the plugin (see above) against the production build and smoke-test the main flows
(login/access, import AI design, export selection, UI library).

### Step 3 — Publish on Figma

1. Figma desktop → **Plugins → Development → Rio Designs → Publish…**
   (or **Manage plugins** → select the plugin → **Publish / Publish new version**).
2. Fill in store listing details: name, summary, description, tags, icon (128×128) and
   cover art (required by Figma's review).
3. Choose visibility: **Public** (Figma Community, requires review) or **Private / shared
   only with your org** (no public review — typical for an internal tool like this).
4. Submit. For public plugins Figma runs a review before it goes live; private org plugins
   publish immediately.

### Step 4 — Releasing updates

- Bump `version` in [`package.json`](package.json) (e.g. `2.0.0 → 2.0.1`) for your own tracking.
- Re-run `npm run rebuild`, then **Publish new version** in Figma. Keep the **same manifest `id`**.

> 🔐 **Pre-publish checklist:** built from `.env.production`, `ALLOWED_USER_IDS` is current,
> `MAX_PAYLOAD_BYTES` matches the backend, and (recommended) `networkAccess.allowedDomains`
> is scoped down from `"*"`.

---

## Common tasks / FAQ

**"I changed code but Figma shows the old UI."**
Rebuild (`npm run dev` or `npm run build:local`) and re-run the plugin, or enable Hot reload.

**"Build fails: Environment file .env not found."**
Recreate `.env` / `.env.production` (git-ignored). Minimum content: `BACKEND_URL=...`.

**"How do I point the plugin at a different backend?"**
Edit the relevant `.env` file and rebuild. Don't hard-code URLs in components — use
`ApiConfig.BASE_URL` / `API_BASE_URL`.

**"How do I add a new user / give someone access?"**
Add their Figma user ID to `ALLOWED_USER_IDS` in
[`src/shared/constants/access-control.ts`](src/shared/constants/access-control.ts) and rebuild/publish.

**"Where do I add a new backend endpoint call?"**
Add the path to `API_PATHS` in [`constants.ts`](src/presentation/ui/utils/constants.ts) and
call it through the `useApiClient` hook (handles headers + payload-size guard).

---

_License: MIT._
