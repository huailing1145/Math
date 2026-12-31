# SharpKLS M9：KLS 最优常数的尖锐下界 \(c=4\)

> 续篇：接在 `SharpKLS_M1-M8_证明整理.md` 之后。
> 本文只主张并能独立验证下面这个端点：
> \[
> \boxed{\ C_*\ge 4\ }
> \]
> 其中 \(C_*\) 是所有各向同性对数凹概率测度的 Poincaré 常数的最小普适上界。
> 本文**不**主张 \(C_*=4\)，也**不**说每个对数凹测度都能用常数 \(4\)。

---

## M9.0　先把目标写清楚

设 \(\mu\) 是 \(\mathbb R^n\) 上的概率测度。对充分正则且平方可积的 \(f\)，记

\[
\operatorname{Var}_\mu(f)
  =\int f^2\,d\mu-\left(\int f\,d\mu\right)^2,
\qquad
\mathcal E_\mu(f)=\int |\nabla f|^2\,d\mu .
\]

若 \(\mu\) 各向同性（均值为 \(0\)，协方差为单位阵）且对数凹，定义

\[
C_P(\mu)
 =\inf\Bigl\{C\ge 0:
   \ \operatorname{Var}_\mu(f)\le C\,\mathcal E_\mu(f)
   \quad\text{对所有允许的 }f\Bigr\}.
\]

再令

\[
C_*=\sup_{\substack{n\ge 1\\ \mu\text{ 各向同性、对数凹}}}
       C_P(\mu).
\]

下文采用 KLS 形式化中使用的测试函数类：局部 Lipschitz 且属于 \(L^2(\mu)\) 的实函数；
导数取几乎处处经典导数。对更窄的 \(C_c^\infty\) 类，下面的指数试验函数也可以用截断
逼近得到同一个下界。

KLS 猜想的内容是 \(C_*<\infty\)。它没有声称 \(C_*\) 的具体值。
**最优常数的下界 \(4\)** 的意思是：任何对所有各向同性对数凹测度都成立的普适常数 \(C\)，都满足 \(C\ge 4\)。

特别提醒：

- \(4\) 不是每个测度自己的 Poincaré 常数下界；标准高斯测度的常数是 \(1\)。
- 证明 \(C_*\ge4\) 只需要一个测度见证。最省事的见证是**平移后的单位指数分布**。
- 要得到 \(C_*=4\) 还需要对所有维数、所有各向同性对数凹测度证明常数 \(4\) 的上界；本文不做这个跳跃。

---

## M9.1　指数见证测度

取 \(Y\sim\operatorname{Exp}(1)\)，即密度为

\[
p_Y(y)=e^{-y}\mathbf 1_{[0,\infty)}(y).
\]

令

\[
X=Y-1,\qquad \mu=\mathcal L(X).
\]

于是 \(\mu\) 是 \([-1,\infty)\) 上的概率测度，其密度为

\[
p(x)=e^{-(x+1)}\mathbf 1_{[-1,\infty)}(x).
\]

### (i) 各向同性

对 \(Y\sim\operatorname{Exp}(1)\)，

\[
\mathbb E Y=\int_0^\infty y e^{-y}\,dy=1,
\qquad
\mathbb E Y^2=\int_0^\infty y^2e^{-y}\,dy=2.
\]

因此

\[
\mathbb E X=1-1=0,\qquad
\mathbb E X^2=\mathbb E(Y-1)^2=2-2+1=1.
\]

一维时协方差就是 \(\operatorname{Var}(X)=1\)，所以 \(\mu\) 各向同性。

### (ii) 对数凹

令
\[
V(x)=
\begin{cases}
x+1,&x\ge -1,\\
+\infty,&x<-1.
\end{cases}
\]
其有效定义域是凸集 \([-1,\infty)\)，并且 \(V\) 在定义域上是仿射函数，因而
\(V\) 是扩展实值凸函数。又

\[
p(x)=e^{-V(x)},
\]
故 \(p\) 是对数凹密度，\(\mu\) 是对数凹测度。
等价地，在支撑 \([-1,\infty)\) 上有 \(\log p(x)=-(x+1)\)，是仿射函数，而支撑是凸集。

所以 \(\mu\) 是合法的一维各向同性对数凹概率测度。

---

## M9.2　指数型试验函数

对参数 \(0<a<\frac12\)，在 \(X\) 的坐标上定义

\[
f_a(x)=\exp\!\bigl(a(x+1)\bigr).
\]

