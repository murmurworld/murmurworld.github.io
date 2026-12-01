---
title: "TSMC"
description: "고객이 설계한 반도체를 위탁 제조하는 전문 파운드리이며, 마스크·패키징·테스트 서비스도 판다. 설계 회사와 시스템 업체가 설계도를 맡기고 생산 대가를 낸다. 같은 공정이라도 고객 제품은 스마트폰 칩일 수도, 서버 칩일 수도 있다."
study:
  question: 서로 경쟁하는 칩 설계사들이 같은 TSMC 공장을 쓰는 이유는?
  answer: TSMC는 고객 설계로 반도체를 생산하고 자기 이름으로 그 고객과 경쟁하는 칩을 내놓지 않는 위탁생산 방식을 택했다. 설계사는 자기 공장을 짓지 않고 공정 기술에 접근하고, TSMC는 여러 고객의 주문을 모아 공장을 돌린다.
  source: https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm
---

고객이 설계한 반도체를 위탁 제조하는 전문 파운드리이며, 마스크·패키징·테스트 서비스도 판다.

| 기본 정보 | 내용 |
| --- | --- |
| 본사·본점 | Hsinchu, Taiwan |
| 주요 사업장 | 대만 중심의 웨이퍼 공장·첨단 패키징과 해외 생산 법인 |
| 상장·종목 | Taiwan Stock Exchange (2330), NYSE ADR (TSM) · TSM |
| 최근 연간 결산일 | 2025-12-31 |
| 연간 매출(연결) | 2025-12-31 · 3,809.054 십억 대만 달러 |
| 기간 누계 매출(연결) | 2026-01-01 – 2026-09-30 · 3,898.727 십억 대만 달러 |
| 발행주식 | 보통주(천 주 단위 공시) 25,932,370,000 · 2026-09-30 · [공시](https://investor.tsmc.com/sites/ir/financial-report/2026/TSMC%202026Q3%20Consolidated%20Financial%20Statements_E_0_0.pdf) |
| 공시 보는 곳 | [20-F](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm) |

## 무엇을 파나

| 제품·서비스 | 용도와 쓰는 사람 |
| --- | --- |
| 첨단 공정 위탁 생산 | 고객이 설계한 AI 가속기나 스마트폰 칩을 웨이퍼 위에 만든다. N3와 N2는 제조 공정의 세대 이름이다. N2에서는 전류가 흐르는 얇은 층을 스위치 역할을 하는 게이트가 사방에서 감싼다. [TSMC의 N2 구조 설명](https://research.tsmc.com/page/transistor-structure/59.html) |
| 고성능 컴퓨팅(HPC)용 생산 | 데이터센터 AI 칩과 서버 CPU처럼 계산을 많이 하는 칩을 만든다. |
| 스마트폰용 생산 | 스마트폰 두뇌 칩(AP)을 만든다. |
| 첨단 패키징 | 칩 여러 개와 HBM을 한 덩어리로 묶는 뒷공정도 맡는다. |

GPU 옆에 붙은 HBM으로 신호가 어떻게 건너갈까? TSMC의 CoWoS-S는 두 칩 아래에 넓은 실리콘 인터포저를 깔아 미세한 배선을 잇는다. CoWoS-L에서는 재배선층에 짧은 실리콘 연결 칩을 묻어, 배선이 특히 촘촘한 구간을 이어 준다. 엔비디아는 베라 루빈 NVL72에 TSMC의 CoWoS를 썼다고 밝혔다. [TSMC의 S형·L형 단면도](https://3dfabric.tsmc.com/english/dedicatedFoundry/technology/cowos.htm) · [엔비디아 생산 발표](https://nvidianews.nvidia.com/news/nvidia-expands-commitments-with-supply-chain-partners-to-support-ai-infrastructure-buildout)

| 회사 발표 기간 | 제품·사업 지표 |
| --- | --- |
| 2026년 3분기 | 웨이퍼 매출의 79%가 7나노 이하 공정에서 나왔다. 3나노가 33%, 2나노가 8%였다. [회사 실적 발표·공시](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000726/a3q26e_withguidancexfinal.htm) |

## 제품 깊이 보기

회사 공개 자료로 원리와 수치를 확인해 적었다(확인한 날 2026-11-29). `계산`이라고 적은 값은 직접 계산했다.

### 첨단 공정 위탁 생산

**한 줄.** 고객이 넘긴 설계도대로 웨이퍼 위에 트랜지스터와 배선을 만들어 돌려주는 일이다.

**원리.** 트랜지스터는 게이트에 건 전압으로 채널의 전류를 켜고 끄는 스위치다. TSMC는 평면형 구조에서 게이트가 짧아지면 채널을 붙잡는 힘이 약해진다고 설명한다. 그래서 세대를 거치며 게이트가 채널에 닿는 면을 늘렸다.

- 평면형: 게이트가 채널 위 한 면에만 닿는다.
- 핀펫(FinFET): 채널을 지느러미처럼 세우고 게이트가 세 면을 감싼다.
- 나노시트: 얇은 판 모양 채널을 게이트가 사방에서 감싼다. 게이트 올 어라운드(GAA)라고도 부른다.

N7, N5, N3, N2 같은 이름의 숫자는 세대 표시다. 칩 안의 어느 치수와 같은 값은 아니다.

**수치.**

| 공정 | 트랜지스터 구조 | 양산 시작(TSMC 표기) | 웨이퍼 매출 비중 2025년 `계산` | 2026년 3분기 |
| --- | --- | --- | --- | --- |
| 16nm | 핀펫(첫 적용) | 2014년 | 6.6% | 5.7% `계산` |
| N7(7nm) | 핀펫 | 2018년 | 14.0% | 10.1% `계산` |
| N5(5nm) | 핀펫 | 2020년 | 36.1% | 27.6% `계산` |
| N3(3nm) | 핀펫 | 2022년 | 24.3% | 33% |
| N2(2nm) | 나노시트 | 2025년 4분기 | (매출 없음) | 8% |

- N7을 고친 N7+는 2019년에 양산했다. TSMC는 파운드리 업계에서 EUV 노광을 쓴 첫 상용 공정이라고 적었다.
- TSMC 논문 요약은 N2를 앞 세대 3nm 공정과 견줬다. 속도가 15% 빠르거나 전력이 30% 적고, 칩 밀도는 1.15배를 넘는다.
- 7nm 이하 공정을 합치면 2025년 74.4%다 `계산`. 2026년 3분기에는 79%였다.

**어려운 까닭.**

- 구조 전환: 몇 세대마다 노광 방식이나 트랜지스터 구조가 바뀐다. N7+에서 EUV가, N2에서 나노시트가 들어왔다.
- 규모: 2025년 생산 능력은 12인치 환산으로 연 1,700만 장을 넘었다. 같은 해 설비투자는 1,272.41 십억 대만 달러였다.
- 가짓수: 2025년에 공정 기술 305가지로 고객 534곳의 제품 12,682종을 만들었다.

### 첨단 패키징 CoWoS

**한 줄.** 연산 칩과 HBM 여러 개를 한 패키지로 묶는 뒷공정이다.

**원리.** CoWoS는 Chip on Wafer on Substrate의 머리글자다. 칩을 인터포저(칩 사이를 잇는 중간 배선판)에 올리고, 그것을 다시 패키지 기판에 올린다. 인터포저는 연산 칩과 HBM 사이를 촘촘한 배선으로 잇는다. 기판은 그보다 굵은 배선으로 전원과 신호를 메인보드 쪽으로 넓혀 보낸다. 인터포저를 만드는 재료에 따라 세 종류가 있다.

**수치.**

| 종류 | 인터포저 재료 | 크기·배선(TSMC 표기) | 양산 |
| --- | --- | --- | --- |
| CoWoS-S | 실리콘 | 레티클 3.3배(약 2,700㎟)까지 | 2012년부터 |
| CoWoS-R | 재배선층(RDL). 폴리머와 구리 배선 | 배선 피치 최소 4μm(선폭과 간격 2μm) | 2023년부터 |
| CoWoS-L | 재배선층에 실리콘 연결 칩(LSI)을 묻음 | 첫 제품이 레티클 3.5배 | 2024년부터 |

- 레티클은 노광 장비가 한 번에 찍는 영역이다. 인터포저 크기를 그 몇 배인지로 적는다.
- TSMC는 3.3배보다 큰 인터포저에는 L형이나 R형을 권한다.
- 5.5배 크기 인터포저는 2026년에 양산을 시작할 계획이다(회사 발표). 인증을 마친 해는 2025 연차보고서 안에서 두 곳이 다르게 적는다. 한 곳은 2026년에 마친다고, 다른 곳은 2025년에 마쳤다고 적는다.

**어려운 까닭.**

- 크기: 칩과 메모리를 더 많이 올리려고 인터포저를 계속 키운다. L형은 9.5배 크기를 개발하고 있다.
- 열팽창: 칩과 기판은 열을 받으면 늘어나는 정도가 다르다. R형에서는 재배선층과 접합부가 그 차이를 받아 낸다.

### 그 밖

- 7nm보다 오래된 공정: 2025년 웨이퍼 매출의 25.6% `계산`
- 마스크 제작과 테스트: 원고 표의 '웨이퍼 외 매출'에 들어간다

### 공정에서의 자리

설계([엔비디아](/blog/companies/semiconductors/nvidia/), [AMD](/blog/companies/semiconductors/amd/), [퀄컴](/blog/companies/semiconductors/qualcomm/), [브로드컴](/blog/companies/semiconductors/broadcom/)) → **웨이퍼 가공과 패키징(TSMC)** → 고객이 자기 이름으로 판매

TSMC는 자기 이름으로 반도체를 설계하지도 팔지도 않는다. 공장에 들어가는 장비는 [램리서치](/blog/companies/semiconductors/lam-research/)와 [KLA](/blog/companies/semiconductors/kla/) 같은 회사가 판다. [삼성전자](/blog/companies/semiconductors/samsung-electronics/)와 [인텔](/blog/companies/semiconductors/intel/)도 같은 자리에서 외부 주문을 받는다.

### 돈이 생기는 구조

| 길 | 값을 받는 단위 | 지금 글의 숫자 |
| --- | --- | --- |
| 웨이퍼 가공 | 가공을 마친 웨이퍼 한 장 | 2025년 3,272.553 십억 대만 달러 `계산` |
| 웨이퍼 외(마스크·후공정·기타) | 작업별 대가 | 2025년 536.501 십억 대만 달러 |

웨이퍼 매출은 출하 장수에 장당 평균값을 곱한 값이다. TSMC는 2025년 매출이 늘어난 까닭으로 평균 판매가격 상승과 웨이퍼 출하 증가를 들었다. 매출은 물건이 고객이 지정한 곳에 도착해 통제권이 넘어갈 때 잡는다.

### 지표 읽는 법

| 지표 | 뜻 | 조심할 점 |
| --- | --- | --- |
| 공정별 비중 | 웨이퍼 매출을 공정 세대로 나눈 몫 | 분모는 웨이퍼 매출이다. 전체 매출로 나누면 값이 작아진다 |
| 웨이퍼 출하량 | 12인치 환산 장수. 2025년 1,500만 장 | 8인치와 6인치 공장도 있어 12인치 기준으로 환산한다. 장당 평균값은 공정 구성에 따라 움직인다 |
| 최종 용도별 매출 | 고객 칩이 쓰이는 곳으로 나눈 매출 | 같은 공정의 웨이퍼가 여러 용도로 나뉘어 들어간다 |

### 공시에 없는 것

- 고객별·공정별 웨이퍼 값과 장수
- CoWoS만 떼어 낸 매출. 재무제표 주석은 제품을 웨이퍼와 그 밖 두 줄로만 나눈다
- 공정별 수율(양품 비율) 숫자

### 확인 문제

1. 2025년에 12인치 환산 웨이퍼 한 장은 평균 얼마였나? → 3,272.553 십억 ÷ 1,500만 장 = 약 21만 8천 대만 달러 `계산`. 2024년은 2,514.462 십억 ÷ 1,290만 장 = 약 19만 5천 대만 달러 `계산`. 한 해 사이 약 12% 올랐다 `계산`.
2. 2025년 7nm 이하 공정 매출을 전체 매출로 나누면? → (459.258 + 1,179.907 + 794.341) ÷ 3,809.054 = 63.9% `계산`. 웨이퍼 매출로 나눈 74.4%보다 낮다. 분모에 웨이퍼 외 매출이 더해졌다.
3. CoWoS-S의 한계인 레티클 3.3배에서 CoWoS-L 첫 제품의 3.5배로 가면 인터포저는 얼마나 커지나? → 3.5 ÷ 3.3 = 1.06배, 약 6% 커진다 `계산`.

### 이 절의 출처

- [TSMC · 트랜지스터 구조](https://research.tsmc.com/page/transistor-structure/59.html)
- [TSMC · 로직 공정 2nm](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_2nm)
- [TSMC · 로직 공정 7nm](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_7nm)
- [TSMC · CoWoS](https://3dfabric.tsmc.com/english/dedicatedFoundry/technology/cowos.htm)
- [TSMC 2025 연차보고서](https://investor.tsmc.com/sites/ir/annual-report/2025/2025%20TSMC%20Annual%20Report.E.pdf)
- [TSMC 2025년 연결재무제표](https://investor.tsmc.com/sites/ir/financial-report/2025/TSMC%202025Q4%20Consolidated%20Financial%20Statements_E.pdf)
- [TSMC 2026년 3분기 연결재무제표](https://investor.tsmc.com/sites/ir/financial-report/2026/TSMC%202026Q3%20Consolidated%20Financial%20Statements_E_0_0.pdf)

## 누구에게 파나

설계 회사와 시스템 업체가 설계도를 맡기고 생산 대가를 낸다. 같은 공정이라도 고객 제품은 스마트폰 칩일 수도, 서버 칩일 수도 있다.

2025년 순매출 가운데 공시상 고객 A는 19%, 고객 B는 17%를 차지했다. TSMC는 이 표에 두 고객의 이름을 넣지 않았다. [20-F](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm)

### 고객 본사 소재지별

| 십억 대만 달러 | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| 미국 | 1,408.842 | 1,992.28 | 2,834.692 |
| 중국 | 267.154 | 331.673 | 327.503 |
| 대만 | 149.777 | 270.413 | 299.446 |
| 일본 | 132.072 | 144.24 | 150.428 |
| 유럽·중동·아프리카 | 117.348 | 102.761 | 126.584 |
| 기타 | 86.542 | 52.94 | 70.402 |

## 숫자로 보기

### 연결 손익 · 연간

| 십억 대만 달러 | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| 매출 | 2,161.736 | 2,894.308 | 3,809.054 |
| 영업이익 | 921.466 | 1,322.053 | 1,936.092 |
| 영업이익률(계산) | 42.6% | 45.7% | 50.8% |
| 순이익(지배주주) | 851.74 | 1,158.38 | 1,697.604 |

### 최종 용도별 매출

| 십억 대만 달러 | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| HPC (고성능 컴퓨팅) | 934.769 | 1,476.891 | 2,192.931 |
| 스마트폰 | 814.914 | 1,005.13 | 1,110.816 |
| IoT (사물인터넷) | 161.917 | 165.516 | 191.047 |
| 차량용 | 133.654 | 139.323 | 186.667 |
| 기타 | 69.482 | 59.487 | 79.597 |
| 디지털 소비자 가전 | 47 | 47.96 | 47.996 |

### 공정(노드)별

| 십억 대만 달러 | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| 5nm | 629.3 | 861.319 | 1,179.907 |
| 3nm | 108.045 | 459.53 | 794.341 |
| 웨이퍼 외 매출 (마스크·후공정·기타) | 279.218 | 379.846 | 536.501 |
| 7nm | 357.271 | 416.79 | 459.258 |
| 28nm | 186.925 | 188.155 | 225.134 |
| 16nm | 191.306 | 202.384 | 215.722 |
| 65nm | 107.425 | 93.12 | 120.399 |
| 40/45nm | 114.667 | 108.468 | 95.583 |
| 0.15/0.18μm | 86.614 | 90.797 | 88.294 |
| 0.11/0.13μm | 47.149 | 52.443 | 48.846 |
| 90nm | 25.642 | 21.509 | 21.359 |
| 0.25μm 이상 | 17.813 | 15.869 | 19.405 |
| 20nm | 10.359 | 4.077 | 4.305 |

TSMC는 연결재무제표의 매출 주석에 공정별 웨이퍼 매출액을 직접 공시한다. 표는 그 금액을 십억 대만 달러로 표시했다. [2025년 연결재무제표 주석 21](https://investor.tsmc.com/sites/ir/financial-report/2025/TSMC%202025Q4%20Consolidated%20Financial%20Statements_E.pdf#page=56)

### 연결 손익 · 분기 3개월

| 십억 대만 달러 | 2025-06-30 | 2025-09-30 | 2025-12-31 | 2026-03-31 | 2026-06-30 | 2026-09-30 |
| --- | --- | --- | --- | --- | --- | --- |
| 매출 | 933.792 | 989.918 | 1,046.09 | 1,134.103 | 1,270.381 | 1,494.243 |
| 영업이익 | 463.423 | 500.685 | 564.903 | 658.966 | 766.603 | 876.445 |
| 영업이익률(계산) | 49.6% | 50.6% | 54.0% | 58.1% | 60.3% | 58.7% |
| 순이익(지배주주) | 398.273 | 452.302 | 505.744 | 572.48 | 706.562 | 763.064 |

### 연결 현금흐름 · 연간

| 십억 대만 달러 | 2023-12-31 | 2024-12-31 | 2025-12-31 |
| --- | --- | --- | --- |
| 영업현금흐름 | 1,241.967 | 1,826.177 | 2,274.976 |
| 설비투자(유형자산 취득) | 949.817 | 956.006 | 1,272.41 |

### 같은 기간 누계 · 연결

| 십억 대만 달러 | 2025-01-01 – 2025-09-30 | 2026-01-01 – 2026-09-30 |
| --- | --- | --- |
| 매출 | 2,762.964 | 3,898.727 |
| 영업이익 | 1,371.189 | 2,302.014 |
| 순이익(지배주주) | 1,212.139 | 2,042.106 |

## 업종 내 역할과 비교

[반도체 업종 전체 보기](/blog/companies/semiconductors/)

### 칩 위탁 생산(파운드리)
TSMC는 다른 회사가 설계한 칩을 공장에서 생산하는 데 집중한다. [삼성전자](/blog/companies/semiconductors/samsung-electronics/)와 [인텔](/blog/companies/semiconductors/intel/)도 외부 고객에게 위탁 생산을 제공한다. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm) · [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)

### 칩 생산을 맡기는 곳
- [엔비디아](/blog/companies/semiconductors/nvidia/)와 [AMD](/blog/companies/semiconductors/amd/)는 연산 칩을 설계하고, [퀄컴](/blog/companies/semiconductors/qualcomm/)은 모바일용 반도체를 설계한다. 세 회사는 TSMC를 웨이퍼 생산 업체로 공시에 적었다. AMD는 글로벌파운드리·UMC·삼성전자에도 일부 생산을 맡긴다. · [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm) · [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm) · [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)
- [브로드컴](/blog/companies/semiconductors/broadcom/)은 2025 회계연도에 외부에 맡긴 웨이퍼 생산의 약 95%를 TSMC에 맡겼다. [아날로그디바이스](/blog/companies/semiconductors/analog-devices/)는 필요한 웨이퍼의 절반 넘게를 TSMC를 포함한 외부 파운드리에서 조달한다. · [Broadcom FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm) · [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)

### 공장에 장비를 파는 곳
[램리서치](/blog/companies/semiconductors/lam-research/)는 막을 쌓거나 깎는 장비를, [KLA](/blog/companies/semiconductors/kla/)는 결함을 찾고 치수를 재는 장비를 판다. 두 회사 모두 TSMC를 공시에 고객으로 적었고, KLA 매출에서 TSMC 몫은 10%를 넘었다. · [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm) · [KLA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)

## 공시에서 볼 곳

- **20-F Item 4** · 사업과 생산 거점
- **Item 5** · 영업·재무 검토
- **연결 주석** · 제품별·지역별 부문 구분
- **6-K** · 첨부 실적 발표에서 중간 실적의 집계 기간 확인

소계에는 하위 항목이 포함될 수 있다. 사업부문별·제품별·지역별 표는 같은 매출을 나눠 본 것이다.

## 출처

- [20-F](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm) · 2026-04-16
- [Interim results](https://investor.tsmc.com/sites/ir/financial-report/2026/TSMC%202026Q3%20Consolidated%20Financial%20Statements_E_0_0.pdf) · 2026-11-10
- [회사 실적 발표·공시](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000726/a3q26e_withguidancexfinal.htm) · 2026-10-15
- [20-F](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/0001628280-26-025362-index.htm) · 2026-04-16
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617925000082/a2q25e_withguidancexfinal.htm) · 2025-07-17
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617925000116/a3q25e_withguidancexfinal.htm) · 2025-10-16
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000008/a4q25e_withguidancexfinal.htm) · 2026-01-15
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000199/a1q26e_withguidancexfinal.htm) · 2026-04-16
- [6-K](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000451/a2q26e_withguidancexfinal.htm) · 2026-07-16
- [NVIDIA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [AMD FY2025 10-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000018/amd-20251227.htm)
- [Broadcom FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016825000121/avgo-20251102.htm)
- [Qualcomm FY2026 10-K](https://www.sec.gov/Archives/edgar/data/804328/000080432826000128/qcom-20260927.htm)
- [Analog Devices FY2026 10-K](https://www.sec.gov/Archives/edgar/data/6281/000000628126000089/adi-20261031.htm)
- [Lam Research FY2026 10-K](https://www.sec.gov/Archives/edgar/data/707549/000070754926000037/lrcx-20260628.htm)
- [KLA FY2026 10-K](https://www.sec.gov/Archives/edgar/data/319201/000031920126000027/klac-20260630.htm)
- [Intel 2025 10-K](https://www.sec.gov/Archives/edgar/data/50863/000005086326000011/intc-20251227.htm)
- [SEC 연결 재무 수치(XBRL)](https://data.sec.gov/api/xbrl/companyfacts/CIK0001046179.json)

원문 대조 2026-11-26 · [1](https://investor.tsmc.com/sites/ir/financial-report/2026/TSMC%202026Q3%20Consolidated%20Financial%20Statements_E_0_0.pdf) · [2](https://www.sec.gov/Archives/edgar/data/1046179/000104617926000726/a3q26e_withguidancexfinal.htm) · [3](https://www.sec.gov/Archives/edgar/data/1046179/000162828026025362/tsm-20251231.htm)
