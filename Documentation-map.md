# WYRM documentation

Start with the root [README](Overview): what WYRM is, a quick start with one broker, and the demo of three sites (`examples/demo/run.sh`).

## Guides

| Guide | Read it when you want to |
|---|---|
| [broker.md](Broker-reference) | look up the broker's own trees: `sys/**` (links, packages, tokens, quarantine, logs, history, audit), profiles, storage, two or more brokers, the gateway, flows from the CLI |
| [links.md](Links) | install a link while the broker runs, package one, give it network or grants; §12a: the official links (`links/official.json`, `packages.repository: "official"`, the release workflow) |
| [history.md](Data-storage-and-history) | record points, read their history, keep broker storage (`storage`) |
| [scheduler.md](Scheduler) | switch equipment on a weekly schedule, with special days and overrides |
| [dql.md](DQL) | collect values from many points into one table, or write them on to a target |
| [alarm.md](Alarms) | raise alarms from points (range, boolean, staleness, quality), acknowledge them, send the records to a central database |
| [uplink.md](Platform-links) | the platform links: send live values to an MQTT broker (UNS), a Sparkplug B host, ThingsBoard, Azure IoT Hub, AWS IoT Core or Home Assistant |
| [messenger.md](Messenger-links) | send alarms and reports to chat platforms from templates and recipients; [telegram.md](Telegram-link): paired users read and set points; [slack.md](Slack-link): mrkdwn and Block Kit |
| [../deploy/docker](https://github.com/gencto/wyrm/blob/main/deploy/docker/README.md) | run the broker and links in minimal `scratch` containers; image sizes and memory |
| [filestores.md](File-store-links) | connect S3, Google Drive, WebDAV or a local directory and move files |
| [claude.md](Claude-connector) | connect Claude Desktop to the broker network as a gateway user (one-file extension, no API key) |
| [mcp.md](wyrm-mcp) | let an AI assistant read the tree and propose changes for a person to approve |
| [agent.md](AI-agent-link) | work on the broker network from the command line (`wyrm-agent`), or run the AI agent link |
| [flow-blocks.md](Logic-blocks-in-dataflows) | calculate in a dataflow with its 125 blocks; start from a ready-made flow in [`examples/flows`](https://github.com/gencto/wyrm/blob/main/examples/flows/README.md) |
| [operations.md](Operations) | run `wyrmd` under systemd or a container, know what a restart recovers and how fast, back up and restore `data_dir` |
| studio.md | build WYRM Studio, the Flutter app: layout, rules, the `frx` commands of each phase, every screen's broker calls |

## Protocol links

| Guide | Devices or services |
|---|---|
| [modbus.md](Modbus) | Modbus TCP and RTU, as a master or as a slave |
| [bacnet.md](BACnet-link) | BACnet/IP devices |
| [knx.md](KNX-link) | KNX installations over KNXnet/IP (tunnelling and routing) |
| [dnp3.md](DNP3-link) | DNP3 outstations as a master: TCP, serial, outstations that dial in, register book |
| [iec104.md](IEC-60870-5-104-link) | IEC 60870-5-104 as a controlling or a controlled station, and IEC 60870-5-101 lines (serial or TCP) as a controlling station: interrogation, spontaneous data, commands, register book |
| [dlms.md](DLMS-COSEM-link) | DLMS/COSEM (IEC 62056) meters: wrapper, HDLC, optical probe, dial-in, object list as register book |
| [mbus.md](M-Bus-link) | Wired M-Bus meters (EN 13757): serial or TCP gateway, scans, register book |
| [can.md](CAN-link) | CAN / CAN FD over SocketCAN or a cannelloni bridge: DBC signals, J1939, DM1, CANopen |
| [opcua.md](OPC-UA-link) | OPC UA servers |
| [s7.md](S7-link) | Siemens S7 PLCs |
| [snmp.md](SNMP-link) | SNMP v2c and v3 agents |
| [http.md](HTTP-link) | HTTP/REST services that answer JSON |
| [prometheus.md](Prometheus-link) | Prometheus and OpenMetrics endpoints |

The history sync links (`links/postgres`, `mysql`, `mongodb`, `influxdb`, `dynamodb`) send the historian's data to an external database. ADR 0026 describes them.

Every protocol link has a simulator. The guides show how to run it. No link has been checked against a real device yet (ADR 0029, decision 5).

## Rules and decisions

- [`spec/`](Specification) is the normative protocol: keys, metadata, values, tokens, methods, flows.
- [`adr/`](Decisions) holds one file per decision. [ADR 0029](ADR-0029-delegated-decisions) collects the decisions the owner delegated on 2026-10-31. ADR 0031 says what happens to each finding of the security review of 2026-10-31 (`security/review-2026-10-31.md`). `security/review-2026-11-15-typing.md` is the typing audit of 2026-11-15, with the status and order of work of each finding.
- `security/threats.md` lists the threats and what answers each one.
- `backlog.md` lists the work that is known and not done.


---

*Generated from [`docs/README.md`](https://github.com/gencto/wyrm/blob/fb83a63380954618a56623f601d4b541931977ec/docs/README.md) at commit [`fb83a63`](https://github.com/gencto/wyrm/commit/fb83a63380954618a56623f601d4b541931977ec). Do not edit this page in the wiki: change the source in the repository. The next sync replaces any edit made here.*
