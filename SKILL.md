---
name: blood-globset
description: Glob matching in Blood — globset.Glob, GlobBuilder options (literal_separator, case_insensitive, backslash_escape, empty_alternates, allow_unclosed_class), GlobMatcher, GlobSet/GlobSetBuilder with matching indices, Candidate basename/extension, escape. Use when a Blood program needs to match file paths against patterns like src/**/*.blood or filter file lists.
---

# blood-globset

Package `globset` (repo `Zul-Qarnain/blood-globset`), pinned to
Blood 0.0.26. Pure Blood, `caps: []`, no dependencies. Port of
Rust globset 0.4.22 semantics and test vectors; direct codepoint
NFA matcher (not Blood's regex package).

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-globset@v0.1.1 --name globset
blood pkg lock
```

No caps or grants lines needed.

## API

```blood
let m = globset.Glob.new("*.rs")?.compile_matcher()
m.is_match("foo/bar.rs")        // true: * crosses / by default

let flat = globset.GlobBuilder.new("*.rs")
    .literal_separator(true)    // * and ? cannot match /
    .case_insensitive(true)
    .build()?.compile_matcher()

let set = globset.GlobSetBuilder.new()
    .add(globset.Glob.new("*.rs")?)
    .add(globset.Glob.new("src/**/foo.rs")?)
    .build()
set.matches("src/bar/foo.rs")   // [0, 1] indices, in order
set.is_match("src/lib.rs")      // any glob
set.matches_all("src/lib.rs")   // every glob; empty set is true

globset.escape("a*b")           // "a[*]b" literal glob (\ not bracketed, as in Rust)
let into = Vec.new<u64>()
set.matches_into("src/lib.rs", mut into)  // clear + refill, Rust matches_into
globset.Candidate.new("src/lib.rs").basename()    // "lib.rs"
globset.Candidate.new("src/lib.rs").extension()   // ".rs"
```

## Rules an agent must not get wrong

- Parsing fails with `globset.Error { glob, kind }`; kinds are
  `UnclosedClass`, `InvalidRange { start, end }` (codepoints),
  `UnopenedAlternates`, `UnclosedAlternates`,
  `TooManyNestedAlternates` (over 100 deep), `DanglingEscape`.
  Handle with `?` or `try ... match`.
- `**` is recursive only as `**/` prefix, `/**` suffix or `/**/`
  middle; bare `**` matches everything. Anywhere else it is two
  `*` patterns (`a**b` == `a*b`), matching Rust 0.4.22.
  `foo/**` does not match `foo`; `**/foo` matches `foo`.
- Defaults are Rust-on-Unix: backslash escapes ON, everything
  else off. Empty alternates are dropped unless
  `empty_alternates(true)`: `foo{,.txt}` alone matches only
  `foo.txt`.
- Paths match exactly as given: `.`/`..` are literal, `\` is
  never a separator, no normalisation.
- `?` and classes match one Unicode codepoint (Bangla/emoji
  safe), deliberately unlike Rust's byte regex. `*`/`?`/`**` do
  not match `\n` except under `literal_separator`.
- Builder option methods and `GlobSetBuilder.add` consume and
  return the builder: chain them, do not call them as statements
  on a variable you reuse unchanged.
- Example/test data must be clearly fake. Docs and examples in
  English.
