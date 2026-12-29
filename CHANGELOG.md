# Changelog

All notable changes to blood-globset are documented here.
The format follows Keep a Changelog, and versions follow SemVer.

## [0.1.1] - 2026-12-29

### Added

- `GlobSet.matches_into` / `matches_candidate_into`, mirroring
  Rust's `matches_into`: clear and refill a caller-owned
  `Vec<u64>` instead of allocating per path.
- `Error.glob()` / `Error.kind()` accessors, mirroring Rust's
  `Error::glob` / `Error::kind` (the fields stay public).

### Fixed

- Case-insensitive character classes whose range spans a case
  boundary: `[Z-a]` now matches `z` (folding only the range
  endpoints produced the empty range `[z-a]`). The folded
  image of a range is computed by intersecting it with the
  constant-shift intervals of the case-fold table.
- CI: commit `package.lock` (zero dependencies) so the
  `blood pkg fetch` step no longer fails on a missing lockfile;
  the v0.1.0 CI run was red for exactly this reason.
- Docs: `escape` backslash caveat documented (upstream parity:
  a literal backslash does not round-trip under the default
  options), and the README/CONTRIBUTING no longer claim a
  star-gate merge check that does not exist.

## [0.1.0] - 2026-12-29

### Added

- Initial port of the Rust `globset` crate 0.4.22 to Blood:
  `Glob`, `GlobBuilder` (case_insensitive, literal_separator,
  backslash_escape, empty_alternates, allow_unclosed_class),
  `GlobMatcher`, `GlobSet`, `GlobSetBuilder`, `Candidate` and
  `escape`, with Rust's syntax (`*`, `?`, recursive `**`,
  character and POSIX classes, nested alternates), options,
  error kinds and test vectors.
- Direct codepoint NFA matcher; `caps: []`, no dependencies.
  `Glob.regex` renders the Rust-style regex for debugging.
- 27 offline tests and a runnable file-filter example.

### Notes

- Deliberate divergences from Rust, documented in the README:
  `?`/classes match one codepoint instead of one byte, no
  Windows separator normalisation or invalid-UTF-8 candidates,
  and case folding covers the common scripts rather than every
  Unicode scalar.
