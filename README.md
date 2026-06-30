# loft features

The **feature & infrastructure catalogue** for the [loft](https://github.com/loft-lang/loft) language.
Each issue here is one catalogue entry, identified by its **issue number**.

- **`@F<n>` — a user-facing language feature.** Carries a user-value title and a runnable,
  cross-backend-tested example (the spec, the "how it works" demo, and the derived status source).
- **`@I<n>` — an infrastructure subsystem** (store, codegen, indexer, …). Carries a role title;
  not published to user docs.

The **kind** is set by an issue label (`kind:feature` / `kind:infra`) and the prefix (`@F`/`@I`)
follows it. The issue **number is the identity** — opaque and stable, so it never goes stale; the
**title** is the one mutable, canonical copy.

## How it's used

- The number is referenced **bare** in the loft source (`// @F12`) and in the docs
  (`<!-- @F12 -->`); the loft indexer (`scan.loft` / `idx features`) joins the declaration here with
  those references and links each entry to its doc + implementing code.
- A **source-coverage gate** requires every substantial region of loft's source to be attributed to
  an `@F`/`@I` entry, keeping the catalogue complete to within a small ratcheting budget.
- Per-feature **user docs are generated** from `@F` entries + their examples.

This is the third gh-numbered identity namespace, alongside
[`loft-lang/plans`](https://github.com/loft-lang/plans) (`@PLN###`, plans) and the loft repo's
`PROBLEMS.md` (`@P###`, problems) — this one is for **what loft provides** and **what it is built
from**.

Design & rationale: **[loft-lang/plans#92](https://github.com/loft-lang/plans/issues/92)** (`@PLN92`).
