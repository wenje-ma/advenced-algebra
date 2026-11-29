# week2

> **定义 1.3.1 (数域)**
> 
> 设 $K$ 是复数集的一个子集, 如果 $K$ 满足: (1) $0,1\in{}K$; (2) 对加, 减, 乘, 除(除数不为 $0$) 四种运算封闭, 那么称 $K$ 是一个数域.

> **命题 2.1.1 (二元一次方程组有唯一解的判别)**
> 
> 两个方程的二元一次方程组有唯一解的充分必要条件是它的系数行列式不等于 $0$; 此时唯一解由 Cramér 公式给出, 即两个分数的分子分别是将系数行列式的第 $1$ 列, 第 $2$ 列换成方程组的常数项得到的 $2$ 阶行列式.

> **定义 2.2.1 ($n$ 阶行列式)**
> 
> $n$ 阶行列式是 $n!$ 项的代数和, 其中每一项都是位于不同行, 不同列的 $n$ 个元素的乘积, 把这 $n$ 个元素按照行指标成自然序排好位置, 当列指标所成排列是偶排列时, 该项带正号; 奇排列时, 该项带负号. 即 $\left|\begin{array}{cccc}a_{11}&a_{12}&\cdots&a_{1n}\\a_{21}&a_{22}&\cdots&a_{2n}\\\vdots&\vdots&&\vdots\\a_{n1}&a_{n2}&\cdots&a_{nn}\end{array}\right|=\sum_{j_{1}j_{2}\cdots{}j_{n}}\left(-1\right)^{\tau\left(j_{1}j_{2}\cdots{}j_{n}\right)}a_{1j_{1}}a_{2j_{2}}\cdots{}a_{nj_{n}}$.

## 1.2-8

一个投资者想把 $1$ 万元投给 $3$ 个企业 $A_{1},A_{2},A_{3}$, 所得的利润率分别是 $12\%,15\%,22\%$. 如果他投给 $A_{1}$ 的钱等于投给 $A_{2}$ 与 $A_{3}$ 的钱的和, 求总利润 $l$(千元) 的最大值和最小值. 此时分别投给 $A_{1},A_{2},A_{3}$ 各多少千元?

### 解答 1.2-8

设投给 $A_{1},A_{2},A_{3}$ 的钱分别为 $x_{1},x_{2},x_{3}$(千元). 总投资 $10$ 千元, 且 $x_{1}=x_{2}+x_{3}$.

由 $x_{1}=x_{2}+x_{3}$ 及 $x_{1}+x_{2}+x_{3}=10$, 得

$$
2x_{1}=10\Rightarrow{}x_{1}=5,x_{2}+x_{3}=5.
$$

总利润

$$
l=0.12x_{1}+0.15x_{2}+0.22x_{3}=0.12\times5+0.15x_{2}+0.22x_{3}=0.6+0.15x_{2}+0.22x_{3}.
$$

由 $x_{2}=5-x_{3}$, 代入:

$$
l=0.6+0.15\left(5-x_{3}\right)+0.22x_{3}=0.6+0.75-0.15x_{3}+0.22x_{3}=1.35+0.07x_{3}.
$$

由于投资额非负: $x_{2}\ge0,x_{3}\ge0$, 故 $0\le{}x_{3}\le5$.

当 $x_{3}=0$ 时, $l$ 取最小值 $1.35$, 此时 $x_{1}=5,x_{2}=5,x_{3}=0$.

当 $x_{3}=5$ 时, $l$ 取最大值 $1.35+0.07\times5=1.7$, 此时 $x_{1}=5,x_{2}=0,x_{3}=5$.

故总利润 $l$ 的最小值为 $1.35$ 千元(投给 $A_{1}$ 五千, $A_{2}$ 五千, $A_{3}$ 零), 最大值为 $1.7$ 千元(投给 $A_{1}$ 五千, $A_{2}$ 零, $A_{3}$ 五千).

