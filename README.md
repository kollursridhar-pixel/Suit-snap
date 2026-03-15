# 🃏 Suit Snap — Card Game

A fast-paced suit-matching card game you can play in your browser against the CPU.

## 🎮 Play Now

[**Play Suit Snap**](https://yourusername.github.io/suit-snap) ← _Update this link after deploying_

## How It Works

- 52 cards are shuffled and split evenly between you and the CPU
- Each round, one player goes **first** and the other **second**
- If both cards share the same suit (♠♠ ♥♥ ♦♦ ♣♣), the **second** player captures all cards on the board
- The winner plays **first** next round — a strategic disadvantage since the 2nd player gets the match
- Win **8+ cards** in a single capture → earn a ⭐ **bonus lifeline**
- First player to collect all 52 cards wins!

## Features

- 🎵 Dynamic sound engine — tension builds as the board pile grows
- ⚡ Match zoom animation with sound effects
- ⭐ Lifeline system — use when your deck runs empty
- 📊 Persistent statistics — tracks daily, weekly, and all-time performance
- ⏸️ Pause / Resume controls
- 📱 Mobile-optimized — plays great on phone browsers
- 🎯 Zero dependencies to install — single HTML file

## Deploy Your Own

1. Fork this repository
2. Go to **Settings** → **Pages**
3. Set source to **Deploy from a branch** → **main** → **/ (root)**
4. Your game will be live at `https://yourusername.github.io/suit-snap`

## Tech Stack

- React 18 (CDN)
- Tone.js (sound engine)
- Pure inline CSS (no build step needed)
- LocalStorage for stats persistence

## License

MIT — free to use, modify, and share.
