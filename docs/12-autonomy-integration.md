# SNODE and Autonomy

How SNODE fits the Autonomy platform (https://github.com/realsystem/autonomy, `design/repository-mapping.md`).
Owner decision, 2026-11-29: SNODE stays **independent**. It is a source of observations, not an Autonomy component.
UNODE has the matching note (`docs/autonomy-integration.md` in the UNODE repo); change both together.

## Role
- A SNODE is a sensor behind the HA adapter (C20): the Field Station add-on reads HA entities against an allowlist and
  wraps them as signed observations. The SNODE and the receiver sign nothing and join no mesh. Signing, canonical JSON and
  `seq` counters stay on the Pi.
- SNODE is monitoring only (HA makes irrigation decisions). Irrigation actions belong to Autonomy's gateway with owner grants
  (Autonomy roadmap M13/M13b), never to the node.
- The ESP-NOW receiver is the one place where an Autonomy-side identity could later be added, on a Pi-class device. Not now.

## Entities the adapter may read (allowlist)
- `sensor.soil_raw_<tree id>` raw moisture count per probe (uncalibrated: calibration is HA's job).
- `sensor.soil_temp_snode_<id>` soil temperature in degrees C.
- Battery or supercapacitor voltage per SNODE, RSSI, report time.
- MQTT topics `unode/snode_f_01/report` / `install` (install lists are setup only, not observations); the HA events of the original design are not produced.

## Rules a reading must follow
1. **Fresh or invalid.** A SNODE reports only at wake times. HA entities must go unavailable when a report is overdue (expected
   interval from the node's schedule plus a margin); never show the last value as current.
2. **Report time travels with the value.** All values of one wake belong together (moisture, temperature, battery of the same
   report); `seq` and the report time let a consumer detect duplicates and gaps.
3. **Missing probe is `na`, not 0** (already the report format).
4. Readings are `trusted` observations about the node's own domain.

## Open work
- Define the overdue threshold per node variant (solar-only, battery-only) in the HA package.
- Mapping entry in the Autonomy repo (`repository-mapping.md`).
- Receiver forwarding of UNODE packets (0x10-0x1F) stays separate work.
