# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/youngemdu004/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/youngemdu004/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

`main.py` (3,858 bytes) is the whole entry: an English-draughts engine that
plays the make.fun house ladder over the env's HTTP protocol. The file holds
an lzma-compressed, base85-encoded payload plus a two-line unpacker (a form
the competition rules explicitly allow); the payload is the engine source.

Rules implemented (OpenSpiel English draughts, exactly as the env plays
them): men step and capture diagonally forward only; kings move and jump one
square in all four diagonal directions; captures are compulsory with free
choice among them (no maximum-capture rule) and a jump sequence must be
completed with the same piece; crowning ends the move at once; a side with
no legal move loses; 40 plies without a capture, or 400 plies total, draw.

Engine design:

- Bitboard position (black / white / king masks) with incremental Zobrist
  hashing and an incrementally maintained evaluation, so leaves are cheap.
- Negamax alpha-beta with principal-variation search, iterative deepening
  under a fixed node budget (never a clock — the replay stays
  byte-identical), a transposition table (mate-score adjusted, keyed on the
  position, side, no-capture count and plies-to-cap), capture extensions at
  the horizon, and capture/history move ordering.
- Evaluation: man 100, king 300, advancement and centre piece-square terms,
  back-rank guard, king centrality, and an endgame trade term.
- The node budget grows as pieces come off and tapers in very long games,
  sized so a whole 24-game trial stays far inside the 360 s clock and every
  move answers far inside the 10 s move limit. A lone legal move is played
  at once. Any surprise from the env falls back to a capture-greedy legal
  move rather than risking the game.

Local verification (details in the build notes): move generation compared
against a port of the env's own generator on 2,507 positions with zero
mismatches; two fresh processes choose identical moves; full practice
trials played against the real env server; match series against the env's
own ladder engines (undefeated vs depth-6, competitive with depth-8 and
the 32k-node rung).

License: MIT (see LICENSE). The engine is original code written for this
competition.

## Run it

```sh
MAKEFUN_PROMPT_FILE=<prompt.txt> MAKEFUN_ENV_URL=<env-url> python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=f59rjh6w&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
