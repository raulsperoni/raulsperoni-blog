---
title: 'I built two tools in a new language, now I want to learn it'
description: 'I tried Blood on two CLIs I actually needed. They work, parts of them are verified, and now I have to sit down and study them.'
pubDate: 'Dec 23 2026'
tags: [blood, python, claude-code]
---

I never got the chance to try Rust. Then the OpenCode team released [Blood](https://blood-lang.org), a systems language with a model checker built in, and it seemed more approachable.

So I built two small CLIs I needed for running coding agents in parallel, with an agent writing the code. One manages git worktrees, the other watches my GitHub PRs.

The compiler is strict. Adding SQLite didn't compile until the program declared it could touch the clock, the filesystem and stdio. Returning early without closing the database is a compile error too.

The model checker goes further. It checked that no mix of edits, commits and pushes could make my tool delete a worktree with unsaved work. Then we removed the safety check on purpose, to see if it would notice. It did.

None of that stopped it from crashing on the first PR title in Spanish:

```text
blood trap: utf8_boundary in pr:pr.ascii_lower
```

It was slicing strings byte by byte, and all the tests were ASCII.

In the end I ported both to plain Python, so teammates could install them without a new compiler.

The annoying part is that now I want to sit down and study these hardened, verified tools, to see how they are written and how they work. AFTER I made them. Crazy world we are living in.
