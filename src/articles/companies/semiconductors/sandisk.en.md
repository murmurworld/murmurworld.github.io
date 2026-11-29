---
title: "Sandisk"
description: "Turns flash memory into data-center SSDs, embedded storage and removable products such as memory cards. Enterprise storage buyers, device makers and retail customers buy products with different controllers, form factors and support requirements."
study:
  question: How can Sandisk and Kioxia share production and still compete?
  answer: The companies operate joint ventures for NAND flash production in Japan and each takes a share of output. They use that flash in their respective storage products and market those products independently, so shared manufacturing does not imply shared customers.
  source: https://www.sec.gov/Archives/edgar/data/2023554/000162828026057406/sndk-20260703.htm
---

Turns flash memory into data-center SSDs, embedded storage and removable products such as memory cards.

| Basic information | Details |
| --- | --- |
| Principal office | Milpitas, California |
| Operations | Flash development and joint manufacturing ventures with Kioxia in Japan |
| Listing and symbol | Nasdaq · SNDK |
| Reported business lines | Reportable |
| Annual reporting date | 2026-07-03 |
| Annual consolidated revenue | 2026-07-03 · 20.248 USD billion |
| Fiscal year-to-date consolidated revenue | 2026-07-04 – 2026-10-02 · 11.031 USD billion |
| Shares issued | 150,000,000 · 2026-10-02 · [Filing](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068601/sndk-20261002.htm) |
| Shares outstanding | 142,289,365 · 2026-10-26 · [Filing](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068601/sndk-20261002.htm) |
| Filing | [10-K](https://www.sec.gov/Archives/edgar/data/2023554/000162828026057406/sndk-20260703.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Data center SSDs | Flash, a controller and firmware are combined into a drive designed for sustained enterprise workloads. |
| Embedded storage | OEMs integrate flash into phones, PCs and other devices. The drive or embedded package must fit the host device's power and space limits. |
| Consumer storage | Memory cards, USB flash drives and portable SSDs give users removable storage for cameras, computers and other equipment. |

| Reporting period | Company operating update |
| --- | --- |
| FY2027 Q1 | Data-center revenue grew 61% from the previous quarter to USD 4.80 billion. Consumer revenue declined 29% over the same interval. [Company results or filing](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068243/sndkq1-27ex991xpressrelease.htm) |

## Product deep dive

The explanations and figures below are based on public company materials reviewed on November 29, 2026. Figures marked `calculated` are worked out from the data. The explanation of how NAND cells work comes from Kioxia, which develops NAND alongside Sandisk.

### NAND flash

**In brief.** NAND is a memory chip that keeps its data when the power goes off. SSDs, memory cards, and USB flash drives all use it.

**How it works.** A NAND cell stores data by moving electrons into or out of a charge-storage layer surrounded by an insulator. Applying a high voltage to the control gate drives electrons through the insulator and into that layer. They remain trapped there after power is removed.

To read the cell, the chip measures the voltage at which current starts to flow, called the threshold voltage. The more electrons in the storage layer, the higher the threshold voltage. A cell can hold several bits by using different levels of stored charge.

> Number of distinguishable states = 2^N (N is the number of bits per cell)

There are two ways to increase capacity. Store more bits in each cell, or stack more layers of cells vertically.

To build the stack, manufacturers alternate sheet-like electrodes with insulating layers and then etch holes through the stack in a single step. They fill the holes with a charge-storage layer and a pillar electrode. A cell forms at every point where a sheet electrode meets the pillar. Making the cells in all layers at once lowers manufacturing costs.

**Key figures.**

| Cell type | Bits per cell | Distinguishable states |
| --- | --- | --- |
| SLC | 1 | 2 |
| MLC | 2 | 4 |
| TLC | 3 | 8 |
| QLC | 4 | 16 |

As the bit count rises, the threshold voltages sit closer together. Reads and writes have to take more time, and write endurance falls. The trade-off is that each chip holds more data, bringing down the cost per unit of capacity.

| Generation | Layer count | Circuit placement |
| --- | --- | --- |
| 2015 product | 48 layers | Unspecified |
| 2018 product | 96 layers | Unspecified |
| 2020 product | 112 layers | Unspecified |
| 6th generation (2022 product) | 162 layers | The circuits sit below the cells and are made on the same wafer |
| 8th generation | 218 layers | The circuit and cell wafers are made separately and bonded together (CBA) |
| 10th generation | Unspecified | CBA. Production started at Kitakami in July 2026 |

- Sandisk reports more than 50% higher bit density for its 8th generation than for earlier generations.
- A QLC chip built with Sandisk's UltraQLC technology holds 2 Tb.

**Why it is hard to make.**

- Lateral scaling has a limit. Smaller cells store fewer electrons, so even a little leakage can change the data. Kioxia commercialized planar NAND down to 15 nm.
- Deep holes. The process has to etch nanometer-scale holes through more than 200 layers in a single step.
- Different heat requirements. Putting circuits and cells on one wafer means processing temperatures limit how much both can improve. CBA makes them separately and joins them at copper pads.

### SSDs and controllers

**In brief.** An SSD combines NAND chips with a controller and firmware to make a storage drive.

**How it works.** NAND cells wear as they are written to and erased. The controller spreads writes so cells wear evenly, takes bad blocks out of service, and corrects errors. Sandisk gives its QLC SSDs a cache that operates in SLC mode (nCache 4.0). Frequently changed data is written quickly to the cache first and moved to QLC when the device is idle.

**Key figures.**

- The SN670 enterprise SSD holds up to 122.88 TB.
- Sandisk says UltraQLC can support SSDs with 256 TB or more.

### Place in the supply chain

NAND wafer production (Kioxia joint venture at Yokkaichi and Kitakami in Japan) → **SSD, card, and embedded storage production and sales (Sandisk)** → data centers, device manufacturers, and retailers

The two companies develop and manufacture NAND wafers together through their joint ventures. Kioxia describes the ownership split as roughly 50–50. Kioxia owns the factories and handles all production operations.

The joint venture agreement for Yokkaichi runs through December 31, 2034, and the Kitakami agreement ends on the same date. Sandisk will pay Kioxia $1.165 billion for manufacturing services and continued access to supply, in installments from 2026 through 2029. Other sellers of NAND include [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/), [SK hynix](/en/blog/companies/semiconductors/sk-hynix/), and [Micron](/en/blog/companies/semiconductors/micron/).

### How it makes money

| Market | What customers pay for | Reported figures |
| --- | --- | --- |
| Data center | SSDs that go into servers | $5.153 billion in FY2026 and $4.8 billion in Q1 FY2027 |
| Edge | Storage chips and SSDs that go into devices | $12.16 billion in FY2026 |
| Consumer | Memory cards, USB flash drives, and portable SSDs | $2.935 billion in FY2026 |

Sandisk recorded $0.177 billion in capital expenditures in FY2026, equivalent to 0.9% of revenue `calculated`. Cash flowing to the joint ventures appears on a separate line of its cash flow statement.

Flash Ventures is Sandisk's collective name for its joint ventures with Kioxia. In Q1 FY2027, it lent the entities $151 million, or 2.8 times its $0.054 billion in capital expenditures for the quarter `calculated`.

### How to read the metrics

| Metric | What it means | What to watch for |
| --- | --- | --- |
| Revenue by market | Revenue split between data center, edge, and consumer | In Q1 FY2027, data center revenue rose 61% from the preceding quarter while consumer revenue fell 29% |
| Gross margin | The share of revenue left after the cost of revenue | 85.0% in Q1 FY2027 and 84.6% in the preceding quarter |
| Bit growth | Growth in the total capacity, in bits, of the NAND sold | Both companies use this measure when setting targets for supply growth |
| Average selling price (ASP) | Revenue divided by the number of bits shipped | The earnings release identifies changes in ASP as a risk factor |
| Cash flows related to Flash Ventures | Cash Sandisk lends to its joint ventures and receives back | This appears separately from capital expenditures. Sandisk includes these cash flows in adjusted free cash flow |

> Revenue growth = (1 + shipment growth) × (1 + price change) − 1

### What the disclosures leave open

- The names of the two customers that each accounted for 12% of revenue in the quarter ended October 2, 2026.
- The layer count for 10th-generation NAND. The joint announcement marking the start of production does not give a figure.
- The quarterly earnings release does not give figures for bit shipments or average selling price.

### Check your understanding

1. How many states do QLC and TLC have to distinguish? → 2^4 = 16 and 2^3 = 8 `calculated`. QLC holds 4 ÷ 3 = 1.33 times as many bits but requires twice as many states `calculated`.
2. How much did the layer count rise from the 6th to the 8th generation? → The newer stack has 218 ÷ 162 = 1.35 times as many layers `calculated`. That gain is smaller than the reported increase in bit density of more than 50%. Sandisk also says it shrank features horizontally.
3. What share of revenue came from the data center business? → 5.153 ÷ 20.248 = 25.4% in FY2026 `calculated`, and 4.8 ÷ 11.031 = 43.5% in Q1 FY2027 `calculated`.

### Sources for this section

- [Sandisk, what is QLC?](https://www.sandisk.com/topics/ssd/what-is-qlc)
- [Sandisk, UltraQLC technology](https://www.sandisk.com/company/newsroom/our-technology/ultraqlc-ssds-for-ai)
- [Sandisk, extension of the Yokkaichi joint venture agreement with Kioxia (January 29, 2026)](https://www.sandisk.com/company/newsroom/press-releases/2026/2026-01-29-kioxia-and-sandisk-extend-yokkaichi-joint-venture-agreement-through-2034)
- [Sandisk, Q1 FY2027 earnings release (October 29, 2026)](https://www.sandisk.com/company/newsroom/press-releases/2026/2026-10-29-sandisk-reports-fiscal-first-quarter-2027-financial-results)
- [Kioxia, what is NAND flash?](https://www.kioxia.com/en-jp/rd/technology/nand-flash.html)
- [Kioxia, multilevel cell technology](https://www.kioxia.com/en-jp/rd/technology/multi-level-cell.html)
- [Kioxia, BiCS FLASH 3D flash memory](https://www.kioxia.com/en-jp/rd/technology/bics-flash.html)
- [Kioxia, CBA technology](https://www.kioxia.com/en-jp/rd/technology/cba.html)
- [Kioxia and Sandisk, start of 10th-generation production at Kitakami K2 (July 3, 2026)](https://www.kioxia.com/en-jp/about/news/2026/20260703-2.html)
- [Kioxia and Sandisk, investment plans in Japan (August 27, 2026)](https://www.kioxia.com/en-jp/about/news/2026/20260827-3.html)
- [Kioxia Holdings, 2025 corporate strategy meeting transcript (joint venture structure)](https://www.kioxia-holdings.com/content/dam/kioxia-hd/en-jp/ir/event/asset/Kioxia-Corporate-Strategy-Meeting-2025-script-en.pdf)
- [Micron FY2026 Form 10-K (what controllers do)](https://d18rn0p25nwr6d.cloudfront.net/CIK-0000723125/0c98fec7-7a71-4772-886d-de87a788cf60.html)

## Who buys it

Enterprise storage buyers, device makers and retail customers buy products with different controllers, form factors and support requirements.

Two unnamed customers each accounted for 12% of net revenue in the quarter ended October 2, 2026. [10-Q](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068601/sndk-20261002.htm)

### Revenue by geography

| USD billion | 2024-06-28 | 2025-06-27 | 2026-07-03 |
| --- | --- | --- | --- |
| US | 0.933 | 1.447 | 3.714 |
| CN | 2.549 | 2.04 | 4.503 |
| HK | 1.044 | 1.301 | 5.126 |
| Rest Of Asia | 0.917 | 1.116 | 4.612 |
| EMEA | 1.058 | 1.28 | 1.732 |
| Other Geographical | 0.162 | 0.171 | 0.561 |

[10-K](https://www.sec.gov/Archives/edgar/data/2023554/000162828026057406/sndk-20260703.htm)

## The numbers

### Annual consolidated results

| USD billion | 2024-06-28 | 2025-06-27 | 2026-07-03 |
| --- | --- | --- | --- |
| Revenue | 6.663 | 7.355 | 20.248 |
| Operating income | -0.468 | -1.377 | 12.389 |
| Operating margin (calculated) | -7.0% | -18.7% | 61.2% |
| Net income attributable to the parent | -0.672 | -1.641 | 11.433 |

### Reported business lines

| USD billion | 2024-06-28 | 2025-06-27 | 2026-07-03 |
| --- | --- | --- | --- |
| Reportable | 6.663 | 7.355 | 20.248 |

### Products and services

| USD billion | 2024-06-28 | 2025-06-27 | 2026-07-03 |
| --- | --- | --- | --- |
| Edge | 4.069 | 4.127 | 12.16 |
| Datacenter | 0.325 | 0.96 | 5.153 |
| Consumer | 2.269 | 2.268 | 2.935 |

### Consolidated results for individual quarters

| USD billion | 2025-06-27 | 2025-10-03 | 2026-01-02 | 2026-04-03 | 2026-07-03 | 2026-10-02 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 1.901* | 2.308 | 3.025 | 5.95 | 8.965* | 11.031 |
| Operating income | 0.018* | 0.176 | 1.065 | 4.111 | 7.037* | 8.78 |
| Operating margin (calculated) | 0.9% | 7.6% | 35.2% | 69.1% | 78.5% | 79.6% |
| Net income attributable to the parent | -0.023* | 0.112 | 0.803 | 3.615 | 6.903* | 8.101 |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2024-06-28 | 2025-06-27 | 2026-07-03 |
| --- | --- | --- | --- |
| Cash from operations | -0.309 | 0.084 | 11.671 |
| Purchases of property, plant and equipment | 0.166 | 0.204 | 0.177 |
| Share repurchases | 0 | 0 | 4.524 |

### Consolidated year-to-date comparison

| USD billion | 2025-06-28 – 2025-10-03 | 2026-07-04 – 2026-10-02 |
| --- | --- | --- |
| Revenue | 2.308 | 11.031 |
| Operating income | 0.176 | 8.78 |
| Net income attributable to the parent | 0.112 | 8.101 |
| Cash from operations | 0.488 | 6.363 |
| Purchases of property, plant and equipment | 0.05 | 0.054 |
| Share repurchases | 0 | 5 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### NAND and storage
Sandisk’s NAND retains data even when power is off. [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/), [SK hynix](/en/blog/companies/semiconductors/sk-hynix/) and [Micron](/en/blog/companies/semiconductors/micron/) also sell NAND. They separately sell DRAM, including HBM, which holds data while a machine is running. · [Micron FY2026 10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)

### Making NAND with Kioxia
Sandisk obtains substantially all of its flash wafers through joint ventures with Kioxia. The two firms are peers in the NAND market and partners in manufacturing. · [Sandisk 2026-10 10-Q](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068601/sndk-20261002.htm) · [Micron FY2026 10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

The October filing cover predates the 8-for-1 share split in November.

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/2023554/000162828026057406/sndk-20260703.htm) · 2026-08-17
- [10-Q](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068601/0001628280-26-068601-index.htm) · 2026-10-30
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068243/sndkq1-27ex991xpressrelease.htm) · 2026-10-29
- [Filing cover](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068601/sndk-20261002.htm) · 2026-10-30
- [10-K](https://www.sec.gov/Archives/edgar/data/2023554/000162828026057406/0001628280-26-057406-index.htm) · 2026-08-17
- [10-Q](https://www.sec.gov/Archives/edgar/data/2023554/000162828026004407/0001628280-26-004407-index.htm) · 2026-01-30
- [10-Q](https://www.sec.gov/Archives/edgar/data/2023554/000162828026029401/0001628280-26-029401-index.htm) · 2026-05-01
- [Micron FY2026 10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0002023554.json)

Original sources checked November 26, 2026 · [1](https://www.sec.gov/Archives/edgar/data/2023554/000162828026057406/sndk-20260703.htm) · [2](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068243/sndkq1-27ex991xpressrelease.htm) · [3](https://www.sec.gov/Archives/edgar/data/2023554/000162828026068601/sndk-20261002.htm)
