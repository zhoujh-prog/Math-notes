# ε–δ 方法：实分析复习笔记

设 $(X,d_X)$、$(Y,d_Y)$ 为度量空间，$E\subseteq X$，$f\colon E\to Y$。下文用 $B(p,r)$ 表示相应度量下的开球。

## 1. 函数极限与序列判别

设 $p$ 是 $E$ 的聚点，$q\in Y$。定义 $\lim_{x\to p,\,x\in E}f(x)=q$ 为

```math
\forall\varepsilon>0\;\exists\delta>0\;\forall x\in E:
\quad 0<d_X(x,p)<\delta\ \Longrightarrow\ d_Y(f(x),q)<\varepsilon.
```

**序列判别。** 上式等价于对每个满足 $x_n\in E\setminus\{p\}$ 且 $x_n\to p$ 的序列，都有 $f(x_n)\to q$。

正向直接使用收敛定义。反向若 ε–δ 条件失败，固定一个使其失败的 $\varepsilon_0>0$，依次取 $\delta=1/n$，得到

```math
0<d_X(x_n,p)<1/n,\qquad d_Y(f(x_n),q)\ge\varepsilon_0.
```

这给出趋于 $p$ 的反例序列。由于 $p$ 是聚点，至少存在一个这样的趋近序列，故函数极限的唯一性也可由序列极限的唯一性推出。

**连续性的三个表述。** 对 $p\in E$，$f$ 在 $p$ 连续等价于对任意 $\varepsilon>0$，存在 $\delta>0$ 使 $f(E\cap B(p,\delta))\subseteq B(f(p),\varepsilon)$，也等价于 $x_n\to p$ 蕴含 $f(x_n)\to f(p)$，其中 $x_n\in E$。全局地，$f$ 连续当且仅当每个 $Y$ 中开集的原像在 $E$ 中相对开。这来自逐点开球条件：原像内的每个点都有一个包含于原像的相对开球。反向对 $B(f(p),\varepsilon)$ 取原像即可。

## 2. 局部 Cauchy 判别：无需先猜极限

若 $Y$ 完备且 $p$ 是 $E$ 的聚点，令 $A_r=(E\cap B(p,r))\setminus\{p\}$。则

```math
\lim_{x\to p,\,x\in E} f(x)\text{ 存在}
\quad\Longleftrightarrow\quad
\lim_{r\downarrow0}\operatorname{diam} f(A_r)=0.
```

**证明。** 若极限为 $q$，可选 $r$ 使 $f(A_r)\subseteq B(q,\varepsilon/3)$，于是直径至多为 $2\varepsilon/3$。反之，取 $x_n\in A_{1/n}$。由直径条件，$(f(x_n))$ 是 Cauchy 序列，故收敛到某个 $q\in Y$。给定 $\varepsilon>0$，取 $r$ 使 $\operatorname{diam} f(A_r)<\varepsilon/2$，再取足够大的 $n$，使 $x_n\in A_r$ 且 $d_Y(f(x_n),q)<\varepsilon/2$。对任意 $x\in A_r$，用 $f(x_n)$ 作中间点就得 $d_Y(f(x),q)<\varepsilon$。

**完备性的作用。** 取 $E=\mathbb Q\setminus\{0\}$、$Y=\mathbb Q$，令 $f(x)=10^{-k(x)}\lfloor 10^{k(x)}\sqrt 2\rfloor$，其中 $k(x)=\lceil1/|x|\rceil$。当 $x\to0$ 时，$f(x)$ 在 $\mathbb R$ 中趋于 $\sqrt2$，所以局部直径趋于零，但在 $\mathbb Q$ 中没有极限。

## 3. 一致连续：把 δ 的选择移到取点之前

| 性质 | 量词顺序 | $\delta$ 的依赖 |
| --- | --- | --- |
| 在 $E$ 上连续 | $\forall p\in E\;\forall\varepsilon>0\;\exists\delta>0\;\forall x\in E$ | $\varepsilon$、$p$ |
| 在 $E$ 上一致连续 | $\forall\varepsilon>0\;\exists\delta>0\;\forall p,x\in E$ | $\varepsilon$ |

两行的结论均为 $d_X(x,p)<\delta\Rightarrow d_Y(f(x),f(p))<\varepsilon$。

**反例判别。** $f$ 不一致连续，当且仅当存在 $\varepsilon_0>0$ 与两列 $x_n,y_n\in E$，使 $d_X(x_n,y_n)\to0$ 而 $d_Y(f(x_n),f(y_n))\ge\varepsilon_0$ 对每个 $n$ 成立。正反两向分别使用一致连续定义和 $\delta=1/n$。

