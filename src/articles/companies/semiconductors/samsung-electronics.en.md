---
title: "Samsung Electronics"
description: "Samsung Electronics manufactures DRAM and NAND, offers foundry services and sells finished products including phones, TVs and appliances. Equipment distributors and consumers buy finished devices. Device companies also buy memory, displays or outsourced chip production."
study:
  question: Do Galaxy phone sales and server memory sales measure the same demand?
  answer: Galaxy handsets in DX are finished devices that reach consumers through carriers and retailers, while server memory in DS is a component sold for use in computing systems. If the businesses move differently, check handset launches on one side and memory product mix and selling prices on the other.
  source: https://news.samsung.com/global/samsung-electronics-announces-fourth-quarter-and-fy-2025-results
---

Samsung Electronics manufactures DRAM and NAND, offers foundry services and sells finished products including phones, TVs and appliances.

| Basic information | Details |
| --- | --- |
| Principal office | Suwon, South Korea |
| Operations | Semiconductor fabs, display plants, device manufacturing and international sales subsidiaries |
| Listing and symbol | Korea Exchange (KOSPI) · 005930 |
| Reported business lines | Device eXperience · Device Solutions · Samsung Display · Harman |
| Annual reporting date | 2025-12-31 |
| Annual consolidated revenue | 2025-12-31 · 333.606 KRW trillion |
| Fiscal year-to-date consolidated revenue | 2026-01-01 – 2026-09-30 · 500.626 KRW trillion |
| Shares issued | Common 5,846,278,608 · Preferred 802,371,203 · 2026-09-30 · [Filing](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001482) |
| Filing | [DART](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260310002820) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Memory | DRAM supplies working memory, NAND stores files without power, and HBM stacks DRAM close to the processor to move large amounts of data. |
| System LSI and foundry | System LSI designs mobile processors, image sensors and other chips. Foundry manufactures chips designed by customers. |
| Devices and appliances | The DX division sells mobile devices, network equipment, televisions, monitors and home appliances through retail and business channels. |
| Displays and Harman | Samsung Display supplies panels to device makers. Harman sells automotive electronics, connected systems and consumer or professional audio products. |

