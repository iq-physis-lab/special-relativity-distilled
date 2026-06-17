# ⚛️ 로런츠 변환 시뮬레이션

*"로런츠 변환을 외우는 것과, 그것을 행렬로 만들어 시공간 위에서 사건을 직접 돌려보고 — boost 후에도 간격 $s^2$ 이 한 치도 변하지 않음을 눈으로 확인하는 것은 다르다."*

---

## 🎯 핵심 질문

Chapter 2에서 우리는 두 공준으로부터 로런츠 변환

$$ct' = \gamma(ct - \beta x), \qquad x' = \gamma(x - \beta ct), \qquad \gamma = \frac{1}{\sqrt{1-\beta^2}}$$

를 유도했다. 손으로 한 줄씩 유도하는 것과, 이것을 $2\times2$ 행렬 $\Lambda(\beta)$ 로 만들어 컴퓨터 위에서 사건 벡터에 곱해보는 것은 사고의 질이 다르다. 후자에서는 **불변량**이 추상적 주장이 아니라 출력 숫자가 되고, 동시성의 상대성이 그림이 된다.

이 문서의 핵심 질문은 이것이다.

> **로런츠 변환을 하나의 선형 연산자 $\Lambda$ 로 구현했을 때, 무엇이 보존되고(간격 $s^2$, 행렬식 $\det\Lambda=1$, boost 합성의 군 구조) 무엇이 관측자마다 달라지는가(시간 좌표, 동시성, 길이)를 — 수치로 *직접* 확인할 수 있는가?**

답을 미리 말하면: 로런츠 변환은 민코프스키 계량 $\eta = \mathrm{diag}(-1,+1)$ 을 보존하는 선형 변환이다. 즉 $\Lambda^{\mathsf T}\eta\,\Lambda = \eta$ 라는 단 하나의 조건이 (1) 간격 불변, (2) 광속 불변, (3) boost 합성이 다시 boost임을 모두 강제한다. 이 절은 그 조건을 numpy로 풀어 헤쳐, **"$c$ 는 시공간의 구조 상수"** 라는 명제가 곧 "$\eta$ 가 불변 계량"이라는 한 줄임을 코드로 보인다($\to$ L0 symmetry).

---

## 🌍 어디서 나타나나

로런츠 변환의 행렬 구현은 추상적 연습이 아니라, 상대성을 다루는 거의 모든 실전 계산의 엔진이다.

- **입자가속기의 좌표 변환.** LHC에서 양성자 빔의 충돌을 분석할 때, 실험실계(lab frame)와 질량중심계(CM frame) 사이를 끊임없이 boost한다. 검출기가 읽은 4-운동량을 CM계로 옮겨야 붕괴 운동학이 깨끗해진다 — 이것이 그대로 $\Lambda(\beta)$ 행렬곱이다.
- **상대론적 천체물리 시뮬레이션.** 제트(jet)·펄서·블랙홀 강착원반의 복사를 모델링할 때, 매질의 국소 정지계에서 계산한 방출을 관측자계로 boost한다.
- **GPS·정밀 시계 비교.** 위성과 지상국의 시계를 비교하려면 두 관성계 사이의 좌표 변환이 필요하고, 그 핵심이 동시성 보정(time-coordinate shift)이다.
- **시공간 도표 교육.** 동시성의 상대성·쌍둥이 역설·사다리–헛간 역설은 모두 boost된 축을 그리는 문제다. $\Lambda$ 를 행렬로 두면 축의 기울기가 자동으로 나온다.

이 모든 장면의 공통 핵심: **두 관성계의 관계는 단 하나의 행렬 $\Lambda(\beta)$ 로 완전히 결정되며, 그 행렬이 보존하는 것이 물리적으로 의미 있는 불변량이다.**

---

## 🔍 직관의 함정

**함정 1 — "시간 좌표가 줄었으니 시간이 '진짜로' 느려졌다."**

boost 후 한 사건의 $ct'$ 값이 달라지는 것은 *좌표*의 변화다. 시간 지연이라는 물리적 효과는 *고유시간* $\tau$ — 한 세계선을 따라 잰 불변량 — 의 비교에서 나온다. 좌표 시간 $t'$ 와 고유시간 $\tau$ 를 혼동하면, "내 시계가 boost로 느려졌다"는 잘못된 그림을 갖게 된다. 코드에서는 좌표(사건 벡터의 성분)와 불변량($s^2$, $\tau$)을 명확히 분리해야 한다.

