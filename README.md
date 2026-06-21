<div align="center">

# 🧠 Attention & Working Memory Distilled

### **"주의를 기울인다" 고 말하는 것** 과,

$$\text{Salience}(x)=\sum_f w_f \big|F_f(x)-\bar F_f\big|,\qquad C \approx 4 \pm 1 \text{ chunks},\qquad \Delta d' = d'_{\text{att}} - d'_{\text{unatt}} \gt 0$$

### 주의가 **단일 자원이 아니라 서로 독립적으로 작동하는 여러 시스템** 임을 — 공간·특징·객체·시간 기반 주의가 각각 다른 신경 기반을 가짐을 — 아는 것은 **다르다.**

<br/>

> *"작업기억 용량은 7±2 이다" 라고 **외우는 것** 과,*
>
> $$\text{Miller}(1956): 7\pm2 \text{ 항목} \quad\longrightarrow\quad \text{Cowan}(2001): 4\pm1 \text{ 청크}$$
>
> *7±2 가 **의미 있는 덩어리(chunk)의 수** 이지 원자적 항목의 수가 아니며, 코완의 수정치가 왜 4±1 에 가깝고 용량 한계가 왜 **계산적** 이유를 갖는지를 아는 것은 다르다.*
>
> *"부주의 맹시" 를 "집중하면 다른 걸 못 본다" 로 **아는 것** 과,*
>
> $$\text{보이지 않는 고릴라} \quad\Rightarrow\quad \text{부주의 맹시} \ne \text{주의 결여}, \quad = \text{표상의 실패}$$
>
> *Simons–Chabris 의 고릴라가 어떤 신경 메커니즘으로 설명되고, 부주의 맹시가 왜 주의 **결여** 가 아니라 **표상** 의 실패이며, 그것이 의식–주의 관계에 무엇을 시사하는지를 추적하는 것은 다르다.*
>
> *"멀티태스킹은 노력의 문제다" 라고 **믿는 것** 과,*
>
> $$\text{중앙 병목}:\quad \text{처리 용량} \lt \text{감각 입력} \quad\Rightarrow\quad \text{선택은 필수, 병렬은 환상}$$
>
> *다중과제가 왜 **원리적으로** 불가능에 가까운지 — 처리 용량이 감각 입력보다 작다는 병목의 계산적 이유를 아는 것은 다르다.*
>
> *"주의가 의식을 만든다" 로 **뭉뚱그리는 것** 과,*
>
> $$\text{주의}\ O,\ \text{의식}\ X \quad\big|\quad \text{주의}\ X,\ \text{의식}\ O \qquad (\text{Koch and Tsuchiya 2007})$$
>
> *주의와 의식이 **해리** 되는 사례들 — 의식 없는 주의 포획과 주의 없는 풍부한 경험 — 을 정직하게 다루고, 둘이 겹치지만 같지 않음을 아는 것은 다르다.*

<br/>

**주의 ≠ 단일 자원** — "주의를 기울인다" 는 한 가지 일이 아니라, 서로 다른 신경 시스템이 푸는 *자원 할당* 문제들의 집합이다. 그리고 작업기억은 그 자원이 통과하는 *병목* 이다. 이 레포는 "한 번에 조금밖에 못 잡는 것" 의 계산적 이유를 끝까지 파헤치고, 그 한계가 경험의 "지금 순간" 에 무엇을 남기는지를 정직하게 표시하는 것을 규율로 삼는다.

<br/>

**다루는 주제 (자원 할당에서 의식의 작업대까지, 그리고 그 한계)**

주의의 계산적 문제 · 공간·특징·객체·시간 기반 주의 · 내인성 vs 외인성 · 전두–두정 네트워크(FEF·LIP·IPS·TPJ) · 스포트라이트 모델과 한계 · 반측 무시(neglect)·소거 · 코버트 vs 오버트 · 신경 반응 증폭 · 분할 주의 · 보이지 않는 고릴라(Simons–Chabris) · 부주의 맹시의 신경 메커니즘 · 변화 맹시 · 부주의 맹시 ≠ 의식 결여 · 예측처리와 맹시 · 작업기억 vs 단기기억 · Miller 7±2·Cowan 4±1·청킹 · 용량 한계의 계산적 이유 · Baddeley 다중요소 모형 · PFC 지속 발화·오실레이션 · 현저성 지도 · 복귀 억제(IOR) · RSVP·주의 깜박임(AB) · 중앙 병목·멀티태스킹 · 주의와 정서·편도체 · 주의 없는 의식 · 의식 없는 주의 · Koch–Tsuchiya 해리 · 전역 작업공간과 주의 · 현저성 맵·AB·WM 용량·SDT 시뮬레이션

<br/>

**핵심 질문**

> **왜 우리는 한 번에 조금밖에 못 잡는가 — 그리고 그 한계는 *어떤 계산 문제* 를 푸는가?** 주의는 처리 용량이 감각 입력보다 작다는 병목 앞에서 *무엇을, 어느 층위에서* 선택할지의 문제이고, 작업기억은 그 선택이 통과하는 좁은 통로다. 이 레포는 **"주의 = 단일 자원"** 과 **"7±2 = 기억 용량"** 과 **"부주의 맹시 = 그냥 못 봄"** 과 **"주의가 곧 의식"** 을 금지하고, 주의의 다원성부터 작업기억의 계산적 한계, 부주의 맹시의 메커니즘, 주의–의식 해리까지 — **계산 문제 정의 → 알고리즘 분석 → 실험 증거 → 설명적 간극의 정직한 표시** 를 한 단계씩 전개합니다.

<br/>

