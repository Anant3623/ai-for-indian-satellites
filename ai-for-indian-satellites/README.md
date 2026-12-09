# AI for Indian Satellites

An interactive, source-backed knowledge product that shows where AI is genuinely used on Indian satellite data, who benefits, and how to tell proven uses from hype.

Built by **Anant Kumar** (B.Tech ECE, Delhi Technological University) as the final project of the **Agnirva AI Internship Program** (AI track, 8 weeks, 2026), recognised under AICTE NEAT 5.0.

![Preview](preview.png)

## Key finding

Documented AI in Indian satellite systems is used mostly **on the ground**, in Earth-observation image analysis (crop forecasting, land-use mapping, flood mapping), and not in autonomy on board the satellite. This is a reasoned inference from public ISRO, NRSC and MNCFC sources, not an official ISRO statement.

## Features

- **Satellite tile simulator:** one area seen as clear optical, optical under monsoon cloud, SAR radar, NDVI, an AI land-cover map, and an AI flood map made by change detection. Hover over any pixel to read it.
- **Use-case explainer:** crop forecasting (FASAL / MNCFC), land-use mapping (NRSC), flood mapping (EOS-04 SAR) and weather monitoring (INSAT-3D/3DR via MOSDAC), with facts and interpretation labelled separately.
- **Stakeholder value guide:** who benefits from each use case, and how.
- **Claim checker:** judge 8 claims against three quality rules (named source, no absolute language, no implied endorsement).
- **NDVI calculator:** sliders for NIR and red reflectance, with the full calculation shown.
- **8-week journey and bilingual (English/Hindi) glossary.**

## How the project was built

| Week | Role | Output |
| --- | --- | --- |
| 1 | Orientation | Onboarding |
| 2 | Business Analyst | Business Requirements Document (BRD) |
| 3 | Research Analyst | Research and Landscape Document (RLD) |
| 4 | Quality Analyst | Validation and Quality Requirements Document (VQRD) |
| 5 | Product Analyst | Product Requirements Document (PRD) |
| 6 | Stakeholder Communication Associate | Stakeholder Communication and Reporting Plan (SCRP) |
| 7 | Knowledge Operations Associate | Localisation and Accessibility Action Plan (LAAP) |
| 8 | Project Report Author | Final project report |

This website is a working version of the plan described in those documents.

## Run it

It is a single HTML file with no build step. Open `index.html` in any browser, or view it live through GitHub Pages.

## Note

The satellite tile is an illustrative simulation generated in the browser, not real satellite data. This is an independent student project built from public sources and is not affiliated with or endorsed by ISRO, NRSC, SAC, IMD or MNCFC.

## Sources

- [ISRO: EO applications, Agriculture and Soil](https://www.isro.gov.in/AgricultureandSoil.html)
- [PIB: FASAL and CHAMAN crop forecasting](https://pib.gov.in/PressReleasePage.aspx?PRID=1741940)
- [NRSC: Land Use / Land Cover applications](https://www.nrsc.gov.in/EO_LULC_Application/page_1)
- [NRSC: Near Real Time Flood Inundation Mapping](https://www.nrsc.gov.in/sites/default/files/pdf/RD_Activities/Applications/11.pdf)
- [NRSC: RISAT-1A (EOS-04) flood mapping, 2022](https://www.nrsc.gov.in/sites/default/files/pdf/DMSP/EOS4-BROCHURE_Flood_Mapping.pdf)
- [MOSDAC, SAC](https://www.mosdac.gov.in) · [Bhuvan, NRSC](https://bhuvan.nrsc.gov.in) · [IMD](https://mausam.imd.gov.in)
