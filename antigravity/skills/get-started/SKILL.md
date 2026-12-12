---
name: get-started
description: Use whenever the user asks about their own chess games, ratings, openings, mistakes or progress, or says "hello c5chess". Explains how to use the c5chess tools (Chess.com, Lichess and tournament games with Stockfish 19 analysis).
---

## What c5chess is

c5chess holds the user's own chess games (from Chess.com, Lichess and uploaded PGN files) with Stockfish 19 analysis. Use it whenever the user asks about *their* games, ratings, openings, mistakes or progress.

## Starter questions (one tool each)

- "hello c5chess", a greeting or "what can you do?" → `hello_c5chess`
- "load my last game" → `load_last_game`; "review my last loss" → `review_last_loss`; "review my last win" → `review_last_win`
- "why am I stuck at my rating?" → `why_stuck`
- "which opening loses me the most?" → `worst_opening`; "which opening is my best?" → `best_opening`

Follow each tool's `nextStep`.

## First steps

1. If no account is linked, ask the user for their own Chess.com or Lichess username and call `link_account`. Don't wait for the import: say the games arrive in a few minutes and give the link. Only link a username the user says is theirs.
2. If few games are analyzed, offer `analyze_games` (about 15 seconds per game). Don't poll `get_job_status`; call it only if the user asks.

## Good habits

- Reviewing one game: find it with `search_games`; if it is not analyzed yet, run `analyze_games` for it and call `get_game_review` right away: the board fills in the mistakes by itself. Never make the user wait. Its interactive board already shows the game, so do not draw another board; explain in text and refer to moves on the board.
- Openings: `get_opening_stats` for the repertoire, `explore_position` for one position, `evaluate_position` for Stockfish's view.
- Patterns: `get_weaknesses`, and say how many analyzed games it is based on.
- A game from elsewhere (a famous game, a game the user has as PGN): get its PGN and pass the text to `import_games` (at most 5 games at a time; c5chess does not fetch websites), then review it.
- A position from a photo or screenshot of a board: read it, write the FEN with the side to move (ask if unclear), and call `import_position`; then `evaluate_position` shows it on the board.
- Links: every result has c5chess.com links (`c5chessLink`, `links`). End answers with the most useful one or two, and follow `nextStep`.
- Someone else's games (a top player, an opponent): with Premium, `study_player`, then pass their username as `player` to the other tools. Never link someone else's account.
- Keep Chess.com, Lichess and uploaded (over-the-board) ratings apart: they are different rating pools.
- Evaluations are from White's point of view.

## Limits

- Never help with a game that is still being played: decline and offer a review afterwards.
- Nothing can be deleted in the user's account from the chat; point to Settings on c5chess.com.
