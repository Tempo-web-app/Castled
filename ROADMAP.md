# Castled product roadmap

## Product principle

Build an original, all-in-one chess platform where the core tools to play, learn, review, and compete are available without a subscription. Prioritize working features over a large menu of unfinished promises.

## Stage 1 — Reliable game foundation

**Status: prototype exists; needs real-browser QA and further hardening.**

- [x] Original standalone chess interface
- [x] 24 selectable bot profiles
- [x] Colour selection
- [x] Legal chess rules through chess.js
- [x] Board coordinates, move list, undo, board flip, and new game
- [x] Theme and board customization
- [x] Synthesized sound effects and motion preferences
- [x] Wait for Stockfish's UCI readiness before requesting a bot move
- [ ] Test the complete game flow in current desktop and mobile browsers
- [ ] Verify CDN/worker loading and add a dependable engine fallback
- [ ] Add automated rules and UI tests
- [ ] Replace approximate bot labels with measured, configurable strength profiles

## Stage 2 — Accounts and player identity

- Sign up, sign in, sign out, and password recovery
- Public player profile, avatar, username, country/flag preference
- Private settings and privacy controls
- Server-backed game archive and player statistics
- Secure row-level access policies for user-owned data

**Backend requirement:** a configured hosted database/auth service. No credentials or service-role secrets belong in browser code.

## Stage 3 — Online play

- Live friend challenges and private rooms
- Rated and casual matchmaking
- Server-authoritative move validation and clocks
- Reconnection, resign, draw offers, rematches
- Anti-cheat and fair-play safeguards
- Spectator mode

## Stage 4 — Improvement tools

- Post-game engine analysis with evaluation graph
- Move classifications and turning-point detection
- Unlimited user-facing analysis within fair compute limits
- Daily tactics and puzzle streaks
- Puzzle Rush-style timed practice
- Opening explorer and repertoire
- Lessons and guided explanations
- Personalized progress reports

## Stage 5 — Competition and community

- Elo and rating history
- Tournaments, arenas, leagues, and leaderboards
- Clubs, teams, friends, and activity feeds
- Community events and creator tools
- Broadcasts and live commentary

## Stage 6 — Variants and polish

- Chess960 and carefully validated variants
- Accessibility, localization, keyboard navigation
- Mobile-first layouts and installable PWA
- Board/piece themes, sounds, animations, and reduced-motion support
- Performance, reliability, moderation, and security review

## Release rule

A feature is not complete because its button exists. It is complete only after its main success path, failure states, permissions, mobile behavior, and persistence have been tested. Never advertise a planned feature as live.
