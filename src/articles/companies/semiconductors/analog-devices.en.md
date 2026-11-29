---
title: "Analog Devices"
description: "Analog Devices makes chips that convert physical measurements to digital information, and devices that manage power in factories, vehicles and communications equipment. Designers of factories, vehicles, network equipment and instruments buy components through direct and distributor channels."
study:
  question: Why put an Analog Devices chip between a temperature sensor and a computer?
  answer: If a sensor produces a continuously varying voltage, an analog-to-digital converter turns that signal into numbers a computer can process. An industrial designer needs enough precision to resolve small changes as well as enough speed to capture them.
  source: https://www.sec.gov/Archives/edgar/data/6281/000000628125000153/adi-20251101.htm
---

Analog Devices makes chips that convert physical measurements to digital information, and devices that manage power in factories, vehicles and communications equipment.

| Basic information | Details |
| --- | --- |
| Principal office | Wilmington, MA |
| Operations | Internal wafer facilities and external foundries, followed by assembly and test |
| Listing and symbol | Nasdaq · ADI |
| Reported business lines | Industrial · Automotive · Consumer · Communications |
| Annual reporting date | 2026-10-31 |
| Annual consolidated revenue | 2026-10-31 · 15.179 USD billion |
| Shares outstanding | 484,565,465 · 2026-08-01 · [Filing](https://www.sec.gov/Archives/edgar/data/6281/000000628126000073/adi-20260801.htm) |
| Filing | [FY2026 Form 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm) |

## What it sells

| Product or service | Use and users |
| --- | --- |
| Data converters and amplifiers | Converters link digital processors to physical measurements. Amplifiers condition small signals before conversion or drive outputs after conversion. |
| Power management | Regulators, controllers and battery-management components supply stable power and monitor batteries in vehicles and other equipment. |
| Radio frequency and mixed signal | RF chips process high-frequency signals in communications and instrumentation. DSPs and mixed-signal systems combine signal processing and control. |

| Reporting period | Company operating update |
| --- | --- |
| FY2026 Q3 | Quarterly revenue was USD 4.02 billion. Cash from operations was USD 5.5 billion over the trailing twelve months. [Company results or filing](https://investor.analog.com/news-releases/news-release-details/analog-devices-reports-record-fiscal-third-quarter-2026) |

## Product deep dive

The explanations and figures draw on Analog Devices’ public materials and were checked on 2026-11-29. Derived values are marked `calculated`.

### Data converters

**What they do.** An analog-to-digital converter (ADC) turns a continuous signal into numbers. A digital-to-analog converter (DAC) does the reverse.

**How they work.** An ADC samples the signal at regular intervals and assigns each sample to the nearest available code, a step called quantization. Two key measures are resolution and sample rate. Start with resolution.

> Number of codes = 2^N. One step (1 LSB) = (upper input limit − lower input limit) ÷ 2^N

- N is the number of output bits. It determines how finely the converter can distinguish input levels.
- LSB stands for least significant bit. A change of one LSB is one step between adjacent codes.
- If the input is between steps, the ADC assigns it to a code. The resulting difference is quantization error.

The second measure is sample rate.

> Highest frequency in a baseband signal < sample rate ÷ 2

- Sample rate is the number of samples taken each second. It determines how fast the signal can change and still be captured.
- Frequencies at or above half the sample rate can appear at other frequencies, an effect called aliasing. Check the specifications for the ADC and its filter to determine the usable bandwidth. [ADI’s guide to data converters](https://www.analog.com/en/resources/technical-articles/types-of-adcs-and-dacs.html)

ADI says ADCs typically range from 6 to 24 bits. It classifies converters above 10 million samples per second as high speed and converters with at least 16 bits as precision ADCs.

**Figures.** Four architectures are in common use.

| Architecture | How it works | Strength | Trade-off |
| --- | --- | --- | --- |
| Flash | 2^N − 1 comparators compare input voltages in parallel. An 8-bit ADC needs 255 comparators `calculated` | Converts in one clock cycle | Up to 8 bits on a single chip |
| Pipeline | Several stages determine bits starting with the most significant | Higher resolution than flash and a wide input frequency range | Output is delayed by the number of stages |
| SAR (successive approximation) | One comparator makes N comparisons, starting at the most significant bit | Small die area and no pipeline delay | Requires more comparison steps than flash or pipeline |
| Sigma-delta | A digital filter processes a rapidly sampled 1-bit stream | Highest precision over a narrow bandwidth | Longest delay |

These are examples from ADI’s documentation. kSPS, MSPS and GSPS denote thousands, millions and billions of samples per second.

| Product | Architecture | Resolution | Sample rate | Number of codes `calculated` |
| --- | --- | --- | --- | --- |
| AD7768 | Sigma-delta | 24 bits | 256 kSPS | 16,777,216 |
| AD4630-24 | SAR | 24 bits | 2 MSPS | 16,777,216 |
| AD9081 RF ADC | Not specified in the source | 12 bits | 4 GSPS | 4,096 |
| AD9081 RF DAC | Not specified in the source | 16 bits | 12 GSPS | 65,536 |

The two highest-resolution models in the table have the lowest sample rates. The devices that run at GSPS rates have 12- and 16-bit resolution. The AD7768 also uses less power at lower rates. Per channel, it draws 51.5 mW at 256 kSPS, 27.5 mW at 128 kSPS and 9.375 mW at 32 kSPS.

**What makes it difficult.**

- Trade-offs: Each architecture makes different choices about speed, precision and latency. Designers pick the architecture to suit the application.
- Real-world error: ADC steps are not perfectly uniform. A data sheet breaks these errors into different measures. Differential nonlinearity (DNL) describes the error in the width of an individual step. Integral nonlinearity (INL) describes how far the overall transfer curve deviates from a straight line.
- Manufacturing: ADI describes the use of bipolar, BiCMOS and SiGe processes alongside standard CMOS. These processes use different transistor types or materials. The process determines the supply voltage, and voltage and conversion speed help determine power consumption.

### Amplifiers, power management and RF chips

- Amplifiers: A sensor’s weak signal is boosted to a level the ADC can read. An ideal operational amplifier has infinite gain and bandwidth. Real products make trade-offs between these and other properties, as ADI explains.
- Power management chips: These convert and regulate the voltages a device needs. The [Texas Instruments guide](/en/blog/companies/semiconductors/texas-instruments/) explains how they work in its Product deep dive.
- Radio-frequency (RF) chips: These process radio signals for base stations and radar. The AD9361 transceiver operates from 70 MHz to 6 GHz. Its channel bandwidth can be set from below 200 kHz up to 56 MHz.

### Where it fits in the supply chain

Design (ADI) → **wafer fabrication (ADI fabs and outside foundries such as [TSMC](/en/blog/companies/semiconductors/tsmc/))** → in-house or outsourced assembly and testing → distributors and direct sales → industrial, automotive, communications and consumer-device manufacturers

ADI operates its own fabs and sources more than half of its wafers from outside foundries. [Texas Instruments](/en/blog/companies/semiconductors/texas-instruments/) makes most of its chips in-house. Its guide explains why analog chips do not use the finest manufacturing nodes.

### How it earns revenue

The tables break down the $11.02 billion in revenue for the fiscal year ended November 1, 2025 in two ways.

| Sales channel | Unit of sale | Reported figures |
| --- | --- | --- |
| Distributor sales | Per chip | $6.145 billion, about 56% of revenue |
| Direct sales | Per chip | $4.719 billion, 42.8% of revenue `calculated` |
| Other channels | No breakdown given in this guide | $0.156 billion, 1.4% of revenue `calculated` |

| End market | Revenue (USD billions) | Share `calculated` |
| --- | --- | --- |
| Industrial | 4.929 | 44.7% |
| Automotive | 3.278 | 29.7% |
| Consumer | 1.435 | 13.0% |
| Communications | 1.378 | 12.5% |

### How to read the metrics

| Metric | What it measures | What to check |
| --- | --- | --- |
| Revenue by end market | Revenue grouped by the market for the devices containing the chips | This is a different view from revenue by product type. The table does not give data converter revenue on its own |
| Distributor share | Percentage of revenue through outside distributors, about 56% | Distributor 1 accounts for 24% and Distributor 3 for 13%. The filing does not identify them |
| Fiscal year | The two most recent years ended 2025-11-01 and 2026-10-31 | The reporting periods are about two months out of step with companies that close in December |
| Resolution (bits) | Number of output bits on the data sheet | Effective number of bits (ENOB) takes noise and distortion into account |

### What the filings leave open

- Revenue by product type. The disclosure tables reproduced here cover end markets, sales channels and geography.
- The names of Distributor 1 and Distributor 3.
- Wafer volumes by external foundry. ADI reports only that outside foundries account for more than half.

### Check your understanding

1. How many times as many codes does a 16-bit ADC have as a 12-bit ADC? → 2^12 = 4,096 and 2^16 = 65,536. Divide 65,536 ÷ 4,096 to get 16× `calculated`.
2. What is the theoretical limit for the AD7768 running at 256 kSPS? → 256 ÷ 2 = 128 kHz `calculated`. ADI specifies a usable input bandwidth of 110.8 kHz. In the 128 kSPS mode shown in the table, power consumption is 27.5 ÷ 51.5 ≈ 0.53× as high `calculated`.
3. What share of revenue came from industrial and automotive markets in the fiscal year ended in November 2025? → (4.929 + 3.278) ÷ 11.02 = 74.5% `calculated`.

### Sources for this section

- [ADI electronics textbook, chapter 20 on analog-to-digital conversion](https://wiki.analog.com/university/courses/electronics/text/chapter-20)
- [ADI electronics textbook, chapter 2 on operational amplifiers](https://wiki.analog.com/university/courses/electronics/text/chapter-2)
- [ADI AD7768 evaluation board documentation](https://analogdevicesinc.github.io/hdl/projects/ad7768evb/index.html)
- [ADI AD4630 evaluation board documentation](https://analogdevicesinc.github.io/hdl/projects/ad4630_fmc/index.html)
- [ADI AD9081 evaluation board documentation](https://analogdevicesinc.github.io/hdl/projects/ad9081_fmca_ebz/index.html)
- [ADI AD9361 evaluation board (FMCOMMS2)](https://analogdevicesinc.github.io/hdl/projects/fmcomms2/index.html)

## Who buys it

Designers of factories, vehicles, network equipment and instruments buy components through direct and distributor channels.

Third-party distributors handled about 56% of sales in the year ended November 1, 2025. Distributors 1 and 3 represented 24% and 13% of total revenue. The table does not name them. [10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628125000153/adi-20251101.htm)

### Sales channels

| USD billion | 2023-10-28 | 2024-11-02 | 2025-11-01 | 2026-10-31 |
| --- | --- | --- | --- | --- |
| Distributors | 7.535 | 5.506 | 6.145 | 8.669 |
| Direct customers | 4.603 | 3.773 | 4.719 | 6.265 |
| Other channels | 0.167 | 0.148 | 0.156 | 0.245 |

Amounts are rounded to three decimal places. [FY2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628125000153/adi-20251101.htm) · [FY2026 Form 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)

### Revenue by geography

| USD billion | 2023-10-28 | 2024-11-02 | 2025-11-01 |
| --- | --- | --- | --- |
| US | 4.165 | 2.84 | 3.238 |
| Rest Of North And South America | 0.089 | 0.062 | 0.162 |
| Europe | 3.002 | 2.11 | 2.286 |
| JP | 1.397 | 1.086 | 0.99 |
| CN | 2.23 | 2.129 | 2.858 |
| Rest Of Asia | 1.423 | 1.2 | 1.485 |
| Non Us | 8.14 | 6.587 | 7.782 |

[10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628125000153/adi-20251101.htm)

## The numbers

### Annual consolidated results

| USD billion | 2023-10-28 | 2024-11-02 | 2025-11-01 | 2026-10-31 |
| --- | --- | --- | --- | --- |
| Revenue | 12.306 | 9.427 | 11.02 | 15.179 |
| Operating income | 3.823 | 2.033 | 2.932 | 5.858 |
| Operating margin (calculated) | 31.1% | 21.6% | 26.6% | 38.6% |
| Net income attributable to the parent | 3.315 | 1.635 | 2.267 | 4.997 |

### Revenue by end market

| USD billion | 2023-10-28 | 2024-11-02 | 2025-11-01 |
| --- | --- | --- | --- |
| Industrial | 6.565 | 4.29 | 4.929 |
| Automotive | 2.904 | 2.838 | 3.278 |
| Consumer | 1.245 | 1.208 | 1.435 |
| Communications | 1.592 | 1.091 | 1.378 |

### Consolidated results for individual quarters

| USD billion | 2025-05-03 | 2025-08-02 | 2025-11-01 | 2026-01-31 | 2026-05-02 | 2026-08-01 | 2026-10-31 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Revenue | 2.64 | 2.88 | 3.076* | 3.16 | 3.623 | 4.022 | 4.373 |
| Operating income | 0.678 | 0.818 | 0.945* | 0.997 | 1.38 | 1.613 | 1.869 |
| Operating margin (calculated) | 25.7% | 28.4% | 30.7% | 31.5% | 38.1% | 40.1% | 42.7% |
| Net income attributable to the parent | 0.57 | 0.519 | 0.788* | 0.831 | 1.176 | 1.34 | 1.65 |

\* A marked quarter was calculated by subtracting the earlier cumulative amount.

### Annual consolidated cash flow

| USD billion | 2023-10-28 | 2024-11-02 | 2025-11-01 | 2026-10-31 |
| --- | --- | --- | --- | --- |
| Cash from operations | 4.818 | 3.853 | 4.812 | 6.186 |
| Purchases of property, plant and equipment | 1.261 | 0.73 | 0.534 | 0.733 |
| Share repurchases | 2.964 | 0.616 | 2.165 | 3.324 |
| Cash dividends | 1.679 | 1.795 | 1.924 | 2.088 |

## Roles and comparisons in the industry

[Explore the semiconductor industry](/en/blog/companies/semiconductors/)

### Analog and power chips
[Texas Instruments](/en/blog/companies/semiconductors/texas-instruments/) also sells chips for reading sensor signals and controlling voltage. These products are used in equipment such as factory machinery and cars that need to sense the physical world and manage power. · [Texas Instruments 2025 10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) · [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)

### In-house and contract manufacturing
TI manufactures most of its products in-house. ADI operates its own fabs and obtains more than half of its wafer needs from outside foundries such as [TSMC](/en/blog/companies/semiconductors/tsmc/). · [Texas Instruments 2025 10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) · [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)

## Where to look in the filing

- **10-K, Item 1** · Business and customers
- **Item 7** · Management’s explanation of changes in results
- **Item 8** · Consolidated statements and segment notes
- **10-Q** · Compare the start and end dates to distinguish a quarter from fiscal year to date

Subtotals may include the product lines below them. The same sales can appear by segment, product and region.

## Sources

- [10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628125000153/adi-20251101.htm) · 2025-11-25
- [FY2026 results](https://analogdevices.gcs-web.com/news-releases/news-release-details/analog-devices-reports-record-fourth-quarter-and-fiscal-2026) · 2026-11-24
- [Company results or filing](https://investor.analog.com/news-releases/news-release-details/analog-devices-reports-record-fiscal-third-quarter-2026) · 2026-08-19
- [Filing cover](https://www.sec.gov/Archives/edgar/data/6281/000000628126000073/adi-20260801.htm) · 2026-08-19
- [10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628125000153/0000006281-25-000153-index.htm) · 2025-11-25
- [10-Q](https://www.sec.gov/Archives/edgar/data/6281/000000628126000052/0000006281-26-000052-index.htm) · 2026-05-20
- [10-Q](https://www.sec.gov/Archives/edgar/data/6281/000000628126000073/0000006281-26-000073-index.htm) · 2026-08-19
- [10-Q](https://www.sec.gov/Archives/edgar/data/6281/000000628126000016/0000006281-26-000016-index.htm) · 2026-02-18
- [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)
- [Texas Instruments 2025 10-K](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm)
- [SEC company facts (XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000006281.json)

Original sources checked November 26, 2026 · [1](https://investor.analog.com/news-releases/news-release-details/analog-devices-reports-record-fiscal-third-quarter-2026) · [2](https://www.sec.gov/Archives/edgar/data/6281/000000628125000153/adi-20251101.htm) · [3](https://www.sec.gov/Archives/edgar/data/6281/000000628126000073/adi-20260801.htm)