**함정 2 — "boost는 시공간의 회전이니 직교회전처럼 길이를 보존한다."**

로런츠 boost는 *쌍곡* 회전이다. 유클리드 회전 행렬은 $\det = 1$ 이고 $R^{\mathsf T}R = I$ 라 유클리드 길이 $x^2+y^2$ 를 보존하지만, boost는 $\Lambda^{\mathsf T}\eta\Lambda = \eta$ 라 보존하는 것이 *민코프스키* 간격 $-(ct)^2 + x^2$ 다. 부호가 다르다. 그래서 유클리드 그림에서는 "좌표가 늘었다 줄었다" 하는 것이 모순처럼 보이지만, 쌍곡 기하에서는 자연스럽다. boost 매개변수를 각도 $\theta$ 가 아니라 **rapidity** $\phi$ ($\beta = \tanh\phi$)로 쓰면 합성이 $\phi_1+\phi_2$ 로 *덧셈*이 되어 회전과의 유비가 정확해진다.

**함정 3 — "수치 오차 때문에 $s^2$ 은 어차피 정확히 안 맞을 것이다."**

로런츠 변환은 선형 연산이므로, $s^2 = x^{\mathsf T}\eta x$ 의 보존은 부동소수점 정밀도(약 $10^{-15}$ 상대오차) 안에서 *정확히* 성립한다. $s^2$ 이 크게 어긋난다면 그것은 물리가 아니라 버그(행렬 부호 실수 등)의 신호다. 즉 불변량 점검은 코드의 검산 도구이기도 하다.

---

## ⚙️ 제1원리 유도

로런츠 변환이 왜 "민코프스키 계량을 보존하는 선형 변환"으로 환원되는지, 그리고 그것이 어떻게 행렬 한 줄이 되는지를 단계별로 세우자.

**1단계 — 불변량이 변환을 정의한다.** 두 공준의 핵심 결과는 간격

$$s^2 = -(c\,\Delta t)^2 + \Delta x^2$$

이 모든 관성계에서 같다는 것이다. 사건을 열벡터 $X = (ct, x)^{\mathsf T}$ 로, 계량을 $\eta = \begin{pmatrix} -1 & 0 \\ 0 & 1\end{pmatrix}$ 로 쓰면 $s^2 = X^{\mathsf T}\eta X$. 변환 $X' = \Lambda X$ 가 모든 $X$ 에 대해 간격을 보존하려면

$$X'^{\mathsf T}\eta X' = X^{\mathsf T}(\Lambda^{\mathsf T}\eta\,\Lambda)X = X^{\mathsf T}\eta X \quad\Rightarrow\quad \boxed{\;\Lambda^{\mathsf T}\eta\,\Lambda = \eta\;}$$

이 한 줄이 로런츠 변환의 *정의*다.

**2단계 — boost 행렬의 결정.** $\Lambda^{\mathsf T}\eta\Lambda = \eta$ 와 선형성·상호성(역변환은 $\beta\to-\beta$)·연속성($\beta=0$ 에서 $\Lambda=I$)을 부과하면, 1+1차원 boost는

$$\Lambda(\beta) = \begin{pmatrix} \gamma & -\gamma\beta \\ -\gamma\beta & \gamma \end{pmatrix}, \qquad \gamma = \frac{1}{\sqrt{1-\beta^2}}$$

로 유일하게 결정된다. 검산: $\det\Lambda = \gamma^2(1-\beta^2) = 1$. 또 $\Lambda^{\mathsf T}\eta\Lambda$ 를 직접 곱하면 $\eta$ 가 나온다(아래 코드가 확인).

**3단계 — 쌍곡 회전과 rapidity.** $\beta = \tanh\phi$ 로 두면 $\gamma = \cosh\phi$, $\gamma\beta = \sinh\phi$ 이고

$$\Lambda(\phi) = \begin{pmatrix} \cosh\phi & -\sinh\phi \\ -\sinh\phi & \cosh\phi \end{pmatrix}$$

