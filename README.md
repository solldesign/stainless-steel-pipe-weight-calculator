# ASTM A554 & A312 Stainless Steel Pipe & Tube Weight Calculator + Open Dataset

Open-source, machine-readable theoretical weight tables, chemical composition matrices, and a zero-dependency browser calculator for **welded stainless steel pipes and tubes** compliant with **ASTM A554**, **ASTM A312 / ASME B36.19M**, and **EN 10296-2**.

Maintained by the engineering team at **[Sanon Inox (Guangdong Sanon Metal Products Co., Ltd.)](https://www.sanonsteel.com/?utm_source=github&utm_medium=readme&utm_campaign=pipe_calculator)**.

## Included Files

| File | Description |
| :--- | :--- |
| `astm-a554-weights.csv` | Round (12.7–114.3 mm OD), Square (15×15–100×100 mm), and Rectangular (20×10–100×50 mm) welded stainless steel tube theoretical weights across 304, 316L, and 430 (kg/m, 6m piece weight, and lb/ft). |
| `astm-a312-schedule-weights.csv` | NPS 1/2" to 8" stainless steel welded pipe dimensions and weights for SCH 5S, SCH 10S, and SCH 40S. |
| `grades-201-304-316l-430.json` | Chemical composition, density, approximate PREN, and corrosion suitability matrix for grades 201, 304 (1.4301), 316L (1.4404), and 430 (1.4016). |
| `index.html` | Standalone client-side Stainless Steel Pipe & Tube Weight Calculator (deploy directly via GitHub Pages). |

## Core Weight Formulas

- **Round Pipe / Tube (`kg/m`)**: `W = (OD - t) × t × π × ρ / 1000`
- **Square / Rectangular Tube (`kg/m`)**: `W = (2 × (A + B) - π × t) × t × ρ / 1000`
- **Default Density (`ρ`)**: `7.93 g/cm³` (304 / 201), `7.98 g/cm³` (316 / 316L), `7.75 g/cm³` (430)

## Technical Reference Links

- [ASTM A554 Round Stainless Steel Tubing Specifications](https://www.sanonsteel.com/materials/round-stainless-steel-tubing/?utm_source=github&utm_medium=readme&utm_campaign=pipe_calculator)
- [316 & 316L Coastal Corrosion Technical FAQs](https://www.sanonsteel.com/316-stainless-steel-faqs/?utm_source=github&utm_medium=readme&utm_campaign=pipe_calculator)
- [PMI & Quality Assurance Testing Workflow (EN 10204 3.1 MTC)](https://www.sanonsteel.com/quality-assurance-testing/?utm_source=github&utm_medium=readme&utm_campaign=pipe_calculator)
- [ISPM 15 Export Packaging & Mixed-FCL Loading Reference](https://www.sanonsteel.com/packaging-export-logistics/?utm_source=github&utm_medium=readme&utm_campaign=pipe_calculator)

## License

MIT License — free to reuse in procurement spreadsheets, CAD scripts, and engineering tools with attribution.
