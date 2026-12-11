# Day 14 — 30-Day Project Showcase Challenge: LinkedIn Content Package

**Author:** Abhijay Shah  
**Challenge Day:** Day 14 of 30 (following Days 1–13: Books, VITConnect, GymPOS, Hotel Waidhan, Dr. Heal, and 9marto)  
**Project:** Git Branching Playground & Real-Time Git Branch Dashboard (`git-branch-dashboard`)  
**Reference Docs:** [`details-for-developer.md`](./details-for-developer.md), [`readme.md`](./readme.md), [`server.js`](./server.js), [`app.js`](./app.js), [`dashboard.js`](./dashboard.js)

---

## 1. LinkedIn Post

> **Variant A — Standard Post (Ready to Publish)**

Day 14 of my 30-Day Project Showcase Challenge.

Over the first 13 days, I shared products and client platforms like VITConnect, GymPOS, Hotel Waidhan, Dr. Heal, 9marto, and my published books. Across all of those codebases, one thing always slows teams down when it gets messy: Git branching.

So I built a two-part tool to make Git workflows easier to learn and manage locally:

1. **Git Branching Playground** (Vanilla JS + SVG)
An in-browser simulator with an interactive commit tree, a simulated terminal (`branch`, `checkout`, `switch`, `merge`, `commit`, `log`), preset demos for Feature Branch, GitHub Flow, and Gitflow, a searchable cheatsheet, and guided challenges.

2. **Real-Time Git Branch Dashboard** (Node.js, Express, WebSockets, `simple-git`, `chokidar`)
A local control panel that watches `.git/refs/heads`, `.git/packed-refs`, and `.git/HEAD` for changes and updates the UI over WebSockets. From the browser, you can inspect commit SHAs, check modified/staged/untracked counts, switch branches, create branches, merge with conflict detection, delete non-protected branches, fetch, and push.

Instead of shelling out raw CLI strings, the backend uses `simple-git` with protected branch guards on `main` and `master`, and the frontend diffs state signatures so live updates do not flicker the screen.

Full walkthrough in the video below. How do you prefer managing complex merges—pure CLI or a visual graph alongside your terminal?

---

> **Variant B — Ultra-Short Caption (Use if everything is explained in the video)**

Day 14 of my 30-Day Project Showcase Challenge.

After sharing platforms like VITConnect, GymPOS, Hotel Waidhan, Dr. Heal, and 9marto over the first two weeks, today’s project focuses on developer tooling: a **Git Branching Playground & Real-Time Branch Dashboard**.

Built with Vanilla JS, SVG rendering, Node.js, Express, `ws`, `simple-git`, and `chokidar` to simulate Git workflows safely in the browser and monitor real local repositories live over WebSockets.

Walkthrough in the video below.

---

## 2. SEO Optimization

- **Primary Keywords:**
  - Git branching visualizer
  - Real-time Git branch dashboard
  - Node.js WebSocket developer tool
- **Secondary Keywords:**
  - Interactive Git simulator
  - `simple-git` REST API
  - `chokidar` file watcher
  - SVG commit tree graph
  - Gitflow and GitHub Flow playground
- **Hashtags (7):**
  `#SoftwareEngineering` `#FullStackDevelopment` `#Git` `#NodeJS` `#WebDevelopment` `#DeveloperTools` `#30DayChallenge`

---

## 3. Engagement (5 Comment-and-Reply Examples)

### Example 1 — Technical Architecture Question
- **Comment:** "Why did you keep the playground simulator separate from the live Node.js backend instead of running everything against a real repo?"
- **Reply:** "Good question. The playground (`app.js`) runs entirely in memory so learners can test `git reset`, branching, and merges without worrying about breaking an actual working tree. The dashboard (`dashboard.js` + `server.js`) is strictly for inspecting and managing a real local `.git` repository via `simple-git`."

### Example 2 — File Watching & Performance
- **Comment:** "Watching `.git` files can get noisy during commits or checkouts. How did you handle duplicate events?"
- **Reply:** "Two layers handle that in the project. On the backend (`server.js`), `chokidar` watches `.git/refs/heads`, `packed-refs`, and `HEAD` with a 300ms stability threshold and debounce. On the frontend (`dashboard.js`), `onLiveBranchUpdate` and `loadCommitLog` compare compact state signatures before re-rendering the DOM."

### Example 3 — Safety & Protected Branches
- **Comment:** "Giving a web UI delete access to Git branches sounds risky if someone clicks the wrong button."
- **Reply:** "Agreed—that is why `main` and `master` are guarded in both places. The UI hides the delete action for protected branches, and the `DELETE /api/branch/:name` endpoint in `server.js` explicitly rejects them with a `403`. Standard delete also uses safe `-d` unless force delete (`-D`) is explicitly checked in the confirmation modal."

### Example 4 — Learning & Workflow Continuity
- **Comment:** "I still mix up Gitflow vs. GitHub Flow when onboarding junior devs. The workflow presets look useful."
- **Reply:** "That was a big motivation behind the Workflow Guides tab. You can load a preset graph for Feature Branch, GitHub Flow, or Gitflow with one click and inspect how branches diverge and merge before trying the terminal commands yourself."

### Example 5 — Deployment / Local Usage Inquiry
- **Comment:** "Can I point the dashboard at another repo on my machine, or is it locked to the current folder?"
- **Reply:** "It reads `process.env.REPO_PATH` and `process.env.PORT` in `server.js`, defaulting to the current working directory and port `3001`. So you can start the server pointed at any local Git repository on your machine."

