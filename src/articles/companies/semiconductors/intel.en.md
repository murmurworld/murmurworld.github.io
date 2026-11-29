---
title: "Intel"
description: "Intel designs PC and server CPUs and runs wafer factories. Intel Foundry also offers production services to external customers."
study:
  question: Why show Intel Foundry’s internal sales at all?
  answer: Assigning revenue and costs to manufacturing lets readers see the economics of running the factories separately from designing and selling processors. For group sales use consolidated revenue after eliminations, and for third-party manufacturing business use the external customer amount in the segment note.
  source: https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm
---

Intel designs PC and server CPUs and runs wafer factories. Intel Foundry also offers production services to external customers.

| Basic information | Details |
| --- | --- |
| Principal office | Santa Clara, California |
| Operations | Wafer fabrication, research, assembly and testing in the US and internationally |
| Listing and symbol | Nasdaq · INTC |
| Reported business lines | Client Computing Group Datacenter and AI and Network and Edge · Intel Foundry · All Other · Intersegment Elimination |
| Annual reporting date | 2025-12-27 |
| Annual consolidated revenue | 2025-12-27 · 52.853 USD billion |
| Fiscal year-to-date consolidated revenue | 2025-12-28 – 2026-09-26 · 46.218 USD billion |
| Shares issued | 5,310,000,000 · 2026-09-26 · [Filing](https://www.sec.gov/Archives/edgar/data/50863/000005086326000191/intc-20260926.htm) |
| Shares outstanding | 5,315,000,000 · 2026-10-23 · [Filing](https://www.sec.gov/Archives/edgar/data/50863/000005086326000191/intc-20260926.htm) |
| Filing | [10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Client processors | Core and Core Ultra processors run notebook and desktop applications. Intel supplies these components to PC manufacturers and the distribution channel. |
| Server CPUs and accelerators | Xeon processors run data center workloads. Specialized accelerators handle selected computational tasks alongside the host processor. |
| Network and custom silicon | Network interfaces and related silicon connect computing and communications equipment. Design wins depend on the customer's system architecture. |
| Intel Foundry | Wafer fabrication, packaging and process services let customers turn a chip design into physical devices. Intersegment sales to Intel products must be reconciled when reading consolidated revenue. |

| Reporting period | Company operating update |
| --- | --- |
| 2026 Q3 | Data Center and AI generated USD 7.3 billion and the Client Computing and Physical AI Group (CCPG, formerly CCG) generated USD 8.1 billion. [Company results or filing](https://www.sec.gov/Archives/edgar/data/50863/000005086326000191/intc-20260926.htm) |

A Xeon 6 package connects compute dies made on Intel 3 with I/O dies made on Intel 7. For some other products Intel turns to TSMC to fabricate individual dies. In the third quarter of 2026, Intel Foundry reported $6.7 billion in revenue, of which $411 million came from external customers. [Intel annual filing on manufacturing](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm) · [Quarterly filing on foundry revenue](https://www.intc.com/filings-reports/all-sec-filings/content/0000050863-26-000191/intc-20260926.htm)

## Product deep dive

The explanations and figures draw on Intel’s public disclosures and were checked on 2026-11-29. Derived values are marked `calculated`.

### x86 processors

**What they do.** These CPUs execute instructions from programs running on PCs and servers.

**How they work.** x86 is an instruction set, the set of commands a CPU understands. Programs can carry over to processors that support the same instructions. They still need any specific instruction extensions or operating system they depend on. Intel says x86 has been a foundation of PCs and data centers for more than 40 years.

Intel builds products such as Xeon 6 from smaller pieces called tiles and connects them in one package. On the same process, a smaller die can be less likely to contain a defect. Intel can choose a process for each tile based on cost and performance, with an additional packaging step to join them. Xeon 6 also comes in two core designs.

- P-cores handle compute-intensive workloads such as AI and high-performance computing.
- E-cores serve cloud workloads with many smaller tasks that can run side by side.

**Figures.**

| Segment | Products | 2025 revenue | 2025 operating income | Operating margin |
| --- | --- | --- | --- | --- |
| CCG | PC processors, including Core Ultra | $32.228 billion | $9.317 billion | 29% |
| DCAI | Xeon server processors and AI accelerators | $16.919 billion | $3.422 billion | 20% |

Operating income includes the transfer prices the product segments pay Intel Foundry as a cost.

**What makes it difficult.**

- Packaging: Tiles make design and manufacturing more complex. Intel says this adds cost compared with making the product on one die.
- External sourcing: TSMC makes some of the tiles. If a tile is unavailable, Intel cannot finish assembling the products that need it.
- Competitors’ manufacturing: Intel says most of its competitors rely on foundries such as TSMC and Samsung.

### Intel Foundry

**What it does.** It manufactures and packages chips for Intel’s own products and for outside customers.

**How it works.** Intel introduced two changes with Intel 18A, its most advanced process.

- RibbonFET: The gate wraps all the way around ribbon-shaped nanosheet channels. The transistor can deliver the current of several fins in less space.
- PowerVia: Power wiring moves to the back of the chip, freeing up space for signal wires on the front.

**Figures.**

| Process | Start of high-volume manufacturing, as reported in the 10-K | Intel’s description | Products |
| --- | --- | --- | --- |
| Intel 7 | 2017 | Improved several times | 13th- and 14th-generation Core. A majority of Intel’s internal production in 2025 |
| Intel 4 | 2023 | Intel’s first process to use EUV lithography | Core Ultra Series 1 |
| Intel 3 | 2024 | A derivative of Intel 4 | Xeon 6 |
| Intel 18A | Late 2025 | RibbonFET and PowerVia | Core Ultra Series 3 |
| Intel 14A | In development | Designed with high-NA EUV in mind | Designed for external customers from the outset |

In its 2025 annual report, Intel dates the start of high-volume manufacturing for Intel 7 to 2017. The company announced the Intel 7 name for its enhanced 10 nm SuperFin process in 2021. [Intel’s 2021 process naming announcement](https://www.intc.com/news-events/press-releases/detail/1486/intel-accelerates-process-and-packaging-innovations)

**What makes it difficult.**

- Volume: Intel says production for its own products alone does not support the cost structure of EUV processes.
- Customers: Intel says it has yet to secure a major external foundry customer for any process. It has said it may pause or discontinue Intel 14A and later process development if it cannot secure one for 14A.
- Conflicts of interest: Many large prospective customers design chips without owning fabs and compete with Intel Products. Intel says it has to address their concerns about protecting confidential information.

### Where it fits in the supply chain

Design (Intel Products) → **wafer fabrication and packaging (Intel Foundry)** → PC manufacturers and server operators

Intel houses both stages in one company. It competes for outside manufacturing orders with [TSMC](/en/blog/companies/semiconductors/tsmc/) and [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/). In processors, it competes with [AMD](/en/blog/companies/semiconductors/amd/).

### How it earns revenue

Intel reports its product and foundry operations separately. The structure allows readers to see the product business much as they would a fabless chip designer and the foundry as a manufacturing business. Intel Foundry transfers wafers to Intel Products at prices intended to approximate market rates. Intel Products records those prices as costs. Intel eliminates the internal revenue when it consolidates its accounts.

| Revenue stream or adjustment | Basis | Reported figures |
| --- | --- | --- |
| Intel Products (CCG and DCAI) | Processors sold to outside customers | $49.147 billion in 2025 |
| Intel Foundry, internal | Wafers, assembly and testing | About $17.5 billion in 2025 |
| Intel Foundry, external | Wafers and packaging for outside customers | $307 million in 2025, $411 million in Q3 2026 |
| Intersegment eliminations | Amount deducted on consolidation | −$17.683 billion in 2025 |

Intel records internal sales after wafer testing is complete and ownership has transferred. It records external product sales when control passes to the customer.

Idle capacity costs arise when a fab operates below normal levels. Intel expenses some fixed manufacturing costs immediately through cost of sales because those costs cannot be allocated to inventory. Intel Foundry recorded $493 million in 2025, $174 million in 2024 and $834 million in 2023.

### How to read the metrics

| Metric | What it measures | What to check |
| --- | --- | --- |
| Intel Foundry revenue | Internal and external sales combined | Outside customers accounted for 1.7% in 2025 `calculated` |
| Intel Foundry operating loss | −$10.318 billion in 2025 | Includes asset impairments and accelerated depreciation of $950 million in 2025 and $3.3 billion in 2024 |
| Idle capacity costs | Fixed factory costs that cannot be allocated to inventory when output is low | Intel discloses the cost but gives no utilization rate |
| CCG and DCAI revenue | Revenue from external customers | In its Q3 2026 report, Intel refers to CCG by its new name, CCPG |

### What the filings leave open

- Wafer volumes and yields by process
- Transfer prices for individual transactions. Intel describes the pricing as close to market rates.
- Revenue by external foundry customer

### Check your understanding

1. How do the segments add up to 2025 consolidated revenue? → 49.147 + 17.826 + 3.563 − 17.683 = $52.853 billion `calculated`. This matches the consolidated revenue table below.
2. What happens when you do the same with operating income? → 12.739 − 10.318 + 0.264 − 5.518 + 0.619 = −$2.214 billion `calculated`. The 5.518 is unallocated corporate expense and 0.619 is the intersegment elimination. Foundry losses and corporate expenses exceeded the 12.739 earned by Intel Products.
3. What share of Intel Foundry revenue came from external customers? → In 2025, 0.307 ÷ 17.826 = 1.7% `calculated`. In Q3 2026, $411 million ÷ $6.7 billion = 6.1% `calculated`. The 10-Q attributes the quarterly increase in external revenue to a one-time foundry agreement.

### Sources for this section

- [Intel 2025 10-K](https://www.intc.com/filings-reports/all-sec-filings/content/0000050863-26-000011/intc-20251227.htm)
- [Intel Q3 2026 10-Q](https://www.intc.com/filings-reports/all-sec-filings/content/0000050863-26-000191/intc-20260926.htm)

## Who buys it

Computer manufacturers buy processors, cloud operators buy server platforms, and foundry customers contract for fabrication or packaging.

The same Xeon generation can reach a customer in two different ways. Lenovo’s ThinkSystem SR650 V4 accepts up to two Xeon 6 processors and lets the buyer configure memory and storage. AWS runs EC2 M8i instances on a custom Xeon 6. A company can buy the Lenovo server for its own racks or rent computing capacity from AWS. [Lenovo system specifications](https://lenovopress.lenovo.com/lp2127-thinksystem-sr650-v4-server) · [AWS M8i announcement](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-ec2-m8i-and-m8i-flex-instances-generally-available/)

The three largest customers accounted for 19%, 12% and 12% of 2025 consolidated net revenue. The filing identifies them as A, B and C. [10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

### Revenue by geography

| USD billion | 2023-12-30 | 2024-12-28 | 2025-12-27 |
| --- | --- | --- | --- |
| US | 13.958 | 12.994 | 15.757 |
| China Including Hong Kong | 14.854 | 15.532 | 12.694 |
| SG | 8.602 | 10.187 | 9.535 |
| TW | 6.867 | 7.804 | 7.672 |
| Other Countries | 9.947 | 6.584 | 7.195 |

[10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

## The numbers

### Annual consolidated results

| USD billion | 2023-12-30 | 2024-12-28 | 2025-12-27 |
| --- | --- | --- | --- |
| Revenue | 54.228 | 53.101 | 52.853 |
| Operating income | 0.093 | -11.678 | -2.214 |
| Operating margin (calculated) | 0.2% | -22.0% | -4.2% |
| Net income attributable to the parent | 1.689 | -18.756 | -0.267 |

### Reported business lines

| USD billion | 2023-12-30 | 2024-12-28 | 2025-12-27 |
| --- | --- | --- | --- |
| Client Computing Group Datacenter and AI and Network and Edge | 48.285 | 49.471 | 49.147 |
| Client Computing Group | 32.305 | 33.346 | 32.228 |
| Datacenter and AI | 15.98 | 16.125 | 16.919 |
| Intel Foundry | 18.504 | 17.317 | 17.826 |
| All Other | 5.463 | 3.601 | 3.563 |
| Intersegment Elimination | -18.024 | -17.288 | -17.683 |

### Consolidated results for individual quarters

| USD billion | 2025-06-28 | 2025-09-27 | 2025-12-27 | 2026-03-28 | 2026-06-27 | 2026-09-26 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 12.859 | 13.653 | 13.674* | 13.577 | 16.128 | 16.513 |
| Operating income | -3.176 | 0.683 | 0.58* | -3.136 | 1.796 | 2.522 |
| Operating margin (calculated) | -24.7% | 5.0% | 4.2% | -23.1% | 11.1% | 15.3% |
| Net income attributable to the parent | -2.918 | 4.063 | -0.591* | -3.728 | -11.033 | 3.32 |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2023-12-30 | 2024-12-28 | 2025-12-27 |
| --- | --- | --- | --- |
| Cash from operations | 11.471 | 8.288 | 9.697 |
| Purchases of property, plant and equipment | 25.75 | 23.944 | 14.646 |
| Share repurchases | 0 | — | — |
| Cash dividends | 3.088 | 1.599 | 0 |

### Consolidated year-to-date comparison

| USD billion | 2024-12-29 – 2025-09-27 | 2025-12-28 – 2026-09-26 |
| --- | --- | --- |
| Revenue | 39.179 | 46.218 |
| Operating income | -2.794 | 1.182 |
| Net income attributable to the parent | 0.324 | -11.441 |
| Cash from operations | 5.409 | 13.184 |
| Purchases of property, plant and equipment | 11.158 | 10.216 |
| Cash dividends | 0 | — |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### PC and server CPUs
Core is Intel’s PC processor line and Xeon is its server line. [AMD](/en/blog/companies/semiconductors/amd/) competes with Ryzen in PCs and EPYC in servers. · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm) · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm)

### AI accelerators
These chips handle demanding calculations for tasks such as training AI models and generating their responses. [NVIDIA](/en/blog/companies/semiconductors/nvidia/) and [AMD](/en/blog/companies/semiconductors/amd/) sell products in this market, and Intel entered it with Gaudi. Some cloud operators use accelerators that they design themselves. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

### Contract chipmaking (foundry)
A foundry manufactures chips that customers design. [TSMC](/en/blog/companies/semiconductors/tsmc/) and [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/) offer this service, and Intel Foundry also takes outside orders. In 2025, most of Intel Foundry’s business supported Intel’s own products. Intel also hires TSMC to make parts of some products, so TSMC is both a foundry rival and a supplier to Intel’s product business. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm) · 2026-01-23
- [10-Q](https://www.sec.gov/Archives/edgar/data/50863/000005086326000191/0000050863-26-000191-index.htm) · 2026-10-30
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/50863/000005086326000191/intc-20260926.htm) · 2026-10-30
- [10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/0000050863-26-000011-index.htm) · 2026-01-23
- [10-Q](https://www.sec.gov/Archives/edgar/data/50863/000005086326000157/0000050863-26-000157-index.htm) · 2026-07-24
- [10-Q](https://www.sec.gov/Archives/edgar/data/50863/000005086326000079/0000050863-26-000079-index.htm) · 2026-04-24
- [10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086324000010/0000050863-24-000010-index.htm) · 2024-01-26
- [10-Q](https://www.sec.gov/Archives/edgar/data/50863/000005086325000179/0000050863-25-000179-index.htm) · 2025-11-06
- [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000050863.json)

Original sources checked November 26, 2026 · [1](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm) · [2](https://www.sec.gov/Archives/edgar/data/50863/000005086326000191/intc-20260926.htm)
