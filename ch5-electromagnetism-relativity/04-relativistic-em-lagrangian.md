# ⚛️ 상대론적 전자기 라그랑지안

*"맥스웰의 네 방정식을 외울 필요는 없다 — 단 하나의 작용 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu}$ 를, 로런츠 불변과 게이지 불변이라는 두 요구가 거의 유일하게 골라낸다. 변분 하나가 전자기 전체를 토해낸다."*

---

## 🎯 핵심 질문

지난 세 문서에서 우리는 전기와 자기가 하나의 장텐서 $F^{\mu\nu}$ 임을 보았고(Ch5-01, 02), 맥스웰이 $c$ 를 예언하며 상대성을 잉태했음을 추적했다(Ch5-03). 그런데 한 가지 큰 물음이 남았다: **맥스웰 방정식 자체는 어디서 오는가?** 우리는 그것을 *주어진 것* 으로 다뤘다. 하지만 Physis의 정신은 "외우지 말고 유도하라"다.

물리학의 가장 깊은 원리는 **최소작용 원리(principle of least action)** 다. 입자의 운동은 작용 $S = \int L\,dt$ 를 극값으로 만드는 경로를 따른다. 장(field)도 마찬가지여서, 장의 운동은 작용 $S = \int \mathcal{L}\,d^4x$ 를 극값으로 만드는 배위(configuration)를 따른다. 그렇다면:

> **전자기장의 작용 — 라그랑지안 밀도 $\mathcal{L}$ — 은 무엇인가? 그것을 어떻게 *유도* 하는가, 그리고 그 작용을 변분(최소화)하면 맥스웰 방정식이 정말 나오는가? 게이지 불변과 로런츠 공변은 이 작용에서 어떻게 자동으로 보장되는가?**

답을 미리 말하면: 전자기장의 라그랑지안 밀도는 놀랍도록 간결하다.
$$
\mathcal{L} = -\frac{1}{4}F_{\mu\nu}F^{\mu\nu} - A_\mu J^\mu.
$$
이것은 임의의 선택이 아니다 — **로런츠 불변** 이고 **게이지 불변** 이며 $A_\mu$ 에 대해 *2차까지만* 인 항은 (전미분을 제외하면) 거의 유일하게 이것뿐이다. 대칭이 작용을 골라낸다. 그리고 이 작용을 4-퍼텐셜 $A_\mu$ 에 대해 변분하면 — 오일러–라그랑주 방정식을 통해 — 맥스웰 방정식 $\partial_\mu F^{\mu\nu} = \mu_0 J^\nu$ 가 *유도* 된다. 나머지 두 맥스웰 방정식은 $F = dA$ 라는 구조에서 공짜로 나온다(비안키 항등식). 이 문서는 전자기 전체를 하나의 변분 원리로 환원한다.

---

## 🌍 어디서 나타나나

라그랑지안 형식의 전자기는 단지 우아함이 아니라, 현대 물리의 작동 언어다.

- **양자전기역학(QED).** 광자장의 양자화는 고전 라그랑지안 $-\tfrac14 F_{\mu\nu}F^{\mu\nu}$ 에서 출발한다. 파인만 도형·산란 진폭 계산이 모두 이 작용 위에서 돈다. 인류 역사상 가장 정밀한 이론($g-2$ 가 $10^{-12}$)의 출발점이다.
- **게이지 이론과 표준모형.** 약력·강력의 라그랑지안은 $-\tfrac14 F^a_{\mu\nu}F^{a\,\mu\nu}$ 형태로, 전자기 작용을 비아벨 군($SU(2)$, $SU(3)$)으로 일반화한 것이다. 표준모형 라그랑지안 전체가 이 구조의 변주다.
- **에너지·운동량과 보존법칙.** 작용의 로런츠 불변성에서 — 뇌터 정리를 통해 — 에너지·운동량 보존이 나온다. $U(1)$ 게이지 불변성에서 전하 보존 $\partial_\mu J^\mu = 0$ 이 나온다. 보존법칙이 대칭에서 유도된다.
- **유효장이론과 일반상대성.** 곡선 시공간의 전자기는 $\sqrt{-g}$ 인자를 더한 작용으로 쓰이고, 아인슈타인-힐베르트 작용과 결합해 중력-전자기 상호작용을 기술한다. 작용 형식이 SR에서 GR로의 다리를 놓는다.

이 모든 장면에서, "방정식을 외운다"가 아니라 "작용을 적고 변분한다"가 작업의 방식이다. 라그랑지안은 현대 물리의 보편 문법이다.

---

## 🔍 직관의 함정

**함정 1 — "라그랑지안은 그냥 결과를 재포장한 것이다."**

맥스웰 방정식을 이미 아는데 왜 라그랑지안을 거치냐는 의문. 하지만 작용 형식은 *결과의 재포장이 아니라 생성 원리* 다. (i) 대칭에서 작용을 *유도* 할 수 있다 — 무엇이 가능한 이론인지를 좁힌다. (ii) 보존법칙을 뇌터 정리로 *자동* 으로 준다. (iii) 양자화의 출발점을 준다(경로적분). 라그랑지안은 맥스웰 방정식보다 *더 적은 정보로 더 많은 것* 을 담는다 — 방정식 + 보존법칙 + 양자화 처방을 한 식에.

