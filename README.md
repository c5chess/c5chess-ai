<p align="center">
  <img src="images/logo.png" width="96" alt="c5chess logo">
</p>

<h1 align="center">c5chess: an AI chess coach for your own games</h1>

<p align="center">
  Connect your Chess.com or Lichess games to Claude, ChatGPT or Google Antigravity,<br>
  and ask about them in plain words. Every game is checked by Stockfish 19.
</p>

<p align="center">
  <a href="https://c5chess.com">Website</a> ·
  <a href="https://claude.ai/directory/connectors/c5chess">Claude</a> ·
  <a href="https://chatgpt.com/plugins/plugin_asdk_app_6b06b9f81a0c8191a9aeb724caa11c45">ChatGPT</a> ·
  <a href="#google-antigravity">Antigravity</a> ·
  <a href="https://c5chess.com/support.html">Support</a>
</p>

<p align="center">
  <img src="images/board.png" width="460" alt="The AI coach shows an inaccuracy on the c5chess board: a red arrow for the move played and a green arrow for Stockfish's better move">
</p>

## What you can ask

| Say this | You get |
|---|---|
| `hello c5chess` | Your ratings, and what to ask next |
| `review my last loss` | The game on an interactive board, with your mistakes and the better moves |
| `why am I stuck at my rating?` | The patterns that cost you points, across many games |
| `which opening loses me the most?` | Your results in the openings you play |
| `save this position` (with a photo or screenshot of a board) | The position saved in your c5chess collection |

You can also import tournament games or famous games as PGN, and review them the same way.

## Connect it

You need a free c5chess account. Your assistant opens the sign-in page the first time. Then tell it your Chess.com or Lichess username, and your games are imported.

### Claude

Open [c5chess in the Claude directory](https://claude.ai/directory/connectors/c5chess) and connect it.

With Claude Code:

```bash
claude mcp add --transport http c5chess https://c5chess.com/mcp
```

Then run `/mcp` in Claude Code to sign in.

### ChatGPT

Open [c5chess in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b06b9f81a0c8191a9aeb724caa11c45) and connect it.

### Google Antigravity

The plugin is in the [`antigravity`](antigravity) folder. Download this repository, then install that folder with the Antigravity CLI:

```bash
agy plugin install ./antigravity
```

In the Antigravity App, open the c5chess plugin under **Installed** and sign in. Then start a new conversation and type `hello c5chess`.

The interactive board appears in the Antigravity App. The CLI shows text only.

### Any other app that supports MCP

Add this remote MCP server. It uses OAuth sign-in, so there is no API key to copy.

```
https://c5chess.com/mcp
```

## The tools

| For | Tools |
|---|---|
| Starting | `hello_c5chess`, `link_account`, `get_rating_summary` |
| Your games | `load_last_game`, `review_last_loss`, `review_last_win`, `search_games`, `get_game_review`, `analyze_games`, `sync_games`, `get_job_status` |
| Getting better | `why_stuck`, `get_weaknesses` |
| Openings | `best_opening`, `worst_opening`, `get_opening_stats`, `explore_position` |
| Positions and imports | `evaluate_position`, `import_games`, `import_position` |
| Other players (Premium) | `study_player` |

## Fair play

c5chess is for studying finished games. It is not for help during a game that is still being played.

## Privacy and support

- [Privacy policy](https://c5chess.com/privacy.html)
- [Terms](https://c5chess.com/terms.html)
- [Support](https://c5chess.com/support.html), or write to supportc5chess@gmail.com

## Licence

The files in this repository are under the [MIT licence](LICENSE). The c5chess name and logo are not included in it.

## Get c5chess

[Web](https://c5chess.com) · [iPhone and iPad](https://apps.apple.com/us/app/c5chess-chess-analysis-engine/id6835061838) · [Android (join the test)](https://c5chess.com/android)

---

c5chess is an independent product. It is not affiliated with Chess.com, Lichess, Anthropic, OpenAI or Google. This repository holds the plugin files and setup guide; the c5chess service itself is not open source.
