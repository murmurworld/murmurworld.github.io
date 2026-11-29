---
title: "엔비디아"
description: "AI 학습·추론용 데이터센터 컴퓨팅·네트워킹 제품과 게이밍·전문가용 GPU, 자동차 플랫폼을 파는 회사다. 클라우드 사업자와 서버 제조사는 데이터센터 플랫폼을, 그래픽카드 업체와 PC 제조사는 그래픽 칩을 구매한다."
study:
  question: AI 서버에 GPU를 더 꽂으면 성능도 그대로 늘어날까?
  answer: 여러 GPU가 한 모델을 나눠 계산하면 중간 결과를 서로 옮기는 시간도 든다. 엔비디아가 GPU와 함께 NVLink 연결 장치와 스위치를 공급하는 이유는 연산 칩이 데이터가 올 때까지 기다리는 시간을 줄이기 위해서다.
  source: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm
---

AI 학습·추론용 데이터센터 컴퓨팅·네트워킹 제품과 게이밍·전문가용 GPU, 자동차 플랫폼을 파는 회사다.

| 기본 정보 | 내용 |
| --- | --- |
| 본사·본점 | Santa Clara, CA |
| 주요 사업장 | 칩·시스템을 설계하고 웨이퍼 생산과 조립·검사는 외부 업체를 활용한다 |
| 상장·종목 | Nasdaq · NVDA |
| 공시 사업 구분 | 컴퓨트·네트워킹 · 그래픽 |
| 최근 연간 결산일 | 2026-01-25 |
| 연간 매출(연결) | 2026-01-25 · 215.938 십억 달러 |
| 기간 누계 매출(연결) | 2026-01-26 – 2026-10-25 · 293.681 십억 달러 |
| 발행주식 | 24,304,000,000 · 2026-01-25 · [공시](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) |
| 유통주식 | 24,100,000,000 · 2026-08-21 · [공시](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm) |
| 공시 보는 곳 | [10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) |

## 무엇을 파나

| 제품·서비스 | 용도와 쓰는 사람 |
| --- | --- |
| 데이터센터 GPU·시스템 | AI 학습과 추론에 쓰는 GPU를 칩부터 서버 묶음까지(블랙웰·루빈 계열) 판다. |
| 네트워킹 | GPU 서버끼리 빠르게 데이터를 주고받게 하는 스위치와 네트워크 카드다. |
| CUDA·AI 소프트웨어 | 엔비디아 GPU에서 프로그램을 돌리게 하는 개발 도구다. 많은 AI 프로그램이 이 도구로 만들어진다. |
| 지포스·전문가용 GPU | 게임용 그래픽카드와, 설계·영상 작업에 쓰는 전문가용 그래픽카드다. |

| 회사 발표 기간 | 제품·사업 지표 |
| --- | --- |
| 2027 회계연도 3분기 | 데이터센터 매출은 1,076억 달러로 전체 매출의 약 93%였다. [회사 실적 발표·공시](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27pr.htm) |

<h3 id="memory-suppliers">엔비디아 GPU에는 누구의 메모리가 들어갈까?</h3>

엔비디아가 연차보고서에서 밝힌 메모리 공급사는 삼성전자, SK하이닉스, 마이크론이다. 세 회사를 한 제품의 부품표에 나란히 넣으면 오해가 생긴다. 어느 GPU인지, 회사가 양산을 발표했는지, 실제 탑재한 보드를 공개했는지를 함께 보면 관계가 선명해진다. [엔비디아 연차보고서 · 제조와 공급망](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)