**함정 2 — "라그랑지안 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu}$ 는 임의로 고른 것이다."**

이 식은 하늘에서 떨어진 것이 아니다. 요구는 단 둘: (i) **로런츠 스칼라** 여야 한다(작용이 모든 관성계에서 같아야 하므로). (ii) **게이지 불변** 이어야 한다($A_\mu \to A_\mu + \partial_\mu\chi$ 에서 물리가 안 변해야). $F_{\mu\nu}$ 에서 만들 수 있는 로런츠 스칼라는 $F_{\mu\nu}F^{\mu\nu}$ 와 $\epsilon^{\mu\nu\rho\sigma}F_{\mu\nu}F_{\rho\sigma}$ 둘뿐인데, 후자는 전미분(total derivative)이라 운동방정식에 기여하지 않는다. **따라서 $F_{\mu\nu}F^{\mu\nu}$ 가 거의 유일하다** — 계수 $-\tfrac14$ 는 단위 약속일 뿐. 대칭이 작용을 강제한다.

**함정 3 — "게이지 자유도는 불필요한 수학적 중복이다."**

$A_\mu \to A_\mu + \partial_\mu\chi$ 가 같은 물리($\vec E$, $\vec B$)를 준다는 게이지 자유도가 "잉여"처럼 보인다. 하지만 게이지 불변성은 (i) 전하 보존을 *강제* 하고, (ii) 광자의 질량 0을 *강제* 하며, (iii) 표준모형 전체의 구조 원리다. 게이지 자유도는 버그가 아니라 **가장 깊은 대칭** 이다. 양자역학의 아로노프–봄 효과는 $A_\mu$ 가($\vec E$, $\vec B$ 가 0인 곳에서도) 물리적 실재임을 보인다 — 게이지장은 잉여가 아니라 근본이다.

---

## ⚙️ 제1원리 유도

라그랑지안을 대칭에서 세우고, 변분으로 맥스웰 방정식을 유도한다. 계량 $\eta_{\mu\nu} = \mathrm{diag}(-1,+1,+1,+1)$, 자연단위 $c = 1$, 하인사이드–로런츠 단위($\mu_0 = 1$)를 쓴다.

**1단계 — 대칭이 작용을 고른다.** 전자기장의 작용은 4-퍼텐셜 $A_\mu$ 의 범함수다. 요구사항:
- **로런츠 불변:** $\mathcal{L}$ 은 로런츠 스칼라.
- **게이지 불변:** $A_\mu \to A_\mu + \partial_\mu\chi$ 에서 불변.
- **국소·2차:** $A_\mu$ 와 그 1차 미분으로, 최대 2차.

게이지 불변 조합은 $F_{\mu\nu} = \partial_\mu A_\nu - \partial_\nu A_\mu$ 뿐이다($\partial_\mu\chi$ 항이 정확히 상쇄). $F$ 로 만들 수 있는 로런츠 스칼라는 $F_{\mu\nu}F^{\mu\nu}$ (참 스칼라)와 $F_{\mu\nu}\tilde F^{\mu\nu}$ (유사 스칼라, 전미분)뿐. 후자는 운동방정식에 기여하지 않으므로,
$$
\boxed{\;\mathcal{L} = -\frac14 F_{\mu\nu}F^{\mu\nu} - A_\mu J^\mu\;}
$$
가 *거의 유일* 하다($J^\mu$ 는 외부 전류원). $-\tfrac14$ 는 표준 단위를 맞추는 약속.

**2단계 — $F^2$ 의 물리적 의미.** Ch5-02에서 $F_{\mu\nu}F^{\mu\nu} = 2(B^2 - E^2)$ (자연단위). 따라서
$$
\mathcal{L} = -\frac14\cdot 2(B^2 - E^2) - A_\mu J^\mu = \frac12(E^2 - B^2) - \rho\phi + \vec J\cdot\vec A.
$$
"운동에너지 − 위치에너지" 형태($\tfrac12 E^2$ 가 운동항, $\tfrac12 B^2$ 가 퍼텐셜항)다 — 입자 라그랑지안 $\tfrac12 m\dot x^2 - V$ 와 같은 구조.

**3단계 — 장에 대한 오일러–라그랑주 방정식.** 작용 $S = \int \mathcal{L}\,d^4x$ 를 $A_\nu$ 에 대해 변분하면, 장이론의 오일러–라그랑주 방정식은
$$
\partial_\mu\frac{\partial\mathcal{L}}{\partial(\partial_\mu A_\nu)} - \frac{\partial\mathcal{L}}{\partial A_\nu} = 0.
$$
각 항을 계산한다.

