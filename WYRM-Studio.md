# WYRM Studio

WYRM Studio is the app for the tree, the dataflows and the system of a site, written in Flutter. It works through the user gateway, as every other client of a person does. The decisions below say how it is built and what it needs from the broker; the guides of this section cover the AI assistants, which come in through the same gateway.

## Decisions

| ADR | Title | Status |
|---|---|---|
| 0037 | [WYRM Studio: the Flutter app as an AsyncRedux monorepo made with `frx`](ADR-0037-wyrm-studio-on-frx-template) | accepted · 2026-11-08 |
| 0019 | [Dataflow editor in the explorer](ADR-0019-dataflow-editor) | accepted · 2026-10-24 |
| 0038 | [Flow fields and live values](ADR-0038-flow-fields-and-live-values) | proposed · 2026-11-08 |
| 0042 | [Names people read: one rule for actions, parameters and nodes](ADR-0042-display-names) | accepted · 2026-11-11 |
| 0049 | [What the agent link and the gateway need for the Studio Assistant](ADR-0049-assistant-chat-gaps) | proposed · 2026-11-14 |
| 0050 | [Biometric unlock with device keys, and finding a gateway on the local network](ADR-0050-device-unlock-and-gateway-discovery) | accepted · 2026-11-14 |
| 0057 | [Published views: Studio serves the viewer at `/viewer/<id>`](ADR-0057-published-views-viewer) | accepted · 2026-12-13 |
| 0060 | [Company sign-in: OpenID Connect and LDAP in the gateway](ADR-0060-company-sign-in-oidc-ldap) | proposed · 2026-12-05 |
| 0062 | [Access-aware Studio: ask only for what the role reaches](ADR-0062-access-aware-studio) | proposed |
| 0078 | [Viewer servers the gateway knows](ADR-0078-viewer-servers-known-to-the-gateway) | proposed · 2026-12-22 |

## Read also

- [Overview](Overview#wyrm-studio): how to start Studio with the demo.
- [Broker reference](Broker-reference#gateway): the user gateway that Studio logs in to.


---

*Generated from [`tool/site/build.py`](https://github.com/gencto/wyrm/blob/201db1b8a988c905ac3f672dd1bfdf1e3627de9f/tool/site/build.py) at commit [`201db1b`](https://github.com/gencto/wyrm/commit/201db1b8a988c905ac3f672dd1bfdf1e3627de9f). Do not edit this page in the wiki: change the source in the repository. The next sync replaces any edit made here.*
