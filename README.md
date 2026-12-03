# NEON DASH 3D 🚀

A polished **cyberpunk 3D endless runner** built with [Three.js](https://threejs.org/) — single HTML file, zero dependencies to install.

![screenshot](https://img.shields.io/badge/Three.js-r128-00e5ff)
![style](https://img.shields.io/badge/style-cyberpunk%20neon-f0f)
![mobile](https://img.shields.io/badge/mobile-ready-ff0)

## ▶️ Play

Open `index.html` in any modern browser — or play the live GitHub Pages build from this repo.

## 🎮 Controls

| Action | Desktop | Mobile |
|---|---|---|
| Switch lane | `←` `→` or `A` `D` | Swipe left / right |
| Jump | `Space` / `↑` / `W` | Swipe up or tap |
| Start / Restart | `Enter` or button | Tap button |

## 🕹️ Gameplay

- Pilot a neon hover-ship down an infinite grid highway
- **Red blocks** → switch lanes to dodge
- **Orange barriers** → jump over them
- **Gold coins** → grab for +100 points
- Speed ramps up continuously — how far can you go?
- High score persists in `localStorage`

## ✨ Features

- Full 3D scene: fog, starfield, scrolling neon grid, light pillars
- Glow sprites (additive blending) for a bloom-like neon look
- WebAudio sound effects (no audio files needed)
- Smooth lane-lerp movement with ship tilt
- Screen shake + flash on crash
- Responsive canvas, touch + keyboard input
- Single-file build — easy to deploy anywhere

## 🛠️ Tech

- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) (CDN)
- Vanilla JavaScript, no build step
- GitHub Pages

## 📁 Structure

```
neon-dash-3d/
├── index.html   # entire game (HTML + CSS + JS)
└── README.md
```

---
Built by **Kairo** for @hongliichun671-lgtm