**4단계 — 미분항 계산.** $\mathcal{L}$ 의 $F^2$ 부분을 $A_\nu$ 의 미분으로 미분한다. $F_{\alpha\beta}F^{\alpha\beta}$ 를 $\partial_\mu A_\nu$ 로 미분하면(반대칭성 활용):
$$
\frac{\partial}{\partial(\partial_\mu A_\nu)}\Big(-\frac14 F_{\alpha\beta}F^{\alpha\beta}\Big) = -F^{\mu\nu}.
$$
(유도: $\partial F_{\alpha\beta}/\partial(\partial_\mu A_\nu) = \delta^\mu_\alpha\delta^\nu_\beta - \delta^\nu_\alpha\delta^\mu_\beta$ 를 대입하면 두 항이 합쳐져 $-F^{\mu\nu}$.) 그리고 원천항:
$$
\frac{\partial}{\partial A_\nu}(-A_\mu J^\mu) = -J^\nu.
$$

**5단계 — 맥스웰 방정식의 출현.** 오일러–라그랑주에 대입:
$$
\partial_\mu(-F^{\mu\nu}) - (-J^\nu) = 0 \;\Longrightarrow\; \boxed{\;\partial_\mu F^{\mu\nu} = J^\nu\;}
$$
(SI로 복원하면 $\partial_\mu F^{\mu\nu} = \mu_0 J^\nu$). 이것이 **비균질 맥스웰 방정식** — 가우스 법칙($\nu=0$: $\nabla\cdot\vec E = \rho/\varepsilon_0$)과 앙페르–맥스웰 법칙($\nu=i$: $\nabla\times\vec B - \partial_t\vec E = \mu_0\vec J$) — 을 한 번에 담는다. **단 하나의 작용을 변분해서 맥스웰의 절반이 나왔다.** $\square$

**6단계 — 나머지 절반은 공짜다(비안키 항등식).** $F_{\mu\nu} = \partial_\mu A_\nu - \partial_\nu A_\mu$ 라는 *정의* 자체에서, 미분의 교환성에 의해
$$
\partial_{[\lambda}F_{\mu\nu]} = \partial_\lambda F_{\mu\nu} + \partial_\mu F_{\nu\lambda} + \partial_\nu F_{\lambda\mu} = 0
$$
이 항등식으로 성립한다(비안키 항등식). 이것이 **균질 맥스웰 방정식** — $\nabla\cdot\vec B = 0$ (자기 홀극 없음)과 $\nabla\times\vec E = -\partial_t\vec B$ (패러데이 유도) — 다. 작용을 변분할 필요도 없이, $F$ 가 퍼텐셜의 회전이라는 구조에서 자동으로 나온다. **네 개의 맥스웰 방정식 모두가 하나의 작용 + 하나의 정의에서 유도되었다.** $\square$

**7단계 — 게이지 불변 → 전하 보존.** $\partial_\mu F^{\mu\nu} = J^\nu$ 에 $\partial_\nu$ 를 작용하면, $\partial_\nu\partial_\mu F^{\mu\nu} = 0$ (반대칭 $F$ 와 대칭 $\partial\partial$ 의 곱은 0)이므로
$$
\partial_\nu J^\nu = 0 \;\Longleftrightarrow\; \partial_t\rho + \nabla\cdot\vec J = 0.
$$
**전하 보존(연속 방정식)** 이 게이지 불변성의 직접 귀결로 나온다 — 뇌터 정리의 한 사례. $\square$

**핵심 통찰.** 우리는 맥스웰의 네 방정식을 *외우지 않았다.* 로런츠 불변·게이지 불변이라는 두 대칭만으로 작용을 골라냈고, 변분 하나가 비균질 방정식을, 정의 하나가 균질 방정식을, 게이지 불변이 전하 보존을 토해냈다. 전자기 전체가 *한 줄의 작용* 에서 유도되었다.

---

## 🧪 실험·관측 증거

라그랑지안에서 맥스웰 방정식이 정말 나오는지, sympy로 변분을 기호로 수행해 확인하자. 또 정적 점전하 작용을 변분해 쿨롱 법칙이 회복되는지 본다.

### 실험 1 — sympy로 오일러–라그랑주: $\mathcal{L} = -\tfrac14 F^2$ → $\partial_\mu F^{\mu\nu}=J^\nu$

