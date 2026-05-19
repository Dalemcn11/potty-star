# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Potty Star** — a single-page PWA potty training app for young children. Designed for Android (installable via Chrome "Add to Home Screen"). No build step, no dependencies, no framework.

GitHub: https://github.com/Dalemcn11/potty-star

## Running locally

Open `index.html` directly in a browser for quick checks. For PWA features (service worker, manifest install prompt) you need a local HTTPS or localhost server:

```powershell
# Python (if installed)
python -m http.server 8080
# then open http://localhost:8080
```

Service worker registration silently fails on `file://` — that's expected.

## Architecture

Everything lives in four files:

| File | Role |
|---|---|
| `index.html` | All HTML, CSS, and JS in one file — the entire app |
| `manifest.json` | PWA metadata (name, theme colour, icon, display mode) |
| `sw.js` | Service worker — caches `index.html` and `manifest.json` for offline use |
| `icon.svg` | App icon (SVG, pink background + star emoji) |

### State
Progress is stored in `localStorage` under the key `pottyCount` (integer). There is no backend.

### Key JS globals in `index.html`
- `count` — number of potty trips recorded this session/device
- `MESSAGES` — rotating celebration messages per character
- `MILESTONES` — special banners shown at 3 / 5 / 10 / 15 / 20 stars
- `IDLE_PHRASES` — speech bubble text that rotates every 8 seconds
- `usedPotty()` — main action: increments count, triggers confetti + sound + celebration overlay
- `playSound()` — Web Audio API arpeggio (C E G C), no audio files needed
- `launchConfetti()` — DOM-based confetti, clears itself after 3 s

### PWA / service worker cache
The cache is named `potty-star-v1`. When making changes that must reach installed users, bump the version string in `sw.js` (`const CACHE = 'potty-star-v2'`) so the old cache is replaced.

## Git workflow

**Commit and push to GitHub after every piece of work — no exceptions.** This ensures the project history is always up to date and any change can be reverted safely. Never leave completed work uncommitted.

When to commit:
- After adding or changing any feature
- After fixing a bug
- After updating any file, including `CLAUDE.md`

Commit message format — one clear summary line, then bullet details if needed:

```
Add reward animation for 10-star milestone

- Fireworks overlay triggered at exactly 10 stars
- Auto-dismisses after 4 seconds
```

PowerShell commands to use every time (always refresh PATH first — `gh` and `git` may not be on the default bash PATH):

```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")

git add <changed files>
git commit -m "Summary line"
git push
```

Use PowerShell for all git and `gh` commands — the bash shell in this environment does not have `gh` on its PATH.

## Deployment

Hosted on Netlify via drag-and-drop of this folder. To redeploy after changes, drag the updated `potty-app` folder onto the Netlify dashboard, or connect the GitHub repo for automatic deploys on push.
