# PXIe-2569 Breakout Board — Hardware Architecture (Rev A)

**Scope:** architecture only — no PCB placement/routing.
**Target module:** NI PXIe-2569, 100x SPST relay, 200-pin female LFH front-panel connector.
**Tool:** Altium Designer.

---

## 1. Functional Architecture

```
[PXIe-2569 in PXI chassis]
        |
  200-pin LFH (female, module side)
        |
  NI LFH cable assembly (confirm exact P/N in 2569 manual)
        |
  200-pin LFH (male, breakout board side)  --> J1
        |
  [LFH_INTERFACE: raw pin -> logical channel net mapping]
        |
   +----+----+----+ ... +----------------+
   | GRP01   | GRP02   | ... | GRP13 (partial, 4ch) |
   +---------+---------+ ... +----------------------+
        |
   per group: 8x jumper (A-side) + 1x COM input conn + 1x8 output conn (B-side)
        |
  Field wiring (DUT / fixture / common source)
```

Board is a **passive interconnect** — no actuation, no logic, no power rails. All switching happens inside the PXIe-2569; the board only fans out and reconfigures wiring.

## 2. Block Diagram — Single Group (repeats x13)

```
                 ______________________
CH(n)_A  ───────|                      |
CH(n+1)_A───────|   JP(n)..JP(n+7)     |───── GRP_COM ──── J_A(g)  (1x2/1x3, 2.54mm)
   ...          |  (2-pin jumper, one  |          (A-side configurable common bus)
CH(n+7)_A───────|   per channel, ON=   |
                 |   connects A to COM) |
                 |______________________|

CH(n)_B   ─────────────────────────────────────────── Pin1 ┐
CH(n+1)_B ─────────────────────────────────────────── Pin2 │
   ...                                                 ... ├── J_B(g)  1x8, 2.54mm
CH(n+7)_B ─────────────────────────────────────────── Pin8 ┘
                                                  (B-side, individually routed, always direct)
```

- **A-side:** per-channel jumper to a shared group COM bus → any subset of the 8 channels can be tied together.
- **B-side:** always individually routed, no jumper, no shared bus — direct field access per channel.

## 3. Hierarchical Schematic Proposal

```
Root.SchDoc
 ├─ LFH_Interface.SchDoc        (J1: 200-pin LFH, raw-pin → CHxxx_A/B net labels)
 └─ Group_Block.SchDoc          (multichannel sheet, Repeat(Group_Block,1,13))
       ├─ 8x jumper sub-block (JPn1..JPn8)
       ├─ 1x GRP_COM connector (J_A<g>)
       └─ 1x8 output connector (J_B<g>)
```

- Use Altium **multichannel design** (`Repeat(Group_Block,1,13)`): one sheet definition, 13 auto-instantiated copies, designators auto-incremented (JP1..JP100, no manual renumbering).
- `LFH_Interface.SchDoc` is the single place where raw LFH pin numbers are translated into logical channel nets — keeps the pin-map error surface in one sheet.
- Group 13 is partial (4 of 8 positions used) — instantiate identically, leave JP105–JP108 (positions 5–8) unpopulated/DNP, silkscreen marked "NC".

## 4. Connector Numbering Scheme

| Ref des | Function | Qty |
|---|---|---|
| J1 | 200-pin LFH, mates to PXIe-2569 cable | 1 |
| J_A1 … J_A13 | Group A-COMMON input (2.54mm, 2–3 pos) | 13 |
| J_B1 … J_B13 | Group B-OUTPUT (1x8, 2.54mm) | 13 |
| JP1 … JP100 | Per-channel A→COM jumper (8 per group, sequential) | 100 |

Numbering is sequential channel-major (JP1..JP8 = GRP01, JP9..JP16 = GRP02, etc.) so ref des order matches physical/logical channel order — critical for field debug.

## 5. Channel Naming Convention

- `CH001_A` … `CH100_A`, `CH001_B` … `CH100_B` (3-digit zero-padded — 100 channels needs it).
- Raw connector pin nets (pre-mapping) named `LFH_P001` … `LFH_P200`, used only inside `LFH_Interface.SchDoc`; never propagated past that sheet. This separates "physical pin" from "logical channel" and makes pin-map errors visible/localized.

## 6. Group Naming Convention

- `GRP01` … `GRP13`, 2-digit, matches sheet-instance label and silkscreen block label.
- Group common bus net: `GRP01_COM` … `GRP13_COM`.
- GRP13 flagged **partial (4 ch)** in schematic title block and BOM.

## 7. Net Naming Convention (summary)

| Net class | Pattern | Example |
|---|---|---|
| Raw LFH pin | `LFH_P###` | `LFH_P047` |
| Channel A | `CH###_A` | `CH047_A` |
| Channel B | `CH###_B` | `CH047_B` |
| Group common | `GRP##_COM` | `GRP06_COM` |

## 8. Pin Mapping Methodology

