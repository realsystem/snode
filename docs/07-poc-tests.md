# SNODE POC tests (short checklist)

Full plan with setups and reasoning: `05-poc-plan.md`. This page is what to do, what to record, and what counts as a pass.
Record results in `01-interview-log.md` (dated) and update `02-design-log.md`.

## Next site visit (T11, parts on hand)

| # | Do | Record | Why |
|---|---|---|---|
| 1 | Dig one 7 in trench, about 1 m long, along a tree row | Rocks or hardpan? Time taken; tool used | Is the trench install (D25 option C) practical? |
| 2 | Take 2 soil samples from 0–15 cm: about 1 L each, in sealed bags | Grove and tree ID | Bench tests T1 and T6 need site soil |
| 3 | Soil temperature at 6 in (any probe thermometer), morning and afternoon | °C and time | First real check of the frozen-soil threshold |
| 4 | Early Wi-Fi check with `firmware/esp8266-walktest.yaml` on a power bank (or a phone Wi-Fi analyzer), 0.3 m above ground: continuous mode at the farthest corner of each grove, then cycle mode for 30 min at the worst spot | RSSI (dBm) and channel per spot; boot-to-HA time; cycle success rate | Early view of direct Wi-Fi (N1) before T9. **Status: done by owner decision:** the ESP-NOW check (4b) counts as item 4. It gives no direct Wi-Fi (N1) data: the direct Wi-Fi walk test and the phone analyzer were not run (D48) |
| 5 | Starlink app → router settings | Any 2.4 GHz channel setting? Split 2.4/5 GHz option? | Network setup (D30 E1/E3) |
| 4b | Optional T12: ESP-NOW range test, same spots. Sender = ESP32-CAM (`firmware/espnow-tx-esp32cam.yaml`), not the ESP8266; receiver = ESP32-CAM on the trailer Wi-Fi. Start the sender a few minutes early (about 170 s to lock on the channel). 2 min per spot | ESP-NOW RSSI, packets lost, channel per spot (table in `docs/poc-espnow-bench.md`). **Status: done in part (D48):** run with the bench XIAO ESP32-C3 sender and the UNODE receiver, results below |
| 6 | At 3 trees: distance emitter–trunk; drip lateral on the surface or buried, and which side | cm; side | Probe lead length |

Pass: items 1–6 recorded. No hardware is left on site.

### Site visit results: radio range test (item 4b; D48, interview log round 30)
Bench XIAO ESP32-C3 sender (10 s reports, USB from a laptop, 0.3 m) to the UNODE receiver in the trailer, read in HA. First 2 reports at each spot dropped as settling.

| Spot | Distance (tester) | Reports | RSSI min / median / max (dBm) | Ch | Lost |
|---|---|---|---|---|---|
| Trailer baseline | 1 m | 3 | -40 / -39 / -35 | 3 | 0 |
| F10-01 | 300 ft | 5 | -77 / -75 / -72 | 3 | 0 |
| B | 100 ft | 5 | -88 / -76 / -71 | 3 | 0 |
| S, in front of the trailer near the side fence (line of sight) | not measured | 5 | -84 / -74 / -69 | 3 | 0 |
| Shadow, behind a metal fence | 100 ft | 5 | -85 / -82 / -81 | 3 | 0 |
| Worst spot (B again) | 150 ft | 20 | -86 / -80 / -73 | 3 | 0 (100 %) |

- Pass mark (98 % or better at the worst spot over 30 min): 20 of 20 in 3 min; the 30 min run was **not done**, so the mark is not demonstrated.
- Sender restart: first report 24 s after the unplug, channel 3, the first report repeated seq 4389. Receiver restart, router channel change, phone analyzer: not done.
- Weak-radio alert: -85 dBm, 3 reports in a row (UNVERIFIED, D18).
- T9: N2 partly covered (bench sender, not the real node); N1 not measured.

## Bench (before the field cluster)

| Test | What | Pass |
|---|---|---|
| T1 | Old sensor drift in site soil, 1 week | Drift < 2% of span/week |
| T2 | Node off-current; wake times | ≤ 1 µA; 05:00/17:00 ± 2 s for 7 days |
| T3 | Node → (receiver) → HA data path, both variants; Wi-Fi receiver with channel follow (change the router channel during the test) and Ethernet receiver | ≥ 99% of 14 reports; correct entity names; offline alert at 25 h |
| T4 | Bus: 2 x 10.5 m runs, 20 probes on leads with clamps, 1,000 reads | ≥ 99.9% reads |
| T5 | Clamp soak in wet soil (runs for months) | < 1 Ω change in 3 months |
| T6 | Calibration: dry/wet at 5 °C and 25 °C | Within ±2% after correction |
| T7 | Freezer to -20 °C | Frozen flag at ≤ 0.5 °C; node reports from cold |
| T8 | Side by side with a WH51, 3 wet/dry cycles | Peaks within 1 reading |

## Field (at least 3 weeks)

| Test | What | Pass |
|---|---|---|
| T9 | Walk test from the farthest corner, node antenna at 0.3 m: direct Wi-Fi (N1), then ESP-NOW (N2) | N1 is used if it delivers ≥ 98% of reports with a median awake time < 2 s; otherwise N2 |
| T10 | 2 nodes (variants A and B), 3 weeks, 2 reports a day | ≥ 98% delivered; alerts work; battery trend OK |
