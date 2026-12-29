# ASTM A554 & A312 Stainless Steel Pipe & Tube Weight Calculator + Open Dataset

[![Live Calculator](https://img.shields.io/badge/Live_Calculator-GitHub_Pages-0F4C81?style=flat-square)](https://solldesign.github.io/stainless-steel-pipe-weight-calculator/)
[![License: MIT](https://img.shields.io/badge/License-MIT-111111?style=flat-square)](./LICENSE)
[![Standards](https://img.shields.io/badge/Standards-ASTM_A554_%7C_A312_%7C_EN_10296--2-52525B?style=flat-square)](https://www.sanonsteel.com/materials/round-stainless-steel-tubing/)

Engineer-grade, zero-dependency calculator and machine-readable dataset for **high-frequency welded stainless steel pipes and tubes** compliant with **ASTM A554**, **ASTM A312 / ASME B36.19M**, and **EN 10296-2**.

- **Live Web Tool (GitHub Pages)**: [https://solldesign.github.io/stainless-steel-pipe-weight-calculator/](https://solldesign.github.io/stainless-steel-pipe-weight-calculator/)
- **Maintained By**: [Sanon Inox — Welded Stainless Steel Pipe & Tube Manufacturer](https://www.sanonsteel.com/) (Guangdong Sanon Metal Products Co., Ltd., ISO 9001 `39326Q00934R101` & CIDB `CIDBH 04111`)

## Key Engineering Capabilities

- **Exact Welded Tube Geometry**: Theoretical weight (`kg/m`, `lb/ft`), **Inner Diameter (ID)** for spigot/fitting clearance, and **Mother Coil Slit Strip Width** for HF welded roll-forming.
- **BWG Gauge + Metric/Imperial Inputs**: Instant BWG (10–22 GA) wall thickness conversion and ASTM A554 (`±10%`) / ASTM A312 (`-12.5%`) tolerance band calculation.
- **Real-World FCL Container Physics**: Automatically checks **20' GP internal length limit (5.89 m)** — alerting when `6.0 m` tubing requires `40' GP` or `5.8 m` cut length — and evaluates **both weight (MT) and bundled volume (m³)** bottlenecks.
- **Factory-Quotable BOM & RFQ Builder**: Includes Grade (Stocked `201/304/316/316L/430` + Custom `304L/321/2205`), Surface Finish (`#4 Satin`, `8K Mirror`, `BA`, `2B`, `PVD`), Standard (`ASTM A554/A312/EN 10296-2`), one-click CSV export, and RFQ clipboard copy.

## Repository Contents

| File | Description |
| :--- | :--- |
| `index.html` | Standalone interactive calculator, BWG converter, FCL weight/volume estimator, BOM builder, and clickable ASTM A554 / A312 / Grades tables. |
| `astm-a554-weights.csv` | 190 rows covering Round (12.7–114.3 mm), Square (15×15–100×100 mm), and Rectangular (20×10–100×50 mm) welded tubes with slit strip width & weights across 304, 316L, and 430. |
| `astm-a312-schedule-weights.csv` | 56 rows covering ASME B36.19M / ASTM A312 NPS 1/2" to 12" across **SCH 5S, 10S, 40S, and 80S** with exact ID and weights. |
| `grades-201-304-316l-430.json` | Chemical composition, density, mechanical minimums, PREN, and coastal suitability matrix for stocked (`201, 304, 316, 316L, 430`) and custom (`304L, 321, 2205`) grades. |
| `robots.txt` & `sitemap.xml` | Search engine crawl & indexing configuration for GitHub Pages. |

## Engineering Formulas

- **Round Welded Pipe / Tube (`kg/m`)**: `W = (OD - t) × t × π × ρ / 1000` | `ID = OD - 2t` | `Strip Width ≈ (OD - t) × π`
- **Square & Rectangular Welded Tube (`kg/m`)** *(roll-formed from a round mother tube of circumference `2(A + B)`)*: `W = (2 × (A + B) - π × t) × t × ρ / 1000` | `Strip Width ≈ 2(A + B) - πt`
- **Reference Densities (`ρ`)**: `7.93 g/cm³` (304 / 304L / 201), `7.98 g/cm³` (316 / 316L), `7.75 g/cm³` (430), `7.92 g/cm³` (321), `7.80 g/cm³` (2205 Duplex)

## Technical Reference Links (Sanon Inox)

- [ASTM A554 Round Stainless Steel Tubing Specifications](https://www.sanonsteel.com/materials/round-stainless-steel-tubing/)
- [Modular Frameless Glass & Architectural Railing Systems](https://www.sanonsteel.com/systems/frameless-glass-railing-system/)
- [316 & 316L Coastal Corrosion Technical FAQs](https://www.sanonsteel.com/316-stainless-steel-faqs/)
- [PMI & Quality Assurance Testing (EN 10204 Type 3.1 MTC)](https://www.sanonsteel.com/quality-assurance-testing/)
- [ISO 9001 & CIDB Manufacturing Certificates](https://www.sanonsteel.com/certificates/)
- [ISPM 15 Export Packaging & Mixed-FCL Loading Reference](https://www.sanonsteel.com/packaging-export-logistics/)
- [Wholesale Distributor & Importer Program](https://www.sanonsteel.com/distributor/)

## License

MIT License — free to reuse in procurement spreadsheets, ERP scripts, CAD macros, and engineering tools with attribution.