```python
import sympy as sp

# 4D 시공간 좌표와 4-퍼텐셜 A_mu(x) 를 기호 함수로.
t, x, y, z = sp.symbols('t x y z', real=True)
coords = [t, x, y, z]
eta = sp.diag(-1, 1, 1, 1)          # signature (-+++)

# A_mu(x): 일반적인 4-퍼텐셜 (각 성분이 시공간의 함수)
A = [sp.Function(f'A{mu}')(t, x, y, z) for mu in range(4)]

# F_{mu nu} = ∂_mu A_nu - ∂_nu A_mu  (하첨자)
def d(f, mu):
    return sp.diff(f, coords[mu])

F_low = sp.Matrix(4, 4, lambda mu, nu: d(A[nu], mu) - d(A[mu], nu))

# F^{mu nu} = eta^{mu alpha} eta^{nu beta} F_{alpha beta}
etainv = eta.inv()
F_up = etainv * F_low * etainv.T

# 라그랑지안 밀도 L = -1/4 F_{mu nu} F^{mu nu}
L = -sp.Rational(1,4)*sum(F_low[mu,nu]*F_up[mu,nu] for mu in range(4) for nu in range(4))
L = sp.expand(L)

# 오일러–라그랑주 (장이론):  ∂_mu [∂L/∂(∂_mu A_nu)] - ∂L/∂A_nu = 0
# 외부 원천 J^nu 없는 진공.  좌변이 -∂_mu F^{mu nu} 가 되어야 함.
nu = 1   # x성분으로 점검
EL = 0
for mu in range(4):
    dAnu_mu = d(A[nu], mu)                  # ∂_mu A_nu
    EL += sp.diff(L, dAnu_mu)               # ∂L/∂(∂_mu A_nu) 에 기여
    # 완전한 EL은 ∂_mu 를 한 번 더 취해야 하므로 아래에서 처리

# ∂L/∂(∂_mu A_nu) 를 모아 ∂_mu 적용
term = sp.zeros(1)[0]
for mu in range(4):
    pi_munu = sp.diff(L, d(A[nu], mu))      # 공액 운동량 밀도
    term += d(pi_munu, mu)                  # ∂_mu 적용

EOM = sp.simplify(term)

# 비교 대상: -∂_mu F^{mu nu}  (진공에서 = -J^nu = 0)
divF = sp.simplify(sum(d(F_up[mu, nu], mu) for mu in range(4)))
print("오일러–라그랑주 좌변 (ν=x):")
print(f"  ∂_mu[∂L/∂(∂_mu A_x)] = {EOM}")
print(f"  -∂_mu F^{{mu x}}       = {sp.simplify(-divF)}")
print(f"  두 식의 차이 = {sp.simplify(EOM - (-divF))}")
print("\n→ 차이가 0 → 변분이 진공 맥스웰 방정식 ∂_mu F^{mu ν}=0 을 준다. □")
```

이 실험은 변분을 *기호적으로* 수행한다. 라그랑지안 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu}$ 에 오일러–라그랑주 연산을 적용하면, 그 결과가 정확히 $-\partial_\mu F^{\mu\nu}$ 와 일치한다 — 즉 진공 맥스웰 방정식 $\partial_\mu F^{\mu\nu} = 0$ 이 유도된다. 손으로 한 5단계의 유도를 sympy가 확정한다.

### 실험 2 — 게이지 불변과 비안키 항등식 점검

```python
import sympy as sp

t, x, y, z = sp.symbols('t x y z', real=True)
coords = [t, x, y, z]

A = [sp.Function(f'A{mu}')(t, x, y, z) for mu in range(4)]
def d(f, mu): return sp.diff(f, coords[mu])
F = sp.Matrix(4, 4, lambda mu, nu: d(A[nu], mu) - d(A[mu], nu))

# (1) 게이지 변환: A_mu → A_mu + ∂_mu χ  에서 F 가 불변인지
chi = sp.Function('chi')(t, x, y, z)
A_gauge = [A[mu] + d(chi, mu) for mu in range(4)]
F_gauge = sp.Matrix(4, 4, lambda mu, nu: d(A_gauge[nu], mu) - d(A_gauge[mu], nu))
diff = sp.simplify(F_gauge - F)
print("게이지 변환 A_mu → A_mu + ∂_mu χ 하의 F 변화:")
print(f"  F_gauge - F = {diff}  (영행렬이면 게이지 불변)")
print(f"  최대 절대 성분: {max(abs(diff[i,j]) for i in range(4) for j in range(4))}")

# (2) 비안키 항등식: ∂_λ F_μν + ∂_μ F_νλ + ∂_ν F_λμ = 0  (균질 맥스웰)
def bianchi(lam, mu, nu):
    return d(F[mu,nu], lam) + d(F[nu,lam], mu) + d(F[lam,mu], nu)
checks = [sp.simplify(bianchi(l,m,n))
          for l in range(4) for m in range(4) for n in range(4)]
print(f"\n비안키 항등식 ∂_[λ F_μν] = 0 점검:")
print(f"  모든 (λ,μ,ν) 조합이 0인가?  {all(c==0 for c in checks)}")
print("→ 게이지 불변 확인 + 균질 맥스웰(∇·B=0, ∇×E=-∂tB)이 공짜로 성립. □")
```

이 실험은 두 가지를 보인다. (1) $A_\mu \to A_\mu + \partial_\mu\chi$ 의 게이지 변환에서 $F_{\mu\nu}$ 가 정확히 불변(차이가 영행렬)이다 — 라그랑지안이 게이지 불변인 이유. (2) 비안키 항등식 $\partial_{[\lambda}F_{\mu\nu]} = 0$ 이 모든 인덱스 조합에서 항등적으로 0이다 — 균질 맥스웰 방정식($\nabla\cdot\vec B=0$, 패러데이 유도)이 $F = dA$ 구조에서 공짜로 나온다.

---

## 🔬 경계

라그랑지안 형식의 우아함에도 적용 한계가 있다.

