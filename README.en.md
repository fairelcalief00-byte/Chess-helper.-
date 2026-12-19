<div align="center">

# Chess Helper

**An analysis panel for chess.com and lichess.org**
Stockfish runs on your own device. Hints, arrows, game review and an opening book in a single panel.

![Version](https://img.shields.io/badge/version-11.9-3fb950)
![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Tampermonkey-informational)
![Languages](https://img.shields.io/badge/languages-ID%20%7C%20EN-lightgrey)

[Bahasa Indonesia](README.md) · [English](README.en.md)

<img src="screenshot-analysis-dark.png" width="250" alt="Analysis tab, dark theme">
<img src="screenshot-analysis-light.png" width="250" alt="Analysis tab, light theme">
<img src="screenshot-settings-dark.png" width="250" alt="Settings tab">

<sub>Screenshots use sample data.</sub>

</div>

---

## Table of contents

1. [About](#about)
2. [Features](#features)
3. [Installation](#installation)
4. [Where the panel is active](#where-the-panel-is-active)
5. [Usage guide](#usage-guide)
6. [Settings reference](#settings-reference)
7. [Analysis engines](#analysis-engines)
8. [Play styles](#play-styles)
9. [Game review](#game-review)
10. [Privacy and data](#privacy-and-data)
11. [Fair play](#fair-play)
12. [Troubleshooting](#troubleshooting)
13. [Known limitations](#known-limitations)
14. [Version history](#version-history)
15. [Developer notes](#developer-notes)
16. [Credits](#credits)
17. [License](#license)

---

## About

Chess Helper is a userscript that adds an analysis panel to chess.com and lichess.org. It reads the position on the board, calculates it with Stockfish in your browser, and shows the best moves as arrows and a list. Analysis results are not sent to any server.

It is built for practice and learning: analysing positions, reviewing finished games, and playing against the computer with assistance. The panel is **intentionally locked** in live games against humans (see [Fair play](#fair-play)).

## Features

**Analysis**
- Hints with arrows and square highlights on the board, up to three top moves.
- Evaluation score, win-chance bar, and principal variation (PV) with depth and node count.
- Automatic opening names and a tactical scanner (hanging pieces, forks, opponent threats).
- Auto-hint: a hint appears by itself whenever the position changes.
- A "Play" button and Auto-play for games against the computer on chess.com.

**Engines**
- Three options: Stockfish 10, Stockfish WASM (experimental) and a light built-in engine.
- Six strength levels, from about 0.25 s to 10 s per move.
- Automatic time limit that adapts to your device speed.
- Stockfish code is cached by the browser, so later loads are fast.

**Styles and opening book**
- Six play styles that choose among moves of nearly equal value, plus a Keep Checking option.
- 24 ready-made openings (gambits and classics, for White and Black).

**Game review**
- Every move is rated: Best, Brilliant, Good, Inaccuracy, Mistake, Blunder.
- Per-player accuracy and a tappable evaluation graph.
- Mini board with the move played and the engine's best move drawn as arrows.
- Summary of the opening played.

**Comfort**
- Dark and light themes, five accent colors, Indonesian and English.
- The panel can be dragged, resized and snapped to screen corners (notch-safe margins).
- Setting presets, JSON backup and restore, and a copy-diagnostics button.
- A short first-run tour and keyboard shortcuts.

## Installation

### Requirements
- A browser with the **Tampermonkey** extension (Chrome, Edge, Firefox, Brave and others that support it, including on Android).
- An internet connection the first time, to download `chess.js` and Stockfish.

### Steps
1. Install Tampermonkey from your browser's extension store.
2. Open the address below. Tampermonkey will show the install page:

   ```
   https://github.com/fairelcalief00-byte/chess-helper/releases/latest/download/chess-helper.user.js
   ```
3. Press **Install**.
4. Open chess.com or lichess.org. The **Chess Helper** panel appears in a corner of the screen.

### Updates
Tampermonkey checks for updates automatically from the address above. An update is offered when the `@version` in the latest Release is higher than the installed one. You can also force a check from the Tampermonkey dashboard.

## Where the panel is active

| Site | Page | Status |
|---|---|---|
| chess.com | `/play/computer` (vs computer) | Active, including Play and Auto-play |
| chess.com | `/analysis`, `/practice`, `/learn` | Active |
| chess.com | Live games against humans | **Locked** |
| lichess.org | `/analysis`, `/editor`, `/study` | Active |
| lichess.org | Games vs the computer (Stockfish) | Active for Hint and arrows |
| lichess.org | Live games against humans | **Locked** |

On lichess, a game against the computer is recognised by an opponent name starting with "Stockfish". Play and Auto-play are only available on chess.com.

## Usage guide

The panel has five tabs.

**Analysis.** Press **Hint** to analyse the current position. The result is an arrow on the board and a list of moves with scores. Turn on **Auto-hint** to get hints automatically. **Play** plays the best move (chess.com vs computer only). If an analysis takes long, press **Stop & use partial result**.

**Style.** Choose a play style and the Keep Checking option.

**Book.** Choose an opening. The book is used while the position follows the line; the engine takes over when the opponent deviates.

**Review.** Paste a PGN, or leave it empty to grab the game from the page. Choose Fast or Deep precision, then press **Start review**.

**Settings.** All options are grouped into collapsible sections. See [Settings reference](#settings-reference).

**Moving the panel.** Hold and drag the title. Tap once to open or close. Move it near a screen corner to snap. Resize with the grip at the bottom corner of the panel.

**Keyboard shortcuts**

| Shortcut | Action |
|---|---|
| `Alt` + `H` | Hint |
| `Alt` + `C` | Open or close the panel |

## Settings reference

| Section | Setting | Description |
|---|---|---|
| Engine & strength | Quick profiles | Relaxed (Balanced, Lv 2), Standard (Balanced, Lv 4), Chase mate (Checkmate, Lv 5, Keep Checking) |
| | Engine strength | Levels 1 to 6 |
| | Engine | Stockfish, Stockfish WASM (experimental), Built-in (light) |
| Result display | Board arrows | Best move and alternatives |
| | Highlight squares | Marks the from and to squares |
| | Win chance bar | Chance for the side to move |
| | Tactical shots | Hanging pieces, forks, threats |
| | Top moves shown | 1, 2 or 3 |
| More | Auto time limit | Matches thinking time to device speed |
| | Vibrate when hint is done | Hint button only |
| | Compact mode | Hides the summary and debug info |
| Panel & language | Language | Indonesian or English |
| | Theme | Dark or Light |
| | Accent color | Green, blue, purple, orange, pink |
| | Panel position | Four corners or free |
| | Opacity | 50% to 100% |
| | Panel size | Drag the grip, or return to the default size |
| Backup & presets | Presets | Two built-in presets ("Fast on phone", "Deep analysis") and up to 10 of your own |
| | Backup (JSON) | Export, download and import settings |
| | Diagnostics | Copies a technical summary for bug reports |

## Analysis engines

| Engine | Strengths | Notes |
|---|---|---|
| **Stockfish** (version 10) | Stable and proven, loaded once and cached | Default choice |
| **Stockfish WASM** (experimental) | Stockfish 19 lite build, stronger and faster | If it fails to load, the panel falls back to Stockfish 10 and shows a notification |
| **Built-in (light)** | No download needed, works anywhere | Limited to depth 3 |

If the main engine fails or stops responding, the panel does not hang: the analysis continues with the built-in engine.

**Strength levels**

| Level | Name | Time per move |
|---|---|---|
| 1 | Easy | about 0.25 s |
| 2 | Medium | about 0.6 s |
| 3 | Strong | about 1.2 s |
| 4 | Very strong | about 2.5 s |
| 5 | Maximum | about 5 s |
| 6 | Brutal | about 10 s |

Actual time can be shorter (forced moves, few options, or a proven mate) or longer in tactical positions, and is capped by the Auto time limit.

## Play styles

A style only chooses among moves of nearly equal value. Clearly bad moves are never picked.

| Style | Tendency |
|---|---|
| Balanced | Highest-valued move, no bias |
| Aggressive | Pressures the enemy king, trades pawns for attack |
| Gambit | Sacrifices pawns for initiative |
| Defensive | Castles early, king safety first |
| Positional | Controls the center, tidy structure, patient |
| Checkmate | When ahead, chases mate as fast as possible |

## Game review

Each move is compared with the engine's best move and rated by how much win chance it gives up.

| Label | Meaning |
|---|---|
| Brilliant | A sound piece sacrifice: the engine still rates it the best move and your position does not collapse |
| Best | Same as the engine's choice |
| Good | Loses less than 10% win chance |
| Inaccuracy | 10% to under 20% |
| Mistake | 20% to under 30% |
| Blunder | 30% or more |

- The review reads a PGN you paste, or grabs one from the page. Maximum length is 160 plies.
- **Fast** analyses each position for about 0.3 s, **Deep** for about 1 s.
- Accuracy is calculated per player from the win chance lost on each move. The numbers are estimates, not official chess.com or lichess figures.
- The "Brilliant" criterion is a home-made heuristic, so it may differ from other sites.

## Privacy and data

- Positions and analysis are processed on your device. **No game data is sent to any server.**
- The script downloads third-party libraries and fonts: `chess.js` (cdnjs), Stockfish (cdnjs, jsDelivr, unpkg), and the Inter font (Google Fonts). Those CDN providers can see your IP address, as with any website.
- Settings are stored in the browser's `localStorage` (key `chess_helper_v10`). Stockfish code is stored in the browser's Cache Storage (`chh-sf-v1`).
- No accounts, tracking or ads.

## Fair play

Chess Helper is built for practice and analysis. In live games against humans the panel is locked and cannot be opened. Using engine assistance in games against people violates the rules of chess.com and lichess, and this script is not meant for that.

Please do not try to remove that lock. Issues or requests aimed at bypassing it will not be accepted.

## Troubleshooting

**The panel does not appear.** Make sure Tampermonkey is enabled and the script is switched on in its dashboard. Reload the page. The script only runs on `www.chess.com` and `lichess.org`.

**The panel says "Locked".** The open page is treated as a game against a human or an unsupported page. See the [Where the panel is active](#where-the-panel-is-active) table.

**A lichess game vs the computer is still locked.** Detection relies on the opponent name "Stockfish" on the game page. Copy the diagnostics and report it.

**Stockfish fails to load.** Check your connection and any ad or content blocker that may block the CDNs. Press **Try again** in the panel. Without Stockfish the panel still works with the built-in engine.

**Stockfish WASM fails.** This is expected at times since it is experimental. The panel automatically falls back to Stockfish 10.

**Arrows do not show.** Check Settings → Result display and make sure "Board arrows" is on. Arrows disappear once the position on the board changes.

**The position seems wrong on lichess.** See [Known limitations](#known-limitations).

**Updates do not arrive.** Make sure the `@version` in the latest Release is higher and the Release file is named exactly `chess-helper.user.js`. In Tampermonkey, open the dashboard and run a check for updates.

**Reporting a bug.** Open Settings → Backup & presets → **Copy diagnostics**, then paste the result in [Issues](https://github.com/fairelcalief00-byte/chess-helper/issues) along with steps to reproduce.

## Known limitations

- Built and used in Android browsers with Tampermonkey. It should work the same on desktop, but it has not been tested as widely.
- The page structure of chess.com and lichess can change at any time and break board detection.
- In lichess games the position is rebuilt from the pieces on the board. Castling rights are guessed from king and rook placement, and en passant is not detected, so those two cases can occasionally produce a wrong suggestion.
- Play and Auto-play are only for chess.com against the computer.
- Stockfish WASM is still experimental.
- Review ratings are estimates based on short analysis, not server-grade analysis.

## Version history

| Version | Main changes |
|---|---|
| 11.9 | Update and download address moved to GitHub Releases |
| 11.8 | Release-ready metadata (license, support URL) |
| 11.7 | Subtitle under the title, light theme fixes, tab indicator |
| 11.6 | Light theme contrast fixes |
| 11.5 | Best and Brilliant labels, opening summary, dark and light themes, larger menu |
| 11.4 | Stockfish WASM engine (experimental) |
| 11.3 | Arrows and highlights stay visible during Play and Auto-play |
| 11.2 | Header arrow button fix |
| 11.1 | Visual polish |
| 11.0 | Lichess games vs computer, notch-safe margins |
| 10.0 | Game review, PV, presets and backup, settings migration, languages, accent colors, panel size, tour |

The full history is in the **About** section of the panel.

## Developer notes

- The whole script lives in a single file: `chess-helper.user.js`.
- Settings are validated by `norm()` and migrated step by step through `MIGR` and `SCHEMA`. Bump `SCHEMA` and add a migration function when the settings structure changes.
- Every release must bump `@version` in the header and `VER` in the code, and add an entry to the `CHG` list.
- Releasing: create a new Release with a version tag (for example `v11.9`) and attach `chess-helper.user.js` with exactly that name. The update address uses `releases/latest/download/`, so Tampermonkey only reads the latest Release (not a draft or pre-release).
- Check syntax before releasing: `node --check chess-helper.user.js`.
- Pull requests and bug reports are welcome. Include diagnostics for bugs.

## Credits

Made by **Fairel Atharizz Calief** ([TikTok @xrizx2nd](https://www.tiktok.com/@xrizx2nd)).

Uses:
- [chess.js](https://github.com/jhlywa/chess.js) for chess rules and notation.
- [Stockfish](https://stockfishchess.org/) through [stockfish.js](https://github.com/nmrugg/stockfish.js), licensed under GPL-3.0. Loaded from a CDN at runtime and not included in this repository.

Chess Helper is not affiliated with chess.com or lichess.org.

## License

[MIT](LICENSE) © 2026 Fairel Atharizz Calief
