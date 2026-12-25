# Security Policy

## Supported Versions

| Version  | Supported |
|----------|-----------|
| 2.0.x    | Yes (current) |
| < 2.0.0  | No (upgrade to 2.0; see below) |

Security fixes ship in a new release on the current line. There are no
backport branches. Within a major line every release keeps the public API
(additions only), so moving to the current release is the upgrade path. A 1.x
consumer moves to 2.0 with [`docs/migration/`](docs/migration/README.md). The
2.0.0 break is the accessor rename, applied mechanically by
`scripts/migrate-2.0.0.sh`, plus the output changes listed in the CHANGELOG's
`[2.0.0]` Breaking sections. Feature work targets the current minor only. The
table moves to the new line at each minor cut.

## Scope

Agnostik is a type-vocabulary library with zero external dependencies (stdlib
only). Primary attack surfaces:

1. **Deserialization of untrusted input** via the JSON parser primitives
   (`_stik_json_int`, `_stik_json_str`, `_stik_json_find_value`; named
   without the `_stik_` prefix before 1.7.0) and the public
   `<Struct>_from_json_str` / `*_from_str` parse functions. All parsers are
   bounds-checked against the source length, return `Result` with
   descriptive error codes, and are exercised by:
   - **Roundtrip tests** in `tests/tcyr/test_serde_roundtrip.tcyr` and the
     v1.1.0 byte-exact golden corpus at
     `tests/tcyr/test_v110_serde_golden.tcyr`.
   - **Fuzz harness** at `tests/tcyr/test_v112_fuzz.tcyr` (v1.1.2) — 8
     parser entry points × 200 deterministic xorshift64 iterations + every
     audit finding's input shape as a regression seed; runs every CI build.
   - Since 1.12.3 the JSON reader matches top-level members only and takes
     a repeated key's last value (F-029). A number outside i64 reads 0. Every
     parser returns an Err for a 0 `Str`. The seven value structs'
     `<Struct>_from_json_str` read up to the NUL and never past it (F-047,
     ADR-008). `tests/tcyr/test_v1123_hardening.tcyr` fuzzes all three.
2. **Identifier generation** — `agent_id_new` / `span_id_new` /
   `trace_id_new` draw every ID from the kernel CSPRNG through the stdlib's
   portable `sys_getrandom` (F-022, v1.6.2), never a raw syscall number.
   If it cannot supply the bytes, they fail loudly — a stderr message and
   exit 70 — rather than degrade to a deterministic seed (see audit F-001).
   There is no `/dev/urandom` fallback: F-023 (v1.6.3) removed it, since
   its raw syscall numbers were wrong on agnos. A Linux kernel older than
   3.17, or a sandbox that denies `getrandom`, therefore exits rather than
   generating IDs.
3. **OTLP wire-format encoding** (v1.2.0; completed in v1.10.0) in
   `src/proto.cyr` and the `*_to_otlp_proto` encoders. Output is tested byte
   for byte against protoc's encoding of the official schema, and fuzzed
   through a schema walker. The encoders read caller-built structs, not
   external bytes. Attribute values are typed `AnyValue` boxes; an unknown
   type, nesting 16 levels deep or a cycle encodes as an empty value, not a
   crash or unbounded recursion. Since v1.12.0 every protobuf `string` field
   is valid UTF-8 (ADR-006): an attribute value or log body that is not goes
   out as `bytes_value`, unchanged, and other strings get U+FFFD for each
   ill-formed subpart. So a strict decoder never rejects a message over a
   caller's bytes. Since 2.0.0 the JSON writers apply the same rule, so their
   text is always valid JSON.
4. **Allocation failure** (v1.12.3, ADR-007). The stdlib's `alloc` returns
   0, rather than aborting, when the heap cannot grow or a size is <= 0 or
   over 2 GiB. agnostik never writes through that 0. `agnostik_err_new`
   returns a static out-of-memory error, so failure reporting keeps working.
   Every other allocation fails by name: `agnostik: allocation failed` on
   stderr and exit 71. A consumer can therefore see agnostik end the process
   when memory runs out, as it already does for a missing CSPRNG (exit 70).
   Before 1.12.3 that case was a write through address 0, a SIGSEGV on Linux.
   `scripts/oom-probe.sh` checks both paths under `prlimit` in CI.
   Since 2.0.1 agnostik keeps no heap block of its own in a global from one
   call to the next (F-048), so a consumer may take its heap back with
   `alloc_push` / `alloc_reset`. Through 2.0.0 the JSON decoders and the
   genesis-hash check could then read reused memory.
