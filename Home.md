# WYRM documentation

WYRM is an industrial IoT broker. Devices, services and logic live in one tree of
nodes. Every client reads it the same way: `list` a node's children, `subscribe`
to values, `set` a value, `invoke` an action. Under the tree runs
[Eclipse Zenoh](https://zenoh.io) 1.x as the transport. WYRM adds the semantics
on top: key-space conventions, canonical CBOR, tokens and static plugins.
Zenoh itself is not patched or forked.

> **Status: before 1.0 (version 0.3.0).** The protocol (`spec/` 0.2.44) and the
> broker are tested on every commit (unit, fixture and end-to-end tests). Every
> protocol link is tested against its own simulator. No link has been checked
> against a real device yet ([ADR 0029](ADR-0029-delegated-decisions),
> decision 5). Expect changes.

This wiki holds the documentation of [https://wyrm.gencto.uk/docs/](https://wyrm.gencto.uk/docs/), built from the same files of the repository after every change on `main`.

## Sections

| | Section | Pages |
|---|---|---|
| 01 | [Overview](Overview) | [Overview](Overview) · [Documentation map](Documentation-map) |
| 02 | [Architecture](Broker-reference) | [Broker reference](Broker-reference) · [Data storage and history](Data-storage-and-history) · [Scheduler](Scheduler) · [Alarms](Alarms) · [DQL — queries over the tree](DQL) · [DLMS/COSEM link](DLMS-COSEM-link) · [DNP3 link](DNP3-link) · [IEC 60870-5-104 link](IEC-60870-5-104-link) · [M-Bus link](M-Bus-link) · [MikroTik link](MikroTik-link) · [Wireless M-Bus link](Wireless-M-Bus-link) |
| 03 | [Links](Links) | [Links: install, run and package them](Links) · [Modbus](Modbus) · [BACnet link](BACnet-link) · [KNX link](KNX-link) · [CAN link](CAN-link) · [OPC UA link](OPC-UA-link) · [S7 link (`s7`)](S7-link) · [EtherNet/IP link (`enip`)](EtherNet-IP-link) · [LoRaWAN link](LoRaWAN-link) · [SNMP link](SNMP-link) · [HTTP link](HTTP-link) · [Prometheus link](Prometheus-link) · [File store links: S3, Google Drive, WebDAV, local directories](File-store-links) · [Platform links: live values to the platforms](Platform-links) · [Messenger links: bots, recipients, templates](Messenger-links) · [Telegram link](Telegram-link) · [Slack link](Slack-link) · [Email link](Email-link) · [Webhook link](Webhook-link) · [Microsoft Teams link](Microsoft-Teams-link) |
| 04 | [Dataflow](Logic-blocks-in-dataflows) | [Logic blocks in dataflows](Logic-blocks-in-dataflows) |
| 05 | [Studio and assistants](WYRM-Studio) | [WYRM Studio](WYRM-Studio) · [Claude connector — WYRM in Claude Desktop (ADR 0041)](Claude-connector) · [wyrm-mcp — the WYRM tree as MCP tools (ADR 0005)](wyrm-mcp) · [AI agent link (`links/agent`)](AI-agent-link) |
| 06 | [Security](Security) | [Security](Security) |
| 07 | [Operations](Operations) | [Operations: run, restart, back up and restore a broker](Operations) · [Backups (ADR 0048 §3)](Backups) |
| 08 | [Specification](Specification) | [Specification overview](Specification) · [01 — Key-space](Spec-01-keyspace) · [02 — `~meta`](Spec-02-meta) · [03 — `~val`](Spec-03-val) · [04 — Attachment](Spec-04-attachment) · [05 — Методи](Spec-05-methods) · [06 — `dataflows/<id>/~def`](Spec-06-flow-def) · [Changelog](Spec-changelog) |
| 09 | [Decisions](Decisions) | [All decisions](Decisions) · 75 decisions |

## Official links

Links connect devices and services to the broker. This table comes from [`links/official.json`](https://github.com/gencto/wyrm/blob/main/links/official.json).

| Link | Category | Summary | Forms |
|---|---|---|---|
| [Modbus](Modbus) | Equipment | Modbus TCP, RTU over TCP and serial RTU devices, as a master or as a slave | builtin, process |
| [OPC UA client and server](OPC-UA-link) | Equipment | Nodes of OPC UA servers as points (reads or subscriptions, typed writes, browse), and an OPC UA server for SCADA of its points or mirrored subtrees | builtin, process |
| [BACnet/IP](BACnet-link) | Equipment | BACnet/IP devices: Who-Is discovery, batched reads, writes with priorities, BBMD | builtin, process |
| [KNX](KNX-link) | Equipment | KNX installations over KNXnet/IP: tunnelling and routing, group addresses with datapoint types, ETS import | builtin, process |
| [DNP3](DNP3-link) | Equipment | DNP3 (IEEE 1815) master and outstation: TCP, serial, dial-in, TLS, SAv5, event times, unsolicited, CROB and analog commands, counter freezes, register book; serves the tree to SCADA | builtin, process |
| [IEC 60870-5-104](IEC-60870-5-104-link) | Equipment | IEC 60870-5-104 and IEC 60870-5-101 stations (interrogation, spontaneous data, commands, register book) and WYRM as an IEC 104 controlled station, with IEC 62351-3 TLS and redundancy | builtin, process |
| [DLMS/COSEM](DLMS-COSEM-link) | Equipment | DLMS/COSEM (IEC 62056) electricity, gas, water and heat meters: TCP wrapper or HDLC, RS-485 and optical probe, meters that dial in, register books | builtin, process |
| [M-Bus](M-Bus-link) | Equipment | Wired M-Bus meters (EN 13757) on a serial line or a TCP gateway: primary and secondary addressing, scans, register books | builtin, process |
| [CAN](CAN-link) | Equipment | CAN buses over SocketCAN (CAN FD) or a cannelloni UDP bridge: frames, DBC signals, J1939 with DM1, CANopen nodes | builtin, process |
| [Wireless M-Bus](Wireless-M-Bus-link) | Equipment | Wireless M-Bus meters (EN 13757-4, OMS) through an iM871A or AMB8465 stick or hex telegrams over TCP: T1/C1/S1, AES modes 5 and 7, meters heard and added | builtin, process |
| [Siemens S7](S7-link) | Equipment | S7-300/400/1200/1500 PLCs over S7comm (ISO-on-TCP) | builtin, process |
| [EtherNet/IP](EtherNet-IP-link) | Equipment | Allen-Bradley Logix, SLC 500, MicroLogix and PLC-5 over EtherNet/IP: tags by name, PCCC data table addresses, tag lists with UDTs | builtin, process |
| [LoRaWAN](LoRaWAN-link) | Equipment | LoRaWAN sensors through ChirpStack or The Things Stack: uplinks as points, downlinks as writes | builtin, process |
| [SNMP](SNMP-link) | Equipment | SNMP v2c and v3 agents: batched GET, table columns, SET, walk | builtin, process |
| [MikroTik RouterOS](MikroTik-link) | Equipment | MikroTik routers over the RouterOS API (API-SSL): menus, properties, rates, writes, commands | builtin, process |
| MQTT | Equipment | MQTT topics as points (JSON, raw, Sparkplug B) | builtin, process |
| [HTTP / REST](HTTP-link) | Equipment | JSON APIs polled on a schedule, JSONPath selectors as points, JSON writes | builtin, process |
| [Prometheus](Prometheus-link) | Equipment | Prometheus and OpenMetrics endpoints scraped into points | builtin, process |
| [S3 and compatibles](File-store-links) | File stores | A bucket of AWS S3, MinIO, R2, Wasabi, B2 or GCS as a tree of folders and files | builtin, process |
| [Google Drive](File-store-links) | File stores | A Google Drive folder or shared drive as a tree of folders and files | builtin, process |
| [WebDAV](File-store-links) | File stores | A folder of Nextcloud, ownCloud or another WebDAV server as a tree | builtin, process |
| [Local folder](File-store-links) | File stores | A directory of the host (disk, USB/SD card, network mount) as a tree | builtin, process |
| [PostgreSQL / TimescaleDB](ADR-0026-history-sync-to-external-databases) | History sync | Sends the historian's journal to PostgreSQL or TimescaleDB | process, wasm |
| [MySQL / MariaDB](ADR-0026-history-sync-to-external-databases) | History sync | Sends the historian's journal to MySQL or MariaDB | process, wasm |
| [MongoDB](ADR-0026-history-sync-to-external-databases) | History sync | Sends the historian's journal to MongoDB | process, wasm |
| [InfluxDB 2.x / 3.x](ADR-0026-history-sync-to-external-databases) | History sync | Sends the historian's journal to InfluxDB | process, wasm |
| [DynamoDB](ADR-0026-history-sync-to-external-databases) | History sync | Sends the historian's journal to Amazon DynamoDB | process, wasm |
| [Scheduler](Scheduler) | Apps | Weekly schedules and special days that write values to points | process, wasm |
| [Alarms](Alarms) | Apps | Alarm classes on points, records, acknowledgement and export | process, wasm |
| [DQL queries](DQL) | Apps | Standing and ad-hoc queries over the tree, as tables | process, wasm |
| MQTT (UNS) | Platforms | Live values to an MQTT broker as a Unified Namespace: one topic per point, JSON or the value alone | builtin, process, wasm |
| Sparkplug B | Platforms | Live values to a Sparkplug B 3.0 host: the site as an edge node, births, DATA and rebirth | builtin, process, wasm |
| ThingsBoard | Platforms | Live values to ThingsBoard through its gateway API over MQTT | builtin, process, wasm |
| Azure IoT Hub | Platforms | Live values to Azure IoT Hub as a device with a SAS token | builtin, process, wasm |
| AWS IoT Core | Platforms | Live values to AWS IoT Core over HTTPS with Signature V4 | builtin, process, wasm |
| Home Assistant | Platforms | Live values to Home Assistant by MQTT discovery; commands back to writable points if asked | builtin, process, wasm |
| [Telegram](Telegram-link) | Messaging | Telegram bots: templates, recipients, paired chat users | process, wasm |
| [Slack](Slack-link) | Messaging | Slack bots: templates and recipients, send only | process, wasm |
| [Email](Email-link) | Messaging | Email over SMTP (password, XOAUTH2 for Microsoft 365 and Gmail, or a named relay): templates, To/Cc/Bcc recipients and file attachments, send only | process, wasm |
| [Webhook](Webhook-link) | Messaging | Generic webhooks: templates and recipients as JSON, optionally HMAC-signed (Stripe form or Standard Webhooks), send only | process, wasm |
| [Microsoft Teams](Microsoft-Teams-link) | Messaging | Teams channels through a workflow: Adaptive Card templates, send only | process, wasm |
| [Assistant agent](AI-agent-link) | Apps | An AI agent that plans changes for a person to approve | builtin |
| Mock device | Test | Simulated devices on the driver framework, for trials and tests | builtin, process |

## Latest architecture decisions

| ADR | Title | Status |
|---|---|---|
| 0076 | [Progress steps in a dataflow, shown as a pipeline in Studio](ADR-0076-flow-progress-steps) | accepted · 2026-12-20 |
| 0075 | [Flows of an upstream broker configure the brokers below it](ADR-0075-flows-configure-brokers-below) | accepted · 2026-12-20 |
| 0074 | [The uplink is one link per platform](ADR-0074-uplink-one-link-per-platform) |  |
| 0073 | [What a broker build carries](ADR-0073-what-a-broker-build-carries) |  |
| 0072 | [CANopen in the CAN link](ADR-0072-canopen-in-the-can-link) |  |
| 0071 | [Wireless M-Bus: a receiver link for EN 13757-4 meters](ADR-0071-wireless-m-bus) | proposed · 2026-12-16 |
| 0070 | [Home Assistant MQTT discovery in the uplink, with opt-in commands](ADR-0070-home-assistant-discovery) | proposed · 2026-12-16 |
| 0069 | [Email, webhooks and Microsoft Teams on the messenger core](ADR-0069-email-webhook-teams-messengers) | proposed · 2026-12-16 |
| 0068 | [LoRaWAN link through the network server's MQTT integration](ADR-0068-lorawan-link) | proposed · 2026-12-16 |
| 0067 | [EtherNet/IP link: CIP explicit messaging, Logix tags](ADR-0067-ethernet-ip-link) | proposed · 2026-12-16 |

All decisions: [architecture decisions](Decisions).

## Latest specification changes

- 0.2.44 (2026-12-20, breaking for `repeat`): 06 — `repeat` is a loop (owner decision, ADR 0076 §1): every table on `in` runs every row, changed or not, equal rows too (a table aggregation in front drops repeats); an instance is its row number from 0, rows past the table's count stop theirs; `key` is now an optional label column (no default, text cut to 128 characters or a whole number), never an identity, so a missing or repeated label refuses nothing and `rows_refused` counts the step-8 bound only; nodes `<repeat>/<row>/<inner>`, steps `<repeat>/<row>/<id>`; `out` gains the column `index`; the progress field `repeated` carries `rows: [{row, step, label?}]` in row order (was `keys`). New block `map` (no inputs, param `columns` ≤ 64 names): inside a repeated block it sends the row (`row` = the cells as a map, `index`, `label`, `column.<c>`) with each table; outside a repeat every output is null once at start (a sample of constants). `watch`/`ports` show an instance's nodes as `<repeat>/<row>/<inner>`, `nodes` takes `<r>/<row>`, `<r>/<row>/<inner>` and a model node (every row), a row of changes may carry `gone: [<node>]` (instances that stopped); rights as for the rest of the flow. A custom block input may be `read_only: true`: only the block itself gives it a value; a wire, an instance constant, a repeat's `columns`/`values` or an outer block's input from outside is refused at compile, a repeat has no `shared.<input>` for it, `list_blocks` lists `read_only`. Fixture `val_flow_progress_repeat`.
- 0.2.43 (2026-12-20): 06 — block `repeat` (ADR 0076 §1): one instance of a custom block of the flow per row of a table, keyed by a column (`block`, `key` default `id`, `columns`, `values`; inputs `in` and `shared.<input>`, outputs `out` (a table of the instances' outputs) and `count`); a new key starts an instance, a changed row feeds only its changed cells, a gone key stops it; no user-facing row limit (the flow author's responsibility): instances count at run time against step 8's bounds (1000 nodes, 4000 edges, 100 000 window samples per flow) less the flow's other nodes, a row past them, without a valid key (text or whole number, 1…128 bytes) or with a key met twice in one table is refused and counted in the new `~val.stats.rows_refused`; the block is compiled once as a model (every check, static command targets, one set of proofs), `run`/`publish`/`wasm`/`repeat` refused inside it, `~act/trigger` refuses its nodes; instance nodes `<repeat>/<segment>/<inner>` and steps `<repeat>/<segment>/<id>` (key bytes outside `[A-Za-z0-9_.-]` as `%XX`); the progress map gains the optional field `repeated` (per repeated step: `state`, `instances`, `done`, `failed`, `running`, `keys`); compiler step 5 splits a repeat into its inputs and its outputs, step 7c refuses a reference from outside into the block's steps. Fixture `val_flow_progress_repeat`.
- 0.2.42 (2026-12-20): 01, 06 — progress steps (ADR 0076): blocks `step` (`id` unique per flow, `title`, `stage`, `total`, `pipeline`; inputs `running`/`done`/`failed`/`cancelled`/`message`, outputs `state`/`changed`), `step_report` (`step`) and `run` (`pipeline`, input `start`, outputs `state`/`done`/`failed`; one per pipeline); the action block's optional `step` field (`sent` → running, `ok` → done, `error` → failed, no wires); the node `dataflows/<id>/progress/<pipeline>` (a map: `pipeline`, `run`, `state`, `start`, `end`, `steps` by full name with `state`, `message` ≤ 256 characters, `start`, `end`, `count`/`total`), published at once on a change and at most 10 times a second, new at deploy, `start` and `reload`, read with `read` on the flow; a run ends `failed` when a step failed and none runs, `done` when every step is `done` or `cancelled` (a cancelled step is finished, not failed); a step inside a custom block is `<instance>/<id>`, a reference finds the nearest step outwards; compiler step 5 counts step references as links (a reporter to its step's and run's outputs, a `run`'s `start` to every step of its pipeline), so a loop through them needs a `delay` like a wired one; step 7c refuses bad names, a duplicate step, a reference to no step, a second `run` of a pipeline. Fixture `val_flow_progress`.
- 0.2.41 (2026-12-20): 01, 06 — flows configure brokers below (ADR 0075): a flow at `maxperm: config` runs exact actions of `sys` and `downstream` of the sites below its broker (step 7b), never on its own site; a proof for such a target is a token of that site at `config`, signed by a key of the flow's site, with the subject `<sub>` or `<sub>@<site>`; the flow's token there is `flow:<id>@<site>`; before each such command the deployer must still hold `config` there, else `permission_denied` and `stats.commands.refused` (new, also counted in `error`); `~act/trigger` asks the target's level (`write` here, `config` below). 01: `allow_flow_config` per upstream (only with `allow_config`, set on the site below only) and the third set `flow_config` of `sys/signing_keys` (an answer without it is empty). No fixture change.
- 0.2.40 (2026-12-03): 03, 05 — the stored part of `subscribe` (a plain `get pattern/~val`) is answered by the value's owner (a responder built on the SDK answers from the last value it put) or by the broker's storage, which keeps only what raw puts make: `sys`, each flow's own state, external links (ADR 0054, issue #254). A stopped owner's values are not answered any more. A responder of this spec still need not answer `~val`. No fixture change.
- 0.2.39 (2026-12-03): 06 — a node's queue holds at most `policy.queue` samples and at most 16 MiB of their values (an estimate of what each value holds in memory); a queue full by either bound acts by `policy.overflow` (`drop_oldest` drops the oldest samples until the new one fits, `drop_newest` drops the new one, `block` waits for room); one sample always fits into an empty queue; each dropped sample counts in `dropped`. Before, only the count bounded a queue, and a backlog of 10 000-row tables grew a flow to 739 MiB on a Raspberry Pi 4 (issue #254). No fixture change.

All changes: [specification changelog](Spec-changelog).

## Where things are

- Documentation site: [https://wyrm.gencto.uk/docs/](https://wyrm.gencto.uk/docs/)
- Source code: [github.com/gencto/wyrm](https://github.com/gencto/wyrm)
- Releases: [github.com/gencto/wyrm/releases](https://github.com/gencto/wyrm/releases)


---

*Generated from [`README.md`](https://github.com/gencto/wyrm/blob/938571b3db06f6e589c76c472b990b9809c8d495/README.md), [`docs/adr/`](https://github.com/gencto/wyrm/tree/938571b3db06f6e589c76c472b990b9809c8d495/docs/adr), [`spec/CHANGELOG.md`](https://github.com/gencto/wyrm/blob/938571b3db06f6e589c76c472b990b9809c8d495/spec/CHANGELOG.md), [`links/official.json`](https://github.com/gencto/wyrm/blob/938571b3db06f6e589c76c472b990b9809c8d495/links/official.json) at commit [`938571b`](https://github.com/gencto/wyrm/commit/938571b3db06f6e589c76c472b990b9809c8d495). Do not edit this page in the wiki: change the source in the repository. The next sync replaces any edit made here.*
