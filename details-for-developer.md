# Developer Documentation — Git Branching Playground & Real-Time Dashboard

> **Version:** `1.0.0`  
> **Last Updated:** `2026-12-11` (`2026-12-11T15:22:55+05:30`)  
> **Maintainer Note:** This is living documentation. When adding or modifying features, update the relevant section(s), add cross-references, update the **Last Updated** timestamp, and refresh the **Table of Contents**.

---

## Table of Contents

1. [1. Project Overview](#1-project-overview)
2. [2. Tech Stack](#2-tech-stack)
3. [3. File Structure](#3-file-structure)
4. [4. Key Components](#4-key-components)
5. [5. Routing Structure](#5-routing-structure)
6. [6. API Endpoints & WebSocket Protocol](#6-api-endpoints--websocket-protocol)
7. [7. Styling System](#7-styling-system)
8. [8. Environment Variables](#8-environment-variables)
9. [9. Scripts & Commands](#9-scripts--commands)
10. [10. Dependencies](#10-dependencies)
11. [11. Deployment Notes](#11-deployment-notes)
12. [12. Future Sections (Placeholder)](#12-future-sections-placeholder)

---

## 1. Project Overview

- **Project Name:** `git-branch-dashboard` (presented in UI as **Git Branching Playground** and **Git Branch Dashboard — Real-Time Developer Panel**)
- **Description:** A dual-mode web application combining:
  1. An **in-browser Git Branching Playground & Visual Simulator** (`index.html` + `app.js`) that lets learners experiment safely with Git commands in a simulated terminal and SVG commit graph without touching a real repository.
  2. A **Real-Time Git Branch Dashboard** (`dashboard.html` + `dashboard.js` + `server.js`) backed by a local Node.js server that monitors and manipulates the actual local `.git` repository (`simple-git` + `chokidar` + WebSockets).
- **Main Purpose / Goal:**
  - Teach Git branching, switching, merging, and workflow strategies (Feature Branch, GitHub Flow, Gitflow) interactively.
  - Provide developers with a live visual control panel to inspect branches, commit history, working tree status, and execute Git actions (`switch`, `create`, `merge`, `delete`, `push`, `fetch`) in real time.
- **Target Audience:**
  - Software engineering learners practicing Git branching concepts.
  - Developers wanting a lightweight local UI to monitor and manage branches in a Git repository.

> **Architectural Decision Note:**  
> The playground (`app.js`) intentionally runs an **isolated in-memory simulation** rather than calling `server.js` APIs. This allows destructive or experimental learning commands (e.g., `git reset`, `git branch -d`) and preset workflow demos without mutating the actual repository. Meanwhile, `dashboard.html` connects directly to `server.js` to operate on the live repository.

---

## 2. Tech Stack

| Layer | Technology / Details | Source |
| :--- | :--- | :--- |
| **Frontend** | Vanilla HTML5, CSS3, ES6+ JavaScript (no frontend framework or bundler) | `index.html`, `app.js`, `dashboard.html`, `dashboard.js` |
| **Styling** | Custom CSS with CSS Custom Properties (design tokens), glassmorphism, Google Fonts (`Inter`, `JetBrains Mono`) | `style.css`, `dashboard.css` |
| **Backend** | Node.js + Express (`^4.18.2`), `http`, WebSocket (`ws` `^8.16.0`) | `server.js`, `package.json` |
| **Git & File Watching** | `simple-git` (`^3.22.0`) for Git commands; `chokidar` (`^3.6.0`) for `.git` ref watching | `server.js`, `package.json` |
| **Database** | None — repository state is read directly from Git (`.git/`) on the backend and held in memory on the frontend | `server.js`, `app.js`, `dashboard.js` |
| **Authentication** | None implemented (designed for local `localhost` execution; relies on local Git credentials for `push`/`fetch`) | `server.js` |
| **State Management** | Plain JavaScript `state` objects (`state` in `app.js` using `Set` + plain maps; `state` in `dashboard.js` with signature diffing `lastSignature` / `lastLogSig`) | `app.js`, `dashboard.js` |
| **Build Tools** | None (static files served directly; `npm run build` is a no-op echo script) | `package.json` |
| **Package Manager** | `npm` (`package-lock.json` present; tested locally on Node `v24.14.1` / npm `11.11.0`) | `package.json`, `package-lock.json` |
| **Deployment** | Static hosting config for Vercel (`vercel.json`) + local Node.js runtime (`node server.js`) | `vercel.json`, `readme.md` |

---

## 3. File Structure

```text
git-branches/
├── .git/                   # Local Git repository metadata watched by chokidar
├── node_modules/           # Installed npm packages (gitignored)
├── .gitignore              # Ignores node_modules, logs, .env*, OS & IDE files
├── package.json            # Project manifest ("git-branch-dashboard"), scripts, dependencies
├── package-lock.json       # Locked npm dependency tree
├── vercel.json             # Vercel static hosting config (cleanUrls + /dashboard rewrite)
├── server.js               # Node.js Express + WebSocket server, chokidar watcher, REST API
├── index.html              # Git Branching Playground UI + floating dashboard launcher
├── app.js                  # Playground state machine, terminal simulator, SVG graph renderer
├── style.css               # Design system & theme styles (dark/light) for index.html
├── dashboard.html          # Real-Time Git Branch Dashboard UI (sidebar, cards, log, modals)
├── dashboard.js            # Dashboard controller (WebSocket client, REST API calls, DOM rendering)
├── dashboard.css           # Dark glassmorphism styles, layout grid, drawers, modals, toasts
├── readme.md               # End-user quick start, feature guide, and troubleshooting docs
├── branch.md               # Personal study notes and historical commit log snapshot
├── main.md                 # Scratch/practice text file used during Git branch exercises
├── branch2.md              # Scratch/practice text file used during Git branch exercises
├── feature3.md             # Scratch/practice text file used during Git branch exercises
└── details-for-developer.md # This comprehensive technical documentation file
```

### File Responsibilities Summary

- **`server.js`**: Serves static files from `REPO_PATH` and exposes both REST endpoints (`/api/*`) and a WebSocket server on port `3001`. Uses `simple-git` instead of raw shell `exec` for safer Git invocation.
- **`index.html` / `app.js` / `style.css`**: Self-contained educational playground. Includes an inline launcher script in `index.html` (`#git-dashboard-launcher`) that pings `http://localhost:3001/api/status` and connects to `ws://localhost:3001` to display live branch status.
- **`dashboard.html` / `dashboard.js` / `dashboard.css`**: Full-screen developer dashboard organized into a collapsible sidebar, top action bar, 4-card stats strip, Branch Explorer grid, Commit Log panel, slide-up Commit Inspector drawer, and confirmation modals.
- **`main.md`, `branch2.md`, `feature3.md`**: Lightweight practice files created during local Git branching tests across branches (`main`, `feature1`, `feature2`, `feature3`, `bugfix1-css-f1`).

---

## 4. Key Components

Because this project uses Vanilla JS rather than a component framework, logical components are structured as DOM regions paired with dedicated rendering/controller functions.

### A. Backend Components (`server.js`)

| Component / Function | Location | Purpose | Parameters / Inputs | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **HTTP + Express + WS Server** | `server.js` (`app`, `server`, `wss`) | Serves static files, JSON REST API, and broadcasts WebSocket updates | `PORT` (`3001`), `REPO_PATH` (`process.cwd()`) | `express`, `cors`, `http`, `ws` |
| **`chokidar` Ref Watcher** | `server.js` (lines 64–111) | Watches `.git/refs/heads`, `.git/packed-refs`, and `.git/HEAD` for branch creation, deletion, or pointer moves; debounced by `300ms` via `scheduleBranchUpdate(reason)` | `reason: string` | `chokidar`, `fs`, `path` |
| **`getBranchData()`** | `server.js` (lines 114–193) | Aggregates local/remote branches, ahead/behind counts, working tree status, and recent commit graph via `simple-git` | None (uses `git` bound to `REPO_PATH`) | `simple-git` |
| **`broadcast(event, data)` / `broadcastBranchUpdate(reason)`** | `server.js` (lines 45–52, 86–94) | Serializes `{ event, data, timestamp }` and pushes to all `WebSocket.OPEN` clients | `event: string`, `data: object`, `reason: string` | `ws` |

### B. Playground Components (`index.html` & `app.js`)

| Component / Function | File Path | Purpose | State / Parameters | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **Playground State Engine** | `app.js` (`state`, `resetToDefaultRepoState()`, `createCommitObject()`) | Holds simulated `commits`, `branches`, `head`, `activeCommitHash`, `commitCounter`, `activeTab`, `completedChallenges` | `message: string`, `parents: string[]` | Browser DOM |
| **Terminal Simulator** | `app.js` (`executeGitCommand(rawCmd)`, `appendLog(text, className)`) | Parses and executes simulated `help`, `clear`, `git status`, `git commit -m`, `git branch [-d/-D]`, `git checkout [-b]`, `git switch [-c]`, `git merge`, `git log`, `git reset` | `rawCmd: string` | `state`, `#terminal-output`, `#terminal-input` |
| **SVG Commit Graph Renderer** | `app.js` (`calculateGraphLayout()`, `renderGraph()`, `generateEdgeBezierPath()`) | Computes `x`/`y`/lane layout and renders Bezier edges (`#edges-layer`), commit nodes (`#nodes-layer`), and clickable branch badges (`#branches-layer`) | Reads `state.commits`, `state.branches`, `state.head` | `#git-graph-svg` |
| **Inspector Footer** | `app.js` (`renderInspector()`) | Displays hash, message, parent hashes, and branch/`HEAD` pointers for `state.activeCommitHash` | Reads `state.activeCommitHash` | `#inspector-content` |
| **Workflow Guides Loader** | `app.js` (`loadWorkflowDemo(workflowType)`) | Loads preset branch graphs for `'feature-branch'`, `'github-flow'`, and `'gitflow'` | `workflowType: string` | `.load-workflow-btn` |
| **Cheatsheet Filter & Runner** | `app.js` (`renderCheatsheet(filterText)`) | Filters `cheatsheetData` and populates terminal input on `▶ Run` click | `filterText: string` | `#cheatsheet-search`, `#cheatsheet-cards-container` |
| **Challenges Tracker** | `app.js` (`checkChallenges(actionType, payload)`, `completeChallenge(id)`) | Tracks completion of 4 branching exercises (`feature/login` lifecycle) and updates `#completed-count` | `actionType: string`, `payload: object`, `id: number` | `#tab-challenges` |
| **Floating Dashboard Launcher** | `index.html` (`#git-dashboard-launcher`, inline `<script>` lines 402–451) | Shows live connection dot and current branch from `server.js`, linking to `dashboard.html` | Connects to `ws://localhost:3001` & `/api/status` | `WebSocket`, `fetch` |

### C. Real-Time Dashboard Components (`dashboard.html` & `dashboard.js`)

| Component / Function | File Path | Purpose | Parameters / State | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **WebSocket Client** | `dashboard.js` (`connectWebSocket()`, `onLiveBranchUpdate(data, timestamp)`) | Maintains auto-reconnecting (`3s`) connection to `ws://localhost:3001`; compares `state.lastSignature` to avoid redundant DOM repaints | `data: object`, `timestamp: string` | `WebSocket`, `updateWsStatus()` |
| **API Client Wrapper** | `dashboard.js` (`api(endpoint, options)`) | Wraps `fetch` against `http://localhost:3001/api` with JSON headers and offline fallback message | `endpoint: string`, `options: RequestInit` | `fetch` |
| **Sidebar & Branch List** | `dashboard.js` (`renderSidebarBranchList()`, `updateSidebarRepoInfo()`) | Renders collapsible sidebar, WS status bar, working tree counts (`M`/`S`/`?`), search filter, and clickable branch items | Reads `state.branches`, `state.currentBranch` | `#sidebar`, `#sidebar-branch-list` |
| **Branch Cards Grid** | `dashboard.js` (`renderBranchCards()`, `renderBranchCard(b)`, `getBranchStyle(name)`) | Renders color-coded branch cards with hover SHA tooltip, ahead/behind pills, and Switch / Merge / Delete actions (`PROTECTED_BRANCHES = ['main', 'master']`) | `b: BranchObject` | `#branch-cards-grid` |
| **Commit Log Panel** | `dashboard.js` (`loadCommitLog(silent)`) | Fetches `/api/log` and renders commit timeline with lane colors, ref tags, and SHA click-to-copy (`state.lastLogSig` deduplication) | `silent: boolean` | `#commit-log-container` |
| **Commit Inspector Drawer** | `dashboard.js` (`inspectCommit(...)`) | Slide-up bottom drawer showing Short SHA, Full SHA, Branch, Author, Message, and Date/Time with click-to-copy | `hash, message, author, date, shortHash, branchName` | `#inspector-drawer`, `copyToClipboard()` |
| **Action Modals & Toasts** | `dashboard.js` (`openModal`, `closeModal`, `toast`, `switchBranch`, `createBranch`, `mergeBranch`, `deleteBranch`, `pushBranch`, `fetchAll`) | Handles Create Branch (`#modal-create-branch`), Merge (`#modal-merge`), Delete (`#modal-delete`), and timed toast notifications | Modal IDs / form inputs | `#toast-container` |

> **Architectural Decision Note (Flicker Prevention):**  
> `dashboard.js` builds compact state signatures (`state.lastSignature` and `state.lastLogSig`) before re-rendering branch cards or commit logs. When `chokidar` fires multiple file-system events during a single Git operation, identical payloads are ignored cleanly.

---

## 5. Routing Structure

### Static & Web Page Routes

| Route | Served By | Target File | Notes |
| :--- | :--- | :--- | :--- |
| `/` | `express.static` / Vercel | `index.html` | Default entry point: Git Branching Playground |
| `/index.html` | `express.static` / Vercel | `index.html` | Explicit playground route |
| `/dashboard.html` | `express.static` / Vercel | `dashboard.html` | Real-Time Git Branch Dashboard |
| `/dashboard` | Vercel rewrite (`vercel.json`) | `/dashboard.html` | **Note:** Works on Vercel via `vercel.json` rewrite; `server.js` does not define a `/dashboard` Express route (use `/dashboard.html` locally). |

### Internal UI Navigation (Tab Routing in `index.html`)

Managed client-side via `.nav-tab[data-tab]` buttons in `app.js`:
- `#tab-visualizer` (`#tab-btn-visualizer`) — Visual Simulator
- `#tab-workflows` (`#tab-btn-workflows`) — Workflow Guides
- `#tab-cheatsheet` (`#tab-btn-cheatsheet`) — Cheatsheet
- `#tab-challenges` (`#tab-btn-challenges`) — Challenges

### Protected / Guarded Operations

- **No authentication-protected routes** exist in `server.js`.
- **Branch protection guard:** `main` and `master` cannot be deleted via the UI (`PROTECTED_BRANCHES` in `dashboard.js` hides the delete button) or via the API (`DELETE /api/branch/:name` in `server.js` returns `403 Forbidden`).

---

## 6. API Endpoints & WebSocket Protocol

Base URL (local): `http://localhost:3001`  
CORS: Enabled globally via `app.use(cors())`.  
Authentication: **None** (local developer tool).

### REST Endpoints (`server.js`)

| Method | Endpoint | Request Body / Params | Success Response (`200`) | Error Responses |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | — | `{ success: true, status: "ok", repo, port }` | — |
| `GET` | `/api/status` | — | `{ success: true, data: { branches, remoteBranches, currentBranch, status, graphRaw } }` | `500` `{ success: false, message }` |
| `GET` | `/api/branches` | — | `{ success: true, data: branches[], currentBranch }` | `500` `{ success: false, message }` |
| `GET` | `/api/log` | — | `{ success: true, data: [{ graph, hash, shortHash, message, author, time, refs }] }` (max 100) | `500` `{ success: false, message }` |
| `GET` | `/api/commit/:hash` | Path param: `hash` | `{ success: true, data: { hash, shortHash, message, author, email, date, diff } }` | `500` `{ success: false, message }` |
| `POST` | `/api/switch` | `{ "branch": string }` | `{ success: true, message }` (+ WS broadcast) | `400` missing branch; `500` git error |
| `POST` | `/api/create` | `{ "name": string, "from"?: string }` | `{ success: true, message }` (+ WS broadcast) | `400` missing name; `500` git error |
| `DELETE` | `/api/branch/:name` | Path: `name`, Query: `?force=true` | `{ success: true, message }` (+ WS broadcast) | `403` protected branch (`main`/`master`); `500` git error |
| `POST` | `/api/merge` | `{ "source": string }` | `{ success: true, message, data: { result, summary } }` (+ WS broadcast) | `400` missing source; `409` `{ error: "MERGE_CONFLICT" }`; `500` git error |
| `POST` | `/api/push` | `{ "branch"?: string, "setUpstream"?: boolean }` | `{ success: true, message }` (+ WS broadcast) | `500` git error |
| `POST` | `/api/fetch` | — | `{ success: true, message }` (+ WS broadcast) | `500` git error |

### WebSocket Protocol (`ws://localhost:3001`)

- **On Client Connect (`connected`):**
  ```json
  { "event": "connected", "data": { "message": "Real-time tracking active" } }
  ```
- **On Repository Change or Mutation (`branch-update`):**
  ```json
  {
    "event": "branch-update",
    "data": { "branches": [], "remoteBranches": [], "currentBranch": "main", "status": {}, "graphRaw": [] },
    "timestamp": "2026-12-11T09:30:00.000Z"
  }
  ```

---

## 7. Styling System

- **Methodology:** Hand-authored semantic CSS using CSS Custom Properties (design tokens) and glassmorphism (`backdrop-filter: blur(...)`). Two independent stylesheets are used so the educational playground and dashboard can evolve without style collisions.
- **Global Styles Locations:**
  - `style.css` — Styles for `index.html` (supports dark/light theme toggling via `<html data-theme="dark|light">`).
  - `dashboard.css` — Styles for `dashboard.html` (dark-only developer panel with fixed `100vh` split layout).
- **Key Design Tokens:**
  - **`style.css` (`:root` / `[data-theme="light"]`):**
    - Surfaces & text: `--bg-primary` (`#0a0d14`), `--bg-secondary` (`#121824`), `--bg-tertiary` (`#1a2234`), `--glass-bg`, `--glass-border`, `--text-main`, `--text-muted`
    - Accents & branches: `--accent-blue`, `--accent-purple`, `--accent-cyan`, `--accent-green`, `--accent-amber`, `--accent-rose`, `--branch-main`, `--branch-feature`, `--branch-hotfix`, `--branch-develop`
    - Typography & radii: `--font-sans` (`Inter`), `--font-mono` (`JetBrains Mono`), `--radius-sm` (`6px`), `--radius-md` (`10px`), `--radius-lg` (`16px`)
  - **`dashboard.css` (`:root`):**
    - Surfaces: `--bg-base` (`#0d0f12`), `--bg-surface` (`#13161c`), `--bg-surface-2` (`#1a1e27`), `--bg-hover`, `--bg-glass`
    - Branch colors: `--clr-main` (`#22c55e`), `--clr-feature` (`#4f8cff`), `--clr-bugfix` (`#f59e0b`), `--clr-hotfix` (`#ef4444`), `--clr-release` (`#a855f7`), `--clr-other` (`#8b92a5`)
    - Layout dimensions: `--sidebar-w` (`260px`, `56px` collapsed), `--topbar-h` (`56px`), `--stats-h` (`76px`)
- **Responsive Breakpoints & Grid Rules:**
  - `style.css`: `@media (max-width: 1024px)` switches `.visualizer-grid` from `1.4fr 1fr` to single-column `1fr`; `.workflows-grid` (`minmax(320px, 1fr)`), `.cheatsheet-grid` (`minmax(340px, 1fr)`), and `.challenges-container` (`minmax(320px, 1fr)`) use CSS Grid `auto-fit`/`auto-fill`.
  - `dashboard.css`: `.content-grid` uses `1fr 360px`; `.branch-cards-grid` uses `repeat(auto-fill, minmax(280px, 1fr))`; `.inspector-grid` uses `repeat(auto-fill, minmax(260px, 1fr))`.
  - **TODO:** `dashboard.css` currently lacks `@media` mobile breakpoints for narrow viewports (`< 900px`) where the `260px` sidebar + `360px` commit log panel may crowd the branch explorer.

---

## 8. Environment Variables

No `.env` file is currently committed (`.env`, `.env.local`, `.env.*.local` are ignored in `.gitignore`). The backend reads two optional environment variables in `server.js`:

| Variable | Default | Purpose | Where Used |
| :--- | :--- | :--- | :--- |
| `PORT` | `3001` | HTTP and WebSocket server listening port | `server.js` (line 24) |
| `REPO_PATH` | `process.cwd()` | Filesystem path to the target Git repository and static web assets | `server.js` (line 25) |

> **TODO:**
> - Add a `.env.example` template documenting `PORT` and `REPO_PATH`.
> - Note that `app.js`/`index.html` and `dashboard.js` currently hardcode `http://localhost:3001` and `ws://localhost:3001`; if `PORT` is changed, client URLs should be derived dynamically from `window.location.origin` / `window.location.host` when served by `server.js`.

---

## 9. Scripts & Commands

Defined in `package.json`:

```bash
npm start            # Runs `node server.js` (starts Express + WebSocket + chokidar server on port 3001)
npm run dev          # Runs `node server.js` (alias of start; no auto-reload watcher configured)
npm run build        # Runs `echo 'Static site ready'` (placeholder static build step)
```

Direct execution (per `readme.md`):

```bash
node server.js       # Starts backend server at http://localhost:3001
```

> **TODO:**
> - There is currently no `npm test` script or automated test suite (unit, API, or E2E). Add a test runner (e.g., Node's built-in `node --test` or Vitest/Playwright) and define `"test"` in `package.json`.
> - Consider adding `nodemon` or `node --watch server.js` to `npm run dev` for server-side auto-restart during development.

---

## 10. Dependencies

### Production Dependencies (`package.json`)

| Package | Version Range | Purpose |
| :--- | :--- | :--- |
| `express` | `^4.18.2` | HTTP server, static file hosting, JSON middleware, REST API routing |
| `cors` | `^2.8.5` | Enables Cross-Origin Resource Sharing on Express routes |
| `ws` | `^8.16.0` | WebSocket server (`WebSocket.Server`) for real-time `branch-update` broadcasts |
| `simple-git` | `^3.22.0` | Programmatic Git interface for status, branches, logs, checkout, merge, push, fetch |
| `chokidar` | `^3.6.0` | Cross-platform filesystem watcher on `.git/refs/heads`, `.git/packed-refs`, and `.git/HEAD` |

### Dev Dependencies

- **None** (`devDependencies` is not present in `package.json`).
- **External Runtime CDN Assets:** Google Fonts (`Inter` and `JetBrains Mono`) loaded via `<link>` in `index.html` and `@import` / `<link>` in `dashboard.html` & `dashboard.css`.

---

## 11. Deployment Notes

### Current Setup

- **Local Development / Self-Hosted Execution (`server.js`):**
  1. Install dependencies: `npm install`
  2. Start the server: `node server.js` (or `npm start`)
  3. Open `http://localhost:3001/index.html` (Playground) or `http://localhost:3001/dashboard.html` (Dashboard).
- **Vercel Static Configuration (`vercel.json`):**
  ```json
  {
    "outputDirectory": ".",
    "cleanUrls": true,
    "rewrites": [
      { "source": "/dashboard", "destination": "/dashboard.html" }
    ]
  }
  ```
  - `vercel.json` deploys the repository root as a static site.
  - **Important Limitation:** The **Git Branching Playground** (`index.html` + `app.js`) works completely offline/statically in a browser, **but the Real-Time Dashboard (`dashboard.html`) will show `"Server not reachable"` in a static Vercel deployment** because `dashboard.js` connects to `http://localhost:3001/api` and `ws://localhost:3001`, and `server.js` requires persistent Node.js processes, WebSockets, and local `.git` filesystem access.

### Environment & Hosting Checklist / TODOs

- **TODO (Production Backend Hosting):** If deploying the dashboard remotely, host `server.js` on a persistent Node.js environment (e.g., VPS, Railway, Render, Fly.io, or Docker) with access to the target repo, and add authentication before exposing Git mutation endpoints (`/api/switch`, `/api/create`, `/api/merge`, `/api/branch/:name`, `/api/push`).
- **TODO (Relative API/WS URLs):** Update `API` and `WS_URL` in `dashboard.js` (and the launcher script in `index.html`) to derive host/protocol dynamically when served by `server.js`.
- **TODO (Cleanup):** Review stray practice strings in `index.html` (`<title>` and `<h1>` contain trailing dashes `--------`) and scratch files (`main.md`, `branch2.md`, `feature3.md`) before production release.

---

## 12. Future Sections (Placeholder)

Future developers can append new sections below using the same heading hierarchy and formatting, and register them in the **Table of Contents**:

- **[TODO] 13. Testing Strategy & Coverage** — Document unit tests for `app.js` Git simulator commands, integration tests for `server.js` REST/WebSocket endpoints, and UI tests.
- **[TODO] 14. Security & Input Validation** — Document branch name sanitization, command safety boundaries in `simple-git`, and auth/RBAC if hosted beyond `localhost`.
- **[TODO] 15. Troubleshooting & Common Issues** — Cross-reference `readme.md` troubleshooting notes (port `3001` conflicts, detached HEAD states, merge conflict resolution).
- **[TODO] 16. Changelog** — Track releases, schema/API changes, and UI milestones.
