# 🧺 Orchard Rush

A cozy, bilingual (English / Arabic) basket-catching arcade game. Move your basket through a moonlit orchard, catch fruit before it hits the ground, dodge bombs, and try to beat your session high score — all in a single dependency-free HTML file.

**Live demo:** _add your Vercel URL here after deploying_

---

## ✨ Features

- **Catch-and-dodge gameplay** — catch apples, oranges, grapes, and strawberries for points, grab stars for bonus points and hearts for extra lives, and avoid bombs.
- **Rising difficulty** — objects spawn faster and fall quicker the longer you survive.
- **Three mood themes** — Night, Day, and Sunset, switchable on the fly. The whole page background (sky gradient, twinkling stars, orchard treeline) reacts to the selected mood, not just the game area.
- **Bilingual UI** — full English/Arabic translation with automatic RTL layout.
- **Pause / Resume** — toggle from the side panel button or with the **Space** / **P** keyboard shortcut.
- **Restart anytime** — a quick-restart button lives in the side panel alongside pause.
- **Player identity** — enter a name or continue as a guest (auto-generated `Guest-####` id); remembered for the browser tab via `sessionStorage`.
- **Session scoreboard** — every game's score is saved to `sessionStorage` and shown live in a ranked list (top 10) for the current browser session.
- **Fully responsive** — the game shell and side control panel sit side by side on wider screens and stack on mobile.
- **Zero build step** — plain HTML, CSS, and JavaScript in one file. No frameworks, no bundler, no dependencies.

## 🎮 Controls

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Move basket | `←` / `→` arrow keys | Move mouse or drag finger over the play area |
| Pause / Resume | `Space` or `P` | Pause/Resume button in the side panel |
| Restart | — | Restart button in the side panel, or Play Again on the game-over screen |

## 🗂️ Project structure

```
orchard-rush/
└── index.html   # everything — markup, styles, and game logic
```

## 🚀 Running locally

No build tools required — just open the file:

```bash
git clone https://github.com/<your-username>/orchard-rush.git
cd orchard-rush
open index.html   # or double-click it, or serve it with any static server
```

Optional local server (useful for consistent relative-path/font loading):

```bash
npx serve .
```

## ☁️ Deploying to Vercel

1. Push this repo to GitHub.
2. On [vercel.com](https://vercel.com), choose **Add New Project** → **Import Git Repository** → select `orchard-rush`.
3. Framework preset: **Other** (static HTML, no build command, root output directory).
4. Click **Deploy**.

Every push to `main` will auto-redeploy.

## 🛠️ Tech stack

- HTML5, CSS3 (custom properties, `requestAnimationFrame`-driven layout), vanilla JavaScript
- `sessionStorage` for player name and per-session score persistence
- Google Fonts: Baloo 2, Nunito, Cairo

## 📄 License

MIT — feel free to fork and remix.

## 👤 Credits

Made with 🧺 by **Ahmed Kotb**
