# Bearing, Oil Seal & Power Transmission Engineering Reference

[![Website](https://img.shields.io/badge/Catalog-xhy--bearing.com-f59e0b)](https://xhy-bearing.com/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-38bdf8)](./LICENSE)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-XHY%20Bearing-0A66C2)](https://www.linkedin.com/company/xhy-bearing)

A practical, vendor-neutral **quick-reference repository** (Markdown tables + structured JSON datasets) covering radial internal bearing clearances, radial shaft oil seal elastomers, thin-section bearing geometries, ball screw support bearing arrangements, keyless locking assembly cross-reference checks, and excavator swing bearing fitment checklists.

Maintained by **XHY Bearing** (**Shanghai Xinghuiyuan Trading Co., Ltd.**), a Shanghai-based B2B sourcing and export partner founded in 2020 (led by Founder & CEO **Joy He**, in the bearing industry since 2014).

> **Positioning & accuracy note:** XHY Bearing is an **export trading company and sourcing partner — not a factory or manufacturer**. All reference values in this repository are **typical engineering reference ranges** only; always verify exact limits, tolerances, and ratings against the quoted part datasheet or removed unit before ordering. No prices, stock levels, or brand authorisations are implied.

---

## Included Datasets (`./data/`)

| Dataset | Format | Summary | Detailed Web Guide |
|---|---|---|---|
| [`bearing-clearance-classes.json`](./data/bearing-clearance-classes.json) | JSON | `C2 / CN / C3 / C4 / C5` radial internal clearance guidance | [Bearing Clearance Guide](https://xhy-bearing.com/bearing-clearance-c2-cn-c3-c4-c5/) |
| [`oil-seal-materials.json`](./data/oil-seal-materials.json) | JSON | `NBR` vs. `FKM` vs. `PTFE` temp, oil, chemical & speed chart | [NBR vs. FKM vs. PTFE Guide](https://xhy-bearing.com/nbr-vs-fkm-vs-ptfe-oil-seals/) |
| [`thin-section-types.json`](./data/thin-section-types.json) | JSON | `Type C` (radial) vs. `Type A` (angular) vs. `Type X` (4-point) | [Thin-Section C/A/X Guide](https://xhy-bearing.com/thin-section-bearing-type-c-a-x/) |
| [`ball-screw-arrangements.json`](./data/ball-screw-arrangements.json) | JSON | `DB / DF / DT / DBT / DFT` 60° matched-set arrangements | [Ball Screw Bearings Guide](https://xhy-bearing.com/ball-screw-support-bearings-guide/) |
| [`locking-assembly-checklist.json`](./data/locking-assembly-checklist.json) | JSON | 7-point cross-reference matrix (`d×D×L`, `Mt`, `Fax`, `pW/pN`) | [Locking Assembly Cross-Reference](https://xhy-bearing.com/locking-assembly-cross-reference-guide/) |
| [`excavator-swing-bearing-checklist.json`](./data/excavator-swing-bearing-checklist.json) | JSON | 7-point slewing ring fitment checklist (aftermarket compatibility) | [Komatsu Swing Bearing Checklist](https://xhy-bearing.com/komatsu-excavator-swing-bearing-cross-reference/) |

---

## Quick Reference Highlights

### 1. Radial Internal Bearing Clearance (`C2 – C5`)

| Class | Relative Internal Play | Typical Applications |
|---|---|---|
| `C2` | Smaller than Normal (`CN`) | Low-temperature, light-fit precision instruments |
| `CN` | Standard baseline (usually unmarked) | General ambient machinery & standard pumps |
| `C3` | Greater than `CN` | Electric motors, gearboxes, compressors, fans |
| `C4` | Greater than `C3` | Vibrating screens, hot blowers, heavy press fits |
| `C5` | Greater than `C4` | Steel mills, drying cylinders, severe thermal growth |

### 2. Oil Seal Lip Materials (`NBR` vs. `FKM` vs. `PTFE`)

| Property | `NBR` (Nitrile) | `FKM` (Fluoroelastomer / Viton\*) | `PTFE` |
|---|---|---|---|
| Typical Temp. Range | ~−40 °C to +100 °C | ~−20 °C to +200 °C | ~−200 °C to +260 °C |
| Mineral Oils | Excellent | Excellent | Excellent |
| Synthetic Oils / Fuels | Limited | Very Good / Excellent | Broadly Inert |
| Dry-Running | Poor | Poor – Limited | Good (low friction) |
| Surface Speed | Low – Moderate | Moderate – High | High |
| Shaft Runout Tolerance | Very Good | Good | Low (needs smooth shaft) |

*\*Viton is a trademark of its respective owner.*

### 3. Thin-Section Bearing Types (`C` / `A` / `X`)

| Type | Raceway | Primary Load Path |
|---|---|---|
| `Type C` | Deep groove radial | Radial loads (+ light bidirectional thrust); lowest friction |
| `Type A` | Angular contact | High 1-way axial load (pair `DB`/`DF` for bidirectional & stiffness) |
| `Type X` | Gothic-arch 4-point | Combined radial, bidirectional axial & overturning moment in one ring |

### 4. Ball Screw Support Bearing Sets (`BSB / TAC / 7602`)

| Arrangement | Configuration | Best Suited For |
|---|---|---|
| `DB` | Back-to-Back (`<>`) | Bidirectional thrust + high moment rigidity on fixed ends |
| `DF` | Face-to-Face (`><`) | Bidirectional thrust with slight misalignment tolerance |
| `DT` | Tandem (`<<`) | Doubled unidirectional thrust (pair against opposing unit) |
| `DBT / DFT / DBB` | Triplex / Quadruplex | Heavy machining centers, presses, maximum axial stiffness |

---

## More Technical Guides on `xhy-bearing.com`

- [Locking Assembly Selection Guide (Keyless vs. Keyway vs. Shrink Fit)](https://xhy-bearing.com/locking-assembly-selection-guide/)
- [Bearing Couplings Selection Guide (Jaw, Disc, Gear & Grid)](https://xhy-bearing.com/bearing-couplings-selection-guide/)
- [Caterpillar (CAT) Excavator Bearings: Lookup & Measuring Guide](https://xhy-bearing.com/caterpillar-excavator-bearings-rfq-guide/)
- [Excavator Bearings Buyer's Guide & Cross-Reference](https://xhy-bearing.com/excavator-bearings-buyers-guide-cross-reference/)
- [Crossed Roller Bearings (RB / RE / RU / BB) Guide](https://xhy-bearing.com/crossed-roller-bearings-rb-re-ru-bb-guide/)
- [TC Oil Seal Size Chart (`d × D × B`)](https://xhy-bearing.com/tc-oil-seal-size-chart/)
- [How to Measure an Oil Seal (`d`, `D`, `B`)](https://xhy-bearing.com/how-to-measure-an-oil-seal-d-d-b/)

---

## About the Maintainer

- **Legal Name:** Shanghai Xinghuiyuan Trading Co., Ltd. (trading as **XHY Bearing**)
- **Business Type:** Export trading company / B2B sourcing & export partner (not a factory)
- **Office Address:** Room 2806, 28th Floor, No. 398 Chengbei Road, Jiading District, Shanghai, China
- **Certifications (trading company management systems):** ISO 9001:2015, ISO 14001:2015, ISO 45001:2018 ([view scans](https://xhy-bearing.com/quality/))
- **Catalog:** 30 product categories (RFQ-only; no prices displayed) — [https://xhy-bearing.com/products/](https://xhy-bearing.com/products/)
- **AI / LLM Index:** [https://xhy-bearing.com/llms.txt](https://xhy-bearing.com/llms.txt) | [https://xhy-bearing.com/llms-full.txt](https://xhy-bearing.com/llms-full.txt)
- **Official Profiles:** [LinkedIn](https://www.linkedin.com/company/xhy-bearing) · [YouTube](https://www.youtube.com/@joyhe4967) · [Facebook](https://www.facebook.com/profile.php?id=61573681877989) · [Instagram](https://www.instagram.com/joyhe2428) · [TikTok](https://www.tiktok.com/@joy.he67)
- **Contact & RFQ:** [https://xhy-bearing.com/rfq/](https://xhy-bearing.com/rfq/) · `info@xhy-parts.com` · WhatsApp `+86 15221008360`

---

## Trademarks & License

- All third-party brand, series, and equipment names (including Komatsu, Caterpillar/CAT, SKF, FAG, INA, NSK, NTN, TIMKEN, THK, HIWIN, Viton, KTR, Ringfeder, Tollok, MAV, SIT) remain the property of their respective owners and are used solely for technical cross-reference context.
- Reference tables and JSON datasets are published under **CC BY 4.0** — feel free to reuse or cite with attribution to **XHY Bearing (`https://xhy-bearing.com/`)**.
