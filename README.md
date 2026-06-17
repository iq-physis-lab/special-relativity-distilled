<div align="center">

# ⚛️ Special Relativity Distilled

### 로런츠 변환 공식을 **외워** 시간 지연을 계산하는 것과,

$$ct' = \gamma(ct - \beta x), \qquad x' = \gamma(x - \beta ct), \qquad \gamma = \frac{1}{\sqrt{1-\beta^2}}$$

### 이 변환이 **두 공준에서 유도**되고, $c$ 가 빛의 성질이 아니라 **시공간의 구조 상수**임을 아는 것은 **다르다.**

<br/>

> *"움직이면 시간이 느려진다" 고 **말하는 것** 과,*
>
> $$\Delta t' = -\frac{\gamma \beta \,\Delta x}{c} \neq 0 \qquad (\text{한 계에서 } \Delta t = 0 \text{ 이어도})$$
>
> *시간 지연·길이 수축이 사실은 **동시성의 상대성** 에서 따라 나온다는 — "동시" 가 관측자마다 다르다는 더 깊은 충격을 아는 것은 다르다.*
>
> *$E=mc^2$ 를 **공식으로 쓰는 것** 과,*
>
> $$E^2 = (pc)^2 + (mc^2)^2 \;\;\xrightarrow{\;p=0\;}\;\; E = mc^2$$
>
> *그것이 *왜 필연* 이고 질량이 에너지의 한 형태임을 유도하는 것 — 그리고 그 질량 결손이 별을 빛나게 하고 핵에너지를 낳음을 아는 것은 다르다.*
>
> *전기와 자기를 **따로 배우는 것** 과,*
>
> $$\text{정지 전하} \to \vec{E} \text{ 만}, \qquad \text{움직이는 전하} \xrightarrow{\;\text{boost}\;} \vec{E} + \vec{B}$$
>
> *상대성이 전기와 자기를 하나의 장텐서 $F_{\mu\nu}$ 로 묶고, 맥스웰이 $c$ 를 예언했다는 것 — 상대성이 *전자기에서 태어났음* 을 아는 것은 다르다.*

<br/>

**상대성은 시공간의 기하학이다** — $c$ 는 인과의 최대 속도이고, 시간과 공간은 하나의 시공간으로 통합되며, 질량은 에너지의 한 형태다.

<br/>

**다루는 개념 (유도의 계보순)**

두 공준 · 마이컬슨–몰리 · $c$ = 구조 상수 · 갈릴레이 상대성의 붕괴 · 동시성의 상대성 · 로런츠 변환 · 시간 지연 · 길이 수축 · 민코프스키 시공간 · 불변 간격 · 시공간 도표 · 세계선·광추 · 시간꼴/공간꼴/빛꼴 · 인과율과 광속 한계 · 4-벡터 · 고유시간 · 4-속도·4-운동량 · 상대론적 속도 덧셈 · 상대론적 도플러 · $E=mc^2$ · $E^2=(pc)^2+(mc^2)^2$ · 질량 결손·결합에너지 · 불변 질량 · 광자의 운동량·복사압 · 전기·자기의 통합 · 장텐서 $F_{\mu\nu}$ · 공변 라그랑지안 · 쌍둥이 역설 · 사다리–헛간 역설 · 벨의 우주선 역설 · 등가원리 예고 · GPS·입자가속기

<br/>

**핵심 질문**

