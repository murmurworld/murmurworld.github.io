---
title: "SK hynix"
description: "How working memory and storage reach device makers, what its largest customers buy and how to read SK hynix's consolidated financial statements."
study:
  question: Why would a memory maker work with a foundry on HBM?
  answer: HBM has a base die underneath its stacked DRAM layers to handle their connection with the processor. SK hynix and TSMC’s HBM4 collaboration covers base-die technology and packaging, showing why developing the memory layers and building the interface beneath them call for different capabilities.
  source: https://news.skhynix.com/sk-hynix-partners-with-tsmc-to-strengthen-hbm-technological-leadership/
---

SK hynix makes memory chips. DRAM holds the data a computer or phone needs while it is running, while NAND keeps files after power is switched off. HBM, the memory placed next to an AI accelerator, is a type of DRAM. Consolidated revenue in the first nine months of 2026 exceeded twice the total for the whole of 2025.

| Basic information | Details |
| --- | --- |
| Headquarters | Icheon, Gyeonggi Province, South Korea |
| Operations | Four manufacturing bases and three R&D entities. Sales subsidiaries and offices in the US, China, Singapore, Taiwan, Japan and Europe. |
| Listing | Korea Exchange, KOSPI market (000660). Depositary receipts also trade on Nasdaq and the Luxembourg Stock Exchange. |
| Reportable segment | Semiconductors |
| Financial year-end | December |
| Annual consolidated revenue | KRW 97.1467 trillion in 2025 |
| Fiscal year-to-date consolidated revenue | KRW 236.5105 trillion in January–September 2026 |
| Latest quarter sales and operating profit | Q3 2026 revenue of KRW 104.6 trillion and operating profit of KRW 83.3 trillion, calculated from cumulative results |
| Shares issued | 730,492,365 at September 30, 2026 |
| Filings | Annual, half-year and quarterly reports on Korea's DART disclosure system |

## What it sells

### DRAM

This is the working memory in a phone, PC or server. It holds data while the processor uses it and loses that data when the power goes off. The filing identifies mobile and computing equipment makers as customers.

### High bandwidth memory (HBM)

Stacking DRAM dies beside the processor lets an accelerator move large amounts of data at once. Management attributed part of the third-quarter increase in the average DRAM selling price to selling a larger share of HBM4.

Two different memories appear on the Vera Rubin superchip that SK hynix exhibited.

- **Beside the Rubin GPU,** a 12-high, 36 GB HBM4 stack holds data for the GPU’s calculations. The base die carries signals between the stack and the processor. SK hynix uses TSMC’s logic process for that die.
- **On the Vera CPU side,** a 96 GB SOCAMM2 module serves as main memory.

