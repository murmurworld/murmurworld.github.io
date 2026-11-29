---
title: "마이크론"
description: "DRAM(HBM 포함)·NAND·NOR 메모리와 SSD를 만들어 데이터센터·PC·모바일·자동차 등에 파는 회사다. 전자·시스템 제조사, 대형 데이터센터 및 유통망이 메모리를 구매한다. 고객 시장 이름과 공시 사업부문 이름을 구분해 읽을 필요가 있다."
study:
  question: 같은 D램이어도 HBM을 고르는 고객은 무엇을 사는 걸까?
  answer: 용량은 담을 수 있는 데이터의 양이고 대역폭은 일정 시간에 옮길 수 있는 양이다. 마이크론의 HBM은 D램을 수직으로 쌓고 층 사이를 이으므로, 고객은 몇 GB가 들어가는지와 함께 가속기에 데이터를 얼마나 빨리 건넬 수 있는지를 본다.
  source: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm
---

DRAM(HBM 포함)·NAND·NOR 메모리와 SSD를 만들어 데이터센터·PC·모바일·자동차 등에 파는 회사다.

| 기본 정보 | 내용 |
| --- | --- |
| 본사·본점 | Boise, Idaho |
| 주요 사업장 | 미국·아시아의 메모리 연구·생산 및 조립·검사 거점 |
| 상장·종목 | Nasdaq · MU |
| 공시 사업 구분 | 클라우드 메모리(CMBU) · 핵심 데이터센터(CDBU) · 모바일·클라이언트(MCBU) · 자동차·임베디드(AEBU) · 기타 |
| 최근 연간 결산일 | 2026-09-03 |
| 연간 매출(연결) | 2026-09-03 · 133.188 십억 달러 |
| 발행주식 | 1,277,000,000 · 2026-09-03 · [공시](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) |
| 유통주식 | 1,131,423,212 · 2026-10-02 · [공시](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) |
| 공시 보는 곳 | [10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) |

## 무엇을 파나

| 제품·서비스 | 용도와 쓰는 사람 |
| --- | --- |
| DRAM(DDR·LPDDR·GDDR) | DDR5는 PC·서버 CPU의 작업용 메모리다. LPDDR5X는 저전력이 중요한 기기에 쓰이고, 그래픽카드의 GDDR7은 GPU에 데이터를 건넨다. |
| HBM | AI 가속기 옆에 붙는, 층층이 쌓은 DRAM이다. |
| NAND·SSD | NAND는 전원을 꺼도 데이터를 보존하는 플래시 칩이다. SSD는 이 칩에 읽기·쓰기를 관리하는 컨트롤러를 더한 저장장치다. |
| NOR 플래시 | 자동차와 산업 기기가 켜질 때 쓰는 작은 메모리다. |

