> **Moved.** This guard is now `clamp` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# clamp

**Regex validation anchored with `re.fullmatch` — half-anchored bypasses proven blocked both ways in CI.**

A validation regex is only as good as its anchoring. `re.match(pat, s)` matches a
**prefix**, so a pattern meant to allow `internal.example.com` also allows
`internal.example.com.evil.com`. Even `^pat$` is unsafe: in Python `$` matches
*before a trailing newline*, so `internal.example.com\n…` slips through
(CWE-625, incomplete anchoring). `clamp` shows both bypasses against the real
`re` engine, then shows `re.fullmatch` closing them — on every push.

```
pattern = r"internal\.example\.com"

is_valid_prefix_unsafe("internal.example.com.evil.com")  ─► True  (re.match prefix)   → BYPASS (the risk)
is_valid_dollar_unsafe("internal.example.com\n")          ─► True  (^…$ + newline)     → BYPASS (the risk)
is_valid_safe(          "internal.example.com.evil.com")  ─► False (fullmatch)          → BLOCKED
is_valid_safe(          "internal.example.com\n")          ─► False (fullmatch)          → BLOCKED
is_valid_safe(          "internal.example.com")            ─► True                       → OK
```

## How it works

[`clamp.py`](clamp.py):

- **`is_valid_safe(value, pattern)`** — `re.fullmatch` requires the pattern to
  consume the **entire** string: no leftover suffix, no trailing/leading newline.
- **`is_valid_prefix_unsafe`** — `re.match` (start only), the prefix bypass.
- **`is_valid_dollar_unsafe`** — `^pat$` with `re.match`, the trailing-newline
  bypass.

## Run it

Requires Docker.

```bash
bash tests/run_anchor.sh
```

Expected tail:

```
 clamp regex anchoring: 8 passed, 0 failed
```

## Layout

```
clamp.py            is_valid_safe (re.fullmatch) + prefix/dollar _unsafe (the demos)
tests/test_clamp.py the two-way proof (prefix + ^...$ bypasses accepted, then rejected; legit value accepted)
tests/run_anchor.sh runs it in a pinned Python image against real re
.github/workflows/  CI: the anchoring proof + shellcheck
```

## Limits (what this does and does not prove)

- **`fullmatch`, or anchor with `\A…\Z`.** If you must use `search`/`match`,
  anchor explicitly with `\A` (start of string) and `\Z` (end of string) — not
  `^`/`$`, which are line anchors under `re.MULTILINE` and newline-permissive at
  the end. `fullmatch` is the simplest correct choice.
- **Allowlist by structure, not just by regex.** For hosts, URLs and emails,
  parse with the right library (`urllib`, an email parser) and compare components
  rather than leaning on one clever pattern (see the companion `berth`
  redirect_uri and `anchor` host-header repos).
- **Watch for catastrophic backtracking.** A greedy pattern can be a ReDoS even
  when correctly anchored; keep patterns linear or use a safe engine (see the
  companion `backstop` ReDoS repo).
- **`*_unsafe` helpers are a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
