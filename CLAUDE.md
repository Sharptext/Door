# Sharptext website — notes for Claude

Static site, no build step: `index.html` plus `assets/` (see README.md for the file map).
Live at sharptext.org via GitHub Pages, which publishes `main`.

## Workflow: preview first, live only on request
- Never push to or merge into `main` unless the user says to make it live.
- Work on a branch. Every pushed branch gets a Cloudflare preview (Worker `door`):
  `https://<branch>-door.lucian-cosinschi.workers.dev` (slashes in branch names become dashes).
  Give the user that link; they review it themselves.
- Name every option branch `v<number>-<what-it-is>` (e.g. `v6-shorter-hero`): the next free number,
  lowercase, a few words. One branch per option; give the user one preview link each.
- Going live = open a PR from the chosen branch into `main` and merge it, only after the user's go.
- `previews.html` lists every branch with its preview link, dates and commit messages, read live from GitHub.
  So write commit messages as plain summaries of what changed: they are what the user reads there.

## Keep it light (token use)
- No screenshots, videos or frame-by-frame checks unless the user asks; the preview link is the check.
- Prefer small targeted edits over rewriting whole files; don't re-read files you just wrote.
- Variations of one element can live behind a URL parameter (like `?intro=net-h`) and be compared
  on `intro-lab.html` instead of separate branches.

## Brand essentials
- Logo component: `assets/brand/st-logo.js` + `st-logo.css`; never redraw the symbol.
- Colour tokens `--st-*` in `index.html`; red (`--st-thread`) is the only accent, used sparingly.
- Name in text is "Sharptext"; only the logo wordmark is lowercase.
- Intro: `assets/brand/st-intro.js`; woven background and red thread: `assets/brand/st-loom.js`.
