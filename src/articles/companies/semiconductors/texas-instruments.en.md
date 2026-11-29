---
title: "Texas Instruments"
description: "Its analog chips manage power or read signals. Its embedded processors control functions in industrial equipment, vehicles and other devices."
study:
  question: Why does Texas Instruments care about 300 mm wafers?
  answer: A larger wafer generally fits more chips of the same size. TI estimates that its unpackaged chip costs about 40% less to manufacture on a 300 mm wafer than on a 200 mm one, a comparison made before packaging costs.
  source: https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm
---

Its analog chips manage power or read signals. Its embedded processors control functions in industrial equipment, vehicles and other devices.

| Basic information | Details |
| --- | --- |
| Principal office | Dallas, Texas |
| Operations | Internal wafer fabrication, assembly and test operations in multiple countries |
| Listing and symbol | Nasdaq · TXN |
| Reported business lines | Analog · Embedded Processing · All Other |
| Annual reporting date | 2025-12-31 |
| Annual consolidated revenue | 2025-12-31 · 17.682 USD billion |
| Fiscal year-to-date consolidated revenue | 2026-01-01 – 2026-09-30 · 16.343 USD billion |
| Shares issued | 1,741,000,000 · 2026-09-30 · [Filing](https://www.sec.gov/Archives/edgar/data/97476/000009747626000169/0000097476-26-000169-index.htm) |
| Shares outstanding | 913,770,316 · 2026-10-14 · [Filing](https://www.sec.gov/Archives/edgar/data/97476/000009747626000169/0000097476-26-000169-index.htm) |
| Filing | [10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Analog power management | Voltage regulators and related devices convert and distribute electricity at the levels each part of a system needs. |
| Analog signal chain | Amplifiers and converters turn a sensor's continuously varying signal into usable data or drive an output from digital instructions. |
| Embedded processing | Microcontrollers and processors run dedicated tasks inside appliances, vehicles and factory equipment. |

| Reporting period | Company operating update |
| --- | --- |
| 2026 Q3 | Analog revenue grew 32% year over year and Embedded Processing grew 21%. [Company results or filing](https://www.sec.gov/Archives/edgar/data/97476/000009747626000165/q32026txnex99-eredgar.htm) |

Consider an EV plugged into an AC charging point. Its onboard charger converts AC power to DC for the battery. In TI’s announced collaboration with Delta Electronics, gallium nitride (GaN) power devices switch current, while a C2000 microcontroller times the switching. At a DC fast charger the AC conversion takes place in the station. [TI and Delta collaboration](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2024/2024-06-21-texas-instruments-and-delta-electronics-announce-collaboration-to-advance-electric-vehicle-onboard-charging) · [TI charging diagrams](https://www.ti.com/lit/ta/sszta03/sszta03.pdf)

## Product deep dive

The explanations and figures draw on TI’s public materials and were checked on 2026-11-29. Derived values are marked `calculated`.

### Analog chips

**What they do.** Analog chips read and amplify continuous signals such as temperature, sound, pressure and voltage. They also regulate voltages inside devices.

**How they work.** Digital chips represent information using 0s and 1s. Analog chips handle continuously varying values, such as the electrical signal from a microphone or a temperature sensor. TI’s analog business covers two broad areas.

- Signal chain: An amplifier boosts the weak signal from a sensor. A data converter turns it into numbers the processor can use.
- Power: A power chip converts the voltage from a battery or power supply to the level each chip needs.

A voltage regulator holds the output voltage steady. Regulators are commonly either linear or switching. A linear regulator dissipates the excess voltage as heat. A low-dropout regulator, or LDO, can operate with a small difference between the input and output voltages. Its efficiency is given by:

> Efficiency = (output current × output voltage) ÷ ((output current + quiescent current) × input voltage)

- Quiescent current is the difference between input and output current. It powers the regulator itself.
- When quiescent current is very small, efficiency is close to output voltage ÷ input voltage.

A switching regulator turns a switch on and off rapidly. An inductor and a capacitor smooth out the pulses. For a step-down buck converter, the following relation applies when inductor current stays continuous and component losses are ignored.

> Output voltage = input voltage × duty cycle (switch on-time ÷ switching period)

Varying how long the switch stays on sets the output voltage. TI cites high conversion efficiency as an advantage of switching regulators. [TI on duty cycle and losses in buck converters](https://www.ti.com/document-viewer/lit/html/SSZTCO3)

**Figures.**

| Item | Value |
| --- | --- |
| TI product types | More than 80,000 |
| Customers | More than 100,000 |
| Analog product categories | More than 100, covering tens of thousands of products |
| Chips made per year | Tens of billions |
| Average revenue per product type `calculated` | About $220,000 or less |
| Efficiency in TI’s LDO example, 3.3 V output from a 4.5 V input `calculated` | 73.3% |
| Efficiency with the input reduced to 4 V `calculated` | 82.5% |

**What makes it difficult.**

- Variety: TI sells more than 80,000 products to more than 100,000 customers. Revenue is spread across a long list of products.
- Product life: TI says automotive and industrial customers can use the same product for decades.

### Embedded processing

**What it does.** Microcontrollers (MCUs) and processors control individual motors, sensors and appliances.

**How it works.** An MCU is a small computer with a processor, memory and I/O circuits on one chip. TI also integrates data converters, power management, sensing and radio-frequency (RF) circuitry. TI says analog and RF transistors occupy more than 60% of the chip area in its microcontrollers, wireless chips and radar chips.

**Figures.**

- Core clock speeds range from 20 MHz to 2 GHz.
- 2025 segment revenue was $2.697 billion, or 15.3% of the total `calculated`.

### In-house manufacturing and 300 mm wafers

**What it does.** TI fabricates the chips it designs in its own plants. Its new wafer fabs use 300 mm wafers.

**How it works.** A larger wafer can carry more chips. Its area is proportional to the square of its diameter.

> Area ratio = (300 ÷ 200)² = 2.25 `calculated`

TI says a 300 mm wafer yields at least 2.3 times as many dies as a 200 mm wafer. Rectangular dies cannot fill the curved edge completely. The larger wafer loses a smaller proportion of its area to the edge, so the die count grows faster than area.

Process nodes describe the scale of the features made on a wafer. Some processes have advanced below 5 nm. TI’s new processes cover 45–130 nm. The company gives three reasons.

| Consideration | TI’s explanation |
| --- | --- |
| Low voltage | Finer nodes operate at lower voltages. Lower voltages can require extra circuits to convert analog sensor signals, adding error and delay |
| High voltage | Industrial and automotive systems need devices that can handle higher voltages. Larger nodes support those devices |
| Size | Analog and RF transistors do not shrink in step with the node. Going finer can raise costs without making those components smaller |

**Figures.**

| Item | Value |
| --- | --- |
| Dies per 300 mm wafer | At least 2.3× as many as on a 200 mm wafer |
| Wafer area ratio `calculated` | 2.25× |
| Nodes for new processes | 45–130 nm |
| Manufacturing sites | 15, including wafer fabs and assembly and test sites |
| Assembly and test sites | 7 |
| Richardson RFAB1 | Opened in 2009. TI describes it as the world’s first 300 mm analog wafer fab |
| Planned production at Richardson’s two fabs | More than 100 million analog chips a day |
| Sherman SM1 | Started production in December 2025 |
| In-house manufacturing goal | More than 95% by 2030 |

**What makes it difficult.**

- Investment: TI spent $4.55 billion on capital expenditure in 2025, or 25.7% of revenue `calculated`. Its Sherman plan allows for up to four fabs and up to $40 billion in investment.
- Process development: TI develops and owns its process technology. It tunes the 45–130 nm processes for its own products.
- Assembly and testing: Most chipmakers send wafers out for assembly and testing. TI assembles most of its products itself.

### Where it fits in the supply chain

Design (TI) → **wafer fabrication (TI fabs)** → assembly and testing (TI plants) → direct sales and distributors → industrial equipment makers, automakers and electronics manufacturers

TI handles most steps from design through assembly and testing in-house. [Analog Devices](/en/blog/companies/semiconductors/analog-devices/), which also sells analog chips, sources more than half of its wafers from outside foundries. Its Product deep dive explains how data converters work.

### How it earns revenue

| Revenue stream | Unit of sale | 2025 figures |
| --- | --- | --- |
| Analog | Per chip | $14.006 billion, or 79.2% of revenue `calculated` |
| Embedded Processing | Per chip | $2.697 billion, or 15.3% of revenue `calculated` |
| Other | Several product lines combined | $0.979 billion, or 5.5% of revenue `calculated` |

Customers buy directly from TI or through distributors.

### How to read the metrics

| Metric | What it measures | What to check |
| --- | --- | --- |
| Segment revenue growth | Analog grew 32% and Embedded Processing 21% in Q3 2026 | Growth is measured against the same quarter a year earlier |
| Capital expenditure | Cash spent on plants and equipment. $4.55 billion in 2025 | Spending was $1.653 billion in January–September 2026, down from $3.625 billion for the same period a year earlier |
| China share | About 20% for customers headquartered in China and about 50% for products shipped to China | Headquarters and shipping destination are different measures |

### What the filings leave open

- Prices and volumes for individual products. TI rolls revenue from more than 80,000 products into three reporting categories.
- The share of output made on each node. TI gives a range of 45–130 nm.

### Check your understanding

1. How much larger is the area of a 300 mm wafer than that of a 200 mm wafer? → (300 ÷ 200)² = 2.25× `calculated`.
2. How much does an LDO’s efficiency improve if it outputs 3.3 V and the input drops from 4.5 V to 4 V? → 3.3 ÷ 4.5 = 73.3%, and 3.3 ÷ 4 = 82.5% `calculated`. That is an improvement of 9.2 percentage points `calculated`. The calculation treats quiescent current as negligible.
3. What percentage of 2025 operating cash flow went to capital expenditure? → 4.55 ÷ 7.153 = 63.6% `calculated`.

### Sources for this section

- [About Texas Instruments](https://www.ti.com/en-us/about-ti)
- [TI worldwide manufacturing](https://www.ti.com/en-us/about-ti/worldwide-manufacturing)
- [TI’s Richardson 300 mm fabs](https://www.ti.com/en-us/about-ti/worldwide-manufacturing/richardson)
- [TI’s Sherman 300 mm fabs](https://www.ti.com/en-us/about-ti/worldwide-manufacturing/sherman)
- [TI Q&A on investing in manufacturing capacity (2022-11-01)](https://www.ti.com/en-us/about-ti/behind-chip/articles/qa-how-ti-is-investing-in-manufacturing-capacity-to-support-growth-for-decades-to-come)
- [TI on the role of 45–130 nm nodes (2024-03-20)](https://www.ti.com/en-us/about-ti/behind-chip/articles/the-importance-of-ensuring-supply-for-foundational-semiconductor-chips)
- [TI announces production at the Sherman fab (2025-12-17)](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2025/texas-instruments-begins-production-at-its-newest-300mm-semiconductor-manufacturing-facility-in-sherman-texas)
- [TI’s analog products](https://www.ti.com/en-us/about-ti/analog-semiconductors)
- [TI’s microcontrollers and processors](https://www.ti.com/en-us/product-category/microcontrollers-processors)
- [TI’s LDO glossary (SLVA079)](https://www.ti.com/lit/an/slva079/slva079.pdf)
- [TI introduction to switching regulators (SNVA559C)](https://www.ti.com/lit/an/snva559c/snva559c.pdf)

## Who buys it

Industrial, automotive, personal electronics and communications equipment makers buy components directly or from distributors.

In 2025, roughly 20% of revenue came from China-headquartered customers while roughly 50% came from products shipped to China. Customers may assemble their products abroad. [10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm)

## The numbers

### Annual consolidated results

| USD billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Revenue | 17.519 | 15.641 | 17.682 |
| Operating income | 7.331 | 5.465 | 6.023 |
| Operating margin (calculated) | 41.8% | 34.9% | 34.1% |
| Net income attributable to the parent | 6.51 | 4.799 | 5.001 |

### Reported business lines

| USD billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Analog | 13.04 | 12.161 | 14.006 |
| Embedded Processing | 3.368 | 2.533 | 2.697 |
| All Other | 1.111 | 0.947 | 0.979 |

### Consolidated results for individual quarters

| USD billion | 2025-06-30 | 2025-09-30 | 2025-12-31 | 2026-03-31 | 2026-06-30 | 2026-09-30 |
| --- | --- | --- | --- | --- | --- | --- |
| Revenue | 4.448 | 4.742 | 4.423* | 4.825 | 5.463 | 6.055 |
| Operating income | 1.563 | 1.663 | 1.473* | 1.808 | 2.31 | 2.874 |
| Operating margin (calculated) | 35.1% | 35.1% | 33.3% | 37.5% | 42.3% | 47.5% |
| Net income attributable to the parent | 1.295 | 1.364 | 1.163* | 1.545 | 1.98 | 2.425 |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| Cash from operations | 6.42 | 6.318 | 7.153 |
| Purchases of property, plant and equipment | 5.071 | 4.82 | 4.55 |
| Share repurchases | 0.293 | 0.929 | 1.477 |
| Cash dividends | 4.557 | 4.795 | 4.999 |

### Consolidated year-to-date comparison

| USD billion | 2025-01-01 – 2025-09-30 | 2026-01-01 – 2026-09-30 |
| --- | --- | --- |
| Revenue | 13.259 | 16.343 |
| Operating income | 4.55 | 6.992 |
| Net income attributable to the parent | 3.838 | 5.95 |
| Cash from operations | 4.899 | 7.642 |
| Purchases of property, plant and equipment | 3.625 | 1.653 |
| Share repurchases | 1.074 | 0.233 |
| Cash dividends | 3.709 | 3.884 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### Analog and power chips
TI and [Analog Devices](/en/blog/companies/semiconductors/analog-devices/) both sell chips that read sensor signals such as temperature and pressure, and chips that control voltage inside a device. Look for overlapping products in cars and factory equipment. · [Texas Instruments 2025 10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) · [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)

### In-house and contract manufacturing
TI makes most of its chips in its own factories. ADI also operates its own fabs and buys more than half of its wafer needs from outside foundries. · [Texas Instruments 2025 10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) · [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) · 2026-02-06
- [10-Q](https://www.sec.gov/Archives/edgar/data/97476/000009747626000169/0000097476-26-000169-index.htm) · 2026-10-23
- [Company results or filing](https://www.sec.gov/Archives/edgar/data/97476/000009747626000165/q32026txnex99-eredgar.htm) · 2026-10-21
- [Filing cover](https://www.sec.gov/Archives/edgar/data/97476/000009747626000152/txn-20260630.htm) · 2026-07-24
- [10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/0000097476-26-000059-index.htm) · 2026-02-06
- [10-Q](https://www.sec.gov/Archives/edgar/data/97476/000009747626000152/0000097476-26-000152-index.htm) · 2026-07-24
- [10-Q](https://www.sec.gov/Archives/edgar/data/97476/000009747626000101/0000097476-26-000101-index.htm) · 2026-04-24
- [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000097476.json)

Original sources checked November 26, 2026 · [1](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) · [2](https://www.sec.gov/Archives/edgar/data/97476/000009747626000152/txn-20260630.htm) · [3](https://www.sec.gov/Archives/edgar/data/97476/000009747626000165/q32026txnex99-eredgar.htm)
