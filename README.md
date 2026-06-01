# PixelSurvivor 🚀

**A browser-based survival game built with Vue 3 + Vite**

---

## Student Information

- **Name:** [YOUR NAME]
- **Student ID:** [YOUR STUDENT ID]

---

## Links

- **Live Netlify URL:** [PASTE YOUR NETLIFY URL HERE after deployment]
- **GitHub Repository:** [PASTE YOUR GITHUB REPO URL HERE]

---

## Game Description

PixelSurvivor is a dodge-survival game set in space. You pilot a glowing spacecraft and must survive waves of falling hazards: meteors, laser beams, and energy spikes. Every tick survived adds to your score, and hazards spawn faster over time.

---

## Chosen Interaction Model

**Keyboard-based movement (Arrow Keys / WASD)**

I chose keyboard controls because they give the player precise, responsive control over the ship's position in all four directions. This model suits a non-technical audience at a coding camp because it mirrors the familiar WASD/arrow-key scheme used in almost all classic games — participants will immediately understand how to play without any tutorial. A click-based model would require more coordination and could frustrate younger players on smaller screens.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Vue 3 (Composition API) | Reactive state, components, lifecycle |
| Vite | Build tool, dev server |
| SASS / SCSS | Styling with variables, nesting, mixins |
| SVG | Game board rendering (player + hazards) |
| Netlify | Hosting & deployment |
| GitHub | Version control |

---

## Vue Concepts Used

- `ref()` / `reactive()` — score, health, player position, hazards array
- `computed()` — health bar class, formatted timer
- `watch()` — (difficulty scaling via timer intervals)
- `onUnmounted()` — clears all `setInterval` loops to prevent memory leaks
- `v-if` — conditionally renders start screen, game board, game over overlay
- `emit` — GameOver component emits `restart` and `menu` events to App.vue
- `props` — state passed down to HUD and Board components

---

## Component Tree

```
App.vue (root — game state, game loop, input handling)
├── GameHUD.vue     (score, health bar, timer — receives props)
├── GameBoard.vue   (SVG render area — player + hazards)
└── GameOver.vue    (overlay — emits restart/menu)
```

---

## SASS Features Used

- `$variables` — color palette (neon-cyan, neon-green, neon-red, neon-gold, etc.)
- Nested selectors — `.hud .hud-block .health-bar-fill`
- `@mixin neon-glow($color, $spread)` — reusable neon box-shadow effect
- `@mixin pixel-border($color)` — combines border + neon-glow
- `@mixin btn-base` — reusable button reset and hover/active states

---

## Bonus Feature

✅ **High-score tracker** — The best score is stored in Vue `ref()` state and persists across rounds within the same session (resets on page refresh — no backend needed).

✅ **SVG Character** — The player ship is drawn entirely using SVG shapes (`<polygon>`, `<ellipse>`, `<line>`) directly in the Vue template.

✅ **Difficulty Settings** — Easy / Normal / Hard modes adjust spawn rate, hazard speed, and health drain on impact.

---

## Challenge Encountered

**Challenge:** Getting the game loop to work without memory leaks when the game restarts.

**Solution:** Every `setInterval` ID (game loop, spawn loop, timer) is stored in a `let` variable outside the reactive state. On game over and on `onUnmounted()`, all three are cleared with `clearInterval()` before new ones are created. This ensures old loops don't keep running in the background when the player clicks "Play Again."

---

## How to Run Locally

```bash
npm install
npm run dev
```

## How to Build

```bash
npm run build
# Output goes to /dist folder
```
