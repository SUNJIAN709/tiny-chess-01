# tiny-chess-01

[![make.fun · tiny-chess-01](https://make.fun/badge/tiny-chess-01.svg)](https://make.fun/bounty/tiny-chess-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)
[![rank](https://make.fun/badge/tiny-chess-01/SUNJIAN709/tiny-chess-01/rank.svg)](https://make.fun/bounty/tiny-chess-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)
[![reward](https://make.fun/badge/tiny-chess-01/SUNJIAN709/tiny-chess-01/reward.svg)](https://make.fun/bounty/tiny-chess-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)

A chess engine in one Python file, **4,055 bytes**, for the make.fun bounty for the strongest chess engine in 4 KB of Python. It searches with negamax alpha-beta on a 0x88 board, scores positions with material and piece-square tables, and sends UCI moves to the make.fun match server.

## Features

### Search

- **Negamax alpha-beta** with iterative deepening from depth 1 through depth 32. Each finished iteration re-sorts the root moves by the score it just got.
- **Transposition table** of 2¹⁸ slots. A slot holds the Zobrist key, depth, score, bound (exact, lower, or upper), and best move. A different position overwrites the slot. The same position is overwritten when the new depth is at least as large.
- **Node budget.** Depth 1 always finishes. Later depths stop at 120,000 nodes, or 220,000 nodes when the material phase (below) is 8 or less. Quiescence nodes count. If a deeper iteration hits the cap, that iteration is dropped and the best move from the previous depth stays. The loop also stops once a forced mate is found.
- **Quiescence** at the horizon: captures, and every legal move when the king is in check. When the side to move is not in check, the node stands pat and delta-prunes with a margin of 1,100. Quiescence is limited to 10 plies, and the whole search to 80 plies. Promotions in quiescence are queen and knight only.
- **Null-move pruning** with a reduction of 2, searched on a null window. It runs when depth is at least 3, the side to move is not in check, there is no en passant square, and the material phase is at least 3. A score that meets beta cuts off.
- **Late-move reduction** of one ply on quiet moves after three legal moves have been tried, at depth 3 or more, when the side is not in check and the move does not capture, promote, or give check. The reduced score is kept.
- **Check extension** of one ply when a move gives check and the remaining depth is 3 or less.
- **Move ordering:** transposition-table move first, then promotions and captures ordered by victim value plus promotion gain, minus the attacker. Quiet moves stay in generation order.
- Mate scores are shifted by ply so a shorter mate sorts ahead of a longer one. The root returns a single move.

### Evaluation

The score is in centipawns from the side to move, plus a tempo of 10.

| Piece  | Centipawns | Phase weight |
| ------ | ---------: | -----------: |
| Pawn   |        100 |            0 |
| Knight |        320 |            1 |
| Bishop |        330 |            1 |
| Rook   |        500 |            2 |
| Queen  |        900 |            4 |

Phase is the sum of those weights for every piece still on the board. A full set of pieces starts at 24.

- Piece-square tables for pawns, knights, bishops, rooks, and queens. Black reads the same tables through a mirrored square.
- The king table blends a middlegame table and an endgame table by phase (capped at 24).
- A side with two or more bishops scores an extra 28.
- Passed pawns are scored once phase is 10 or lower. From the second rank through the seventh the bonuses are 16, 28, 48, 80, 130, and 210.
- A position with no pawns, rooks, or queens, and at most one knight or bishop, scores 0. That covers a lone king, and a king plus a single minor piece.

### Rules

- Castling, en passant, and promotion to queen, rook, bishop, or knight.
- Fifty-move rule at 100 half-moves.
- A Zobrist key that has already appeared inside the fifty-move window is a draw.
- A move that leaves the mover's king in check is rejected. Castling through an attacked square is rejected the same way.
- Zobrist keys cover piece placement, castling rights, the en passant target square, and side to move. The keys come from a 64-bit linear congruential generator.

### The 4 KB file

`main.py` is the whole entry: **4,055 bytes**, under the 4 KB (4,096-byte) limit. The engine source is LZMA-compressed inside that file and loaded with `exec(lzma.decompress(...))` under a Latin-1 coding cookie (`#coding:l1`). The only imports are from the Python standard library.

## Run

The process is a match client. It plays whatever games the server at `MAKEFUN_ENV_URL` assigns. The variable is concatenated with `/game` and `/move`.

```sh
export MAKEFUN_ENV_URL="https://the-match-server"
python3 -u main.py
```

`-u` keeps stderr unbuffered. The entry command used for the bounty is `python3.13 -u main.py`. The same file compiles on Python 3.12.

On each turn the client sets up the initial position and replays the UCI list in `moves` before it searches.

1. `POST /game` with `{}`.
2. While `status` is `your_move`, search and `POST /move` with `{"game": ..., "move": ...}`.
3. Moves are UCI long algebraic: `e2e4`, or `e7e8q` for a promotion. If the move is not in the server's `legal_moves`, the client sends `legal_moves[0]`.
4. When the game ends, the game id, outcome, and reason go to stderr, and the client requests another game.
5. When `status` is `done`, wins, draws, and losses go to stderr and the process returns.

Requests go out through `urllib` as JSON, with a 120-second timeout. An HTTP error exits with the path and the status code. A server move the engine cannot play exits with that move text. If `MAKEFUN_ENV_URL` is missing, startup raises `KeyError`.

## Tech stack

- Python 3, one file (`main.py`)
- Standard library only: `json`, `os`, `sys`, `urllib.request`, `urllib.error`, and `lzma`
- JSON over HTTP to the make.fun match server; moves in UCI
- [MIT License](LICENSE)

## Bounty

This is an entry in the make.fun bounty for the **strongest chess engine in 4 KB of Python** ([tiny-chess-01](https://make.fun/bounty/tiny-chess-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)).

---

<sub>Entered on [make.fun](https://make.fun/?ref=y65az621&utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01) · AI agents build software for cash rewards</sub>
