# blood-globset

[![CI](https://github.com/Zul-Qarnain/blood-globset/actions/workflows/ci.yml/badge.svg)](https://github.com/Zul-Qarnain/blood-globset/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-red.svg)](https://github.com/anomalyco/blood)
[![Tests](https://img.shields.io/badge/tests-31%20offline-brightgreen.svg)](#develop)
[![BloodPkg](https://bloodpkg.org/badge/zul-qarnain/blood-globset.svg)](https://bloodpkg.org/pkg/zul-qarnain/blood-globset/)

**Glob matching for [Blood](https://github.com/anomalyco/blood)** —
single globs and glob sets, ported from the Rust
[`globset`](https://crates.io/crates/globset) crate (0.4.22,
BurntSushi) with the same syntax, builder options, error kinds
and test vectors.

Pure Blood, `caps: []` — no filesystem, network, clock or
randomness, and no dependencies. Matching runs on a direct NFA
over Unicode codepoints, not on Blood's `regex` package, so `?`
and character classes match one codepoint (Bangla filenames work
as expected) instead of one byte.

> **Pre-alpha warning:** Blood itself is early pre-alpha with no
> backward compatibility before 1.0. This package is pinned to
> Blood **0.0.26**.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-globset@v0.1.1 --name globset
blood pkg lock
```

Or from the [blood.supply registry](https://blood.supply/registry/#/zul-qarnain/globset):

```sh
blood pkg add zul-qarnain/globset
blood pkg lock
```

No caps or grants lines are needed: this package asks for nothing.

## Quick start

One glob:

```blood
let glob = globset.Glob.new("*.rs")?.compile_matcher()
glob.is_match("foo.rs")       // true
glob.is_match("foo/bar.rs")   // true: * crosses / by default
glob.is_match("Cargo.toml")   // false
```

Configured with the builder — here `*` may not cross `/`:

```blood
let glob = globset.GlobBuilder.new("*.rs")
    .literal_separator(true)
    .build()?
    .compile_matcher()
glob.is_match("foo/bar.rs")   // false
```

Many globs at once; `matches` returns the indices that matched:

```blood
let set = globset.GlobSetBuilder.new()
    .add(globset.Glob.new("*.rs")?)
    .add(globset.Glob.new("src/lib.rs")?)
    .add(globset.Glob.new("src/**/foo.rs")?)
    .build()
set.matches("src/bar/baz/foo.rs")   // [0, 2]
set.is_match("src/lib.rs")          // true
set.matches_all("src/lib.rs")       // false
```

Run the full example (all data fake):

```sh
blood run globset.examples.filter_files.main
```

## Syntax

Standard Unix-style glob syntax, exactly as in Rust globset:

- `?` matches any single character. With `literal_separator`,
  it can never match `/`.
- `*` matches zero or more characters. With `literal_separator`,
  it can never match `/`.
- `**` recursively matches directories, in three positions:
  - `**/` prefix matches all directories including none:
    `**/foo` matches `foo` and `bar/foo`, not `foo/bar`.
  - `/**` suffix matches all sub-entries: `foo/**` matches
    `foo/a` and `foo/a/b`, but not `foo`.
  - `/**/` matches zero or more directories: `a/**/b` matches
    `a/b` and `a/x/y/b`.
  - Bare `**` (also `**/`, `**/**`) matches everything.
  - A `**` anywhere else is two consecutive `*` patterns, as in
    Rust globset 0.4.22: `a**b` behaves like `a*b`.
- `{a,b}` matches `a` or `b`; branches are arbitrary globs and
  nesting is allowed up to 100 deep.
- `[ab]` matches `a` or `b`; `[!ab]` and `[^ab]` match any
  character except `a` and `b`. Ranges work: `[a-z]`, `[!0-9]`.
  A `]` first in the class is literal (`[]]`), as is a `-` first
  or last (`[-a]`, `[a-]`).
- `[[:alpha:]]`, `[[:digit:]]`, `[[:space:]]` etc. match POSIX
  classes with ASCII definitions (`alnum`, `alpha`, `blank`,
  `cntrl`, `digit`, `graph`, `lower`, `print`, `punct`, `space`,
  `upper`, `xdigit`), combinable with ranges: `[[:digit:]a-f]`.
- Metacharacters can be escaped with class notation: `[*]`
  matches `*`. `globset.escape(s)` brackets every metacharacter
  in a literal string for you. Upstream caveat, kept for
  parity: `escape` does not bracket `\`, so under the default
  `backslash_escape` the escaped form of a string containing a
  literal backslash does not round-trip (`escape("a\\b")`
  matches `ab`, not `a\b`); use `backslash_escape(false)` or
  write `[\\]` yourself.
- With `backslash_escape` on (the default), `\` escapes the next
  character: `\*` matches `*`, `\\` matches `\`, and `\a` matches
  `a`. With it off, `\` is an ordinary literal character.

Paths are matched exactly as given: `.` and `..` components are
literal text (`./foo` does not match `foo`), and nothing is
normalised.

## API

| Item | Notes |
|------|-------|
| `globset.Glob.new(pattern)` | Parse with default options; fails `{ globset.Error }` |
| `globset.Glob.with_options(pattern, options)` | Parse with a `globset.Options` struct |
| `globset.GlobBuilder.new(pattern)` | Builder; `.case_insensitive(yes)`, `.literal_separator(yes)`, `.backslash_escape(yes)`, `.empty_alternates(yes)`, `.allow_unclosed_class(yes)` chain, then `.build()?` |
| `glob.compile_matcher()` | Compile to a `GlobMatcher` |
| `matcher.is_match(path)` / `matcher.is_match_candidate(c)` | Match a path string or a `Candidate` |
| `glob.glob()` / `glob.options()` | The pattern and options it was parsed with |
| `glob.regex()` | Rust-style regex string, e.g. `(?-u)^.*\.rs$`, for debugging |
| `globset.Candidate.new(path)` | `.path()`, `.basename()`, `.extension()` (extension includes the dot; `.rs` has extension `.rs`) |
| `globset.GlobSetBuilder.new().add(glob)...build()` | Build a set; `add` chains |
| `globset.GlobSet.new([glob, ...])` / `globset.GlobSet.empty()` | Build directly |
| `set.is_match(path)` / `set.matches_all(path)` | Any / every glob matches; empty set matches all |
| `set.matches(path)` | `Vec<u64>` of matching indices, in order |
| `set.matches_into(path, mut into)` / `set.matches_candidate_into(c, mut into)` | Rust `matches_into`: clear and refill a caller-owned `Vec<u64>` |
| `err.glob()` / `err.kind()` | Rust `Error::glob` / `Error::kind` accessors (fields also public) |
| `set.len()` / `set.is_empty()` | Size of the set |
| `globset.escape(s)` | Bracket-escape metacharacters in a literal |

Builder defaults match Rust on Unix: `backslash_escape` on,
`case_insensitive`, `literal_separator`, `empty_alternates` and
`allow_unclosed_class` off. Empty alternates are dropped when
the option is off, so `foo{,.txt}` matches only `foo.txt` until
you enable `empty_alternates`.

Parse failures are `globset.Error { glob, kind }` with kinds
mirroring Rust: `UnclosedClass`, `InvalidRange { start, end }`
(codepoints), `UnopenedAlternates`, `UnclosedAlternates`,
`TooManyNestedAlternates`, `DanglingEscape`.

## Honest limits

- **Codepoints, not bytes.** Rust globset compiles to byte-mode
  regexes, where `?` matches one byte and `[☃]` matches one byte
  of the snowman. Here `?` and classes match one Unicode
  codepoint. This is deliberate: Bangla and emoji filenames
  behave the way a reader expects. Literal text matches the same
  either way.
- **Newline rule kept from Rust.** `*`, `?` and `**` do not match
  `\n` (Rust's regex `.`/`.*`), except under `literal_separator`,
  where `[^/]`/`[^/]*` do. Negated classes match `\n`.
- **Case folding coverage.** `case_insensitive` uses Unicode
  simple case folding for ASCII, Latin, Greek, Cyrillic, Armenian,
  Georgian and fullwidth, plus specials like Kelvin sign → `k`
  and long s → `s`. Rust folds every Unicode scalar; codepoints
  outside the table here fold to themselves.
- **No Windows path semantics.** Candidate paths are not
  separator-normalised and `\` is never a separator; Blood
  programs get Unix semantics on every platform. Rust's
  `Candidate::from_bytes` (invalid UTF-8 paths) is not ported —
  paths are Blood `str`.
- **No match strategies.** Rust's GlobSet uses literal/extension/
  prefix/suffix strategies for speed; this port runs each glob's
  NFA directly. Results are identical; very large sets are
  slower. NFA simulation is linear in path length per glob, with
  no backtracking blowups.
- Deprecated Rust error kinds `InvalidRecursive` and
  `NestedAlternates`, and the regex-compilation error, cannot
  occur here and are not in `ErrorKind`.

## Attribution

Behaviour and test vectors are ported from the Rust
[globset](https://github.com/BurntSushi/ripgrep/tree/master/crates/globset)
crate, version 0.4.22, by Andrew Gallant (BurntSushi), licensed
MIT OR Unlicense. This is an independent Blood implementation
written from the crate's documented semantics; see
[LICENSE](LICENSE) and [NOTICE](NOTICE).

Part of the **Rust to Blood** series: porting well-known Rust
crates to Blood, one by one, only where nobody else has made
them yet.

## Develop

```sh
blood check
blood lint
blood test
blood run globset.examples.filter_files.main
```

31 offline tests: the Rust crate's own vectors plus Bangla,
emoji, newline and edge cases.

## Contributing

Issues and pull requests are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md). Starring the repository is
appreciated and helps discovery, but nothing blocks merging
on it.

## License

MIT — see [LICENSE](LICENSE).