$\blacksquare$

## 1.3-1

令

$$
\mathbb{Q}\left(i\right)=\left\{a+bi\mid{}a,b\in\mathbb{Q}\right\},
$$

证明: $\mathbb{Q}\left(i\right)$ 是一个数域.

### 解答 1.3-1

由**定义 1.3.1 (数域)** 的要求, 需验证 $\mathbb{Q}\left(i\right)$ 满足 $0,1\in{}K$ 且对加, 减, 乘, 除四种运算封闭.

验证 $0,1\in\mathbb{Q}\left(i\right)$. 由**定义 1.3.1 (数域)** 第 (1) 条, 显然 $0=0+0\cdot{}i\in\mathbb{Q}\left(i\right)$, $1=1+0\cdot{}i\in\mathbb{Q}\left(i\right)$.

验证对加法封闭. 由**定义 1.3.1 (数域)** 第 (2) 条, 任取

$$
\alpha=a+bi,\beta=c+di\in\mathbb{Q}\left(i\right),
$$

其中 $a,b,c,d\in\mathbb{Q}$, 则

$$
\alpha+\beta=\left(a+c\right)+\left(b+d\right)i.
$$

由于有理数对加法封闭 (有理数域对四则运算的封闭性), $a+c\in\mathbb{Q}$, $b+d\in\mathbb{Q}$, 故 $\alpha+\beta\in\mathbb{Q}\left(i\right)$.

验证对减法封闭. 由**定义 1.3.1 (数域)** 第 (2) 条, 同上,

$$
\alpha-\beta=\left(a-c\right)+\left(b-d\right)i,
$$

且 $a-c\in\mathbb{Q}$, $b-d\in\mathbb{Q}$ (有理数域对四则运算的封闭性), 故 $\alpha-\beta\in\mathbb{Q}\left(i\right)$.

验证对乘法封闭. 由**定义 1.3.1 (数域)** 第 (2) 条,

$$
\alpha\beta=\left(a+bi\right)\left(c+di\right)=\left(ac-bd\right)+\left(ad+bc\right)i.
$$

由于有理数对加, 减, 乘封闭 (有理数域对四则运算的封闭性), $ac-bd\in\mathbb{Q}$, $ad+bc\in\mathbb{Q}$, 故 $\alpha\beta\in\mathbb{Q}\left(i\right)$.

验证对除法封闭. 由**定义 1.3.1 (数域)** 第 (2) 条, 设 $\beta=c+di\ne0$, 则 $c^{2}+d^{2}\ne0$, 且

$$
\frac{\alpha}{\beta}=\frac{a+bi}{c+di}=\frac{\left(a+bi\right)\left(c-di\right)}{\left(c+di\right)\left(c-di\right)}=\frac{ac+bd}{c^{2}+d^{2}}+\frac{bc-ad}{c^{2}+d^{2}}i.
$$

由于有理数对加, 减, 乘, 除(除数不为 $0$) 封闭 (有理数域对四则运算的封闭性), $\frac{ac+bd}{c^{2}+d^{2}}\in\mathbb{Q}$, $\frac{bc-ad}{c^{2}+d^{2}}\in\mathbb{Q}$, 故 $\frac{\alpha}{\beta}\in\mathbb{Q}\left(i\right)$.

综上, $\mathbb{Q}\left(i\right)$ 满足**定义 1.3.1 (数域)** 的全部条件, 故 $\mathbb{Q}\left(i\right)$ 是一个数域.

$\blacksquare$

## 2.1-1(1)

求排列 $315462$ 的逆序数, 并且指出它的奇偶性.

### 解答 2.1-1(1)

由逆序, 逆序数与奇偶排列, 逐位统计逆序:

