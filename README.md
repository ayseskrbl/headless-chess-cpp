# Headless C++ Chess Engine

A command-line chess move-generation core written in C++14. It is intended as the foundation for a PGN data pipeline and analysis tools.

## Features

* Legal move rules: check, checkmate, stalemate, castling, en passant and promotion.
* Pieces are owned by `std::unique_ptr<Piece>` on an 8x8 grid (no manual `new`/`delete`).
* Legality and perft use make/unmake, without copying the board.

## Perft Results

All counts below match the published reference values.

| Depth | Start position | Kiwipete    |
|-------|----------------|-------------|
| 1     | 20             | 48          |
| 2     | 400            | 2,039       |
| 3     | 8,902          | 97,862      |
| 4     | 197,281        | 4,085,603   |
| 5     | 4,865,609      | 193,690,690 |

`make test` covers the start position only. Kiwipete was checked with a temporary test harness that set up the pieces by hand; it is not in this repository.

## Known Limitations

* Draws by repetition, the fifty-move rule and insufficient material are not detected.
* Move generation is brute-force and favors clarity over speed.

## Build and Run

Requires `clang++` (C++14) and `make`.

```bash
make test                              # perft, depth 1 to 5

clang++ *.cpp -std=c++14 -O2 -o play_chess
./play_chess perft 4                   # custom depth
```

## Roadmap

- [x] Move generation, verified with perft
- [ ] PGN processing (multithreaded)
- [ ] AddressSanitizer run
- [ ] CSV export and pandas analysis
- [ ] Streamlit dashboard
- [ ] `pybind11` bindings
- [ ] Kiwipete as an automated test
