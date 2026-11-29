---
title: "Micron"
description: "Micron sells DRAM, HBM and NAND, including solid-state drives built from NAND for data centers and other customers. Memory is sold to electronics and system manufacturers, hyperscalers and distributors. Direct end-market categories and reportable units can change between years."
study:
  question: What does an accelerator designer buy when it chooses HBM over conventional DRAM?
  answer: Capacity measures how much data fits, while bandwidth measures how much can be moved in a given time. Micron stacks DRAM dies with vertical connections in HBM, so an accelerator designer considers both gigabytes available and how quickly the memory can feed the processor.
  source: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm
---

Micron sells DRAM, HBM and NAND, including solid-state drives built from NAND for data centers and other customers.

| Basic information | Details |
| --- | --- |
| Principal office | Boise, Idaho |
| Operations | Memory fabrication, assembly, testing and development in the US and Asia |
| Listing and symbol | Nasdaq · MU |
| Reported business lines | Cloud Memory (CMBU) · Core Data Center (CDBU) · Mobile and Client (MCBU) · Automotive and Embedded (AEBU) · All Other |
| Annual reporting date | 2026-09-03 |
| Annual consolidated revenue | 2026-09-03 · 133.188 USD billion |
| Shares issued | 1,277,000,000 · 2026-09-03 · [Filing](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) |
| Shares outstanding | 1,131,423,212 · 2026-10-02 · [Filing](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) |
| Filing | [10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| DRAM | DDR5 provides working memory for PC and server CPUs. LPDDR5X serves power-sensitive devices. GDDR7 feeds the GPU on a graphics card. |
| HBM | Stacked DRAM placed near an accelerator moves data over a wide interface. Customers must qualify memory for their own systems. |
| NAND and SSDs | NAND stores data without power. Solid-state drives add controllers and firmware to serve enterprise servers, PCs and other devices. |
| NOR flash | Embedded devices use this nonvolatile memory for code that must survive a power cycle, including start-up code. |

NVIDIA’s H200 uses Micron’s 24 GB HBM3E stack, built from eight DRAM dies. For Vera Rubin, Micron designed a 36 GB HBM4 stack with twelve dies and began volume shipments in the first quarter of 2026. Both capacities are per stack. The 141 GB in NVIDIA’s H200 SXM specification is the total memory available to one GPU across multiple stacks. [Micron H200 memory production announcement](https://investors.micron.com/news/press-release/2024/Micron-Commences-Volume-Production-of-Industry-Leading-HBM3E-Solution-to-Accelerate-the-Growth-of-AI-02-26-2024/default.aspx) · [NVIDIA H200 SXM specifications](https://docs.nvidia.com/enterprise-reference-architectures/hgx-ai-factory-h100-h200-b200/latest/components.html) · [Micron’s HBM4 shipment announcement](https://investors.micron.com/news/press-release/2026/Micron-in-High-Volume-Production-of-HBM4-Designed-for-NVIDIA-Vera-Rubin-PCIe-Gen6-SSD-and-SOCAMM2-03-16-2026/default.aspx)

| Reporting period | Company operating update |
| --- | --- |
| FY2026 Q4 | Revenue was USD 54.23 billion and operating activities generated USD 43.97 billion in cash. [Company results or filing](https://www.sec.gov/Archives/edgar/data/723125/000072312526000018/a2026q4ex991-pressrelease.htm) |

## Product deep dive

The technical details and figures below come from publicly available company materials reviewed on 2026-11-29. Derived figures are marked `calculated`.

### DRAM

**At a glance.** DRAM holds the data a processor is using. Its contents disappear when the power is off.

**How it works.** A DRAM cell contains one capacitor and one transistor. A charged capacitor represents 1 and an empty one represents 0. The transistor acts as the switch controlling access to the capacitor.

Charge gradually leaks even when the cell sits idle. The memory restores it at regular intervals in a process called refresh.

Moving to a new process generation can fit more bits on a wafer and reduce the cost per bit. Micron calls its successive DRAM processes 1α (alpha), 1β (beta) and 1γ (gamma). The 1γ generation is Micron's first DRAM process to use extreme ultraviolet (EUV) lithography.

In product names, DDR stands for double data rate. It transfers data twice per clock cycle, once on the rising edge and once on the falling edge.

**Specifications.**

| Metric | DDR4 | DDR5 |
| --- | --- | --- |
| Transfer rate | Up to 3,200 MT/s | 4,800–8,800 MT/s |
| Operating voltage | 1.2 V | 1.1 V |
| Capacity per chip | 2–16 Gb | 16 Gb, 24 Gb or 32 Gb |

MT/s measures the number of data transfers per second in millions.

| Process generation | What Micron reported |
| --- | --- |
| 1α | Production of 1α DDR4 began at the Manassas, Virginia, fab in fiscal 2026 |
| 1β | Used for 36 GB, 12-layer HBM4 |
| 1γ | Shipments began in fiscal 2025. Bit density per wafer is more than 30% higher than on 1β. It accounted for more than half of DRAM bit production in Q4 of fiscal 2026 |

**Manufacturing challenges.**

- Cost. Micron says line width, the number of mask layers and process steps, and yield determine manufacturing costs.
- Capacity. Micron says the additional bits made possible by process improvements still leave a need for more wafer capacity. Groundbreaking for its first New York fab took place in January 2026, with the first wafers planned for 2030.

### HBM

**At a glance.** High-bandwidth memory stacks DRAM dies connected by through-silicon vias (TSVs). The [SK hynix article](/en/blog/companies/semiconductors/sk-hynix/) explains the stacking structure and process in more detail.

**How it works.** Micron says it makes HBM from three kinds of wafers: DRAM dies with TSVs, thicker top dies without TSVs and logic dies with TSVs. Only dies that pass testing are stacked on top of the logic die. The top die acts as memory and lends mechanical support to the stack.

Bandwidth depends on the number of I/O pins and the rate at which each pin transfers data.

> Bandwidth (GB/s) = number of pins × data rate per pin (Gbps) ÷ 8

**Specifications.**

| Product | I/O pins | Data rate per pin | Bandwidth | What Micron reported |
| --- | --- | --- | --- | --- |
| HBM3E, 8 layers, 24 GB | 1,024 | More than 9.2 Gbps | More than 1.2 TB/s | Used in NVIDIA's H200 |
| HBM3E, 12 layers, 36 GB | 1,024 | More than 9.2 Gbps | More than 1.2 TB/s | More than half of Micron's HBM shipments in fiscal 2026 |
| HBM4, 12 layers, 36 GB | 2,048 | More than 11 Gbps | More than 2.8 TB/s | Uses the 1β process. 2.3× the bandwidth of HBM3E and more than 20% better power efficiency |
| HBM4, 16 layers, 48 GB | — | — | — | Samples shipped to customers. 33% more capacity than the 12-layer version |

- The 12-layer versions of HBM4 and HBM3E hold the same amount of data. HBM4 moves it faster.
- Micron says it designs and manufactures both the HBM4 logic die, also called the base die, and the DRAM dies in-house.
- Micron says the next product, HBM4E, uses its 1γ process and that it plans to ramp volume production in 2027.

**Manufacturing challenges.**

- Connecting very thin dies through thousands of TSVs calls for greater manufacturing precision, Micron says.
- The 10-K identifies achieving consistent yields and quality across multiple stacked dies as a technical barrier.

### Other products

- NAND. Micron uses the generation names G8 and G9 and makes both TLC and QLC NAND. The [Sandisk article](/en/blog/companies/semiconductors/sandisk/) explains those terms and how the cells work.
- SSDs. Micron began shipping its 245 TB 6600 ION SSD, based on G9 QLC NAND, in fiscal 2026.

### Where Micron fits in the supply chain

Equipment from suppliers such as [Lam Research](/en/blog/companies/semiconductors/lam-research/) → **Wafer processing, assembly and testing (Micron)** → Accelerator, server and device makers such as [NVIDIA](/en/blog/companies/semiconductors/nvidia/)

Micron manufactures in its own fabs and outsources some production steps. It also makes its own HBM base dies. For HBM4, [SK hynix](/en/blog/companies/semiconductors/sk-hynix/) uses a [TSMC](/en/blog/companies/semiconductors/tsmc/) logic process for the base die.

### How Micron earns revenue

| Business unit | Products and customers | Fiscal 2026 revenue (USD billions) |
| --- | --- | --- |
| Cloud Memory Business Unit (CMBU) | Memory for hyperscale cloud customers and HBM for all data center customers | 43.085 |
| Core Data Center Business Unit (CDBU) | Data center SSDs and NAND, and memory for OEMs, enterprises and neocloud customers | 37.592 |
| Mobile and Client Business Unit (MCBU) | Memory and storage for phones and PCs | 36.601 |
| Automotive and Embedded Business Unit (AEBU) | Memory and storage for automotive, industrial and consumer devices | 15.886 |

HBM revenue appears under CMBU in the business-unit breakdown and under DRAM in the product breakdown. Micron recognizes revenue when the customer takes control of the product. Its multiyear agreements with strategic customers use take-or-pay terms, which require customers to pay for committed volumes even if they buy less. Most include a price floor and ceiling.

### How to read the metrics

| Metric | What it means | What to watch for |
| --- | --- | --- |
| Bit shipments | Total memory capacity sold, measured in bits | DRAM and NAND shipments each grew by a percentage in the mid-20s in fiscal 2026. Micron reports an approximate range |
| Average selling price (ASP) | Revenue divided by bits shipped | DRAM ASP rose about 180% and NAND ASP about 200%. These figures include volumes sold under contracts with price limits |
| Business-unit revenue | Revenue broken down by customer market | The product, geographic and business-unit tables present different views of the same revenue |
| Bandwidth and capacity | The amount of data transferred per second and the amount held | A new generation can raise bandwidth while capacity stays the same |

> Revenue growth = (1 + shipment growth) × (1 + price change) − 1

### What the filings leave open

- Standalone HBM revenue. The product breakdown has 3 lines: DRAM, NAND and other.
- The exact share of production by process generation. The company describes it as more than half.
- Customer names. No individual customer represented more than 10% of revenue in fiscal 2026.

### Check your understanding

1. If bit shipments rose 25% and prices rose 180%, how much would DRAM revenue grow? → 1.25 × 2.80 = 3.50×, or a 250% increase `calculated`. Using the figures in the main article gives 100.679 ÷ 28.578 = 3.52× `calculated`. The 10-K reported 252% growth.
2. What bandwidth does the formula give for HBM4? → 2,048 × 11 ÷ 8 = 2,816 GB/s `calculated`, consistent with Micron's reported figure of more than 2.8 TB/s. For HBM3E, 1,024 × 9.2 ÷ 8 gives 1,178 GB/s `calculated`.
3. What is the capacity per die in the 8-layer 24 GB, 12-layer 36 GB and 16-layer 48 GB stacks? → 24 ÷ 8, 36 ÷ 12 and 48 ÷ 16 all give 3 GB `calculated`. The 16-layer version holds 48 ÷ 36 = 1.33× as much as the 12-layer version `calculated`.

### Sources for this section

- [Micron FY2026 10-K (investor relations copy)](https://d18rn0p25nwr6d.cloudfront.net/CIK-0000723125/0c98fec7-7a71-4772-886d-de87a788cf60.html)
- [Micron · DDR5 product information](https://www.micron.com/products/memory/dram-components/ddr5-sdram)
- [Micron · 1γ DRAM technology](https://www.micron.com/products/memory/1gamma-dram-technology)
- [Micron · HBM4 product information](https://www.micron.com/products/memory/hbm/hbm4)
- [Micron · HBM3E product information](https://www.micron.com/products/memory/hbm/hbm3e)
- [Micron · HBM3E for H200 enters volume production (2024-02-26)](https://investors.micron.com/news/press-release/2024/Micron-Commences-Volume-Production-of-Industry-Leading-HBM3E-Solution-to-Accelerate-the-Growth-of-AI-02-26-2024/default.aspx)
- [Micron · HBM4 for Vera Rubin shipments (2026-03-16)](https://investors.micron.com/news/press-release/2026/Micron-in-High-Volume-Production-of-HBM4-Designed-for-NVIDIA-Vera-Rubin-PCIe-Gen6-SSD-and-SOCAMM2-03-16-2026/default.aspx)
- [SK hynix Newsroom · Semiconductor 101 and DRAM refresh](https://news.skhynix.com/en/semiconductor-101-when-semiconductors-sk-hynix-made-their-mark-on-the-world/)
- [SK hynix · HBM4 collaboration with TSMC (2024-04-19)](https://news.skhynix.com/sk-hynix-partners-with-tsmc-to-strengthen-hbm-technological-leadership/)

## Who buys it

Memory is sold to electronics and system manufacturers, hyperscalers and distributors. Direct end-market categories and reportable units can change between years.

On December 3, 2025, Micron announced it would exit the Crucial consumer business. It said it would ship to consumer channels through February 2026 and continue warranty service and support. [Micron announcement](https://investors.micron.com/node/49841/pdf)

No individual customer reached 10% of FY2026 revenue. [10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)

### Revenue by geography

| USD billion | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| US | 13.168 | 24.113 | 91.323 |
| TW | 4.708 | 5.672 | 16.95 |
| CN | 3.045 | 2.639 | 8.338 |
| HK | 1.071 | 1.138 | 6.289 |
| Other Asia Pacific | 1.33 | 1.913 | 5.777 |
| JP | 0.84 | 0.895 | 2.066 |
| Europe | 0.818 | 0.625 | 1.716 |
| Other Countries | 0.131 | 0.383 | 0.729 |

[10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)

## The numbers

### Annual consolidated results

| USD billion | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| Revenue | 25.111 | 37.378 | 133.188 |
| Operating income | 1.304 | 9.77 | 99.34 |
| Operating margin (calculated) | 5.2% | 26.1% | 74.6% |
| Net income attributable to the parent | 0.778 | 8.539 | 84.969 |

### Reported business lines

| USD billion | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| Cloud Memory (CMBU) | 3.792 | 13.524 | 43.085 |
| Core Data Center (CDBU) | 4.984 | 7.229 | 37.592 |
| Mobile and Client (MCBU) | 11.667 | 11.859 | 36.601 |
| Automotive and Embedded (AEBU) | 4.631 | 4.753 | 15.886 |
| All Other | 0.037 | 0.013 | 0.024 |

### Products and services

| USD billion | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| DRAM Products | 17.603 | 28.578 | 100.679 |
| NAND Products | 7.227 | 8.503 | 31.785 |
| Other Product Sales | 0.281 | 0.297 | 0.724 |

### Consolidated results for individual quarters

| USD billion | 2025-05-29 | 2025-08-28 | 2025-11-27 | 2026-02-26 | 2026-05-28 | 2026-09-03 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 9.301 | 11.315* | 13.643 | 23.86 | 41.456 | 54.229* |
| Operating income | 2.169 | 3.654* | 6.136 | 16.135 | 33.318 | 43.751* |
| Operating margin (calculated) | 23.3% | 32.3% | 45.0% | 67.6% | 80.4% | 80.7% |
| Net income attributable to the parent | 1.885 | 3.201* | 5.24 | 13.785 | 28.243 | 37.701* |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| Cash from operations | 8.507 | 17.525 | 89.675 |
| Purchases of property, plant and equipment | 8.386 | 15.857 | 30.712 |
| Share repurchases | 0.3 | 0 | 0.65 |
| Cash dividends | 0.513 | 0.522 | 0.61 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### DRAM, HBM and NAND
[Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/) and [SK hynix](/en/blog/companies/semiconductors/sk-hynix/) also sell DRAM and HBM, which hold data for processing. [Sandisk](/en/blog/companies/semiconductors/sandisk/) and Kioxia are further peers in NAND, which retains data when power is off. · [Micron FY2026 10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)

### Who buys the memory
[NVIDIA](/en/blog/companies/semiconductors/nvidia/) names Micron, SK hynix and Samsung as memory suppliers in its filing. It does not disclose the volume it buys from each. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)

### Who supplies the fabs
[Lam Research](/en/blog/companies/semiconductors/lam-research/) names memory companies Micron, SK hynix and Samsung, as well as foundry [TSMC](/en/blog/companies/semiconductors/tsmc/), among its significant equipment customers. · [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) · 2026-10-09
- [10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/0000723125-26-000023-index.htm) · 2026-10-09
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/723125/000072312526000018/a2026q4ex991-pressrelease.htm) · 2026-09-30
- [10-Q](https://www.sec.gov/Archives/edgar/data/723125/000072312526000015/0000723125-26-000015-index.htm) · 2026-06-25
- [10-Q](https://www.sec.gov/Archives/edgar/data/723125/000072312525000046/0000723125-25-000046-index.htm) · 2025-12-18
- [10-Q](https://www.sec.gov/Archives/edgar/data/723125/000072312526000006/0000723125-26-000006-index.htm) · 2026-03-19
- [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000723125.json)

Original sources checked November 26, 2026 · [1](https://www.sec.gov/Archives/edgar/data/723125/000072312526000015/mu-20260528.htm) · [2](https://www.sec.gov/Archives/edgar/data/723125/000072312526000018/a2026q4ex991-pressrelease.htm) · [3](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)