**경계 1 — 자기 홀극의 부재가 가정되어 있다.** $F = dA$ (퍼텐셜에서 유도)라는 구조가 $\nabla\cdot\vec B = 0$ 을 *자동* 으로 강제한다. 즉 이 작용 형식은 **자기 홀극이 없음을 전제** 한다. 만약 자기 홀극이 존재한다면(디랙의 홀극, 대통일 이론의 예언), $A_\mu$ 가 전역적으로 정의되지 않고(디랙 끈), 작용 형식을 수정해야 한다. 홀극은 이 라그랑지안의 경계다.

**경계 2 — 선형(아벨) 이론의 한계.** $-\tfrac14 F_{\mu\nu}F^{\mu\nu}$ 는 $A_\mu$ 에 2차이므로 **선형** 맥스웰 방정식을 준다(중첩 원리 성립, 빛-빛 산란 없음). 강한 장에서는 QED의 진공편극이 4차 항(오일러–하이젠베르크 $\sim (F^2)^2$)을 더해 비선형성을 낳는다. 또 비아벨 게이지장($SU(N)$)에서는 $F$ 자체에 비선형 항 $gf^{abc}A^bA^c$ 이 생겨 글루온이 자기상호작용한다.

**경계 3 — 곡선 시공간으로의 확장.** 평평한 시공간 작용 $S = \int(-\tfrac14 F^2)d^4x$ 는 곡선 시공간에서 $S = \int(-\tfrac14 F_{\mu\nu}F^{\mu\nu})\sqrt{-g}\,d^4x$ 로 수정되고, 지수를 $g_{\mu\nu}$ 로 올린다. 이 작용을 계량 $g_{\mu\nu}$ 로도 변분하면 전자기장의 에너지-운동량 텐서 $T^{\mu\nu}$ 가 나와, 아인슈타인 방정식의 우변이 된다 — SR에서 GR로의 다리.

이 경계들은 다음 레이어로의 표지다 — 홀극·비아벨은 표준모형·대통일(L3), 곡선 시공간은 일반상대성(L4), 양자 보정은 QED(L3)로 이어진다.

---

## 🧬 횡단 원리

이 문서의 핵심 — "대칭이 작용을 고르고, 작용의 변분이 동역학을 준다" — 는 Physis 전체를 관통하는 가장 깊은 원리다.

- **최소작용 원리(L0).** 입자든 장이든, 자연은 작용을 극값으로 만드는 경로를 택한다. $\mathcal{L} = -\tfrac14 F^2$ 는 이 원리의 전자기 사례이며, variational-principles(L0)의 핵심이다. 모든 기본 물리법칙이 작용에서 나온다.
- **뇌터 정리: 대칭 → 보존(L0).** 작용의 로런츠 불변 → 에너지·운동량 보존, $U(1)$ 게이지 불변 → 전하 보존. 모든 보존법칙이 작용의 대칭에서 *유도* 된다. 이는 symmetry-conservation(L0)의 정점이다.
- **게이지 원리(L3).** "국소 대칭이 상호작용을 강제한다"는 게이지 원리의 원형이 전자기다. $U(1)$ 게이지 불변을 요구하면 광자(와 그 결합)가 *필연적으로* 등장한다. 이 원리가 약력·강력·표준모형 전체를 낳는다.
- **유효장이론(L2, L3).** "대칭이 허용하는 모든 항을 차수별로 적는다"는 절차가 유효장이론의 골격이다. $-\tfrac14 F^2$ 는 최저 차수이고, 고차항(비선형)은 강한 장·고에너지에서 켜진다.

관통하는 원리: **무엇이 가능한 물리법칙인지는 대칭이 정하고, 그 법칙의 동역학은 작용의 변분이 준다.** 전자기는 이 원리의 가장 깨끗한 교과서적 사례다.

---

## 🪜 창발

이 작용은 위 레이어에서 현대 물리의 거의 전부로 창발한다.

- **양자전기역학(L3).** $\mathcal{L} = -\tfrac14 F^2 + \bar\psi(i\gamma^\mu D_\mu - m)\psi$ 의 양자화가 QED를 낳는다. 광자는 $A_\mu$ 게이지장의 양자, 공변 미분 $D_\mu = \partial_\mu - ieA_\mu$ 가 전자-광자 결합을 강제한다. 게이지 원리가 상호작용을 *유도* 한다.
- **표준모형과 게이지 통일(L3).** $-\tfrac14 F^{a}_{\mu\nu}F^{a\,\mu\nu}$ 를 $SU(3)\times SU(2)\times U(1)$ 로 일반화하면 표준모형 라그랑지안이 된다. 전자기 작용이 모든 기본 상호작용의 청사진이다.
- **일반상대성과의 결합(L4).** 곡선 시공간 작용 $\int(-\tfrac14 F^2)\sqrt{-g}\,d^4x$ 를 계량으로 변분하면 전자기장의 $T^{\mu\nu}$ 가 나와 시공간을 휘게 한다. 아인슈타인-맥스웰 이론(전하를 띤 블랙홀, 라이스너–노르드스트룀 해)으로 창발한다.
- **위상학과 우주론(L6).** 유사스칼라 항 $\theta\, F\tilde F$ (변분엔 기여 안 하지만)는 위상학적 효과(악시온, 강한 CP 문제, 천 수)를 낳고, 초기 우주의 게이지장 동역학으로 이어진다.

