# Castled

Castled is being built as a free, all-in-one chess platform. The project is original and is not copied from the earlier game-room project.

## Current build

The current release is a browser-based local chess prototype.

- 24 selectable bot profiles, all unlocked
- Bot 7 (Club Player, approximately 500 Elo) selected by default
- Random, White, or Black player colour
- Stockfish worker with per-bot skill level and search depth
- Legal move highlighting, notation, board flip, undo, and new game
- Castling, en passant, and promotion via chess.js
- Interface themes, board palettes, sound effects, animations
- Bot startup waits for Stockfish readiness instead of sending search commands before the engine is ready

Bot ratings are approximate guideposts, not calibrated ratings. The current bot engine is loaded from a public CDN and requires internet access.

## Run

Open `index.html` in a modern browser, or deploy this repository as a static site.

## Product direction

Castled's goal is to bring playing, learning, analysis, competition, and community into one product, with core features available without a paid subscription.

See [ROADMAP.md](./ROADMAP.md) for the staged implementation plan and an honest breakdown of what exists versus what is planned.

## Important status

Online accounts, server-backed profiles, multiplayer matchmaking, cloud game history, puzzles, lessons, tournaments, clubs, and live broadcasts are **not implemented yet**. They require a real application backend and additional testing. The current prototype should not be mistaken for a finished Chess.com replacement.
