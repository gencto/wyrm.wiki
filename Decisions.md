# Architecture decisions

One file per decision, in the order they were made. The status says whether a decision is proposed or accepted, and when.

| ADR | Title | Status |
|---|---|---|
| 0001 | [Zenoh as transport, WYRM as semantics](ADR-0001-zenoh-as-transport) | accepted · 2026-10-19 |
| 0002 | [One wire codec: canonical CBOR via minicbor](ADR-0002-codec-minicbor-canonical) | accepted · 2026-10-20 |
| 0003 | [The broker owns only itself](ADR-0003-broker-owns-only-itself) | accepted · 2026-10-20 |
| 0004 | [Driver framework inside wyrm-link-sdk](ADR-0004-driver-framework) | accepted · 2026-10-20 |
| 0005 | [AI surface: MCP over the tree, agent as a connector](ADR-0005-ai-surface) | accepted · 2026-10-20 |
| 0006 | [ACL changes rebuild the router runtime](ADR-0006-acl-rebuilds-runtime) | accepted · 2026-10-20 |
| 0007 | [Peer brokers: QUIC + mTLS, read-only upstream](ADR-0007-peer-brokers) | accepted · 2026-10-20 |
| 0008 | [Flow engine trust and deploy proofs](ADR-0008-flow-deploy-proofs) | accepted · 2026-10-20 |
| 0009 | [User gateway: sessions, per-request ptok, trust boundary](ADR-0009-user-gateway-trust) | accepted · 2026-10-20 |
| 0010 | [WASM host for flow nodes (and later drivers)](ADR-0010-wasm-host) | accepted · 2026-10-20 |
| 0011 | [Installing links at runtime (packages, process and WASM)](ADR-0011-runtime-link-install) | accepted · 2026-10-22 |
| 0012 | [Network for WASM links (`wyrm:link/tcp`)](ADR-0012-wasm-link-network) | accepted · 2026-10-22 |
| 0013 | [Links as requesters (link grants)](ADR-0013-link-grants) | accepted · 2026-10-22 |
| 0014 | [Embedded historian (`sys/history`)](ADR-0014-embedded-historian) | accepted · 2026-10-22 |
| 0015 | [Downstream brokers admitted by the upstream's CA](ADR-0015-peer-admission-by-upstream-ca) | accepted · 2026-10-23 |
| 0016 | [Broker-held meta overlays; `attr.history`](ADR-0016-broker-meta-overlays-history) | accepted · 2026-10-23 |
| 0017 | [Broker storage: `wy/<site>/storage`](ADR-0017-broker-storage) | accepted · 2026-10-24 |
| 0018 | [Requests from upstream sites](ADR-0018-requests-from-upstream) | accepted · 2026-10-24 |
| 0019 | [Dataflow editor in the explorer](ADR-0019-dataflow-editor) | accepted · 2026-10-24 |
| 0020 | [History of a downstream site's point, as seen through this site](ADR-0020-history-of-downstream-points) | accepted · 2026-10-28 |
| 0021 | [Link packaging from Cargo, one package format, per-host assets in the repository](ADR-0021-link-packaging-and-repository) | accepted · 2026-10-28 |
| 0022 | [Scheduler link: broker-side schedules that drive equipment](ADR-0022-scheduler-link) | accepted · 2026-10-29 |
| 0023 | [Portable links: one link API for embedded, process and WASM (WASM world v2)](ADR-0023-portable-links-and-wasm-world-v2) | accepted · 2026-10-28 |
| 0024 | [Server kinds in the driver framework (Modbus slave)](ADR-0024-driver-server-kinds) | accepted · 2026-10-30 |
| 0025 | [DQL link: standing queries over the tree, as a portable link](ADR-0025-dql-link) | accepted · 2026-10-30 |
| 0026 | [History sync to external databases](ADR-0026-history-sync-to-external-databases) | accepted · 2026-10-31 |
| 0027 | [File store links (S3, Google Drive, WebDAV, local directories) on the raw layer](ADR-0027-file-store-links) | accepted · 2026-10-31 |
| 0028 | [File transfers in parts (file store links)](ADR-0028-file-transfers-in-parts) | accepted · 2026-10-31 |
| 0029 | [Decisions delegated by the owner](ADR-0029-delegated-decisions) | accepted · 2026-10-31 |
| 0030 | [World `wyrm:app@0.3.0`: TLS and a random source for WASM apps](ADR-0030-wyrm-app-world-0-3-0) | accepted · 2026-11-01 |
| 0032 | [Logic blocks in the flow engine](ADR-0032-logic-blocks) | accepted · 2026-11-01 |
| 0033 | [`wyrm-agent`: a command line for operators and AI assistants](ADR-0033-agent-command-line) | accepted · 2026-11-01 |
| 0034 | [Alarm link: broker-side alarms, records that survive, export through the history sync links](ADR-0034-alarm-link) | accepted · 2026-11-04 |
| 0035 | [Platform upstreams: live data to MQTT/UNS, Sparkplug B, ThingsBoard, Azure IoT Hub and AWS IoT Core](ADR-0035-platform-upstreams) | proposed · 2026-11-04 |
| 0036 | [Broker fault tolerance: supervised restart, endpoint lists with liveliness arbitration, warm standby by WAL replication](ADR-0036-broker-standby) | accepted · 2026-11-05 |
| 0037 | [WYRM Studio: the Flutter app as an AsyncRedux monorepo made with `frx`](ADR-0037-wyrm-studio-on-frx-template) | accepted · 2026-11-08 |
| 0038 | [Flow fields and live values](ADR-0038-flow-fields-and-live-values) | proposed · 2026-11-08 |
| 0039 | [Messenger links: Telegram and Slack, templates as nodes, chat users by pairing](ADR-0039-messenger-links) | proposed · 2026-11-07 |
| 0040 | [Flow behaviours: keys from a port, the action block, custom blocks](ADR-0040-flow-behaviours) | proposed · 2026-11-09 |
| 0041 | [Claude connector: MCP through the user gateway](ADR-0041-claude-connector) | accepted · 2026-11-10 |
| 0042 | [Names people read: one rule for actions, parameters and nodes](ADR-0042-display-names) | accepted · 2026-11-11 |
| 0043 | [The official links manifest: one checked-in list, one published index](ADR-0043-official-links-manifest) | accepted · 2026-11-11 |
| 0044 | [Flow blocks, third set: computation on the server](ADR-0044-flow-blocks-third-set) | accepted · 2026-11-11 |
| 0045 | [Flow metrics in `~val`](ADR-0045-flow-metrics) | accepted · 2026-11-12 |
| 0046 | [Link grants on the site's storage](ADR-0046-link-grants-on-storage) | accepted · 2026-11-13 |
| 0047 | [Checking an action without running it (`~act/<a>?check`)](ADR-0047-action-check) | accepted · 2026-11-13 |
| 0048 | [Updates, restore points and backups from Studio](ADR-0048-updates-restore-points-backups) | proposed · 2026-11-13 |
| 0049 | [What the agent link and the gateway need for the Studio Assistant](ADR-0049-assistant-chat-gaps) | proposed · 2026-11-14 |
| 0050 | [Biometric unlock with device keys, and finding a gateway on the local network](ADR-0050-device-unlock-and-gateway-discovery) | accepted · 2026-11-14 |
| 0051 | [Broker images for boards, and a web image builder](ADR-0051-broker-images-and-image-builder) | proposed · 2026-11-25 |
| 0052 | [Node tags: `attr.tag`, tags held by the broker, tags in `view=list`](ADR-0052-node-tags) | proposed · 2026-11-11 |
| 0053 | [History store in column blocks](ADR-0053-history-column-blocks) | accepted · 2026-11-29 |
| 0054 | [The owners of values answer their reads; the `~val` storage keeps raw puts only](ADR-0054-owners-answer-their-values) | accepted · 2026-12-03 |
| 0055 | [Linux builds link glibc in statically; musl only for ARMv6](ADR-0055-static-glibc-builds) | accepted · 2026-12-03 |
| 0056 | [The data direction of a link; `sys/upstream` shows every way data leaves the site](ADR-0056-link-data-direction-and-sys-upstream) | accepted · 2026-12-04 |
| 0057 | [Published views: Studio serves the viewer at `/viewer/<id>`](ADR-0057-published-views-viewer) | accepted · 2026-12-13 |
| 0058 | [HTML pages in a view project, written by Claude, fed by the view's paths](ADR-0058-html-pages-from-claude) | accepted · 2026-12-23 |
| 0059 | [Metering and SCADA links: DNP3, DLMS/COSEM, M-Bus; devices that dial in; register books](ADR-0059-meter-and-scada-links-dial-in-and-register-books) | proposed · 2026-12-05 |
| 0060 | [Company sign-in: OpenID Connect and LDAP in the gateway](ADR-0060-company-sign-in-oidc-ldap) | proposed · 2026-12-05 |
| 0061 | [Identity attributes from company sign-in](ADR-0061-identity-attributes) | proposed · 2026-12-08 |
| 0062 | [Access-aware Studio: ask only for what the role reaches](ADR-0062-access-aware-studio) | proposed |
| 0063 | [CAN link: SocketCAN with CAN FD, frames and DBC signals](ADR-0063-can-link) | proposed · 2026-12-15 |
| 0064 | [IEC 60870-5-104 link](ADR-0064-iec104-link) | proposed · 2026-12-16 |
| 0065 | [SunSpec on the Modbus link](ADR-0065-sunspec-on-modbus) | proposed · 2026-12-16 |
| 0066 | [OPC UA server of the tree, and subscriptions in the OPC UA client](ADR-0066-opcua-server-and-subscriptions) | proposed · 2026-12-16 |
| 0067 | [EtherNet/IP link: CIP explicit messaging, Logix tags](ADR-0067-ethernet-ip-link) | proposed · 2026-12-16 |
| 0068 | [LoRaWAN link through the network server's MQTT integration](ADR-0068-lorawan-link) | proposed · 2026-12-16 |
| 0069 | [Email, webhooks and Microsoft Teams on the messenger core](ADR-0069-email-webhook-teams-messengers) | proposed · 2026-12-16 |
| 0070 | [Home Assistant MQTT discovery in the uplink, with opt-in commands](ADR-0070-home-assistant-discovery) | proposed · 2026-12-16 |
| 0071 | [Wireless M-Bus: a receiver link for EN 13757-4 meters](ADR-0071-wireless-m-bus) | proposed · 2026-12-16 |
| 0072 | [CANopen in the CAN link](ADR-0072-canopen-in-the-can-link) | proposed · 2026-12-16 |
| 0073 | [What a broker build carries](ADR-0073-what-a-broker-build-carries) | proposed · 2026-12-19 |
| 0074 | [The uplink is one link per platform](ADR-0074-uplink-one-link-per-platform) | proposed · 2026-12-19 |
| 0075 | [Flows of an upstream broker configure the brokers below it](ADR-0075-flows-configure-brokers-below) | accepted · 2026-12-20 |
| 0076 | [Progress steps in a dataflow, shown as a pipeline in Studio](ADR-0076-flow-progress-steps) | accepted · 2026-12-20 |
| 0077 | [Table editors as trigger blocks, one firing rule, conditions, join and append](ADR-0077-table-editors-trigger-ports-conditions) | proposed · 2026-12-20 |
| 0078 | [Viewer servers the gateway knows](ADR-0078-viewer-servers-known-to-the-gateway) | proposed · 2026-12-22 |
| 0079 | [Studio's own MCP server: Claude works on views and on Studio itself](ADR-0079-studio-mcp-server) | accepted · 2026-12-23 |
| 0080 | [The gateway behind a tunnel](ADR-0080-gateway-behind-a-tunnel) | proposed · 2026-12-25 |


---

*Generated from [`docs/adr/`](https://github.com/gencto/wyrm/tree/3f28c6f488daa13f43a1de4524ec87b4f4e62d4a/docs/adr) at commit [`3f28c6f`](https://github.com/gencto/wyrm/commit/3f28c6f488daa13f43a1de4524ec87b4f4e62d4a). Do not edit this page in the wiki: change the source in the repository. The next sync replaces any edit made here.*