요약: 로런츠·게이지 불변이 골라낸 한 줄의 작용이, QED·표준모형·아인슈타인-맥스웰 이론·위상학적 물리로 펼쳐진다. 전자기 라그랑지안은 현대 이론물리의 씨앗 결정이다.

---

## 📐 예측·반증

이 문서의 주장은 검증 가능한 예측을 낳는다.

**예측 1.** 작용 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu} - A_\mu J^\mu$ 의 변분은 정확히 맥스웰 방정식을 준다 — 추가 항도, 빠진 항도 없이. **반증 조건:** 만약 자연이 이 작용에서 유도되는 것과 다른 전자기 방정식을 따른다면(예: $A_\mu$ 에 질량항 $m^2 A_\mu A^\mu$ 이 있어 광자가 질량을 가지면), 게이지 불변이 깨진다. 광자 질량 상한 실험($m_\gamma < 10^{-18}\,\mathrm{eV}$)이 이 작용 형식을 강하게 지지한다.

**예측 2.** 게이지 불변성은 전하 보존 $\partial_\mu J^\mu = 0$ 을 강제한다. **반증 조건:** 전하가 생성·소멸되는(보존되지 않는) 과정이 관측되면, $U(1)$ 게이지 불변(따라서 이 작용)이 틀렸다. 전하 보존은 가장 정밀하게 검증된 보존법칙 중 하나다(전자 붕괴 수명 $> 10^{26}$ 년).

**예측 3.** 자기 홀극은 이 작용 형식($F = dA$)에서 금지된다($\nabla\cdot\vec B = 0$). **적용역:** 이 작용은 홀극이 없는, 약한 장의, 평평한 시공간의 아벨 전자기에서 유효하다. 홀극·강한 장·비아벨·곡선 시공간에서는 작용을 확장해야 한다.

이 예측들의 적용역은 명시적으로 **아벨($U(1)$) · 약한 장 · 평평한 시공간 · 홀극 없음** 이다. 그 경계 밖에서는 비아벨 게이지 이론·QED·일반상대성이 이어받는다.

---

## 🤔 다음 질문

우리는 전자기 전체를 단 하나의 작용 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu} - A_\mu J^\mu$ 로 환원했고, 변분으로 맥스웰 방정식을, 정의로 비안키 항등식을, 게이지 불변으로 전하 보존을 유도했다. 이로써 Chapter 5 — 전자기와 상대성 — 가 완성된다. 전기와 자기는 하나의 텐서이고(01, 02), 상대성은 전자기에서 태어났으며(03), 전자기 전체는 하나의 공변·게이지 불변 작용에서 유도된다(04).

> **그러나 상대성의 가장 유명한 "역설"들 — 쌍둥이 역설, 사다리–헛간, 벨의 우주선 — 은 어떻게 해소되는가? 시간 지연과 동시성의 상대성이 일견 모순처럼 보일 때, 무엇이 그 모순을 푸는가?**

Chapter 5에서 우리는 전자기의 깊은 통일을 보았다. 다음 챕터에서는 상대성의 직관적 충격이 가장 첨예하게 드러나는 역설들로 간다. 다음 문서 **[쌍둥이 역설](../ch6-paradoxes-applications/01-twin-paradox.md)** 에서, 떠난 쌍둥이만 가속(관성계 전환)을 겪는다는 비대칭이 어떻게 "누가 덜 늙는가"를 결정하는지 — 세계선의 고유시간 길이로 — 정량적으로 푼다. 역설은 역설이 아니다.

---

🧩 **Principle** — 전자기장의 작용은 로런츠 불변·게이지 불변이라는 두 요구가 거의 유일하게 골라낸 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu} - A_\mu J^\mu$ 이다. $A_\mu$ 에 대한 변분(오일러–라그랑주)이 비균질 맥스웰 방정식 $\partial_\mu F^{\mu\nu} = J^\nu$ 를 주고, $F = dA$ 정의가 비안키 항등식(균질 맥스웰)을, 게이지 불변이 전하 보존 $\partial_\mu J^\mu = 0$ 을 자동으로 준다. 전자기 전체가 한 줄에서 유도된다.

🔬 **Boundary** — 이 작용은 자기 홀극 없음을 전제하고($F=dA \Rightarrow \nabla\cdot\vec B=0$), $A_\mu$ 에 2차인 선형(아벨) 이론이다. 강한 장에서는 QED의 비선형 보정(오일러–하이젠베르크), 비아벨 게이지에서는 자기상호작용 항, 곡선 시공간에서는 $\sqrt{-g}$ 인자가 필요하다(→ GR).

🪜 **Emergence** — 이 작용은 QED(공변 미분 $D_\mu$ 가 전자-광자 결합을 강제, L3), 표준모형($SU(3)\times SU(2)\times U(1)$ 일반화, L3), 아인슈타인-맥스웰 이론(전자기 $T^{\mu\nu}$ 가 시공간을 휨, L4), 위상학적 물리($\theta F\tilde F$, L6)로 창발한다. 뇌터 정리로 대칭이 보존법칙을 낳는 원리의 정점이다.