| 엔비디아 제품 | 메모리와 공급사 | 어디까지 확인됐나 |
| --- | --- | --- |
| H100 SXM | SK하이닉스 HBM3 | SK하이닉스가 H100용 HBM3 양산을 발표했다. 엔비디아 사양에서 H100 SXM 한 개의 메모리는 80GB다. [SK하이닉스 발표](https://news.skhynix.com/en/sk-hynix-to-supply-industrys-first-hbm3-dram-to-nvidia/) |
| H200 SXM | 마이크론 HBM3E | 마이크론이 H200용으로 양산한 8단 스택 하나는 24GB다. GPU 한 개에 표시되는 메모리 용량은 141GB다. [마이크론 발표](https://investors.micron.com/news/press-release/2024/Micron-Commences-Volume-Production-of-Industry-Leading-HBM3E-Solution-to-Accelerate-the-Growth-of-AI-02-26-2024/default.aspx) · [엔비디아 SXM 사양](https://docs.nvidia.com/enterprise-reference-architectures/hgx-ai-factory-h100-h200-b200/latest/components.html) |
| 베라 루빈 | 삼성전자 HBM4 | 삼성전자는 루빈 플랫폼을 위해 설계한 HBM4를 양산 중이라고 밝혔다. 같은 행사에서 선보인 HBM4E는 후속 세대다. [삼성전자 GTC 발표](https://news.samsung.com/global/samsung-unveils-hbm4e-showcasing-comprehensive-ai-solutions-nvidia-partnership-and-vision-at-nvidia-gtc-2026) |
| 베라 루빈 | SK하이닉스 HBM4와 SOCAMM2 | 공개한 실물에서 루빈 GPU 옆에는 12단 36GB HBM4가, 베라 CPU 쪽에는 96GB SOCAMM2 모듈이 달려 있다. 같은 보드에서 두 메모리가 서로 다른 프로세서를 맡는다. [실물 사진과 부품 설명](https://news.skhynix.com/en/tsmc-oip-conference-2026/) |
| 베라 루빈 | 마이크론 HBM4 | 마이크론은 루빈용으로 설계한 12단 36GB 스택을 2026년 1분기부터 양산 출하했다고 밝혔다. [마이크론 출하 발표](https://investors.micron.com/news/press-release/2026/Micron-in-High-Volume-Production-of-HBM4-Designed-for-NVIDIA-Vera-Rubin-PCIe-Gen6-SSD-and-SOCAMM2-03-16-2026/default.aspx) |
| 지포스 RTX 3090 | 마이크론 GDDR6X | 게임용 그래픽카드에는 화면을 그릴 때 쓸 데이터를 GDDR6X에 둔다. RTX 3090의 24GB는 카드 한 장에 달린 그래픽 메모리의 총용량이다. [공급 발표와 카드 사양](/stocks/?company=NVDA&case=micron-geforce-gddr6x#case-micron-geforce-gddr6x) |

서버에 꽂히기까지 여러 회사가 손을 거친다. TSMC의 CoWoS-S 구조를 보면 GPU와 HBM 사이의 촘촘한 배선은 실리콘 인터포저가 맡는다. 그 아래 패키지 기판은 패키지와 바깥 보드를 전기적으로 잇는다. 삼성전기가 공급 계약을 발표한 부품은 이 기판이고, 삼성전자가 만드는 HBM은 데이터를 담는 별도 부품이다. 발표에는 H200의 기판 공급사까지 나오지는 않는다. [TSMC 패키징 구조](https://3dfabric.tsmc.com/english/dedicatedFoundry/technology/cowos.htm) · [삼성전기 공급 계약](https://www.samsungsem.com/global/newsroom/news/view.do?id=10614)

## 누구에게 파나

클라우드 사업자와 서버 제조사는 데이터센터 플랫폼을, 그래픽카드 업체와 PC 제조사는 그래픽 칩을 구매한다.

2027 회계연도 상반기 직접 고객 세 곳의 매출 비중은 각각 16%, 15%, 13%였다. 해당 문단은 이들의 이름을 공개하지 않았다. [10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm)

### 지역별 매출

| 십억 달러 | 2024-01-28 | 2025-01-26 | 2026-01-25 |
| --- | --- | --- | --- |
| US | 31.533 | 77.482 | 149.617 |
| TW | 14.912 | 23.6 | 42.345 |
| China Including Hong Kong | 12.33 | 25.048 | 19.677 |
| Other Countries | 2.147 | 4.367 | 4.299 |

[10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)

## 숫자로 보기

### 연결 손익 · 연간

| 십억 달러 | 2024-01-28 | 2025-01-26 | 2026-01-25 |
| --- | --- | --- | --- |
| 매출 | 60.922 | 130.497 | 215.938 |
| 영업이익 | 32.972 | 81.453 | 130.387 |
| 영업이익률(계산) | 54.1% | 62.4% | 60.4% |
| 순이익(지배주주) | 29.76 | 72.88 | 120.067 |

### 사업부문별(공시 보고부문)

| 십억 달러 | 2024-01-28 | 2025-01-26 | 2026-01-25 |
| --- | --- | --- | --- |
| 컴퓨트·네트워킹 | 47.405 | 116.193 | 193.479 |
| 그래픽 | 13.517 | 14.304 | 22.459 |

### 시장·제품군별

| 십억 달러 | 2024-01-28 | 2025-01-26 | 2026-01-25 |
| --- | --- | --- | --- |
| 데이터센터 합계 | 47.525 | 115.186 | 193.737 |
| 컴퓨트 (가속 컴퓨팅) | 38.95 | 102.196 | 162.361 |
| 네트워킹 | 8.575 | 12.99 | 31.376 |
| 게이밍 | 10.447 | 11.35 | 16.042 |
| 전문가용 시각화 | 1.553 | 1.878 | 3.191 |
| 자동차 | 1.091 | 1.694 | 2.349 |
| OEM·기타 | 0.306 | 0.389 | 0.619 |

### 연결 손익 · 분기 3개월

| 십억 달러 | 2025-04-27 | 2025-07-27 | 2025-10-26 | 2026-01-25 | 2026-04-26 | 2026-07-26 | 2026-10-25 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 매출 | 44.062 | 46.743 | 57.006 | 68.127* | 81.615 | 96.221 | 115.844 |
| 영업이익 | 21.638 | 28.44 | 36.01 | 44.299* | 53.536 | 63.734 | 77.52 |
| 영업이익률(계산) | 49.1% | 60.8% | 63.2% | 65.0% | 65.6% | 66.2% | 66.9% |
| 순이익(지배주주) | 18.775 | 26.422 | 31.91 | 42.96* | 58.321 | 59.688 | 65.287 |

* 별표가 붙은 분기 값은 누적액 차이로 계산했다.

### 연결 현금흐름 · 연간

| 십억 달러 | 2024-01-28 | 2025-01-26 | 2026-01-25 |
| --- | --- | --- | --- |
| 영업현금흐름 | 28.09 | 64.089 | 102.718 |
| 설비투자(생산적 자산 취득) | 1.069 | 3.236 | 6.042 |
| 자사주 매입(현금) | 9.533 | 33.706 | 40.086 |
| 배당금 지급(현금) | 0.395 | 0.834 | 0.974 |

### 같은 기간 누계 · 연결

| 십억 달러 | 2025-01-27 – 2025-10-26 | 2026-01-26 – 2026-10-25 |
| --- | --- | --- |
| 매출 | 147.811 | 293.681 |
| 영업이익 | 86.088 | 194.791 |
| 순이익(지배주주) | 77.107 | 183.297 |
| 영업현금흐름 | 66.53 | 122.675 |
| 설비투자(생산적 자산 취득) | 4.758 | 8.856 |
| 자사주 매입(현금) | 36.271 | 61.166 |
| 배당금 지급(현금) | 0.732 | 12.316 |

## 업종 내 역할과 비교

[반도체 업종 전체 보기](/blog/companies/semiconductors/)

### AI 가속기
[AMD](/blog/companies/semiconductors/amd/)의 Instinct와 엔비디아 가속기는 데이터센터에서 AI 모델을 학습시키고 실행하는 데 쓰인다. [인텔](/blog/companies/semiconductors/intel/)도 Gaudi로 이 시장에 도전했고, 일부 클라우드 회사는 가속기를 직접 설계한다. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

### 칩을 대신 만드는 곳
엔비디아가 연산 칩을 설계하고 [TSMC](/blog/companies/semiconductors/tsmc/)나 [삼성전자](/blog/companies/semiconductors/samsung-electronics/) 같은 파운드리가 웨이퍼 위에 칩을 만든다. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)

### 메모리를 파는 곳
연산 칩 옆에서 데이터를 빠르게 보내려면 메모리가 필요하다. 엔비디아는 [SK하이닉스](/blog/companies/semiconductors/sk-hynix/), [마이크론](/blog/companies/semiconductors/micron/), 삼성전자를 공급사로 밝혔고, 회사마다 얼마나 사는지는 공개하지 않았다. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)

## 공시에서 볼 곳

- **10-K Item 1** · 사업과 고객
- **Item 7** · 경영진이 설명한 매출 변화
- **Item 8** · 연결재무제표와 부문 주석의 금액 대조
- **10-Q** · 표의 시작일·종료일로 분기와 누계 구분

소계에는 하위 항목이 포함될 수 있다. 사업부문별·제품별·지역별 표는 같은 매출을 나눠 본 것이다.

## 출처

- [10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · 2026-02-25
- [10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm) · 2026-08-26
- [Interim results](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27pr.htm) · 2026-11-17
- [공시 표지](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000073/nvda-20260826.htm)
- [10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/0001045810-26-000021-index.htm) · 2026-02-25
- [10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000052/0001045810-26-000052-index.htm) · 2026-05-20
- [10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/0001045810-26-000075-index.htm) · 2026-08-26
- [10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581025000230/0001045810-25-000230-index.htm) · 2025-11-19
- [SEC 연결 재무 수치(XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0001045810.json)

원문 대조 2026-11-26 · [1](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [2](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm) · [3](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27pr.htm)