[SK hynix’s annotated exhibit](https://news.skhynix.com/en/tsmc-oip-conference-2026/) · [The base die process](https://news.skhynix.com/en/tsmc-technology-symposium-2026/)

### NAND flash and SSDs

NAND retains data without power. A solid-state drive combines flash with a controller that manages reads and writes. Phone and IT equipment makers, SSD manufacturers and memory card makers buy these products. SK hynix reports developing 321-layer quad-level-cell NAND, which stores four bits per memory cell. It also serves the enterprise SSD market with its subsidiary Solidigm.

### Foundry

SK hynix system ic and SK keyfoundry make chips designed by their customers. SK hynix also takes the customer role: its HBM4 memory stack uses TSMC logic technology for the base die at the bottom. [SK hynix filing on its foundry business](https://www.sec.gov/Archives/edgar/data/2120882/000119312526299963/d32785d424b4.htm) · [SK hynix and TSMC on HBM4](https://news.skhynix.com/en/sk-hynix-partners-with-tsmc-to-strengthen-hbm-technological-leadership/)

### Volume and pricing, July–September 2026

| Product | Shipments vs. preceding quarter | Average selling price vs. preceding quarter | Management's explanation |
| --- | --- | --- | --- |
| DRAM | Up about 10% | Up by a high-twenties percentage | Stronger server DRAM sales for AI workloads and a larger HBM4 contribution |
| NAND | Slightly lower | Up by a mid-twenties percentage | More emphasis on higher-value products such as enterprise SSDs |

These are management's descriptions in the third-quarter report, Part II, subsection on changes in principal product prices.

## Product deep dive

The technical details and figures below come from publicly available company materials reviewed on 2026-11-29. Derived figures are marked `calculated`.

### HBM

**At a glance.** High-bandwidth memory stacks DRAM dies vertically and connects them through the silicon to move more data per second.

**How it works.** DRAM dies sit on top of a base die. Thousands of tiny holes drilled into each die are filled with conductors to connect the layers. These connections are called through-silicon vias (TSVs). The base die communicates with the GPU.

One measure of HBM performance is bandwidth, the amount of data a single HBM package can transfer per second.

> Bandwidth (GB/s) = number of I/O pins × data rate per pin (Gbps) ÷ 8

- I/O pins are the paths for data to enter or leave. HBM4 has 2,048, twice as many as the previous generation.
- The data rate per pin tells you how many bits one pin can send per second.
- Divide by 8 because there are 8 bits in a byte.

Bandwidth rises when the number of pins increases or when each pin can transfer data faster.

**Specifications.**

| Generation | Layers and capacity | I/O pins | Data rate per pin | Bandwidth |
| --- | --- | --- | --- | --- |
| HBM3 (4th generation) | 12 layers at 24 GB, with a 16 GB version also available | — | — | 819 GB/s |
| HBM3E (5th generation) | 8 layers at 24 GB, 12 layers at 36 GB | 1,024 `calculated` | 9.6 Gbps (12-layer version) | 1.18 TB/s (March 2024 announcement) |
| HBM4 (6th generation) | 12 layers at 36 GB, 16 layers at 48 GB | 2,048 | At least 10 Gbps | Twice the previous generation, at least 2,560 GB/s `calculated` |

- The 6 generations are HBM, HBM2, HBM2E, HBM3, HBM3E and HBM4.
- The standards organization JEDEC specifies 8 Gbps as HBM4's operating rate. SK hynix reported exceeding that rate.
- The 1.18 TB/s figure in the table comes from the March 2024 volume-production announcement for HBM3E. Using the 12-layer version's 9.6 Gbps pin rate in the formula gives a theoretical bandwidth of 1,229 GB/s `calculated`.

| Aspect of stacking | What SK hynix reported |
| --- | --- |
| Die thickness | For the 24 GB HBM3 stack, SK hynix thinned each die to about 30 μm, about one-third the thickness of a sheet of A4 paper, and stacked 12 dies |
| 12-layer HBM3E | The 3 GB dies were made 40% thinner to fit 12 in the thickness of an 8-layer stack. Capacity rose 50% |
| Stacking process | In Advanced MR-MUF, a liquid protective material fills the gaps between stacked dies and cures. SK hynix also used it for HBM4 |
| Heat dissipation | The 12-layer HBM3E dissipates heat 10% better than the previous generation |
| Power efficiency | HBM4 improved power efficiency by more than 40% over the previous generation |
| DRAM process | HBM4 uses 1b, SK hynix's 5th-generation 10 nm-class process |
| Base die | In-house technology through HBM3E, then TSMC's logic process from HBM4 onward |

**Engineering challenges.**

- Thickness. Adding layers without thickening the package means thinning each die further. SK hynix says MR-MUF controls warpage and reduces pressure on the dies.
- Heat. The company says a liquid encapsulant dissipates heat better than placing a film between individual dies.
- Base die. SK hynix uses TSMC's logic process for HBM4 to fit more functions into a small area.
- Open research. SK hynix's research institute lists taller stacks, tighter TSV spacing and hybrid bonding as areas of interest. Hybrid bonding joins dies without the tiny raised contacts known as bumps.

### DRAM process generations and server modules

**At a glance.** DRAM products differ in the process used to make the dies and the way the dies are packaged.

**How it works.** SK hynix calls its successive 10 nm-class processes 1x, 1y, 1z, 1a, 1b and 1c. The 1c process is the 6th generation. A memory module places multiple DRAM chips on one circuit board.

**Specifications.**

| Product | Design | What SK hynix reported |
| --- | --- | --- |
| 3DS RDIMM | A server module that uses TSVs to connect 2 or more DRAM dies | 256 GB |
| MRDIMM | A module that operates 2 ranks, or groups of memory chips, at the same time | 128 GB |
| RDIMM | A server module using the 1c process | 64 GB |
| SOCAMM2 | A module for AI servers that uses low-power DRAM | 96 GB and 192 GB (1c process) |
| LPDDR6 | Mobile DRAM on the 1c process | 16 Gb, up to 10.7 Gbps |

### Where SK hynix fits in the supply chain

Equipment from suppliers such as [Lam Research](/en/blog/companies/semiconductors/lam-research/) → **DRAM wafer processing, TSVs and die stacking (SK hynix)** → Packaging alongside a compute chip ([TSMC](/en/blog/companies/semiconductors/tsmc/) CoWoS) → AI accelerators such as those made by [NVIDIA](/en/blog/companies/semiconductors/nvidia/)

CoWoS is TSMC's packaging process for connecting a compute chip and HBM side by side on an interposer. It is also known as 2.5D packaging because the HBM dies are stacked vertically in 3D, then placed in a 2D arrangement next to the compute chip. For HBM4, the base die is also made on a TSMC process. SK hynix and TSMC work together on integrating HBM with CoWoS.

### How SK hynix earns revenue

| Business | What drives revenue | Figures from the main article |
| --- | --- | --- |
| DRAM, including HBM | Bits sold × average selling price | Q3 2026 shipments rose around 10%, and prices were up by a percentage in the high 20s |
| NAND and SSDs | Bits sold × average selling price | Shipments fell slightly, and prices were up by a percentage in the mid-20s |
| Long-term supply contracts | Total contract value and duration | The company treats these terms as commercially confidential |

SK hynix recognizes revenue when control of the product passes to the customer. In 2025, 99.9% of revenue was recognized at a point in time `calculated`.

### How to read the metrics

| Metric | What it means | What to watch for |
| --- | --- | --- |
| Bit shipment growth | The percentage change from the previous quarter in the total memory capacity sold, measured in bits | It measures capacity sold. The company reports approximate figures such as “around 10%” |
| Average selling price (ASP) | Revenue divided by the number of bits shipped | It can rise because of a shift toward more expensive products even if prices for individual products hold steady. The mix shifted toward HBM4 for DRAM in Q3 |
| Market share | Share by revenue, citing IDC | The Q2 2026 figure covers one quarter. The 3 preceding figures are annual |
| Bandwidth | The amount of data one HBM package can transfer per second | Capacity, measured in GB, is how much the package holds |

Multiply the shipment and price factors to estimate the change in revenue for the product.

> Revenue growth = (1 + shipment growth) × (1 + price change) − 1

### What the filings leave open

- Standalone HBM revenue, shipments and prices. The company reports HBM within DRAM.
- Exact shipment and price changes. The company reports ranges.
- How much of HBM sales comes from HBM3E and how much comes from HBM4.

### Check your understanding

1. What is the minimum bandwidth of SK hynix HBM4? → 2,048 × 10 ÷ 8 = 2,560 GB/s `calculated`. At the JEDEC rate of 8 Gbps, 2,048 × 8 ÷ 8 = 2,048 GB/s `calculated`.
2. What is the capacity of one DRAM die in the 12-layer 36 GB stack and the 16-layer 48 GB stack? → 36 ÷ 12 = 3 GB and 48 ÷ 16 = 3 GB `calculated`. The per-die capacity is the same, and the stacks differ in how many dies they contain.
3. If DRAM prices rose 27–29% in Q3, how much would DRAM revenue have grown? → 1.10 × 1.27 ≈ 1.40 and 1.10 × 1.29 ≈ 1.42, an increase of about 40–42% `calculated`. Total company revenue rose 31.9%, from KRW 79.3 trillion to KRW 104.6 trillion `calculated`, below the estimate for DRAM. NAND prices rose by a percentage in the mid-20s, but shipments fell, so NAND revenue grew more slowly than prices. The quarterly filing did not specify the currency used to measure price changes.

### Sources for this section

- [SK hynix · HBM4 development complete and volume production ready (2025-09-12)](https://news.skhynix.com/en/sk-hynix-completes-worlds-first-hbm4-development-and-readies-mass-production/)
- [SK hynix · Volume production of 12-layer HBM3E (2024-09-26)](https://news.skhynix.com/en/sk-hynix-begins-volume-production-of-the-world-first-12-layer-hbm3e/)
- [SK hynix · Volume production of HBM3E (2024-03-19)](https://news.skhynix.com/en/sk-hynix-begins-volume-production-of-industry-first-hbm3e/)
- [SK hynix · HBM3 development (2021-10-20)](https://news.skhynix.com/en/sk-hynix-announces-development-of-hbm3-dram/)
- [SK hynix · HBM4 collaboration with TSMC (2024-04-19)](https://news.skhynix.com/sk-hynix-partners-with-tsmc-to-strengthen-hbm-technological-leadership/)
- [SK hynix · TSMC OIP Conference 2026](https://news.skhynix.com/en/tsmc-oip-conference-2026/)
- [SK hynix · TSMC Technology Symposium 2026](https://news.skhynix.com/en/tsmc-technology-symposium-2026/)
- [SK hynix research institute · Advanced memory package architecture](https://research.skhynix.com/research-areas/advanced-package/advanced-memory-package-architecture)
- [SK hynix Q3 2026 filing](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001715)
- [SK hynix 2025 business report](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260317000635)
- [Micron · HBM3E specifications and the relationship between pin count and bandwidth](https://www.micron.com/products/memory/hbm/hbm3e)

## Who buys it

SK hynix sells directly and through distributors. Local subsidiaries handle sales in its overseas markets. The group describes long-term memory supply contracts with major customers but withholds their terms and values for commercial reasons.

| Consolidated period | Customers above 10% | Revenue from the customer (KRW trillions) | Share of group revenue |
| --- | --- | --- | --- |
| 2024 | One | 10.9028 | 16.5% (calculated) |
| 2025 | One | 23.2601 | 23.9% (calculated) |
| January–September 2026 | Two | 34.9778 and 23.8509, respectively | 14.79% and 10.08%, respectively |

SK hynix does not name these customers in the segment note. A buyer's filing supplies a separate piece of evidence. NVIDIA lists SK hynix, Micron and Samsung as memory suppliers. That establishes a supply relationship but does not identify NVIDIA as either anonymous customer above.

## In numbers

The company reports one semiconductor segment. The segment table therefore cannot tell us how much revenue comes from DRAM, HBM or NAND individually.

| Consolidated period | Revenue | Operating profit | Operating margin (calculated) | Net income |
| --- | ---: | ---: | ---: | ---: |
| 2023 | 32.7657 | −7.7303 | −23.6% | −9.1375 |
| 2024 | 66.1930 | 23.4673 | 35.5% | 19.7969 |
| 2025 | 97.1467 | 47.2063 | 48.6% | 42.9479 |
| January–September 2026 | 236.5105 | 181.4867 | 76.7% | 174.0441 |

Amounts in KRW trillions. Net income includes non-controlling interests. The operating margin is operating profit divided by revenue. See the consolidated financial summary in Part III of the 2025 annual and third-quarter 2026 reports.

### Three-month results

| Quarter | Revenue (KRW trillions) | Operating profit (KRW trillions) |
| --- | ---: | ---: |
| Q3 2025 | 24.4 | 11.4 |
| Q4 2025 (calculated) | 32.8 | 19.2 |
| Q1 2026 | 52.6 | 37.6 |
| Q2 2026 | 79.3 | 60.5 |
| Q3 2026 (calculated) | 104.6 | 83.3 |

The fourth quarter of 2025 is the full year less nine months. The third quarter of 2026 is nine months less the first half.

### Cash from operations and cash uses

| Consolidated cash-flow item (KRW trillions) | 2025 | January–September 2026 |
| --- | ---: | ---: |
| Net cash from operating activities | 53.3731 | 145.6343 |
| Purchases of property, plant and equipment | 27.5189 | 30.9986 |
| Proceeds from issuing shares | 0 | 39.1428 |
| Purchases of treasury shares | None | 28.8417 |
| Cash dividends paid | 1.6812 | 1.8662 |

Purchases and dividends are shown as positive amounts spent. The consolidated statements of cash flows distinguish money raised by issuing shares from cash generated by selling products.

### Memory market share by revenue

| Product | 2023 | 2024 | 2025 | Q2 2026 |
| --- | ---: | ---: | ---: | ---: |
| DRAM | 29.9% | 33.4% | 34.8% | 25.6% |
| NAND | 19.6% | 21.4% | 20.9% | 19.3% |

The Q3 filing cites IDC data published in August 2026 for DRAM and September 2026 for NAND. The last column describes one quarter, while the preceding columns cover full years.

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### Who sells the same memory
[Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/) and [Micron](/en/blog/companies/semiconductors/micron/) also sell DRAM, HBM and NAND. [Sandisk](/en/blog/companies/semiconductors/sandisk/) and Kioxia are peers in NAND. Micron lists Samsung, SK hynix, Kioxia, Sandisk and CXMT among its rivals. SK hynix describes an industry concentrated among a few manufacturers with the technology and cost position to compete. · [Micron FY2026 10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)

### Who buys the memory and packages it with a processor
[NVIDIA](/en/blog/companies/semiconductors/nvidia/) identifies SK hynix as a memory supplier. Packaging technologies such as CoWoS from [TSMC](/en/blog/companies/semiconductors/tsmc/) put HBM and the processor into one package. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [TSMC CoWoS](https://investor.tsmc.com/sites/ir/annual-report/2025/2025%20TSMC%20Annual%20Report.E.pdf#page=52)

### Who supplies equipment to chip fabs
[Lam Research](/en/blog/companies/semiconductors/lam-research/) names SK hynix as a significant customer. [ASML](/en/blog/companies/semiconductors/asml/), [Applied Materials](/en/blog/companies/semiconductors/applied-materials/) and [KLA](/en/blog/companies/semiconductors/kla/) also sell equipment to chip fabs. The filings cited here do not identify a transaction between these three companies and SK hynix. · [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)

### Wafers, substrates and circuit boards
SK hynix buys 300 mm wafers from suppliers with plants in Japan, Korea, Germany and the US. It also buys substrates that carry chips and sources printed circuit boards (PCBs) from six companies in Korea and Greater China. [SK hynix Q3 2026 filing](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001715)

## Where to look in the filings

1. In Part II, look under principal products and services for quarterly changes in shipments and selling prices.
2. The sales and order section describes the sales network, major accounts and supply contracts. The other reference information section gives the market-share source and competitive context.
3. In Part III, the operating segment note explains the single reportable segment and quantifies major customers. Separate DRAM, NAND and HBM revenue, the identities of the largest customers and contract prices are not disclosed there.
4. Check the period over each column. A nine-month result includes the first two quarters. Subtract the six-month result for a standalone third quarter.

## Sources

- [SK hynix Research on advanced memory packaging](https://research.skhynix.com/research-areas/advanced-package/advanced-memory-package-architecture)
- [SK hynix Q3 2026 report, filed November 16, 2026](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001715)
- [SK hynix H1 2026 report, filed August 14, 2026](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260814003509)
- [SK hynix 2025 annual report, filed March 17, 2026](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260317000635)
- [NVIDIA FY2026 Form 10-K, Manufacturing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [Lam Research FY2026 Form 10-K, significant customers](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)
- [Micron FY2026 Form 10-K, Competitive Conditions](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)
- [TSMC 2025 annual report, CoWoS](https://investor.tsmc.com/sites/ir/annual-report/2025/2025%20TSMC%20Annual%20Report.E.pdf#page=52)

Source review date for this example: November 26, 2026.
