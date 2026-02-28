# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-file vanilla HTML/CSS/JS Tic Tac Toe game with no build tools, dependencies, or server. Open `tictactoe.html` directly in a browser to run it.

## Architecture

Everything lives in `tictactoe.html` in three sections:

- **CSS** (`<style>`): Dark-themed UI with a `#1a1a2e` background. Active states use red (`#e94560`) for X and teal (`#a8dadc`) for O. The `.win` class highlights winning cells with a glow effect.

- **HTML**: Static 3×3 grid of `.cell` divs indexed 0–8 via `data-i`. Mode and difficulty selectors are pill buttons toggled with an `.active` class.

- **JS** (`<script>`): Single-scope vanilla JS with these key parts:
  - `WINS` — hardcoded array of 8 winning index triplets
  - `init()` — resets board state and DOM
  - `checkWinner(b)` — returns `{ winner, line }` or `null`; a full board with no winner returns `{ winner: null, line: [] }` (draw)
  - `handleClick()` — blocks input when `over`, `aiThinking`, or cell is taken; delegates to `doAiMove()` on AI's turn
  - `getAiMove()` — dispatches by difficulty: easy = random, medium = 50% minimax / 50% random, hard = always minimax
  - `minimax(b, depth, isMax)` — standard minimax; scores are depth-adjusted (`10 - depth` / `depth - 10`) so the AI prefers faster wins

## Deploying

To publish updates, commit and push:
```
git add tictactoe.html
git commit -m "..."
git push
```

The repository is at https://github.com/ferdzcruz/tictactoe-web.