이는 유클리드 회전 $\begin{pmatrix}\cos&-\sin\\\sin&\cos\end{pmatrix}$ 의 쌍곡판이다. 두 boost의 합성은

$$\Lambda(\phi_1)\Lambda(\phi_2) = \Lambda(\phi_1+\phi_2)$$

즉 rapidity는 *더해진다*. 이것을 $\beta$ 로 되돌리면 상대론적 속도 덧셈 $\beta = (\beta_1+\beta_2)/(1+\beta_1\beta_2)$ 이 나온다($\tanh$ 덧셈정리). boost들이 닫힌 군을 이룬다는 사실 — 이것이 "로런츠 변환은 시공간의 대칭"이라는 명제의 알맹이다($\to$ L0 symmetry). $\square$

**왜 이것이 통일인가.** 우리는 시간 지연·길이 수축·동시성·속도 덧셈을 *따로* 외울 필요가 없다. 이 모두가 단 하나의 행렬 $\Lambda(\beta)$ 와 그것이 보존하는 $\eta$ 에서 따라 나온다. 컴퓨터에서 $\Lambda$ 를 만드는 순간, 이 효과들은 행렬곱의 부산물이 된다.

---

## 🧪 실험·관측 증거

행렬 $\Lambda$ 가 정말로 간격을 보존하고, 동시성을 깨고, boost 합성이 속도 덧셈으로 닫히는지를 수치로 확인하자. 이 장은 계산이 본체인 종합 챕터이므로 실험을 네 개 싣는다.

### 실험 1 — boost 행렬과 불변 간격 $s^2$

```python
import numpy as np

def lorentz_boost(beta):
    """1+1차원 로런츠 boost 행렬. 사건 벡터는 (ct, x) 순서."""
    g = 1.0/np.sqrt(1.0 - beta**2)
    return np.array([[ g,      -g*beta],
                     [-g*beta,  g     ]])

eta = np.diag([-1.0, 1.0])           # 민코프스키 계량 (−,+)

beta = 0.6
L = lorentz_boost(beta)

# (1) 정의 점검: Λᵀ η Λ = η ?  →  로런츠 변환의 본질
print("Λᵀ η Λ =\n", L.T @ eta @ L)
print("η      =\n", eta)
print("계량 보존:", np.allclose(L.T @ eta @ L, eta))
print("det Λ =", np.linalg.det(L), " (1 이어야 함)\n")

# (2) 임의 사건들의 간격이 boost 후에도 불변인지
events = np.array([[2.0, 1.0],     # (ct, x)
                   [1.0, 3.0],
                   [0.0, 2.5],
                   [4.0, 4.0]]).T   # 열이 사건
def interval2(X):
    return np.einsum('i...,ij,j...->...', X, eta, X)   # sᵢ² = Xᵀ η X

s2  = interval2(events)
s2p = interval2(L @ events)
for k in range(events.shape[1]):
    print(f"사건 {k}: s²={s2[k]:+.4f}  →  boost 후 s'²={s2p[k]:+.4f}")
print("\n간격 전부 불변:", np.allclose(s2, s2p))
```

이 실험의 핵심은 출력의 마지막 줄이다. 임의의 네 사건 모두 boost 후 $s^2$ 이 부동소수점 정밀도 안에서 *정확히* 같다. 그리고 그 이유가 첫 블록의 `Λᵀ η Λ = η` 한 줄에 압축되어 있다 — 간격 불변은 우연이 아니라 행렬이 계량을 보존하도록 만들어졌기 때문이다($\to$ L0 symmetry).

### 실험 2 — 동시성의 상대성: 동시였던 두 사건이 더는 동시가 아니다

