# Castled

A brand-new chess project, built independently from scratch. The first release focuses on local games against 24 selectable Stockfish opponents. Every bot is available immediately.

## Run
Open `index.html` in a modern browser, or deploy this repository as a static site (Vercel or GitHub Pages).

## Features
- 24 selectable opponents, from 100 to 2800 approximate Elo
- Bot 7 (Club Player, approximately 500 Elo) selected by default
- Random, White, or Black player colour
- Stockfish worker with per-bot skill level and search depth
- Legal move highlighting, notation, board flip, undo, and new game
- Castling, en passant, and promotion via chess.js

The Stockfish worker is loaded from a public CDN, so internet access is required. Ratings are guideposts, not calibrated ratings. Online multiplayer is intentionally not included in this first stage.