Samsung Electronics designed its HBM4 for NVIDIA’s Vera Rubin platform and put it into mass production. DRAM dies store the data. Beneath them, a logic die made on a 4 nm process handles signals between the memory stack and the GPU. Samsung Electro-Mechanics is a separate company with an NVIDIA contract for compute-chip and network-switch package substrates. [Samsung at GTC](https://semiconductor.samsung.com/news-events/tech-blog/architecting-the-ai-era-samsung-electronics-and-nvidia-define-the-future-at-gtc-2026/) · [HBM4 production and the 4 nm base die](https://news.samsung.com/global/samsung-ships-industry-first-commercial-hbm4-with-ultimate-performance-for-ai-computing) · [Samsung Electro-Mechanics substrate agreement](https://www.samsungsem.com/global/newsroom/news/view.do?id=10614)

| Reporting period | Company operating update |
| --- | --- |
| 2026 Q3 | Device Solutions revenue rose to KRW 356.3 trillion in January–September from KRW 86.1 trillion a year earlier. Segment sales include dealings within Samsung, which are eliminated in consolidated revenue. [Filing · operating segments](https://dart.fss.or.kr/report/viewer.do?rcpNo=20261116001482&dcmNo=11660641&eleId=52&offset=1445787&length=127943&dtd=dart4.xsd) |

## Product deep dive

The technical details and figures below come from publicly available company materials reviewed on 2026-11-29. Derived figures are marked `calculated`.

### Memory (DRAM and NAND)

**At a glance.** DRAM holds data while a device is working. NAND keeps data when the power is off.

**How it works.** A DRAM cell uses one transistor and one capacitor. The presence or absence of charge in the capacitor represents 1 or 0. DRAM loses its contents when power is removed. NAND traps charge inside the cell, so the stored value persists without power.

Samsung's V-NAND stacks cells vertically. Once the layers are in place, a single etch cuts holes through the stack to form a path for electrons. Triple-level cell (TLC) NAND stores 3 bits per cell.

**Specifications.**

| Metric | What Samsung reported |
| --- | --- |
| DRAM process | Volume production on its sixth-generation 10 nm-class (1c) process |
| NAND | Volume production of ninth-generation 1 Tb TLC V-NAND began in April 2024. Bit density is about 50% higher than in the eighth generation |
| NAND I/O speed | Up to 3.2 Gbps, 33% faster than the previous generation |
| 2025 memory production | 2,245,908 million units on a 1 Gb-equivalent basis |
| 2025 average memory selling price | About 14% higher than the prior-year average |

**Engineering and production challenges.**

- Etching. As manufacturers add layers, the etch has to penetrate more of them in one pass. Samsung says that requires finer control.
- Facilities. In 2025, the DS division invested KRW 47.4764 trillion in facilities. Memory lines ran 24 hours a day in 3 shifts, 365 days a year.
- Supply and demand. Samsung said that demand from server customers far exceeded industry supply in the fourth quarter of 2025. DS revenue for January through September rose from KRW 86.1 trillion in 2025 to KRW 356.3 trillion in 2026.

### HBM

**At a glance.** High-bandwidth memory stacks DRAM dies next to an AI compute chip.

**How it works.** Manufacturers drill tiny holes through the stacked dies and fill them with conductors called through-silicon vias (TSVs). The base die at the bottom handles signals to and from the GPU. Bandwidth depends on the number of signal paths, or pins, and the data rate per pin.

> Bandwidth (GB/s) = number of I/O pins × data rate per pin (Gbps) ÷ 8

- Divide by 8 to convert bits to bytes. The pin rate is measured in bits and the bandwidth in bytes. One byte contains 8 bits.

**Specifications.**

| Metric | HBM3E | HBM4 |
| --- | --- | --- |
| Data rate per pin | Up to 9.6 Gbps | 11.7 Gbps, up to 13 Gbps |
| I/O pins | 1,024 | 2,048 |
| Bandwidth per stack | About 1.2 TB/s `calculated` | Up to 3.3 TB/s |
| Layers and capacity | — | 24–36 GB with 12 layers, up to 48 GB with 16 layers |
| Manufacturing process | — | Core dies on sixth-generation 10 nm-class (1c), base die on 4 nm |

- Samsung says its HBM4's 11.7 Gbps pin rate is about 46% faster than the industry standard of 8 Gbps.

**Engineering challenges.**

- Power and heat. Doubling the pin count increases power consumption and heat. Samsung reported a 40% improvement in power efficiency from low-voltage TSVs and the way it routes power.
- Combining two processes. Samsung manufactures the core dies on a memory process and the base die on its 4 nm foundry process. It says the two divisions coordinate the design and production processes.

### Foundry and System LSI

**At a glance.** Samsung Foundry manufactures chips designed by other companies. System LSI designs Samsung's own chips, including Exynos.

**How it works.** Starting at 3 nm, Samsung uses gate-all-around (GAA) transistors, where the gate wraps around the channel. Samsung calls its design MBCFET. The channel uses wide nanosheets. Samsung can adjust their width to match a customer's power and performance requirements.

**Specifications and milestones.**

| Item | What Samsung reported |
| --- | --- |
| First-generation 3 nm | Production began in June 2022. Relative to 5 nm, Samsung reported up to 45% lower power consumption, 23% higher performance and 16% less area |
| 2 nm | Process stabilization followed the first generation's entry into volume production. The next process was scheduled for volume production in the second half of 2026 |
| 4 nm | Volume production of HBM4 base dies |
| Foundry orders | USD 16.544 billion in contract manufacturing for Tesla, covering July 2025 through December 2033 |
| System LSI | Mobile application processors, 200-megapixel image sensors and display driver ICs (DDIs) |

**Industry challenges.**

- Capital costs. Samsung says many firms became fabless as manufacturing processes grew more complex and investment costs rose.
- Market concentration. Samsung estimates that around 5 firms with substantial production capacity account for most of the foundry market.

### Other products

- Smartphones, TVs and home appliances (DX division), display panels and Harman are covered in “What it sells.”

### Where Samsung fits in the supply chain

Wafers, chemicals and equipment such as [Lam Research](/en/blog/companies/semiconductors/lam-research/) tools → **Wafer processing (Samsung DS division)** → Packaging → Chip and device makers such as [NVIDIA](/en/blog/companies/semiconductors/nvidia/)

Samsung designs and manufactures its own memory. [SK hynix](/en/blog/companies/semiconductors/sk-hynix/) and [Micron](/en/blog/companies/semiconductors/micron/) sell overlapping products. In foundry services, it competes with [TSMC](/en/blog/companies/semiconductors/tsmc/) and [Intel](/en/blog/companies/semiconductors/intel/).

The DX division also buys application processors for smartphones from outside suppliers. Purchases totaled KRW 13.8272 trillion in 2025. Major suppliers included [Qualcomm](/en/blog/companies/semiconductors/qualcomm/) and MediaTek.

### How Samsung earns revenue

| Business or adjustment | What drives it | Figures from the main article |
| --- | --- | --- |
| Memory | Chips and modules. Market prices affect the price per unit of capacity | KRW 104.081 trillion in 2025 |
| System LSI, foundry and other | Chips and wafers manufactured under contract | KRW 26.047 trillion in 2025 `calculated` |
| Total DS division | The sum of the two lines above | KRW 130.128 trillion in 2025 |
| Intersegment eliminations and other adjustments | Amounts deducted upon consolidation | −KRW 30.115 trillion in 2025 |

Segment revenue includes transactions within Samsung Electronics. The sum of segment revenues therefore exceeds consolidated revenue, with the difference recorded as a separate deduction. Samsung recognizes revenue when control of the goods passes to the customer.

### How to read the metrics

| Metric | What it means | What to watch for |
| --- | --- | --- |
| DS division revenue | The sum of memory, System LSI and foundry revenue | It includes internal transactions. Samsung does not publish a standalone foundry figure |
| DS division operating profit | KRW 106.5 trillion in the third quarter of 2026, or 72.4% of revenue `calculated` | For all of 2025, it was KRW 24.8581 trillion, or 19.1% of revenue `calculated`. The margin can vary sharply by period |
| Average memory selling price | Change from the prior-year average | Samsung reports a combined figure for DRAM and NAND |
| Memory utilization | Operating hours ÷ available hours. It was 100% in 2025 | This time-based measure does not show changes in the number of wafers entering production |

### What the filings leave open

- Separate revenue for DRAM, NAND and HBM. The company reports them together under memory.
- Separate revenue and profit or loss for foundry and System LSI.
- HBM shipments by customer.
- The value and duration of multiyear memory supply contracts, which Samsung treats as commercially confidential.

### Check your understanding

1. What is HBM4's theoretical bandwidth at Samsung's maximum reported pin rate? → 2,048 × 13 ÷ 8 = 3,328 GB/s, or about 3.3 TB/s `calculated`. For HBM3E, 1,024 × 9.6 ÷ 8 = 1,228.8 GB/s `calculated`. The ratio is 3,328 ÷ 1,228.8 ≈ 2.7× `calculated`, in line with Samsung's reported 2.7×.
2. What is the capacity of one DRAM layer in a 12-layer, 36 GB HBM4 stack? → 36 ÷ 12 = 3 GB, or 24 Gb `calculated`. With 16 layers, 3 × 16 = 48 GB `calculated`.
3. Use the four segment revenues to find consolidated revenue for 2025. → 187.967 + 130.128 + 29.842 + 15.783 − 30.115 = KRW 333.605 trillion `calculated`. The main article gives 333.606 because of rounding.

### Sources for this section

- [Samsung Electronics · Commercial HBM4 shipments](https://news.samsung.com/global/samsung-ships-industry-first-commercial-hbm4-with-ultimate-performance-for-ai-computing)
- [Samsung Electronics · Ninth-generation V-NAND enters volume production](https://news.samsung.com/global/samsung-electronics-begins-industrys-first-mass-production-of-9th-gen-v-nand)
- [Samsung Electronics · Start of 3 nm GAA production](https://news.samsung.com/global/samsung-begins-chip-production-using-3nm-process-technology-with-gaa-architecture)
- [Samsung Semiconductor · HBM](https://semiconductor.samsung.com/dram/hbm/)
- [Samsung Electronics 2025 business report](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260310002820)
- [Samsung Electronics Q3 2026 filing · Segment reporting](https://dart.fss.or.kr/report/viewer.do?rcpNo=20261116001482&dcmNo=11660641&eleId=52&offset=1445787&length=127943&dtd=dart4.xsd)

## Who buys it

Equipment distributors and consumers buy finished devices. Device companies also buy memory, displays or outsourced chip production.

In the first nine months of 2026, Alphabet, Amazon, Apple, Hong Kong Techtronics and Supreme Electronics together accounted for approximately 24% of sales. The filing names the five buyers and gives their combined share without a percentage for each. [Quarterly filing](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001482)

## The numbers

### Annual consolidated results

| KRW trillion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Revenue | 258.935 | 300.871 | 333.606 |
| Operating income | 6.567 | 32.726 | 43.601 |
| Operating margin (calculated) | 2.5% | 10.9% | 13.1% |
| Net income including noncontrolling interests | 15.487 | 34.451 | 45.207 |

### Reported business lines

| KRW trillion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Device eXperience | 169.992 | 174.888 | 187.967 |
| Device Solutions | 66.594 | 111.066 | 130.128 |
| Samsung Display | 30.975 | 29.158 | 29.842 |
| Harman | 14.389 | 14.275 | 15.783 |
| Intersegment eliminations and other adjustments | -23.015 | -28.515 | -30.115 |

### Products and services

| KRW trillion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Smartphones and related products | 108.632 | 114.425 | 126.474 |
| Memory | 44.125 | 84.463 | 104.081 |
| TVs and monitors | 30.375 | 30.932 | 30.861 |
| Display panels | 30.975 | 29.158 | 29.842 |
| Difference to reported total (calculated) | 44.827 | 41.894 | 42.348 |

### Consolidated results for individual quarters

| KRW trillion | 2025-09-30 | 2026-09-30 |
| --- | --- | --- |
| Revenue | 86.062 | 195.253 |
| Operating income | 12.166 | 107.44 |
| Operating margin (calculated) | 14.1% | 55.0% |
| Net income including noncontrolling interests | 12.226 | 75.136 |

### Annual consolidated cash flow

| KRW trillion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Cash from operations | 44.137 | 72.983 | 85.315 |
| Capital expenditure | 57.611 | 51.406 | 47.522 |
| Share repurchases | 0 | 1.812 | 8.189 |
| Cash dividends | 9.864 | 10.889 | 9.897 |

### Consolidated year-to-date comparison

| KRW trillion | 2025-01-01 – 2025-09-30 | 2026-01-01 – 2026-09-30 |
| --- | --- | --- |
| Revenue | 239.769 | 500.626 |
| Operating income | 23.527 | 254.166 |
| Net income including noncontrolling interests | 25.565 | 193.986 |
| Cash from operations | 56.515 | 243.942 |
| Capital expenditure | 37.641 | 58.153 |
| Cash dividends | 7.444 | 8.679 |
| Share repurchases | 8.149 | 25.779 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### DRAM, HBM and NAND
[SK hynix](/en/blog/companies/semiconductors/sk-hynix/) and [Micron](/en/blog/companies/semiconductors/micron/) also sell DRAM, HBM and NAND. [Sandisk](/en/blog/companies/semiconductors/sandisk/) and Kioxia are further peers in NAND. [NVIDIA](/en/blog/companies/semiconductors/nvidia/) names Samsung, SK hynix and Micron as memory suppliers without disclosing how much it buys from each. · [Micron FY2026 10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)

### Contract chipmaking (foundry)
Samsung Foundry manufactures chips that customers design. [TSMC](/en/blog/companies/semiconductors/tsmc/) and [Intel](/en/blog/companies/semiconductors/intel/) also offer this service to outside customers. NVIDIA and [Qualcomm](/en/blog/companies/semiconductors/qualcomm/) identify Samsung and TSMC among their wafer foundries. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

### Who supplies the fabs
[Lam Research](/en/blog/companies/semiconductors/lam-research/), which sells tools to deposit and etch films on wafers, names Samsung, SK hynix, Micron and TSMC among its significant customers. · [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)

## Where to look in the filing

- **DART Business Overview** · Principal products, services and sales
- **Consolidated notes** · Segments and major customers
- **Interim income statement** · Separate columns for three months and year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [DART](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260310002820) · 2026-03-10
- [DART interim filing](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260814003699) · 2026-08-14
- [DART consolidated quarterly report](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001482) · 2026-11-16
- [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)
- [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)
- [Micron FY2026 10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)
- [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

Original sources checked November 26, 2026 · [1](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260310002820) · [2](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001482)
