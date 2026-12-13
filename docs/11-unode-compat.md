# SNODE ↔ UNODE compatibility note

Status: draft. Owner decision (round 29, design log D45): SNODE and UNODE stay separate projects,
but must stay compatible. UNODE repo: https://github.com/realsystem/unode (its copy of this note:
`docs/snode-compat.md`). This file is the reference copy; change both in the same change set.

## 1. Independence
- SNODE never depends on UNODE (already D30, option E6: a UNODE may host the receiver, as an option only).
- Since 2026-12-05 both projects use one receiver, the UNODE receiver. SNODE does not need UNODE nodes, only that receiver or one that speaks the same packets.
- Hardware (owner, 2026-12-04; UNODE copy: `docs/boards.md`): the owner's 3 ESP32-C3 boards go to the receiver, the UNODE generator node and an SNODE sender (no spare for a second SNODE yet). ESP32-CAM x2 are for the UNODE camper and pump nodes, ESP32-C5 x3 for Wi-Fi Guard and other independent projects, ESP8266 x3 for UNODE POC jobs. The receiver is one C3 in the trailer, called "unode" by the owner (it serves the other nodes). The UNODE generator node is a sender like an SNODE. More C3 boards are bought later. SNODE still does not depend on UNODE.

## 2. Shared radio path
- UNODE will report over ESP-NOW to the SNODE receiver (N2), using the same channel follow (D31) (owner, round 29). LoRa is deferred until both projects are field-tested. SNODE still does not depend on UNODE.
- UNODE pump node is about 90 m from the trailer; SNODE's worst case is 105 m (R6). Whether it
  reaches is UNVERIFIED: use the T9/T12 walk-test method at the UNODE pump node.
- **One receiver (bench-verified 2026-12-05 to 2026-12-07):** the UNODE receiver (UNODE repo: `esphome/unode-receiver.yaml`, `docs/receiver.md`, path: `docs/data-path.md`) handles `0x10` (reply `0x90`) and the SNODE `0x01`/`0x02` (reply `0x81`). The SNODE receiver POC is retired; it stays in `firmware/receiver/` as a bench tool only.

## 3. Packet namespace (byte 0 = type, byte 1 = version)

| Type | Direction | Owner | Meaning |
|---|---|---|---|
| 0x01 | node → receiver | SNODE | Report (`08-node-design.md` §6) |
| 0x02 | node → receiver | SNODE | Install list |
| 0x81 | receiver → node | SNODE | Time + next wake reply |
| 0x10 | node → receiver | UNODE | Generator report, 26 bytes; bench-verified 2026-12-04 with the UNODE receiver ([UNODE generator-node.md §9](https://github.com/realsystem/unode/blob/main/docs/generator-node.md)) |
| 0x11 | node → receiver | UNODE | Pump report, 28 bytes, **proposed** ([UNODE pump-node.md §8](https://github.com/realsystem/unode/blob/main/docs/pump-node.md)) |
| 0x12 | node → receiver | UNODE | Generator shed tanks (two propane tanks + shed temperature), 26 bytes, **proposed** ([UNODE shed-tanks.md §5](https://github.com/realsystem/unode/blob/main/docs/shed-tanks.md)) |
| 0x13–0x1F | node → receiver | UNODE | Reserved |
| 0x90 | receiver → node | UNODE | Generator reply, 12 bytes: `[0x90, 1, 'G', node, UTC now (4), next heartbeat UTC (4)]`, sent as a broadcast; bench-verified 2026-12-04 |
| 0x91 | receiver → node | UNODE | Pump reply, 11 bytes (boot id and seq echo, UTC now, channel), **proposed** |
| 0x92–0x9F | receiver → node | UNODE | Reserved |
| others | — | — | Unassigned; ask before use |

- The UNODE receiver accepts each type only from its listed MAC and at its exact length, and counts the rest as rejected, so UNODE packets cannot be mistaken for SNODE data (the retired POC receiver dropped types other than 0x01 and 0x02).
- **UNODE packet rules (bench-verified for `0x10` and `0x90` with one node and one receiver; the rest proposed, UNVERIFIED):** byte 0 = type, byte 1 = version, integers little-endian. A receiver accepts only the exact length of a known version and a source MAC on its node list, and drops the rest (the list is a filter, not authentication). Layouts are owned by the UNODE docs linked above; a change to a layout, a type number or these rules is made in both repos together.
- **Freshness (Autonomy):** the UNODE pump report 0x11 and shed-tanks report 0x12 are never resent, so an old state is never replayed; the generator report 0x10 may be resent from a short backlog (flag bit 1) because a stop event must not be lost. HA stamps the arrival time of every report.
- The UNODE radio link is not authenticated or encrypted yet (open decision in the UNODE node docs). Entities derived from a camera reading, such as the pump controller's lights, are `untrusted` for Autonomy.

## 4. HA and IDs
- Node IDs: `snode_<grove>_<nn>` and `unode_<purpose>_<nn>` (CLAUDE.md §3), e.g. `unode_gen_01`, `unode_pump_01`.
- Transport to HA: MQTT only. The HA events `esphome.snode_report`, `esphome.snode_install` and `esphome.unode_report` are not produced. SNODE: topic `unode/snode_f_01/report` (JSON with the raw array, -1 = missing) and `unode/snode_f_01/install`; entities by MQTT discovery. UNODE: `unode/<purpose>_<nn>/report`.
- Entity pattern for UNODE in iteration 2: `sensor.battery_unode_<id>`, `binary_sensor.online_unode_<id>`.
  UNODE iteration 1 is MQTT over Wi-Fi with discovery names; aligning them is a UNODE open item.

## 5. Power variant terms
- Both projects use the same words: **solar only** (variant A: panel + supercapacitor, no battery) and
  **battery only** (variant B: primary cells, no charging).
- SNODE: both variants (D6).
- UNODE: `unode_pump` = solar only; `unode_gen` = battery only (owner, round 29). The UNODE generator node wakes
  on its 5 V sense change and on a timer that also reads the generator's starter battery.
- UNODE reuses SNODE designs where they fit (owner: minimize work for both projects): ESP32-C3, the variant B
  pack, the variant A harvester, the receiver and the test methods. List: UNODE `docs/snode-compat.md`.
  A SNODE change that UNODE reuses needs no UNODE sign-off, but the packet/event rules in §3-4 do.

## 6. Firmware
- Both use ESPHome. External components here (e.g. `components/rv3028/`) may be reused by UNODE.
- A change to the packet type ranges, event names or channel follow updates this file and the UNODE copy together.
