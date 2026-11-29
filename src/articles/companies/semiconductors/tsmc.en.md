---
title: "TSMC"
description: "TSMC produces and packages chips designed by customers. A foundry earns manufacturing revenue when those customers order production."
study:
  question: Why would rival chip designers use the same TSMC factory?
  answer: TSMC manufactures chips to customers’ designs without marketing its own semiconductor products in competition with them. Designers gain access to manufacturing technology without building their own fabs, and TSMC can serve multiple customers with its production capacity.
  source: https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm
---

TSMC produces and packages chips designed by customers. A foundry earns manufacturing revenue when those customers order production.

| Basic information | Details |
| --- | --- |
| Principal office | Hsinchu, Taiwan |
| Operations | Wafer fabrication and advanced packaging, primarily in Taiwan, with overseas manufacturing subsidiaries |
| Listing and symbol | Taiwan Stock Exchange (2330), NYSE ADR (TSM) · TSM |
| Annual reporting date | 2025-12-31 |
| Annual consolidated revenue | 2025-12-31 · 3,809.054 TWD billion |
| Fiscal year-to-date consolidated revenue | 2026-01-01 – 2026-09-30 · 3,898.727 TWD billion |
| Shares issued | Ordinary (reported to the nearest thousand) 25,932,370,000 · 2026-09-30 · [Filing](https://investor.tsmc.com/sites/ir/financial-report/2026/TSMC%202026Q3%20Consolidated%20Financial%20Statements_E_0_0.pdf) |
| Filing | [20-F](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Advanced chip manufacturing | Customers design processors for AI accelerators and phones, then order wafers from TSMC. N3 and N2 are names for successive manufacturing processes. In N2, the gate wraps around thin sheets of material to control the current flowing through them. [TSMC on its N2 transistors](https://research.tsmc.com/page/transistor-structure/59.html) |
| High performance computing | The platform category covers foundry production for data center processors, accelerators, network and other high-performance devices. |
| Smartphone and other end markets | Application processors and supporting chips go into handsets. TSMC also reports platform categories for IoT, automotive, consumer electronics and other uses. |
| Advanced packaging | CoWoS brings a processor and high-bandwidth memory together in one package. Chip-on-wafer technologies address the connections between separately manufactured dies. |

How does a signal get from the GPU to the HBM stack beside it? In CoWoS-S, fine wiring crosses a large silicon interposer beneath the chips. In CoWoS-L, a redistribution layer contains small silicon bridges where the connections need to be especially dense. NVIDIA identifies CoWoS as a TSMC technology used for Vera Rubin NVL72. [TSMC’s S and L cross-sections](https://3dfabric.tsmc.com/english/dedicatedFoundry/technology/cowos.htm) · [NVIDIA’s production announcement](https://nvidianews.nvidia.com/news/nvidia-expands-commitments-with-supply-chain-partners-to-support-ai-infrastructure-buildout)

| Reporting period | Company operating update |
| --- | --- |
| 2026 Q3 | Nodes at 7 nm and below accounted for 79% of wafer revenue. The 3 nm node contributed 33%, and 2 nm contributed 8%. [Company results or filing](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000726/a3q26e_withguidancexfinal.htm) |

## Product deep dive

The explanations and figures draw on TSMC’s public materials and were checked on 2026-11-29. Derived values are marked `calculated`.

### Leading-edge foundry processes

**What they do.** TSMC takes a customer’s chip design and builds the transistors and wiring on a wafer.

**How they work.** A transistor is a switch. A voltage on the gate controls the current through its channel. TSMC explains that shortening the gate in a planar transistor weakens its control over the channel. Successive designs give the gate more contact with the channel.

- Planar transistor: The gate sits over one surface of the channel.
- FinFET: The channel stands up like a fin, and the gate wraps around three sides.
- Nanosheet: The gate surrounds a thin, flat channel on all sides. This is called gate-all-around, or GAA.

Names such as N7, N5, N3 and N2 identify process generations. Their numbers no longer correspond to a single physical dimension on the chip.

**Figures.**

| Process | Transistor design | Start of volume production, as reported by TSMC | Share of wafer revenue, 2025 `calculated` | Q3 2026 |
| --- | --- | --- | --- | --- |
| 16 nm | First use of FinFET | 2014 | 6.6% | 5.7% `calculated` |
| N7 (7 nm) | FinFET | 2018 | 14.0% | 10.1% `calculated` |
| N5 (5 nm) | FinFET | 2020 | 36.1% | 27.6% `calculated` |
| N3 (3 nm) | FinFET | 2022 | 24.3% | 33% |
| N2 (2 nm) | Nanosheet | Q4 2025 | No revenue | 8% |

- N7+, an updated N7 process, entered volume production in 2019. TSMC describes it as the foundry industry’s first commercial process to use EUV lithography.
- TSMC’s research summary compares N2 with its earlier 3 nm process. It reports 15% higher speed or 30% lower power, with more than 1.15× the chip density.
- Processes at 7 nm and below accounted for 74.4% of 2025 wafer revenue `calculated` and 79% in Q3 2026.

**What makes it difficult.**

- Technology transitions: Lithography and transistor structures change every few generations. N7+ introduced EUV and N2 introduced nanosheets.
- Scale: In 2025, capacity exceeded 17 million 12-inch-equivalent wafers per year. Capital spending was NT$1,272.41 billion that year.
- Variety: TSMC manufactured 12,682 products for 534 customers using 305 process technologies in 2025.

### CoWoS advanced packaging

**What it does.** This is a back-end process that brings a compute die and multiple HBM stacks together in one package.

**How it works.** CoWoS stands for Chip on Wafer on Substrate. The dies go onto an interposer, a layer that routes connections between the chips, and that assembly goes onto the package substrate. The interposer uses closely spaced wiring to link the compute die with HBM. The substrate uses wider wiring to carry power and signals out to the main board. There are three versions, defined by the material and construction of the interposer.

**Figures.**

| Version | Interposer construction | Size or wiring, as reported by TSMC | Volume production |
| --- | --- | --- | --- |
| CoWoS-S | Silicon | Up to 3.3× reticle size (about 2,700 mm²) | Since 2012 |
| CoWoS-R | Redistribution layer (RDL) with polymer and copper wiring | Minimum wiring pitch of 4 μm, with 2 μm line width and spacing | Since 2023 |
| CoWoS-L | Redistribution layer with embedded local silicon interconnects (LSIs) | First product at 3.5× reticle size | Since 2024 |

- Reticle size refers to the area a lithography tool can expose in one pass. TSMC states interposer sizes as multiples of that area.
- TSMC recommends the L or R versions for interposers larger than 3.3× reticle size.
- TSMC completed qualification of a 5.5× interposer in 2025 and scheduled volume production for 2026.

**What makes it difficult.**

- Size: Interposers keep getting larger to carry more compute and memory. TSMC is developing a 9.5× version of CoWoS-L.
- Thermal expansion: The dies and the substrate expand by different amounts when heated. In CoWoS-R, the redistribution layer and its joints accommodate that difference.

### Other products and services

- Processes older than 7 nm accounted for 25.6% of 2025 wafer revenue `calculated`.
- Mask making and testing are included in non-wafer revenue in the table.

### Where it fits in the supply chain

Design ([NVIDIA](/en/blog/companies/semiconductors/nvidia/), [AMD](/en/blog/companies/semiconductors/amd/), [Qualcomm](/en/blog/companies/semiconductors/qualcomm/), [Broadcom](/en/blog/companies/semiconductors/broadcom/)) → **wafer fabrication and packaging (TSMC)** → customers sell products under their own names

TSMC manufactures for customers and does not design or sell semiconductors under its own name. Suppliers such as [Lam Research](/en/blog/companies/semiconductors/lam-research/) and [KLA](/en/blog/companies/semiconductors/kla/) sell the equipment its fabs use. [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/) and [Intel](/en/blog/companies/semiconductors/intel/) also take outside manufacturing orders.

### How it earns revenue

| Revenue stream | Unit of sale | 2025 figures |
| --- | --- | --- |
| Wafer fabrication | A finished wafer | NT$3,272.553 billion `calculated` |
| Non-wafer work, including masks, back-end services and other work | Fee for the specific service | NT$536.501 billion |

Wafer revenue is shipments multiplied by the average price per wafer. TSMC attributed 2025 revenue growth to higher average selling prices and more wafer shipments. It records revenue when goods arrive at the customer’s designated location and control passes to the customer.

### How to read the metrics

| Metric | What it measures | What to check |
| --- | --- | --- |
| Revenue share by process | Wafer revenue broken out by process generation | Wafer revenue is the denominator. Using consolidated revenue produces a smaller share |
| Wafer shipments | Shipments on a 12-inch-equivalent basis. 15 million wafers in 2025 | TSMC converts output from its 8-inch and 6-inch fabs to the 12-inch basis. The process mix affects the average selling price |
| Revenue by end use | Revenue by what the customer’s chip is used for | Wafers from the same process can end up in several applications |

### What the filings leave open

- Wafer prices and volumes by customer and process
- CoWoS revenue on its own. The notes group revenue into wafer and non-wafer products and services.
- Yields, or the share of usable dies, by process

### Check your understanding

1. What was the average selling price of a 12-inch-equivalent wafer in 2025? → NT$3,272.553 billion ÷ 15 million wafers ≈ NT$218,000 `calculated`. In 2024, NT$2,514.462 billion ÷ 12.9 million wafers ≈ NT$195,000 `calculated`. That is an increase of roughly 12% `calculated`.
2. What share of total 2025 revenue came from processes at 7 nm and below? → (459.258 + 1,179.907 + 794.341) ÷ 3,809.054 = 63.9% `calculated`. It is lower than the 74.4% share of wafer revenue because the denominator now includes non-wafer revenue.
3. How much bigger is the first CoWoS-L interposer at 3.5× reticle size than the 3.3× limit for CoWoS-S? → 3.5 ÷ 3.3 ≈ 1.06×, an increase of about 6% `calculated`.

### Sources for this section

- [TSMC transistor structures](https://research.tsmc.com/page/transistor-structure/59.html)
- [TSMC 2 nm logic technology](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_2nm)
- [TSMC 7 nm logic technology](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_7nm)
- [TSMC CoWoS](https://3dfabric.tsmc.com/english/dedicatedFoundry/technology/cowos.htm)
- [TSMC 2025 annual report](https://investor.tsmc.com/sites/ir/annual-report/2025/2025%20TSMC%20Annual%20Report.E.pdf)
- [TSMC 2025 consolidated financial statements](https://investor.tsmc.com/sites/ir/financial-report/2025/TSMC%202025Q4%20Consolidated%20Financial%20Statements_E.pdf)
- [TSMC Q3 2026 consolidated financial statements](https://investor.tsmc.com/sites/ir/financial-report/2026/TSMC%202026Q3%20Consolidated%20Financial%20Statements_E_0_0.pdf)

## Who buys it

Chip design companies and system makers supply their designs. TSMC manufactures wafers for those customers and offers packaging services.

In 2025, customer A accounted for 19% of net revenue and customer B for 17%. The disclosure identifies them by letter. [20-F](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm)

### Sales by geography

| TWD billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| United States | 1,408.842 | 1,992.28 | 2,834.692 |
| China | 267.154 | 331.673 | 327.503 |
| Taiwan | 149.777 | 270.413 | 299.446 |
| Japan | 132.072 | 144.24 | 150.428 |
| Europe, the Middle East and Africa | 117.348 | 102.761 | 126.584 |
| Others | 86.542 | 52.94 | 70.402 |

## The numbers

### Annual consolidated results

| TWD billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Revenue | 2,161.736 | 2,894.308 | 3,809.054 |
| Operating income | 921.466 | 1,322.053 | 1,936.092 |
| Operating margin (calculated) | 42.6% | 45.7% | 50.8% |
| Net income attributable to the parent | 851.74 | 1,158.38 | 1,697.604 |

### Revenue by customer platform

| TWD billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| High Performance Computing | 934.769 | 1,476.891 | 2,192.931 |
| Smartphone | 814.914 | 1,005.13 | 1,110.816 |
| IoT | 161.917 | 165.516 | 191.047 |
| Automotive | 133.654 | 139.323 | 186.667 |
| Others | 69.482 | 59.487 | 79.597 |
| Digital Consumer Electronics | 47 | 47.96 | 47.996 |

### Process nodes

| TWD billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| 5nm | 629.3 | 861.319 | 1,179.907 |
| 3nm | 108.045 | 459.53 | 794.341 |
| nonwafer | 279.218 | 379.846 | 536.501 |
| 7nm | 357.271 | 416.79 | 459.258 |
| 28nm | 186.925 | 188.155 | 225.134 |
| 16nm | 191.306 | 202.384 | 215.722 |
| 65nm | 107.425 | 93.12 | 120.399 |
| 40/45nm | 114.667 | 108.468 | 95.583 |
| 0.15/0.18μm | 86.614 | 90.797 | 88.294 |
| 0.11/0.13μm | 47.149 | 52.443 | 48.846 |
| 90nm | 25.642 | 21.509 | 21.359 |
| 0.25 micron and above | 17.813 | 15.869 | 19.405 |
| 20nm | 10.359 | 4.077 | 4.305 |

TSMC reports wafer revenue by process node directly in its consolidated revenue note. The table shows those amounts in NT$ billions. [FY2025 consolidated financial statements, Note 21](https://investor.tsmc.com/sites/ir/financial-report/2025/TSMC%202025Q4%20Consolidated%20Financial%20Statements_E.pdf#page=56)

### Consolidated results for individual quarters

| TWD billion | 2025-06-30 | 2025-09-30 | 2025-12-31 | 2026-03-31 | 2026-06-30 | 2026-09-30 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 933.792 | 989.918 | 1,046.09 | 1,134.103 | 1,270.381 | 1,494.243 |
| Operating income | 463.423 | 500.685 | 564.903 | 658.966 | 766.603 | 876.445 |
| Operating margin (calculated) | 49.6% | 50.6% | 54.0% | 58.1% | 60.3% | 58.7% |
| Net income attributable to the parent | 398.273 | 452.302 | 505.744 | 572.48 | 706.562 | 763.064 |

### Annual consolidated cash flow

| TWD billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Cash from operations | 1,241.967 | 1,826.177 | 2,274.976 |
| Capital expenditure | 949.817 | 956.006 | 1,272.41 |

### Consolidated year-to-date comparison

| TWD billion | 2025-01-01 – 2025-09-30 | 2026-01-01 – 2026-09-30 |
| --- | --- | --- |
| Revenue | 2,762.964 | 3,898.727 |
| Operating income | 1,371.189 | 2,302.014 |
| Net income attributable to the parent | 1,212.139 | 2,042.106 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### Contract chipmaking (foundry)
TSMC focuses on making chips that customers design. [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/) and [Intel](/en/blog/companies/semiconductors/intel/) also offer contract manufacturing to outside customers. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

### Who sends designs to TSMC
- [NVIDIA](/en/blog/companies/semiconductors/nvidia/) and [AMD](/en/blog/companies/semiconductors/amd/) design processors, and [Qualcomm](/en/blog/companies/semiconductors/qualcomm/) designs mobile semiconductors. All three name TSMC as a wafer foundry in their filings. AMD also uses GlobalFoundries, UMC and Samsung for portions of its manufacturing. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) · [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)
- [Broadcom](/en/blog/companies/semiconductors/broadcom/) sourced about 95% of its outsourced wafers from TSMC in FY2025. [Analog Devices](/en/blog/companies/semiconductors/analog-devices/) buys more than half of its wafer needs from outside foundries including TSMC. · [Broadcom FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm) · [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)

### Who supplies the fabs
[Lam Research](/en/blog/companies/semiconductors/lam-research/) sells tools that add or etch films. [KLA](/en/blog/companies/semiconductors/kla/) sells tools that find defects and measure features. Both companies name TSMC as a customer. TSMC accounted for more than 10% of KLA’s revenue. · [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm) · [KLA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)

## Where to look in the filing

- **20-F, Item 4** · Business and operating footprint
- **Item 5** · Operating and financial results
- **Consolidated notes** · Geographic and product disclosures
- **6-K** · Each table in the interim release gives its reporting period

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [20-F](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm) · 2026-04-16
- [Interim results](https://investor.tsmc.com/sites/ir/financial-report/2026/TSMC%202026Q3%20Consolidated%20Financial%20Statements_E_0_0.pdf) · 2026-11-10
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000726/a3q26e_withguidancexfinal.htm) · 2026-10-15
- [20-F](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/0001628280-26-025362-index.htm) · 2026-04-16
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617925000082/a2q25e_withguidancexfinal.htm) · 2025-07-17
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617925000116/a3q25e_withguidancexfinal.htm) · 2025-10-16
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000008/a4q25e_withguidancexfinal.htm) · 2026-01-15
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000199/a1q26e_withguidancexfinal.htm) · 2026-04-16
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000451/a2q26e_withguidancexfinal.htm) · 2026-07-16
- [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm)
- [Broadcom FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm)
- [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)
- [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)
- [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)
- [KLA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)
- [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0001046179.json)

Original sources checked November 26, 2026 · [1](https://investor.tsmc.com/sites/ir/financial-report/2026/TSMC%202026Q3%20Consolidated%20Financial%20Statements_E_0_0.pdf) · [2](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000726/a3q26e_withguidancexfinal.htm) · [3](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm)