엔비디아 H200에 들어가는 마이크론 HBM3E는 DRAM 8장을 쌓은 24GB 제품이다. 베라 루빈(Vera Rubin)용 HBM4는 12장을 쌓아 36GB를 담고, 2026년 1분기에 양산 출하를 시작했다. 24GB와 36GB는 각각 스택 하나의 용량이다. H200 SXM 사양표에 나오는 141GB는 여러 스택을 합쳐 GPU 한 개가 쓸 수 있는 용량이다. [마이크론의 H200용 HBM3E 양산 발표](https://investors.micron.com/news/press-release/2024/Micron-Commences-Volume-Production-of-Industry-Leading-HBM3E-Solution-to-Accelerate-the-Growth-of-AI-02-26-2024/default.aspx) · [엔비디아 H200 SXM 사양](https://docs.nvidia.com/enterprise-reference-architectures/hgx-ai-factory-h100-h200-b200/latest/components.html) · [베라 루빈용 HBM4 출하 발표](https://investors.micron.com/news/press-release/2026/Micron-in-High-Volume-Production-of-HBM4-Designed-for-NVIDIA-Vera-Rubin-PCIe-Gen6-SSD-and-SOCAMM2-03-16-2026/default.aspx)

| 회사 발표 기간 | 제품·사업 지표 |
| --- | --- |
| 2026 회계연도 4분기 | 분기 매출은 542억 3천만 달러였고 영업활동에서 들어온 현금은 439억 7천만 달러였다. [회사 실적 발표·공시](https://www.sec.gov/Archives/edgar/data/723125/000072312526000018/a2026q4ex991-pressrelease.htm) |

## 제품 깊이 보기

회사 공개 자료로 원리와 수치를 확인해 적었다(확인한 날 2026-11-29). `계산`이라고 적은 값은 직접 계산했다.

### DRAM

**한 줄.** 프로세서가 지금 쓰는 데이터를 담아 두는 메모리다. 전원이 꺼지면 내용이 사라진다.

**원리.** DRAM의 셀 하나는 축전기 하나와 트랜지스터 하나로 되어 있다. 축전기에 전하가 차 있으면 1, 비어 있으면 0이다. 트랜지스터는 축전기로 가는 길을 여닫는 스위치다.

전하는 가만히 두어도 조금씩 샌다. 그래서 주기적으로 다시 채운다(리프레시).

공정 세대를 바꾸면 웨이퍼 한 장에 비트가 더 들어가고 비트당 원가가 내려간다. 마이크론은 DRAM 공정 세대를 1α(알파), 1β(베타), 1γ(감마) 순서로 부른다. 1γ는 마이크론이 극자외선(EUV) 노광을 처음 쓴 DRAM 공정이다.

제품 이름의 DDR은 클록 신호 한 번에 데이터를 두 번 보낸다는 뜻이다. 신호가 오를 때 한 번, 내릴 때 한 번이다.

**수치.**

| 항목 | DDR4 | DDR5 |
| --- | --- | --- |
| 전송 속도 | 최대 3200MT/s | 4800-8800MT/s |
| 동작 전압 | 1.2V | 1.1V |
| 칩 하나의 용량 | 2Gb-16Gb | 16Gb, 24Gb, 32Gb |

MT/s는 1초에 데이터를 보내는 횟수를 백만 번 단위로 적은 값이다.

| 공정 세대 | 회사가 밝힌 내용 |
| --- | --- |
| 1α | 2026 회계연도에 버지니아 매너서스 공장에서 1α DDR4 생산을 시작했다 |
| 1β | HBM4 36GB 12단에 쓴다 |
| 1γ | 2025 회계연도에 출하 시작. 웨이퍼당 비트 밀도가 1β보다 30% 넘게 높다. 2026 회계연도 4분기 DRAM 비트 생산의 과반 |

**어려운 까닭.**

- 원가: 마이크론은 선폭, 마스크 층수와 공정 단계 수, 수율 들이 제조 원가를 정한다고 적었다.
- 생산능력: 공정을 바꿔 얻는 비트만으로는 모자라 새 웨이퍼 생산능력이 든다고 적었다. 뉴욕 첫 공장은 2026년 1월에 착공했고 첫 웨이퍼는 2030년으로 잡았다.

### HBM

**한 줄.** DRAM 칩을 쌓고 실리콘 관통 전극(TSV)으로 이은 메모리다. 쌓는 구조와 공법은 [SK하이닉스](/blog/companies/semiconductors/sk-hynix/) 글에 적었다.

**원리.** 마이크론은 HBM을 웨이퍼 세 가지로 만든다고 설명한다. TSV가 있는 DRAM 칩, TSV가 없는 두꺼운 맨 위 칩, TSV가 있는 로직 칩이다. 시험을 통과한 칩만 로직 칩 위에 쌓는다. 맨 위 칩은 메모리 노릇을 하면서 쌓은 덩어리를 버틴다.

대역폭은 핀(입출력 단자) 수와 핀 하나의 속도로 정해진다.

> 대역폭(GB/s) = 핀 수 × 핀 하나의 속도(Gbps) ÷ 8

**수치.**

| 제품 | 핀 수 | 핀 속도 | 대역폭 | 회사가 밝힌 내용 |
| --- | --- | --- | --- | --- |
| HBM3E 8단 24GB | 1,024개 | 9.2Gbps 초과 | 1.2TB/s 초과 | 엔비디아 H200에 들어간다 |
| HBM3E 12단 36GB | 1,024개 | 9.2Gbps 초과 | 1.2TB/s 초과 | 2026 회계연도 HBM 출하의 과반 |
| HBM4 12단 36GB | 2,048개 | 11Gbps 초과 | 2.8TB/s 초과 | 1β 공정. HBM3E보다 대역폭 2.3배, 전력 효율 20% 넘게 개선 |
| HBM4 16단 48GB | (자료에 없음) | (자료에 없음) | (자료에 없음) | 고객에게 샘플 출하. 12단보다 용량 33% 많다 |

- HBM4 12단은 HBM3E 12단과 용량이 같다. 달라진 것은 대역폭이다.
- 마이크론은 HBM4의 로직 칩(베이스 다이)과 DRAM 칩을 자체 설계하고 자체 생산한다고 적었다.
- 다음 제품 HBM4E는 1γ 공정을 쓰고, 2027년에 양산을 늘릴 계획이라고 적었다.

**어려운 까닭.**

- 아주 얇은 칩을 TSV 수천 개로 잇는 구조라 제조 정밀도가 더 높아야 한다고 마이크론은 설명한다.
- 10-K는 여러 겹을 쌓은 HBM에서 수율과 품질을 맞추는 일을 기술 장벽으로 든다.

### 그 밖

- NAND: 마이크론 세대 이름은 G8, G9다. TLC와 QLC 낸드를 만든다. 두 이름의 뜻과 셀 원리는 [샌디스크](/blog/companies/semiconductors/sandisk/) 글에 적었다.
- SSD: G9 QLC 낸드로 만든 245TB 6600 ION SSD를 2026 회계연도에 출하하기 시작했다.

### 공정에서의 자리

장비([램리서치](/blog/companies/semiconductors/lam-research/) 등) → **웨이퍼 공정 · 조립 · 검사(마이크론)** → 가속기 · 서버 · 기기 회사([엔비디아](/blog/companies/semiconductors/nvidia/) 등)

마이크론은 자기 공장에서 제품을 만들고 일부 공정은 외주를 쓴다. HBM의 베이스 다이도 직접 만든다. 같은 HBM4에서 [SK하이닉스](/blog/companies/semiconductors/sk-hynix/)는 베이스 다이에 [TSMC](/blog/companies/semiconductors/tsmc/)의 로직 공정을 쓴다.

### 돈이 생기는 구조

| 사업부 | 무엇을 누구에게 | 2026 회계연도 매출(십억 달러) |
| --- | --- | --- |
| 클라우드 메모리(CMBU) | 대형 클라우드 고객용 메모리, 모든 데이터센터 고객용 HBM | 43.085 |
| 핵심 데이터센터(CDBU) | 데이터센터 SSD와 낸드, OEM · 기업 · 네오클라우드 고객용 메모리 | 37.592 |
| 모바일·클라이언트(MCBU) | 휴대폰과 PC용 메모리 · 저장장치 | 36.601 |
| 자동차·임베디드(AEBU) | 자동차 · 산업 · 소비자 기기용 메모리 · 저장장치 | 15.886 |

HBM 매출은 사업부 표에서는 CMBU에, 제품별 표에서는 DRAM에 들어간다. 매출은 제품의 통제가 고객에게 넘어가는 시점에 잡는다. 여러 해짜리 전략 고객 계약은 정한 물량을 사지 않아도 값을 치르는 꼴(take-or-pay)이다. 이 계약의 가격은 대부분 위아래 한도를 둔다.

### 지표 읽는 법

| 지표 | 뜻 | 조심할 점 |
| --- | --- | --- |
| 비트 출하량(bit shipments) | 판 메모리 용량을 비트로 모두 더한 값 | 2026 회계연도에 DRAM, NAND 모두 20%대 중반 늘었다. 범위로만 적는다 |
| 평균 판매가격(ASP) | 매출을 출하한 비트로 나눈 값 | DRAM 약 180%, NAND 약 200% 올랐다. 가격 한도가 있는 계약 물량이 섞여 있다 |
| 사업부 매출 | 고객 시장별로 나눈 매출 | 제품별 · 지역별 표와 같은 매출이다 |
| 대역폭과 용량 | 1초에 옮기는 양과 담는 양 | 세대가 바뀌어도 용량은 같고 대역폭만 느는 일이 있다 |

> 매출 변화율 = (1 + 출하량 증가율) × (1 + 가격 변화율) − 1

### 공시에 없는 것

- HBM만의 매출. 제품별 표는 DRAM, NAND, 기타 세 줄이다
- 공정 세대별 생산 비중의 값. '과반'으로만 적는다
- 고객 이름. 2026 회계연도에는 매출의 10%를 넘긴 고객이 없었다

### 확인 문제

1. 비트 출하량 증가를 25%로 놓고 가격이 180% 올랐다면 DRAM 매출은 얼마나 느나? → 1.25 × 2.80 = 3.50배, 250% 증가다 `계산`. 원고 표로는 100.679 ÷ 28.578 = 3.52배다 `계산`. 10-K는 252%라고 적었다.
2. HBM4의 대역폭을 식으로 구하면? → 2,048 × 11 ÷ 8 = 2,816GB/s `계산`. 회사 표기 2.8TB/s 초과와 맞는다. HBM3E는 1,024 × 9.2 ÷ 8 = 1,178GB/s다 `계산`.
3. 8단 24GB, 12단 36GB, 16단 48GB에서 칩 한 장의 용량은? → 24 ÷ 8, 36 ÷ 12, 48 ÷ 16 모두 3GB다 `계산`. 16단은 12단보다 48 ÷ 36 = 1.33배 담는다 `계산`.

### 이 절의 출처

- [마이크론 FY2026 10-K(회사 IR 게시본)](https://d18rn0p25nwr6d.cloudfront.net/CIK-0000723125/0c98fec7-7a71-4772-886d-de87a788cf60.html)
- [마이크론 · DDR5 제품 설명](https://www.micron.com/products/memory/dram-components/ddr5-sdram)
- [마이크론 · 1γ DRAM 기술](https://www.micron.com/products/memory/1gamma-dram-technology)
- [마이크론 · HBM4 제품 설명](https://www.micron.com/products/memory/hbm/hbm4)
- [마이크론 · HBM3E 제품 설명](https://www.micron.com/products/memory/hbm/hbm3e)
- [마이크론 · H200용 HBM3E 양산 발표(2024-02-26)](https://investors.micron.com/news/press-release/2024/Micron-Commences-Volume-Production-of-Industry-Leading-HBM3E-Solution-to-Accelerate-the-Growth-of-AI-02-26-2024/default.aspx)
- [마이크론 · 베라 루빈용 HBM4 출하 발표(2026-03-16)](https://investors.micron.com/news/press-release/2026/Micron-in-High-Volume-Production-of-HBM4-Designed-for-NVIDIA-Vera-Rubin-PCIe-Gen6-SSD-and-SOCAMM2-03-16-2026/default.aspx)
- [SK하이닉스 뉴스룸 · 반도체 101(DRAM의 리프레시)](https://news.skhynix.com/en/semiconductor-101-when-semiconductors-sk-hynix-made-their-mark-on-the-world/)
- [SK하이닉스 · TSMC와 HBM4 협력(2024-04-19)](https://news.skhynix.com/sk-hynix-partners-with-tsmc-to-strengthen-hbm-technological-leadership/)

## 누구에게 파나

전자·시스템 제조사, 대형 데이터센터 및 유통망이 메모리를 구매한다. 고객 시장 이름과 공시 사업부문 이름을 구분해 읽을 필요가 있다.

마이크론은 2025년 12월 3일 일반 소비자용 Crucial 사업에서 철수한다고 발표했다. 소비자 유통망에는 2026년 2월까지 공급하고 기존 제품의 보증과 지원은 계속한다고 밝혔다. [마이크론 공식 발표](https://investors.micron.com/node/49841/pdf)

2026 회계연도에는 연결 매출의 10% 이상을 차지한 고객이 없었다. [10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)

### 지역별 매출

| 십억 달러 | 2024-08-29 | 2025-08-28 | 2026-09-03 |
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

## 숫자로 보기

### 연결 손익 · 연간

| 십억 달러 | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| 매출 | 25.111 | 37.378 | 133.188 |
| 영업이익 | 1.304 | 9.77 | 99.34 |
| 영업이익률(계산) | 5.2% | 26.1% | 74.6% |
| 순이익(지배주주) | 0.778 | 8.539 | 84.969 |

### 사업부별

| 십억 달러 | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| 클라우드 메모리(CMBU) | 3.792 | 13.524 | 43.085 |
| 핵심 데이터센터(CDBU) | 4.984 | 7.229 | 37.592 |
| 모바일·클라이언트(MCBU) | 11.667 | 11.859 | 36.601 |
| 자동차·임베디드(AEBU) | 4.631 | 4.753 | 15.886 |
| 기타 | 0.037 | 0.013 | 0.024 |

### 제품별(메모리 종류)

| 십억 달러 | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| DRAM | 17.603 | 28.578 | 100.679 |
| NAND | 7.227 | 8.503 | 31.785 |
| 기타 제품 매출 | 0.281 | 0.297 | 0.724 |

### 연결 손익 · 분기 3개월

| 십억 달러 | 2025-05-29 | 2025-08-28 | 2025-11-27 | 2026-02-26 | 2026-05-28 | 2026-09-03 |
| --- | --- | --- | --- | --- | --- | --- |
| 매출 | 9.301 | 11.315* | 13.643 | 23.86 | 41.456 | 54.229* |
| 영업이익 | 2.169 | 3.654* | 6.136 | 16.135 | 33.318 | 43.751* |
| 영업이익률(계산) | 23.3% | 32.3% | 45.0% | 67.6% | 80.4% | 80.7% |
| 순이익(지배주주) | 1.885 | 3.201* | 5.24 | 13.785 | 28.243 | 37.701* |

* 별표가 붙은 분기 값은 누적액 차이로 계산했다.

### 연결 현금흐름 · 연간

| 십억 달러 | 2024-08-29 | 2025-08-28 | 2026-09-03 |
| --- | --- | --- | --- |
| 영업현금흐름 | 8.507 | 17.525 | 89.675 |
| 설비투자(유형자산 취득) | 8.386 | 15.857 | 30.712 |
| 자사주 매입(현금) | 0.3 | 0 | 0.65 |
| 배당금 지급(현금) | 0.513 | 0.522 | 0.61 |

## 업종 내 역할과 비교

[반도체 업종 전체 보기](/blog/companies/semiconductors/)

### DRAM·HBM과 낸드
연산할 데이터를 담아 두는 DRAM과 HBM은 [삼성전자](/blog/companies/semiconductors/samsung-electronics/), [SK하이닉스](/blog/companies/semiconductors/sk-hynix/)도 판다. 전원을 꺼도 데이터를 보관하는 낸드에서는 [샌디스크](/blog/companies/semiconductors/sandisk/)와 키옥시아도 비교할 수 있다. · [Micron FY2026 10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)

### 메모리를 사는 곳
[엔비디아](/blog/companies/semiconductors/nvidia/)는 공시에 마이크론·SK하이닉스·삼성전자를 메모리 공급사로 적었다. 회사별 납품량은 공개하지 않았다. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)

### 공장에 장비를 파는 곳
[램리서치](/blog/companies/semiconductors/lam-research/)가 공개한 주요 고객에는 마이크론·SK하이닉스·삼성전자 같은 메모리 회사와 파운드리 [TSMC](/blog/companies/semiconductors/tsmc/)가 함께 나온다. · [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)

## 공시에서 볼 곳

- **10-K Item 1** · 사업과 고객
- **Item 7** · 경영진이 설명한 매출 변화
- **Item 8** · 연결재무제표와 부문 주석의 금액 대조
- **10-Q** · 표의 시작일·종료일로 분기와 누계 구분

소계에는 하위 항목이 포함될 수 있다. 사업부문별·제품별·지역별 표는 같은 매출을 나눠 본 것이다.

## 출처

- [10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm) · 2026-10-09
- [10-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/0000723125-26-000023-index.htm) · 2026-10-09
- [회사 실적 발표·공시](https://www.sec.gov/Archives/edgar/data/723125/000072312526000018/a2026q4ex991-pressrelease.htm) · 2026-09-30
- [10-Q](https://www.sec.gov/Archives/edgar/data/723125/000072312526000015/0000723125-26-000015-index.htm) · 2026-06-25
- [10-Q](https://www.sec.gov/Archives/edgar/data/723125/000072312525000046/0000723125-25-000046-index.htm) · 2025-12-18
- [10-Q](https://www.sec.gov/Archives/edgar/data/723125/000072312526000006/0000723125-26-000006-index.htm) · 2026-03-19
- [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)
- [SEC 연결 재무 수치(XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0000723125.json)

원문 대조 2026-11-26 · [1](https://www.sec.gov/Archives/edgar/data/723125/000072312526000015/mu-20260528.htm) · [2](https://www.sec.gov/Archives/edgar/data/723125/000072312526000018/a2026q4ex991-pressrelease.htm) · [3](https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm)
