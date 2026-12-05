# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.1.0] - 2026-12-05

### Changed

- `board_diff/2` applies more than 32 changes in a single pass over the
  board instead of copying the board once per change: 10,000 changes on a
  255×255 board run about 40 times faster. Small diffs, the common case,
  run the same code as before.
- `board_diff/2` raises `ArgumentError` naming a change that is not an
  `{index, piece}` tuple, instead of `FunctionClauseError`.
- Requires Elixir 1.16 or later.
- `CHANGELOG.md` is shipped in the Hex package and linked from the
  documentation, which points to the sources of the release.
- Dialyzer keeps its PLT in `priv/plts`, which Git ignores.

[3.1.0]: https://github.com/sashite/qi.ex/compare/v3.0.0...v3.1.0
