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

## 제품 깊이 보기

회사 공개 자료로 원리와 수치를 확인해 적었다(확인한 날 2026-11-29). `계산`이라고 적은 값은 직접 계산했다.

### 데이터센터 GPU

**한 줄.** 같은 계산을 한꺼번에 많이 처리하는 연산 칩이다. AI 모델을 학습시키고 돌리는 데 쓰인다.

**원리.** CPU는 운영체제나 프로그램의 분기 처리처럼 흐름이 수시로 바뀌는 일에 강하다. GPU는 여러 데이터에 같은 연산을 반복하는 일을 많은 연산 장치에 나눠 처리한다. AI에 쓰는 큰 행렬의 곱셈과 덧셈은 GPU 안의 텐서 코어가 가속한다.

- 학습: 데이터를 넣고, 답이 틀리면 가중치(모델 안의 숫자)를 고쳐 다시 해 본다. 엔비디아는 매개변수 4,050억 개짜리 모델의 학습에 연산이 3.8 × 10^25번쯤 들었다고 적었다.
- 추론: 학습을 마친 모델에 새 입력을 넣어 답을 얻는다. 사용자마다 응답이 빨라야 하고 동시에 많은 사용자를 받아야 한다.

**수치.**

| 항목 | H100 SXM | H200 SXM | B200 SXM | Rubin GPU |
| --- | --- | --- | --- | --- |
| GPU 한 개의 메모리(모델을 올려 두는 공간) | 80GB(HBM3) | 141GB(HBM3E) | 180GB(HBM3E) | 288GB(HBM4) |
| 메모리 대역폭(1초에 읽고 쓰는 양) | 3.35TB/s | 4.8TB/s | 최대 8TB/s | 19.2TB/s |
| GPU 8개 묶음의 메모리 | 640GB | 1.1TB | 1.44TB | 2.3TB `계산` |
| GPU끼리 잇는 속도(NVLink) | 900GB/s | 900GB/s | 1,800GB/s | 6세대(아래 표) |
| GPU 한 개의 최대 전력 | (자료에 없음) | 최대 700W | 최대 1kW | (자료에 없음) |

Rubin GPU는 2026-01-05에 발표한 Rubin 플랫폼의 GPU다. 엔비디아는 2026-10-25에 끝난 분기(2027 회계연도 3분기)에 Vera Rubin NVL72의 양산과 출하를 시작했다. 랙 하나에 Rubin GPU 72개와 Vera CPU 36개가 들어가고, 랙 전체의 HBM4는 20.7TB다. 회사는 CoreWeave, 구글 클라우드, 마이크로소프트 Azure, 오라클 클라우드, Nebius 등에서 이 랙이 돈다고 적었다.

표의 최대 대역폭을 계속 낸다고 놓으면 H200의 141GB를 읽는 데 141 ÷ 4,800 ≈ 0.029초가 걸린다 `계산`. 실제 읽기 시간은 데이터에 접근하는 방식과 다른 작업이 쓰는 대역폭에 따라 달라진다.

**어려운 까닭.**

- 전력과 열: B200은 GPU 한 개가 최대 1kW를 쓴다. GPU 72개를 넣는 GB200 NVL72 랙은 액체로 식힌다.
- 소프트웨어: 2006년에 내놓은 CUDA를 개발자 750만 명 넘게 쓴다.
- 공급: 웨이퍼, 패키징(CoWoS), 메모리가 모두 다른 회사 공장에서 나온다. 물량을 잡으려고 취소 못 하는 주문을 미리 넣는다.

### NVLink와 네트워킹

**한 줄.** GPU와 GPU, 서버와 서버 사이에서 데이터를 옮기는 연결 장치다.

**원리.** 엔비디아는 연결을 두 층으로 나눈다.

- 랙 안(스케일업): NVLink가 GPU와 GPU를 직접 잇는다. NVLink Switch 칩은 랙 안의 모든 GPU를 서로 잇는다.
- 랙 밖(스케일아웃): 인피니밴드나 이더넷이 랙과 랙을 잇는다. 스위치, 네트워크 카드, 케이블, DPU(데이터 처리 장치)가 여기에 든다.

이더넷 제품군 Spectrum-X는 표준 이더넷 위에 혼잡 제어와 경로 조정 기능을 얹었다.

**수치.**

| NVLink 세대 | 4세대 | 5세대 | 6세대 |
| --- | --- | --- | --- |
| 쓰는 플랫폼 | Hopper | 블랙웰 | 베라 루빈 |
| GPU 한 개의 대역폭 | 900GB/s | 1,800GB/s | 3,000GB/s |
| 한 묶음의 GPU 수 | 8 | 8 또는 72 | 8 또는 72 |
| 묶음 전체 대역폭 | 7.2TB/s | 130TB/s(72개) | 216TB/s(72개) |

- 묶음 전체 대역폭은 GPU 수에 GPU 한 개의 대역폭을 곱한 값이다. 72 × 1.8TB/s = 129.6TB/s `계산`.
- H200에서 NVLink는 900GB/s, 범용 규격인 PCIe Gen5는 128GB/s다. 7배 차이다 `계산`.

**어려운 까닭.**

- GB200 NVL72는 Grace CPU 36개와 블랙웰 GPU 72개를 한 랙에 넣는다. NVLink로 묶은 72개가 큰 GPU 하나처럼 움직인다.
- 엔비디아는 칩, 네트워킹, 시스템, 소프트웨어를 한꺼번에 설계한다고 적었다. 데이터센터 제품은 주로 랙 단위 시스템으로 고객에게 간다.

### CUDA

