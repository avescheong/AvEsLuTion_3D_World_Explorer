# ANTIGRAVITY HANDOVER — Pythonia Portal Travels (v1.6)

- **Project:** Pythonia Portal Travels — 471 Procedural 3D Worlds (English Edition by AvEsLuTion)
- **Target GitHub Repo:** `https://github.com/avescheong/AvEsLuTion_3D_World_Explorer`
- **Target Live URL (GitHub Pages):** `https://avescheong.github.io/AvEsLuTion_3D_World_Explorer/`
- **License:** CC BY-NC-SA 4.0 (preserve `LICENSE`, `THIRD-PARTY-NOTICES.txt`, and upstream attributions to **Ethan Mollick** and **Paul Feichtinger** in `README.md` and `index.html`)

---

## 1. What Is Included in This Release (v1.6)

- **All 471 Procedural 3D Worlds** (`src/worlds/`, `src/parts/`, `src/kit/`, `thumbs/`, `vendor/three/`).
- **Pure Portal Travel Experience:** 2D pet (`pkm-creature`) and `2D Mode` link permanently removed from the 3D UI (`src/extras.js`, `src/main.js`, `index.html`); `src/pkm/data.js` retained only to keep the upstream test suite passing 6/6.
- **v1.5–v1.6 Game-Like Flight Controls:**
  - `W` / `S` forward & back, `A` / `D` strafe, `E` / `Q` up & down, `Shift` 2.4× boost (auto-switches into Free Roam and hovers in place on key release).
  - **Mouse Steer** (`#b-steer` + `#r-sens` sensitivity slider, `Tab` / `Esc` to release cursor for menus) and click-and-drag fallback look.
  - **1-Button Auto-Cruise Rescue** (`C` or `#b-cruise` compass button on bottom HUD) smoothly glides the camera back onto the scenic rail.
- **Cinema Visual Polish & MWG v1.0.4 Hardening:**
  - Lean `index.html` (`~12.5 KB`, well under 500 KB ceiling), `content-visibility: auto` on the 471-world Atlas, IME-safe keyboard handlers, `document.hidden` WebGL auto-pause, `100dvh` mobile-safe overlays, and `0px` horizontal overflow on desktop & mobile.
- **Hosting Ready:** `.nojekyll` (for GitHub Pages), `netlify.toml` (cache headers), hardened `.gitignore`.
- **GitHub Size Check:** Largest single file is `< 1 MB` (`~854 KB`), zero files near GitHub's 100 MB limit.

---

## 2. Reassembly (If Downloaded as Chunked Parts)

If you downloaded the `<5 MB` split chunks from Google Drive (`antigravity_release_v1.6/`), place all `.part_*` files and `reassemble_pythonia_portal_travels_v1.6.py` in the same folder and run:

```bash
python3 reassemble_pythonia_portal_travels_v1.6.py
```

It automatically verifies the SHA-256 checksum and writes `pythonia-portal-travels-v1.6-antigravity.zip`, which you can unzip into your workspace folder.

---

## 3. Pre-Flight Verification in Antigravity

Inside the unzipped `AvEsLuTion_3D_World_Explorer/` folder:

```bash
# 1. Run unit & integrity suite (must pass 6/6)
node --test tools/core.test.mjs

# 2. Optional: local dev preview at http://127.0.0.1:8000
node tools/serve.mjs
```

*(Optional minified production build in `dist/` if you want a separate deploy bundle:)*

```bash
npm install
PORTALS_SITE=https://avescheong.github.io/AvEsLuTion_3D_World_Explorer npm run build
```

---

## 4. Upload to GitHub (`avescheong/AvEsLuTion_3D_World_Explorer`)

> **Important:** This package intentionally omits `.git/` so you never accidentally push to upstream `paul1064/ai-portals`.

### Option A — Fresh Repository Push to `main` (Recommended)

```bash
git init -b main
git add .
git commit -m "Release Pythonia Portal Travels v1.6 (471 worlds, Free-Roam + Mouse Steer + Auto-Cruise)"
git remote add origin https://github.com/avescheong/AvEsLuTion_3D_World_Explorer.git
git push -u origin main
```

Then in GitHub → **Settings → Pages**:
- **Source:** Deploy from a branch
- **Branch:** `main` / `/ (root)` → **Save**
- Live URL: `https://avescheong.github.io/AvEsLuTion_3D_World_Explorer/`

### Option B — Existing Repo (Clean Orphan Branch / Worktree Sync)

If `avescheong/AvEsLuTion_3D_World_Explorer` already has unrelated history and you want a clean zero-bloat deploy branch:

```bash
git init
git checkout --orphan main
git add .
git commit -m "Release Pythonia Portal Travels v1.6 (clean snapshot)"
git remote add origin https://github.com/avescheong/AvEsLuTion_3D_World_Explorer.git
git push -f origin main
```

---

## 5. Netlify Deployment (Optional)

`netlify.toml` is already configured at the root (`publish = "."`). You can drag-and-drop the folder into Netlify Drop or connect `avescheong/AvEsLuTion_3D_World_Explorer` directly with zero build command needed.
