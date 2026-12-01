# week9

## 3.5-8

证明: 如果 $m\times{}n$ 矩阵 $A$ 的秩为 $r$, 则它的任何 $s$ 行组成的子矩阵 $A_{1}$ 的秩不小于 $r+s-m$.

## 3.5-13

设 $A$ 是 $s\times{}n$ 矩阵, $B$ 是 $l\times{}m$ 矩阵, $C$ 是 $s\times{}m$ 矩阵, 证明:

$$
\text{rank}\left(\begin{array}{cc}A&C\\0&B\end{array}\right)\ge\text{rank}\left(A\right)+\text{rank}\left(B\right).
$$

## 3.6-2

判断下述线性方程组有没有解, 有多少解.

$$
\begin{cases}
x_{1}+ax_{2}+a^{2}x_{3}+\cdots+a^{n-1}x_{n}=b_{1},\\
x_{1}+a^{2}x_{2}+a^{4}x_{3}+\cdots+a^{2\left(n-1\right)}x_{n}=b_{2},\\
\cdots\cdots\cdots\cdots\\
x_{1}+a^{s}x_{2}+a^{2s}x_{3}+\cdots+a^{s\left(n-1\right)}x_{n}=b_{s},
\end{cases}
$$

其中 $s<{}n$, $a\ne0$ 且当 $0<{}r<{}s$ 时, $a^{r}\ne1$.

## 3.6-4

已知线性方程组

$$
\begin{cases}
a_{11}x_{1}+a_{12}x_{2}+\cdots+a_{1n}x_{n}=b_{1},\\
a_{21}x_{1}+a_{22}x_{2}+\cdots+a_{2n}x_{n}=b_{2},\\
\cdots\cdots\cdots\cdots\\
a_{n1}x_{1}+a_{n2}x_{2}+\cdots+a_{nn}x_{n}=b_{n}
\end{cases}
$$

的系数矩阵 $A$ 的秩等于下述矩阵 $B$ 的秩:

$$
B=\left[\begin{array}{ccccc}
a_{11}&a_{12}&\cdots&a_{1n}&b_{1}\\
a_{21}&a_{22}&\cdots&a_{2n}&b_{2}\\
\vdots&\vdots&&\vdots&\vdots\\
a_{n1}&a_{n2}&\cdots&a_{nn}&b_{n}\\
b_{1}&b_{2}&\cdots&b_{n}&0
\end{array}\right].
$$

证明上述线性方程组有解.

## 3.7-1(1)

求下列数域 $K$ 上齐次线性方程组的一个基础解系, 并且写出它的解集.

$$
\begin{cases}
x_{1}-3x_{2}+x_{3}-2x_{4}=0,\\
-5x_{1}+x_{2}-2x_{3}+3x_{4}=0,\\
-x_{1}-11x_{2}+2x_{3}-5x_{4}=0,\\
3x_{1}+5x_{2}+x_{4}=0.
\end{cases}
$$

## 3.7-1(2)

求下列数域 $K$ 上齐次线性方程组的一个基础解系, 并且写出它的解集.

$$
\begin{cases}
3x_{1}-x_{2}+2x_{3}+x_{4}=0,\\
x_{1}+3x_{2}-x_{3}+2x_{4}=0,\\
-2x_{1}+5x_{2}+x_{3}-x_{4}=0,\\
3x_{1}+10x_{2}+x_{3}+4x_{4}=0,\\
-2x_{1}+15x_{2}-4x_{3}+4x_{4}=0.
\end{cases}
$$

## 3.7-4

证明: 设 $n$ 元齐次线性方程组的系数矩阵的秩为 $r$ $\left(r<{}n\right)$, 设 $\delta_{1},\delta_{2},\cdots,\delta_{m}$ 是方程组的解向量, 则

$$
\text{rank}\left\{\delta_{1},\delta_{2},\cdots,\delta_{m}\right\}\le{}n-r.
$$