**紧致性如何给出一个公共 $\delta$。** 若 $E$ 紧致且 $f$ 连续，给定 $\varepsilon>0$，对每个 $p\in E$ 取 $r_p>0$，使 $z\in E\cap B(p,2r_p)$ 时 $d_Y(f(z),f(p))<\varepsilon/2$。从 $\{B(p,r_p):p\in E\}$ 取有限子覆盖，令 $\delta$ 为这组半径的最小值。若 $d_X(x,y)<\delta$，选一个覆盖 $x$ 的球 $B(p,r_p)$，则 $x,y$ 同在 $B(p,2r_p)$ 内。以 $f(p)$ 作中间点即可证明一致连续。若 $E$ 为空，结论直接成立。

**两个边界例子。**

- $f(x)=x^2$ 在 $\mathbb R$ 上连续。取 $x_n=n$、$y_n=n+1/n$，则 $|x_n-y_n|\to0$，但 $|x_n^2-y_n^2|=2+1/n^2$。
- $f(x)=\sqrt{x}$ 在 $[0,\infty)$ 上一致连续。由 $|\sqrt{x}-\sqrt{y}|\le\sqrt{|x-y|}$，可取 $\delta=\varepsilon^2$。紧致性是一致连续的充分条件。

## 4. 一致收敛：先选 N，再取 x

对 $f_n,f\colon E\to Y$，一致收敛的定义为

```math
\forall\varepsilon>0\;\exists N\;\forall n\ge N\;\forall x\in E:
\quad d_Y(f_n(x),f(x))<\varepsilon.
```

逐点收敛将 $\forall x\in E$ 放在 $\exists N$ 之前。比如 $f_n(x)=x^n$ 在 $[0,1]$ 上的逐点极限 $f$ 满足 $f(x)=0$（$x<1$）及 $f(1)=1$。取 $x_n=2^{-1/n}$，有 $|f_n(x_n)-f(x_n)|=1/2$，所以收敛不一致。

**一致极限保持连续性。** 若每个 $f_n$ 在 $p$ 连续且 $f_n\to f$ 一致，先固定一个足够大的 $n$，再由 $f_n$ 在 $p$ 的连续性选 $\delta$。当 $d_X(x,p)<\delta$ 时，下面三项各小于 $\varepsilon/3$：

```math
d_Y(f(x),f(p))
\le d_Y(f(x),f_n(x))
   +d_Y(f_n(x),f_n(p))
   +d_Y(f_n(p),f(p)).
```

第一项需要把同一个 $n$ 用在邻域内所有 $x$ 上，这正是一致收敛提供的条件。

## 5. 自测

1. 设 $E$ 在 $X$ 中稠密，$Y$ 完备。证明每个一致连续的 $f\colon E\to Y$ 都有唯一的一致连续延拓 $F\colon X\to Y$。
2. 对 $f_n(x)=x^n$，比较它在 $[0,a]$（$0<a<1$）和 $[0,1)$ 上的收敛。两个区间上的逐点极限均连续，为什么一致收敛的结论不同？
3. 回顾紧致性证明。若子覆盖使用 $B(p,r_p)$，连续性也只保证这个球内的函数值接近 $f(p)$，证明会卡在哪里？

<details>
<summary>提示</summary>

1. 取 $x_n\in E$ 且 $x_n\to x$，定义 $F(x)=\lim_n f(x_n)$。用一致连续性证明像序列是 Cauchy，再比较两种近似序列。验证延拓的一致连续性时，先在 $E$ 上使用误差 $\varepsilon/2$，然后取极限。
2. 在 $[0,a]$ 上用 $a^n$ 作统一上界。在 $[0,1)$ 上试 $x_n=2^{-1/n}$。
3. 覆盖球给出 $d_X(x,p)<r_p$。若 $d_X(x,y)<\delta\le r_p$，三角不等式只保证 $d_X(y,p)<2r_p$。

</details>

## 教材对照

- Walter Rudin, *Principles of Mathematical Analysis*, 3rd ed., McGraw-Hill, 1976。第 4 章 §§4.1–4.12 涵盖函数极限、连续性与紧致性，第 7 章 §§7.7–7.12 涵盖一致收敛及其与连续性的关系。[出版社目录](https://www.mheducation.com.sg/principles-of-mathematical-analysis-int-l-ed-9780070856134-asia)
