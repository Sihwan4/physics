# Lecture Collection | Special Relativity (Stanford)

- **강의 링크:** [YouTube Playlist - Special Relativity](https://www.youtube.com/playlist?list=PLD9DDFBDC338226CA)
- **강사:** Leonard Susskind (Stanford Continuing Studies Program)
- **강의 개요:** 알베르트 아인슈타인의 1905년 논문 「움직이는 물체의 전기동역학에 대하여」에서 출발하여, 특수 상대성 이론의 기초(로렌츠 변환, 시공간 간격, 4-벡터, $E=mc^2$)부터 고전 장론(스칼라장, 클라인-고든 방정식, 텐서 표기법)과 고전 전자기학(게이지 불변성, 맥스웰 방정식, 전자기파, 포인팅 벡터 및 에너지-운동량 텐서)까지 폭넓게 다루는 총 10강 완결 시리즈.
- **강의 목차 (Lecture 1~10):**
  - **Part 1. 특수 상대성 이론과 입자 역학 (L1~L3):** 로렌츠 변환, 동시성의 상대성, 고유 시간, 속도 덧셈, 4-벡터, 상대론적 라그랑지안 및 $E=mc^2$
  - **Part 2. 고전 장론과 텐서 표기법 (L4~L6):** 스칼라장과 파동 방정식, 작용-반작용, 민코프스키 계량과 아인슈타인 합 규칙, 클라인-고든 방정식, 전자기장 텐서와 로렌츠 힘
  - **Part 3. 전자기학, 게이지 불변성, 보존 법칙 (L7~L10):** 게이지 불변성, 전자기장의 로렌츠 변환, 맥스웰 방정식과 비앙키 항등식, 전자기 평면파, 포인팅 벡터와 에너지-운동량 텐서($T_{\mu\nu}$)
- **관련 도서:** *The Theoretical Minimum* (http://www.theoreticalminimumbook.com/)

---

## Lecture 1: 특수 상대성 이론의 기초와 로렌츠 변환

### 1. 강의 소개 및 기준계 (Reference Frame)
- 고전역학(라그랑지안, 해밀토니안, 최소작용의 원리)과 양자역학의 기초를 마친 후, 다시 고전물리학의 상대론적 영역(특수 상대성 이론 및 고전 전자기학)으로 진입.
- **기준계(Reference Frame):** 공간 좌표 $(x, y, z)$와 시간 좌표 $t$로 구성된 좌표계.
- **관성 기준계(Inertial Reference Frame):** 뉴턴의 운동 법칙(힘이 작용하지 않는 입자가 등속 운동함)이 성립하는 기준계. 관성 기준계에 대해 등속 직선 운동하는 모든 기준계 역시 관성 기준계.

### 2. 상대성 원리와 광속 불변의 원리
- **갈릴레이의 상대성 원리:** 모든 관성 기준계에서 물리 법칙은 동일하다. (예: 일정한 속도로 달리는 기차 안에서 저글링을 해도 정지 상태와 동일함)
- **아인슈타인의 추가 가설 (광속 불변):** 빛의 속도 $c$($\approx 3 \times 10^8\text{ m/s}$)가 일정하다는 것 역시 하나의 물리 법칙이므로, 모든 관성 기준계에서 빛의 속도는 동일하게 측정된다.
- **갈릴레이 변환의 모순:**
  - 기존 변환식: $x' = x - vt$, $t' = t$
  - 정지 좌표계에서 $x = ct$로 진행하는 빛을 속도 $v$로 움직이는 좌표계에서 보면 $x' = (c - v)t'$가 되어 광속이 변하는 모순 발생.

### 3. 동시성의 상대성 (Relativity of Simultaneity)
- 뉴턴 역학의 절대 시간 가정을 폐기하고, 아인슈타인의 방식(중앙에서 두 빛의 도달 여부를 확인)으로 시계를 동기화(Synchronize)함.
- 자연 단위계($c = 1$, 시간은 초·거리는 광초)를 사용하면 빛의 궤적은 시공간 도표에서 $45^\circ$ 직선($x = \pm t$)이 됨.
- 속도 $v$로 움직이는 관찰자의 공간축($x'=0$)은 $x = vt$이고, 동기화된 동시선($t'=0$)은 $t = vx$로 기울어짐.
- 즉, 한 기준계에서 동시에 일어난 사건은 다른 관성 기준계에서는 동시가 아님.

### 4. 로렌츠 변환 (Lorentz Transformations)
- 두 관성 기준계의 대칭성과 광속 불변 조건을 결합하여 변환식을 유도함.
- **자연 단위계 ($c = 1$):**
  $$x' = \frac{x - vt}{\sqrt{1 - v^2}}, \quad t' = \frac{t - vx}{\sqrt{1 - v^2}}, \quad y' = y, \quad z' = z$$
- **일반 단위계 ($c$ 복원):**
  $$x' = \frac{x - vt}{\sqrt{1 - v^2/c^2}}, \quad t' = \frac{t - (v/c^2)x}{\sqrt{1 - v^2/c^2}}$$
- 속도가 빛보다 매우 느릴 때($v \ll c$)는 갈릴레이 변환($x' = x - vt, t' = t$)으로 근사됨.

### 5. 길이 수축과 시간 지연
- **길이 수축 (Length Contraction):** 정지한 막대를 움직이는 관찰자가 자신의 동시($t'=0$)에 양끝을 측정하면 $\sqrt{1 - v^2}$ 배로 짧아져 보임. 반대로 움직이는 막대를 정지 관찰자가 측정해도 동일하게 짧아져 보임.
- **시간 지연 (Time Dilation):** 움직이는 시계의 시간 간격($t' = 1$)을 정지 좌표계에서 측정하면 $t = \frac{1}{\sqrt{1 - v^2}}$로 더 길게 측정됨(움직이는 시계가 느리게 감).
- **쌍둥이 역설 (Twin Paradox):** 지구에 남은 쌍둥이와 우주선을 타고 갔다 돌아온 쌍둥이의 비대칭성은 우주선이 방향을 바꿀 때 가속도(비관성계)를 겪기 때문.

### 6. 시공간 불변량과 고유 시간 (Proper Time)
- 유클리드 공간의 회전 불변량($x^2 + y^2$)과 유사하게, 로렌츠 변환에서의 불변량은 **시공간 간격(Spacetime Interval)**&#8203;임.
  $$\tau^2 = t^2 - x^2 = t'^2 - x'^2 \quad (\text{일반 단위계: } \tau^2 = t^2 - x^2/c^2)$$
- **시간꼴(Timelike):** $t^2 - x^2 > 0$. 두 사건을 입자의 이동이나 신호로 연결 가능. 이때 $\sqrt{t^2 - x^2}$는 **고유 시간(Proper Time)**.
- **공간꼴(Spacelike):** $x^2 - t^2 > 0$. 빛보다 빨라야 연결 가능하므로 인과관계 없음. 이때 $\sqrt{x^2 - t^2}$는 **고유 거리(Proper Distance)**.
- **빛꼴(Lightlike):** $t^2 - x^2 = 0$. 빛의 궤적으로 연결되는 두 사건(고유 시간 = 0).

---

## Lecture 2: 속도 덧셈, 빛 원뿔, 4-벡터

### 1. 로렌츠 변환 복습 및 역변환
- 기차(속도 $v$)와 역의 정지 관찰자 사이의 변환 및 역변환($v \to -v$) 확인.
  $$x = \frac{x' + vt'}{\sqrt{1 - v^2}}, \quad t = \frac{t' + vx'}{\sqrt{1 - v^2}}$$

### 2. 상대론적 속도 덧셈 (Velocity Addition)
- 정지 관찰자 기준 기차의 속도가 $v$, 기차 안의 관찰자 기준 장난감 차의 속도가 $u$일 때, 정지 관찰자가 보는 장난감 차의 속도 $w$를 구함.
- $x'' = x'(x,t) - u t'(x,t)$ 관계를 통해 $x'' = 0$ 조건을 풀면 다음과 같음.
- **자연 단위계 ($c = 1$):**
  $$w = \frac{u + v}{1 + uv}$$
- **일반 단위계 ($c$ 복원):**
  $$w = \frac{u + v}{1 + uv/c^2}$$
- **특징:**
  - $u, v \ll c$이면 뉴턴 역학의 $w \approx u + v$로 근사.
  - $u = 0.9c, v = 0.9c$여도 $w = \frac{1.8}{1.81}c < c$로 절대 광속을 넘지 못함.
  - $u = c$ (빛)이면 어떤 $v$를 더해도 $w = c$가 유지됨.

### 3. 3차원 공간과 빛 원뿔 (Light Cone)
- $y, z$ 좌표를 포함한 4차원 시공간에서의 고유 시간 불변량:
  $$\tau^2 = t^2 - x^2 - y^2 - z^2$$
- 빛의 궤적은 $t^2 - x^2 - y^2 - z^2 = 0$을 만족하며, 시공간 도표에서 원점을 꼭짓점으로 하는 원뿔 형태를 이룸.
  - **미래 빛 원뿔 (Future Light Cone):** 원점에서 출발한 빛이 도달할 수 있는 모든 사건.
  - **과거 빛 원뿔 (Past Light Cone):** 원점으로 빛을 보낼 수 있는 모든 사건.

### 4. 4-벡터 (Four-Vector) 표기법
- 시공간 좌표를 하나의 4-벡터 $x^\mu$ ($\mu = 0, 1, 2, 3$)로 표기함.
  - $x^0 = t$ (시간 성분)
  - $x^1 = x, \ x^2 = y, \ x^3 = z$ (공간 성분, 공간만 지칭할 때는 $x^i$로 표기)
- 로렌츠 변환은 4-벡터에 작용하는 선형 변환(행렬 곱)으로 표현 가능.

### 5. 4-속도 (Four-Velocity)
- 궤적 위의 미소 변위 $\Delta x^\mu$를 좌표 시간 $\Delta t$가 아닌 로렌츠 불변량인 고유 시간 $\Delta \tau$로 나눈 벡터:
  $$u^\mu = \frac{dx^\mu}{d\tau}$$
- 다음 시간(Lecture 3)의 입자 동역학(운동량, 에너지, $E=mc^2$)을 위한 도입부로 마무리.

---

## Lecture 3: 상대론적 입자 역학과 $E=mc^2$

### 1. 수학적 도구: 이항 전개 (Binomial Theorem)
- 비상대론적 극한($v \ll c$)을 확인하기 위해 작은 $\epsilon$에 대한 전개식을 정리.
  $$(1 + \epsilon)^p \approx 1 + p\epsilon + \frac{p(p-1)}{2}\epsilon^2 + \cdots$$
- 주요 근사식:
  $$\sqrt{1 - v^2} \approx 1 - \frac{1}{2}v^2, \qquad \frac{1}{\sqrt{1 - v^2}} \approx 1 + \frac{1}{2}v^2$$

### 2. 세계선과 4-속도의 성분
- 입자의 시공간 궤적을 **세계선(World Line)**&#8203;이라 하며, 질량이 있는 입자는 항상 시간꼴(Timelike) 궤적을 따름.
- $d\tau = dt\sqrt{1 - v^2}$ 관계를 이용해 4-속도 $u^\mu$와 일반 속도 $v_i = dx_i/dt$의 관계를 도출:
  $$u^0 = \frac{dt}{d\tau} = \frac{1}{\sqrt{1 - v^2}}, \qquad u^i = \frac{dx^i}{d\tau} = \frac{v^i}{\sqrt{1 - v^2}}$$
- 4-속도의 불변 크기 관계:
  $$(u^0)^2 - \vec{u}^2 = 1$$

### 3. 최소작용의 원리와 자유 입자의 라그랑지안
- 모든 관성 기준계에서 동일한 물리 법칙을 얻기 위해, **작용(Action)**&#8203;을 로렌츠 불변량인 고유 시간 $\tau$의 적분으로 정의.
  $$S = -m \int d\tau = -m \int \sqrt{1 - v^2}\, dt$$
- 따라서 상대론적 자유 입자의 **라그랑지안(Lagrangian)**&#8203;은 다음과 같음 (앞의 $-m$은 비상대론적 극한을 맞추기 위한 관례):
  $$L = -m\sqrt{1 - v^2} = -m\sqrt{1 - (\dot{x}^2 + \dot{y}^2 + \dot{z}^2)}$$
- 저속 근사($v \ll 1$): $L \approx -m + \frac{1}{2}mv^2$. 상수항($-m$)은 운동 방정식에 영향을 주지 않으므로 고전역학의 자유 입자 라그랑지안($\frac{1}{2}mv^2$)과 일치함.

### 4. 상대론적 운동량과 에너지 ($E = mc^2$)
- **운동량 ($p_i$):** 라그랑지안 정의 $p_i = \frac{\partial L}{\partial \dot{x}_i}$ 적용.
  $$p_i = \frac{m v_i}{\sqrt{1 - v^2}} = m u_i$$
  *(참고: 현대 물리학에서는 '정지 질량'이라는 표현 대신 입자 고유의 불변값인 $m$을 그냥 '질량'이라 부름.)*
- **에너지 (해밀토니안 $H$):** $H = \sum p_i \dot{x}_i - L$ 적용.
  $$E = H = \frac{m}{\sqrt{1 - v^2}} = m u^0$$
- **4-운동량(Four-Momentum):** 에너지와 운동량은 하나의 4-벡터 $p^\mu = (E, \vec{p}) = m u^\mu$를 이루며, 에너지·운동량 보존 법칙은 4-운동량 보존 법칙으로 통합됨.
- **저속 근사 및 $E=mc^2$:**
  $$E = \frac{m}{\sqrt{1 - v^2/c^2}} \approx m c^2 + \frac{1}{2}mv^2$$
  속도가 0일 때 입자가 가지는 정지 에너지가 바로 $E = mc^2$임. 속도가 $c$에 가까워지면 에너지와 운동량이 무한대로 발산하므로 질량이 있는 입자는 광속에 도달할 수 없음.

### 5. 에너지-운동량 관계식과 질량 없는 입자 (광자)
- $(u^0)^2 - \vec{u}^2 = 1$ 양변에 $m^2$을 곱하여 에너지-운동량 관계식을 얻음:
  $$E^2 - p^2 = m^2 \quad (\text{일반 단위계: } E = \sqrt{p^2c^2 + m^2c^4})$$
- **질량이 0인 입자 ($m = 0$, 광자 등):**
  - 속도 공식($0/0$) 대신 에너지-운동량 관계식을 사용하면 $E = pc$가 됨.
- **예제: 포지트로늄(Positronium)의 붕괴:**
  - 정지한 포지트로늄(질량 $m$)이 두 개의 광자(질량 0)로 붕괴하는 과정.
  - 운동량 보존: 두 광자는 정반대 방향으로 같은 크기의 운동량($p, -p$)을 가지고 방출됨.
  - 에너지 보존: $mc^2 = 2pc \implies p = \frac{mc}{2}$.
  - 각 입자의 질량 합은 보존되지 않지만, **총 에너지와 총 운동량은 보존**됨을 보여주는 대표적 사례.

## Lecture 4: 고전 장론(Field Theory)의 기초와 스칼라장

### 1. 장(Field)의 개념과 분류
- **시공간(Spacetime):** 물리적 세계는 항상 1개의 시간 좌표($t$)와 여러 개의 공간 좌표($x_i$)로 구성됨. 우리 세계는 3+1차원(공간 3차원, 시간 1차원).
- **장(Field):** 공간과 시간에 따라 값이 변하는 측정 가능한 물리량.
  - **스칼라장(Scalar Field):** 크기만 있고 방향이 없는 단일 성분의 장 (예: 온도 $T(x,t)$, 본 강의의 $\phi(x,t)$).
  - **벡터장(Vector Field):** 크기와 방향(성분)을 가지는 장 (예: 풍속, 전기장, 자기장). 상대성 이론에서는 4성분을 가짐.

### 2. 입자 역학에서 장론으로의 일반화
- **0+1차원 장론으로서의 입자:** 공간 차원이 0차원(점)이고 시간 차원만 있는 세계에서 시간의 함수 $\phi(t)$를 다루는 것이 곧 일반 입자 역학($L = \frac{m}{2}\dot{\phi}^2 - V(\phi)$)과 수학적으로 동일함.
- **최소작용의 원리 일반화:**
  - 입자 역학: 시간 구간 $[A, B]$ 양끝을 고정하고 작용 $S = \int L(\phi, \dot{\phi})\,dt$를 최소화.
  - 장론: 시공간 영역의 **경계(Boundary)**&#8203;에서 장 $\phi$의 값을 고정하고, 시공간 전체에 대한 **라그랑지안 밀도(Lagrangian Density)** $\mathcal{L}$의 적분을 최소화함.
    $$S = \int d^4x \, \mathcal{L}\left(\phi, \frac{\partial \phi}{\partial x^\mu}\right) \quad (d^4x = dt\,dx\,dy\,dz)$$

### 3. 장에 대한 오일러-라그랑주 방정식
- 시공간 격자점마다 장의 변분을 0으로 놓아 유도한 다차원 오일러-라그랑주 방정식:
  $$\frac{\partial}{\partial x^\mu}\left(\frac{\partial \mathcal{L}}{\partial (\partial_\mu \phi)}\right) - \frac{\partial \mathcal{L}}{\partial \phi} = 0$$
  *(여기서 $\partial_\mu \phi = \frac{\partial \phi}{\partial x^\mu}$이며, $\mu$는 시간 및 공간 모든 방향에 대해 합함.)*

### 4. 스칼라장 라그랑지안과 파동 방정식
- **로렌츠 불변성 조건:** 모든 관성 기준계에서 동일한 물리 법칙을 얻기 위해 라그랑지안 밀도 $\mathcal{L}$은 반드시 로렌츠 **스칼라(불변량)**&#8203;여야 함.
- 스칼라장 $\phi$와 그 미분 $\partial_\mu \phi$(4-벡터)로부터 만들 수 있는 가장 기본적인 로렌츠 스칼라 항:
  $$\mathcal{L} = \frac{1}{2}\left[ \left(\frac{\partial \phi}{\partial t}\right)^2 - \left(\frac{\partial \phi}{\partial x}\right)^2 - \left(\frac{\partial \phi}{\partial y}\right)^2 - \left(\frac{\partial \phi}{\partial z}\right)^2 \right] - V(\phi)$$
- **파동 방정식 유도 ($V(\phi) = 0$):**
  $$\frac{1}{c^2}\frac{\partial^2 \phi}{\partial t^2} - \left(\frac{\partial^2 \phi}{\partial x^2} + \frac{\partial^2 \phi}{\partial y^2} + \frac{\partial^2 \phi}{\partial z^2}\right) = 0$$
- **퍼텐셜 항 추가 ($V(\phi) = \frac{1}{2}\mu^2 \phi^2$):**
  - 조화 진동자의 스프링 상수에 해당하는 $\mu^2$ 항이 추가되면 우변(또는 좌변)에 $+\mu^2 \phi$ 항이 붙는 선형 파동 방정식이 됨.

### 5. 스칼라장과 입자의 상호작용 (힉스 메커니즘 비유)
- 기존 자유 입자 작용 $S = -m \int d\tau$에 로렌츠 불변인 스칼라장 $\phi$를 가장 단순하게 결합:
  $$S = -\int (m + \phi)\, d\tau = -\int (m + \phi(x,t))\sqrt{1 - \dot{x}^2}\,dt$$
- 만약 스칼라장 $\phi$가 공간에서 0이 아닌 일정한 상수 값을 가진다면, 입자의 질량이 $m$에서 $m + \phi$로 바뀐 것과 완전히 동일하게 행동함.
- 자연계에서 이러한 스칼라장에 가장 가까운 것이 **힉스 장(Higgs Field)**&#8203;이며, 입자가 힉스 장과 결합해 질량을 얻는 원리와 밀접하게 연결됨.

---

## Lecture 5: 장과 입자의 상호작용, 텐서 표기법, 클라인-고든 방정식

### 1. 상대론적 도플러 효과 (질문 답변)
- 시공간 도표에서 속도 $v$로 움직이는 관찰자의 동시선($t'=vx$)과 광선의 파마루($x=t$, $x=t+1$)의 교점을 로렌츠 변환으로 구함.
- **빛과 같은 방향으로 이동 시 (파장이 길어짐):**
  $$\lambda' = \lambda \sqrt{\frac{1+v}{1-v}} = \lambda \sqrt{\frac{c+v}{c-v}}$$
- **빛과 반대 방향으로 이동 시 (파장이 짧아짐):** $v \to -v$ 치환하여 $\lambda \sqrt{\frac{c-v}{c+v}}$.

### 2. 작용-반작용: 입자가 장에 미치는 영향
- 장이 입자에 영향을 준다면($\mathcal{L}$에 둘의 결합항 존재), 입자 역시 반드시 장의 운동 방정식에 영향을 주어야 함.
- **비상대론적 극한에서의 결합항:**
  $$L_{\text{particle}} = -mc^2 - g\phi \sqrt{1 - \dot{x}^2/c^2} \approx \frac{1}{2}m\dot{x}^2 - g\phi(x,t)$$
  여기서 $g$는 결합 상수(전자기학의 전하량에 해당)이며, $g\phi$는 퍼텐셜 에너지 역할을 함.
- **디랙 델타 함수($\delta^3(\vec{x})$)를 이용한 전체 작용 통합:**
  - 원점($\vec{x}=0$)에 정지한 입자의 세계선 적분을 전체 시공간 적분으로 바꾸기 위해 디랙 델타 함수를 도입.
  $$S = \int d^4x \left[ \frac{1}{2}(\partial_t \phi)^2 - \frac{1}{2}(\nabla \phi)^2 - g\,\delta^3(\vec{x})\phi(x,t) \right]$$
- **장 방정식 유도:**
  $$\frac{\partial^2 \phi}{\partial t^2} - \nabla^2 \phi = -g\,\delta^3(\vec{x})$$
  - 시간에 무관한 정적(Static) 해를 찾으면 **푸아송 방정식(Poisson's Equation)**($\nabla^2 \phi = g\,\delta^3(\vec{x})$)이 되며, 입자가 장의 **원천(Source)**&#8203;으로 작용함을 보여줌.

### 3. 민코프스키 계량과 아인슈타인 합 규칙
- **계량 텐서 (Metric Tensor) $\eta_{\mu\nu}$:**
  $$\eta_{\mu\nu} = \begin{pmatrix} -1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}$$
- **반변(위 첨자) / 공변(아래 첨자) 벡터:**
  - 위 첨자 $A^\mu = (A^0, A^x, A^y, A^z)$
  - 아래 첨자 $A_\mu = \eta_{\mu\nu} A^\nu = (-A^0, A^x, A^y, A^z)$ (시간 성분의 부호만 반전)
- **아인슈타인 합 규칙(Summation Convention):** 같은 지표가 위·아래에 한 번씩 반복되면 합 기호($\sum$) 없이 자동으로 더함.
  $$A_\mu B^\mu = -A^0 B^0 + A^x B^x + A^y B^y + A^z B^z \quad (\text{로렌츠 스칼라})$$
- **미분 연산자:** $\partial_\mu \equiv \frac{\partial}{\partial x^\mu}$는 공변(아래 첨자) 4-벡터처럼 변환함. 이를 이용해 스칼라장 라그랑지안을 간결하게 표기 가능:
  $$\mathcal{L} = -\frac{1}{2} \partial_\mu \phi \, \partial^\mu \phi$$

### 4. 클라인-고든 방정식 (Klein-Gordon Equation)
- 조화 진동자형 퍼텐셜($\frac{1}{2}\mu^2\phi^2$)을 포함한 스칼라장의 운동 방정식:
  $$\frac{\partial^2 \phi}{\partial t^2} - \nabla^2 \phi + \mu^2 \phi = 0$$
- **평면파 해:** 복소 지수함수 $\phi(x,t) = e^{-i(\omega t - \vec{k}\cdot\vec{x})}$ (최종적으로는 실수부·허수부인 $\cos, \sin$ 해를 사용)를 대입하면 **분산 관계식**&#8203;을 얻음:
  $$-\omega^2 + k_x^2 + k_y^2 + k_z^2 + \mu^2 = 0 \implies \omega = \pm\sqrt{k^2 + \mu^2}$$
- 양자역학에서 질량 $m$, 에너지 $E=\omega$, 운동량 $p=k$인 상대론적 입자 관계식($E = \sqrt{p^2 + m^2}$)의 고전 장론 버전임.

---

## Lecture 6: 텐서 표기법, 전자기장, 로렌츠 힘의 법칙

### 1. 로렌츠 변환 행렬과 텐서(Tensor)
- **행렬 형태의 로렌츠 변환:** $A'^\mu = L^\mu_{\ \nu} A^\nu$ (공간 회전 역시 시간 성분을 바꾸지 않는 로렌츠 변환의 일종으로 포함).
- **텐서의 정의:** 각 지표마다 로렌츠 변환 행렬 $L$이 작용하여 변환하는 다중 지표 객체.
  - 랭크 0 텐서: 스칼라 (지표 없음)
  - 랭크 1 텐서: 4-벡터 (지표 1개)
  - 랭크 2 텐서: $T'^{\mu\nu} = L^\mu_{\ \sigma} L^\nu_{\ \tau} T^{\sigma\tau}$ (성분 16개)
- **대칭 / 반대칭 텐서:**
  - 대칭(Symmetric): $T^{\mu\nu} = T^{\nu\mu}$
  - 반대칭(Antisymmetric): $F^{\mu\nu} = -F^{\nu\mu}$ (대각 성분은 모두 0).
- **전자기장 텐서($F^{\mu\nu}$):** 전기장($\vec{E}$)과 자기장($\vec{B}$)은 독립적인 것이 아니라 하나의 4차원 반대칭 텐서로 통합됨.
  $$F^{\mu\nu} = \begin{pmatrix} 0 & -E_1 & -E_2 & -E_3 \\ E_1 & 0 & -B_3 & B_2 \\ E_2 & B_3 & 0 & -B_1 \\ E_3 & -B_2 & B_1 & 0 \end{pmatrix}$$

### 2. 전자기장 속 하전 입자의 작용과 라그랑지안
- 전자기 상호작용의 기본 장은 4-벡터 퍼텐셜 $A_\mu(x,t) = (A_0, A_x, A_y, A_z)$.
- 미소 변위 $dx^\mu$와 $A_\mu$를 축약(Contract)하여 로렌츠 불변인 작용 항을 구성 ($e$는 전하량):
  $$S = -m \int d\tau - e \int A_\mu(x)\,dx^\mu$$
- 좌표 시간 $t$에 대한 적분으로 변환하여 **라그랑지안**을 식별:
  $$L = -m\sqrt{1 - \dot{x}^2} - e A_0(x,t) - e \dot{x}_m A_m(x,t) \quad (m = 1, 2, 3)$$

### 3. 오일러-라그랑주 방정식과 로렌츠 힘의 법칙
- 위 라그랑지안에 대해 오일러-라그랑주 방정식($\frac{d}{dt}\frac{\partial L}{\partial \dot{x}_m} = \frac{\partial L}{\partial x_m}$)을 계산:
  $$\frac{d}{dt}\left(\frac{m \dot{x}_m}{\sqrt{1-\dot{x}^2}}\right) = e\left(\frac{\partial A_m}{\partial x_0} - \frac{\partial A_0}{\partial x_m}\right) + e \dot{x}_n \left(\frac{\partial A_m}{\partial x_n} - \frac{\partial A_n}{\partial x_m}\right)$$
- 우변의 첫 번째 항(속도 무관)이 **전기장 힘($e\vec{E}$)**, 두 번째 항(속도 비례, 회전/curl 구조)이 **자기장 힘($e\vec{v}\times\vec{B}$)**&#8203;에 해당함.
- **명백하게 로렌츠 불변인 4-벡터 형태:** 양변에 $\frac{dt}{d\tau}$를 곱해 고유 시간 $\tau$로 정리하면 단일 텐서 방정식이 됨.
  $$m\frac{d^2 x^\mu}{d\tau^2} = e\left(\frac{\partial A^\mu}{\partial x_\nu} - \frac{\partial A^\nu}{\partial x_\mu}\right)\frac{dx_\nu}{d\tau}$$
  - 공간 성분($\mu=1,2,3$): 운동량 변화율 = 로렌츠 힘 ($d\vec{p}/dt = \vec{F}$).
  - 시간 성분($\mu=0$): 에너지 변화율 = 일률 ($dE/dt = \vec{F}\cdot\vec{v}$).

### 4. 현대 물리학의 3가지 근본 원리 (요약)
1. **국소성(Locality):** 장이나 입자의 변화는 오직 인접한 시공간 지점의 장과 그 미분값에만 의존함 (작용이 시공간에 대한 국소 라그랑지안 밀도의 적분 형태로 표현됨).
2. **로렌츠 불변성(Lorentz Invariance):** 라그랑지안은 반드시 스칼라로 구성되어 모든 관성 기준계에서 동일한 물리 법칙을 주어야 함.
3. **게이지 불변성(Gauge Invariance):** 다음 강의(Lecture 7)에서 다룰 핵심 대칭성.

## Lecture 7: 게이지 불변성(Gauge Invariance)과 현대 물리학의 원리

### 1. 첨자 표기법 복습 및 현대 물리학의 4가지 근본 원리
- **첨자 규칙:** 좌표 $x^\mu$와 미소 변위 $dx^\mu$는 위 첨자(반변), 편미분 연산자 $\partial_\mu = \frac{\partial}{\partial x^\mu}$는 아래 첨자(공변). 위·아래 같은 지표가 반복되면 자동으로 합하며(아인슈타인 합 규칙), 아래 첨자는 시간 성분의 부호만 반전시킨 것($A_0 = -A^0, A_i = A^i$).
- **이론물리학의 4가지 핵심 원리:**
  1. **작용 원리(Action Principle):** 모든 물리 법칙은 작용 $S$를 정류화(최소화)하는 오일러-라그랑주 방정식으로 유도됨. 이는 시간·공간 병진 대칭성에 따른 에너지·운동량 보존 법칙을 보장함.
  2. **국소성(Locality):** 작용이 시공간에 대한 국소적 라그랑지안 밀도(장과 그 1차 미분만의 함수)의 적분 형태로 주어짐. 물리적 영향은 즉각적으로 인접한 지점에만 미치며, 운동 방정식은 미분 방정식이 됨.
  3. **로렌츠 불변성(Lorentz Invariance):** 라그랑지안 밀도는 로렌츠 스칼라로 구성되어 모든 관성 기준계에서 동일한 법칙을 제공함.
  4. **게이지 불변성(Gauge Invariance):** 본 강의의 핵심 주제.

### 2. 전자기장 속 하전 입자의 라그랑지안 및 로렌츠 힘 복습
- 4-벡터 퍼텐셜 $A_\mu(x,t)$를 도입하여 로렌츠 불변인 작용을 구성:
  $$S = -m \int d\tau - e \int A_\mu(x)\,dx^\mu = \int \left(-m\sqrt{1-\dot{x}^2} - eA_0 - e\dot{x}_m A_m\right) dt$$
- 오일러-라그랑주 방정식을 계산하고 양변에 $\frac{dt}{d\tau}$를 곱해 고유 시간 $\tau$에 대한 4-벡터 형태로 정리:
  $$m\frac{d^2 x^\mu}{d\tau^2} = e F^{\mu\nu} \frac{dx_\nu}{d\tau}$$
  - 여기서 $F_{\mu\nu} = \partial_\mu A_\nu - \partial_\nu A_\mu$는 **전자기장 텐서(맥스웰 텐서)**.
  - 공간 성분($\mu = 1, 2, 3$)은 로렌츠 힘 법칙($\vec{F} = e(\vec{E} + \vec{v}\times\vec{B})$)을 주며, 시간 성분($\mu = 0$)은 일-에너지 관계($dE/dt = \vec{F}\cdot\vec{v}$)를 의미함.

### 3. 게이지 불변성 (Gauge Invariance)
- **게이지 변환 (Gauge Transformation):** 임의의 스칼라 함수 $S(x,t)$에 대해 4-벡터 퍼텐셜 $A_\mu$를 다음과 같이 변환:
  $$A_\mu \longrightarrow A_\mu + \frac{\partial S}{\partial x^\mu}$$
- **작용의 불변성:** 작용 적분에서 추가되는 항은 끝점에만 의존함.
  $$\int_1^2 \frac{\partial S}{\partial x^\mu}\,dx^\mu = S(2) - S(1)$$
  최소작용의 원리는 **양끝점을 고정**하고 경로를 변분하므로, 이 항은 운동 방정식에 아무런 영향을 주지 않음.
- **전자기장 텐서 $F_{\mu\nu}$의 불변성:**
  $$\Delta F_{\mu\nu} = \frac{\partial}{\partial x^\mu}\left(\frac{\partial S}{\partial x^\nu}\right) - \frac{\partial}{\partial x^\nu}\left(\frac{\partial S}{\partial x^\mu}\right) = 0$$
  편미분의 순서 교환 법칙에 의해 전기장($\vec{E}$)과 자기장($\vec{B}$)은 전혀 변하지 않음.
- **의미:** 벡터 퍼텐셜 $A_\mu$ 자체는 직접 측정 불가능한 보조적 도구(기술의 중복성)이지만, 국소성과 로렌츠 불변성을 유지하면서 전자기 작용을 쓰기 위해 필수적임. 문제 풀이에 유리하도록 특정 조건을 부여하는 것을 **게이지 고정(Choosing a Gauge)**&#8203;이라 함.

---

## Lecture 8: 전자기장의 변환, 맥스웰 방정식, 전하 보존

### 1. 아인슈타인의 1905년 논문과 전기장·자기장의 변환
- **아인슈타인의 문제 제기:** 자석과 도선(전하)의 상대 운동에서, 정지 기준계에서는 움직이는 전하가 **자기력($\vec{v}\times\vec{B}$)**&#8203;을 받는다고 설명하지만, 전하와 함께 움직이는 기준계에서는 움직이는 자석이 만든 **전기장($\vec{E}$)**&#8203;이 정지한 전하에 힘을 준다고 설명함. 현상은 동일한데 설명이 다른 모순을 해결하기 위해 두 장이 서로 변환됨을 보임.
- **텐서 변환 법칙:** $F'^{\mu\nu} = L^\mu_{\ \sigma} L^\nu_{\ \tau} F^{\sigma\tau}$
- **계산 예시:** 정지 기준계에 $y$축 방향의 순수 자기장 $B_y$만 존재할 때($F^{xz} = B_y$, 나머지 0), $x$축 방향으로 속도 $v$로 움직이는 기준계에서의 $z$방향 전기장 $E'_z$ ($= F'^{0z}$):
  $$E'_z = L^0_{\ x} L^z_{\ z} F^{xz} = -\frac{v}{\sqrt{1 - v^2}} B_y$$
  순수 자기장이었던 것이 움직이는 관찰자에게는 전기장으로 측정됨을 수학적으로 확인함.

### 2. 맥스웰 방정식 (Maxwell's Equations)
총 8개의 성분 방정식이 벡터 표기법으로 4개로 묶이며, 성격상 두 그룹으로 나뉨.

1. **동차(Homogeneous) 방정식 (벡터 퍼텐셜 정의에서 자동으로 유도되는 항등식):**
   - 벡터 항등식 $\nabla\cdot(\nabla\times\vec{A}) = 0$ 및 $\nabla\times(\nabla S) = 0$을 $\vec{B} = \nabla\times\vec{A}$, $\vec{E} = -\partial_t\vec{A} - \nabla A_0$에 적용하여 유도.
   $$\nabla \cdot \vec{B} = 0 \quad (\text{자기 홀극의 부재})$$
   $$\nabla \times \vec{E} - \frac{\partial \vec{B}}{\partial t} = 0 \quad (\text{패러데이 법칙})$$
2. **비동차(Inhomogeneous) 방정식 (작용 원리에서 유도되는 동역학적 방정식):**
   $$\nabla \cdot \vec{E} = \rho \quad (\text{가우스 법칙})$$
   $$\nabla \times \vec{B} + \frac{\partial \vec{E}}{\partial t} = \vec{J} \quad (\text{앙페르-맥스웰 법칙})$$
   *(참고: 본 강의에서는 부호 규약을 단순화하여 설명하였으며, 다음 강의에서 작용 원리를 통해 유도함.)*

### 3. 전하 밀도($\rho$), 전류 밀도($\vec{J}$), 전하 보존 법칙
- **전하 밀도 ($\rho$):** 단위 부피당 전하량 ($\Delta Q / \Delta V$).
- **전류 밀도 ($\vec{J}$):** 각 축에 수직인 단위 면적을 단위 시간당 통과하는 전하량 ($\Delta Q / (\Delta A \Delta t)$).
- **4-전류 벡터 (Four-Current):** $J^\mu = (\rho, J_x, J_y, J_z)$.
- **연속 방정식 (국소적 전하 보존):** 어떤 영역 내부의 전하량 변화는 오직 그 영역의 경계(벽)를 통해 전하가 드나들 때만 가능함.
  $$\frac{\partial \rho}{\partial t} + \nabla \cdot \vec{J} = 0 \iff \frac{\partial J^\mu}{\partial x^\mu} = 0$$
  이는 맥스웰 방정식의 변위 전류 항($\partial_t \vec{E}$)이 필수적으로 포함되어야 성립함.

### 4. 비앙키 항등식 (Bianchi Identity)
- 동차 맥스웰 방정식 두 개($\nabla\cdot\vec{B}=0$, $\nabla\times\vec{E}-\partial_t\vec{B}=0$)는 4차원 시공간에서 하나의 완전 반대칭 텐서 방정식인 **비앙키 항등식**&#8203;으로 통합됨.
  $$\partial_\sigma F_{\nu\tau} + \partial_\nu F_{\tau\sigma} + \partial_\tau F_{\sigma\nu} = 0$$
  - $\sigma, \nu, \tau$가 모두 다른 공간 성분($x, y, z$)일 때: $\nabla\cdot\vec{B} = 0$.
  - 하나가 시간 성분($t$)이고 둘이 서로 다른 공간 성분일 때: $\nabla\times\vec{E} - \partial_t\vec{B} = 0$.
  - 이는 자기 전하(홀극) 밀도와 자기 전류가 존재하지 않음을 로렌츠 불변 형태로 표현한 것임.

## Lecture 9: 전자기 평면파와 맥스웰 방정식의 라그랑지안

### 1. 맥스웰 방정식 복습 (비상대론적 vs. 공변적 표기)
총 2쌍의 방정식으로 나뉘며, 본 강의에서는 전하와 전류가 없는 진공 상태($\rho = 0, \vec{J} = 0$)부터 시작해 전자기파를 유도한 뒤 전하·전류 항을 추가함.
- **동차 방정식 (비앙키 항등식, 벡터 퍼텐셜 정의에서 자동 유도):**
  - 비상대론적 형태: $\nabla \cdot \vec{B} = 0$, $\frac{\partial \vec{B}}{\partial t} = \nabla \times \vec{E}$
  - 공변적 형태: $\partial_\mu F_{\nu\sigma} + \partial_\nu F_{\sigma\mu} + \partial_\sigma F_{\mu\nu} = 0$
- **비동차 방정식 (작용 원리에서 유도되는 운동 방정식):**
  - 비상대론적 형태: $\nabla \cdot \vec{E} = \rho (= J^0)$, $\frac{\partial \vec{E}}{\partial t} = -\nabla \times \vec{B} + \vec{J}$
  - 공변적 형태: $\partial_\mu F^{\mu\nu} = J^\nu$

### 2. 전자기 평면파 (Plane Electromagnetic Waves)
전하와 전류가 없는 진공에서 $z$축 방향으로 진행하는 평면파 해를 가정함(좌표계 회전을 통해 일반성 손실 없이 $z$축 진행 및 전기장의 $x$축 정렬 가능).
- **파동의 형태:** 파수 $k = 2\pi/\lambda$, 각진동수 $\omega$에 대해 전기장과 자기장의 각 성분은 동일한 위상을 갖는 $\sin(kz - \omega t)$ 꼴로 표현됨(모든 맥스웰 방정식이 양변에 1차 미분을 포함하므로 $\sin$과 $\cos$이 섞일 수 없음).
  $$E_x = \epsilon_x \sin(kz - \omega t), \quad B_y = \beta_y \sin(kz - \omega t)$$
- **맥스웰 방정식 대입 결과:**
  1. **횡파(Transverse Wave) 조건:** $\nabla \cdot \vec{E} = 0$과 $\nabla \cdot \vec{B} = 0$으로부터 진행 방향($z$축)의 장 성분은 반드시 0임($\epsilon_z = 0, \beta_z = 0$).
  2. **수직성:** $\frac{\partial E_x}{\partial t} = \frac{\partial B_y}{\partial z}$ 및 $y$성분 방정식으로부터, 전기장이 $x$축을 향하면 자기장은 $y$축을 향함($\beta_x = 0$). 즉, **$\vec{E} \perp \vec{B}$이며 둘 다 진행 방향에 수직**임.
  3. **진폭 관계와 광속:** 두 미분 방정식을 연립하면 $\beta = -\epsilon \frac{\omega}{k}$ 및 $\epsilon = -\beta \frac{\omega}{k}$가 되어 다음을 얻음.
     $$\frac{\omega}{k} = 1 (= c), \quad |\vec{E}| = |\vec{B}|$$
     따라서 전자기파는 광속 $c$로 진행하며($\sin[k(z - ct)]$), 진공에서 전기장과 자기장의 크기는 같고 서로 동위상(in phase)으로 진동함.

### 3. 전자기장의 라그랑지안 구성 원리
에너지·운동량 보존 법칙을 보장하기 위해 맥스웰 방정식을 최소작용의 원리(라그랑지안 밀도 $\mathcal{L}$의 4차원 시공간 적분)로 유도해야 함.
- **미분 표기법:** 시공간 좌표에 대한 편미분을 콤마(,)로 축약 표기함.
  $$\phi_{,\mu} \equiv \frac{\partial \phi}{\partial x^\mu}, \quad F_{\mu\nu} = A_{\mu,\nu} - A_{\nu,\mu}$$
- **일반적인 오일러-라그랑주 방정식 (스칼라 장 $\phi$의 예시):**
  $$\partial_\nu \left( \frac{\partial \mathcal{L}}{\partial \phi_{,\nu}} \right) = \frac{\partial \mathcal{L}}{\partial \phi}$$
  전자기학에서는 4-벡터 퍼텐셜의 4개 성분 $A_0, A_1, A_2, A_3$가 각각 독립적인 장($\phi$)의 역할을 함.
- **3가지 제약 조건:**
  1. **국소성(Locality):** $\mathcal{L}$은 장 $A_\mu$와 그 1차 미분 $A_{\mu,\nu}$만의 함수.
  2. **로렌츠 불변성(Lorentz Invariance):** $\mathcal{L}$은 로렌츠 스칼라여야 함.
  3. **게이지 불변성(Gauge Invariance):** $A_\mu \to A_\mu + \partial_\mu S$ 변환에 대해 작용이 변하지 않아야 함. 따라서 $A_\mu A^\mu$ 같은 항은 불가능하며, 오직 게이지 불변인 텐서 $F_{\mu\nu}$로 구성해야 함.

### 4. 자유 전자기장의 라그랑지안과 운동 방정식 유도
- **자유 장의 라그랑지안:** $F^\mu_{\ \mu} = 0$이므로(대각 성분이 0), 가능한 가장 단순한 비자명 로렌츠 스칼라는 $F_{\mu\nu} F^{\mu\nu}$임. 관습적 부호 및 계수($-1/4$)를 붙이면 다음과 같음.
  $$\mathcal{L}_{\text{EM}} = -\frac{1}{4} F_{\mu\nu} F^{\mu\nu} = \frac{1}{2}\left(\vec{E}^2 - \vec{B}^2\right)$$
  *(시공간 혼합 성분인 전기장 $\vec{E}$는 시간 지표 올림/내림 부호 반전 때문에 $-\vec{E}^2$로, 공간 성분인 자기장 $\vec{B}$는 $+\vec{B}^2$로 들어가며, 전체에 $-1/4$를 곱해 $\frac{1}{2}(\vec{E}^2 - \vec{B}^2)$이 됨.)*
- **오일러-라그랑주 방정식 계산:**
  $$\frac{\partial \mathcal{L}_{\text{EM}}}{\partial A_{\mu,\nu}} = -F^{\mu\nu}, \quad \frac{\partial \mathcal{L}_{\text{EM}}}{\partial A_\mu} = 0$$
  따라서 진공에서의 운동 방정식은 $\partial_\nu F^{\mu\nu} = 0$ (비동차 맥스웰 방정식의 진공 형태)이 정확히 유도됨.

### 5. 전류 항의 추가, 게이지 불변성, 전하 보존의 동치성
우변의 소스 항($J^\nu$)을 얻기 위해 라그랑지안에 전류 $J^\mu$와 퍼텐셜 $A_\mu$를 결합한 가장 단순한 로렌츠 스칼라 항을 추가함.
$$\mathcal{L} = -\frac{1}{4} F_{\mu\nu} F^{\mu\nu} - J^\mu A_\mu$$
- **게이지 변환에 따른 작용의 변화:** $A_\mu \to A_\mu + \partial_\mu S$를 대입하면 추가되는 작용 항은 다음과 같음.
  $$\Delta S = -\int J^\mu (\partial_\mu S)\, d^4x$$
  전류가 무한원 경계에서 0이라고 가정하고 **부분적분**을 수행해 미분을 $J^\mu$로 넘기면:
  $$\Delta S = \int (\partial_\mu J^\mu) S \, d^4x$$
- **핵심 결론:** 임의의 게이지 함수 $S$에 대해 작용이 게이지 불변($\Delta S = 0$)이 되기 위한 **필요충분조건**은 연속 방정식($\partial_\mu J^\mu = 0$, 즉 국소적 전하 보존)임.
- **최종 운동 방정식:** 추가된 $-J^\mu A_\mu$ 항은 미분을 포함하지 않으므로 오일러-라그랑주 방정식의 우변만 $\frac{\partial \mathcal{L}}{\partial A_\nu} = -J^\nu$로 바뀌어 비동차 맥스웰 방정식 전체가 완성됨.
  $$\partial_\mu F^{\mu\nu} = J^\nu$$
  *(참고: 역으로 맥스웰 방정식의 양변에 발산($\nabla \cdot$)을 취하고 벡터 항등식 $\nabla \cdot (\nabla \times \vec{B}) = 0$을 이용해도 연속 방정식 $\dot{\rho} + \nabla \cdot \vec{J} = 0$이 직접 유도됨. 즉, 게이지 불변성·전하 보존·맥스웰 방정식은 서로 떼려야 뗄 수 없는 하나의 논리 구조로 맞물려 있음.)*

## Lecture 10: 에너지·운동량 밀도, 포인팅 벡터, 에너지-운동량 텐서

### 1. 부호 규약 정리 (맥스웰 표준 규약 vs. 본 강의 규약)
강의에서 사용된 부호와 교과서(맥스웰 표준)의 부호 규약 차이를 정리함. 물리적 내용은 완전히 동일하며 일관성만 유지하면 됨.
- **자기장 정의 (동일):** $\vec{B} = \nabla \times \vec{A}$
- **전기장 정의 (부호 반대):**
  - 맥스웰 표준 규약: $\vec{E}_M = -\frac{\partial \vec{A}}{\partial t} + \nabla A_0$
  - 이전 강의(서스킨드) 규약: $\vec{E}_L = +\frac{\partial \vec{A}}{\partial t} - \nabla A_0 = -\vec{E}_M$
- **맥스웰 표준 규약에서의 방정식 (프랭클린의 전하/전류 규약 기준):**
  $$\nabla \times \vec{E}_M = -\frac{\partial \vec{B}}{\partial t}, \quad \nabla \cdot \vec{B} = 0$$
  $$\nabla \times \vec{B} = \frac{\partial \vec{E}_M}{\partial t} + \vec{J}_F, \quad \nabla \cdot \vec{E}_M = \rho_F$$

### 2. 물리학의 3가지 운동량 개념 구분
상황에 따라 값이 달라질 수 있으므로 세 개념을 명확히 구분해야 함.
1. **역학적 운동량 (Mechanical Momentum):** 질량 $\times$ 속도 ($p_m = m \dot{x}_m$).
2. **정준 운동량 (Canonical Momentum):** $p_i = \frac{\partial L}{\partial \dot{q}_i}$. 자기장 속 하전 입자($L = \frac{1}{2}m\dot{x}^2 - e\dot{x}\cdot\vec{A}$)처럼 속도에 선형인 항이 있으면 $p_i = m\dot{x}_i - eA_i$가 되어 역학적 운동량과 달라짐.
3. **뇌터 정리의 보존 운동량 (Noether Momentum):** 공간 병진 대칭성($q_i \to q_i + \delta q_i$)에 의해 보존되는 양 $Q = \sum_i p_i \delta q_i$ (여기서 $p_i$는 정준 운동량).

### 3. 장론(Field Theory)의 에너지 밀도와 운동량 밀도
특정 관성 기준계의 시간 $t$를 고정하면, 공간 좌표 $x$는 고전역학의 이산 인덱스 $i$와 같은 레이블 역할을 하며, 각 지점의 장 $\phi(x,t)$가 독립적인 자유도($q_i$)가 됨.
- **정준 운동량 밀도 ($\pi$):**
  $$L = \int \mathcal{L}(\phi, \dot{\phi}, \nabla\phi)\, d^3x \implies \pi_\phi(x) = \frac{\partial \mathcal{L}}{\partial \dot{\phi}(x)}$$
- **해밀토니안(에너지)과 에너지 밀도 ($T_{00}$):**
  $$H = \int \left[ \pi_\phi(x) \dot{\phi}(x) - \mathcal{L} \right] d^3x = \int T_{00} \, d^3x$$
  - *스칼라 장 예시* ($\mathcal{L} = \frac{1}{2}\dot{\phi}^2 - \frac{1}{2}(\nabla\phi)^2 - V(\phi)$): $\pi = \dot{\phi}$이므로, 에너지 밀도는 항상 양의 값을 갖는 형태로 정리됨.
    $$T_{00} = \frac{1}{2}\dot{\phi}^2 + \frac{1}{2}(\nabla\phi)^2 + V(\phi)$$
    *(공간 기울기 항 $\frac{1}{2}(\nabla\phi)^2$이 에너지를 유한하게 유지시켜 장이 부드럽게 변하도록 만듦.)*
- **운동량 밀도 ($T_{0m}$):** 공간 병진($x \to x - \delta$) 시 장의 변화량이 $\delta\phi \propto \frac{\partial\phi}{\partial x_m}$이므로 뇌터 정리에 의해 보존되는 총 운동량과 운동량 밀도는 다음과 같음.
  $$P_m = \int \pi_\phi \frac{\partial \phi}{\partial x_m} \, d^3x = \int T_{0m} \, d^3x$$

### 4. 전자기장의 에너지와 운동량 (포인팅 벡터)
계산을 단순화하기 위해 **게이지 고정(Gauge Fixing)**&#8203;으로 시간 성분 퍼텐셜을 $A_0 = 0$으로 설정함.
- **장과 라그랑지안 (맥스웰 규약):**
  $$\vec{E} = -\frac{\partial \vec{A}}{\partial t}, \quad \vec{B} = \nabla \times \vec{A}$$
  $$\mathcal{L} = \frac{1}{2}(\vec{E}^2 - \vec{B}^2) = \frac{1}{2}\dot{\vec{A}}^2 - \frac{1}{2}(\nabla \times \vec{A})^2$$
- **정준 운동량:** 공간 성분 $A_m$에 대한 정준 운동량은 전기장 성분임 ($\pi_m = \dot{A}_m = -E_m$).
- **전자기장 에너지 밀도:** 운동 에너지 항($\dot{\vec{A}}^2$)과 퍼텐셜 에너지 항($(\nabla \times \vec{A})^2$)의 합으로 주어짐.
  $$T_{00} = \frac{1}{2}(\vec{E}^2 + \vec{B}^2)$$
  *(진공의 전자기파에서는 $|\vec{E}| = |\vec{B}|$이므로 전기장 에너지와 자기장 에너지가 동일함.)*
- **전자기장 운동량 밀도와 포인팅 벡터:** 뇌터 정리에 의해 $P_n = \int E_m \partial_n A_m \, d^3x$ (부호 제외)를 얻음. 여기에 부분적분과 자유장 조건($\nabla \cdot \vec{E} = 0$)을 적용하여 $\vec{B} = \nabla \times \vec{A}$ 꼴로 바꾸면 다음을 얻음.
  $$\vec{P} = \int (\vec{E} \times \vec{B}) \, d^3x$$
  - 운동량 밀도 벡터 **$\vec{E} \times \vec{B}$**&#8203;를 **포인팅 벡터(Poynting Vector)**&#8203;라 부르며, $\vec{E} \perp \vec{B}$인 전자기파가 진행 방향으로 운동량을 실어 나름을 의미함.

### 5. 에너지-운동량 텐서 ($T_{\mu\nu}$)
에너지·운동량의 밀도와 선속(흐름)은 4차원 시공간에서 하나의 대칭 텐서 $T_{\mu\nu}$로 통합됨.
- $T_{00}$: 에너지 밀도
- $T_{0m}$: $m$방향 운동량 밀도
- $T_{m0}$: $m$방향 에너지 선속 (전력 밀도)
- $T_{mn}$: $m$방향으로 흐르는 $n$방향 운동량 선속
- **대칭성 ($T_{0m} = T_{m0}$):** 포인팅 벡터 $\vec{E} \times \vec{B}$는 **운동량 밀도**이자 동시에 **에너지 흐름(전력 밀도)**&#8203;이라는 두 가지 의미를 가짐. 이 텐서는 이후 일반 상대성 이론에서 중력장의 원천(아인슈타인 장 방정식의 우변)으로 등장함.
