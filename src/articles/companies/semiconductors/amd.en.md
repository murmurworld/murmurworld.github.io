---
title: "AMD"
description: "AMD designs CPUs for servers and PCs, graphics processors and AI accelerators. External foundries manufacture the chips."
study:
  question: Can AMD immediately make more EPYC processors when server orders rise?
  answer: AMD designs and sells server CPUs but outsources wafer fabrication. To see whether orders can turn into shipments, look beyond chip performance to the wafer capacity, assembly and testing capacity available for that design.
  source: https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm
---

AMD designs CPUs for servers and PCs, graphics processors and AI accelerators. External foundries manufacture the chips.

| Basic information | Details |
| --- | --- |
| Principal office | Santa Clara, California |
| Operations | Design centers and external wafer fabrication, assembly and test partners |
| Listing and symbol | Nasdaq · AMD |
| Reported business lines | Datacenter · Client and Gaming · Embedded |
| Annual reporting date | 2025-12-27 |
| Annual consolidated revenue | 2025-12-27 · 34.639 USD billion |
| Fiscal year-to-date consolidated revenue | 2025-12-28 – 2026-09-26 · 35.166 USD billion |
| Shares issued | Common Stock 1,640,000,000 · 2026-09-26 · [Filing](https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm) |
| Shares outstanding | 1,640,087,251 · 2026-10-28 · [Filing](https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm) |
| Filing | [10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| EPYC server CPUs | A server's general-purpose processor runs operating systems, databases and other workloads. EPYC processors can share a rack with dedicated AI accelerators. |
| Instinct accelerators | Customers install these processors in servers to train models or run inference. ROCm software connects developers' tools to the hardware. |
| Ryzen PC processors | Notebook and desktop makers buy these processors to run ordinary applications, with integrated graphics or AI engines on selected models. |
| Gaming chips | Radeon GPUs render images. Semi-custom system-on-chips combine processing functions for console manufacturers. |
| Embedded and adaptive computing | FPGAs can be reconfigured after manufacture. Engineers use them and embedded processors in communications, industrial control and other specialized equipment. |

| Reporting period | Company operating update |
| --- | --- |
| 2026 Q3 | Data Center generated USD 8.5 billion, or 64% of revenue. [Company results or filing](https://www.sec.gov/Archives/edgar/data/2488/000000248826000188/q32026991.htm) |

## Product deep dive

The technical explanations and figures draw on public company materials, checked on November 29, 2026. Figures marked `calculated` are worked out from the published data.

### CPUs (EPYC and Ryzen)

**In brief.** A CPU runs the instructions in a program. EPYC goes into servers and Ryzen into PCs.

**How it works.** An instruction set defines the commands a CPU understands. EPYC and Ryzen use the x86 instruction set, so enterprise software written for x86 can run on EPYC. Intel maintains the instruction set.

A core is a unit that runs instructions. Cloud providers rent out computing capacity as virtual CPUs (vCPUs) mapped to the processor's cores. More cores let a server host more vCPUs. AMD builds a CPU from several smaller dies called chiplets and puts them together in one package.

**Specifications.**

| Product | Manufacturer's specifications |
| --- | --- |
| EPYC 9005 series | Up to 192 cores (Zen 5 or Zen 5c), memory up to DDR5-6400 |
| EPYC 9965 | 192 cores, 500 W thermal design power (TDP) |

**What makes it difficult.**

- Operating system support is an ongoing requirement for selling x86 products. AMD says it depends on Microsoft's support.
- TSMC fabricates all AMD CPU and GPU wafers on 7 nm and smaller process nodes.

### AI accelerators (Instinct)

**In brief.** Instinct GPUs train and run AI models in data centers.

**How it works.** Instinct uses AMD's CDNA architecture. ROCm is its open software stack of compilers, libraries and runtimes for AMD GPUs. HIPIFY helps port code written for CUDA. AMD has also previewed Helios, a rack design that puts CPUs, GPUs and networking in one system.

**Specifications.**

| Metric | Instinct MI355X |
| --- | --- |
| Memory | 288 GB (HBM3E) |
| Memory bandwidth | 8 TB/s |
| Board power | 1,400 W |
| Process nodes | TSMC 3 nm and 6 nm |
| Transistor count | 185 billion |

**What makes it difficult.**

- **Export controls.** Since April 2025, sales of the MI308 to China have required a license. The requirement led to an inventory charge of about $440 million.
- **Customers' own designs.** Some customers develop their own data center processors and accelerators.

### Embedded products and FPGAs

**In brief.** This business sells embedded processors and FPGAs, chips with circuits that can be reconfigured after manufacturing.

**How it works.** A conventional chip has its circuitry fixed at the factory. A field-programmable gate array (FPGA) lets customers configure its logic and change it again later. An adaptive system-on-chip combines FPGA logic with a processor. These chips go into aerospace and defense systems, cars, industrial equipment, communications gear, and test and measurement instruments.

Customers use them for a long time. AMD says FPGAs are typically used for more than 15 years. It plans to supply its 7 Series through 2040 and UltraScale+ through 2045. The 7 Series uses a 28 nm process and UltraScale+ uses TSMC's 16 nm process.

### Where AMD fits in the supply chain

Design (**AMD**) → wafer fabrication ([TSMC](/en/blog/companies/semiconductors/tsmc/), GlobalFoundries, UMC, [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/)) → assembly, testing and packaging (joint ventures with Tongfu, plus SPIL and KYEC) → server and PC manufacturers, cloud providers

AMD uses outside foundries for all of its wafers. It uses GlobalFoundries for 12 nm and 14 nm products and has a contract securing an annual allocation through 2026. It competes with [Intel](/en/blog/companies/semiconductors/intel/) in CPUs and [NVIDIA](/en/blog/companies/semiconductors/nvidia/) in accelerators.

### How AMD makes money

| Segment | What it sells | What customers pay for | 2025 revenue | 2025 operating income |
| --- | --- | --- | --- | --- |
| Data Center | EPYC, Instinct and data center FPGAs | Each chip | $16.635 billion | $3.6 billion |
| Client and Gaming | Ryzen, Radeon and semi-custom SoCs (chips designed with customers) | Each chip, with development fees for semi-custom products | $14.55 billion | $2.9 billion |
| Embedded | Embedded CPUs, FPGAs and adaptive SoCs | Each chip | $3.454 billion | $1.2 billion |
| All Other (outside the segments) | $2.3 billion in amortization of acquired intangible assets and $1.6 billion in stock-based compensation | — | — | $4.0 billion loss |

AMD recognizes standard product revenue when it ships to customers. It recognizes revenue from custom products over the production period. Segment costs include materials and outsourced manufacturing. Purchase commitments include wafers and substrates, cloud services and software licenses.

### How to read the metrics

| Metric | What it measures | What to watch for |
| --- | --- | --- |
| Data Center revenue | $8.5 billion in Q3 2026, or 64% of total revenue | Combines EPYC, Instinct and other data center chips |
| Segment operating income | Segment revenue after the segment's costs and expenses | Amortization of acquired intangible assets and stock-based compensation appear in All Other |
| Client revenue | $10.64 billion in 2025 and $7.054 billion a year earlier | AMD attributes the change to processor shipments rising 31% and average selling prices rising 15% |
| Gross margin | 50% in 2025 and 49% in 2024 | The 2025 figure includes the MI308 inventory charge |
| Purchase commitments | About $12.2 billion at the end of 2025 | Combines purchases of wafers and substrates, cloud services and software licenses |

### What the filings leave open

- Separate revenue figures for EPYC and Instinct
- Wafer purchases by foundry, including volumes and prices
- Semi-custom revenue by customer

### Check your understanding

1. How much does revenue grow if shipments rise 31% and the average selling price rises 15%? → 1.31 × 1.15 = 1.51, or 51% growth `calculated`. The client revenue figures give the same ratio. 10.64 ÷ 7.054 = 1.51 `calculated`.
2. How much memory and power do 8 MI355X accelerators add up to? → 288 × 8 = 2,304 GB `calculated`. 1,400 × 8 = 11,200 W, or 11.2 kW `calculated`.
3. Does the combined operating income of the three segments match consolidated operating income? → $3.6 billion + $2.9 billion + $1.2 billion = $7.7 billion `calculated`. Consolidated operating income was $3.694 billion. The roughly $4 billion difference is the loss in All Other `calculated`.

### Sources for this section

- [AMD 2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm)
- [AMD EPYC 9005 Series](https://www.amd.com/en/products/processors/server/epyc/9005-series.html)
- [AMD Instinct MI355X](https://www.amd.com/en/products/accelerators/instinct/mi350/mi355x.html)
- [AMD ROCm](https://www.amd.com/en/products/software/rocm.html)
- [AMD FPGAs](https://www.amd.com/en/products/adaptive-socs-and-fpgas/fpga.html)

## Who buys it

Cloud and enterprise servers, PC makers, console manufacturers and design engineers buy processors for different workloads.

No single customer reached 10% of consolidated net revenue in FY2024 or FY2025. [10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm)

### Revenue by geography

| USD billion | 2023-12-30 | 2024-12-28 | 2025-12-27 |
| --- | --- | --- | --- |
| US | 7.837 | 8.693 | 11.363 |
| CN | 3.417 | 6.231 | 7.751 |
| TW | 1.841 | 3.301 | 5.186 |
| SG | 2.231 | 3.614 | 4.284 |
| Other Countries | 7.354 | 3.946 | 6.055 |

[10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm)

## The numbers

### Annual consolidated results

| USD billion | 2023-12-30 | 2024-12-28 | 2025-12-27 |
| --- | --- | --- | --- |
| Revenue | 22.68 | 25.785 | 34.639 |
| Operating income | 0.401 | 1.9 | 3.694 |
| Operating margin (calculated) | 1.8% | 7.4% | 10.7% |
| Net income attributable to the parent | 0.854 | 1.641 | 4.335 |

### Reported business lines

| USD billion | 2023-12-30 | 2024-12-28 | 2025-12-27 |
| --- | --- | --- | --- |
| Datacenter | 6.496 | 12.579 | 16.635 |
| Client and Gaming | 10.863 | 9.649 | 14.55 |
| Client | 4.651 | 7.054 | 10.64 |
| Gaming | 6.212 | 2.595 | 3.91 |
| Embedded | 5.321 | 3.557 | 3.454 |

### Consolidated results for individual quarters

| USD billion | 2025-06-28 | 2025-09-27 | 2025-12-27 | 2026-03-28 | 2026-06-27 | 2026-09-26 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 7.685 | 9.246 | 10.27* | 10.253 | 11.536 | 13.377 |
| Operating income | -0.134 | 1.27 | 1.752* | 1.476 | 1.99 | 2.832 |
| Operating margin (calculated) | -1.7% | 13.7% | 17.1% | 14.4% | 17.3% | 21.2% |
| Net income attributable to the parent | 0.872 | 1.243 | 1.511* | 1.383 | 2.297 | 2.428 |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2023-12-30 | 2024-12-28 | 2025-12-27 |
| --- | --- | --- | --- |
| Cash from operations | 1.667 | 3.041 | 7.709 |
| Purchases of property, plant and equipment | 0.546 | 0.636 | 0.974 |
| Share repurchases | 0.985 | 0.862 | 1.316 |

### Consolidated year-to-date comparison

| USD billion | 2024-12-29 – 2025-09-27 | 2025-12-28 – 2026-09-26 |
| --- | --- | --- |
| Revenue | 24.369 | 35.166 |
| Operating income | 1.942 | 6.298 |
| Net income attributable to the parent | 2.824 | 6.108 |
| Cash from operations | 5.109 | 6.523 |
| Purchases of property, plant and equipment | 0.752 | 1.845 |
| Share repurchases | 1.316 | 0.221 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### PC and server CPUs
AMD designs Ryzen for PCs and EPYC for servers. In those markets, compare them with the Core and Xeon product lines from [Intel](/en/blog/companies/semiconductors/intel/). · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

### Data center AI accelerators
AMD Instinct and accelerators from [NVIDIA](/en/blog/companies/semiconductors/nvidia/) are used to train and run AI models. Intel entered this market with Gaudi, and some cloud operators design accelerators of their own. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

### Who makes the chips
AMD designs the chips, and foundries such as [TSMC](/en/blog/companies/semiconductors/tsmc/) fabricate them on wafers. AMD also names GlobalFoundries, UMC and [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/) as manufacturers for parts of its product portfolio. · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm)

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) · 2026-02-04
- [10-Q](https://www.sec.gov/Archives/edgar/data/2488/000000248826000123/amd-20260627.htm) · 2026-08-05
- [10-Q](https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/0000002488-26-000191-index.htm) · 2026-11-04
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/2488/000000248826000188/q32026991.htm) · 2026-11-03
- [Filing cover](https://www.sec.gov/Archives/edgar/data/2488/000000248826000188/amd-20261103.htm)
- [Filing](https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm) · 2026-11-04
- [10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/0000002488-26-000018-index.htm) · 2026-02-04
- [10-Q](https://www.sec.gov/Archives/edgar/data/2488/000000248826000123/0000002488-26-000123-index.htm) · 2026-08-05
- [10-Q](https://www.sec.gov/Archives/edgar/data/2488/000000248826000076/0000002488-26-000076-index.htm) · 2026-05-06
- [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000002488.json)

Original sources checked November 26, 2026 · [1](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) · [2](https://www.sec.gov/Archives/edgar/data/2488/000000248826000188/q32026991.htm) · [3](https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm)
