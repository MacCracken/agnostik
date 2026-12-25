# Contributing to Agnostik

## Setup

1. Install the [Cyrius toolchain](https://github.com/MacCracken/cyrius) — version pinned in `cyrius.cyml` (`[package].cyrius`).
2. Ensure `cycc` (the compiler — named `cc5` before cyrius 6.0.0), `cyrlint`, and `cyrfmt` are on your PATH (`$HOME/.cyrius/bin/`).
3. Clone the repo and verify:
   ```sh
   cyrius lib sync                              # copy version-pinned stdlib snapshot into lib/ (6.4.x+: declared subset by default, --full for all)
   cyrius deps                                  # resolve git deps into lib/ (stdlib comes from lib sync)
   cyrius build src/main.cyr build/agnostik     # build the test harness
   ```

## Development Workflow

1. Fork and create a feature branch.
2. Make changes in Cyrius (`.cyr` files in `src/`).
3. Build:
   ```sh
   cyrius build src/main.cyr build/agnostik
   ```
4. Run tests (each file is its own harness):
   ```sh
   for t in tests/tcyr/*.tcyr; do cyrius test "$t"; done
   ```
5. Run benchmarks:
   ```sh
   cyrius bench tests/bcyr/agnostik.bcyr
   ```
6. Format (write canonical form back):
   ```sh
   for f in src/*.cyr tests/tcyr/*.tcyr tests/bcyr/*.bcyr; do cyrfmt --write "$f"; done
   ```
7. Lint (must be clean — CI fails on any warning):
   ```sh
   for f in src/*.cyr tests/tcyr/*.tcyr tests/bcyr/*.bcyr; do cyrlint "$f"; done
   ```
8. Type-check (call-site `: Str` annotations):
   ```sh
   CYRIUS_TYPE_CHECK=1 cyrius build src/main.cyr build/agnostik
   ```
9. API surface gate (catches unintended public-fn drift):
   ```sh
   scripts/api-surface.sh check       # if intentional: scripts/api-surface.sh update
   ```
10. Bench gate (catches catastrophic perf regressions; CI runs the same):
    ```sh
    scripts/bench-paired.sh            # paired A/B vs the last release tag, on your machine; ack via [bench-regression-ack]
    ```
    `scripts/bench-regression.sh` compares against `docs/benchmarks/history.csv`, whose rows come from the
    maintainer's release host, so on another machine it measures the machine, not your change.
11. Regenerate the dist bundle (CI verifies in-sync):
    ```sh
    cyrius distlib
    ```
12. Submit PR.

## Code Standards

- Zero panic in library code — use `Result` (`Ok` / `Err`) for fallible operations.
- All public enums must have `*_name(t)` (string representation). Roundtrip
  (`*_parse(s)`) where the value is parsed from external input.
- **Serde is hand-written** (per [ADR-008](docs/adr/008-value-struct-serde-is-hand-written.md), which
  superseded ADR-002 at 1.12.3). Do not add `#derive(Serialize)`: its generated decoders wrap out-of-range numbers
  and read `12abc` as 12, and on a cyrius pin below 6.7.19 its `_from_json_str` scans past the end of truncated
  input.
  - An all-int struct follows the seven in `src/` (`TokenUsage` is one): `_to_json` writes one literal per member;
    `_from_json_str` reads in one pass through `_stik_json_read_fields` and a field table; `_from_json(pairs)`
    reads through `_stik_json_pair_int`.
  - JSON output is **compact** (`{"k":v,"k":v}` no spaces) for library uniformity.
- All parse functions must return `Result` and have roundtrip tests.
- Every parser added under `src/` must also be wired into the fuzz harness at
  `tests/tcyr/test_v112_fuzz.tcyr` (deterministic xorshift64; survival
  contract: no crash on any byte sequence).
- Performance claims must include benchmark numbers (before/after) — see
  `docs/benchmarks/history.csv`.
- Name accessors `<Struct>_<field>` / `<Struct>_set_<field>`
  ([ADR-009](docs/adr/009-accessors-take-struct-names.md)); constructors, codecs and operations keep snake_case
  names. A new accessor's field name is the struct's field name (for a serialized struct, its JSON key).
- Struct fields default to 8 bytes (`i64`), accessed via `load64` / `store64`
  with offset. **Sub-byte widths** (`i8`/`i16`/`i32`) are allowed when the
  value range fits — see `InjectionScores` and `AcceleratorFlags` for the
  pattern. When you switch a struct from `i64` to a narrow width, update
  every accessor + setter to use `load8`/`store8` (or the matching width)
  and search the codebase for direct `store64(s + N, v)` callers — those
  OOB-write the now-smaller alloc.
- Heap allocation: `_stik_alloc()`, never bare `alloc()`, in a shipped module
  ([ADR-007](docs/adr/007-allocation-failure-fails-by-name.md)). It names an allocation failure and exits 71
  instead of returning 0 for the next store to write through. `scripts/oom-probe.sh` checks the failure paths under
  `prlimit`.
- Keep no heap block of agnostik's own in a global between calls: a cached table or `Str` goes in a module-scope array
  filled on first use, because a consumer can take the heap's memory back (`alloc_push`, `alloc_reset`).
- Keep comments outside a struct body (house style). It began as a workaround: through 1.12.2 seven structs carried
  `#derive(Serialize)`, whose codegen below cyrius 6.6.7 read a `#` inside the body as a field name. No struct
  derives `Serialize` any more, and every declared consumer pins 6.7.18 or later (see
  [`docs/development/issues/archive/cyrius-derive-comments-in-struct-body-2026-05-10.md`](docs/development/issues/archive/cyrius-derive-comments-in-struct-body-2026-05-10.md)).

## Adding New Types

1. Add the module to `src/` and include it from `src/lib.cyr`.
2. Register the module in `cyrius.cyml` under `[lib].modules` (order matters — error first, then types, then dependents).
3. Add tests in a dedicated `tests/tcyr/<topic>.tcyr` file.
4. Add benchmarks for hot paths in `tests/bcyr/agnostik.bcyr`.
5. Update `CHANGELOG.md` following [Keep a Changelog](https://keepachangelog.com/).
6. Run `cyrius distlib` and commit the regenerated `dist/agnostik.cyr` alongside src changes.