**한 줄.** 엔비디아 GPU에서 프로그램을 돌리게 하는 소프트웨어 층이다.

**원리.** CUDA 툴킷에는 컴파일러, 라이브러리, 개발 도구가 들어 있다. 개발자는 C++, Python, Fortran으로 직접 짜거나 PyTorch 같은 프레임워크를 얹어 쓴다. CUDA는 모든 엔비디아 GPU에서 돈다. 값을 따로 받는 소프트웨어는 NVIDIA AI Enterprise와 vGPU 라이선스다.

### 공정에서의 자리

설계(**엔비디아**) → 웨이퍼 생산([TSMC](/blog/companies/semiconductors/tsmc/), [삼성전자](/blog/companies/semiconductors/samsung-electronics/)) → 메모리([SK하이닉스](/blog/companies/semiconductors/sk-hynix/), [마이크론](/blog/companies/semiconductors/micron/), 삼성전자)와 패키징(CoWoS) → 조립·검사(Hon Hai, Wistron, Fabrinet) → 클라우드 사업자·서버 제조사

엔비디아는 공장 없이 설계만 한다(팹리스). 웨이퍼 생산, 조립, 검사, 패키징을 모두 외부에 맡긴다. 메모리와 기판 같은 일부 재료는 직접 사서 댄다. 같은 시장에서 [AMD](/blog/companies/semiconductors/amd/)와 [인텔](/blog/companies/semiconductors/intel/)도 가속기를 판다.

### 돈이 생기는 구조

| 길 | 값을 받는 단위 | 지금 글의 숫자 |
| --- | --- | --- |
| 데이터센터 컴퓨트 | 랙 단위 시스템, 하위 시스템, 모듈 | 162.361 십억 달러(2026-01-25) |
| 데이터센터 네트워킹 | 스위치, 네트워크 카드, 케이블, NVLink 연결 장치 | 31.376 십억 달러 |
| 게이밍·전문가용 시각화 | GPU 칩 | 16.042, 3.191 십억 달러 |
| 소프트웨어 라이선스 | NVIDIA AI Enterprise, vGPU 사용권 | 따로 공시하지 않는다 |

매출은 제품의 통제권이 고객에게 넘어갈 때 잡는다. 원가에는 웨이퍼 생산, 조립·검사·패키징, 보드, 메모리와 부품 값이 들어간다.

### 지표 읽는 법

| 지표 | 뜻 | 조심할 점 |
| --- | --- | --- |
| 데이터센터 매출 | 2027 회계연도 3분기 1,076억 달러, 전체의 약 93% | 컴퓨트와 네트워킹을 합친 값이다 |
| 네트워킹 매출 | GPU를 잇는 장비의 매출 | NVLink 연결 장치가 들어 있어 랙 단위 판매와 함께 움직인다 |
| 매출총이익률 | 2025 회계연도 75.0%, 2026 회계연도 71.1% | 회사가 든 까닭은 둘이다. 파는 물건이 Hopper HGX 시스템에서 블랙웰 데이터센터 전체 솔루션으로 바뀌었다. H20 재고와 구매 약정에서 45억 달러 비용이 났다 |
| 직접 고객 비중 | 2027 회계연도 상반기 16%, 15%, 13% | 직접 고객에는 서버 제조사와 유통사가 있다. 최종 사용자와 다를 수 있다 |

### 공시에 없는 것

- GPU 제품별 판매 수량과 값
- 랙 한 대의 값과 그 안에서 GPU, 네트워킹, 메모리가 차지하는 몫
- CUDA를 비롯한 소프트웨어의 매출

### 확인 문제

1. H200 SXM 8개를 꽂은 서버의 GPU 메모리와 GPU 최대 전력은? → 141 × 8 = 1,128GB `계산`. 700 × 8 = 5,600W, 곧 5.6kW다 `계산`.
2. 6세대 NVLink로 GPU 72개를 묶으면 전체 대역폭은? → 72 × 3TB/s = 216TB/s `계산`. 위 표의 값과 같다.
3. 2026-01-25에 끝난 해에 네트워킹은 데이터센터 매출의 몇 %였나? → 31.376 ÷ 193.737 = 16.2% `계산`. 한 해 전은 12.99 ÷ 115.186 = 11.3%였다 `계산`.

### 이 절의 출처

- [엔비디아 2026 회계연도 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [엔비디아 · HGX H100·H200·B200 구성 요소](https://docs.nvidia.com/enterprise-reference-architectures/hgx-ai-factory-h100-h200-b200/latest/components.html)
- [엔비디아 · H200 GPU](https://www.nvidia.com/en-us/data-center/h200/)
- [엔비디아 · NVLink와 NVLink Switch](https://www.nvidia.com/en-us/data-center/nvlink/)
- [엔비디아 · GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/)
- [엔비디아 · Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)
- [엔비디아 · Rubin 플랫폼 발표(2026-01-05)](https://nvidianews.nvidia.com/news/rubin-platform-ai-supercomputer)
- [엔비디아 · 2027 회계연도 3분기 실적 발표](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027)
- [엔비디아 · CUDA](https://developer.nvidia.com/cuda)
- [엔비디아 · Spectrum-X 이더넷](https://www.nvidia.com/en-us/networking/spectrumx/)
- [엔비디아 블로그 · CPU와 GPU의 차이](https://blogs.nvidia.com/blog/whats-the-difference-between-a-cpu-and-a-gpu/)
- [엔비디아 블로그 · 학습과 추론의 차이](https://blogs.nvidia.com/blog/difference-deep-learning-training-inference-ai/)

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
