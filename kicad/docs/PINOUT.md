# BLOSS Hub - Pinout and Port Reference (Rev A)

Source of truth: `hw/kicad/bloss_hub.kicad_pcb` (as-routed copper, verified directly from the
board file) and `hw/kicad/sheets/*.kicad_sch`. This document was corrected after a full
connectivity/netclass/trace-width audit — see section 5 for what changed and why.

## 1. Per-channel components (BAT_1..BAT_8, repeated 8x)

| Ref (per channel) | Part | Function |
|---|---|---|
| `J1_DFx` | DF65-4P-1.7V battery connector (Option A) | Battery input — populated by default |
| `J2_BMx` | BM28B0.6-10DP/2-0.35V battery connector (Option B) | Battery input — alternate, **DNP by default** (confirmed in `attr` on the PCB) |
| `Fx` | 2A THT fuse | Overcurrent protection in the charge/discharge path |
| `RNTCx` | 10k pull-down resistor | Forms the NTC voltage divider with the battery's own NTC |
| `TP_Ax` / `TP_Bx` | Test points | `TP_Ax`: post-fuse output node. `TP_Bx`: pre-fuse sense-tap node |
| `JXx` (2-pin header) | Local probe header | Exposes the optional/jumper node (see section 4) next to `V-` |
| `JPRx` (solder jumper, open by default) | Optional bridge | Connects the optional/jumper node to `V-` only if deliberately soldered closed |
| `Jx` (1x4 header) | Local breakout | Exposes SENSE / NTC / GND / optional-node locally, in parallel with `J1_DFx`/`J2_BMx` |

## 2. Real per-channel net topology (verified from copper, not assumed from labels)

The schematic net **names** do not match the net **roles** 1:1 — this was the source of
several early misreadings during review. Verified topology per channel:

```
J1_DFx.pad1  ─────────────┐
J2_BMx.pad12 ─────────────┤   net "/BAT_x/SENSE"  (PRE-fuse, charge/discharge trunk)
                           │
                           ├──► Fx.pad2 (fuse input)
                           │
                           └──► short branch to TP_Bx and to the SENSE output
                                header (JSAx/JSBx → DAQ) — measurement-only tap,
                                intentionally thin, carries negligible current

Fx.pad1 ──────────────────────► net "/BAT_x/V+"  (POST-fuse)
                                 ──► TP_Ax, and onward to JBA1/JBB1 (V+_A/V+_B)
                                 → PSU charge/discharge harness
```

- **`/BAT_x/SENSE`** is, despite its name, the net that physically carries the battery's
  charge/discharge current from the connector into the fuse. The measurement-only tap
  (to `TP_Bx` and the DAQ SENSE header) branches off this same net near the fuse input
  and carries negligible current.
- **`/BAT_x/V+`** is the post-fuse output net, feeding the PSU output harness (`JBA1`/`JBB1`).
- **`Net-(J2_BMx-BAT+)`** — the pin both connector libraries label "BAT+" — is a separate,
  intentionally isolated node. It reaches only `JXx` (probe header) and `JPRx` (normally-open
  jumper to `V-`). It is **not** part of the charge/discharge path. See section 4.

## 3. Ground / return architecture

| Net | Role | Carries battery current? |
|---|---|---|
| `GND` | Isolated measurement reference: NTC dividers, `VREF`, DAQ interface only | No |
| `V-` | Battery power return — connects to PSU and relay matrix, distributed via a dedicated full-board `In1.Cu` copper plane (`V-_PLANE`) | Yes |

`GND` and `V-` are two separate, non-merged nets by design — do not treat them as
interchangeable. `GND` is deliberately thin (0.2 mm, Default netclass) because it only
carries divider/measurement current. `V-` has its own plane and Power-class routing
because it carries the real return current.

## 4. Optional jumper / test node — `Net-(J2_BMx-BAT+)`

Per channel, this node connects exactly:

| Footprint | Pin |
|---|---|
| `J1_DFx` | 4 |
| `J2_BMx` | 11 |
| `Jx` (breakout header) | 4 |
| `JXx` | 1 (JXx pin 2 = `V-`) |
| `JPRx` | 2 (JPRx pin 1 = `V-`) |

`JPRx` is an open solder jumper; closing it deliberately bridges this node to `V-` for a
specific test/validation configuration. In normal operation (jumper open) this node carries
no current — it is not a power path and does not need Power-class routing.

## 5. Top-level connectors (`bloss_hub_main.kicad_sch`)

| Connector | Pins | Carries |
|---|---|---|
| `J1_DF1..8` / `J2_BM1..8` | 4 / 10 (one option populated per channel) | Battery input |
| `J_NTC_VREF_GND1` | 2x5 | `NTC` x8 + common `VREF` + common `GND` → DAQ |
| `JSA1` / `JSB1` | 1x4 each | `SENSE` sense-tap for BAT_1-4 / BAT_5-8 → DAQ |
| `JBA1` / `JBB1` | 1x4 each | Post-fuse `V+` output for BAT_1-4 / BAT_5-8 → PSU |
| `JVN1` | 1-pin terminal block | Common `V-` return → PSU / relay matrix |

## 6. Trace-width corrections applied (this revision)

The pre-fuse charge/discharge trunk (`J1_DFx.pad1`/`J2_BMx.pad12` → `Fx.pad2`) was found
routed at 0.2 mm (Default netclass) instead of the project's 0.508 mm minimum for a fused
~1 A path, because the KiCad netclass pattern list (`V-`, `/BAT_*/V+`) does not match
`/BAT_*/SENSE`. **This has been corrected**: the trunk on all 8 channels is now routed at
0.8 mm. The downstream measurement-only branch (`Fx.pad2` → `TP_Bx`/`JSAx`/`JSBx`) was left
untouched at 0.2 mm, as it should be.

**Known residual risk:** the netclass pattern list still does not include `/BAT_*/SENSE`.
The fix above is a manual per-segment width override, not a netclass-backed guarantee — a
future reroute or a "set widths from netclass" operation on this net would not know to
preserve the 0.8 mm trunk, and could revert it, or DRC could start flagging the
intentionally-thin sense-tap branch if the whole net were pushed into the Power class.
Resolving this properly requires splitting the pre-fuse trunk and the sense-tap branch onto
distinguishable net names (a schematic-level change), which is outside the scope of a
layout-only fix.

## 7. Assembly / DNP status (verified from `attr` on each footprint)

- `J1_DF1..8` (DF65, Option A): **populated** — `(attr smd)`, no `dnp`.
- `J2_BM1..8` (BM28, Option B): **DNP** — `(attr smd dnp)` confirmed present on all 8.

This matches the documented intent (mount DF65, BM28 is the alternate). No correction
was needed here.

## 8. Notes

- Rev A has no active components: all signals are passive pass-through or resistive dividers.
- See `hw/kicad/docs/COMPONENT_SPECIFICATIONS.md` for connector part numbers and `PCB.md`
  for full project requirements. Where those documents describe pin functions or grounding
  differently from this file, this file (verified directly from the routed board) is
  authoritative.
