# Tiny Checkers — 4KB Python checkers engine

An English draughts engine that plays a full trial against the make.fun
checkers referee over HTTP. One file (`source.py`, packed into `main.py`).

## How it plays

- Alpha-beta search with iterative deepening and a fixed node budget per
  move (deterministic: the same position always gets the same move).
- Transposition table (reset each move), killer moves and history heuristic
  (kept across moves), capture quiescence.
- Evaluation: material (man 100, king 130) + piece-square tables + a trade
  bonus that grows as pieces leave the board.
- A lone legal move is played at once; the engine resigns only when it has
  no legal move.

## Entry

make.fun bounty `tiny-checkers-01-run-20261201` — "The strongest checkers
engine in 4 KB of Python".
