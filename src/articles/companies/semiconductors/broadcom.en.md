---
title: "Broadcom"
description: "Broadcom designs data-center switching chips and custom accelerators for large customers. Its infrastructure software business includes VMware."
study:
  question: How do two kinds of Broadcom data-center chip serve different jobs?
  answer: A custom accelerator is designed around a particular customer’s computing workload. Ethernet switch chips route data between servers, so their deployment depends on the network layout even where the same facility also uses a custom accelerator.
  source: https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm
---

Broadcom designs data-center switching chips and custom accelerators for large customers. Its infrastructure software business includes VMware.

| Basic information | Details |
| --- | --- |
| Principal office | Palo Alto, CA |
| Operations | Semiconductor design and manufacturing activities alongside enterprise software operations |
| Listing and symbol | Nasdaq · AVGO |
| Reported business lines | Semiconductor Solutions · Infrastructure Software |
| Annual reporting date | 2025-11-02 |
| Annual consolidated revenue | 2025-11-02 · 63.887 USD billion |
| Fiscal year-to-date consolidated revenue | 2025-11-03 – 2026-08-02 · 71.089 USD billion |
| Shares issued | 4,774,000,000 · 2026-08-02 · [Filing](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000080/avgo-20260802.htm) |
| Shares outstanding | 4,773,629,865 · 2026-08-28 · [Filing](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000080/avgo-20260802.htm) |
| Filing | [10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Custom AI silicon | Broadcom helps data center customers design and implement accelerators for their own computing workloads instead of buying a general-purpose GPU alone. |
| Ethernet and network silicon | Switch and routing chips direct packets across networks. Connectivity and storage components also connect servers to network or storage infrastructure. |
| Wireless and broadband components | Radio-frequency filters and connectivity chips serve handset and networking equipment makers. Broadband and industrial semiconductor products address additional end markets. |
| Infrastructure software | VMware virtualization software lets customers share physical servers across workloads. Mainframe, security and related software generally generates license, subscription or support revenue. |

| Reporting period | Company operating update |
| --- | --- |
| FY2026 Q3 | AI semiconductor revenue reached USD 16.7 billion. [Company results or filing](https://investors.broadcom.com/node/64671/pdf) |

## Product deep dive

The technical explanations and figures draw on public company materials, checked on November 29, 2026. Figures marked `calculated` are worked out from the published data.

### Custom AI chips

**In brief.** Broadcom and its customers co-design chips for each customer's AI workloads. Broadcom calls these chips XPUs.

**How it works.** An application-specific integrated circuit (ASIC) has circuitry built for a specific purpose. Multiple customers can buy and use the same general-purpose GPU. For a custom chip, Broadcom works with one customer to build circuitry around its workload. Broadcom describes the division of work as follows.

| Area | Who handles it |
| --- | --- |
| Compute architecture | Customer |
| Design flow and performance optimization | Broadcom |
| Network I/O architecture and implementation | Broadcom |
| Packaging (2.5D, 3D and silicon photonics) | Broadcom |

In 2.5D packaging, several dies sit side by side on an interposer that connects them. Broadcom's 3.5D XDSiP adds 3D stacking on top of that arrangement. The two dies are bonded face to face (F2F), with their circuit sides facing each other.

**Specifications.**

- **Signal density between the bonded dies.** 7 times that of face-to-back (F2B) bonding.
- **Power at the die-to-die interface.** One tenth of a side-by-side connection.
- **Silicon in one package.** More than 6,000 mm², with up to 12 HBM stacks.
- **Timeline.** Broadcom announced the technology on 2024-12-05 and announced shipments of a 2 nm custom chip on 2026-02-26.

**What makes it difficult.**

- Spreading the dies over a larger flat area runs into limits on the reticle field (the area printed in one exposure), the interposer and the package.
- The decision to use a custom chip is made with each customer during design.

### Ethernet switch chips

**In brief.** A switch chip decides where data should go and forwards it between servers.

**How it works.** A switch has several ports. It reads the address on a packet arriving at one port and forwards the packet to the appropriate outgoing port. A switch chip's aggregate throughput is the port count multiplied by the port speed.

AI training traffic often consists of a small number of large flows. Tomahawk can distribute them across multiple paths and manage congestion. Chips with higher port counts can reduce the number of switching tiers.

**Specifications.**

| Chip | Aggregate throughput | Port configurations | Process node |
| --- | --- | --- | --- |
| Tomahawk 5 (BCM78900) | 51.2 Tb/s | 64 × 800GbE, 128 × 400GbE or 256 × 200GbE | 5 nm |
| Tomahawk 6 (BCM78910) | 102.4 Tb/s | 64 × 1.6TbE, 128 × 800GbE, 256 × 400GbE or 512 × 200GbE | 3 nm |

- An 800GbE Ethernet port carries 800 gigabits per second.
- Tomahawk 5 contains 512 high-speed 100G SerDes circuits.
- Tomahawk 6 connects more than 100,000 XPUs in a two-tier network using 200 Gbps links.

### Infrastructure software

**In brief.** Software such as VMware lets businesses run their own servers like a cloud.

**How it works.** VMware Cloud Foundation (VCF) turns an organization's data center into a private cloud. It runs virtual machines and containers together. Broadcom sells VCF by subscription, and customers can use their subscriptions across their own data centers, external clouds and edge deployments. The segment also includes mainframe and cybersecurity software.

### Where Broadcom fits in the supply chain

Design (**Broadcom**) → wafer fabrication ([TSMC](/en/blog/companies/semiconductors/tsmc/)) → packaging → cloud companies and networking equipment vendors

Broadcom runs some fabs and outsources the remaining wafer fabrication. In FY2025, TSMC made about 95% of the wafers Broadcom outsourced. In AI data centers, some of its chips serve the same workloads as [NVIDIA's](/en/blog/companies/semiconductors/nvidia/) accelerator and networking products.

### How Broadcom makes money

| Segment | What customers pay for | Revenue figures |
| --- | --- | --- |
| Semiconductor Solutions | Each chip, sometimes through a distributor | $36.858 billion (year ended 2025-11-02) |
| Infrastructure Software | Subscription contracts and other sales | $27.029 billion (year ended 2025-11-02) |

In Q3 FY2026, Semiconductor Solutions generated $20,839 million in revenue and Infrastructure Software generated $8,752 million. Those figures account for 70% and 30% of total revenue, respectively `calculated`. Semiconductor costs include the price Broadcom pays foundries for wafers.

### How to read the metrics

| Metric | What it measures | What to watch for |
| --- | --- | --- |
| AI semiconductor revenue | $16.7 billion in Q3 FY2026 | Broadcom discusses demand for custom AI accelerators and networking together. It reports segments on a different basis |
| Revenue share from one distributor | 32% in FY2025 | The distributor aggregates orders from several end customers |
| Gross margin | 69% in Q3 FY2026 `calculated` | Cost of revenue includes $1,499 million in amortization of acquired intangible assets |
| Product revenue and subscription and service revenue | $44.847 billion and $19.04 billion, respectively, in FY2025 | This is a different breakdown from the segment table |

### What the filings leave open

- The names of custom-chip customers and revenue from each
- Separate revenue figures for custom chips and switch chips

### Check your understanding

1. How do the ports add up to 51.2 Tb/s on Tomahawk 5? → 64 × 800 Gb/s = 51,200 Gb/s, or 51.2 Tb/s `calculated`. The 256 × 200 Gb/s configuration yields the same total `calculated`.
2. How many devices can a network connect using switches with 512 equal-speed ports and a 1:1 ratio of device-facing to uplink bandwidth? → Each leaf switch uses 256 ports for devices and another 256 to connect to 256 spine switches, one port each. Each spine can connect to 512 leaves. The theoretical total is 512 × 256 = 131,072 device-facing ports `calculated`.
3. At least how much of Broadcom's FY2025 infrastructure software revenue was classified as product revenue? → $27.029 billion − $19.04 billion = $7.989 billion `calculated`. That much would remain even if all subscription and service revenue came from that segment.

### Sources for this section

- [Broadcom custom silicon (ASICs)](https://www.broadcom.com/products/custom-silicon)
- [Broadcom 3.5D XDSiP](https://www.broadcom.com/info/ai/3point5d)
- [Broadcom 3.5D XDSiP technology announcement](https://docs.broadcom.com/doc/3-5d-xdsip-platform-technology)
- [Broadcom Tomahawk 5 (BCM78900)](https://www.broadcom.com/products/ethernet-connectivity/switching/strataxgs/bcm78900-series)
- [Broadcom Tomahawk 6 (BCM78910)](https://www.broadcom.com/products/ethernet-connectivity/switching/strataxgs/bcm78910-series)
- [Broadcom VMware Cloud Foundation 9.1 announcement](https://www.broadcom.com/company/news/product-releases/64326)
- [Broadcom VMware Cloud Foundation announcement (2024)](https://www.broadcom.com/company/news/releases/vmware-explore-2024-barcelona-vmware-cloud-foundation)
- [Broadcom company overview](https://www.broadcom.com/company/about-us)
- [Broadcom Q3 FY2026 earnings release](https://www.broadcom.com/company/news/financial-releases/64671)

## Who buys it

Hyperscalers commission silicon, networking and wireless equipment makers buy chips, and enterprise IT departments license software.

One semiconductor distributor represented 32% of consolidated net revenue in FY2025. A distributor pools orders from end customers whose individual contributions may be much smaller. [10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm)

### Revenue by geography

| USD billion | 2023-10-29 | 2024-11-03 | 2025-11-02 |
| --- | --- | --- | --- |
| Americas | 8.279 | 14.97 | 18.939 |
| Asia Pacific | 23.92 | 28.422 | 35.896 |
| Europe, Middle East and Africa | 3.62 | 8.182 | 9.052 |
| United States | 6.975 | 12.887 | 16.506 |
| China (including Hong Kong) | 11.533 | 10.483 | 11.155 |
| Singapore | 4.479 | 9.559 | 10.796 |
| Taiwan | — | — | 6.451 |
| Other foreign countries | 12.832 | 18.645 | 18.979 |

The first three rows break down consolidated revenue by broad region. The rows starting with the United States show the same revenue by country. [FY2025 Form 10-K, geographic information](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm)

## The numbers

### Annual consolidated results

| USD billion | 2023-10-29 | 2024-11-03 | 2025-11-02 |
| --- | --- | --- | --- |
| Revenue | 35.819 | 51.574 | 63.887 |
| Operating income | 16.207 | 13.463 | 25.484 |
| Operating margin (calculated) | 45.2% | 26.1% | 39.9% |
| Net income including noncontrolling interests | 14.082 | 5.895 | 23.126 |

### Reported business lines

| USD billion | 2023-10-29 | 2024-11-03 | 2025-11-02 |
| --- | --- | --- | --- |
| Semiconductor Solutions | 28.182 | 30.096 | 36.858 |
| Infrastructure Software | 7.637 | 21.478 | 27.029 |

### Products and services

| USD billion | 2023-10-29 | 2024-11-03 | 2025-11-02 |
| --- | --- | --- | --- |
| Product | 28.949 | 34.96 | 44.847 |
| Subscriptions and Services | 6.87 | 16.614 | 19.04 |

### Consolidated results for individual quarters

| USD billion | 2025-05-04 | 2025-08-03 | 2025-11-02 | 2026-02-01 | 2026-05-03 | 2026-08-02 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 15.004 | 15.952 | 18.015* | 19.311 | 22.187 | 29.591 |
| Operating income | 5.829 | 5.887 | 7.508* | 8.563 | 10.788 | 15.955 |
| Operating margin (calculated) | 38.8% | 36.9% | 41.7% | 44.3% | 48.6% | 53.9% |
| Net income including noncontrolling interests | 4.965 | 4.14 | 8.518* | 7.349 | 9.31 | 13.088 |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2023-10-29 | 2024-11-03 | 2025-11-02 |
| --- | --- | --- | --- |
| Cash from operations | 18.085 | 19.962 | 27.537 |
| Purchases of property, plant and equipment | 0.452 | 0.548 | 0.623 |
| Share repurchases | 5.824 | 7.176 | 2.45 |
| Cash dividends | 7.645 | 9.814 | 11.142 |

### Consolidated year-to-date comparison

| USD billion | 2024-11-04 – 2025-08-03 | 2025-11-03 – 2026-08-02 |
| --- | --- | --- |
| Revenue | 45.872 | 71.089 |
| Operating income | 17.976 | 35.306 |
| Net income including noncontrolling interests | 14.608 | 29.747 |
| Cash from operations | 19.834 | 32.95 |
| Purchases of property, plant and equipment | 0.386 | 1.013 |
| Share repurchases | 2.45 | 8.45 |
| Cash dividends | 8.345 | 9.281 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### AI processors and networking
Broadcom helps cloud operators design custom AI chips and sells networking chips that move data between servers and switches. [NVIDIA](/en/blog/companies/semiconductors/nvidia/) also sells accelerators and networking products for AI data centers. Custom designs for specific customers and accelerator products sold across customers are different ways to serve that market. · [Broadcom FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm) · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)

### Who makes the chips
Broadcom operates some manufacturing facilities and contracts out wafer fabrication for many chips. In FY2025, about 95% of its outsourced wafers came from [TSMC](/en/blog/companies/semiconductors/tsmc/). · [Broadcom FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm)

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm) · 2025-12-18
- [10-Q](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000080/avgo-20260802.htm) · 2026-09-10
- [10-Q](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000080/0001730168-26-000080-index.htm) · 2026-09-10
- [Company results or filing](https://investors.broadcom.com/node/64671/pdf) · 2026-09-02
- [10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/0001730168-25-000121-index.htm) · 2025-12-18
- [10-Q](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000054/0001730168-26-000054-index.htm) · 2026-06-09
- [10-Q](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000016/0001730168-26-000016-index.htm) · 2026-03-11
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0001730168.json)

Original sources checked November 26, 2026 · [1](https://investors.broadcom.com/node/64671/pdf) · [2](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm) · [3](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000080/avgo-20260802.htm)
