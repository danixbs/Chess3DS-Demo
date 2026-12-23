# Chess3DS

An independent native chess application for the Nintendo 3DS family, built with C++, libctru and citro2d. Designed for the original 3DS dual-screen layout.

## Prototype

Chess3DS combines offline chess, training and a read-only connection to public Chess.com data. The project is independently developed and has no affiliation with, endorsement from, or sponsorship by Chess.com or Nintendo.

## Features

- Offline chess against a configurable computer opponent, legal move highlighting, promotion and undo.
- Game clocks with time controls and increments.
- Local profiles, statistics, saved games, PGN import and export, and replay.
- Seven offline puzzles and seven opening exercises with saved training progress.
- Local analysis with evaluation, candidate lines and estimated move classifications.
- Public Chess.com profile lookup, ratings and monthly game archives through the documented PubAPI.
- Completed standard games can be replayed and saved locally. Public profile linking uses a username only.

## Installation

1. Download `Chess3DS-0.6.1.3dsx` from this repository.
2. Open it in Azahar with File > Load File, or copy it to `/3ds/Chess3DS/` on the SD card of a 3DS with the Homebrew Launcher already installed.
3. Launch Chess3DS. Internet access is optional and required for public profile and archive requests.

The demo was cross-compiled for ARMv6K. Physical Old 3DS testing remains pending. The development build has an automated test suite; the demo build uses a replacement piece atlas.

## Chess.com integration

Online provides public player lookup, ratings and monthly archives using HTTPS and certificate verification. The documented PubAPI is read-only. OAuth, live games and connected-board move submission are planned capabilities requiring Chess.com approval and documentation.

## Multiplayer roadmap

A future connected-board implementation would require approved OAuth access, explicit account consent, authorized game-state synchronization and robust handling of clocks, disconnections and game completion. Live play would require an isolated mode with engine assistance unavailable throughout the game. Implementation depends on the approved integration terms.

## Fair play

The prototype offers engine analysis for offline training and completed games. Chess.com prohibits engine assistance during games against other users. Any future connected-board implementation must follow the applicable Chess.com Fair Play Policy and agreed integration requirements. No official approval is claimed.

[Public API guidance](https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it) · [Fair Play Policy](https://www.chess.com/legal/fair-play) · [Connected board application](https://www.chess.com/blog/CHESScom/chess-com-oauth-login-connected-board-application)

## Screenshots

Azahar screenshots are not included yet. Capture the home screen, a local game, training and the public profile view from this release before publishing.

## Third-party components

The binary includes libctru, citro2d, citro3d, curl, mbedTLS, zlib and Jansson. See the `LICENSE-*.txt` files for dependency notices. The demo uses a procedurally generated piece atlas in place of the development artwork.
