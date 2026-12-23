# Security

Security is not optional in WYRM: TLS or mTLS on every connection except loopback, secrets never in the tree, and a signed permission token (`ptok`) that the responder checks on every write and action. The pages below hold the rules.

## Decisions

| ADR | Title | Status |
|---|---|---|
| 0006 | [ACL changes rebuild the router runtime](ADR-0006-acl-rebuilds-runtime) | accepted · 2026-10-20 |
| 0007 | [Peer brokers: QUIC + mTLS, read-only upstream](ADR-0007-peer-brokers) | accepted · 2026-10-20 |
| 0008 | [Flow engine trust and deploy proofs](ADR-0008-flow-deploy-proofs) | accepted · 2026-10-20 |
| 0009 | [User gateway: sessions, per-request ptok, trust boundary](ADR-0009-user-gateway-trust) | accepted · 2026-10-20 |
| 0013 | [Links as requesters (link grants)](ADR-0013-link-grants) | accepted · 2026-10-22 |
| 0015 | [Downstream brokers admitted by the upstream's CA](ADR-0015-peer-admission-by-upstream-ca) | accepted · 2026-10-23 |
| 0018 | [Requests from upstream sites](ADR-0018-requests-from-upstream) | accepted · 2026-10-24 |
| 0046 | [Link grants on the site's storage](ADR-0046-link-grants-on-storage) | accepted · 2026-11-13 |
| 0050 | [Biometric unlock with device keys, and finding a gateway on the local network](ADR-0050-device-unlock-and-gateway-discovery) | accepted · 2026-11-14 |
| 0060 | [Company sign-in: OpenID Connect and LDAP in the gateway](ADR-0060-company-sign-in-oidc-ldap) | proposed · 2026-12-05 |
| 0075 | [Flows of an upstream broker configure the brokers below it](ADR-0075-flows-configure-brokers-below) | accepted · 2026-12-20 |

## Read also

- [Specification 04](Spec-04-attachment#ptok-v1): the permission token and the order of its checks.
- [Links](Links#13-trust-and-security): who can install a link and what a package may do.
- [SECURITY.md](https://github.com/gencto/wyrm/blob/main/SECURITY.md): how to report a vulnerability.


---

*Generated from [`tool/site/build.py`](https://github.com/gencto/wyrm/blob/fad645e5d47282040bb92c521d261dfe9f8b459f/tool/site/build.py) at commit [`fad645e`](https://github.com/gencto/wyrm/commit/fad645e5d47282040bb92c521d261dfe9f8b459f). Do not edit this page in the wiki: change the source in the repository. The next sync replaces any edit made here.*
