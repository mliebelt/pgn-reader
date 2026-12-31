# Change Log

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## 1.4.0

Published 2026-12-31.

### Changed

* Update to `pgn-parser` ^1.7.0. Details in the changelog of `pgn-parser`.
  * Notation of the FIDE Laws of Chess is read: castling with zeros (`0-0`, `0-0-0`), `++` for checkmate, and `e.p.` after moves in long form (before: reading the game failed). The moves are written in correct SAN. `++` for a move that is only check is written as `+`.
* Update to `pgn-writer` ^1.3.0, so there are new options for `writePgn()`. Details in the changelog of `pgn-writer`.
  * **`writePgn()` writes draw offers as `(=)`** (before: they were lost). As this is not valid PGN, use `writePgn({ drawOffer: 'no' })` to omit them.
  * `writePgn({ locale: 'de' })` writes the piece letters of the given language.

### Fixed

* The tags `Time` and `UTCTime` are read with a fraction of a second (before: reading the game failed).
* `writePgn()` escapes double quotes and backslashes in tag values. Tags with the value `0` are not lost any more, unrated players are written as `-`.

## 1.3.3

Published 2026-12-28.

### Fixed

* Update to `pgn-parser` ^1.6.0. Details in the changelog of `pgn-parser`.
  * NAGs and comments directly after a move are read in any order, like `e4 {comment} $1` (before: reading the game failed).
  * Lines that start with `%` are ignored (escape mechanism of the PGN specification), instead of failing to read the game.
  * Messages of a comment after the last variation are not added twice any more.

## 1.3.2

Published 2026-12-17.

### Fixed

* `startPlay` together with `hideMovesBefore` works again (see [pgn-viewer#790](https://github.com/mliebelt/pgn-viewer/issues/790)). Before, reading the game failed for most start moves, e.g. with `Cannot read properties of null (reading 'index')`.
  * The game starts with the given move, the position before it is the start position (tags `SetUp` and `FEN`). Variations of the remaining moves are kept.
  * The start move has to be in the main line. If it is the first move, only part of a variation, or does not exist, the whole game is kept.
  * With `manyGames`, the other games are kept.

## 1.3.1

Published 2026-12-07.

### Fixed

* [#269](https://github.com/mliebelt/pgn-reader/issues/269) Pawn captures written without `x` (`bc3`, `ba8=Q`) are read now (before: `No legal move`), when exactly one legal move matches. They are written in correct SAN (`bxc3`). Piece captures without `x` (`Bc6`) were already read since chess.js 1.4.

## 1.3.0

Published 2026-12-07.

### Changed

* Update to `pgn-parser` ^1.5.0: more NAG glyphs are read, empty variations are ignored, and `↑` / `→` are read as `$36` / `$40` (they were swapped before). Details in the changelog of `pgn-parser`.
* Update to `pgn-writer` ^1.2.0. **`writePgn()` writes NAGs differently**: as symbols by default (`1. e4! e5 ⩲`, instead of `1. e4$1 e5$14`), with `writePgn({ nags: 'standard' })` always as `$<number>` with one space before (`1. e4 $1 e5 $14`). Other values: `core`, `all`. Commands inside comments (`[%clk]`, `[%eval]`, ...) are written together with the text as one comment. The parameter of `writePgn` is typed now (`PgnWriterConfiguration`). Details in the changelog of `pgn-writer`.

### Fixed

* [#272](https://github.com/mliebelt/pgn-reader/issues/272) The tag `FEN` defines the start position also without the tag `SetUp` (before: `No legal move`). `SetUp "0"` still forces the standard start position.
* [#113](https://github.com/mliebelt/pgn-reader/issues/113) Null moves (`--`, `Z0`) are complete now: a black null move has a move number, and the variations of a null move are read (before, they were not read, and `writePgn()` lost moves of them).

## 1.2.33

Published 2026-12-01.

### Changed

* CI runs the tests on Node 22, 24 and 26 (Node 20 is end of life). No change for users of the package.

### Fixed

* [#266](https://github.com/mliebelt/pgn-reader/issues/266) `getGame(index)` returns the moves and the game comment of game `index`. Before, it returned the tags of game `index`, but the moves and the game comment of the current game (reported in [pgn-viewer#475](https://github.com/mliebelt/pgn-viewer/issues/475)). The state of the reader (current game, moves, position) does not change.

## 1.2.32

Published 2026-11-30.

### Changed

* [#262](https://github.com/mliebelt/pgn-reader/issues/262) Upgraded `@mliebelt/pgn-parser` to 1.4.20 (reads a `;` end-of-line comment on the last line, reads comments after a variation) and `@mliebelt/pgn-writer` to 1.1.0 (works directly on the parse tree of `pgn-parser`, no dependency on `pgn-reader` any more, ships its type declarations). The output of the writer did not change.
* [#262](https://github.com/mliebelt/pgn-reader/issues/262) Replaced `tsm` by `tsx` for running the tests, removed the unused `ts-node` and `ts-loader`. No known vulnerabilities in the dependencies any more. Updated `rollup` and `@types/node`.
* The changelog is named `CHANGELOG.md` now, like in the other repositories.

### Fixed

* The repository in `package.json` (shown on npmjs) pointed to `PgnViewerJS`, it is `pgn-reader` now
* Removed a dead fallback in `PgnReader.writePgn` that was reported by the type declarations of the writer. The behaviour did not change.

## 1.2.31

Published 2026-11-25.

### Changed

* Upgraded chess.js from 0.12.1 to 1.4.0, including the migration to the new chess.js 1.x API internally. The public API of this library did not change.
* Upgraded sync-fetch to 0.7.x, and `@mliebelt/pgn-parser` to 1.4.16
* [#176](https://github.com/mliebelt/pgn-reader/issues/176) Migrated to TypeScript 6.0.x
* CI runs with Node versions 20 and 22 only now, Dependabot auto-merge is restricted to verified patch updates

### Fixed

* [#253](https://github.com/mliebelt/pgn-reader/issues/253) Wrong FEN code given - with the new chess.js version the FEN strings are now computed correctly, covered by a test case now

## 1.2.30

Published 2025-04-12.

### Changed

* NAGs `$11` and `$12` are now handled like `$10`
* Several dependency updates (rollup, TypeScript 5.x, and others)

### Fixed

* [#110](https://github.com/mliebelt/pgn-reader/issues/110) Missing SetUp / FEN when a position is given
* [#97](https://github.com/mliebelt/pgn-reader/issues/97) Fixed wrong tsconfig.json

## 1.2.29

Published 2024-08-24.

### Fixed

* [#48](https://github.com/mliebelt/pgn-reader/issues/48) Fixed handling of game switching with `manyGames: true`

## 1.2.28

First new release after a long time, that will prepare the refactoring to

* more functional api (no objects any more)
* clean API to be used by any client

The API is growing, and will at the end allow `pgn-viewer` to switch to the API methods. When that point is reached, I will eliminate the old `PgnReader`, and go to version 2.0.x then.

### Changed

* [#8](https://github.com/mliebelt/pgn-reader/issues/8) First additional API methods, not finished
* [#7](https://github.com/mliebelt/pgn-reader/issues/7) Switched from mocha, chai to uvu to speed-up tests

### Fixed

## 1.2.27

This release was done with the old setup, the issues match the issues in repository [pgn-viewer](https://github.com/mliebelt/pgn-viewer/issues) then.