```python
import numpy as np

def lorentz_boost(beta):
    g = 1.0/np.sqrt(1.0 - beta**2)
    return np.array([[g, -g*beta], [-g*beta, g]])

beta = 0.6
L = lorentz_boost(beta)
g = 1.0/np.sqrt(1.0 - beta**2)

# S계에서 '동시'(ct=0)인, 떨어진 두 사건
A = np.array([0.0, 0.0])     # (ct, x)
B = np.array([0.0, 2.0])

Ap, Bp = L @ A, L @ B
dt_S  = B[0] - A[0]          # = 0  (동시)
dt_Sp = Bp[0] - Ap[0]        # ≠ 0  (동시 아님!)

print(f"S계:  Δ(ct) = {dt_S:.3f}   (두 사건은 동시)")
print(f"S'계: Δ(ct')= {dt_Sp:.3f}   (동시가 깨짐!)")
print(f"이론값 −γβΔx/c = {-g*beta*(B[1]-A[1]):.3f}")

# 거리 Δx 를 바꾸면 동시성 깨짐도 비례해 커진다
for dx in [0.5, 1.0, 2.0, 4.0]:
    B = np.array([0.0, dx])
    dtp = (L @ B)[0] - (L @ A)[0]
    print(f"Δx={dx:>4}  →  Δ(ct')={dtp:+.4f}  (∝ Δx 확인)")
```

출력은 README의 핵심 주장 — $\Delta t' = -\gamma\beta\,\Delta x/c$ — 을 그대로 재현한다. S계에서 동시($\Delta t=0$)였던 두 사건이 S'계에서는 동시가 아니며, 그 어긋남이 두 사건의 *공간적 거리* $\Delta x$ 에 비례한다. **동시성이 상대적이라는 것이 시간 지연·길이 수축의 뿌리**라는 Chapter 1의 결론이 코드로 확인된다.

### 실험 3 — boost 합성은 다시 boost: 속도 덧셈의 군 구조

```python
import numpy as np

def lorentz_boost(beta):
    g = 1.0/np.sqrt(1.0 - beta**2)
    return np.array([[g, -g*beta], [-g*beta, g]])

def rapidity(beta):
    return np.arctanh(beta)

b1, b2 = 0.4, 0.5
L1, L2 = lorentz_boost(b1), lorentz_boost(b2)
Lc = L2 @ L1                                   # 두 boost를 연달아

# (1) 합성 결과의 유효 속도 = 상대론적 속도 덧셈
beta_sum = (b1 + b2)/(1.0 + b1*b2)
print("속도 덧셈   β =", beta_sum)
print("합성 = boost(β):", np.allclose(Lc, lorentz_boost(beta_sum)))

# (2) rapidity는 그냥 더해진다
phi1, phi2 = rapidity(b1), rapidity(b2)
print("\nφ1+φ2          =", phi1 + phi2)
print("arctanh(β_sum) =", rapidity(beta_sum), "  (일치!)")

# (3) 결코 c를 넘지 못함: rapidity를 무한정 더해도 β<1
betas = [0.0]
for _ in range(8):
    betas.append((betas[-1] + 0.5)/(1 + betas[-1]*0.5))
print("\n0.5씩 8번 더한 β:", np.round(betas, 6))
print("최종 β < 1:", betas[-1] < 1.0)
```

세 가지가 한꺼번에 드러난다. (1) 두 boost의 합성이 *다시* boost이며 그 속도는 갈릴레이 덧셈 $b_1+b_2=0.9$ 가 아니라 상대론적 덧셈 $0.75$ 다. (2) rapidity로 보면 boost는 그냥 더해지는 쌍곡 회전각이다. (3) $0.5$ 를 아무리 여러 번 더해도 $\beta$ 는 1에 점근할 뿐 결코 넘지 못한다 — $c$ 가 인과의 최대 속도라는 것의 군론적 표현이다.

### 실험 4 — 시공간 도표: boost가 축을 기울인다

