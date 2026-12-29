# Changelog

All notable changes to blood-globset are documented here.
The format follows Keep a Changelog, and versions follow SemVer.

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
