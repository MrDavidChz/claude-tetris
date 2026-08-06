# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A classic Tetris implementation in vanilla JavaScript (no frameworks, no build step, no dependencies — no `package.json`). Three files: `index.html` (DOM/canvas structure), `style.css` (dark/retro arcade theme), `game.js` (all game logic, ~300 lines).

## Running the game

No install or build step. Either open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000   # or: npx serve .   /   php -S localhost:8000
```

There are no tests, linter, or build/watch commands configured for this project.

## Architecture

Everything lives in `game.js` as top-level state and functions (no classes, no modules) operating on shared globals: `board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `dropAccum`, `lastTime`, `animId`.

- **Board model**: `board` is a `ROWS × COLS` matrix; each cell is `0` (empty) or a color index `1–7` identifying which piece type locked there.
- **Pieces**: the 7 standard tetrominoes are defined as square matrices in `PIECES` (indexed 1–7, matching `COLORS`). Rotation is done via `rotateCW` (transpose + row reversal), not by storing pre-rotated states.
- **Collision** (`collide`): checks board bounds and existing locked cells for a given shape/offset.
- **Wall kicks** (`tryRotate`): after rotating, tries offsets `[0, -1, 1, -2, 2]` and takes the first that doesn't collide.
- **Game loop** (`loop`): driven by `requestAnimationFrame`; accumulates elapsed time in `dropAccum` and advances the piece one row once `dropInterval` is exceeded, otherwise locks it (`lockPiece` → `merge` + `clearLines` + `spawn`).
- **Line clearing** (`clearLines`): scans bottom-up, splices full rows out and unshifts empty rows at the top; awards score via `LINE_SCORES` scaled by `level`, and recalculates `level`/`dropInterval` (`level` increases every 10 lines; `dropInterval = max(100, 1000 - (level-1)*90)`).
- **Ghost piece** (`ghostY`): projects the current piece straight down to its landing row; drawn at `globalAlpha = 0.2` in `draw()`.
- **Rendering**: `draw()` redraws the full board canvas each frame (grid + locked cells + ghost + current piece); `drawNext()` renders the preview piece on a separate canvas (`next-canvas`).
- **Input**: a single `keydown` listener switches on `e.code` (arrows for move/rotate/soft-drop, `Space` for hard drop, `KeyP` for pause). Movement/rotation is ignored while `paused` or `gameOver`.
- **Game over / pause**: both use the same `#overlay` element, toggling its title/score text and `hidden` class (`endGame`, `togglePause`).

Tunable constants at the top of `game.js`: `COLS`, `ROWS`, `BLOCK` (cell pixel size), `COLORS`, `PIECES`, `LINE_SCORES`. If `COLS`/`ROWS`/`BLOCK` change, update the `#board` canvas `width`/`height` in `index.html` to match (`COLS × BLOCK` and `ROWS × BLOCK`).