```python
import numpy as np
import matplotlib.pyplot as plt

def lorentz_boost(beta):
    g = 1.0/np.sqrt(1.0 - beta**2)
    return np.array([[g, -g*beta], [-g*beta, g]])

beta = 0.6
L = lorentz_boost(beta)
Linv = lorentz_boost(-beta)          # S'축을 S계에 그리려면 역변환의 열

fig, ax = plt.subplots(figsize=(6, 6))

# 광추 (ct = ±x)
xx = np.linspace(-3, 3, 2)
ax.plot(xx,  xx, 'k--', lw=1)
ax.plot(xx, -xx, 'k--', lw=1, label='광추 (ct=±x)')

# S' 의 시간축 (x'=0)과 공간축 (ct'=0) 을 S계에 그림
t_axis = np.array([[ -3, 3], [0, 0]])     # x'=0 선 위 점들 (ct', 0)
x_axis = np.array([[ 0, 0], [-3, 3]])     # ct'=0 선 위 점들 (0, x')
t_in_S = Linv @ t_axis
x_in_S = Linv @ x_axis
ax.plot(t_in_S[1], t_in_S[0], 'r-', lw=2, label="ct' 축 (x'=0)")
ax.plot(x_in_S[1], x_in_S[0], 'b-', lw=2, label="x' 축 (ct'=0)")

# S계에서 동시인 두 사건 — S'에서는 다른 높이에 놓임
A, B = np.array([0., 0.]), np.array([0., 2.])
for E, name in [(A, 'A'), (B, 'B')]:
    ax.plot(E[1], E[0], 'ko', ms=7)
    ax.annotate(name, (E[1], E[0]), textcoords='offset points', xytext=(6, 6))

ax.set_xlabel('x'); ax.set_ylabel('ct')
ax.set_xlim(-3, 3); ax.set_ylim(-3, 3); ax.set_aspect('equal')
ax.axhline(0, color='gray', lw=0.5); ax.axvline(0, color='gray', lw=0.5)
ax.legend(loc='upper left', fontsize=8)
ax.set_title(f'시공간 도표: boost β={beta} 가 축을 기울인다')
plt.tight_layout()
plt.savefig('spacetime_diagram.png', dpi=110)
print("저장: spacetime_diagram.png")
print("관찰: ct'축과 x'축이 광추를 향해 같은 각도로 기운다(가위처럼).")
print("     S계 동시선(수평) 위 A,B 가 S'의 ct' 눈금에선 다른 시각.")
```

그림에서 핵심은 **S'의 두 축이 광추를 향해 대칭으로 기운다**는 것이다 — 시간축은 시계 방향으로, 공간축은 반시계 방향으로 같은 각도만큼. 이 "가위" 구조가 동시성의 상대성의 기하학적 정체다. S계의 수평 동시선 위에 있던 A·B는 S'의 (기운) 공간축 기준으로는 더 이상 같은 시각이 아니다. 실험 2의 숫자가 이 그림의 기하로 번역된다.

---

## 🔬 경계

행렬 $\Lambda(\beta)$ 는 강력하지만, 그 적용역은 명확히 제한되어 있다.

**붕괴 모드 1 — 가속·비관성계.** $\Lambda(\beta)$ 는 *상수* $\beta$ 의 두 *관성*계를 잇는다. 관측자가 가속하면 $\beta = \beta(\tau)$ 가 시간에 따라 변하고, 단일 행렬로는 표현되지 않는다. 가속 운동은 매 순간의 순간정지계(instantaneous rest frame)로 boost를 *이어 붙여야* 하며(다음 문서 02·04의 주제), 이때 전역적 단순함이 깨진다. 이것이 SR에서 GR로 가는 첫 균열이다.

**붕괴 모드 2 — 중력·곡률.** 민코프스키 계량 $\eta = \mathrm{diag}(-1,+1,+1,+1)$ 은 *평평한* 시공간의 계량이다. 중력이 있으면 계량이 위치에 따라 변하는 $g_{\mu\nu}(x)$ 가 되고, 전역적 로런츠 변환 $\Lambda$ 는 존재하지 않는다. 곡률이 있는 시공간에서는 *국소적으로만* $\eta$ 로 환원되며, 이것이 등가원리의 수학적 핵심이다($\to$ general-relativity).

**붕괴 모드 3 — 부동소수점과 극단적 $\gamma$.** $\beta \to 1$ 에서 $\gamma$ 가 발산하므로, $\beta = 1 - 10^{-16}$ 같은 극단값에서는 $1-\beta^2$ 의 계산에 파국적 상쇄(catastrophic cancellation)가 일어난다. LHC 양성자($\gamma \approx 7000$)처럼 큰 $\gamma$ 를 다룰 때는 $\beta$ 대신 rapidity $\phi$ 나 $\gamma$ 자체를 일차 변수로 쓰는 것이 수치적으로 안정하다. 즉 좋은 변수 선택이 경계를 밀어낸다.

이 경계들은 결함이 아니라 지도다. **$\Lambda$ 가 하나로 안 되는 곳(가속·중력)이 바로 일반상대성이 시작되는 곳**이다.