---

## 🤔 연습문제

### 문제 1 (기초)

라그랑지안 밀도 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu}$ 가 게이지 변환 $A_\mu \to A_\mu + \partial_\mu\chi$ 에서 불변임을 보여라. (즉 $F_{\mu\nu}$ 가 불변임을 보이면 충분하다.)

<details><summary>해설</summary>

게이지 변환 $A_\mu \to A'_\mu = A_\mu + \partial_\mu\chi$ 를 장텐서 정의에 대입한다:
$$
F'_{\mu\nu} = \partial_\mu A'_\nu - \partial_\nu A'_\mu = \partial_\mu(A_\nu + \partial_\nu\chi) - \partial_\nu(A_\mu + \partial_\mu\chi).
$$
전개하면:
$$
F'_{\mu\nu} = (\partial_\mu A_\nu - \partial_\nu A_\mu) + (\partial_\mu\partial_\nu\chi - \partial_\nu\partial_\mu\chi).
$$
첫 괄호는 원래 $F_{\mu\nu}$. 둘째 괄호는 미분의 교환성(부분미분이 순서에 무관, $\partial_\mu\partial_\nu = \partial_\nu\partial_\mu$)에 의해 **정확히 0**:
$$
\partial_\mu\partial_\nu\chi - \partial_\nu\partial_\mu\chi = 0.
$$
따라서
$$
F'_{\mu\nu} = F_{\mu\nu}.
$$
장텐서가 게이지 변환에서 불변이다. 그러므로 $F_{\mu\nu}F^{\mu\nu}$ 도, 라그랑지안 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu}$ 도 불변이다. 

**물리적 의미:** $A_\mu$ 는 게이지 자유도만큼 임의성이 있지만(같은 물리를 주는 무한히 많은 $A_\mu$), 관측 가능한 장 $\vec E$, $\vec B$ (즉 $F_{\mu\nu}$)는 유일하다. 게이지 불변성이 이 작용을 거의 유일하게 결정한 두 요구 중 하나다 — 만약 $m^2 A_\mu A^\mu$ 같은 질량항을 넣으면 게이지 불변이 깨지고, 그것이 광자의 질량 0을 강제하는 이유다. $\square$

</details>

### 문제 2 (심화)

자연단위에서 라그랑지안 $\mathcal{L} = -\tfrac14 F_{\mu\nu}F^{\mu\nu} - A_\mu J^\mu$ 의 오일러–라그랑주 방정식을 $A_\nu$ 에 대해 직접 계산하여 $\partial_\mu F^{\mu\nu} = J^\nu$ 를 유도하라. (핵심 단계: $\partial\mathcal{L}/\partial(\partial_\mu A_\nu) = -F^{\mu\nu}$ 를 보이는 것.)

<details><summary>해설</summary>

장이론의 오일러–라그랑주 방정식:
$$
\partial_\mu\frac{\partial\mathcal{L}}{\partial(\partial_\mu A_\nu)} - \frac{\partial\mathcal{L}}{\partial A_\nu} = 0.
$$

**① $\partial\mathcal{L}/\partial A_\nu$ 항.** $\mathcal{L}$ 에서 $A_\nu$ 가 미분 없이 들어가는 부분은 $-A_\mu J^\mu$ 뿐:
$$
\frac{\partial}{\partial A_\nu}(-A_\mu J^\mu) = -J^\nu.
$$

**② $\partial\mathcal{L}/\partial(\partial_\mu A_\nu)$ 항.** $F^2$ 부분을 다룬다. $F_{\alpha\beta}F^{\alpha\beta}$ 에서 $F_{\alpha\beta} = \partial_\alpha A_\beta - \partial_\beta A_\alpha$ 이므로
$$
\frac{\partial F_{\alpha\beta}}{\partial(\partial_\mu A_\nu)} = \delta^\mu_\alpha\delta^\nu_\beta - \delta^\nu_\alpha\delta^\mu_\beta.
$$
연쇄법칙:
$$
\frac{\partial}{\partial(\partial_\mu A_\nu)}\Big(-\frac14 F_{\alpha\beta}F^{\alpha\beta}\Big) = -\frac14\cdot 2 F^{\alpha\beta}\frac{\partial F_{\alpha\beta}}{\partial(\partial_\mu A_\nu)} = -\frac12 F^{\alpha\beta}(\delta^\mu_\alpha\delta^\nu_\beta - \delta^\nu_\alpha\delta^\mu_\beta).
$$
델타를 수축하면:
$$
= -\frac12(F^{\mu\nu} - F^{\nu\mu}) = -\frac12(F^{\mu\nu} + F^{\mu\nu}) = -F^{\mu\nu},
$$
($F^{\nu\mu} = -F^{\mu\nu}$ 반대칭 사용). 따라서
$$
\frac{\partial\mathcal{L}}{\partial(\partial_\mu A_\nu)} = -F^{\mu\nu}.
$$