等价地，若 \(Y\sim\operatorname{Exp}(1)\)，则 \(g_a(y)=f_a(y-1)=e^{ay}\)。
平移不改变导数和方差：
\[
f_a'(x)=a e^{a(x+1)}=a f_a(x).
\]

先检查它们确实是允许的试验函数。因为 \(Y\ge0\) 且 \(2a<1\)，

\[
\int f_a^2\,d\mu
 =\int_0^\infty e^{2ay}e^{-y}\,dy
 =\frac{1}{1-2a}<\infty.
\]
所以 \(f_a\in L^2(\mu)\)；它光滑，且 \(f_a'=a f_a\in L^2(\mu)\)。

积分计算如下。

**一阶指数矩：**
\[
\int f_a\,d\mu
 =\int_0^\infty e^{ay}e^{-y}\,dy
 =\int_0^\infty e^{-(1-a)y}\,dy
 =\frac{1}{1-a}.
\qquad\left(a<1\right)
\]

**二阶指数矩：**
\[
\int f_a^2\,d\mu
 =\int_0^\infty e^{2ay}e^{-y}\,dy
 =\int_0^\infty e^{(2a-1)y}\,dy
 =\frac{1}{1-2a}.
\qquad\left(a<\tfrac12\right)
\]

**导数能量：**
\[
\int (f_a')^2\,d\mu
 =a^2\int f_a^2\,d\mu
 =\frac{a^2}{1-2a}.
\]

---

## M9.3　Rayleigh 商恰好等于一个简单函数

由上一节的三个积分，

\[
\begin{aligned}
\operatorname{Var}_\mu(f_a)
 &=\int f_a^2\,d\mu-\left(\int f_a\,d\mu\right)^2\\
 &=\frac{1}{1-2a}-\frac{1}{(1-a)^2}\\
 &=\frac{(1-a)^2-(1-2a)}{(1-2a)(1-a)^2}\\
 &=\frac{a^2}{(1-2a)(1-a)^2}.
\end{aligned}
\]

注意 \(a\ne0\)，而 \(1-2a>0\)。除以导数能量得到

\[
\boxed{\
R_\mu(a):=
\frac{\operatorname{Var}_\mu(f_a)}
     {\int (f_a')^2\,d\mu}
=
\frac{\dfrac{a^2}{(1-2a)(1-a)^2}}
     {\dfrac{a^2}{1-2a}}
=
\frac{1}{(1-a)^2}.
\ }
\tag{M9.1}
\]

代数部分也可以完全不用微积分：

\[
\frac{1}{1-2a}-\frac{1}{(1-a)^2}
-\frac{a^2}{(1-2a)(1-a)^2}=0,
\qquad
\frac{a^2}{1-2a}\ne0.
\]

---

## M9.4　取极限得到任何普适常数都至少为 \(4\)

设 \(C\) 是测度 \(\mu\) 的一个合法 Poincaré 常数，即对所有允许的 \(f\)，

\[
\operatorname{Var}_\mu(f)\le C\int(f')^2\,d\mu .
\]

把 \(f=f_a\) 代入，并用 (M9.1)：

\[
\frac{1}{(1-a)^2}
=R_\mu(a)\le C,\qquad 0<a<\frac12.
\tag{M9.2}
\]

让 \(a\to\frac12^{-}\)。由连续性，

\[
\lim_{a\uparrow1/2}\frac{1}{(1-a)^2}
 =\frac{1}{(1-\frac12)^2}=4.
\]

因此 (M9.2) 迫使

\[
C\ge 4.
\tag{M9.3}
\]

这已经是一个完全严格的极限论证。如果不想引用极限定理，也可直接取反证：
若 \(C<4\)，则由 \(1/(1-a)^2\to4\) 可取 \(a\in(0,\frac12)\) 使
\(1/(1-a)^2>C\)，与 (M9.2) 矛盾。

于是对指数见证测度 \(\mu\)，

\[
C_P(\mu)\ge4.
\]

而 \(\mu\) 是一维各向同性对数凹概率测度，所以由 \(C_*\) 的定义，

\[
\boxed{\ C_*\ge C_P(\mu)\ge 4.\ }
\tag{M9.4}
\]

这就是所求的“最优常数下界 \(c=4\)”定理。

### 一个显式取 \(a\) 的代数版本

令 \(C<4\)，置

\[
t=\min\!\left(\frac12,\frac{4-C}{16}\right),\qquad
a=\frac{1-t}{2}.
\]

则 \(0<a<\frac12\)，所以 \(0<t\le\frac12\)，并且

\[
\frac{1}{(1-a)^2}
=\frac{4}{(1+t)^2}.
\]

初等代数给出
\[
4-\frac{4}{(1+t)^2}
=\frac{4t(2+t)}{(1+t)^2}\le 8t
\]
（使用 \(0<t\le\frac12\) 时 \(2+t\le2(1+t)\)）。结合
\(t\le(4-C)/16\)，得到
\[
\frac{4}{(1+t)^2}\ge 4-8t
\ge 4-\frac{4-C}{2}
=\frac{4+C}{2}>C.
\]
这再次与 (M9.2) 矛盾。这条纯代数路线与 KLS500 源码中
`KLS.RouteArithmetic.four_le_of_scalar_ratio_bounds` 的取法一致。

---

## M9.5　为什么 \(4\) 是精确的：指数律的 Hardy 上界

到此为止已经证明了**下界** \(C_*\ge4\)。为了说明这个 \(4\) 不是证明技巧造成的松弛，
可以再证明指数见证测度自己的 Poincaré 常数恰好是 \(4\)。这一步不是
\(C_*\ge4\) 所必需的，但能说明 \(4\) 是该见证的精确常数。

我们对 \(\nu=\operatorname{Exp}(1)\) 证明以下加权 Hardy 不等式：
若 \(f\) 局部 Lipschitz 且 \(f\in L^2(\nu)\)，则

\[
\int_0^\infty (f(y)-f(0))^2e^{-y}\,dy
\le 4\int_0^\infty f'(y)^2e^{-y}\,dy.
\tag{M9.5}
\]

证明如下。写 \(h(y)=f(y)-f(0)\)。固定 \(R>0\)，在 \([0,R]\) 上令
\[
F(y)=h(y)^2e^{-y}.
\]
因为 \(h\) 局部 Lipschitz，故在有限区间上绝对连续；\(F\) 也绝对连续，且
几乎处处
\[
F'(y)=\bigl(2h(y)h'(y)-h(y)^2\bigr)e^{-y}.
\]
对每个 \(y\)，由平方非负，
\[
\frac12\bigl(h(y)-2h'(y)\bigr)^2\ge0,
\]
展开并整理得
\[
2h(y)h'(y)-h(y)^2
\le -\frac12h(y)^2+2h'(y)^2.
\]
乘以 \(e^{-y}\) 并在 \([0,R]\) 上积分，再用 \(h(0)=0\)、\(F(0)=0\)：

\[
F(R)
 \le -\frac12\int_0^R h(y)^2e^{-y}\,dy
       +2\int_0^R h'(y)^2e^{-y}\,dy.
\]
因为 \(F(R)=h(R)^2e^{-R}\ge0\)，移项便得
\[
\int_0^R h(y)^2e^{-y}\,dy
\le 4\int_0^R h'(y)^2e^{-y}\,dy.
\qquad(R>0)
\]
令 \(R\uparrow\infty\)。被积函数非负，由单调收敛定理，
\[
\int_0^\infty h(y)^2e^{-y}\,dy
\le 4\int_0^\infty f'(y)^2e^{-y}\,dy.
\]
最后，方差是到常数的最佳平方偏差，因此
\[
\operatorname{Var}_\nu(f)
 =\inf_{c\in\mathbb R}\int (f-c)^2e^{-y}\,dy
 \le \int h(y)^2e^{-y}\,dy
 \le 4\int f'(y)^2e^{-y}\,dy.
\]
平移 \(X=Y-1\) 保持方差和导数能量不变，所以对 \(\mu\) 也有

\[
\operatorname{Var}_\mu(f)
\le4\int(f')^2\,d\mu .
\]

结合 M9.4 得

\[
\boxed{\ C_P(\mu)=4.\ }
\]

所以单位指数律（平移至均值 \(0\)）确实是 \(C_*\ge4\) 的精确见证。

---

## M9.6　和 M1–M8、以及整个 KLS 常数的关系

### 与已有 M1–M8 的关系

M1–M8 已经形式化的是**高斯**测度的结构：

- M6.3 给出 \(\operatorname{Var}_{N(0,1)}(p)\le\int(p')^2w/Z\)，即高斯 Poincaré 常数 \(1\)；
- M6.4 给出等号函数是仿射函数；
- M7、M8 把多项式的谱理论提升到高斯 \(L^2\) 与高阶谱隙。

这些证明只涉及高斯权重 \(w=e^{-x^2/2}\)，并不是一般对数凹测度的 KLS 定理。
单靠标准高斯这个见证只能给出 \(C_*\ge1\)。
要从 \(1\) 提升到 \(4\)，必须换一个非高斯的对数凹律——本文选的是单位指数律。
因此 M9 与 M1–M8 是**逻辑上独立的补块**：M1–M8 保持原样，M9 新增见证律与一维计算。

### 证明链（M9 的内部依赖）

\[
\underbrace{\text{Exp}(1)\text{的密度}}_{\text{对数凹}}
\ \longrightarrow\
\underbrace{\text{均值 }0,\ \text{方差 }1}_{\text{各向同性}}
\ \longrightarrow\
\underbrace{f_a=e^{a(x+1)}}_{f_a,f_a'\in L^2}
\ \longrightarrow\
\underbrace{\operatorname{Var}/\text{能量}=\frac1{(1-a)^2}}_{\text{三行积分}}
\ \longrightarrow\
\underbrace{a\uparrow\frac12}_{C\ge4}
\ \longrightarrow\
C_*\ge4.
\]

可选的精确性一层再补：
\[
\text{加权 Hardy 不等式 }\Longrightarrow\ C_P(\mu)\le4
\Longrightarrow\ C_P(\mu)=4.
\]

### 不能从本文推出的结论

1. 不能推出每个各向同性对数凹测度都满足常数 \(4\) 的 Poincaré 不等式。
   本文的 Hardy 上界只对指数见证测度证明。
2. 不能推出 \(C_*=4\)。目前得到的是
   \[
   4\le C_*.
   \]
   要得到 \(C_*=4\)，还需要对一般各向同性对数凹测度证明上界 \(4\)。
3. 不能把“下界 \(4\)”误读为“KLS 的普适常数至多是 \(4\)”。
   方向相反：\(4\) 是下界，说明任何普适上界常数不能小于 \(4\)。

作为外部参照，Hongru Zhao 的 KLS500 工程把 KLS 的上界做到 \(500\)，并同时形式化
了 \(4\le C_*\le500\)；后续版本继续改进上界，但保留指数律的 \(4\) 下界端点。
本文的贡献是把这个下界端点用 M1–M8 同一份整理文档的语言完整写出来，并标明其证明边界。

---

## M9.7　Lean 形式化对照（外部已验证路线）

下面列出的是公开 Lean 4 工程 **KLS500** 中与本文 M9 对应的实际声明名。
它们来自该工程的源码（KLS500 报告称在 Lean `4.35.0-rc3` 下重新构建了 1710 个数学模块）。
本报告本身没有在本机重跑 KLS500 的全量构建，因此不把这些名字冒充成本机新验出的声明。

| 内容 | KLS500 中的声明 | 文件 |
|---|---|---|
| 中心化指数测度 | `KLS.CenteredExponential.measure` | `KLS/CenteredExponential.lean` |
| 各向同性 | `KLS.CenteredExponential.isIsotropic` | `KLS/CenteredExponential.lean` |
| 指数试验函数 | `KLS.CenteredExponential.test` | `KLS/CenteredExponential.lean` |
| 方差公式 | `KLS.CenteredExponential.variance_test` | `KLS/CenteredExponential.lean` |
| 能量公式 | `KLS.CenteredExponential.energy_test` | `KLS/CenteredExponential.lean` |
| 每个有限常数都至少为 4 | `KLS.CenteredExponential.four_le_of_poincare_constant` | `KLS/CenteredExponential.lean` |
| 指数测度的常数下界 | `KLS.CenteredExponential.four_le_poincareConstant` | `KLS/CenteredExponential.lean` |
| 对数凹密度类成员 | `KLS.CenteredExponential.hasLogConcaveDensity`, `...isKLSMeasure` | `KLS/ExponentialDensity.lean` |
| 全类可容许性与精确常数 | `KLS.CenteredExponential.admissible`, `...poincareConstant_eq_four` | `KLS/ExponentialFullClass.lean` |
| 普适最优常数下界 4 | `KLS.four_le_universalPoincareConstant` | `KLS/ExponentialFullClass.lean` |
| 普适范围 | `KLS.Final.universalPoincareRange`（对 KLS500 为 `4 ≤ C_* ≤ 500`） | `FinalKLSRange.lean` |

对应的纯代数引理在 `KLS/RouteArithmetic.lean`：

```lean
theorem exponential_moment_ratio_algebra (a : ℝ) (ha : 0 < a)
    (ha2 : a < 1 / 2) :
    (1 / (1 - 2 * a) - (1 / (1 - a)) ^ 2) /
      (a ^ 2 / (1 - 2 * a)) = 1 / (1 - a) ^ 2 := by
  have ha0 : a ≠ 0 := ne_of_gt ha
  have h1 : 1 - a ≠ 0 := by linarith
  have h2 : 1 - 2 * a ≠ 0 := by linarith
  field_simp [ha0, h1, h2]
  <;> ring

theorem four_le_of_scalar_ratio_bounds (C : ℝ)
    (hC : ∀ a : ℝ, 0 < a → a < 1 / 2 → 1 / (1 - a) ^ 2 ≤ C) :
    4 ≤ C := ...
```

解析部分的 KLS500 声明是：
`KLS.CenteredExponential.variance_test`、`KLS.CenteredExponential.energy_test`、
`KLS.ExponentialPoincare.evariance_expMeasure_le`
（加权 Hardy 上界）、`KLS.CenteredExponential.poincareConstant_eq_four`（精确等于 4）。
这正对应本文 M9.2–M9.5 的各段。

---

## M9.8　可复算的数值检查

取若干有理 \(a\)，由 (M9.1) 计算理论值：

| \(a\) | \(1/(1-a)^2\) |
|---:|---:|
| \(0.4\) | \(2.777\ldots\) |
| \(0.49\) | \(3.844\ldots\) |
| \(0.499\) | \(3.984\ldots\) |
| \(0.4999\) | \(3.9984\ldots\) |

也可从原始定义直接看出：分子
\(\frac{1}{1-2a}-\frac{1}{(1-a)^2}>0\) 且分母
\(\frac{a^2}{1-2a}>0\)（对 \(0<a<\frac12\)）。
数值检查不是证明；证明是 M9.3 的恒等式和 M9.4 的极限。KLS500 源码中
`exponential_moment_ratio_algebra`、`exponential_energy_expression_pos`、
`ratio_lt_four` 与 `four_le_of_scalar_ratio_bounds` 是这一段的机器核对版本。

---

## M9.9　结论

\[
\boxed{\
\begin{gathered}
\mu=\mathcal L(Y-1),\quad Y\sim\operatorname{Exp}(1),\\
\mu\text{ 一维各向同性且对数凹},\qquad
\operatorname{Var}_\mu(f_a)
 = \frac{a^2}{(1-2a)(1-a)^2},\qquad
\mathbb E_\mu[(f_a')^2]=\frac{a^2}{1-2a},\\
\frac{\operatorname{Var}_\mu(f_a)}
     {\mathbb E_\mu[(f_a')^2]}
 =\frac1{(1-a)^2}\ \longrightarrow\ 4,\quad a\uparrow\tfrac12,\\
C_P(\mu)=4,\qquad C_*\ge4.
\end{gathered}
\ }
\]

这也说明：SharpKLS 路线的下一个真正缺口不是下界 \(4\)（它已经由指数见证闭合），
而是如何把 Gaussian 的谱方法推广到一般对数凹测度，从而改进 \(C_*\) 的**上界**。

---

## 参考与外部验证

- 项目 KLS500：[HongruZhao/KLS500](https://github.com/HongruZhao/KLS500)
  （源码中的 `KLS/CenteredExponential.lean`、`KLS/ExponentialDensity.lean`、
  `KLS/ExponentialPoincareScalar.lean`、`KLS/ExponentialFullClass.lean`、`FinalKLSRange.lean`）。
- 端点报告：[Dimension-free KLS bounds in Lean](https://zenodo.org/records/23229034)
  （Poincaré constant 500，摘要明确写有指数律的精确最优 Poincaré 常数 4）。
- KLS 综述性上下文：[KLS after its proofs](https://human-ai-mathematics.github.io/kls-conjecture-search/kls-after-proofs/)
  （解释 \(C_*\) 的上下界与常数 4 的指数例子）。
- 指数 Poincaré 不等式经典来源：S. Bobkov, M. Ledoux,
  *Poincaré's inequalities and Talagrand's concentration phenomenon for the exponential distribution*,
  Probability Theory and Related Fields 107 (1997), 383–400（给出指数律常数 \(4\) 及其尖锐性）。
- M1–M8 基准文档：`SharpKLS_M1-M8_证明整理.md`（用户提供）。