---

## 4. Video Script (75 Seconds)

- **Target Duration:** 75 seconds (within 60–90s window)
- **Tone:** Calm, clear, engineering-focused, matching exact on-screen behavior.

| Timestamp | Suggested Visuals | Narration |
| :--- | :--- | :--- |
| **0:00 – 0:10** | Open `http://localhost:3001/index.html` showing the dark-themed **Git Branching Playground** with the SVG commit graph on the left and simulated terminal on the right. | "Day 14 of my 30-Day Project Showcase Challenge. After sharing products like GymPOS, Dr. Heal, and 9marto, today I am walking through a developer tool I built: a Git Branching Playground and Real-Time Branch Dashboard." |
| **0:10 – 0:25** | Type `git checkout -b feature/login` and `git commit -m "Add login UI"` in the playground terminal. Show the new branch lane, commit node, and `HEAD` badge updating in `#git-graph-svg`. | "On the playground side, everything runs safely in memory in Vanilla JavaScript. When I create a branch or make a commit in the terminal simulator, the SVG commit tree updates immediately with branch pointers and parent links." |
| **0:25 – 0:38** | Click **Workflow Guides**, load the **Gitflow** demo, then briefly show the **Cheatsheet** search bar and **Challenges** tab (`0/4` to `2/4`). | "It also includes one-click preset graphs for Feature Branch, GitHub Flow, and Gitflow, a searchable command cheatsheet, and four interactive challenges to practice the full branch lifecycle." |
| **0:38 – 0:55** | Click the floating **Git Dashboard** button in the bottom-right corner to open `http://localhost:3001/dashboard.html`. Point out the **Live** WebSocket indicator, sidebar working tree counts, color-coded branch cards, and Commit Log panel. | "Clicking the launcher opens the Real-Time Git Branch Dashboard. This connects to a local Node.js and Express server using `simple-git` and `chokidar` to watch `.git/refs/heads` and `HEAD`." |
| **0:55 – 1:08** | Click a commit entry to open the bottom **Commit Inspector** drawer (showing Short SHA, Full SHA, Author, Message). Then run `git switch feature1` in a local terminal (or click Switch on a branch card) to show the UI updating live without a page refresh. | "Whenever a branch changes—either from the dashboard modals or directly from your terminal—the server broadcasts the update over WebSockets, refreshing branch cards, ahead/behind status, and the commit inspector without reloading." |
| **1:08 – 1:15** | Briefly show `server.js` REST endpoints and end on the dashboard overview. | "All Git operations go through structured `simple-git` endpoints with protected-branch checks on `main` and `master`. Thanks for watching Day 14." |

---

## 5. Video Publishing Details

- **Video Title:**  
  `Git Branching Visualizer & Real-Time Local Dashboard (Vanilla JS, Node.js, WebSockets) | Day 14`

- **Thumbnail Headline:**  
  `Live Git Branch Dashboard` *(Sub-text: `SVG Simulator + WebSocket Tracker`)*

- **Captions / Subtitles Guidance:**
  - Burn in clean, high-contrast sans-serif captions (e.g., Inter Bold, white text on semi-transparent `#0d0f12` pill) or upload an `.srt` file matching the 0:00–1:15 script above.
  - Ensure exact code terms are spelled accurately in captions: `simple-git`, `chokidar`, `WebSockets`, `git checkout -b`, `.git/refs/heads`, `Gitflow`.

- **Video Description:**
  ```text
  Day 14 of my 30-Day Project Showcase Challenge.

  In this walkthrough, I demonstrate a two-part Git developer tool:
  1. Git Branching Playground (index.html / app.js / style.css): An in-browser SVG commit tree visualizer, simulated Git terminal, workflow demos (Feature Branch, GitHub Flow, Gitflow), searchable cheatsheet, and 4 interactive challenges.
  2. Real-Time Git Branch Dashboard (dashboard.html / dashboard.js / server.js): A local Node.js + Express backend using simple-git, chokidar, and ws (WebSockets) to watch .git/refs/heads, packed-refs, and HEAD and update branch cards, working tree status, commit logs, and the SHA inspector live.

  Tech Stack: HTML5, CSS3, Vanilla JavaScript, SVG, Node.js, Express, ws, simple-git, chokidar.

  Previous days in the challenge: Books, VITConnect, GymPOS, Hotel Waidhan, Dr. Heal, and 9marto.
  ```

---

## 6. Publishing Checklist

- [ ] **Start the local server before recording:** Run `node server.js` in `/Users/abhijayhome/projects/git-branches` and confirm `http://localhost:3001/index.html` and `http://localhost:3001/dashboard.html` both show the green **Live** WebSocket dot.
- [ ] **Clean up visible placeholder text before recording (optional but recommended):** Note that `index.html` currently has trailing dashes (`--------`) in `<title>` and `<h1>`—remove those before capturing screenshots or video if you want a clean header.
- [ ] **Keep screen clutter minimal:** Close unrelated browser tabs and terminal noise; keep only the Playground, Dashboard, and a clean terminal window visible for live WebSocket switch demos.
- [ ] **Choose the right caption length:** Use **Variant A** if posting screenshots or a short clip; use **Variant B** if your 75-second video already explains the architecture in full.
- [ ] **Verify accessibility:** Upload or enable captions/SRT on LinkedIn native video and ensure thumbnail text is legible on mobile screens.
- [ ] **Post & engage:** Publish during your primary audience window and reply promptly to early technical comments using the Section 3 framing.