**③ 결합.** 오일러–라그랑주에 대입:
$$
\partial_\mu(-F^{\mu\nu}) - (-J^\nu) = 0 \;\Longrightarrow\; -\partial_\mu F^{\mu\nu} + J^\nu = 0 \;\Longrightarrow\; \partial_\mu F^{\mu\nu} = J^\nu.
$$
비균질 맥스웰 방정식이 유도되었다. $\nu=0$ 은 가우스 법칙, $\nu=i$ 는 앙페르–맥스웰 법칙이다. **핵심은 $F$ 의 반대칭성이 두 델타 항을 합쳐 깔끔한 $-F^{\mu\nu}$ 를 만든 것** — 반대칭 텐서 구조가 변분을 우아하게 닫는다. $\square$

</details>

### 문제 3 (논문 비평)

"게이지 원리(gauge principle)" — 국소 대칭을 요구하면 상호작용(게이지장)이 *필연적으로* 등장한다는 발상 — 은 양–밀스 이래 입자물리의 핵심 방법론이 되었다. 하지만 일부 비평가는 "게이지 자유도는 물리적 실재가 없는 수학적 중복이며, $\vec E$, $\vec B$ 만이 실재"라고 주장한다. 아로노프–봄 효과를 포함해, 게이지장 $A_\mu$ 의 물리적 지위를 비평적으로 논하라.

<details><summary>해설</summary>

핵심 쟁점: **$A_\mu$ 는 물리적 실재인가, 아니면 $\vec E$, $\vec B$ 를 편하게 계산하기 위한 수학적 도구인가?**

**입장 1 — "$A_\mu$ 는 중복이다."** $A_\mu \to A_\mu + \partial_\mu\chi$ 가 같은 $\vec E$, $\vec B$ 를 주므로, $A_\mu$ 에는 임의의 게이지 자유도가 있다. 관측 가능한 것은 $\vec E$, $\vec B$ (즉 $F_{\mu\nu}$)뿐이니, $A_\mu$ 는 "실재의 잉여 기술"이라는 주장. 고전 전자기에서는 이 입장이 상당히 옹호된다.

**입장 2 — "$A_\mu$ 는 근본이다."** 양자역학에서 상황이 바뀐다. **아로노프–봄 효과(1959):** 솔레노이드 바깥에서 $\vec B = 0$ 이지만 $\vec A \neq 0$ 인 영역을 지나는 전자의 간섭 무늬가, 솔레노이드 내부 자기선속 $\Phi = \oint\vec A\cdot d\vec\ell$ 에 의존해 이동한다. 즉 **$\vec E = \vec B = 0$ 인 곳에서도 $A_\mu$ 가 물리적 효과(위상 이동)를 낳는다.** 전자는 장이 0인 영역을 지나면서도 퍼텐셜을 "느낀다". 이는 $A_\mu$ 가 단순 수학 도구가 아님을 강하게 시사한다.

**비평적 종합.**
1. **올바른 진술: 게이지 *불변* 량이 실재다.** $A_\mu$ 자체는 게이지 의존적이지만, 게이지 불변 조합 — 폐곡선을 따른 위상 $\exp(ie\oint A_\mu dx^\mu)$ (윌슨 루프) — 은 물리적이다. 아로노프–봄이 측정하는 것이 바로 이것이다. "$A_\mu$ 가 실재"도 "$\vec E,\vec B$ 만 실재"도 둘 다 부정확하다 — **게이지 불변 범함수가 실재** 다.
2. **게이지 원리의 생산성.** "국소 $U(1)$ 대칭 → 광자, 국소 $SU(3)$ → 글루온"의 도출은 단순한 재포장이 아니라 *예측력* 을 가진다. 게이지장의 존재·결합 형태·질량 0이 대칭에서 강제된다. 이 방법론이 표준모형 전체를 낳았다는 사실이 게이지장의 깊은 실재성을 옹호한다.
3. **위상학적 관점.** 게이지장은 올다발(fiber bundle)의 접속(connection)이고, $F = dA$ 는 곡률이다. 아로노프–봄 위상은 접속의 홀로노미(holonomy)다 — 순수 수학적 중복이 아니라 시공간 위 게이지 다발의 기하학적 실재.

**결론:** "게이지장은 잉여"라는 비평은 *고전·국소* 수준에서만 부분적으로 옳다. 양자·위상학적 수준에서 게이지 불변 범함수($\oint A\cdot dx$)는 명백히 물리적이다. 가장 정확한 진술은 — $A_\mu$ 의 *국소 값* 은 게이지 의존적(비물리)이지만, 그로부터 만든 *게이지 불변 범함수* 는 실재이며, 게이지 원리는 이 실재 구조에서 모든 기본 상호작용을 유도하는 가장 강력한 방법론이다. 라그랑지안 $-\tfrac14 F^2$ 의 게이지 불변성은 단순한 수학적 편의가 아니라, 자연의 깊은 조직 원리다. $\square$

</details>

---
<div align="center">

[◀ 이전: 상대성은 전자기에서 태어났다](./03-born-from-electromagnetism.md) · [📚 README](../README.md) · [다음: 쌍둥이 역설 ▶](../ch6-paradoxes-applications/01-twin-paradox.md)

</div>