5. **Secrets and the audit chain** (v2.0.0).
   - **Secrets:** `secret_matches` compares a presented credential with a stored `Secret` in time that depends
     only on the two lengths. An empty or destroyed secret matches nothing, so an unset key authenticates no one.
     `str_eq` is not for credentials: its timing reveals how much of a guess was right.
   - **The audit chain:** `AuditEntry_to_canonical` gives the bytes to hash and sign: a fixed, injective encoding
     (ADR-011), so two entries that differ anywhere hash differently. `IntegrityFields` keeps its own copy of
     each hash and signature.
   - **What stays with the consumer:** agnostik supplies the types and these bytes. Hashing and signature checks
     belong to the consumer's crypto library.
6. **Build toolchain supply chain** (v1.7.1). CI and the release workflow
   install the pinned Cyrius toolchain through `scripts/ci-install-cyrius.sh`.
   It checks the release's `SHA256SUMS.sig` against the cyrius Ed25519
   release key pinned in that script, then the tarball against `SHA256SUMS`,
   and only then unpacks. It fails closed: a tampered, re-signed or unsigned
   toolchain does not build agnostik's release artifacts. The library itself
   reaches the kernel only through the stdlib `sys_*` wrappers, and the CI
   scan rejects a raw `syscall(` in `src/`.

Out of scope: process spawning, file write surface, network surface,
shell interpolation — verified by the `Security Scan` job in
`.github/workflows/ci.yml`.

## Audits

