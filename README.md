# IdeaLog Reader

Offline single-file HTML app for reading, merging, and preparing IdeaLog project JSON files.

## What this repo contains

- `idealog-reader.html` — the app, no build step, no dependencies, no server
- `assets/` — optional place for future prompt overrides or companion files
- `README.md` — setup, workflow, data model, and GitHub instructions

## What I changed

The main UX fix requested is included:

- **Create New Project is now available directly on the overview page and in the sidebar**
- You **do not need to open an existing project first** to access the first-session prompt
- The overview now includes a dedicated **Create New Project** card/button with:
  - the **Generate v1** prompt
  - a **Copy Prompt** button
  - filename guidance for the first base file (`[project-name]-v1.json`)
  - a **paste JSON → save file** helper

That solves the original issue:

> Before: first prompt was hidden behind an existing project flow.
> Now: first prompt is available immediately from overview.

## Core idea

IdeaLog Reader helps you manage idea-development sessions using a simple file workflow:

1. First AI session creates a **base file** (`project-v1.json`)
2. Every follow-up session creates a **patch file** (`project-v2-patch.json`, `project-v3-patch.json`, ...)
3. The app loads all files locally, merges them in memory, and shows the current project state
4. Before the next session, the app builds a **Session Contract** and lets you download a merged JSON snapshot

## Key features

- Fully offline, browser-only
- No backend, no storage, no login
- Load JSON files via:
  - file picker
  - folder picker
  - drag & drop
- Merge base + patch files into one in-memory project state
- Overview page with all projects
- Lean Canvas view
- Full detail view
- Session Contract generator
- Download merged JSON
- Prompt reference panel
- Paste JSON and save as `.json` directly from the UI
- Search across loaded projects

## File model

### Base file

Created once in the first session.

Example name:

- `my-project-v1.json`

### Patch file

Created after each follow-up session.

Example names:

- `my-project-v2-patch.json`
- `my-project-v3-patch.json`

## Supported merge behavior

The app supports these patch operations:

- `changes.section.field`
- `decisions.do.append`
- `decisions.dont.append`
- `decisions.revise`
- `openItems.append`
- `openItems.resolve`
- `sessions.append`
- `changelog.append`
- `_aiContent`

It also reports:

- duplicate patch versions
- old-value mismatches
- malformed paths
- dependency-break warnings for revised assumptions

## Run locally

Just open the HTML file in a browser:

1. Download or clone the repo
2. Open `idealog-reader.html` in Chrome, Edge, Firefox, or another modern browser

No install required.

## Recommended workflow

### Starting a brand-new project

1. Open `idealog-reader.html`
2. Click **Create New Project**
3. Copy the **Generate v1** prompt
4. Paste it at the end of your first AI ideation session
5. Save the AI output as:
   - `[project-name]-v1.json`
6. Load that JSON file into IdeaLog Reader

### Continuing an existing project

1. Load the base file and all patch files
2. Open the project
3. Click **Prepare Session**
4. Copy the Session Contract
5. Download the merged JSON
6. Start a new AI chat:
   - paste the contract first
   - upload the merged JSON
7. At the end of the session, use the patch prompt
8. Save the new patch file and reload in IdeaLog Reader

## Suggested repo structure

```text
idealog-reader/
├── idealog-reader.html
├── README.md
└── assets/
```

## GitHub upload instructions

I cannot push to your GitHub account from here unless you connect credentials or paste an authenticated remote URL. The repo is prepared so you can push it in a minute.

### Option A — create a new GitHub repo in the browser

Create a new empty repo, for example:

- `idealog-reader`

Then run:

```bash
git init
git branch -M main
git add .
git commit -m "Initial commit: IdeaLog Reader with new project flow"
git remote add origin https://github.com/YOUR-USERNAME/idealog-reader.git
git push -u origin main
```

### Option B — if the repo already exists

```bash
git init
git branch -M main
git add .
git commit -m "Initial commit: IdeaLog Reader with new project flow"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

## Notes

- Everything is session-only in the browser. Reloading the page clears loaded files.
- The app does not persist to localStorage.
- The app does not auto-load files from disk paths because browsers do not allow that.
- Dependency matching is still fuzzy text-based, not stable ID-based.

## Next good improvements

- stable decision IDs instead of text matching
- optional localStorage restore
- optional `assets/prompts.json` override loader
- better patch version validation
- export/import of app state presets
