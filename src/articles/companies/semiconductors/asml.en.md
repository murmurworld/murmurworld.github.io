---
title: "ASML"
description: "ASML supplies machines that project circuit patterns onto silicon wafers, along with upgrades and service for installed systems. Chipmakers buy lithography systems to equip fabrication lines, then pay for parts, servicing or upgrades over the installed fleet's life."
study:
  question: Can an existing fab pay ASML without buying another scanner?
  answer: A lithography scanner uses light to print patterns on wafers, and fabs maintain and upgrade these machines over many years. ASML reported about €8.2 billion of installed base management sales in 2025, distinguishing service and upgrades from new system sales.
  source: https://ourbrand.asml.com/m/1a5a2a9d0491701c/original/2026_01_28-Presentation-ASML-Press-Conference-Q4FY2025_FINAL.pdf
---

ASML supplies machines that project circuit patterns onto silicon wafers, along with upgrades and service for installed systems.

| Basic information | Details |
| --- | --- |
| Principal office | Veldhoven |
| Operations | System assembly, research and support at customer fabs worldwide |
| Listing and symbol | Euronext Amsterdam and Nasdaq · ASML |
| Annual reporting date | 2025-12-31 |
| Annual consolidated revenue | 2025-12-31 · 32.667 EUR billion |
| Fiscal year-to-date consolidated revenue | 2026-01-01 – 2026-09-27 · 29.755 EUR billion |
| Shares outstanding | 385,417,665 · 2025-12-31 · [Filing](https://www.sec.gov/Archives/edgar/data/937966/000162828026011378/asml-20251231.htm) |
| Shares issued | Common Stock 385,417,665 · 2025-12-31 · [Filing](https://www.sec.gov/Archives/edgar/data/937966/000162828026011378/asml-20251231.htm) |
| Filing | [20-F](https://www.sec.gov/Archives/edgar/data/937966/000162828026011378/asml-20251231.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| EUV lithography | Extreme-ultraviolet light projects very fine circuit patterns onto a wafer. Different process layers require different exposures. |
| DUV lithography | Deep-ultraviolet tools print many other layers and serve both advanced and mature processes. One chip may use DUV and EUV steps. |
| Installed systems and process control | Service, spares, upgrades, metrology, inspection and computational lithography help customers maintain and tune equipment already in the fab. |

| Reporting period | Company operating update |
| --- | --- |
| 2026 Q3 | Installed Base Management generated EUR 3.29 billion from services and upgrades for customers’ installed machines. [Company results or filing](https://www.sec.gov/Archives/edgar/data/937966/000162828026065813/pressreleasefinancialresul.htm) |

## Product deep dive

This section draws on public company materials reviewed on 2026-11-29. Values marked `calculated` are calculations.

### Lithography systems

**In brief.** Lithography systems use light to print circuit patterns onto a wafer.

**How it works.** A chip is built up in layers. At each layer, the lithography system transfers a pattern onto the wafer’s light-sensitive coating, called photoresist. The equation below describes the smallest feature it can print.

> Minimum feature size = k1 × wavelength ÷ numerical aperture

- **Wavelength.** Shorter wavelengths print smaller features.
- **Numerical aperture (NA).** This measures how much light the optics gather. A higher NA resolves smaller features.
- **k1.** This factor depends on the process. Its physical limit is 0.25.

To print smaller features, shorten the wavelength, increase the NA, or bring k1 closer to its limit.

**Figures**

| System generation | Light source | Wavelength | NA | Resolution stated by ASML | k1 `calculated` |
| --- | --- | --- | --- | --- | --- |
| i-line | Ultraviolet light | 365 nm | Not disclosed | Down to 220 nm | — |
| DUV · KrF | Krypton fluoride laser | 248 nm | Not disclosed | Not disclosed | — |
| DUV · ArF immersion | Argon fluoride laser | 193 nm | 1.35 | 38 nm | 0.27 |
| EUV · NXE | Tin plasma | 13.5 nm | 0.33 | 13 nm | 0.32 |
| EUV · EXE (High NA) | Tin plasma | 13.5 nm | 0.55 | 8 nm | 0.33 |

- Immersion lithography puts a layer of water between the lens and the wafer. Without it, the numerical aperture cannot exceed 1. ASML developed the technique in 2003.
- EUV uses a lower numerical aperture than DUV, yet its wavelength is less than one-fourteenth as long. That lets EUV print finer features.

**What makes it difficult**

- **Light source.** The system fires molten tin droplets about 25 μm across at 70 m/s. A weaker laser pulse flattens each droplet, then a stronger one turns it into plasma. The cycle repeats 50,000 times per second.
- **Optics.** Most materials absorb EUV light, so the system uses mirrors in a vacuum. The mirrors have more than 100 layers. The largest is 1 m across.
- **Development.** ASML says that, over time, it and its partners and suppliers were the only ones still pursuing EUV because of the technical difficulty and cost.

### Installed Base Management

**In brief.** This business covers maintenance and upgrades for equipment ASML has already sold.

**How it works.** Fabs use their lithography systems for years after installation. ASML provides service and upgrades throughout that time. That work can generate revenue in a quarter with zero new system sales.

### Where it fits in chipmaking

Design → **lithography (ASML)** → etching and deposition ([Lam Research](/en/blog/companies/semiconductors/lam-research/), [Applied Materials](/en/blog/companies/semiconductors/applied-materials/)) → inspection and metrology ([KLA](/en/blog/companies/semiconductors/kla/)) → packaging

A single fab uses both types of equipment. It prints the most intricate layers with EUV and the remaining layers with DUV.

### How it makes money

| Revenue stream | What customers pay for | Figures in this guide |
| --- | --- | --- |
| New systems | Each system | Included in €32.667 billion of annual consolidated revenue |
| Installed Base Management | Service contracts and upgrades | About €8.2 billion in 2025 and €3.29 billion in Q3 2026 |

### How to read the figures

| Metric | What it measures | What to keep in mind |
| --- | --- | --- |
| Largest customer’s share | 23.9% of net sales in 2025. The two largest accounted for 38.0% combined. | ASML gives the percentages and keeps the customer names confidential. |
| Installed Base Management revenue | Revenue from equipment already in use | Upgrade sales make it uneven from quarter to quarter. |
| Resolution | The finest feature the system can print in one exposure | Process node names follow a different convention. |

### What the filings leave open

- Which customers bought which systems and how many.
- The price of an individual system. Dividing sales by the number of systems gives only an average for each system category.

### Check your understanding

1. If NA rises from 0.33 to 0.55 and k1 stays the same, how much does the feature size shrink? The new size is 0.33 ÷ 0.55 = 0.6 times the old size, a reduction of 40% `calculated`. This is close to the drop from 13 nm to 8 nm in the table.
2. EUV has about one-quarter of the NA of ArF immersion. Why can it print finer features? Its wavelength is smaller by a factor of 193 ÷ 13.5 = 14.3 `calculated`, while its NA is smaller by a factor of 1.35 ÷ 0.33 = 4.1 `calculated`. The shorter wavelength more than offsets the lower NA.
3. What annual revenue would ASML record if it repeated its Q3 2026 Installed Base Management sales for four quarters? €3.29 billion × 4 = €13.16 billion `calculated`. When comparing that with about €8.2 billion in 2025, remember that upgrade sales vary from quarter to quarter.

### Sources for this section

- [ASML · Rayleigh criterion](https://www.asml.com/en/technology/lithography-principles/rayleigh-criterion)
- [ASML · Light and lasers](https://www.asml.com/en/technology/lithography-principles/light-and-lasers)
- [ASML · Lenses and mirrors](https://www.asml.com/en/technology/lithography-principles/lenses-and-mirrors)
- [ASML · EUV lithography systems](https://www.asml.com/en/products/euv-lithography-systems)
- [ASML · DUV lithography systems](https://www.asml.com/en/products/duv-lithography-systems)

## Who buys it

Chipmakers buy lithography systems to equip fabrication lines, then pay for parts, servicing or upgrades over the installed fleet's life.

ASML’s largest customer generated 23.9% of 2025 net sales. The two largest together accounted for 38.0%. The disclosure does not identify them. [Customer and distribution disclosures](https://ourbrand.asml.com/m/71076aaad607de4d/original/asml-2025-annual-report-based-on-us-gaap.pdf)

### Revenue by geography

| EUR billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| JP | 0.614 | 1.156 | 1.421 |
| KR | 6.949 | 6.409 | 8.16 |
| SG | 0.282 | 0.285 | 0.608 |
| TW | 8.075 | 4.354 | 8.338 |
| CN | 7.252 | 10.195 | 9.52 |
| Rest Of Asia | 0.004 | 0.004 | 0.003 |
| NL | 0.025 | 0.017 | 0.005 |
| Rest Of Europe And Middle East | 1.207 | 1.322 | 0.524 |
| US | 3.151 | 4.522 | 4.089 |

[20-F](https://www.sec.gov/Archives/edgar/data/937966/000162828026011378/asml-20251231.htm)

## The numbers

### Annual consolidated results

| EUR billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Revenue | 27.558 | 28.263 | 32.667 |
| Operating income | 9.042 | 9.023 | 11.301 |
| Operating margin (calculated) | 32.8% | 31.9% | 34.6% |
| Net income attributable to the parent | 7.839 | 7.572 | 9.609 |

### Revenue by product or service

| EUR billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Product | 21.939 | 21.769 | 24.474 |
| Service And Field Options | 5.62 | 6.494 | 8.193 |
| EXE | — | 0.465 | 1.157 |
| NXE | 9.124 | 7.856 | 10.446 |
| Arf Immersion | 9.017 | 9.667 | 10.311 |
| Arf Dry | 0.78 | 0.774 | 0.427 |
| Krf | 2.203 | 1.991 | 1.001 |
| Iline | 0.278 | 0.369 | 0.307 |
| Metrology And Inspection | 0.536 | 0.645 | 0.825 |

[20-F](https://www.sec.gov/Archives/edgar/data/937966/000162828026011378/asml-20251231.htm)

### Consolidated results for individual quarters

| EUR billion | 2025-09-28 | 2026-09-27 |
| --- | --- | --- |
| Revenue | 7.516 | 11.662 |
| Operating income | 2.468 | 5.173 |
| Operating margin (calculated) | 32.8% | 44.4% |
| Net income attributable to the parent | 2.124 | 4.96 |

### Annual consolidated cash flow

| EUR billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Cash from operations | 5.443 | 11.166 | 12.659 |
| Purchases of property, plant and equipment | 2.156 | 2.067 | 1.574 |
| Share repurchases | 1 | 0.5 | 5.95 |
| Cash dividends | 2.348 | 2.453 | 2.55 |

### Consolidated year-to-date comparison

| EUR billion | 2025-01-01 – 2025-09-28 | 2026-01-01 – 2026-09-27 |
| --- | --- | --- |
| Revenue | 22.949 | 29.755 |
| Operating income | 7.87 | 11.787 |
| Net income attributable to the parent | 6.77 | 10.635 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### Lithography prints the pattern
ASML tools use light to project a circuit pattern onto a light-sensitive coating on the wafer. Chip fabs repeat this step across multiple layers.

### Deposition and etching add and remove material
[Applied Materials](/en/blog/companies/semiconductors/applied-materials/) and [Lam Research](/en/blog/companies/semiconductors/lam-research/) sell tools that lay thin films on the wafer or remove material to form the intended pattern.

### Inspection and measurement check the work
[KLA](/en/blog/companies/semiconductors/kla/) sells tools that find defects during fabrication and measure whether printed circuit features match the intended dimensions.

## Where to look in the filing

- **20-F, Item 4** · Business and operating footprint
- **Item 5** · Operating and financial results
- **Consolidated notes** · Geographic and product disclosures
- **6-K** · Each table in the interim release gives its reporting period

## Sources

- [20-F](https://www.sec.gov/Archives/edgar/data/937966/000162828026011378/asml-20251231.htm) · 2026-02-25
- [Interim results](https://live.euronext.com/sites/default/files/company_press_releases/attachments/2026/10/14/cpr01_notified_Financial%20statements%20US%20GAAP%20Q3%202026.pdf) · 2026-10-14
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/937966/000162828026065813/pressreleasefinancialresul.htm) · 2026-10-14
- [Customer and distribution disclosures](https://ourbrand.asml.com/m/71076aaad607de4d/original/asml-2025-annual-report-based-on-us-gaap.pdf)
- [20-F](https://www.sec.gov/Archives/edgar/data/937966/000162828026011378/0001628280-26-011378-index.htm) · 2026-02-25
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000937966.json)

Original sources checked November 26, 2026 · [1](https://www.sec.gov/Archives/edgar/data/937966/000162828026011378/asml-20251231.htm) · [2](https://www.sec.gov/Archives/edgar/data/937966/000162828026065813/pressreleasefinancialresul.htm)