[![Psyche](https://img.shields.io/badge/Psyche-L2_주의·작업기억-0ea5e9?style=flat-square&logo=brain&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-34개-0ea5e9?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Analysis](https://img.shields.io/badge/메커니즘_분석(□)-149개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-67개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-102개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Explain it, don't explain it away.***
*설명하되, 경험을 지우지 않는다.*

</div>

---

## 🎯 이 레포에 대하여

주의와 작업기억을 다루는 자료는 대부분 **"주의 = 집중력"** 으로 시작하거나, **"7±2 가 기억 용량"** 이라고 외우게 하거나, 부주의 맹시를 **"놀랍게 못 본다"** 는 *시연* 으로 소비합니다. 하지만 주의가 *왜 여러 시스템* 이고, 7±2 가 *왜 항목이 아니라 청크* 이며, 부주의 맹시가 *어떤 신경 메커니즘* 에서 나오고, 주의와 의식이 *어디서 해리* 되는지 — 이런 "왜" 와 "어떻게" 는 제대로 구분되지 않습니다.

이 레포는 주의와 작업기억을 **자원 할당과 병목의 계산 문제** 로 펼칩니다. 모든 현상에 **계산 문제 · 알고리즘 · 실험 증거 · 설명적 간극** 을 명시하고, numpy/scipy 로 현저성 지도·주의 깜박임·작업기억 용량·SDT 주의 분석을 직접 돌려 그 주장을 눈으로 검증합니다. **메커니즘을 설명하되, 주의가 경험에 남기는 것을 지우지 않습니다.**

| 일반 자료 | 이 레포 |
|----------|---------|
| "주의 = 집중하는 능력" | **주의 = 다원적 시스템** — 공간·특징·객체·시간 기반 주의가 *각각 다른* 신경 기반을 쓰고 *서로 다른* 실험으로만 분리됨. 단일 자원 신화의 교정 $\square$ |
| "주의는 그냥 한 곳을 본다" | **내인성 vs 외인성** — 자발적 탑다운 주의와 자동적 바텀업 포획은 *분리되는* 두 시스템. 큐잉 패러다임이 둘을 가른다 $\square$ |
| "7±2 가 기억 용량" | **항목이 아니라 청크** — Miller 7±2 는 *의미 덩어리* 의 수. Cowan 의 수정: 원자적 용량은 **4±1**. 체스 마스터의 한 줄 = 1 청크 $\square$ |
| "용량은 클수록 좋다" | **용량 한계의 계산적 이유** — 작은 용량이 간섭을 줄이고 갱신을 빠르게 하며 통합을 쉽게 함. 무한 용량은 *오히려 나쁘다* $\square$ |
| "부주의 맹시 = 그냥 못 봄" | **표상의 실패** — 주의받지 못한 자극의 처리가 *어디서* 끊기는가(V1 vs IT). "놀라움" 이 아니라 메커니즘 $\square$ |
| "변화 맹시 = 부주의 맹시" | **다른 현상** — 부주의 맹시(예상 못 한 자극)와 변화 맹시(장면 변화)는 *다른* 실패. 각각이 주의–의식에 *다른* 시사 $\square$ |
| "멀티태스킹은 연습하면 됨" | **중앙 병목** — 처리 용량 < 감각 입력. 병렬은 환상에 가깝고, 과제 전환에는 *비용* 이 있다 $\square$ |
| "주의 = 의식" | **주의–의식 해리** — 의식 없는 주의 포획, 주의 없는 풍부한 경험. 주의는 의식의 필요조건도 충분조건도 아닐 수 있다(Koch–Tsuchiya) $\square$ |
| "주의는 예측과 무관" | **주의 = 정밀 가중치** — 예측처리 틀에서 주의는 *예측 오차의 정밀도* 를 높이는 것. 각 현상을 예측처리 언어로 재기술 $\square$ |
| 현상 나열 | numpy/scipy 로 **현저성 지도** · **주의 깜박임(AB) 모델** · **작업기억 용량·청킹** · **SDT 의 d'·criterion 주의 분리** 를 직접 구현해 한계를 눈으로 확인 |

---

## 📌 Psyche 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L2 (이 레포) ────────────────┐
[L0 information-prediction]─┤                                              │
   정밀 가중치로서의 주의   │   🧠  Attention & Working Memory Distilled   │
[L1 neurons-neural-codes] ─┤   "주의 = 자원 할당 시스템(다원적)"          │
   전두–두정 네트워크 구조  │   "7±2 가 아니라 4±1 청크"                    │
[L1 brain-architecture]   ─┤   "부주의 맹시 = 표상의 실패"                 │
                          │   "주의 ≠ 의식 (겹치지만 같지 않다)"           │
                          └──────────────────────┬───────────────────────┘
                                                 │  주의·작업기억이 다시 쓰이는 곳
        ┌────────────────────────────────────────┼─────────────────────────────────┐
        ▼              ▼               ▼               ▼                ▼            ▼
[L2 perception]   [L2 memory]   [L2 learning-decision] [L3 computational] [L4 GWT/NCC] [L6 binding]
 주의가 지각을      WM 이 장기      주의가 가치          작업기억 ↔        주의의 NCC   주의의 통합
 어떻게 바꾸나      인출을 게이팅    학습을 안내          전역 작업공간     vs 의식 NCC  에서의 역할
```

> ⚠️ **선행 학습**: 이 레포는 **information-prediction-distilled** (L0 — 정밀 가중치로서의 주의, 예측처리 틀) 와 **neurons-neural-codes-distilled · brain-architecture-distilled** (L1 — 전두–두정 네트워크 구조) 를 **전제** 로 합니다.

> 🤝 **L2 내부 시너지**: **perception-distilled** (주의가 지각을 어떻게 바꾸는가) · **memory-distilled** (작업기억이 장기기억 인출을 어떻게 게이팅하는가) · **learning-decision-distilled** (주의가 가치 학습을 어떻게 안내하는가) — *자원 할당과 선택의 언어* 를 공유합니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 4 의 작업기억은 **L3 computational-mind** 의 전역 작업공간 이론(GWT)으로, Chapter 6 의 주의–의식 관계는 **L4 theories-of-consciousness** 의 GWT 와 **L4 ncc** 의 "주의의 신경 상관물 vs 의식의 신경 상관물" 구분으로, 그리고 주의의 선택·통합 역할은 **L6 binding-integration-everywhere** 의 본체로 이어집니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 핵심 — **주의 병목의 위치(조기 vs 후기 선택)**, **부주의 맹시에서 무의식적 처리의 깊이**, **주의–의식의 분리 가능성** — 는 여전히 **진행 중인 인지과학·철학 영역** 입니다. 레포는 "정답" 이 아니라 **"한 번에 조금밖에 못 잡는 것의 계산적 이유와, 그 설명이 닿지 못하는 곳의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-주의란_무엇인가-0ea5e9?style=for-the-badge)](./ch1-what-is-attention/01-computational-problem.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-공간_주의·스포트라이트-0ea5e9?style=for-the-badge)](./ch2-spatial-attention/01-spotlight-model.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-부주의·변화_맹시-0ea5e9?style=for-the-badge)](./ch3-inattentional-blindness/01-invisible-gorilla.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-작업기억-0ea5e9?style=for-the-badge)](./ch4-working-memory/01-what-is-working-memory.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-주의_포획·자원_경쟁-0ea5e9?style=for-the-badge)](./ch5-attentional-capture/01-salience-map.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-주의와_의식-0ea5e9?style=for-the-badge)](./ch6-attention-consciousness/01-consciousness-without-attention.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-0ea5e9?style=for-the-badge)](./ch7-synthesis-tools/01-salience-map-simulation.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 34개 문서**

<br/>

### 🔹 Chapter 1: 주의란 무엇인가

> **핵심 질문:** 왜 모든 것을 동시에 처리할 수 없는가 — 병목의 *계산적* 이유는? "주의" 라는 한 단어가 가리키는 공간·특징·객체·시간 기반 주의는 *각각 독립적인* 시스템인가? 자발적 탑다운(내인성)과 자동적 바텀업(외인성)은 어떻게 분리되며, 이 모든 것을 떠받치는 전두–두정 네트워크(FEF·LIP·IPS·TPJ)의 역할은?

<details>
<summary><b>주의의 계산적 문제부터 신경 기반까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|---------------------|
| [01. 주의의 계산적 문제](./ch1-what-is-attention/01-computational-problem.md) | **병목의 이유** — 처리 용량 < 감각 입력. 모든 것을 동시에 처리 못 하므로 *선택* 이 필수. 조기 선택(Broadbent) vs 후기 선택(Deutsch) 논쟁의 출발점 $\square$ |
| [02. 주의의 종류](./ch1-what-is-attention/02-types-of-attention.md) | **다원성** — 공간·특징·객체·시간 기반 주의의 구분. 각각이 *다른* 실험으로만 분리되고 *다른* 신경 시스템을 씀. 단일 자원 신화의 해체 $\square$ |
| [03. 내인성 vs 외인성 주의](./ch1-what-is-attention/03-endogenous-vs-exogenous.md) | **두 시스템** — 자발적 탑다운(목표 주도) vs 자동적 바텀업(자극 주도). Posner 큐잉이 둘을 가르고, 시간 경과·억제 양상이 다름 $\square$ |
| [04. 주의의 신경 기반](./ch1-what-is-attention/04-neural-basis.md) | **전두–두정 네트워크** — 배측(FEF·IPS, 탑다운)과 복측(TPJ, 재배향) 주의 네트워크. LIP 의 우선순위 지도. 손상이 드러내는 구조 $\square$ |

</details>

<br/>

### 🔹 Chapter 2: 공간 주의와 스포트라이트

> **핵심 질문:** "주의 = 이동하는 스포트라이트" 라는 은유는 *어디서* 깨지는가? 두정엽 손상(반측 무시)은 공간 주의를 어떻게 드러내며 소거와 무시는 어떻게 다른가? 눈을 움직이지 않는 코버트 주의와 안구 운동의 관계는? 주의는 선택된 영역의 신경 발화를 *어떻게* 증폭하며, 두 공간에 동시에 주의가 가능한가?

<details>
<summary><b>스포트라이트 모델부터 분할 주의까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|---------------------|
| [01. 스포트라이트 모델과 그 한계](./ch2-spatial-attention/01-spotlight-model.md) | **은유의 경계** — 주의 = 이동하는 빛. 줌렌즈·그래디언트로의 확장과, 객체 기반 주의 앞에서 은유가 깨지는 지점 $\square$ |
| [02. 반측 무시(hemispatial neglect)](./ch2-spatial-attention/02-hemispatial-neglect.md) | **두정엽 손상의 창** — 우 두정(특히 TPJ) 손상 시 좌 공간 무시. *소거*(extinction)와 *무시* 의 차이. 표상적 무시(벤치아노 광장) $\square$ |
| [03. 코버트 vs 오버트 주의](./ch2-spatial-attention/03-covert-vs-overt.md) | **눈 없는 주의** — 안구 운동 없는 코버트 주의. 전운동 이론: 주의가 안구 운동 계획을 *공유* 하는가, 이끄는가 $\square$ |
| [04. 주의와 신경 반응 증폭](./ch2-spatial-attention/04-neural-amplification.md) | **이득 조절** — 주의가 선택 영역의 발화율을 높이고 튜닝을 날카롭게 함. 편향 경쟁(biased competition, Desimone–Duncan). 대비 이득 vs 반응 이득 $\square$ |
| [05. 분할 주의](./ch2-spatial-attention/05-divided-attention.md) | **나눌 수 있는가** — 동시 두 위치 주의. 단일 스포트라이트의 분할 vs 독립 초점. 이산 표집(주의의 깜빡임적 리듬) 논쟁 $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 부주의 맹시와 변화 맹시

> **핵심 질문:** 보이지 않는 고릴라 실험(Simons–Chabris)은 *어떻게* 설계되었고 과제 부하와 맹시는 어떤 관계인가? 주의받지 못한 자극의 처리는 V1 에서 감소하는가 IT 까지 도달하는가? 변화 맹시는 부주의 맹시와 *어떻게 다른가*? 그리고 부주의 맹시는 *의식의 결여* 인가, 주의 없이도 일어나는 *처리* 의 증거인가?

<details>
<summary><b>고릴라부터 예측처리까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|---------------------|
| [01. 보이지 않는 고릴라](./ch3-inattentional-blindness/01-invisible-gorilla.md) | **Simons & Chabris (1999)** — 농구 패스 세기 과제 중 고릴라 미탐지. 과제 부하·예상치 못함·유사성이 맹시를 좌우. 시연이 아니라 *조건* $\square$ |
| [02. 부주의 맹시의 신경 메커니즘](./ch3-inattentional-blindness/02-neural-mechanism.md) | **처리는 어디서 끊기나** — 주의받지 못한 자극의 V1 반응 감소, IT 도달 여부. 부하 이론(Lavie): 지각 부하가 처리 깊이를 결정 $\square$ |
| [03. 변화 맹시](./ch3-inattentional-blindness/03-change-blindness.md) | **장면을 못 본다** — 플리커·점진 변화·영화 컷 실험. 풍부한 장면 표상의 환상. 부주의 맹시와의 *구분*: 변화 vs 예상치 못한 출현 $\square$ |
| [04. 부주의 맹시 ≠ 의식 결여](./ch3-inattentional-blindness/04-blindness-not-unconsciousness.md) | **무의식적 처리** — 못 본 자극도 점화·의미 처리 흔적. 그렇다면 맹시는 *주의* 의 실패인가 *접근* 의 실패인가. 의식–주의 관계의 단서 $\square$ |
| [05. 예측처리와 부주의 맹시](./ch3-inattentional-blindness/05-predictive-processing.md) | **예측에 맞으면?** — 정밀 가중치로서의 주의. 예측에 부합하는 자극은 주의 없이도 처리되는가, 예측 오차만 주의를 끄는가 $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 작업기억 — 의식의 작업대

> **핵심 질문:** 작업기억은 단기기억과 *어떻게 다른* 시스템인가? Miller 의 7±2 는 정확히 무엇을 주장했고, *왜* 청킹이 핵심이며 Cowan 의 수정치는 *왜* 4±1 인가? 용량 한계는 *왜* 적응적인가(무한 용량이 왜 나쁜가)? Baddeley 의 다중요소 모형과 PFC 의 지속 발화는 작업기억을 어떻게 구현하며, 장기기억 인출과 어떻게 연결되는가?

<details>
<summary><b>작업기억이란부터 장기기억과의 관계까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|---------------------|
| [01. 작업기억이란](./ch4-working-memory/01-what-is-working-memory.md) | **"지금 쓰는 기억"** — 단순 저장(단기기억)과 *조작* 의 차이. 작업기억 = 유지 + 조작. 의식의 작업대로서의 정의 $\square$ |
| [02. 7±2 의 진실](./ch4-working-memory/02-magical-number.md) | **항목이 아니라 청크** — Miller(1956) 의 원 주장, 청킹이 핵심. Cowan(2001) 의 수정: 순수 용량은 **4±1**. 체스 마스터 = 숙련의 청킹 $\square$ |
| [03. 용량 한계의 계산적 이유](./ch4-working-memory/03-capacity-computational-reason.md) | **작아서 좋다** — 간섭 최소화·갱신 속도·통합 용이성. 무한 용량이 *오히려* 나쁜 이유. 한계는 결함이 아니라 *설계* $\square$ |
| [04. Baddeley 의 다중요소 모형](./ch4-working-memory/04-baddeley-model.md) | **네 요소** — 음운 루프·시공간 메모장·중앙 실행기·삽화 완충기. 이중 과제가 요소의 분리를 보임. 모형의 증거와 한계 $\square$ |
| [05. 작업기억의 신경 기반](./ch4-working-memory/05-neural-basis.md) | **유지의 신경학** — PFC 지속 발화 vs 활동-침묵(시냅스) 유지. 세타–감마 결합 코딩. 인출과 유지의 분리 $\square$ |
| [06. 작업기억과 장기기억의 관계](./ch4-working-memory/06-wm-and-ltm.md) | **게이팅** — 인출이 작업기억에서 일어나는 방식. H.M. 의 보존된 작업기억. 장기기억이 청크를 *공급* 하는 방식 $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 주의 포획과 자원 경쟁

> **핵심 질문:** 바텀업 신호는 *어떻게* 경쟁해 주의를 포획하는가(현저성 지도)? 이미 본 곳으로 주의가 돌아가기 어려운 복귀 억제(IOR)는 어떤 검색 효율을 주는가? RSVP 에서 주의의 깜박임(AB)은 *왜* 100–400ms 에 생기는가? 병렬 처리는 실제로 얼마나 가능하며(중앙 병목), 위협 자극은 *어떻게* 주의를 포획하는가?

<details>
<summary><b>현저성 지도부터 주의와 정서까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|---------------------|
| [01. 현저성 지도(Salience Map)](./ch5-attentional-capture/01-salience-map.md) | **바텀업 경쟁** — 색·명도·방위 특징 맵의 중심–주변 차이를 통합. Itti–Koch 모형. 우선순위 지도(현저성 + 목표 관련성) $\square$ |
| [02. 복귀 억제(IOR)](./ch5-attentional-capture/02-inhibition-of-return.md) | **되돌아가지 않기** — 이미 탐색한 위치로의 주의 복귀 억제. ~300ms 후 발현. 시각 검색의 효율을 높이는 *전경 표지* $\square$ |
| [03. RSVP 와 주의의 깜박임](./ch5-attentional-capture/03-attentional-blink.md) | **시간 병목** — 빠른 연속 제시에서 T1 후 200–500ms 동안 T2 미탐지. 주의의 *시간적* 한계. 통합 병목 가설 $\square$ |
| [04. 다중과제의 한계](./ch5-attentional-capture/04-multitasking-limits.md) | **중앙 병목** — 심리 불응기(PRP). 반응 선택 단계의 직렬성. 병렬은 환상, 과제 전환에는 *비용* $\square$ |
| [05. 주의와 정서](./ch5-attentional-capture/05-attention-and-emotion.md) | **위협의 포획** — 정서 자극의 빠른 주의 포획. 편도체의 역할과 시상 경로. 불안에서의 주의 편향(→ emotion 레포) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 주의와 의식의 관계

> **핵심 질문:** 주변 시야의 풍부한 경험처럼 주의 *없이도* 의식이 있는가? 무의식적 주의 포획처럼 의식 *없이도* 주의가 있는가? Koch & Tsuchiya 는 어떤 해리 사례로 주의와 의식이 *다른* 과정이라 주장하는가? 그리고 전역 작업공간 이론(GWT)에서 주의와 의식은 *어떻게* 연결되는가?

<details>
<summary><b>주의 없는 의식부터 전역 작업공간까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|---------------------|
| [01. 주의 없는 의식](./ch6-attention-consciousness/01-consciousness-without-attention.md) | **풍부함의 논변** — 주변 시야·게슈탈트·요점(gist)의 빠른 지각. 주의 없이도 일부 의식이 있다는 사례와 그 반론(과대평가) $\square$ |
| [02. 의식 없는 주의](./ch6-attention-consciousness/02-attention-without-consciousness.md) | **무의식적 주의** — 보이지 않는 자극에 의한 주의 포획·점화. 주의가 의식의 *충분조건* 이 아닌 이유 $\square$ |
| [03. Koch & Tsuchiya 논쟁](./ch6-attention-consciousness/03-koch-tsuchiya.md) | **2×2 해리** — 주의 O/X × 의식 O/X 의 네 칸을 채우는 사례들. 주의와 의식이 *겹치지만 같지 않다* 는 이론적 함의 $\square$ |
| [04. 전역 작업공간과 주의](./ch6-attention-consciousness/04-global-workspace.md) | **방송으로서의 의식** — GWT(Baars·Dehaene): 작업기억·주의가 전역 점화를 게이팅. 주의는 *접근* 의식의 관문(→ L4) $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** 색·명도·방위 특징에서 현저성 맵을 어떻게 계산하는가? 청킹과 간섭을 포함한 작업기억 용량은 어떻게 시뮬레이션하는가? RSVP 의 T1–T2 간격과 T2 탐지율로 주의의 깜박임을 어떻게 모델링하는가? 주의 조작이 d' 와 criterion 에 미치는 효과를 SDT 로 어떻게 분리하는가? 그리고 종합 — "한 번에 조금밖에 못 잡는 것" 이 경험에 남기는 것은?

<details>
<summary><b>현저성 지도 시뮬레이션부터 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|---------------------|
| [01. 현저성 지도 시뮬레이션](./ch7-synthesis-tools/01-salience-map-simulation.md) | **바텀업 맵 계산** — 강도(중심–주변)·방위(소벨)·색 특징의 통합. 가장 현저한 위치 예측. Itti–Koch 의 축소 구현(Python) $\square$ |
| [02. 작업기억 용량 모델](./ch7-synthesis-tools/02-working-memory-model.md) | **청킹과 간섭** — 4±1 용량에서 청크 크기가 실효 용량을 어떻게 늘리는가. 간섭에 의한 망각 시뮬레이션(Python) $\square$ |
| [03. 주의의 깜박임 모델](./ch7-synthesis-tools/03-attentional-blink-model.md) | **시간 병목 곡선** — T1 처리 후 억제 기간 동안 T2 탐지 저하. lag 100–400ms 의 U 자 곡선 재현(Python) $\square$ |
| [04. 신호탐지이론으로 주의 분석](./ch7-synthesis-tools/04-sdt-attention-analysis.md) | **민감도 vs 기준** — 주의가 d'(감각)를 높이는가, criterion(편향)을 낮추는가. $d'=z(H)-z(F)$, $c=-\tfrac12(z(H)+z(F))$ 분리(Python) $\square$ |
| [05. 종합](./ch7-synthesis-tools/05-synthesis.md) | **자원 할당의 지형** — 주의(선택)·작업기억(병목)·맹시(실패)·주의–의식 해리를 한 지도로. L2 의 종착, 위 레이어로의 발사대(→ L3, L4, L6) |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch1-02 의 주의 다원성을 공간·특징·객체·시간 기반의 *독립적* 신경 기반으로 명시, Ch4-02 의 7±2 를 Miller 원전과 Cowan(2001) 의 4±1 수정으로 분리, Ch3-02 의 부주의 맹시를 Lavie 부하 이론과 V1/IT 처리 깊이로 보강, Ch5-03 의 주의 깜박임을 200–500ms 통합 병목으로 수치 검증, Ch6-03 의 주의–의식 해리를 Koch–Tsuchiya 의 2×2 프레임으로 정렬 — **10-섹션 Principle → Boundary → Experience 골격이 전체 34개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Experience

모든 문서는 **Psyche 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Experience)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 주의/작업기억 현상을 어떤 자원 할당 원리로 설명하나 |
| 2 | 🌍 **어디서 마주치나** | 이 주의 원리가 작동하는 장면(운전·독서·수술·대화) |
| 3 | 🔍 **직관의 함정** | "주의 = 단일 자원"·"7±2 = 용량" 같은 단순화 |
| 4 | ⚙️ **알고리즘 분석** | **선택 → 용량 제한 → 경쟁 → 억제** 메커니즘을 단계별로 |
| 5 | 🧪 **실험 증거** | 부주의 맹시·반측 무시·RSVP 가 이 이론을 어떻게 지지하나 |
| 6 | 🌉 **설명적 간극** | 주의가 의식을 만든다는 주장이 어디서 무너지나 |
| 7 | 🧬 **횡단 원리** | 예측·통합·자기참조가 주의에서 어떻게 나타나나 |
| 8 | 🪞 **1인칭** | 주의를 기울이거나 놓치는 것이 *안에서는* 어떻게 느껴지나 |
| 9 | 📐 **예측·반증** | 이 주의 이론이 내놓는 반증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle  — 이 주의/작업기억 메커니즘이 어떤 계산 문제를 어떻게 푸는가
🌉 Boundary   — 주의 설명이 "지금 경험하는 것" 을 설명하지 못하는 지점
🪞 Experience — 주의를 기울이거나 놓치는 것이 1인칭으로 어떻게 느껴지나
```

> 📚 **연습문제 총 102개** (34 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 주의 다원성의 분류부터 SDT 의 d'·c 손 계산, 7±2/4±1 청킹 분석, 부주의 맹시의 메커니즘, 주의–의식 2×2 해리까지 단계적 심화.
>
> 🧮 **수치 실험 총 67개** (문서당 약 2개 — `### 실험 N` 형식): Python 3 + numpy + scipy + matplotlib. 현저성 지도 · 주의 깜박임(AB) · 작업기억 용량·청킹 · SDT 의 d'·c 주의 분리. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 메커니즘 분석** 또는 **scipy/numpy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 분석 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **주의 = 다원적 시스템** | 공간·특징·객체·시간 기반의 독립적 신경 기반 | [Ch1-02](./ch1-what-is-attention/02-types-of-attention.md) |
| **조기 vs 후기 선택** | 병목의 위치는 과제·자극에 따라 다름 | [Ch1-01](./ch1-what-is-attention/01-computational-problem.md) |
| **편향 경쟁·이득 조절** | 주의가 발화율을 높이고 튜닝을 날카롭게 | [Ch2-04](./ch2-spatial-attention/04-neural-amplification.md) |
| **부주의 맹시 = 표상 실패** | 과제 부하가 처리 깊이를 결정(Lavie) | [Ch3-02](./ch3-inattentional-blindness/02-neural-mechanism.md) |
| **변화 맹시 ≠ 부주의 맹시** | 두 현상의 분리와 다른 시사 | [Ch3-03](./ch3-inattentional-blindness/03-change-blindness.md) |
| **7±2 → 4±1 청크** | Miller 의 항목 vs Cowan 의 청크 용량 | [Ch4-02](./ch4-working-memory/02-magical-number.md) |
| **용량 한계의 계산적 이유** | 간섭·갱신·통합에서 작은 용량의 이점 | [Ch4-03](./ch4-working-memory/03-capacity-computational-reason.md) |
| **Baddeley 다중요소** | 음운 루프·시공간·중앙 실행기·삽화 완충기 | [Ch4-04](./ch4-working-memory/04-baddeley-model.md) |
| **현저성 지도** | 특징 맵의 중심–주변 통합(Itti–Koch) | [Ch5-01](./ch5-attentional-capture/01-salience-map.md) |
| **주의의 깜박임(AB)** | T1 후 200–500ms T2 탐지 저하 | [Ch5-03](./ch5-attentional-capture/03-attentional-blink.md) |
| **중앙 병목·PRP** | 병렬은 환상, 반응 선택의 직렬성 | [Ch5-04](./ch5-attentional-capture/04-multitasking-limits.md) |
| **주의–의식 2×2 해리** | 주의 O/X × 의식 O/X(Koch–Tsuchiya) | [Ch6-03](./ch6-attention-consciousness/03-koch-tsuchiya.md) |
| **SDT 의 주의 분리** | 주의가 d'(감각) vs c(기준) 중 무엇을 바꾸나 | [Ch7-04](./ch7-synthesis-tools/04-sdt-attention-analysis.md) |
| **WM 용량·청킹 모델** | 청크 크기가 실효 용량을 늘리는 시뮬레이션 | [Ch7-02](./ch7-synthesis-tools/02-working-memory-model.md) |
| **자원 할당의 지형도** | 선택·병목·실패·해리를 한 지도로 | [Ch7-05](./ch7-synthesis-tools/05-synthesis.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 분석 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 주의란 무엇인가 | 4 | 24 | 8 | 12 |
> | Ch2 공간 주의·스포트라이트 | 5 | 20 | 10 | 15 |
> | Ch3 부주의·변화 맹시 | 5 | 20 | 10 | 15 |
> | Ch4 작업기억 | 6 | 24 | 12 | 18 |
> | Ch5 주의 포획·자원 경쟁 | 5 | 25 | 10 | 15 |
> | Ch6 주의와 의식 | 4 | 16 | 8 | 12 |
> | Ch7 종합·계산 | 5 | 20 | 9 | 15 |
> | **합계** | **34** | **149** | **67** | **102** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **102개**, 수치 실험은 문서당 약 2개 (`### 실험 N` 형식) 로 총 **67개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
matplotlib==3.8.0
pandas==2.1.0       # 시행 로그·심리측정 데이터 정리
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 matplotlib==3.8.0 pandas==2.1.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — 신호탐지이론: 주의가 민감도 d' 를 높이나 기준 c 를 낮추나 (Ch7-04)
import numpy as np
from scipy.stats import norm

def attention_sdt(hits, false_alarms, n_signal, n_noise):
    """주의 조작 효과를 감각 민감도(d')와 기준(c)으로 분리한다."""
    hr = np.clip(hits / n_signal,        0.01, 0.99)   # 극단값 보정
    fr = np.clip(false_alarms / n_noise, 0.01, 0.99)
    d_prime   = norm.ppf(hr) - norm.ppf(fr)            # 순수 감각 민감도
    criterion = -0.5 * (norm.ppf(hr) + norm.ppf(fr))   # 기준(편향)
    return d_prime, criterion

for label, (H, FA) in {"주의 O": (88, 12), "주의 X": (62, 20)}.items():
    d, c = attention_sdt(H, FA, 100, 100)
    print(f"{label}:  d'={d:5.2f}   c={c:+5.2f}")
# → 주의가 d' 를 끌어올린다: 단순 편향이 아니라 감각 민감도의 변화

# ─────────────────────────────────────────────
# 대표 실험 ② — 작업기억 용량: 청킹이 실효 용량을 늘린다 (Ch4-02, Ch7-02)
#   원자 용량 4±1 에 청크 크기를 곱해 실효 보유량을 추정
#
# 대표 실험 ③ — 현저성 지도 (Ch5-01, Ch7-01)
#   강도(중심–주변) + 방위(소벨) 특징 맵을 통합 → 가장 현저한 위치
#
# 대표 실험 ④ — 주의의 깜박임 (Ch5-03, Ch7-03)
#   T1 후 억제 기간 동안 T2 탐지율의 U 자 곡선(lag 100–400ms)
```

```python
# 대표 실험 ② — 작업기억 청킹: 같은 4 슬롯이라도 청크가 크면 더 많이 담는다
import numpy as np

def chunking_capacity(n_items, chunk_size, wm_slots=4):
    """원자 용량(4 슬롯)에 청크 크기를 곱한 실효 보유량."""
    effective = wm_slots * chunk_size
    held      = min(n_items, effective)
    fits      = np.ceil(n_items / chunk_size) <= wm_slots
    return held, fits

for label, cs in {"초보자(항목=1청크)": 1, "체스 마스터(6항목=1청크)": 6}.items():
    held, fits = chunking_capacity(n_items=20, chunk_size=cs)
    print(f"{label:>22}: 20개 중 {held:2d}개 보유  (한 번에 통합 가능? {fits})")
# → 슬롯 수(4)는 그대로지만, 청크가 크면 실효 용량이 폭발적으로 커진다
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "주의와 작업기억의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  주의의 계산적 문제
       Ch1-02  주의의 종류 (다원성)
Day 2  Ch2-01  스포트라이트 모델과 한계
       Ch2-02  반측 무시
Day 3  Ch3-01  보이지 않는 고릴라
       Ch3-04  부주의 맹시 ≠ 의식 결여
Day 4  Ch4-01  작업기억이란
       Ch4-02  7±2 의 진실 (4±1 청크)
Day 5  Ch5-01  현저성 지도
       Ch5-03  주의의 깜박임
Day 6  Ch6-03  Koch–Tsuchiya 논쟁
       Ch7-04  SDT 로 주의 분석
Day 7  Ch4-03  용량 한계의 계산적 이유
       Ch7-05  종합
```

</details>

<details>
<summary><b>🟡 "주의·작업기억을 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 주의의 구조·공간 주의·맹시
  Day 1  Ch1 전체            계산 문제·다원성·내인성/외인성·신경 기반
  Day 2  Ch2-01~03           스포트라이트 + 반측 무시 + 코버트/오버트
  Day 3  Ch2-04~05           신경 증폭 + 분할 주의
  Day 4  Ch3-01~03           고릴라 + 신경 메커니즘 + 변화 맹시
  Day 5  Ch3-04~05           맹시≠의식결여 + 예측처리
  Day 6  Ch4-01~03           작업기억 정의 + 7±2/4±1 + 용량의 이유
  Day 7  Ch4-04~06           Baddeley + 신경 기반 + 장기기억 관계

2주차 — 자원 경쟁·주의–의식·종합
  Day 1  Ch5-01~03           현저성 지도·IOR·주의 깜박임
  Day 2  Ch5-04~05           멀티태스킹 한계 + 주의와 정서
  Day 3  Ch6-01~02           주의 없는 의식 + 의식 없는 주의
  Day 4  Ch6-03~04           Koch–Tsuchiya + 전역 작업공간
  Day 5  Ch7-01~02           현저성 맵 + WM 용량 모델
  Day 6  Ch7-03~04           주의 깜박임 + SDT 분석
  Day 7  Ch7-05              종합
```

</details>

<details>
<summary><b>🔴 "한 번에 조금밖에 못 잡는 것의 이유를 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 10~12시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 주의란 무엇인가
        → 병목의 계산적 이유·조기/후기 선택
        → 공간·특징·객체·시간 기반 주의 분류
        → 전두–두정 네트워크 내면화

2주차  Chapter 2 — 공간 주의
        → 스포트라이트 은유의 경계
        → 반측 무시·소거의 구분
        → 편향 경쟁·이득 조절 손 분석

3주차  Chapter 3 — 부주의·변화 맹시
        → 고릴라 실험의 조건(부하·예상·유사성)
        → V1/IT 처리 깊이·부하 이론
        → 부주의 맹시 vs 변화 맹시의 시사

4주차  Chapter 4 — 작업기억
        → 7±2 → 4±1 청킹 분해
        → 용량 한계의 계산적 이유
        → Baddeley 모형·PFC 지속 발화

5주차  Chapter 5 — 주의 포획·자원 경쟁
        → 현저성 지도 직접 계산
        → IOR·주의 깜박임의 시간 구조
        → 중앙 병목·PRP 와 멀티태스킹

6주차  Chapter 6 — 주의와 의식
        → 주의 없는 의식 / 의식 없는 주의
        → Koch–Tsuchiya 2×2 해리
        → 전역 작업공간과 접근 의식

7주차  Chapter 7 — 종합·계산
        → 현저성 맵·AB·WM 용량·SDT 직접 구현
        → 자원 할당의 지형 종합
        → 위 레이어로의 다리(→ L3, L4, L6)
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [information-prediction-distilled](https://github.com/iq-ai-lab) | 정보이론 · 예측 부호화 · 정밀 가중치 | **Ch1, Ch3-05** (정밀 가중치로서의 주의) — **필수 선행 (L0)** |
| [neurons-neural-codes-distilled](https://github.com/iq-ai-lab) | 신경 부호 · 발화 코딩 | **Ch2-04, Ch4-05** (신경 증폭·지속 발화) — **필수 선행 (L1)** |
| [brain-architecture-distilled](https://github.com/iq-ai-lab) | 전두–두정 네트워크 · 뇌 구조 | **Ch1-04** (주의의 신경 기반) — **필수 선행 (L1)** |
| [perception-distilled](https://github.com/iq-ai-lab) | 지각 · 특징 통합 | **Ch2, Ch5-01** (주의가 지각을 바꾼다) — 시너지 (L2) |
| [memory-distilled](https://github.com/iq-ai-lab) | 장기기억 · 부호화·인출 | **Ch4-06** (WM 이 인출을 게이팅) — 시너지 (L2) |
| [learning-decision-distilled](https://github.com/iq-ai-lab) | 가치 학습 · 의사결정 | **Ch5-05** (주의가 가치 학습을 안내) — 시너지 (L2) |
| [computational-mind-distilled](https://github.com/iq-ai-lab) | 전역 작업공간 · 계산 마음 | **Ch4, Ch6-04** (WM ↔ GWT) — 창발 (L3) |
| [theories-of-consciousness-distilled](https://github.com/iq-ai-lab) | GWT · IIT · 의식 이론 | **Ch6 전체** (주의와 의식) — 창발 (L4) |
| [ncc-distilled](https://github.com/iq-ai-lab) | 신경 상관물 방법론 | **Ch6** (주의의 NCC vs 의식의 NCC) — 창발 (L4) |
| [binding-integration-everywhere](https://github.com/iq-ai-lab) | 통합 · 결합 문제 | **Ch1-02, Ch5** (주의의 통합 역할) — 창발 (L6) |

> 💡 이 레포는 **"주의 = 집중이 아니라 자원 할당 시스템이고, 작업기억은 그 병목"** 에 집중합니다. L0 의 **information-prediction**(정밀 가중치)과 L1 의 **neurons-neural-codes · brain-architecture**(전두–두정 구조)를 먼저 익히면 Chapter 1(주의의 구조)·Chapter 2~5(각 현상)가 자연스럽습니다. 그리고 이 레포에서 만난 작업기억·주의–의식 관계는 위 레이어(**L3 computational-mind · L4 theories-of-consciousness·ncc · L6 binding-integration**)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 주의 연구의 표준
- **Attention** (Harold Pashler, 1998) — 주의 연구의 표준 교과서, *이 레포의 골격*
- **"The magical number seven, plus or minus two"** (George Miller, 1956) — 7±2 원전
- **"The magical number 4 in short-term memory"** (Nelson Cowan, 2001) — 수정된 용량 추정 4±1

### 🔬 맹시·자원 경쟁의 정전
- **"Gorillas in Our Midst"** (Simons & Chabris, 1999) — 부주의 맹시 원전
- **"A feature-integration theory of attention"** (Treisman & Gelade, 1980) — 특징 통합·주의
- **"A model of saliency-based visual attention"** (Itti & Koch, 1998) — 현저성 지도 모형
- **"Perceptual load as a necessary condition for selective attention"** (Lavie, 1995) — 부하 이론

### 🧠 작업기억의 정전
- **Working Memory** (Alan Baddeley, 2007) — 다중요소 모형의 정전
- **"Storage and executive processes in the frontal lobes"** (Smith & Jonides, 1999) — WM 의 신경 기반

### 🌀 주의와 의식
- **"Attention and consciousness: two distinct brain processes"** (Koch & Tsuchiya, 2007) — 주의–의식 해리 논쟁
- **"Towards a neuronal model of consciousness"** (Dehaene & Changeux, 2011) — 전역 작업공간과 주의

---

<div align="center">

**🧠 The Knowledge Pentad**

*Psyche 의 모든 문서는 주의·작업기억이 제 자리를 얻는 다섯 가지 방식으로 검증된다 —*

**🧩 Mechanism** (어떤 계산 문제를 푸는가) · **🔬 Quantify** (현저성·용량·민감도를 수치화하는가) · **🌉 Boundary** (주의≠의식의 간극에서 정직한가) · **🪞 Experience** (주의를 기울이고 놓치는 것을 지우지 않는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with 🧠 by [IQ AI Lab](https://github.com/iq-ai-lab) · **Psyche** Layer 2

<br/>

***Explain it, don't explain it away. 설명하되, 경험을 지우지 않는다.***

<br/>

*"주의를 기울인다 고 말하는 것과 — 주의가 공간·특징·객체·시간의 *다원적* 시스템임을 분리하고 · 7±2 가 항목이 아니라 4±1 청크임을(Cowan) 보이며 · 부주의 맹시가 주의 결여가 아니라 표상의 실패임을 메커니즘으로 긋고 · 멀티태스킹의 불가능을 중앙 병목으로 설명하며 · 주의와 의식이 겹치지만 같지 않음을(Koch–Tsuchiya) 정직하게 표시하되 — 그 모든 설명이 함께도 닿지 못하는 '지금 이 순간' 의 핵심을 지우지 않는 것은 다르다."*

</div>
