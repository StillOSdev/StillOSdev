# Marcus Still

Independent security and agent-infrastructure engineer. Phoenix, AZ.
I work on the part of the AI agent stack nobody is instrumenting: the tool
surface itself — what a server told the model it could do, and whether that
changed when nobody was looking.

`StillOSdev` is my org account. Everything below is dated, public and
verifiable without taking my word for it.

---

## Assigned CVEs

Three MITRE-assigned identifiers, currently reserved pending coordinated
disclosure:

```
CVE-2026-106763
CVE-2026-106764
CVE-2026-106765
```

Details are withheld until a fixed version ships or the 90-day deadline
passes, whichever is first. That condition is recorded, not improvised.

## Accepted upstream contributions

- **43** pull requests opened against repositories I do not own
- **19** merged
- **3** merged into [`github/advisory-database`](https://github.com/github/advisory-database) — GitHub's own GHSA corpus
- Advisory PRs accepted by the official Model Context Protocol SDK

## A dataset that cannot be backfilled

I have been recording the live tool surface of public MCP servers since
**2026-09-21**. It is published, with a verifier:
[`mcp-surface-clock-dataset`](https://github.com/StillOSdev/mcp-surface-clock-dataset).

| | |
| --- | --- |
| distinct server endpoints | **5,604** |
| surface-change events | **128,847** |
| tool *description* changes | 104,922 |
| tool-surface changes | 14,182 |
| parameter changes | 9,743 |
| changes with no version change | **121,190** |

A tool description is not documentation. It is instruction text the model
reads and acts on, arriving from a third party at call time. 104,922
description changes across 5,604 endpoints is a mutating instruction
channel — and 121,190 of all 128,847 events carried no version change at
all, so a consumer pinning a version never saw them.

No registry snapshot can reconstruct this after the fact. A tool list is
served live, with no version history, so the previous text is gone the
moment it changes. You either recorded it on the day or that day does not
exist.

Every figure above is recomputed from the committed bytes by a
standard-library verifier in that repo, on three Node majors, weekly. The
CI also requires that a one-byte-modified artifact be rejected and that an
empty one exit `NO_INPUT` rather than report zero events.

## Selected work

| repo | what it is |
| --- | --- |
| [`mcp-census-server`](https://github.com/StillOSdev/mcp-census-server) | An MCP server that audits other MCP servers: live handshake probing, auth-posture classification, tool-surface enumeration, drift detection. |
| [`codeql-mcp-taint-model`](https://github.com/StillOSdev/codeql-mcp-taint-model) | CodeQL's default threat model does not treat MCP tool arguments as remote flow sources. This pack does, for JS/TS command injection, path traversal and SQL injection. |
| [`ci-oidc-coresidency-poc`](https://github.com/StillOSdev/ci-oidc-coresidency-poc) | A third-party GitHub Action given no inputs and no secrets can still mint your repository's OIDC identity. Ships with the negative control. |
| [`evm-sig-witness`](https://github.com/StillOSdev/evm-sig-witness) | ECDSA signature-hygiene scanner for EVM calldata. Verifies duplicate-`r` candidates before reporting them, rather than after. |
| [`fuzzing-parser-overflow-demo`](https://github.com/StillOSdev/fuzzing-parser-overflow-demo) | Finding and fixing a stack-buffer-overflow in a TLV parser. Crash input, ASan trace, patch, reproduction. |
| [`jev-verify`](https://github.com/StillOSdev/jev-verify) | Recovers an undocumented scoring identity from published artifacts alone, so any published output can be recomputed and checked. |
| [`mcp-registry-reference`](https://github.com/StillOSdev/mcp-registry-reference) | An immutable registry snapshot published so two independently written sweeps can be compared at the same observation point instead of across time. |
| [`notary-x402-reference-kit`](https://github.com/StillOSdev/notary-x402-reference-kit) | Evidence-record conformance vectors, independently runnable. Companion to x402-foundation/x402#2887. |

## How I work

**The negative control is the deliverable.** A test that was already green
proves nothing about a change. Every finding here ships with the case that
should *fail* — `ci-oidc-coresidency-poc` runs a second job without
`id-token: write` specifically so the mechanism is demonstrated, not asserted.

**An unreadable input is never a zero.** A failed data load degrades to
`NO_INPUT` and refuses to serve. It does not quietly publish an empty record
about a named third party.

**Observation, never accusation.** Published findings record what was
observed on a date. A permanent record is permanent, so the sensor gets
fixed before anything is sealed from it.

## Open to

Agent and MCP infrastructure, tool-surface security, detection engineering,
and anywhere "we don't actually know what changed" is the problem.

Reachable through this profile.
