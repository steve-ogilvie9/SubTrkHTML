# GitHub Copilot / AI Agent Instructions for SubTrkHTML

Purpose
- Short, focused guidance to make an AI coding agent immediately productive in this repository.

Repo snapshot
- Current repository is minimal: only `README.md` at the project root. No build scripts, package manifests, or CI configs are present.
- The user often works with local HTML files outside this repo (example visible in the editor: `/home/steve-ogilvie/TempTesting/SubsTrack/SubTrk13Nov25annotated(1).html`). Confirm whether those files should be added to the repository.

First actions for an agent
1. Run these quick searches in the workspace: `package.json`, `index.html`, `*.html`, `Makefile`, `README.md`, `.github/*` to detect any missing project pieces.
2. If repo is indeed empty of source files, ask the human: "Where are the source files (local path or another repo)? Do you want them imported into this repo?"
3. If HTML files are present locally, propose a simple layout for the repo (e.g., `site/` or `docs/`) and ask permission before moving or renaming files.

Local development & preview (explicit, safe commands)
- There are no build steps discoverable in the repo. Use a lightweight local server to preview static HTML:
  - `python -m http.server 8000` (serve current directory)
  - `npx http-server` (if Node is used later)

Testing, linting, and CI
- No tests or CI pipeline found. If asked to add CI, propose a minimal GitHub Actions workflow that:
  - Serves or validates HTML (link-check / HTML validation)
  - Runs any future JS linters or unit tests if a `package.json` appears

Code style & repository conventions
- No project-specific linters or style rules detected. When adding JS/CSS, follow common conventions (ESLint, Prettier) only after confirming with the repo owner.
- Prefer small, clearly named commits (subject: short summary; body: rationale). Ask before applying sweeping refactors.

Conservative editing rules for AI agents
- Do not move or rename files without confirming with the project owner. If you infer a better layout, present a short plan and get approval.
- When behavior is ambiguous, add a short, visible TODO comment in the code and open a draft PR describing the intended change and why.

Useful places for humans to fill in missing details
- Desired site layout (e.g., `site/`, `docs/`, `dist/`) and canonical index file
- Any expected build or packaging workflow (npm, hugo, Jekyll, etc.)
- Browser compatibility targets and accessibility requirements

Examples of typical prompts an agent should ask here
- "Where are the source files for this project?"
- "Should I add the local HTML files from X path into `site/` and commit them?"
- "Do you want a GitHub Action to validate HTML and run link checks on every PR?"

When done drafting changes
- Add a short PR description that explains the change and includes a screenshot or link to the preview when modifying visual assets.

If you (human) want, I can:
- Import local HTML files into `site/` and add a basic serve+preview workflow
- Create a minimal GitHub Action to validate HTML and run a link-check

---
Note: This file was generated from a repo snapshot that contained only `README.md`. If you want richer, more specific agent guidance, please either add the project's source files to this repository or point me to their location and I will update this guidance with concrete examples.