> **무엇이 불변이고, 무엇이 관측자에 따라 변하는가 — 그리고 그것이 왜 시공간을 하나로 묶는가?** 상대성의 모든 효과에는 두 공준, 불변량($c$, 간격 $s^2$, 불변 질량), 그리고 그 불변량을 지키기 위해 관측자마다 달라지는 양(시간·공간·동시성)이 있다. 이 레포는 **"공식을 외운다"** 를 금지하고, 마이컬슨–몰리부터 $E=mc^2$ 와 공변 전자기까지 — **두 공준 → 로런츠 변환 → 불변량 → 경계 진단** 을 한 줄씩 유도합니다. 그리고 SR이 부족해지는 곳(가속계·중력)에 일반상대성이 있음을 위 레이어로 화살표 합니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L4_특수상대성-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![SymPy](https://img.shields.io/badge/SymPy-1.12-3B5526?style=flat-square&logo=sympy&logoColor=white)](https://www.sympy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-34개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-183개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-73개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-102개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

상대성을 다루는 자료는 대부분 **"로런츠 변환을 외워 시간 지연을 계산한다"** 또는 **"$E=mc^2$ 를 쓴다"** 에서 멈춥니다. 하지만 두 공준에서 로런츠 변환이 *어떻게* 유도되는지, $c$ 가 *왜* 빛의 성질이 아니라 시공간의 구조 상수인지, 시간 지연·길이 수축이 *왜* 동시성의 상대성에서 따라 나오는지, $E=mc^2$ 가 *왜* 필연이고 질량이 에너지인지, 전기와 자기가 *어떻게* 상대성으로 하나가 되는지 — 이런 "왜" 와 "어떻게" 는 제대로 설명되지 않습니다.

이 레포는 **상대성을 두 공준에서 유도되는 시공간의 기하학** 으로 환원합니다. 모든 효과에 **불변량 · 변하는 양 · 두 공준에서의 유도 · 깨지는 조건(가속·중력)** 을 명시하고, sympy 기호 전개와 scipy 수치 적분으로 그 주장을 눈으로 검증합니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "광속이 일정하다고 가정한다" | **두 공준에서 모든 것** — 상대성원리 + 광속 불변. 이 둘만으로 로런츠 변환·시간 지연·$E=mc^2$ 가 *필연적으로* 따라 나옴을 단계별 유도. 가정이 아니라 출발점 $\square$ |
| "에테르는 없다" | **측정이 이론을 죽였다** — 마이컬슨–몰리가 에테르 표류를 $10^{-2}$ 정밀도로 부정. 이론의 죽음이 어떻게 새 공준을 강제했나(→ L0 measurement) $\square$ |
| "$c$ 는 빛의 속도다" | **$c$ = 시공간의 구조 상수** — 빛의 성질이 *아니라* 인과의 최대 속도. 빛은 무질량이라 *마침* 그 속도로 갈 뿐. 빛이 특별한 게 아니다 $\square$ |
| "움직이면 시간이 느려진다" | **동시성이 뿌리** — $\Delta t' = -\gamma\beta\Delta x/c$. 한 계에서 동시인 두 사건이 다른 계에선 동시가 아님 → 시간 지연·길이 수축이 *여기서* 따라 나온다 $\square$ |
| "시간과 공간은 별개다" | **민코프스키 통합** — 불변 간격 $s^2 = -(c\Delta t)^2 + \Delta x^2$ 가 모든 계에서 같다. 시간과 공간은 하나의 시공간, 로런츠 변환은 그 안의 "회전"(→ L0 symmetry) $\square$ |
| "$c$ 는 그냥 못 넘는다" | **인과율이 막는다** — $c$ 초과 신호는 어떤 계에선 결과가 원인보다 먼저. 타키온의 인과 위반. 광추가 인과 구조를 정의 $\square$ |
| "$E=mc^2$ 는 유명한 공식" | **필연의 유도** — $E^2=(pc)^2+(mc^2)^2$ 에서 정지 시 $E=mc^2$, 무질량 시 $E=pc$. 질량 = 에너지의 한 형태임을 운동량 보존에서 끌어냄 $\square$ |
| "핵에너지는 $E=mc^2$ 때문" | **질량 결손의 정량** — 결합에너지 $= \Delta m\,c^2$. 핵융합(별)·핵분열의 에너지 척도를 수치로(→ astrophysics, standard-model) $\square$ |
| "전기와 자기는 다른 힘" | **하나의 장텐서** — 한 계의 순수 전기장에 boost → 자기장 출현. $F_{\mu\nu}$ 하나, 맥스웰이 $c$ 를 예언. 상대성은 전자기에서 태어났다(→ L1 EM) $\square$ |
| "쌍둥이 역설은 역설이다" | **가속이 비대칭을 푼다** — 떠난 쌍둥이만 가속(관성계 전환)을 겪음. 시공간 도표의 세계선 길이로 누가 덜 늙는지 결정. 역설이 아니다 $\square$ |
| 공식 나열 | sympy 로 **로런츠 변환 유도·불변 간격 점검** · **상대론적 충돌·붕괴 4-운동량 보존** · scipy 로 **시간 지연 뮤온 수명 대조** · **상대론적 도플러·광행차** · **전기장 boost → 자기장 출현** 을 직접 구현해 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L4 (이 레이어) ────────────────┐
[electromagnetism]    ──┤                                                  │
   맥스웰이 c 를 예언     │   ⚛️  Special Relativity Distilled              │
[symmetry-conservation]─┤   "c 는 시공간의 구조 상수, 빛의 성질이 아니다"  │
   갈릴레이→로런츠 대칭   │   "동시성이 상대적이고, 시공간은 하나다"         │
[measurement-uncertainty]┤                                                  │
   마이컬슨–몰리(시너지)  └────────────────────────┬─────────────────────────┘
                                                   │  SR이 부족한 곳 = GR·핵·우주
        ┌──────────────────────────────────────────┼──────────────────────────────────┐
        ▼                       ▼                   ▼                  ▼                 ▼
[general-relativity L4]  [astrophysics L4]   [standard-model L3]  [cosmology L4]   [symmetry-everywhere L6]
 휘어진 시공간·중력=기하   핵융합·질량 결손      결합에너지·하드론    우주의 인과·지평선  로런츠 대칭·공변 작용
 등가원리(직접 후속)       E=mc² 의 별          E=mc² 의 회수        광추의 우주론       이 회수되는 곳
```

> ⚠️ **선행 학습 (필수)**: 이 레포는 **electromagnetism-distilled** (L1 — 맥스웰이 $c$ 를 예언, 전기·자기의 통합) 과 **symmetry-conservation-distilled** (L0 — 갈릴레이→로런츠 대칭, 푸앵카레 군) 을 **필수** 로 전제합니다. 본문은 자족적으로 전개되지만, 이 둘을 먼저 익히면 Chapter 1(두 공준)·Chapter 5(전자기)가 자연스럽습니다.

> 🤝 **시너지**: **measurement-uncertainty-distilled** (L0) — *마이컬슨–몰리는 측정이 이론을 죽인 사례* 입니다. 정밀 측정이 에테르를 부정하고 새 공준을 강제한 역사를 공유합니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 6·7 의 가속·등가원리는 **general-relativity-distilled** (L4 — 휘어진 시공간, 중력 = 기하, 이 레포의 직접 후속) 로, Chapter 4 의 질량 결손·$E=mc^2$ 는 **astrophysics-distilled** (L4 — 핵융합으로 빛나는 별) 과 **standard-model-distilled** (L3 — 결합에너지·하드론 질량) 로, Chapter 3 의 광추·인과 구조는 **cosmology-distilled** (L4 — 우주의 지평선) 로, 그리고 로런츠 대칭·공변 작용은 **symmetry-everywhere** / **least-action-everywhere** (L6) 에서 *회수* 됩니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **가속계의 정확한 처리**, **전역 관성계의 부재**, **중력으로의 일반화** — 는 특수상대성의 *경계* 이며 일반상대성의 영역입니다. 레포는 "최종 이론" 이 아니라 **"불변량과 그것이 부족해지는 경계의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-빛의_속도라는_수수께끼-6366f1?style=for-the-badge)](./ch1-light-speed-mystery/01-two-postulates.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-로런츠_변환과_시공간-6366f1?style=for-the-badge)](./ch2-lorentz-spacetime/01-lorentz-transformation.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-인과율과_4벡터-6366f1?style=for-the-badge)](./ch3-causality-four-vectors/01-light-cone-causality.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-질량·에너지-6366f1?style=for-the-badge)](./ch4-mass-energy/01-emc2-necessity.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-전자기와_상대성-6366f1?style=for-the-badge)](./ch5-electromagnetism-relativity/01-electricity-magnetism-unified.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-역설과_응용-6366f1?style=for-the-badge)](./ch6-paradoxes-applications/01-twin-paradox.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-6366f1?style=for-the-badge)](./ch7-synthesis-computation/01-lorentz-simulation.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 34개 문서**

<br/>

### 🔹 Chapter 1: 빛의 속도라는 수수께끼

> **핵심 질문:** 왜 단 두 개의 공준에서 *모든 것* 이 나오는가? 마이컬슨–몰리는 어떻게 에테르를 죽이고 새 공준을 강제했는가? $c$ 는 왜 빛의 성질이 아니라 시공간의 구조 상수이고, 빛은 왜 *마침* 그 속도로 가는가? 갈릴레이 속도 덧셈은 왜 틀렸고, 그 붕괴에서 무엇이 드러나는가? 그리고 가장 깊은 충격 — "동시" 가 관측자마다 다르다는 것은?

<details>
<summary><b>두 공준부터 동시성의 상대성까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·반례·검증 |
|------|---------------------|
| [01. 두 공준](./ch1-light-speed-mystery/01-two-postulates.md) | **모든 것의 씨앗** — ① 상대성원리(모든 관성계에서 물리법칙 동일) ② 광속 불변($c$ 가 모든 관성계에서 같다). 이 둘에서 시공간이 하나로 묶임을 예고. 왜 단 둘로 충분한가 $\square$ |
| [02. 마이컬슨–몰리](./ch1-light-speed-mystery/02-michelson-morley.md) | **에테르의 죽음** — 간섭계가 에테르 표류를 부정. 측정이 이론을 죽인 사례. 정밀 측정이 새 공준을 강제한 역사(→ L0 measurement) $\square$ |
| [03. $c$ 는 시공간의 구조 상수](./ch1-light-speed-mystery/03-c-structure-constant.md) | **빛의 성질이 아니다** — $c$ = 인과의 최대 속도. 빛은 무질량이라 그 속도로 갈 뿐. "빛이 특별한 게 아니라 $c$ 가 특별하다" 의 재구성 $\square$ |
| [04. 갈릴레이 상대성의 붕괴](./ch1-light-speed-mystery/04-galilean-breakdown.md) | **속도 덧셈이 틀렸다** — $u' = u + v$ 가 광속 불변과 모순. 갈릴레이 변환 → 로런츠 변환으로의 교체 필연(→ L0 symmetry) $\square$ |
| [05. 동시성의 상대성](./ch1-light-speed-mystery/05-relativity-of-simultaneity.md) | **가장 깊은 충격** — $\Delta t' = -\gamma\beta\Delta x/c$. "동시" 는 절대가 아니다. 시간 지연·길이 수축이 *여기서* 따라 나옴. 모든 것의 뿌리 $\square$ |

</details>

<br/>

### 🔹 Chapter 2: 로런츠 변환과 시공간

> **핵심 질문:** 두 공준에서 로런츠 변환을 *어떻게* 직접 유도하는가? 움직이는 시계가 느린(시간 지연) 정확한 인자는 무엇이고 뮤온 실험이 어떻게 증명하는가? 움직이는 자가 짧은(길이 수축) 것의 상호성은 왜 역설이 아닌가? 시간과 공간이 불변 간격 $s^2$ 로 하나가 되는 민코프스키 시공간이란? 세계선·광추는 사건을 어떻게 기하학적으로 표현하는가?

<details>
<summary><b>로런츠 변환부터 시공간 도표까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·반례·검증 |
|------|---------------------|
| [01. 로런츠 변환](./ch2-lorentz-spacetime/01-lorentz-transformation.md) | **두 공준에서 유도** — $ct'=\gamma(ct-\beta x),\ x'=\gamma(x-\beta ct)$, $\gamma=1/\sqrt{1-\beta^2}$. 선형성·광속 불변·상호성에서 직접. 시간 지연·길이 수축의 기원 $\square$ |
| [02. 시간 지연](./ch2-lorentz-spacetime/02-time-dilation.md) | **움직이는 시계는 느리다** — $\Delta t = \gamma\,\Delta\tau$. 빛시계 유도. 뮤온이 대기를 통과해 지표에 도달하는 실측(→ L0 measurement) $\square$ |
| [03. 길이 수축](./ch2-lorentz-spacetime/03-length-contraction.md) | **움직이는 자는 짧다** — $L = L_0/\gamma$. 상호성의 "역설" 이 동시성으로 해소됨. 무엇을 "동시에" 측정하나가 핵심 $\square$ |
| [04. 민코프스키 시공간](./ch2-lorentz-spacetime/04-minkowski-spacetime.md) | **시간과 공간의 통합** — 불변 간격 $s^2=-(ct)^2+x^2+y^2+z^2$ 가 모든 계에서 같다. 로런츠 변환 = 시공간의 쌍곡 "회전"(→ L0 symmetry) $\square$ |
| [05. 시공간 도표](./ch2-lorentz-spacetime/05-spacetime-diagrams.md) | **사건의 기하학** — 세계선·광추·동시선. boost 가 축을 기울이는 그림. 시간 지연·동시성을 한눈에 읽는 도구 $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 인과율과 4-벡터

> **핵심 질문:** 광추가 정의하는 시간꼴·공간꼴·빛꼴 간격은 무엇이 무엇에 영향 줄 수 있는지를 어떻게 가르는가? 왜 어떤 신호도 $c$ 를 못 넘는가 — 타키온이 일으키는 인과 위반은? 시공간 벡터(4-벡터)와 그 불변량, 로런츠 공변성이란? 고유시간으로 정의되는 4-속도·4-운동량은 어떻게 상대론적 운동량을 낳는가? 상대론적 속도 덧셈과 도플러 효과는?

<details>
<summary><b>광추와 인과 구조부터 속도 덧셈·도플러까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·반례·검증 |
|------|---------------------|
| [01. 광추와 인과 구조](./ch3-causality-four-vectors/01-light-cone-causality.md) | **간격이 인과를 가른다** — 시간꼴($s^2<0$, 인과 가능)·빛꼴($s^2=0$)·공간꼴($s^2>0$, 인과 불가). 무엇이 무엇의 미래에 있나 $\square$ |
| [02. 인과율과 광속 한계](./ch3-causality-four-vectors/02-causality-speed-limit.md) | **왜 $c$ 를 못 넘나** — 초광속 신호는 어떤 계에선 결과가 원인보다 먼저. 타키온의 인과 위반. 인과율이 광속 한계를 강제 $\square$ |
| [03. 4-벡터](./ch3-causality-four-vectors/03-four-vectors.md) | **시공간 벡터** — $x^\mu=(ct,\vec x)$, 불변량 $x^\mu x_\mu$, 로런츠 공변성. 물리법칙을 좌표 무관하게 쓰는 언어(→ L0 symmetry) $\square$ |
| [04. 4-속도와 4-운동량](./ch3-causality-four-vectors/04-four-velocity-momentum.md) | **고유시간으로 미분** — $u^\mu=dx^\mu/d\tau$, $p^\mu=mu^\mu=(E/c,\vec p)$. 상대론적 운동량의 정의, $E$ 와 $\vec p$ 의 통합 $\square$ |
| [05. 속도 덧셈과 도플러](./ch3-causality-four-vectors/05-velocity-addition-doppler.md) | **합도 $c$ 를 못 넘는다** — $u'=(u+v)/(1+uv/c^2)$. 상대론적 도플러 $f'=f\sqrt{(1-\beta)/(1+\beta)}$. 빛의 상대론적 거동(→ L1 oscillations) $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 질량-에너지

> **핵심 질문:** $E=mc^2$ 는 *어디서* 나오는가 — 질량이 에너지의 한 형태인 이유는? 에너지·운동량 관계 $E^2=(pc)^2+(mc^2)^2$ 에서 정지·무질량 입자는 각각 무엇을 주는가? 질량 결손과 결합에너지가 어떻게 핵융합·핵분열의 에너지를 정하는가? 충돌·붕괴에서 불변 질량은 어떻게 보존을 활용하나? 무질량 광자의 운동량과 복사압은?

<details>
<summary><b>$E=mc^2$ 의 필연부터 무질량 입자까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·반례·검증 |
|------|---------------------|
| [01. $E=mc^2$ 의 필연](./ch4-mass-energy/01-emc2-necessity.md) | **공식이 아니라 유도** — 운동량 보존 + 로런츠 변환에서 질량 = 에너지가 따라 나옴. 정지에너지 $E_0=mc^2$. 왜 *필연* 인가 $\square$ |
| [02. 상대론적 에너지·운동량](./ch4-mass-energy/02-relativistic-energy-momentum.md) | **하나의 관계식** — $E^2=(pc)^2+(mc^2)^2$. 정지($p=0$): $E=mc^2$, 무질량($m=0$): $E=pc$. $E=\gamma mc^2$, $\vec p=\gamma m\vec v$ $\square$ |
| [03. 질량 결손과 결합에너지](./ch4-mass-energy/03-mass-defect-binding-energy.md) | **별과 폭탄의 원리** — 결합에너지 $=\Delta m\,c^2$. 핵융합·핵분열의 에너지 척도를 수치로(→ astrophysics, → standard-model) $\square$ |
| [04. 운동량-에너지 보존](./ch4-mass-energy/04-momentum-energy-conservation.md) | **불변 질량의 활용** — 충돌·붕괴를 4-운동량 보존으로 풀이. 불변 질량 $\sqrt{E^2-|\vec p|^2c^2}$ 보존 확인 $\square$ |
| [05. 무질량 입자와 광자](./ch4-mass-energy/05-massless-particles-photons.md) | **빛의 운동량** — $E=pc$, $p=E/c=h\nu/c$. 복사압의 상대론. 무질량인데도 운동량을 나르는 이유(→ L1 EM) $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 전자기와 상대성

> **핵심 질문:** 상대성은 *어떻게* 전기와 자기를 하나로 묶는가 — 한 계의 전기장이 다른 계에선 왜 자기장으로 보이나? 장텐서 $F_{\mu\nu}$ 의 변환이 이것을 어떻게 정량화하는가? 상대성이 역사적으로 *전자기에서 태어났다* 는 것 — 맥스웰이 $c$ 를 예언했다는 의미는? 공변 형식의 전자기 라그랑지안에서 변분으로 맥스웰 방정식이 어떻게 나오는가?

<details>
<summary><b>전기·자기의 통합부터 공변 라그랑지안까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·반례·검증 |
|------|---------------------|
| [01. 전기와 자기는 하나](./ch5-electromagnetism-relativity/01-electricity-magnetism-unified.md) | **상대성이 통합한다** — 정지 전하 → 전기장만, boost → 자기장 출현. 같은 장을 보는 관점의 차이. "두 힘이 아니라 하나"(→ L1 EM) $\square$ |
| [02. 장텐서의 변환](./ch5-electromagnetism-relativity/02-field-tensor-transformation.md) | **$F_{\mu\nu}$ 하나** — 전기장·자기장이 반대칭 텐서의 성분. 로런츠 변환이 둘을 섞음. 한 계의 $\vec E$ 가 다른 계의 $\vec B$(→ L1 classical-field-theory) $\square$ |
| [03. 상대성은 전자기에서 태어났다](./ch5-electromagnetism-relativity/03-born-from-electromagnetism.md) | **맥스웰이 $c$ 를 예언** — 파동방정식에서 $c=1/\sqrt{\mu_0\varepsilon_0}$. 갈릴레이와의 모순이 SR을 잉태. 역사적 뿌리(→ L1 EM) $\square$ |
| [04. 상대론적 전자기 라그랑지안](./ch5-electromagnetism-relativity/04-relativistic-em-lagrangian.md) | **공변 형식** — $\mathcal{L}=-\tfrac14 F_{\mu\nu}F^{\mu\nu}$. 변분에서 맥스웰 방정식. 게이지 불변·로런츠 공변(→ L0 variational, → L1) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 역설과 응용

> **핵심 질문:** 쌍둥이 역설에서 누가 덜 늙고, 가속의 비대칭이 *어떻게* 그것을 푸는가? 사다리–헛간 역설은 동시성의 상대성으로 어떻게 해소되나? 실로 묶인 두 우주선(벨의 역설)에서 길이 수축의 미묘함은? 가속계의 시공간이 어떻게 등가원리와 일반상대성으로 가는 다리가 되는가? 그리고 GPS·입자가속기·핵에너지가 SR을 어떻게 실측 검증하는가?

<details>
<summary><b>쌍둥이 역설부터 실측 응용까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·반례·검증 |
|------|---------------------|
| [01. 쌍둥이 역설](./ch6-paradoxes-applications/01-twin-paradox.md) | **가속이 비대칭을 푼다** — 떠난 쌍둥이만 관성계를 바꿈(가속). 세계선의 고유시간 길이로 누가 덜 늙는지 결정. 역설이 아니다 $\square$ |
| [02. 사다리–헛간 역설](./ch6-paradoxes-applications/02-ladder-barn-paradox.md) | **동시성이 해소한다** — "사다리가 헛간에 들어갔다" 가 관측자마다 다름. 두 문이 동시에 닫혔나가 상대적. 모순 없음 $\square$ |
| [03. 벨의 우주선 역설](./ch6-paradoxes-applications/03-bell-spaceship-paradox.md) | **실은 끊어진다** — 동일 가속하는 두 우주선 사이의 실. 고유 거리 증가로 실이 끊김. 길이 수축의 미묘함 $\square$ |
| [04. 가속과 등가원리 예고](./ch6-paradoxes-applications/04-acceleration-equivalence.md) | **GR로 가는 다리** — 가속계의 시공간(린들러 좌표). 가속 = 중력? 등가원리 예고(→ general-relativity) $\square$ |
| [05. 응용](./ch6-paradoxes-applications/05-applications.md) | **SR의 실측 검증** — GPS 시간 보정, 입자가속기의 $\gamma$, 핵에너지. 일상과 기술 속 상대성(→ L0 measurement) $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** 로런츠 변환·시공간 도표·시간 지연·동시성을 어떻게 직접 계산·시각화하는가? 가속 운동·충돌·붕괴 같은 상대론적 동역학을 수치로 어떻게 푸는가? 상대론적 도플러·광행차로 빛의 거동을 어떻게 시각화하는가? 가속에서 중력으로 — 등가원리가 어떻게 일반상대성의 다리가 되는가? 그리고 종합 — "$c$ 는 시공간의 구조 상수" 가 어떻게 시공간의 통일로 끝나는가?

<details>
<summary><b>로런츠 시뮬레이션부터 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·반례·검증 |
|------|---------------------|
| [01. 로런츠 변환 시뮬레이션](./ch7-synthesis-computation/01-lorentz-simulation.md) | **불변 간격 점검** — boost 행렬로 시공간 도표·시간 지연·동시성 계산. $s^2$ 가 boost 후에도 불변임을 수치 확인(Python)(→ L0 symmetry) $\square$ |
| [02. 상대론적 동역학](./ch7-synthesis-computation/02-relativistic-dynamics.md) | **충돌·붕괴 수치** — 4-운동량 보존으로 가속 운동·충돌·붕괴 풀이. 불변 질량 보존 검증(Python) $\square$ |
| [03. 도플러·광행차](./ch7-synthesis-computation/03-doppler-aberration.md) | **빛의 상대론적 거동** — 움직이는 광원의 진동수 이동, 별빛의 광행차 시각화(Python)(→ L1 oscillations) $\square$ |
| [04. 일반상대성으로의 다리](./ch7-synthesis-computation/04-bridge-to-gr.md) | **가속 = 중력?** — 등가원리 예고. 가속계의 시공간이 휘어진 시공간으로 일반화됨(→ general-relativity) |
| [05. 종합](./ch7-synthesis-computation/05-synthesis.md) | **시공간의 통일** — "$c$ 는 시공간의 구조 상수" 의 통합. SR이 GR·핵에너지·우주로 이어지는 발사대(→ general-relativity, L6) |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch1-05 의 동시성의 상대성을 boost 후 $\Delta t'$ 부호 변화로 명시, Ch2-01 의 로런츠 변환을 선형성·광속 불변·상호성 세 조건의 가용성으로 분리 유도, Ch2-04 의 불변 간격을 부호수 $(-,+,+,+)$ 로 통일, Ch3-02 의 인과 위반을 공간꼴 간격에서 시간 순서 역전으로 수치 시연, Ch4-01 의 $E=mc^2$ 를 충돌 사고실험에서 운동량 보존으로 끌어냄, Ch5-01 의 전기장 boost → 자기장 출현을 $F_{\mu\nu}$ 변환으로 직접 계산, Ch7-02 의 상대론적 충돌을 불변 질량 보존으로 검증 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 34개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 상대론 효과를, 어떤 공준에서 유도하나 |
| 2 | 🌍 **어디서 나타나나** | 이 효과가 작동하는 장면(GPS·가속기·뮤온) |
| 3 | 🔍 **직관의 함정** | "$c$ 는 빛의 성질"·"동시는 절대" 같은 오해 |
| 4 | ⚙️ **제1원리 유도** | **두 공준에서 로런츠 변환·$E=mc^2$ 를 끌어낸다** |
| 5 | 🧪 **실험·관측 증거** | 뮤온·GPS·가속기·핵에너지의 실측(→ L0 measurement) |
| 6 | 🔬 **경계** | SR이 부족한 곳(중력·가속계 → GR 필요), 전역 관성계의 부재 |
| 7 | 🧬 **횡단 원리** | 대칭(로런츠)·최소작용(공변 작용)이 어떻게 반복되나 |
| 8 | 🪜 **창발** | 위 레이어(GR·우주·별)에서 무엇이 나타나나 |
| 9 | 📐 **예측·반증** | 시간 지연·질량 결손 등 검증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 두 공준에서 무엇이 따라 나오나
🔬 Boundary  — SR이 부족한 조건: 중력 · 가속계 · 전역 관성계의 부재
🪜 Emergence — 위 레이어(GR·우주·별)에서 같은 구조가 낳는 것 + 검증 실험
```

> 📚 **연습문제 총 102개** (34 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 로런츠 변환 손 유도부터 동시성 도표, 4-운동량 보존, $E=mc^2$ 사고실험, 장텐서 변환, 쌍둥이 역설 정량까지 단계적 심화.
>
> 🧮 **수치 실험 총 73개** (문서당 1~4개 — `### 실험 N` 형식): Python 3 + numpy + scipy + **sympy** + matplotlib. 로런츠 변환·불변 간격 점검 · 시간 지연 뮤온 대조 · 상대론적 충돌·붕괴 · 속도 덧셈 · 도플러·광행차 · 전기장 boost → 자기장. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **sympy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **두 공준** | 상대성원리 + 광속 불변에서 모든 것이 따라 나옴 | [Ch1-01](./ch1-light-speed-mystery/01-two-postulates.md) |
| **$c$ = 구조 상수** | 빛의 성질이 아니라 인과의 최대 속도 | [Ch1-03](./ch1-light-speed-mystery/03-c-structure-constant.md) |
| **동시성의 상대성** | $\Delta t' = -\gamma\beta\Delta x/c$ — 모든 것의 뿌리 | [Ch1-05](./ch1-light-speed-mystery/05-relativity-of-simultaneity.md) |
| **로런츠 변환** | $ct'=\gamma(ct-\beta x),\ x'=\gamma(x-\beta ct)$ — 두 공준에서 유도 | [Ch2-01](./ch2-lorentz-spacetime/01-lorentz-transformation.md) |
| **시간 지연** | $\Delta t=\gamma\Delta\tau$ — 뮤온 실험으로 검증 | [Ch2-02](./ch2-lorentz-spacetime/02-time-dilation.md) |
| **불변 간격** | $s^2=-(c\Delta t)^2+\Delta x^2$ — 모든 계에서 같다 | [Ch2-04](./ch2-lorentz-spacetime/04-minkowski-spacetime.md) |
| **인과율과 광속 한계** | 초광속 → 인과 위반, 광추가 인과를 정의 | [Ch3-02](./ch3-causality-four-vectors/02-causality-speed-limit.md) |
| **4-운동량** | $p^\mu=(E/c,\vec p)$, 불변량 $E^2-|\vec p|^2c^2=(mc^2)^2$ | [Ch3-04](./ch3-causality-four-vectors/04-four-velocity-momentum.md) |
| **상대론적 속도 덧셈** | $u'=(u+v)/(1+uv/c^2)$ — 합도 $c$ 를 못 넘음 | [Ch3-05](./ch3-causality-four-vectors/05-velocity-addition-doppler.md) |
| **$E=mc^2$ 의 필연** | 운동량 보존에서 질량 = 에너지 | [Ch4-01](./ch4-mass-energy/01-emc2-necessity.md) |
| **에너지·운동량 관계** | $E^2=(pc)^2+(mc^2)^2$ | [Ch4-02](./ch4-mass-energy/02-relativistic-energy-momentum.md) |
| **질량 결손** | 결합에너지 $=\Delta m\,c^2$ — 별·핵에너지 | [Ch4-03](./ch4-mass-energy/03-mass-defect-binding-energy.md) |
| **전기·자기의 통합** | 전기장 boost → 자기장 출현, $F_{\mu\nu}$ 하나 | [Ch5-01](./ch5-electromagnetism-relativity/01-electricity-magnetism-unified.md) |
| **공변 라그랑지안** | $\mathcal{L}=-\tfrac14 F_{\mu\nu}F^{\mu\nu}$ → 변분으로 맥스웰 | [Ch5-04](./ch5-electromagnetism-relativity/04-relativistic-em-lagrangian.md) |
| **쌍둥이 역설** | 가속의 비대칭이 고유시간 차이를 결정 | [Ch6-01](./ch6-paradoxes-applications/01-twin-paradox.md) |
| **등가원리 예고** | 가속계의 시공간 → GR로의 다리 | [Ch6-04](./ch6-paradoxes-applications/04-acceleration-equivalence.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 빛의 속도라는 수수께끼 | 5 | 29 | 10 | 15 |
> | Ch2 로런츠 변환과 시공간 | 5 | 20 | 10 | 15 |
> | Ch3 인과율과 4-벡터 | 5 | 29 | 10 | 15 |
> | Ch4 질량-에너지 | 5 | 20 | 7 | 15 |
> | Ch5 전자기와 상대성 | 4 | 26 | 9 | 12 |
> | Ch6 역설과 응용 | 5 | 39 | 10 | 15 |
> | Ch7 종합·계산 | 5 | 20 | 17 | 15 |
> | **합계** | **34** | **183** | **73** | **102** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **102개**, 수치 실험은 문서당 1~4개 (`### 실험 N` 형식) 로 총 **73개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 sympy/numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
sympy==1.12
matplotlib==3.8.0
mpmath==1.3.0      # 고정밀 불변량 평가
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 sympy==1.12 matplotlib==3.8.0 \
            mpmath==1.3.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — 로런츠 변환과 불변 간격 (Ch2-01, Ch2-04, Ch7-01)
import numpy as np
import matplotlib.pyplot as plt

def lorentz_boost(beta):
    g = 1/np.sqrt(1 - beta**2)
    return np.array([[g, -g*beta],
                     [-g*beta, g]])          # (ct, x)

# 두 사건의 간격 s² = −(cΔt)² + Δx² 가 boost 후에도 불변임을 확인
beta = 0.6
L = lorentz_boost(beta)
event = np.array([2.0, 1.0])                  # (ct, x)
event_p = L @ event
s2  = -event[0]**2  + event[1]**2
s2p = -event_p[0]**2 + event_p[1]**2
print(f"간격 불변 점검:  s²={s2:.6f}  →  s'²={s2p:.6f}")   # 같아야 함 (→ L0 symmetry)

# ── 동시성의 상대성: 한 계에서 동시(Δt=0)인 두 사건이 다른 계에선 동시가 아님
A = np.array([0.0, 0.0]); B = np.array([0.0, 1.0])   # 동시 (ct=0), 떨어진 두 점
Ap, Bp = L @ A, L @ B
print(f"원래 Δ(ct) = {B[0]-A[0]:.3f}  →  boost 후 Δ(ct') = {Bp[0]-Ap[0]:.3f}")  # ≠ 0!

# ─────────────────────────────────────────────
# 대표 실험 ② — 시간 지연·뮤온 (Ch2-02)
#   γ = 1/√(1−β²) 로 뮤온 수명 연장 → 대기 통과 후 지표 도달률을 실측과 대조
#
# 대표 실험 ③ — 상대론적 충돌·붕괴 (Ch4-04, Ch7-02)
def invariant_mass(E, px, py, pz, c=1):
    return np.sqrt(E**2 - (px**2 + py**2 + pz**2)*c**2)
#   4-운동량 보존으로 충돌·붕괴 풀이; 불변 질량 √(E²−|p|²c²) 보존 확인 → 질량 결손
#
# 대표 실험 ④ — 속도 덧셈 (Ch3-05)
def velocity_add(u, v, c=1):
    return (u + v)/(1 + u*v/c**2)             # 어떤 합도 c 를 못 넘음
#
# 대표 실험 ⑤ — 상대론적 도플러·광행차 (Ch3-05, Ch7-03)
#   움직이는 광원의 진동수 이동 f' = f √((1−β)/(1+β)), 별빛의 광행차
#
# 대표 실험 ⑥ — 전기장 boost → 자기장 출현 (Ch5-01, Ch5-02)
#   한 계의 순수 전기장에 boost → 자기장 성분 등장 → "전기와 자기는 하나" (→ L1 EM)
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "상대성의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  두 공준
       Ch1-03  c 는 시공간의 구조 상수
Day 2  Ch1-05  동시성의 상대성
       Ch2-01  로런츠 변환
Day 3  Ch2-02  시간 지연
       Ch2-03  길이 수축
Day 4  Ch2-04  민코프스키 시공간
       Ch3-01  광추와 인과 구조
Day 5  Ch4-01  E=mc² 의 필연
       Ch4-02  상대론적 에너지·운동량
Day 6  Ch5-01  전기와 자기는 하나
       Ch6-01  쌍둥이 역설
Day 7  Ch6-05  응용 (GPS·가속기)
       Ch7-05  종합
```

</details>

<details>
<summary><b>🟡 "유도와 증명을 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 공준·로런츠 변환·시공간·인과
  Day 1  Ch1 전체            두 공준 + 마이컬슨–몰리 + c 구조 상수 + 동시성
  Day 2  Ch2-01~03           로런츠 변환 + 시간 지연 + 길이 수축
  Day 3  Ch2-04~05           민코프스키 + 시공간 도표
  Day 4  Ch3-01~02           광추·인과 구조 + 광속 한계
  Day 5  Ch3-03~05           4-벡터 + 4-운동량 + 속도 덧셈·도플러
  Day 6  Ch4-01~02           E=mc² 필연 + 에너지·운동량 관계
  Day 7  Ch4-03~05           질량 결손 + 보존 + 무질량 입자

2주차 — 전자기·역설·종합
  Day 1  Ch5-01~02           전기·자기 통합 + 장텐서 변환
  Day 2  Ch5-03~04           전자기에서 태어남 + 공변 라그랑지안
  Day 3  Ch6-01~02           쌍둥이 + 사다리–헛간
  Day 4  Ch6-03~04           벨의 우주선 + 등가원리 예고
  Day 5  Ch6-05 / Ch7-01     응용 + 로런츠 시뮬레이션
  Day 6  Ch7-02~03           상대론적 동역학 + 도플러·광행차
  Day 7  Ch7-04~05           GR로의 다리 + 종합
```

</details>

<details>
<summary><b>🔴 "특수상대성을 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 12~15시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 빛의 속도라는 수수께끼
        → 두 공준에서 무엇이 따라 나오는지 손 정리
        → 동시성의 상대성 Δt' = −γβΔx/c 손 유도
        → c 가 빛의 성질이 아님(구조 상수) 재구성

2주차  Chapter 2 — 로런츠 변환과 시공간
        → 두 공준에서 로런츠 변환 직접 유도
        → 빛시계로 시간 지연 γ 손 유도
        → 불변 간격 s² 의 boost 불변성 sympy 확인

3주차  Chapter 3 — 인과율과 4-벡터
        → 시간꼴/공간꼴/빛꼴 간격과 인과 구조
        → 초광속 → 인과 위반 수치 시연
        → 4-운동량 불변량 E²−|p|²c²=(mc²)² 손 유도

4주차  Chapter 4 — 질량-에너지
        → 충돌 사고실험에서 E=mc² 손 유도
        → 질량 결손 → 결합에너지 정량 계산
        → 불변 질량 보존 scipy 검증

5주차  Chapter 5 — 전자기와 상대성
        → 전기장 boost → 자기장 출현 F_μν 계산
        → 맥스웰이 c 를 예언한 경로 추적
        → 공변 라그랑지안 변분 → 맥스웰 방정식

6주차  Chapter 6 — 역설과 응용
        → 쌍둥이 역설 고유시간 정량
        → 사다리–헛간·벨의 우주선 동시성 분석
        → GPS·가속기 실측 보정 계산

7주차  Chapter 7 — 종합·계산
        → 로런츠 시뮬레이션·상대론적 동역학 구현
        → 도플러·광행차 시각화
        → 등가원리 다리 + "시공간의 통일" 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [electromagnetism-distilled](https://github.com/iq-ai-lab) | 맥스웰 · $c$ 예언 · 전기·자기 통합 | **Ch5 전체**, **Ch1-04** — **필수 선행 (L1)** |
| [symmetry-conservation-distilled](https://github.com/iq-ai-lab) | 갈릴레이→로런츠 대칭 · 푸앵카레 군 | **Ch1-04, Ch2-04, Ch3-03** — **필수 선행 (L0)** |
| [measurement-uncertainty-distilled](https://github.com/iq-ai-lab) | 마이컬슨–몰리 · 정밀 측정 | **Ch1-02, Ch2-02, Ch6-05** — 시너지 (L0) |
| [general-relativity-distilled](https://github.com/iq-ai-lab) | 휘어진 시공간 · 중력 = 기하 · 등가원리 | **Ch6-04, Ch7-04** — 창발·직접 후속 (L4) |
| [astrophysics-distilled](https://github.com/iq-ai-lab) | 핵융합 · 질량 결손 · 별 | **Ch4-03** — 창발 (L4) |
| [standard-model-distilled](https://github.com/iq-ai-lab) | 결합에너지 · 하드론 질량 | **Ch4-03** — 창발 (L3) |
| [cosmology-distilled](https://github.com/iq-ai-lab) | 우주의 인과 구조 · 지평선 | **Ch3-01** — 창발 (L4) |
| [symmetry-everywhere](https://github.com/iq-ai-lab) | 로런츠 대칭 · 공변 작용의 회수 | **Ch3-03, Ch5-04** — 창발 (L6) |

> 💡 이 레포는 **"$c$ 는 시공간의 구조 상수이고, 동시성이 상대적이며, 질량은 에너지다"** 에 집중합니다. L1 의 **electromagnetism**(맥스웰의 $c$)과 L0 의 **symmetry-conservation**(로런츠 대칭)을 먼저 익히면 Chapter 1(두 공준)·Chapter 5(전자기)가 자연스럽습니다. 그리고 이 레포에서 만난 가속·등가원리·질량 결손은 위 레이어(**L4 general-relativity · astrophysics · L3 standard-model · L6 symmetry-everywhere**)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 시공간의 정전
- **Spacetime Physics** (Taylor & Wheeler, 1992) — 시공간 직관의 정전, *이 레포의 영혼*
- **Special Relativity** (A.P. French, 1968) — 표준 입문
- **Introduction to Special Relativity** (Wolfgang Rindler, 1991) — 엄밀한 표준

### 📐 직관과 원전
- **The Feynman Lectures on Physics** Vol.I Ch.15–17 (Feynman, 1964) — 상대성·시공간·$E=mc^2$ 의 직관
- **Relativity: The Special and General Theory** (Einstein, 1916) — 원전
- **Flat and Curved Space-Times** (Ellis & Williams, 2000) — 시공간 도표의 교본

### 🧮 전자기·장
- **Classical Electrodynamics** Ch.11 (J.D. Jackson, 1998) — 상대론적 전자기(→ L1)
- **Introduction to Electrodynamics** Ch.12 (Griffiths, 2017) — 전기·자기의 통합 직관

### 🔬 심화·응용
- **Classical Mechanics** Ch.7 (Goldstein, 2002) — 상대론적 동역학
- **Gravitation** (Misner, Thorne & Wheeler, 1973) — SR에서 GR로의 다리
- **Subtle is the Lord** (Abraham Pais, 1982) — 아인슈타인의 과학적 전기

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with ⚛️ by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 4

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"로런츠 변환을 외우는 것과 — 두 공준에서 그것을 직접 유도하고 · 시간 지연·길이 수축이 동시성의 상대성에서 따라 나옴을 보이며 · $E=mc^2$ 가 운동량 보존의 필연임을 사고실험으로 끌어내고 · 전기장에 boost 를 걸어 자기장이 출현함을 $F_{\mu\nu}$ 로 계산하며 · 가속의 비대칭이 쌍둥이 역설을 푸는 것을 시공간 도표로 읽는 것 — 이 모든 '왜' 와 '어떻게' 를 직접 유도할 수 있는 것은 다르다."*

</div>