---

## 🧬 횡단 원리

로런츠 변환의 행렬 구현이 드러내는 구조는 Physis 전반에서 반복된다.

- **대칭과 보존(L0).** "$\Lambda^{\mathsf T}\eta\Lambda = \eta$ 를 만족하는 변환들"은 군(로런츠 군 $O(1,3)$, 평행이동을 더하면 푸앵카레 군)을 이룬다. 불변량을 보존하는 변환들이 군을 이루고, 그 군이 물리를 조직한다 — 이는 symmetry-conservation-distilled의 핵심이며, 노터 정리로 보존량과 직결된다.
- **계량이 기하를 정의(L4).** $\eta$ 라는 단 하나의 행렬이 광추·인과·길이·시간을 모두 정의한다. GR에서는 $\eta$ 가 $g_{\mu\nu}(x)$ 로 일반화되지만, "계량이 기하를 정의한다"는 원리는 그대로다.
- **선형 연산자로서의 대칭(L1, L6).** 변환을 행렬로 표현하고 그 불변 부분공간·고유구조를 분석하는 방식은 양자역학의 표현론, 게이지 이론의 군 작용까지 관통한다.
- **rapidity의 덧셈성(L0).** 비선형(속도 덧셈)이 적절한 변수(rapidity)에서 선형(덧셈)이 되는 것은, "올바른 좌표가 문제를 단순하게 만든다"는 무차원화·정규좌표의 보편 원리의 한 사례다.

관통하는 원리: **불변량이 먼저고, 변환은 그것을 보존하도록 따라온다.** 무엇이 변하는지가 아니라 무엇이 안 변하는지가 물리를 정의한다.

---

## 🪜 창발

행렬 $\Lambda$ 의 경계에서, 위 레이어의 새 물리가 창발한다.

- **휘어진 시공간(L4, general-relativity).** $\eta$ 를 위치 의존 계량 $g_{\mu\nu}(x)$ 로 풀어주면, 전역 boost가 불가능해지고 국소 관성계만 남는다. 이 "국소적으로만 SR"이라는 구조가 등가원리이며, 그 위에서 곡률·측지선·중력이 창발한다. 다음 문서 04가 이 다리를 놓는다.
- **로런츠 대칭의 장론적 회수(L6).** $O(1,3)$ 군의 표현이 입자의 스핀을 분류하고(스칼라·스피너·벡터), 양자장론의 장(field)이 로런츠 군의 표현으로 정의된다. 시공간 대칭이 입자의 종류를 결정하는 것이다 — symmetry-everywhere에서 회수된다.
- **이산 대칭과 인과(L3).** $\Lambda$ 의 행렬식과 시간 성분의 부호가 로런츠 군을 네 조각(고유/비고유 × 순행/역행)으로 나누고, 이 구조가 $P$·$T$ 대칭, CPT 정리로 이어진다.

요약: **boost를 보존하는 계량 $\eta$ 를 위치에 따라 휘게 하면 중력이, 그 군을 표현으로 풀면 입자의 스핀이 창발한다.**

---

## 📐 예측·반증

행렬 시뮬레이션은 검증 가능한 예측을 낳는다.

**예측 1.** 임의의 두 사건의 간격 $s^2 = -(c\Delta t)^2 + \Delta x^2$ 은 모든 관성계에서 같다. **반증 조건:** 어떤 관성계 변환에서 $s^2$ 이 (수치 정밀도를 넘어) 달라진다면, 그 변환은 로런츠 변환이 아니거나 두 공준이 틀린 것이다. **적용역:** 평평한 시공간, 관성계 사이.

**예측 2.** 동시성의 어긋남은 $\Delta t' = -\gamma\beta\,\Delta x/c$ 로, 두 사건의 공간 거리에 *비례*한다. **반증 조건:** 동시성 깨짐이 $\Delta x$ 에 비례하지 않거나, 계수가 $\gamma\beta/c$ 에서 벗어나면 로런츠 변환이 틀렸다. (실제 GPS·동시화 실험이 이를 확증한다.)

