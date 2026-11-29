---
title: "KLA"
description: "KLA supplies tools that find wafer defects and measure features during production so a fab can detect process problems. Semiconductor and electronics manufacturers buy tools to detect defects, measure features and manage yields."
study:
  question: How can finding defects help a fab make more usable chips?
  answer: KLA’s inspection tools locate recurring defects and help characterize them across a wafer. Process engineers can use those patterns to correct the manufacturing step responsible, potentially increasing the number of good chips from the same number of wafers.
  source: https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm
---

KLA supplies tools that find wafer defects and measure features during production so a fab can detect process problems.

| Basic information | Details |
| --- | --- |
| Principal office | Milpitas, California |
| Operations | Process-control equipment development, manufacturing and field service |
| Listing and symbol | Nasdaq · KLAC |
| Reported business lines | Semiconductor Process Control · PCB and Component Inspection · Specialty Semiconductor Process · Corporate and Reconciling Items |
| Annual reporting date | 2026-06-30 |
| Annual consolidated revenue | 2026-06-30 · 13.579 USD billion |
| Fiscal year-to-date consolidated revenue | 2026-07-01 – 2026-09-30 · 4.136 USD billion |
| Shares issued | 2,816,579,000 · 2026-06-30 · [Filing](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm) |
| Shares outstanding | 1,302,962,435 · 2026-10-26 · [Filing](https://www.sec.gov/Archives/edgar/data/319201/000031920126000034/0000319201-26-000034-index.htm) |
| Filing | [10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Wafer and reticle inspection | Inspection systems scan patterned or bare wafers and masks so a fab can locate defects before processing more material. |
| Metrology and process control | Metrology measures features such as dimensions or alignment. Specialty semiconductor processes, printed circuit boards and component inspection are additional activities. |
| Services | Service contracts, replacement parts and upgrades support installed inspection and measurement instruments. |

| Reporting period | Company operating update |
| --- | --- |
| FY2027 Q1 | China accounted for 34.5% of revenue by geography, compared with 39.5% a year earlier. [Company results or filing](https://www.sec.gov/Archives/edgar/data/319201/000031920126000032/exhibit991earningsrelease0.htm) |

## Product deep dive

This section draws on public company materials reviewed on 2026-11-29. Values marked `calculated` are calculations.

### Inspection equipment

**In brief.** Inspection tools find particles and pattern defects on a wafer, then report their location and type.

**How it works.** One of KLA’s main optical inspection systems uses broadband plasma (BBP). A laser ignites a plasma, a state in which gas contains ions and free electrons. The plasma produces bright light across a range of wavelengths. As the tool scans the wafer, sensors collect images in the reflected light.

The system finds defects by comparison. It takes an image at a given point on one die and compares it with the same point on a neighboring die. Pixels that differ from their surroundings are potential defects. The tool can detect a defect without resolving its shape, even when the wavelength is 20 times the defect size and the pixel is more than twice that size.

Electron-beam tools use electrons to form an image. Their high resolution makes them useful for defect review, where a tool re-images and classifies a defect already found by optical inspection. Other electron-beam tools detect tiny defects directly, including ones deep inside a feature.

**Figures**

| Method | What it uses | What it does | KLA product families |
| --- | --- | --- | --- |
| Optical · Broadband plasma | Light across multiple wavelengths | Rapidly inspects the full patterned wafer | 39xx, 29xx |
| Optical · Laser scanning | Laser light | Monitors defects in high-volume production | Voyager, Puma |
| Optical · Unpatterned wafers | Deep ultraviolet (DUV) laser | Checks equipment, processes, and materials | Surfscan |
| Electron-beam inspection | Electrons | Finds small defects and ones in deep, narrow features | eSL10 |
| Electron-beam review | Electrons | Makes high-resolution images for classifying defects | eDR7xxx, eDRX1 |

**What makes it difficult**

- **Speed and sensitivity.** A defect can appear anywhere on the wafer, so the system has to search the whole surface for nanoscale defects at production speed.
- **False signals.** Variations in the pattern or process can look like defects. An algorithm filters out that noise.
- **Computing load.** An imaging computer with custom GPUs analyzes the images in real time.

### Metrology equipment

**In brief.** Metrology measures circuit widths, film thicknesses, and how closely patterns line up from layer to layer.

**How it works.** Inspection tells the fab whether there is a defect. Metrology tells it how large or small a feature is. If a measurement is off target, the fab can adjust the process settings.

| Measurement | What it means | Methods and product families |
| --- | --- | --- |
| Overlay | The misalignment between patterns on adjacent layers | Imaging (Archer) and light scattering (ATL) |
| Dimensions and 3D shape | Critical dimension (CD), sidewall angle, and etch depth | Optical (SpectraShape) and X-ray (Axion) |
| Film thickness | Film thickness, refractive index, and stress | Spectroscopic ellipsometry using light across a broad range of wavelengths (SpectraFilm, Aleris) |
| Wafer shape | Warp and flatness, including warp after deposition in 3D NAND with 96 layers or more | Systems that measure wafer-wide shape and geometry on both surfaces (PWG) |

**What makes it difficult**

- **Deep structures.** Seeing inside deep features in 3D NAND and DRAM is difficult. Preparing a cross-section for electron microscopy takes time. X-ray metrology measures the structure without cutting the wafer.
- **Precision.** The newest film-thickness systems can measure variations smaller than an angstrom. One angstrom is 0.1 nm.

### Other products

- **Reticle inspection.** A reticle, or mask, carries the original circuit pattern used in lithography. A defect on it can print repeatedly on every die on the wafer. Both reticle makers and chip fabs use these inspection systems.
- **Software.** Collects inspection and metrology data to classify defects and calculate process corrections.
- **Specialty semiconductor process tools.** Deposition and etching systems for fabs that make microelectromechanical systems (MEMS) and power semiconductors.
- **PCB and component inspection.** Checks printed circuit boards (PCBs) and packaged chips.

### Where it fits in chipmaking

Design → lithography ([ASML](/en/blog/companies/semiconductors/asml/)) → etching and deposition ([Lam Research](/en/blog/companies/semiconductors/lam-research/), [Applied Materials](/en/blog/companies/semiconductors/applied-materials/)) → **inspection and metrology (KLA)** → packaging

Inspection and metrology occupy one place in the diagram and recur throughout the factory. KLA says advanced chips go through hundreds of repetitions of deposition, patterning, etching, heat treatment, inspection, and measurement.

> Overall yield = yield at step 1 × yield at step 2 × … × yield at the final step

Yield is the share of chips that work. Small losses at each step compound as the number of steps grows. Inspection and metrology help the fab see early where the process went off course. With an advanced fab costing well over $10 billion to build, how quickly it improves yield has a major effect on profitability.

### How it makes money

| Revenue stream | What customers pay for | Figures for the fiscal year ended 2026-06-30 |
| --- | --- | --- |
| Products | Each system, plus software licenses | $10.454 billion, including $6.631 billion in wafer inspection and $2.707 billion in patterning |
| Services | Maintenance contracts and spare parts | $3.126 billion |

KLA recognizes product revenue at the point when control passes to the customer. It recognizes maintenance contract revenue over the contract term. It also allocates part of the system price to the standard 12-month warranty and recognizes that amount over the warranty period.

### How to read the figures

| Metric | What it measures | What to keep in mind |
| --- | --- | --- |
| Service share | About 23% of total revenue in fiscal 2026 | It follows the installed base, utilization, and contract renewal rates. |
| Backlog | $7.86 billion on 2025-06-30 and $12.57 billion on 2026-06-30 | KLA says the backlog is a poor guide to when revenue will be recognized. Orders may change, slip, or be canceled. |
| Largest customer’s share | About 19% in each of fiscal 2026 and fiscal 2025 | TSMC is the only customer listed in the table of customers above 10%. |
| Wafer inspection and patterning revenue | Categories the Form 10-K uses to break out product sales | The filing does not say which equipment is included in patterning. |

### What the filings leave open

- Separate sales totals for optical inspection and electron-beam inspection.
- How patterning revenue divides between metrology and reticle inspection.
- The price of an individual system.

### Check your understanding

1. What share of the $13.579 billion in revenue for the fiscal year ended 2026-06-30 came from services? 3.126 ÷ 13.579 = 23.0% `calculated`. That matches the Form 10-K’s “approximately 23%.”
2. What share of product revenue came from wafer inspection and patterning? Wafer inspection: 6.631 ÷ 10.454 = 63.4% `calculated`. Patterning: 2.707 ÷ 10.454 = 25.9% `calculated`.
3. How large was the $12.57 billion backlog on 2026-06-30 compared with that year’s revenue and the $7.86 billion backlog one year earlier? It was 12.57 ÷ 13.579 = 0.93 times annual revenue `calculated` and 12.57 ÷ 7.86 = 1.60 times the earlier backlog `calculated`.

### Sources for this section

- [KLA · Fiscal 2026 Form 10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)
- [KLA · Defect inspection and review](https://www.kla.com/products/chip-manufacturing/defect-inspection-review)
- [KLA · Metrology](https://www.kla.com/products/chip-manufacturing/metrology)
- [KLA · Reticle qualification](https://www.kla.com/products/reticle-qualification)
- [KLA · Broadband plasma inspection technology](https://www.kla.com/advance/innovation/klas-legacy-of-broadband-plasma-products-lights-the-way-for-future-innovations)

## Who buys it

Semiconductor and electronics manufacturers buy tools to detect defects, measure features and manage yields.

TSMC accounted for about 19% of KLA’s total revenue in both FY2026 and FY2025 and about 13% in FY2024. Most of that business was in Semiconductor Process Control. [FY2026 Form 10-K, business description and Note 17](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)

### Revenue by geography

| USD billion | 2024-06-30 | 2025-06-30 | 2026-06-30 |
| --- | --- | --- | --- |
| CN | 4.197 | 4.043 | 4.048 |
| TW | 1.738 | 3.205 | 3.644 |
| KR | 0.907 | 1.453 | 1.834 |
| North America | 1.071 | 1.362 | 1.757 |
| JP | 0.963 | 1.133 | 0.915 |
| Europe And Israel | 0.54 | 0.574 | 0.727 |
| Rest Of Asia | 0.396 | 0.386 | 0.654 |

[10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)

## The numbers

### Annual consolidated results

| USD billion | 2024-06-30 | 2025-06-30 | 2026-06-30 |
| --- | --- | --- | --- |
| Revenue | 9.812 | 12.156 | 13.579 |
| Net income attributable to the parent | 2.762 | 4.062 | 4.831 |

### Reported business lines

| USD billion | 2024-06-30 | 2025-06-30 | 2026-06-30 |
| --- | --- | --- | --- |
| Semiconductor Process Control | 8.734 | 10.947 | 12.245 |
| PCB and Component Inspection | 0.552 | 0.622 | 0.75 |
| Specialty Semiconductor Process | 0.529 | 0.587 | 0.584 |
| Corporate and Reconciling Items | -0.003 | 0 | 0 |

### Products and services

| USD billion | 2024-06-30 | 2025-06-30 | 2026-06-30 |
| --- | --- | --- | --- |
| Product | 7.483 | 9.473 | 10.454 |
| Wafer Inspection | 4.333 | 6.199 | 6.631 |
| Patterning | 2.054 | 2.196 | 2.707 |
| Specialty Semiconductor Process | 0.471 | 0.517 | 0.503 |
| PCB and Component Inspection | 0.291 | 0.356 | 0.46 |
| Other Revenue | 0.333 | 0.205 | 0.153 |
| Service | 2.33 | 2.683 | 3.126 |

Patterning is a product revenue category in the filing. The table does not give a separate revenue figure for metrology tools that measure dimensions or overlay. [FY2026 Form 10-K, revenue by product](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)

### Consolidated results for individual quarters

| USD billion | 2025-06-30 | 2025-09-30 | 2025-12-31 | 2026-03-31 | 2026-06-30 | 2026-09-30 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 3.175* | 3.21 | 3.297 | 3.415 | 3.658* | 4.136 |
| Net income attributable to the parent | 1.203* | 1.121 | 1.146 | 1.201 | 1.363* | 1.549 |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2024-06-30 | 2025-06-30 | 2026-06-30 |
| --- | --- | --- | --- |
| Cash from operations | 3.309 | 4.082 | 4.143 |
| Purchases of property, plant and equipment | 0.277 | 0.335 | 0.376 |
| Share repurchases | 1.736 | 2.15 | 2.29 |
| Cash dividends | 0.773 | 0.905 | 1.058 |

### Consolidated year-to-date comparison

| USD billion | 2025-07-01 – 2025-09-30 | 2026-07-01 – 2026-09-30 |
| --- | --- | --- |
| Revenue | 3.21 | 4.136 |
| Net income attributable to the parent | 1.121 | 1.549 |
| Cash from operations | 1.162 | 1.531 |
| Purchases of property, plant and equipment | 0.096 | 0.195 |
| Share repurchases | 0.545 | 0.936 |
| Cash dividends | 0.254 | 0.305 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### Inspection and measurement
KLA tools check wafers for defects and measure whether circuit features match their intended dimensions. KLA identifies [TSMC](/en/blog/companies/semiconductors/tsmc/) as a customer accounting for more than 10% of its revenue. · [KLA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)

### The tools that form the circuits
[ASML](/en/blog/companies/semiconductors/asml/) equipment projects circuit patterns with light. [Applied Materials](/en/blog/companies/semiconductors/applied-materials/) and [Lam Research](/en/blog/companies/semiconductors/lam-research/) sell tools that add or etch thin films. Fabs inspect and measure wafers as they move through those stages.

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm) · 2026-08-06
- [10-Q](https://www.sec.gov/Archives/edgar/data/319201/000031920126000034/0000319201-26-000034-index.htm) · 2026-10-29
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/319201/000031920126000032/exhibit991earningsrelease0.htm) · 2026-10-28
- [10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/0000319201-26-000027-index.htm) · 2026-08-06
- [10-Q](https://www.sec.gov/Archives/edgar/data/319201/000031920126000008/0000319201-26-000008-index.htm) · 2026-01-30
- [10-Q](https://www.sec.gov/Archives/edgar/data/319201/000031920126000016/0000319201-26-000016-index.htm) · 2026-04-30
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000319201.json)

Original sources checked November 26, 2026 · [1](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm) · [2](https://www.sec.gov/Archives/edgar/data/319201/000031920126000032/exhibit991earningsrelease0.htm)
