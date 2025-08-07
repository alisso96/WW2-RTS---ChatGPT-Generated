
# WW2 Pacific RTS (Browser Prototype)

- Engine: Phaser 3 (no build step, single HTML)
- Play at: GitHub Pages once Actions deploys

## Controls
- Left-click: select (drag to box-select)
- Right-click: move/attack
- A + Right-click: attack-move
- 1/2/3: spawn Rifle Squad / Tank / MG Nest at HQ (free for MVP)
- WASD / Arrow keys: pan camera
- D: toggle debug overlay

## Local Run
- Open `index.html` directly, or start a simple server:
  - `python -m http.server 8000` then open `http://localhost:8000/`

## CI/CD (GitHub Pages)
1. Create a new GitHub repo (public is easiest).
2. Commit/push this folder as the repo root.
3. In **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**.
4. Push to `main` — the `deploy.yml` Action will build and publish to Pages.
5. Your site will appear at: `https://<your-username>.github.io/<repo-name>/`

### How to update
Edit `index.html`, commit to `main`, push. Actions will redeploy automatically.

### Notes
- The build is all static files—no Node build step required.
- If you want me to verify deployments, share the GitHub Pages URL and I can check it and file issues based on behavior.
