---
title: 'Prototype in a strict language, ship in Python stdlib'
description: 'What building two agent CLIs in Blood v0.0.19 and porting them to Python taught me about model checking, GraphQL batching, UTF-8 traps, and Python 3.11.'
pubDate: 'Dec 23 2026'
tags: [blood, python, sqlite, claude-code]
---

I wanted to try **Blood** (`v0.0.19`) — a self-hosting systems language with no `unsafe`, no GC, typed effects, linear types, and a built-in finite-state model checker — on something real instead of a toy benchmark. I built two local CLIs for running parallel coding agents: a git worktree lifecycle manager (`new`, `status`, `clean`) and a batched GitHub PR watcher + SQLite inbox (`watch`, `inbox`, `reply`). Then I benchmarked both against Python 3 stdlib on my actual workspace (26 repos, 186 worktrees, 36 open PRs) and ported the proven contract to zero-dependency Python so teammates could install it without a new compiler.

## Model checks are only as honest as their mutants

Blood's compiler and `pkg/verify` forced every invariant into the open before I wrote a line of Python. Adding the pure-Blood SQLite package (`bsqlite`) failed to compile until I declared explicit capability grants (`caps: [.Clock, .Fs, .Stdio]`), and unconsumed DB handles on early `?` returns were compile errors until guarded with `errdefer bsqlite.Database.close(move db)`.

More useful than the passing model checks were the **negative mutants**. For the worktree reaper I proved no interleaving of edits, commits, pushes, or active terminals can delete an unsafe worktree — then wrote a second model without the TOCTOU pre-delete re-check and asserted it returned `Violated`. Same for the PR watcher: proved `approved and green` never fires while a `[blocking]` thread is unresolved, then proved removing that gate produces a reachable counterexample. Without a failing mutant, a green model check just tells you your state space might be too small.

## Know whether the speedup is the language or the query shape

Measured on Apple M5 Max (macOS arm64), Blood `v0.0.19` vs Python `3.15.2`:

| Benchmark | Blood (`v0.0.19`) | Python 3 Stdlib | Speedup |
|---|---:|---:|---:|
| Cold CLI startup (`--help`, 15 runs) | **3.2 ms** (1.8 MB RSS) | 35.4 ms (22.1 MB RSS) | **10.9×** |
| Cached PR inbox (36 PRs in SQLite) | **4.7 ms** (5.9 MB RSS) | 22.4 ms (18.6 MB RSS) | **4.7×** |
| Multi-PR watch (5 real PRs, `--once`) | **2.89 s** (1 GraphQL call) | 12.77 s (20 REST calls) | **4.4×** |
| Worktree scan (26 repos, 186 worktrees) | **3.06 s** (`run_batch=16`) | 3.18 s (`threads=16`) / 8.06 s (seq) | **1.04× vs 16-thread** |

Three different lessons live in that table:

- **Native code wins startup and local reads.** 3–4 ms is fast enough for shell prompts and hooks. Bonus: Blood's pure-Blood SQLite WAL engine (`bsqlite`) wrote `~/.cache/pr-watch/factory.db`, and Python's `sqlite3` read the exact same file with zero conversion.
- **Architecture beats language.** The 4.4× PR watch speedup came from collapsing 4×N `gh` REST subprocesses into **one aliased GraphQL query** (20 PRs per request). That 20× subprocess cut carried straight into the Python port.
- **Subprocess walls ignore your language.** Scanning 186 worktrees forks 584 `git` processes. Parallelizing to 16 workers beat sequential by 2.6×, and Blood (3.06 s) and Python `ThreadPoolExecutor(16)` (3.18 s) effectively tied.

## Two bugs that only showed up on real data and old CI

Every Blood unit test passed with ASCII strings. The first run against my live GitHub inbox crashed immediately on a Spanish PR title (`ñandú`, `—`):

```text
blood trap: utf8_boundary in pr:pr.ascii_lower
```

Slicing `s[i..i+1]` landed mid-codepoint. Folding ASCII on raw byte buffers (`0x41..=0x5A`, which never appear as UTF-8 continuation bytes) and truncating with `floor_char_boundary` fixed it.

Then the Python port passed locally on 3.15, Ubuntu `3.x`, and Windows `3.x` — and blew up on **Python 3.11** when the test dynamically loaded an extensionless CLI script (`wt`):

```text
File ".../lib/python3.11/dataclasses.py", line 712, in _is_type
    ns = sys.modules.get(cls.__module__).__dict__
AttributeError: 'NoneType' object has no attribute '__dict__'
```

On Python 3.11 (fixed in 3.12+), `@dataclass` with `from __future__ import annotations` looks up `sys.modules[cls.__module__]` while the class body runs. Register the module before `exec_module`:

```python
mod = importlib.util.module_from_spec(spec)
sys.modules[spec.name] = mod  # required on Python 3.11
spec.loader.exec_module(mod)
```

**Prototype in the strictest tool that makes invalid states loud; distribute in the most boring runtime your team already has.** And move rules that must never break (`gh pr merge`, force-pushing `main`) out of `CLAUDE.md` and into fail-open hooks.
