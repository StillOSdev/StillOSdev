## Marcus Still

**Security and public-records data engineer. Phoenix, AZ.**
Open to work. `info@stillosdigitalholdings.com`

I record the things that erase themselves, and I join the federal
datasets that are each published on purpose and never read against each
other. Every figure on every repo here is recomputed from committed
bytes by a verifier that exits non-zero if the README is wrong.

---

**Federal public records - four joins nobody else publishes**

- **[federal-exclusion-awards](https://github.com/StillOSdev/federal-exclusion-awards)** - 15 firms the government had actively excluded from federal contracting kept $409,138 of new orders, and 15 more took $11,488,601 added to contracts they already held. DLA debarred Jaynoon Logistics and ordered from it the next day, then reversed 16 of the 19 orders in one afternoon 92 days later. SAM.gov x FPDS-NG, identifier-exact, 132,859 contract actions.
- **[interstate-after-out-of-service](https://github.com/StillOSdev/interstate-after-out-of-service)** - 533 motor carriers under a live federal out-of-service order were recorded by federal inspectors operating interstate anyway. 86 of them hold active for-hire authority with no insurance filing in either FMCSA file, ever.
- **[failing-assisted-housing](https://github.com/StillOSdev/failing-assisted-housing)** - 30,085 children live in 779 federally assisted properties HUD's own inspection scored as failing, with the subsidy still flowing to all 779.
- **[federal-exposure-record](https://github.com/StillOSdev/federal-exposure-record)** - all three behind one search box: type a UEI, a USDOT number or a HUD property id. Plus a daily hash-chained roster clock, because the agencies publish current state and not history, so a row leaving a federal list otherwise leaves no trace.

Each ships a `CONTROLS.md` naming the versions that were **wrong**,
because the controls are the work. A read ceiling of 300 contract
actions per firm censored the largest holders specifically - a firm
pages out *because* it has a lot of federal business - and raising it
doubled the headline. That is in the repo, not hidden.

---

**Agent and MCP infrastructure - eight to look at first**

- **[kev-ledger](https://github.com/StillOSdev/kev-ledger)** - every change CISA makes to its Known Exploited Vulnerabilities list, signed and hourly. 115 silent ransomware-flag flips since 2025; median 360 days after listing.
- **[ics-ledger](https://github.com/StillOSdev/ics-ledger)** - every CISA industrial control system advisory and every revision since 2025, signed and hourly: what changed, when, and which carry actively exploited bugs (energy, water).
- **[outage-record](https://github.com/StillOSdev/outage-record)** - what US utility outage maps publish, every 5 minutes (20 tracked, 19 reading). Signed, hash-chained, un-backfillable.
- **[mcp-surface-clock-dataset](https://github.com/StillOSdev/mcp-surface-clock-dataset)** - 5,604 live MCP endpoints recorded since 2026-09-21. 128,847 surface changes.
- **[mcp-census-server](https://github.com/StillOSdev/mcp-census-server)** - an MCP server that audits other MCP servers.
- **[mcp-security-audit](https://github.com/StillOSdev/mcp-security-audit)** - the same audit as a GitHub Action, live on the Marketplace.
- **[codeql-mcp-taint-model](https://github.com/StillOSdev/codeql-mcp-taint-model)** - CodeQL does not treat MCP tool arguments as remote flow sources. This pack does.
- **[ci-oidc-coresidency-poc](https://github.com/StillOSdev/ci-oidc-coresidency-poc)** - a third-party Action with no inputs and no secrets can still mint your repo's OIDC identity. Ships with the negative control.

---

### I record the things that erase themselves.

Most of what software publishes is live-only. A power outage map. The
list of tools an AI server tells a model it can call. A vendor's status
page. You read it, it changes, and the previous version is gone — not
archived somewhere inconvenient, *gone*.

So when someone later asks what it actually said last Tuesday — a
litigator, an insurer, a security team doing an incident review — the
honest answer is that nobody knows.

I keep it. I sign it. And I publish the thing that checks my work, so
you never have to take my word for any of it.

---

### Why the first two matter

| | |
|---|---|
| surface-change events | 128,847 |
| tool description changes | 104,922 |
| changes with **no** version change | 121,190 |

A tool description is not documentation. It is instruction text the
model reads and acts on, arriving from a third party at call time. 94%
of those changes shipped with no version bump, so a consumer pinning a
version never saw a single one of them.

No registry snapshot can reconstruct this after the fact. A tool list is
served live with no version history. You either recorded it that day, or
that day does not exist.

---

### How I work

**The negative control is the deliverable.** A test that was already
green proves nothing about a change. Every finding here ships with the
case that is supposed to fail —
[ci-oidc-coresidency-poc](https://github.com/StillOSdev/ci-oidc-coresidency-poc)
runs a second job *without* `id-token: write` specifically so the
mechanism is demonstrated rather than asserted.

**An unreadable input is never a zero.** A failed data load degrades to
`NO_INPUT` and refuses to serve. It does not quietly publish an empty
record about a named third party.

**Observation, never accusation.** Published findings record what was
observed on a date. A permanent record is permanent, so the sensor gets
fixed before anything is sealed from it.

Every figure on this page is recomputed from committed bytes by a
standard-library verifier, on three Node majors, weekly. CI also
requires that a one-byte-modified artifact be *rejected*, and that an
empty one exit `NO_INPUT` rather than report zero.

---

### Receipts

**Three MITRE-assigned CVEs** — `CVE-2026-106763`, `CVE-2026-106764`,
`CVE-2026-106765`. Reserved pending coordinated disclosure; details
withheld until a fix ships or the 90-day deadline passes, whichever
comes first. That condition was recorded in advance, not improvised.

**43 pull requests** opened against repositories I do not own, **19
merged**, across 10 organizations — including **3 merged into
[github/advisory-database](https://github.com/github/advisory-database)**,
GitHub's own GHSA corpus, and advisory PRs accepted by the official
Model Context Protocol SDK.

---

### Other work

| repo | what it is |
|---|---|
| [mcp-census-server](https://github.com/StillOSdev/mcp-census-server) | An MCP server that audits other MCP servers — live handshake probing, auth-posture classification, tool-surface enumeration, drift detection. |
| [mcp-security-audit](https://github.com/StillOSdev/mcp-security-audit) | GitHub Action. Audits an MCP server's exposed surface in CI. On the Marketplace. |
| [codeql-mcp-taint-model](https://github.com/StillOSdev/codeql-mcp-taint-model) | CodeQL's default threat model does not treat MCP tool arguments as remote flow sources. This pack does — JS/TS command injection, path traversal, SQL injection. |
| [evm-sig-witness](https://github.com/StillOSdev/evm-sig-witness) | ECDSA signature-hygiene scanner for EVM calldata. Verifies duplicate-`r` candidates *before* reporting them, not after. |
| [fuzzing-parser-overflow-demo](https://github.com/StillOSdev/fuzzing-parser-overflow-demo) | Finding and fixing a stack-buffer-overflow in a TLV parser. Crash input, ASan trace, patch, reproduction. |
| [jev-verify](https://github.com/StillOSdev/jev-verify) | Recovers an undocumented scoring identity from published artifacts alone, so any published output can be recomputed and checked. |

---

### What I want next

Two kinds of work, same method.

**Agent and MCP infrastructure** — tool-surface security, detection
engineering, anywhere **"we don't actually know what changed"** is the
problem you keep hitting.

**Public-records investigation and data engineering** — for newsrooms,
plaintiff-side firms, regulators and compliance teams. If the answer
lives in two federal files that nobody reads against each other, that
is the job.

If that is your problem, open an issue on any repo here or email
**info@stillosdigitalholdings.com**. I answer.