- NI relay-module LFH pinouts are **not sequential/linear** vs. channel number — do not assume pin N = channel N. Pull the authoritative pin table from the PXIe-2569 manual.
- Maintain a single **master pin-map spreadsheet** (`PinMap/LFH200_PinMap.xlsx`): `LFH pin # → NI signal name → CH###_A/B net`. This is the source of truth, not the schematic.
- Populate `LFH_Interface.SchDoc` net labels directly from that spreadsheet (Altium supports parameter/net import via Excel-linked BOM or scripted netlabel placement) — do not hand-transcribe 200 pins without a cross-check pass.
- Verify: pin count check (200 pins → 100 ch x 2 = 200 nets, 1:1, no spares unless module has shield/key pins — confirm from manual whether all 200 pins are signal or some are chassis/NC).

## 9. Recommended Component Families

| Function | Family / type | Note |
|---|---|---|
| J1 (LFH200) | Confirm exact mating series in PXIe-2569 manual | Do not assume a P/N — high pin-count, module-specific |
| J_A(g) group common in | 2.54mm pluggable terminal block or 1x2/1x3 pin header | Add 3rd pin for daisy-chain to adjacent group if >8-ch common needed |
| J_B(g) group output | 1x8 header, 2.54mm, shrouded/polarized preferred | Matches spec; polarization prevents reversed field cable |
| JPn (jumper) | 2-pin 2.54mm header + shorting shunt | Individually pluggable, standard 0.1" |
| Test points | 1 per CH###_A and CH###_B | Bed-of-nails friendly, for continuity debug |

## 10. Electrical Considerations

- Confirm PXIe-2569 per-channel voltage/current rating from datasheet before sizing connectors/traces — do not assume.
- Board is dry-contact only (relay switching path) — no power/ground distribution expected on J1; confirm from manual if any pins are chassis/shield and terminate those separately (not into CH### nets).
- Size `GRP##_COM` bus and J_A(g) connector for **worst case = all 8 channels of the group driven onto COM simultaneously** (up to 8x single-channel current), not single-channel rating.
- ESD/TVS: optional, DNP by default — only add if field wiring is exposed to external transients; this is a relay-contact path, not a digital I/O.

## 11. Scalability Analysis

- 100 ÷ 8 = 12 full groups + 1 partial group of 4 (GRP13, positions 5–8 DNP).
- Multichannel `Repeat()` range is a 1-line change if a different-channel-count relay module is targeted later (e.g. 64ch, 128ch) — no schematic redesign, only range and LFH pin-map update.
- Per-group connector independence means a future rev could split groups onto separate daughter boards (connector-strategy change only) if field-wiring density on one board becomes unmanageable — architecture doesn't need to change, only the interconnect choice between LFH_Interface and Group_Block.

## 12. Design Rules Recommendation

- Trace/plane current per confirmed relay contact rating + IPC-2221 margin; `GRP##_COM` sized for 8x single-channel worst case.
- Clearance/creepage per IPC-2221 once rated voltage is confirmed from datasheet.
- Mandatory keying/polarization on J1, J_A(g), J_B(g) — jumpers (JPn) intentionally unshrouded for group density.
- Test point on every CH###_A/B net.
- Silkscreen: channel number + A/B suffix at every field-facing pin; group number at every group boundary; GRP13 positions 5–8 marked "NC".

## 13. Manufacturing Considerations

- Confirm LFH200 connector lead time/MOQ early — high-pin-count connectors can be long-lead.
- Order ≥2x spare shunts per channel (common field-loss item).
- Continuity test plan: LFH pin → CH###_A/B net, before shipment (test points support bed-of-nails).
- Verify NI cable bend radius / strain-relief clearance at J1 for enclosure/panel cutout.
- Provide a printed CH### ↔ physical-location reference card near J1 — 100 manually-wired channels are error-prone without it.

## 14. Altium Project Structure

```
PXIe2569_Breakout/
├── Project/
│   ├── PXIe2569_Breakout.PrjPcb
│   ├── Root.SchDoc
│   ├── LFH_Interface.SchDoc
│   └── Group_Block.SchDoc          (multichannel, Repeat(Group_Block,1,13))
├── Libraries/
│   ├── Schematic/PXI2569_Breakout.SchLib
│   └── PCB/PXI2569_Breakout.PcbLib
├── PinMap/
│   └── LFH200_PinMap.xlsx          (source of truth: LFH pin -> CH###_A/B)
├── Documentation/
│   ├── Architecture.md             (this document)
│   └── BOM_StuffingOptions.xlsx
└── Outputs/
    ├── Gerbers/
    ├── BOM/
    └── Assembly_Drawings/
```

---

**Open items requiring PXIe-2569 manual confirmation before schematic capture:**
1. Exact LFH200 mating connector/cable P/N.
2. Full 200-pin → channel pinout table (non-sequential — do not assume).
3. Per-channel voltage/current rating.
4. Any non-signal pins (chassis/shield/key) on the LFH connector.
