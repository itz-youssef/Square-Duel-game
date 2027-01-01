# Square Duel | Mathematical Strategy Game

A two-player C++ console game based on a simple combinatorial rule: remove a perfect-square number of tokens, alternating turns until the pile is empty. The player taking the final token wins.

## What it implements

- Choose a random initial pile (10–600) or a manually entered perfect square.
- Check moves using the integer square root; reject moves larger than the remaining pile.
- Alternate turns, report the remaining tokens and announce the winner.
- Play multiple rounds without restarting the program.

## Source layout

- [`CS112_A1_T5_20230519.cpp`](CS112_A1_T5_20230519.cpp) — Complete game loop, validation and random pile generation.

## Getting started

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "CS112_A1_T5_20230519.cpp" -o square-duel
./square-duel
```

## Scope and limitations

Educational local multiplayer exercise; no AI opponent. Use strictly positive moves: the current validation also accepts zero.