- $3$ 后面比 $3$ 小的数有 $1,2$, 贡献 $2$ 个逆序;
- $1$ 后面没有比 $1$ 小的数, 贡献 $0$;
- $5$ 后面比 $5$ 小的数有 $4,2$, 贡献 $2$;
- $4$ 后面比 $4$ 小的数有 $2$, 贡献 $1$;
- $6$ 后面比 $6$ 小的数有 $2$, 贡献 $1$;
- $2$ 后面没有比 $2$ 小的数, 贡献 $0$.

故

$$
\tau\left(315462\right)=2+0+2+1+1+0=6.
$$

由逆序, 逆序数与奇偶排列, $\tau=6$ 为偶数, 故 $315462$ 是偶排列.

$\blacksquare$

## 2.1-1(4)

求排列 $7654321$ 的逆序数, 并且指出它的奇偶性.

### 解答 2.1-1(4)

由逆序, 逆序数与奇偶排列, 这是 $7$ 元排列的完全倒序排列, 逆序数为

$$
\tau\left(7654321\right)=6+5+4+3+2+1+0=21.
$$

由逆序, 逆序数与奇偶排列, $\tau=21$ 为奇数, 故 $7654321$ 是奇排列.

$\blacksquare$

## 2.1-1(7)

求排列 $123456789$ 的逆序数, 并且指出它的奇偶性.

### 解答 2.1-1(7)

由逆序, 逆序数与奇偶排列, 这是自然序排列, 没有逆序, 故

$$
\tau\left(123456789\right)=0.
$$

由逆序, 逆序数与奇偶排列, $\tau=0$ 为偶数, 故 $123456789$ 是偶排列.

$\blacksquare$

## 2.1-2

求下列 $n$ 元排列的逆序数:

(1) $\left(n-1\right)\left(n-2\right)\cdots21n$;

(2) $23\cdots\left(n-1\right)n1$.

### 解答 2.1-2

由逆序, 逆序数与奇偶排列:

(1) 排列 $\left(n-1\right)\left(n-2\right)\cdots21n$ 中, 前 $n-1$ 个数是完全倒序, 最后一个数 $n$ 最大, 不产生逆序. 前 $n-1$ 个数的逆序数为

$$
\left(n-2\right)+\left(n-3\right)+\cdots+1+0=\frac{\left(n-2\right)\left(n-1\right)}{2}.
$$

故

$$
\tau=\frac{\left(n-1\right)\left(n-2\right)}{2}.
$$

(2) 排列 $23\cdots\left(n-1\right)n1$ 中, 数 $1$ 排在最后, 前面的 $n-1$ 个数 $2,3,\cdots,n$ 都比 $1$ 大, 每个数都与 $1$ 构成一个逆序. 其余数之间均为自然序, 不产生逆序. 故

$$
\tau=n-1.
$$

$\blacksquare$

## 2.1-8

利用 $2$ 阶行列式, 判断下述二元一次方程组是否有唯一解, 并且有唯一解时, 求出这个解:

$$
\begin{cases}
2x_{1}-3x_{2}=7,\\
5x_{1}+4x_{2}=6.
\end{cases}
$$

### 解答 2.1-8

系数行列式为

$$
\left|\begin{array}{rr}
2&-3\\
5&4
\end{array}\right|=2\times4-\left(-3\right)\times5=8+15=23\ne0.
$$

由**命题 2.1.1 (二元一次方程组有唯一解的判别)**, 方程组有唯一解.

由该命题给出的 Cramér 公式:

$$
x_{1}=\frac{\left|\begin{array}{rr}7&-3\\6&4\end{array}\right|}{23}=\frac{7\times4-\left(-3\right)\times6}{23}=\frac{28+18}{23}=\frac{46}{23}=2,
$$

$$
x_{2}=\frac{\left|\begin{array}{rr}2&7\\5&6\end{array}\right|}{23}=\frac{2\times6-7\times5}{23}=\frac{12-35}{23}=\frac{-23}{23}=-1.
$$

故唯一解为 $\left(x_{1},x_{2}\right)=\left(2,-1\right)$.

$\blacksquare$
