<div align="center">

# 🚇 Subway Run

**A fast, browser-based 3D three-lane endless runner built with TypeScript, Three.js, and Vite.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Three.js](https://img.shields.io/badge/Three.js-0.155-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-22.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![WebGL](https://img.shields.io/badge/WebGL-3D-990000?style=for-the-badge&logo=webgl&logoColor=white)](#)

[Features](#-features) • [Quick Start](#-quick-start) • [Controls](#-controls) • [Power-Ups](#-power-ups) • [Architecture](#-architecture) • [Checks & Tests](#-checks--tests)

</div>

---

## ✨ Features

- 🛤️ **Guaranteed-Passable Procedural Tracks** — Endless ~100 m chunks verified at generation time by a grid path solver so every section has a playable route without power-ups.
- 🚆 **Dynamic Obstacles & Rooftops** — Dodge barriers and hurdles, roll under overhead signs, climb ramps onto parked train roofs, and watch for oncoming moving trains with blinking headlights and horn cues.
- 🪙 **Coins, Multipliers & Combos** — Base score multiplier scales every `800 m` up to `×6` (or `×12` with Double Score).
- 🛡️ **Stumble Recovery Window** — Side-bumping an obstacle causes a stumble; avoiding a second hit within `4.5 s` lets you recover.
- 🔊 **100% Synthesized Web Audio** — Zero audio downloads; dynamic tempo background beat and sound effects generated via the Web Audio API.
- 🎨 **Lightweight 3D Pipeline** — Instanced mesh pooling, procedural canvas textures, progressive asset loading (`core.glb` first, `scenery.glb` in background), and adaptive pixel-ratio scaling.
- 🌍 **Multilingual & Persistent** — Supports **English**, **Simplified Chinese (`简中`)**, and **Traditional Chinese (`繁中`)**, saving best score, coin bank, sound, and language in `localStorage`.

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** `22.x` (declared in [`package.json`](package.json)) & **npm**
- A modern desktop or mobile browser with **WebGL** enabled

### Run Locally

```sh
npm install
npm run dev
```

Open the local URL printed by Vite (default: `http://localhost:5173/`).

> [!NOTE]
> Always run via the dev/preview server rather than opening `index.html` directly from the filesystem—the game loads its 3D `.glb` models and ES modules over HTTP.

### Production Build

```sh
npm run build
npm run preview
```

Serves the optimized static bundle from `dist/` at `http://localhost:4173/`. Deploy `dist/` to any static host over HTTP(S).

---

## 🎮 How to Play

Your runner moves forward automatically and gradually accelerates. Switch lanes, jump over low barriers, roll beneath overhead beams, and take ramps onto train roofs to survive as long as possible.

### 🕹️ Controls

| Action | ⌨️ Keyboard | 📱 Touch Screen |
| :--- | :--- | :--- |
| **Change Lane** | `←` / `→` or `A` / `D` | Swipe Left / Right |
| **Jump** | `↑`, `W`, or `Space` | Swipe Up |
| **Roll / Fast-Fall** | `↓` or `S` | Swipe Down |
| **Pause / Resume** | `Esc` or `P` | On-screen Pause button |
| **Start / Confirm** | `Enter` *(or `↑` / `Space` on title)* | Tap screen or Play button |
| **Toggle Sound** | `M` | On-screen Sound button |

---

## ⚡ Power-Ups

| Icon | Power-Up | Duration | Effect |
| :---: | :--- | :---: | :--- |
| 🧲 | **Magnet** | `10 s` | Automatically pulls nearby coins toward the runner. |
| 👟 | **Spring Shoes** | `10 s` | Boosts jump height (`3.9 m`) enough to leap onto train roofs. |
| ✨ | **Double Score** | `12 s` | Temporarily doubles your active score multiplier (`×2`). |

---

## 🗂️ Architecture

```text
├── index.html              # Bootloader with byte-level progress bar & UI styles
├── src/
│   ├── main.ts             # Game state machine, frame loop & adaptive DPR scaling
│   ├── config.ts           # Physics, obstacle dimensions, speed curve & constants
│   ├── ui.ts               # HUD, title/pause/game-over screens & notifications
│   ├── input.ts            # Keyboard & pointer swipe input handler
│   ├── audio.ts            # Procedural Web Audio synthesizer & beat scheduler
│   ├── i18n.ts             # EN / zh-CN / zh-TW localization
│   ├── storage.ts          # Safe localStorage wrapper
│   ├── sim/                # Pure Three.js-free deterministic simulation
│   │   ├── sim.ts          # Runner physics, collisions, pickups & object pools
│   │   ├── track.ts        # Chunk generator & path solver
│   │   ├── rng.ts          # Seeded Mulberry32 PRNG
│   │   └── types.ts        # Shared simulation interfaces & events
│   └── view/               # Three.js rendering layer
│       ├── world.ts        # Scene, lighting, scrolling track & instanced pools
│       ├── player.ts       # Skinned character animation mixer & spring lean/yaw
│       ├── pools.ts        # InstancedMesh batch renderer
│       ├── fx.ts           # Pooled particle bursts & speed lines
│       ├── assets.ts       # GLB parser & Lambert material converter
│       └── textures.ts     # Procedural canvas textures (track, sky, UI cards)
├── public/assets/          # Runtime-ready compressed core.glb & scenery.glb
├── art/                    # Source Blender GLB models & PNG textures
├── tools/                  # Blender export & GLB optimization utilities
└── tests/                  # Chrome DevTools Protocol (CDP) E2E & input suites
```

> [!TIP]
> Pre-built runtime models in `public/assets/` are already included, so **Blender is not required** to install, develop, or build the game. (`npm run assets` targets a macOS Blender installation.)

---

## 🧪 Checks & Tests

```sh
# Type-check with TypeScript
npm run type-check

# Type-check and create production build
npm run build
```

### Browser E2E & Input Tests

The automated browser suite uses the **Chrome DevTools Protocol** (via Node's built-in `WebSocket`). Start Chrome with `--remote-debugging-port=9222` and run `npm run preview`, then execute:

```sh
node tests/e2e.mjs
node tests/input.mjs
```

Optional environment overrides: `CDP_PORT` (default `9222`) and `GAME_URL` (default `http://127.0.0.1:4173/`).
