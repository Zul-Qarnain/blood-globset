# Contributing to blood-globset

Thanks for your interest in contributing! Issues and pull requests
are welcome.

## Before you push

- Keep all example and test data obviously fake. Never commit real
  personal data.
- Run the full check suite and make sure it is green:

  ```sh
  blood pkg fetch && blood check && blood lint && blood test
  blood run globset.examples.filter_files.main
  ```

- Behaviour must keep matching Rust `globset` 0.4.22 semantics,
  including edge cases and the documented divergences in the
  README. If you change behaviour, add or update tests (prefer
  the Rust crate's own vectors) and note it in `CHANGELOG.md`.
- Blood is pre-alpha: pin versions and expect breakage. This
  package is pinned to Blood 0.0.26 and declares `caps: []` —
  keep it that way; no host access and no dependencies.
- Write examples, tests and docs in English so everyone can follow.
