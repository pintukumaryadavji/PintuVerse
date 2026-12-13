# PintuVerse 🎮

**PintuVerse** is a single-file browser gaming hub built by **Pintu Kumar**, featuring **21 playable arcade, puzzle, brain, board, and racing games** with difficulty levels, coins, XP leveling, achievements, daily challenges, and a local leaderboard.

> Repository: [pintukumaryadavji/PintuVerse](https://github.com/pintukumaryadavji/PintuVerse)

---

## ✨ Features

- **21 Built-in Games** across **Arcade**, **Puzzle**, **Brain**, **Board**, and **Racing** categories
- **Search & Category Filters** on the Games catalog to quickly find any title
- **3 Difficulty Tiers** (`Easy ×1`, `Medium ×2`, `Hard ×3`) with point multipliers
- **Daily Challenge** — A rotating daily game challenge awarding **+100 bonus coins**
- **Wallet, XP & Ranks** — Earn coins (`1 coin per 10 pts`), level up from **Rookie** to **Legend**, and claim a **Daily Bonus** that grows with your streak
- **8 Unlockable Achievements** — Track milestones such as *First Game*, *Explorer*, *Century*, *Rich*, *Challenger*, and *Pro Player*
- **Profile Customization** — Set a display name, choose from 12 avatars and 6 gradient banners, and track best scores per game
- **Leaderboard & Duels** — View overall, coins, or per-game top scores and challenge a player's best score for **+50 bonus coins**
- **In-Game HUD & Controls** — Live score & timer display, How-to-Play help (`?`), Pause (`P` / `Esc`), Sound toggle (`🔊`/`🔇`), Restart (`↻`), and Fullscreen (`⛶`)
- **Zero Build Step** — Entire app lives in [`game.html`](game.html) using React 18, HTM, HTML5 Canvas, inline SVG, Web Audio API, and `localStorage`

---

## 🕹️ Game Catalog (21 Games)

| Game | Category | Description | Controls |
| :--- | :--- | :--- | :--- |
| **Ludo Star** | Board | 2–3 players (local) or vs CPU with 3D dice | Tap/Click, `Space`/`Enter` to roll |
| **Moto Rider Pro** | Racing | Pseudo-3D highway bike racing across 7 worlds, garage & upgrades | Hold/Up to accelerate, Arrows / Tilt / On-screen buttons |
| **Cricket Stars Memory** | Puzzle | Night stadium card-matching with streaks & Man of the Match | Tap/Click cards |
| **Snake Rush** | Arcade | Eat apples and grow longer (wrap walls on Easy) | Arrow keys, `WASD`, Swipe, or D-pad |
| **Fruit Slash** | Arcade | Slice flying fruits and avoid bombs | Mouse/Touch swipe |
| **Sky Flap** | Arcade | Fly through pipe gaps | `Space`, `↑`, `W`, or Tap/Click |
| **Brick Breaker** | Arcade | Smash all bricks with paddle and ball | Mouse, Touch, `←`/`→`, or `A`/`D` |
| **Whack-a-Mole** | Arcade | Catch popping moles in 30 seconds | Tap/Click |
| **Aim Trainer** | Arcade | Hit timed targets as fast as possible | Tap/Click |
| **Block Stack** | Puzzle | Falling blocks with ghost piece & next-piece preview | `←`/`→` move, `↑` rotate, `↓` drop, `Space` hard drop |
| **2048 Merge** | Puzzle | Slide and merge matching tiles (`5×5` Easy, `4×4` Medium/Hard) | Arrow keys, `WASD`, Swipe, or D-pad |
| **Word Guess** | Puzzle | Guess the hidden 5-letter word | Physical or on-screen keyboard |
| **Minesweeper** | Puzzle | Clear safe cells without detonating mines | Tap to reveal, Right-click or Flag mode to flag |
| **Turbo Racer** | Racing | 3-lane highway traffic dodger | `←`/`→`, `A`/`D`, Tap left/right, or buttons |
| **Stunt Bike** | Racing | Jump over oncoming rocks | `Space`, `↑`, `W`, or Tap/Click |
| **Tic-Tac-Toe** | Board | 5 rounds vs CPU or 2-Player local | Tap/Click grid |
| **Connect Four** | Board | Line up 4 discs before the CPU | Tap/Click column |
| **Math Blitz** | Brain | Solve math problems in 45 seconds | Keyboard number input + `Enter`/Submit |
| **Number Detective** | Brain | Find the secret number using higher/lower hints | Number input + `Enter`/Guess |
| **Color Sequence** | Brain | Watch and repeat the color & sound pattern | Tap/Click color pads |
| **Color Trick** | Brain | Match the word with its ink color (Stroop test) | Tap buttons or `←` (Match) / `→` (No match) |

---

## 🚀 Getting Started

No installation or build tools are required.

### Option 1: Open Directly
1. Clone or download this repository:
   ```bash
   git clone https://github.com/pintukumaryadavji/PintuVerse.git
   ```
2. Open `game.html` in any modern web browser (Chrome, Edge, Firefox, Safari).

### Option 2: Run with a Local Server (Recommended)
```bash
cd PintuVerse
python -m http.server 8000
```
Then open `http://localhost:8000/game.html` in your browser.

---

## 🛠️ Tech Stack

- **UI Framework:** React 18 & HTM (via CDN)
- **Rendering:** HTML5 2D Canvas, CSS3, and inline SVG graphics
- **Audio:** Web Audio API procedural sound effects & synth tones
- **Persistence:** Browser `localStorage` for player profiles, high scores, coins, and Moto Rider Pro garage progress

---

## 👤 Author

Created by **Pintu Kumar** — [github.com/pintukumaryadavji/PintuVerse](https://github.com/pintukumaryadavji/PintuVerse)