**예측 3.** boost들은 닫힌 군을 이루며, 두 평행 boost의 합성 속도는 $(\beta_1+\beta_2)/(1+\beta_1\beta_2) < 1$ 이다. **반증 조건:** 어떤 합성으로도 $\beta \ge 1$ 이 나오면 인과율과 모순. **적용역:** 평행 boost(비평행이면 Thomas 회전이 추가됨 — 그 자체도 군 구조의 예측이다).

이 예측들의 정직한 적용역: **상수 속도의 관성계, 평평한 시공간.** 가속·중력이 들어오면 $\Lambda$ 단일 행렬의 그림은 무효이며, 그곳이 일반상대성의 영역이다.

---

## 🤔 다음 질문

우리는 로런츠 변환을 행렬 $\Lambda(\beta)$ 로 구현해, 간격 불변·동시성 깨짐·boost 군 구조를 수치로 확인했다. 그러나 한 가지가 남았다.

> **좌표가 아니라 *운동*은 어떻게 다루는가? 충돌·붕괴·가속처럼 입자가 에너지와 운동량을 주고받을 때, 무엇이 보존되고 그 보존이 어떻게 4-운동량의 로런츠 변환으로 표현되는가?**

좌표 변환(이 문서)에서 동역학(운동량 보존)으로 넘어가야 SR이 실제 입자물리의 도구가 된다. 다음 문서 **[상대론적 동역학](./02-relativistic-dynamics.md)** 에서, 4-운동량 $p^\mu = (E/c, \vec p)$ 을 boost 행렬로 변환하며 충돌·붕괴를 풀고, 불변 질량 $\sqrt{E^2 - |\vec p|^2 c^2}$ 이 보존됨을 수치로 검증한다.

---

🧩 **Principle** — 로런츠 변환은 민코프스키 계량을 보존하는 선형 연산자다: $\Lambda^{\mathsf T}\eta\,\Lambda = \eta$. 이 한 줄이 간격 불변·동시성의 상대성·속도 덧셈·boost 군 구조를 모두 강제한다. rapidity $\phi$($\beta=\tanh\phi$)로 보면 boost는 더해지는 쌍곡 회전이다.

🔬 **Boundary** — $\Lambda(\beta)$ 는 상수 속도의 관성계만 잇는다. 가속하면 boost를 이어 붙여야 하고($\beta=\beta(\tau)$), 중력이 있으면 전역 $\Lambda$ 가 없고 계량이 $g_{\mu\nu}(x)$ 로 휜다 — 이것이 SR에서 GR로 가는 균열이다.

🪜 **Emergence** — $\eta$ 를 위치 의존 계량으로 휘게 하면 곡률·중력이(L4 general-relativity), 로런츠 군 $O(1,3)$ 의 표현을 풀면 입자의 스핀이(L6 symmetry-everywhere) 창발한다.

---

## 🤔 연습문제

### 문제 1 (기초)

$2\times2$ boost 행렬 $\Lambda(\beta) = \begin{pmatrix}\gamma & -\gamma\beta \\ -\gamma\beta & \gamma\end{pmatrix}$ 에 대해 $\det\Lambda = 1$ 임을 직접 계산하고, 이것이 "boost가 시공간 '부피'(2-부피)를 보존한다"는 진술과 어떻게 연결되는지 한 문장으로 설명하라.

<details><summary>해설</summary>

$\det\Lambda = \gamma\cdot\gamma - (-\gamma\beta)(-\gamma\beta) = \gamma^2 - \gamma^2\beta^2 = \gamma^2(1-\beta^2)$. 그런데 $\gamma^2 = 1/(1-\beta^2)$ 이므로

$$\det\Lambda = \frac{1-\beta^2}{1-\beta^2} = 1.$$

행렬식이 1이라는 것은 선형 변환이 면적(1+1차원에서 $dt\,dx$)을 보존한다는 뜻이다. 이것이 바로 상대론에서 위상공간 부피가 보존된다는 리우빌 정리, 그리고 한 방향의 길이 수축($1/\gamma$)과 시간 지연($\gamma$)이 정확히 상쇄되어 시공간 부피 $\gamma \cdot (1/\gamma) = 1$ 가 불변인 이유다. $\square$

</details>

### 문제 2 (심화)

