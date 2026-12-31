# carrier-board — Manufacturing Export Package

Generated from `carrier-board.kicad_pcb` / `carrier-board.kicad_sch` with KiCad CLI 10.0.6 on 2026-12-31.

## Board / Stackup

| Parameter | Value |
| --- | --- |
| Layers | 4 (F.Cu, In1.Cu = GND, In2.Cu = Power, B.Cu) |
| Board thickness | 1.56 mm (FR4, 1.0 mm core + 2 x 0.2 mm prepreg + 0.01 mm mask each side) |
| Copper weight | 35 µm (1 oz) per layer |
| Min track width / clearance | 0.20 mm / 0.20 mm |
| Min drill | 0.30 mm (via), 0.60 mm slots |
| Plated holes | 112 (72 vias + 40 pads, incl. 4 slots) |
| Non-plated holes | 7 |
| Board size | 53.38 x 68.55 mm |
| Surface finish | Not specified in board stackup — select e.g. ENIG or HASL at the fab |

**Suggested JLCPCB settings:** 4 layers, 1.6 mm (or 1.56 mm custom), 1 oz copper, ENIG, 2/2 mil min trace/space is not needed (0.2 mm = 8 mil is fine), "Other" layer count confirmed by Gerber job file.

## Files

### Fabrication (Gerber + Drill)
| File | Content |
| --- | --- |
| `carrier-board-Top.gtl` | F.Cu |
| `carrier-board-Inner1_GND.g1` | In1.Cu (GND plane) |
| `carrier-board-Inner2_Power.g2` | In2.Cu (Power plane) |
| `carrier-board-Bottom.gbl` | B.Cu |
| `carrier-board-F_Mask.gts` / `carrier-board-B_Mask.gbs` | Solder mask |
| `carrier-board-F_Silkscreen.gto` / `carrier-board-B_Silkscreen.gbo` | Silkscreen |
| `carrier-board-F_Paste.gtp` | Top solder paste (bottom paste omitted: no bottom-side SMD pads) |
| `carrier-board-Edge_Cuts.gm1` | Board outline |
| `carrier-board-job.gbrjob` | Gerber X2 job file (layer stackup) |
| `carrier-board.drl` | Excellon drill file (mm, decimal, absolute origin) |
| `carrier-board-drl_map.pdf` | Drill map |
| `carrier-board-drill_report.txt` | Drill tool / hole count report |
| `carrier-board-ipcd356.net` | IPC-D-356 netlist for flying-probe test |

### Assembly (SMT / BOM)
| File | Content |
| --- | --- |
| `carrier-board-bom.csv` | Grouped BOM (`Designator,Value,Footprint,Qty,LCSC,DNP`) |
| `carrier-board-pos.csv` | SMD pick-and-place / CPL (mm, top & bottom) |
| `carrier-board-assembly.pdf` | Top assembly drawing (F.Cu + F.SilkS + F.Fab + Edge.Cuts) |
| `carrier-board-schematic.pdf` | Full schematic PDF |
| `carrier-board.step` | 3D mechanical STEP (4 footprints lack 3D models in the library) |

### Checks / Reference
| File | Content |
| --- | --- |
| `drc-report.txt` | PCB DRC report |
| `erc-report.txt` | Schematic ERC report |
| `carrier-board-stats.txt` | Board statistics |
| `carrier-board-jlcpcb.zip` | Zip of Gerber + drill + BOM + CPL + IPC-D-356, ready for fab upload |

## Important: Check Before Ordering

- **PCB DRC: 7 errors and 72 warnings**, including **4 unconnected items** (GND, +3.3V x2, +5V), one 0.2 mm clearance violation, one board-edge copper clearance violation and one courtyard overlap (TP8/TP9). Most warnings are silkscreen-related or dangling tracks/vias. Review `drc-report.txt` and resolve the errors before releasing to manufacturing.
- **3 global fiducials** (`FID1` @176.00,90.75; `FID2` @214.75,91.28; `FID3` @177.50,149.25), `Fiducial:Fiducial_1mm_Mask2mm` on F.Cu, excluded from BOM and pick-and-place. They are PCB-only, so `--schematic-parity` reports 3 expected `extra_footprint` warnings.
- **Schematic ERC: 39 violations** (see `erc-report.txt`); mainly unconnected wire endpoints, footprint-link warnings and a dangling label.
- **BOM `LCSC` column is empty** for the assembled components: only 3 non-board symbols in `power_usb.kicad_sch` have LCSC numbers populated. Add LCSC part numbers before using JLCPCB assembly service.
