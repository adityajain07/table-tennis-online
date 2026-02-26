# 🏓 Table Tennis Online

A single-file, browser-based table tennis game with a **Solo (vs CPU)** mode and **real-time online multiplayer** via WebRTC/PeerJS — no backend, no install, no plugins required.

## Play It Live

Open `index.html` in any modern browser, or host it for free on [Netlify Drop](https://app.netlify.com/drop) or [GitHub Pages](https://pages.github.com/) and share the URL with your friend.

---

## Features

- **Solo mode** — play against an AI with three difficulty levels (Easy / Medium / Hard)
- **Online multiplayer** — play with a friend in real time over the internet using WebRTC peer-to-peer; no server needed after the initial handshake
- **Adjustable win condition** — set any number of points to win (1–99)
- **Particle effects & sound** — procedurally generated audio via Web Audio API, ball trail, burst effects on hits
- **Always-visible scoreboard** — pip progress indicators and live score display outside the canvas

---

## Getting Started

### Solo Play

1. Download or clone this repo
2. Open `index.html` in your browser — no local server needed, just double-click the file
3. Choose **Solo** mode, pick a difficulty and target score, then click **Start Game**

### Online Multiplayer

Both players need to open the same hosted URL (see Hosting below).

1. **Player 1 (Host):** Click **Online → Host → Create Room**. A 6-character room code appears.
2. **Share the code** with your friend via chat or message.
3. **Player 2 (Guest):** Click **Online → Join**, type the code, click **Connect**.
4. The game starts automatically. Host plays the **left (blue) paddle**, guest plays the **right (orange) paddle**, each with their own keyboard.

> Uses [PeerJS](https://peerjs.com/) for WebRTC signalling. After the initial handshake, all game data flows directly peer-to-peer between the two browsers.

---

## Controls

| Action | Key |
|--------|-----|
| Move paddle up | ↑ Arrow |
| Move paddle down | ↓ Arrow |
| Serve | Space or ↑ / ↓ |

---

## Difficulty Levels (Solo)

| Level | CPU Speed | Ball Speed | Notes |
|-------|-----------|------------|-------|
| Easy | Slow, with positional error | Slower | Good for beginners |
| Medium | Moderate tracking | Standard | Default |
| Hard | Fast, predictive AI | Fastest | CPU predicts ball trajectory with wall bounces |

---

## Hosting for Online Play

Both players must access the same **public URL** (a local `file://` path won't work for multiplayer since PeerJS matches room codes via its cloud signalling server). Free options:

| Host | How |
|------|-----|
| [Netlify Drop](https://app.netlify.com/drop) | Drag & drop `index.html` → instant public URL |
| GitHub Pages | Settings → Pages → Deploy from `main` branch, `/` root |
| [itch.io](https://itch.io/) | Upload as an HTML5 browser game |

---

## How It Works

- Pure **HTML5 Canvas + Web Audio API** — no bundled dependencies
- **PeerJS v1.5.2** loaded from CDN solely for WebRTC signalling (initial peer introduction)
- The **host** runs the authoritative physics simulation (ball, collisions, scoring)
- The **guest** sends its paddle Y position to the host ~60×/s and receives full game state back
- Sound effects are generated procedurally — no audio files needed

---

## License

MIT — do whatever you like with it.