rapidity $\phi = \mathrm{arctanh}\,\beta$ 로 정의하면 $\Lambda(\phi)\Lambda(\psi) = \Lambda(\phi+\psi)$ 임을 쌍곡함수 덧셈정리로 보이고, 이로부터 상대론적 속도 덧셈 $\beta = (\beta_1+\beta_2)/(1+\beta_1\beta_2)$ 를 유도하라.

<details><summary>해설</summary>

$\Lambda(\phi) = \begin{pmatrix}\cosh\phi & -\sinh\phi \\ -\sinh\phi & \cosh\phi\end{pmatrix}$ 이므로 두 행렬의 곱의 $(1,1)$ 성분은

$$\cosh\phi\cosh\psi + \sinh\phi\sinh\psi = \cosh(\phi+\psi),$$

$(1,2)$ 성분은 $-(\cosh\phi\sinh\psi + \sinh\phi\cosh\psi) = -\sinh(\phi+\psi)$. 따라서 곱은 정확히 $\Lambda(\phi+\psi)$ 다. 즉 rapidity는 더해진다.

이제 $\beta = \tanh(\phi+\psi)$ 에 $\tanh$ 덧셈정리를 적용하면

$$\beta = \tanh(\phi+\psi) = \frac{\tanh\phi + \tanh\psi}{1 + \tanh\phi\tanh\psi} = \frac{\beta_1 + \beta_2}{1 + \beta_1\beta_2}.$$

핵심 통찰: 비선형으로 보이는 속도 덧셈은, *올바른 변수* rapidity에서는 단순 덧셈이다. 그리고 $|\tanh| < 1$ 이므로 아무리 더해도 $\beta < 1$ — $c$ 를 넘을 수 없다. $\square$

</details>

### 문제 3 (논문 비평)

어떤 학생이 "로런츠 변환은 그냥 시간·공간 좌표를 섞는 수학적 트릭이고, 시간 지연은 좌표 효과일 뿐 물리적 실재가 아니다"라고 주장한다. 이 주장의 어디까지가 옳고 어디서부터 틀렸는지, *좌표*와 *불변량*의 구분을 중심으로 비평하라.

<details><summary>해설</summary>

이 주장은 부분적으로 옳고 결정적으로 틀렸다. 비평의 축:

1. **좌표 변환이라는 점은 옳다.** $ct'$ 와 $x'$ 가 관측자에 따라 다른 것은 사실이며, 이 점에서 "좌표 효과"라는 표현은 정당하다. 어떤 단일 관성계도 특권적이지 않다 — 이것이 상대성원리다.

2. **그러나 불변량을 간과한 것이 결정적 오류다.** 시간 지연의 물리적 실재는 *좌표 시간* $t'$ 가 아니라 *고유시간* $\tau$ — 한 세계선을 따라 잰 불변량 $c^2\,d\tau^2 = -ds^2$ — 의 비교에서 나온다. 두 쌍둥이가 다시 만났을 때 한쪽이 덜 늙은 것은 좌표가 아니라 불변량(각자의 세계선 고유시간)의 차이이며, 모든 관측자가 동의한다.

3. **검증 가능성이 실재를 증명한다.** 뮤온이 대기를 통과해 지표에 도달하는 비율, 비행 원자시계의 누적 지연, GPS 보정 — 이들은 모두 좌표가 아니라 *측정된 불변량*이다. "트릭"이라면 측정에 나타나지 않아야 한다.

4. **올바른 정식화.** 시간 지연은 "좌표의 환상"도 "절대적 느려짐"도 아니다. 그것은 *서로 다른 세계선의 고유시간이 다르다*는, 모든 관측자가 동의하는 불변적 사실이다. 좌표는 관측자마다 다르지만, 그 좌표들이 보존하는 간격 $s^2$ 은 같다 — 실재는 후자에 있다.

결론: 학생은 "좌표가 상대적"이라는 절반의 진실에서 "물리가 환상"이라는 틀린 결론으로 비약했다. SR의 깊이는 *변하는 좌표 속에서 변하지 않는 불변량을 식별*하는 데 있다. $\square$

</details>

---
<div align="center">

[◀ 이전: 응용](../ch6-paradoxes-applications/05-applications.md) · [📚 README](../README.md) · [다음: 상대론적 동역학 ▶](./02-relativistic-dynamics.md)

</div>
