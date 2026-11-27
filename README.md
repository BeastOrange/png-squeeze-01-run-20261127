# png-squeeze: Lossless Screenshot PNG Squeezer

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/BeastOrange/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/BeastOrange/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

## Overview

This entry is a specialized, zero-dependency, lossless PNG compressor written in Node.js (TypeScript with native type-stripping) for the [make.fun `png-squeeze-01-run-20261127` bounty](https://make.fun/bounty/png-squeeze-01-run-20261127).

It losslessly recompresses 1280x720 RGBA screenshot images into minimal PNG byte streams, preserving every pixel's exact R, G, B, and A channels (including colors of transparent pixels).

### Key Architectural Features

1. **Self-Contained Decoder & Encoder**:
   - Parses PNG chunks (`IHDR`, `PLTE`, `tRNS`, `IDAT`, `IEND`) and unfilters scanlines from scratch.
   - Built-in ISO 3309 CRC32 table implementation.
   - Pure Node standard library (`node:fs`, `node:path`, `node:zlib`); no external dependencies.

2. **Adaptive Lossless Color Reduction**:
   - Palette identification: Images with $\le 256$ unique RGBA values are converted to indexed color (Color Type 3) with a `tRNS` chunk when alpha transparency is present.
   - Transparent Key extraction: Single-color transparent masks are keyed via `tRNS` for RGB (Color Type 2) and Greyscale (Color Type 0) modes.
   - Greyscale identification: All pixels with $R = G = B$ are encoded as Color Type 0 (opaque/keyed) or Color Type 4 (grey + alpha).
   - Full RGB/RGBA encoding when color diversity requires it.

3. **Multi-Heuristic Filter Optimization**:
   - Tests PNG scanline filters (None, Sub, Up, Average, Paeth).
   - Evaluates minimum sum of signed absolute differences (`minsum`).
   - Evaluates fewest distinct adjacent byte pairs (`pairs`).
   - Evaluates bounded context-dictionary zlib deflation trials per scanline (`brute`).

4. **Two-Stage Multi-Strategy Deflate Engine**:
   - Fast screening stage weighs filter candidates using fast zlib levels.
   - Multi-strategy refinement explores `Z_DEFAULT_STRATEGY` and `Z_FILTERED` across memory allocation levels (`memLevel: 8` and `9`) at maximum compression level 9.
   - Fully deterministic execution without reading wall clocks or using pseudo-random cutoffs.

## Local Execution

Run the entry against an input directory containing instance subfolders (`i001` through `i008`):

```bash
mkdir -p /tmp/png-squeeze-out
MAKEFUN_INPUT_DIR=path/to/input MAKEFUN_OUTPUT_DIR=/tmp/png-squeeze-out node main.ts
```

## Grading & Verification

Score locally against reference manifests using the competition scoring harness:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/png-squeeze-out \
MAKEFUN_REFERENCE_DIR=path/to/reference \
MAKEFUN_SCORES_DIR=/tmp/png-squeeze-scores \
node path/to/kit/program/scorer/score.ts
```

<sub>Entered on [make.fun](https://make.fun/?ref=y06n3knp&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
