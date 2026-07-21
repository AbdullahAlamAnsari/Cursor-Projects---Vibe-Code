# 🎨 Vibe-Coded Web Toys

Two single-file, zero-dependency web experiences built purely for fun — no frameworks, no build step, just HTML/CSS/JS crafted to *feel* good.

<p align="center">
  <img src="https://img.shields.io/badge/HTML-5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS-3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Dependencies-0-success?style=for-the-badge" />
</p>

---

## 📦 Projects

### 1. 🎲 Dare Selector
A playful party-game picker — add friends, spin the wheel, and let fate hand out a dare.

**Features**
- Add/remove players on the fly with a clean chip-based UI
- 🎰 "Lucky Spin" for fully random selection
- 15+ built-in dares served randomly
- Smooth micro-interactions: hover states, pop-in reveal animation, toast notifications
- Fully responsive — collapses gracefully to a single column on mobile
- Hidden easter egg: double-click the empty state to instantly populate sample names

**Tech highlights**
- Custom design system via CSS variables (`--primary`, `--accent`, `--text`, etc.)
- `<template>` element used for efficient, reusable chip rendering
- Zero external JS libraries — pure DOM manipulation

---

### 2. 📟 Nokia 3310 Holo Exhibit
A nostalgic, 3D-tilted showcase of the legendary Nokia 3310 — complete with a fully playable Snake game rendered on a glowing CRT-style screen.

**Features**
- Interactive 3D phone model that tilts toward your cursor in real time
- Fully playable **Snake**, built from scratch on `<canvas>`
  - Progressive difficulty (speed increases as your score climbs)
  - Pause/resume with `ESC`, restart with `Space`
  - Live score + real-time clock HUD, styled after the original 3310 display
- Retro CRT visual effects: scanlines, radial screen glow, phosphor-green palette
- Animated D-pad that visually reacts to `WASD` input
- Floating idle animation for that "product showcase" feel

**Controls**
| Key | Action |
|---|---|
| `W A S D` | Move the snake |
| `ESC` | Pause / Resume |
| `Space` | Restart after Game Over |

**Tech highlights**
- Hand-rolled game loop using `requestAnimationFrame` + dynamic speed scaling
- CSS 3D transforms (`perspective`, `rotateX/Y`) for the holographic phone effect
- No canvas libraries — raw `CanvasRenderingContext2D` drawing

---

## 🚀 Running Locally

Both projects are self-contained single HTML files — no build tools, no `npm install`, no server required.

```bash
# Clone the repo
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# Just open the file in your browser
open dare-selector.html      # macOS
start dare-selector.html     # Windows
xdg-open dare-selector.html  # Linux
```

Or simply double-click either `.html` file — everything runs client-side.

---

## 🛠️ Tech Stack

- **HTML5** — semantic structure, `<template>`, `<canvas>`
- **CSS3** — custom properties, gradients, 3D transforms, keyframe animations
- **Vanilla JavaScript** — no frameworks, no dependencies, no build step
- **Google Fonts** — Poppins & Space Grotesk

---

## 📁 Suggested Structure

```
.
├── dare-selector.html
├── nokia-snake.html
└── README.md
```

---

## 💡 Why "Vibe-Coded"?

These weren't planned out with wireframes or specs — they were built in flow, iterating purely on what *felt* right. Think of this repo as a sandbox for interaction-design experiments and a little nostalgia.

---

## 📄 License

Feel free to fork, remix, and vibe-code your own version. Attribution appreciated but not required.

---

<p align="center">Made with ☕ and questionable amounts of CSS</p>
