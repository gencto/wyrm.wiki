# ADR 0003 — The broker owns only itself

**Status:** accepted · 2026-10-20

## Decision
`wyrmd` persists and restores only control-plane state (connector registry, ACL, PKI, profiles, flow definitions, users) via WAL + postcard snapshot. The node tree is owned by connectors, which re-declare it on every (re)connect; last values are owned by storage and refilled by live owners. What is not re-declared does not exist.

## Why
Instant restart without a zero-copy index; no second source of truth; the same liveliness signal that requesters see defines "connected".


---

*Generated from [`docs/adr/0003-broker-owns-only-itself.md`](https://github.com/gencto/wyrm/blob/d2eaeb5046d86392589ac2b55587874dd3e8baff/docs/adr/0003-broker-owns-only-itself.md) at commit [`d2eaeb5`](https://github.com/gencto/wyrm/commit/d2eaeb5046d86392589ac2b55587874dd3e8baff). Do not edit this page in the wiki: change the source in the repository. The next sync replaces any edit made here.*
