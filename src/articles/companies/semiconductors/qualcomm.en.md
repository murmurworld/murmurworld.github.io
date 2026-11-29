---
title: "Qualcomm"
description: "Qualcomm sells application processors and cellular modems to device makers. A separate licensing business earns royalties on wireless patents."
study:
  question: Can a phone maker pay Qualcomm without buying a Snapdragon chip?
  answer: QCT sells chipsets and related products, while QTL licenses rights to use Qualcomm’s wireless patents. Depending on a manufacturer’s license agreement, a handset with another supplier’s chip can still generate royalties.
  source: https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm
---

Qualcomm sells application processors and cellular modems to device makers. A separate licensing business earns royalties on wireless patents.

| Basic information | Details |
| --- | --- |
| Principal office | San Diego, California |
| Operations | Chip design, wireless engineering, licensing and third-party foundry production |
| Listing and symbol | Nasdaq · QCOM |
| Reported business lines | QCT · QTL · QSI |
| Annual reporting date | 2026-09-27 |
| Annual consolidated revenue | 2026-09-27 · 43.12 USD billion |
| Shares issued | 1,072,000,000 · 2026-09-27 · [Filing](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) |
| Shares outstanding | 1,070,000,000 · 2026-11-02 · [Filing](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) |
| Filing | [10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Handset chips | Snapdragon platforms combine application processing, graphics, modem and connectivity functions for smartphone makers. |
| Automotive platforms | Vehicle makers and their suppliers use connectivity, digital cockpit and driver-assistance computing platforms. |
| Internet of Things | Processors and wireless components connect industrial devices, consumer electronics and edge computers. |
| Patent licensing | QTL licenses cellular intellectual property. The licensee pays under its agreement even though licensing and chip sales are separate transactions. |

| Reporting period | Company operating update |
| --- | --- |
| FY2026 | Within QCT, handset revenue fell 13% year over year, while automotive grew 52% and IoT grew 8%. [Company results or filing](https://www.sec.gov/Archives/edgar/data/804328/000080432826000127/qcom092726erex991.htm) |

## Product deep dive

The technical explanations and figures draw on public company materials, checked on November 29, 2026. Figures marked `calculated` are worked out from the published data.

### Smartphone chips (SoCs)

**In brief.** Snapdragon combines a phone's computing and communications functions on a single chip.

**How it works.** A system-on-chip (SoC) puts several kinds of processors and other functions on one chip. These are some of the main parts of a Snapdragon.

| Component | Qualcomm product name | What it does |
| --- | --- | --- |
| CPU | Oryon, Kryo | Runs apps and the operating system |
| GPU | Adreno | Renders 3D games and graphics |
| NPU | Hexagon | Runs AI inference with low power consumption |
| Modem | Qualcomm X85 and others | Sends and receives voice and data over cellular networks |

Qualcomm also sells companion chips, including RF transceivers that transmit and receive radio signals, power management chips and audio chips. Qualcomm says the combination helps manufacturers build thinner devices that use less power.

### Modems

**In brief.** A modem converts radio signals exchanged with base stations into data.

**How it works.** 5G uses wide channels, multiple-input multiple-output (MIMO) technology that transmits and receives through several antennas at once, and millimeter waves. 5G devices also need to work on 3G and 4G networks. Qualcomm designs and sells its modems, RF transceivers and RF front-end (RFFE) components together.

**Specifications.**

| Product | Manufacturer's specifications |
| --- | --- |
| Snapdragon 8 Elite Gen 5 CPU | Up to 4.74 GHz |
| Qualcomm X85 modem on the same platform | Up to 12.5 Gbps downlink and 3.7 Gbps uplink |
| Qualcomm 5G modem-RF portfolio | Up to 14.8 Gbps downlink and 4.2 Gbps uplink |

At 12.5 Gbps, the device can receive roughly 1.56 GB of data per second `calculated`.

**What makes it difficult.**

- **Customers' own designs.** Apple uses its own modem in some smartphones.
- **Costs.** Qualcomm says the industry is paying more for wafer fabrication, assembly, testing, packaging and memory.

### Patent licensing (QTL)

**In brief.** Qualcomm licenses patents used in telecommunications standards and collects royalties.

**How it works.** A standard-essential patent covers technology required to implement a standard. Qualcomm licenses its 3G, 4G and 5G standard-essential patents to device makers. It calculates royalties as follows.

> Royalty = wholesale price of the finished device (after permitted deductions) × royalty rate

- **Finished device.** The starting point is the price of one device.
- **Wholesale price.** The manufacturer's selling price, less items such as shipping, insurance and packaging.
- Some products have a per-unit floor or cap. Some carry a flat fee per unit.

Manufacturers pay royalties quarterly. Qualcomm runs the two businesses through separate legal entities. The parent, QUALCOMM Incorporated, owns and licenses the patents. The QTI subsidiary operates the chip business (QCT).

### Where Qualcomm fits in the supply chain

Design (**Qualcomm**) → wafer fabrication ([TSMC](/en/blog/companies/semiconductors/tsmc/), [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/), GlobalFoundries) → assembly and testing (Amkor Technology, Advanced Semiconductor Engineering, Siliconware Precision Industries, STATS ChipPAC) → phone, automotive and device manufacturers

Qualcomm buys chips in two ways. Under a turnkey arrangement, the foundry delivers assembled and tested chips. In a two-stage arrangement, Qualcomm buys wafers and hires other companies to assemble and test them. It manufactures only some RFFE modules and RF filters in its own facilities. [NVIDIA](/en/blog/companies/semiconductors/nvidia/) and [AMD](/en/blog/companies/semiconductors/amd/) also outsource wafer fabrication.

### How Qualcomm makes money

| Revenue stream | What customers pay for | Figures for the year ended 2025-09-28 | FY2026 Form 10-K |
| --- | --- | --- | --- |
| QCT chip sales | Each chip | $38.367 billion | $37,208 million, 27% pretax margin |
| QTL patent royalties | Wholesale price per device × royalty rate | $5.582 billion | $5,556 million, 72% pretax margin |

QCT recognizes sales when it transfers the chips. QTL estimates and recognizes revenue in the period when manufacturers sell the devices. QCT costs include wafers purchased from foundries and the cost of assembly and testing.

### How to read the metrics

| Metric | What it measures | What to watch for |
| --- | --- | --- |
| QCT revenue mix | FY2026 revenue of $24,072 million from handsets, $6,004 million from automotive and $7,132 million from IoT | Handsets account for 65% of QCT revenue `calculated` |
| Pretax margin | Segment earnings before taxes ÷ segment revenue | QCT declined from 30% in FY2025 to 27%. Qualcomm cited higher product costs |
| QTL revenue | Estimated royalties | Qualcomm initially records revenue using preliminary estimates provided by manufacturers |
| Customer revenue share | In FY2026, customer x accounted for 22% and customer y for 20% | The table uses letter labels. Qualcomm's business description in its Form 10-K says Apple and Samsung each accounted for at least 10% |

### What the filings leave open

- Royalty rates and per-device caps
- Units sold and prices by Snapdragon product
- The identities of individual customers labeled x and y

### Check your understanding

1. What share of total revenue came from QTL in FY2026? → 5,556 ÷ 43,120 = 12.9% `calculated`.
2. What share of combined QCT and QTL pretax earnings came from QTL? → 4,022 ÷ (10,101 + 4,022) = 28.5% `calculated`. This is more than double QTL's share of total revenue.
3. How does the reported 52% rise in automotive revenue work out from the dollar figures? → (6,004 − 3,957) ÷ 3,957 = 51.7% `calculated`.

### Sources for this section

- [Qualcomm FY2026 Form 10-K (copy hosted on the company's investor relations site)](https://d18rn0p25nwr6d.cloudfront.net/CIK-0000804328/36ad1e5a-b536-4dd6-90f5-02dc98656590.html)
- [Qualcomm Snapdragon 8 Elite Gen 5](https://www.qualcomm.com/smartphones/products/8-series/snapdragon-8-elite-gen-5)
- [Qualcomm modems](https://www.qualcomm.com/modems)

## Who buys it

Device makers buy chips through the semiconductor business and license cellular technology through a separate business.

In the business description, Qualcomm says Apple and Samsung each accounted for at least 10% of FY2026 consolidated revenue. A separate note lists Customer/Licensee x at 22% and y at 20%, with neither letter matched to a company name. A handset producer can buy chips and also pay licensing fees. [FY2026 Form 10-K, business description and Note 2](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)

## The numbers

### Annual consolidated results

| USD billion | 2024-09-29 | 2025-09-28 | 2026-09-27 |
| --- | --- | --- | --- |
| Revenue | 38.962 | 44.284 | 43.12 |
| Operating income | 10.071 | 12.355 | 8.658 |
| Operating margin (calculated) | 25.8% | 27.9% | 20.1% |
| Net income attributable to the parent | 10.142 | 5.541 | 13.628 |

### Reported business lines

| USD billion | 2023-09-24 | 2024-09-29 | 2025-09-28 | 2026-09-27 |
| --- | --- | --- | --- | --- |
| QCT | 30.382 | 33.196 | 38.367 | 37.208 |
| Mobile Handsets | 22.57 | 24.863 | 27.793 | 24.072 |
| IoT | 5.94 | 5.423 | 6.617 | 7.132 |
| Automotive | 1.872 | 2.91 | 3.957 | 6.004 |
| QTL | 5.306 | 5.572 | 5.582 | 5.556 |
| QSI | 0.028 | 0.018 | 0 | 0 |
| Difference to reported total (calculated) | 0.104 | 0.176 | 0.335 | 0.356 |

FY2026 consolidated revenue includes $476 million from nonreportable segments and a negative $120 million in unallocated revenue. [FY2026 Form 10-K, Note 8](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)

### Consolidated results for individual quarters

| USD billion | 2025-06-29 | 2025-09-28 | 2025-12-28 | 2026-03-29 | 2026-06-28 | 2026-09-27 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 10.365 | 11.271* | 12.252 | 10.599 | 9.947 | 10.322* |
| Operating income | 2.762 | 2.918* | 3.366 | 2.309 | 1.626 | 1.356* |
| Operating margin (calculated) | 26.6% | 25.9% | 27.5% | 21.8% | 16.3% | 13.1% |
| Net income attributable to the parent | 2.666 | -3.117* | 3.004 | 7.37 | 2.002 | 1.251* |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2024-09-29 | 2025-09-28 | 2026-09-27 |
| --- | --- | --- | --- |
| Cash from operations | 12.202 | 14.012 | 11.145 |
| Capital expenditure | 1.041 | 1.192 | 2.494 |
| Share repurchases | 4.121 | 8.791 | 7.817 |
| Cash dividends | 3.687 | 3.805 | 3.854 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### Phone chips and fabless design
Qualcomm designs Snapdragon processors and modems for phones. It outsources wafer fabrication, as do [NVIDIA](/en/blog/companies/semiconductors/nvidia/) and [AMD](/en/blog/companies/semiconductors/amd/). Qualcomm’s phone chips and the other companies’ data center accelerators serve different product markets. · [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm)

### Who makes the chips
Qualcomm lists [TSMC](/en/blog/companies/semiconductors/tsmc/), [Samsung Electronics](/en/blog/companies/semiconductors/samsung-electronics/) and GlobalFoundries among its main wafer suppliers. · [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) · 2026-11-04
- [10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/0000804328-26-000128-index.htm) · 2026-11-04
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/804328/000080432826000127/qcom092726erex991.htm) · 2026-11-04
- [Filing cover](https://www.sec.gov/Archives/edgar/data/804328/000080432826000127/qcom-20261104.htm)
- [10-Q](https://www.sec.gov/Archives/edgar/data/804328/000080432826000086/0000804328-26-000086-index.htm) · 2026-07-29
- [10-Q](https://www.sec.gov/Archives/edgar/data/804328/000080432826000017/0000804328-26-000017-index.htm) · 2026-02-04
- [10-Q](https://www.sec.gov/Archives/edgar/data/804328/000080432826000061/0000804328-26-000061-index.htm) · 2026-04-29
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000804328.json)

Original sources checked November 26, 2026 · [1](https://www.sec.gov/Archives/edgar/data/804328/000080432826000086/qcom-20260628.htm) · [2](https://www.sec.gov/Archives/edgar/data/804328/000080432826000127/qcom092726erex991.htm) · [3](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)
