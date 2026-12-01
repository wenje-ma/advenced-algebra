# week10

## 3.7-5

设 $n$ 个方程的 $n$ 元齐次线性方程组的系数矩阵 $A$ 的行列式等于零, 并且 $A$ 的 $\left(k,l\right)$ 元的代数余子式 $A_{kl}\ne0$. 证明:

$$
\eta_{1}=\begin{bmatrix}A_{k1}\\A_{k2}\\\vdots\\A_{kn}\end{bmatrix}
$$

是这个齐次线性方程组的一个基础解系.

## 3.7-7

设 $A_{1}$ 是 $s\times{}n$ 矩阵 $A=\left(a_{ij}\right)$ 的前 $s-1$ 行组成的子矩阵. 证明: 如果以 $A_{1}$ 为系数矩阵的齐次线性方程组的解都是方程

$$
a_{s1}x_{1}+a_{s2}x_{2}+\cdots+a_{sn}x_{n}=0
$$

的解, 则 $A$ 的第 $s$ 行可以由 $A$ 的前 $s-1$ 行线性表出.

## 3.8-1(1)

求下述数域 $K$ 上非齐次线性方程组的解集:

$$
\begin{cases}
x_{1}-5x_{2}+2x_{3}-3x_{4}=11,\\
-3x_{1}+x_{2}-4x_{3}+2x_{4}=-5,\\
-x_{1}-9x_{2}-4x_{4}=17,\\
5x_{1}+3x_{2}+6x_{3}-x_{4}=-1.
\end{cases}
$$

## 3.8-2

证明: $n$ 个方程的 $n$ 元非齐次线性方程组有唯一解当且仅当它的导出组只有零解.

## 3.8-4

证明: 如果 $\gamma_{0}$ 是非齐次线性方程组 (1) 的一个特解, $\eta_{1},\eta_{2},\cdots,\eta_{t}$ 是它的导出组的一个基础解系. 令

$$
\gamma_{1}=\gamma_{0}+\eta_{1},\gamma_{2}=\gamma_{0}+\eta_{2},\cdots,\gamma_{t}=\gamma_{0}+\eta_{t}.
$$

则非齐次线性方程组 (1) 的任意一个解 $\gamma$ 可以表示成

$$
\gamma=u_{0}\gamma_{0}+u_{1}\gamma_{1}+u_{2}\gamma_{2}+\cdots+u_{t}\gamma_{t},
$$

其中

$$
u_{0}+u_{1}+u_{2}+\cdots+u_{t}=1.
$$

## 4.1-1

设

$$
A=\left[\begin{array}{ccc}
\lambda&0&0\\
0&\lambda&0\\
0&0&\lambda
\end{array}\right],
B=\left[\begin{array}{ccc}
0&1&0\\
0&0&1\\
0&0&0
\end{array}\right].
$$

求 $A+B$.

## 4.1-3

设 $I$ 是 $n$ 级单位矩阵, $J$ 是元素全为 $1$ 的 $n$ 级矩阵. 设

$$
M=\left[\begin{array}{cccc}
k&\lambda&\cdots&\lambda\\
\lambda&k&\cdots&\lambda\\
\vdots&\vdots&&\vdots\\
\lambda&\lambda&\cdots&k
\end{array}\right]_{n\times{}n}.
$$

把 $M$ 表示成 $xI+yJ$ 的形式, 其中 $x,y$ 是待定系数.