| Date       | Scope | Findings | Report |
|------------|-------|----------|--------|
| 2026-04-26 | Pre-1.0.0 hardening pass | 11 closed (F-001..F-011) | [`docs/audit/2026-04-26-audit.md`](docs/audit/2026-04-26-audit.md) |
| 2026-05-10 | Post-1.0 cadence (1.0.1..1.0.7 cumulative diff) | 1 INFO closed (F-012); F-001..F-011 re-verified | [`docs/audit/2026-05-10-audit.md`](docs/audit/2026-05-10-audit.md) |
| 2026-06-01 | v1.3.0 closeout pass | 1 LOW closed (F-013, bounded `version_from_str` scan) | [`docs/audit/2026-06-01-audit.md`](docs/audit/2026-06-01-audit.md) |
| 2026-08-24 | v1.3.7 P(-1) full-source sweep | F-014..F-021: 6 closed in v1.3.7, 2 contract gaps closed in v1.4.0 | [`docs/audit/2026-08-24-audit.md`](docs/audit/2026-08-24-audit.md) |
| 2026-09-23 | v1.6.2 cross-target syscall review (cyrius 6.6.2 → 6.6.6) | F-022 (MEDIUM) closed in 1.6.2; F-023 and F-024 (LOW) closed in 1.6.3 | [`docs/audit/2026-09-23-audit.md`](docs/audit/2026-09-23-audit.md) |
| 2026-10-14 | v1.6.5 toolchain refresh (cyrius 6.6.6 → 6.6.20): advisories CYRIUS-2026-0009..0035 against agnostik's reach | No findings; CYRIUS-2026-0028 reaches `version_to_str` but was never exploitable there | [`docs/audit/2026-10-14-audit.md`](docs/audit/2026-10-14-audit.md) |
| 2026-10-14 | v1.7.0 minor-cut pass (same report, second section) | F-025 (LOW): unnamespaced private helpers could be replaced by another library's in a consumer's unit; fixed in 1.7.0 (`_stik_` prefix + CI gate) | [`docs/audit/2026-10-14-audit.md`](docs/audit/2026-10-14-audit.md) |
| 2026-10-14 | v1.7.1 release pass (same report, third section): raw-syscall gate, verified toolchain install, aarch64 CI | No findings | [`docs/audit/2026-10-14-audit.md`](docs/audit/2026-10-14-audit.md) |
| 2026-10-14 | v1.8.0 minor-cut pass (same report, fourth section): cyrius 6.6.20 → 6.7.9, 50 enum name/parse fns, cross-library symbol scan | No findings | [`docs/audit/2026-10-14-audit.md`](docs/audit/2026-10-14-audit.md) |
| 2026-10-14 | v1.9.0 minor-cut pass (same report, fifth section): `RestartPolicy` pair, every fn documented, Unix-time stamps, span-id byte order | F-026 (LOW): two JSON string fields (`export_endpoint`, `AgentInfo` `name`) serialized unescaped; fixed in 1.9.0 | [`docs/audit/2026-10-14-audit.md`](docs/audit/2026-10-14-audit.md) |
| 2026-10-14 | v1.10.0 minor-cut pass (same report, sixth section): OTLP completion, the in-place protobuf buffer, the Status field fix | F-027 (LOW, defense in depth): the OTLP encoders could write out of bounds on a negative-length `Str` or read address 0 on null span fields; fixed in 1.10.0 | [`docs/audit/2026-10-14-audit.md`](docs/audit/2026-10-14-audit.md) |
| 2026-10-14 | v1.11.0 minor-cut pass (same report, seventh section): checked trait dispatch, argument-passing hand-offs, the UUID separator check, 91 setters, newer Landlock rights | No findings | [`docs/audit/2026-10-14-audit.md`](docs/audit/2026-10-14-audit.md) |
| 2026-10-14 | v1.12.0 minor-cut pass (same report, eighth section): the UTF-8 writer, Resource / Scope encoders, export requests, histograms, exemplars | No findings | [`docs/audit/2026-10-14-audit.md`](docs/audit/2026-10-14-audit.md) |
| 2026-10-28 | v1.12.1 toolchain refresh (cyrius 6.7.9 → 6.7.18): advisories CYRIUS-2026-0036..0050 against agnostik's reach, silent 6.7.10–6.7.18 changes, re-vendored stdlib, syscall wrappers on every target | No findings; 0045 (`bayan` PDF) and 0047 (`io` `file_write_atomic`) sit in vendored modules agnostik never calls | [`docs/audit/2026-10-28-audit.md`](docs/audit/2026-10-28-audit.md) |
| 2026-10-28 | v1.12.2 CI pass (same report, second section): actions checkout v7 / upload-artifact v7 / download-artifact v8 / action-gh-release v3, the `ubuntu-26.04` runner, the `xxd`-free installer, a read-only CI token | No findings; GHSA-cxww-7g56-2vh6 (download-artifact < 4.1.3) is out of range | [`docs/audit/2026-10-28-audit.md`](docs/audit/2026-10-28-audit.md) |
| 2026-10-28 | v1.12.3 P(-1) pass (same report, third section): full review of `src/`, from anuenue's unchecked-allocation report | F-028..F-047, all repaired: three MEDIUM (F-029 JSON parser differential, F-032 fail-open score validator, F-047 derived decoders' over-read), sixteen LOW, one INFO; v2.0.0 carries the items that need new API | [`docs/audit/2026-10-28-audit.md`](docs/audit/2026-10-28-audit.md) |
| 2026-10-28 | v2.0.0 release pass (same report, fourth section): the accessor rename and derive, `_stik_json_int` as a Result, the seven items deferred from 1.12.3 (sandbox fields, set flags, `secret_matches`, the canonical audit encoding, the OTLP span kind, UTF-8 JSON, provider enums) | No new finding; the deferred items closed | [`docs/audit/2026-10-28-audit.md`](docs/audit/2026-10-28-audit.md) |
| 2026-12-25 | v2.0.1 toolchain refresh (cyrius 6.7.18 → 6.7.24): advisories CYRIUS-2026-0051..0060 against agnostik's reach, silent 6.7.19–6.7.24 changes, re-vendored stdlib, syscall wrappers on every target | F-048 (MEDIUM): decoder tables and the genesis-hash `Str` were cached heap blocks that an allocation scope or `alloc_reset` could take back; fixed in 2.0.1 | [`docs/audit/2026-12-25-audit.md`](docs/audit/2026-12-25-audit.md) |

**Cadence**: an audit pass runs at every minor cut and on demand if a
CVE/0-day pattern surfaces in agnostik's input-handling paths or the cyrius
toolchain's parser/serde dependencies.

## Reporting a Vulnerability

Report security issues to the maintainer via GitHub private vulnerability reporting on the [agnostik repository](https://github.com/MacCracken/agnostik). Do not open public issues for security vulnerabilities.

Include:
- Description of the vulnerability
- Steps to reproduce
- Affected version(s)
- Impact assessment

You should receive a response within 48 hours.
