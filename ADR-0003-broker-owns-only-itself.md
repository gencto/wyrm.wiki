# ADR 0003 — The broker owns only itself

**Status:** accepted · 2026-10-20

## Decision
`wyrmd` persists and restores only control-plane state (connector registry, ACL, PKI, profiles, flow definitions, users) via WAL + postcard snapshot. The node tree is owned by connectors, which re-declare it on every (re)connect; last values are owned by storage and refilled by live owners. What is not re-declared does not exist.

## Why
Instant restart without a zero-copy index; no second source of truth; the same liveliness signal that requesters see defines "connected".


---

*Generated from [`docs/adr/0003-broker-owns-only-itself.md`](https://github.com/gencto/wyrm/blob/674c6d9a8fd89cbc5c95919ad3fb336d6f770129/docs/adr/0003-broker-owns-only-itself.md) at commit [`674c6d9`](https://github.com/gencto/wyrm/commit/674c6d9a8fd89cbc5c95919ad3fb336d6f770129). Do not edit this page in the wiki: change the source in the repository. The next sync replaces any edit made here.*
