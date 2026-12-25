---
title: "计算三斐波那契数列的通项公式"
categories: ["代数"]
---

本文中我们将利用矩阵对角化计算三斐波那契数列的通项公式，并给出用浮点数的实现。

## 计算通项

### 对角化的引入

三斐波那契数列（Tribonacci sequence）是指满足如下线性递推关系的数列：
$$
a_{n+1} = a_{n} + a_{n-1} + a_{n-2}.
$$

我们不妨设函数：
$$
\begin{array}{cccc}
t': & \mathbb{R}^3 & \to & \mathbb R \\
& (a_{n}, a_{n-1}, a_{n-2}) & \mapsto & a_{n+1}
\end{array},
$$
不难发现，这个映射是线性的，即对任何向量，均有：
$$
t'(a) + t'(b) = t'(a+b), \; \forall a, b \in \mathbb R^3.
$$
我们知道欧几里得空间上的线性映射均有矩阵表示，而这个映射的矩阵表示自然为：
$$
T' = \begin{pmatrix} 1 & 1 & 1 \end{pmatrix}.
$$

这个映射很好的捕获了递推关系，但是却丢失了信息，因为映射的陪域的维数小于域的维数。
为了寻找能保持所有信息的映射，我们需要寻找陪域和域的维数相等的映射，即寻找一个自同态，这样这个映射的矩阵一定是方阵。
不难想到，我们可以使用下面的映射：
$$
\begin{array}{cccc}
t: & \mathbb{R}^3 & \to & \mathbb{R}^3 \\
& (a_{n}, a_{n-1}, a_{n-2}) & \mapsto & (a_{n+1}, a_{n}, a_{n-1})
\end{array},
$$
这个映射同样保持了线性，其矩阵为
$$
T = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0\end{pmatrix}.
$$

由于这个映射是自同态，我们可以用它来生成三斐波那契数列中的任意项，有：
$$
\begin{aligned}
a_n &= \mathrm{Proj}_3 \circ (a_{n+2}, a_{n+1}, a_n) \\
&= \mathrm{Proj}_3 \circ t(a_{n+1}, a_{n}, a_{n-1}) \\
&= \mathrm{Proj}_3 \circ t \circ t (a_{n}, a_{n-1}, a_{n-2}) \\
&= \mathrm{Proj}_3 \circ t^n (a_2, a_1, a_0) \\
&= \mathrm{Proj}_3 \circ t^n(1, 1, 0).
\end{aligned}
$$
这里$\mathrm{Proj}\_3$表示取第三个分量。
用矩阵表示，我们有：
$$
a_n = \begin{pmatrix} 0 & 0 & 1 \end{pmatrix} T^n \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}
$$

我们需要进一步化简$T^n$。
若矩阵$T$可对角化，那么有：
$$
T = P D P^{-1} \implies T^n = (P D P^{-1})^n = P D^n P^{-1},
$$
而对角化矩阵的幂是非常容易计算的：
$$
D = \mathrm{diag}(\lambda_1, \lambda_2, \lambda_3) \implies D^n = \mathrm{diag}(\lambda_1^n, \lambda_2^n, \lambda_3^n).
$$
因此，我们寻求将$T$对角化。

### 计算对角矩阵

为将 $T$ 对角化，我们首先计算其特征多项式：
$$
\chi_T(\lambda) = \det(\lambda I - T) = \lambda^3 - \lambda^2 - \lambda - 1.
$$
注意这里我们选择使用 $\det (\lambda I - T)$ 这一定义，这样可以保证特征多项式是首一多项式，方面后面的计算。
借助 CAS，我们发现这个特征多项式有一个实根和两个复根：
$$
\begin{aligned}
\lambda_1 &= \frac{1 + \sqrt[3]{19 + 3 \sqrt{33}} + \sqrt[3]{19 - 3\sqrt{33}}}{3} \approx 1.839 \\
\lambda_2 &= \frac{1 - \lambda_1}{2} + \frac{i}{2} \sqrt{\frac{4}{\lambda_1} - (1 - \lambda_1)^2} \approx -0.4196 + 0.6063i\\
\lambda_3 &= \frac{1 - \lambda_1}{2} - \frac{i}{2} \sqrt{\frac{4} {\lambda_1} - (1 - \lambda_1)^2} \approx -0.4196 - 0.6063i
\end{aligned}.
$$

由于具有复根，这个矩阵无法在实数域上对角化；但另一方面，由于没有重根，它可以在复数域上对角化，对角矩阵为：
$$
D = \begin{pmatrix} \lambda_1 & 0 & 0 \\ 0 & \lambda_2 & 0 \\ 0 & 0 & \lambda_3 \end{pmatrix}.
$$
如果一个线性递推数列的矩阵形式无法对角化，我们可以寻求将其写为若尔当标准型。

### 计算通项

为了从对角矩阵得到通项，我们可以从上文的对角化公式出发，尝试计算转移矩阵$P$。
但是由于特征值非常复杂，这个计算是不太可行的。
我们可以转换思路，由于我们知道最终的通项一定会写成
$$
a_n = \begin{pmatrix} 0 & 0 & 1 \end{pmatrix} P D^n P^{-1} \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix},
$$
的形式，而 $P$ 又是线性变换的矩阵，因此最后的通项一定是一个三次多项式：
$$
a_n = c_1 \lambda_1^n + c_2 \lambda_2^n + c_3 \lambda_3^n,
$$
于是我们可以使用待定系数法：
$$
\left\{
\begin{aligned}
c_1 + c_2 + c_3 &= a_0 = 0, \\
c_1 \lambda_1 + c_2 \lambda_2 + c_3 \lambda_3 &= a_1 = 1, \\
c_1 \lambda_2^2 + c_2 \lambda_2^2 + c_3 \lambda_3^2 &= a_2 = 1.
\end{aligned}
\right.
$$

实际上我们还可以进一步进行简化。
如果我们将三斐波那契数列整体后移一位，记
$$
b_{n+1} = a_{n}, \; b_0 = b_1 = 0, \; b_2 = 1,
$$
那么递推关系完全保持不变，但是待定系数法的方程会变为
$$
\left\{
\begin{aligned}
c_1 + c_2 + c_3 &= b_0 = 0, \\
c_1 \lambda_1 + c_2 \lambda_2 + c_3 \lambda_3 &= b_1 = 0, \\
c_1 \lambda_2^2 + c_2 \lambda_2^2 + c_3 \lambda_3^2 &= b_2 = 1.
\end{aligned}
\right.
$$
现在设
$$
V = \begin{pmatrix}
1 & \lambda_1 & \lambda_1^2 \\
1 & \lambda_2 & \lambda_2^2 \\
1 & \lambda_3 & \lambda_3^2 \\
\end{pmatrix},
$$
我们需要求解方程：
$$
V^T \begin{pmatrix} c_1 \\ c_2 \\ c_3 \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix},
$$
形如 $V$ 的矩阵称作范德蒙德矩阵（Vandermonde matrix），对这种矩阵来说，只要每一行各不相同，那么这个矩阵就是可逆的，因此我们计算
$$
\begin{pmatrix} c_1 \\ c_2 \\ c_3 \end{pmatrix} = {\left(V^{T}\right)}^{-1} \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}.
$$

由于我们将数列平移了一位，右侧的列向量中只有一个非零的值，因此我们实际上只需要计算 ${V^{-1}}^T$ 的最后一列，即 $V^{-1}$ 的最后一行即可。

我们知道，范德蒙德矩阵的逆矩阵满足：
$$
V^{-1} = \begin{pmatrix} L_{0,0} & \cdots & L_{0,n} \\ \vdots & \ddots & \vdots \\ L_{n,0} & \cdots & L_{n,n} \end{pmatrix},
$$
其中$L\_{ij}$由下列多项式的系数确定：
$$
L_j(x) = \sum_{i = 0}^n L_{i,j} x^i = \frac{p(x)}{(x - \lambda_j) p'(\lambda_j)}, \; p(x) = \prod_{i=0}^n (x - \lambda_i) = \chi_T(x).
$$
我们只需要最后一行，即该多项式的最高次项的系数。
注意到多项式 $L\_j$ 分子上的多项式是首一多项式，因此系数只由分母决定，有
$$
c_i = L_{n,(i-1)} = \frac{1}{p'(\lambda_i)}.
$$

综上所述，我们计算了数列 $b\_n$ 的通项：
$$
\begin{aligned}
b_n &= \frac{\lambda_1^n}{3 \lambda_1^2 - 2\lambda_1 - 1} + \frac{\lambda_2^n}{3 \lambda_2^2 - 2\lambda_2 - 1} + \frac{\lambda_3^n}{3 \lambda_3^2 - 2\lambda_3 - 1} \\
&= \frac{\lambda_1^n}{3 \lambda_1^2 - 2\lambda_1 - 1} + 2\Re (\frac{\lambda_2^n}{3 \lambda_2^2 - 2\lambda_2 - 1}).
\end{aligned}
$$
而将该数列平移一位即可得到原数列的通项。

更一般地，我们有：

对任何线性递推数列，若其递推矩阵 $T \in \mathcal{M}_n$ 具有 $n$ 个不同的特征值$\lambda\_1, \dots, \lambda\_n \in \mathbb C$，并且其初始条件为
$$a_0 = a_1 = \cdots = a_{n-2} = 0, \; a_{n-1} = 1,$$
则其通项为：
$$a_k = \sum_{i=1}^n \frac{\lambda_i^k}{\chi_T'(\lambda_i)},$$
其中$\chi_T$是矩阵的首一特征多项式。
{: .proposition}

如果读者了解数列生成函数相关知识，那么不难发现在这个特殊情况下生成函数的分母就是特征多项式，而上述计算方法其实就是分母多项式的因式分解。

对有相同特征值的情况下，若递推矩阵仍可对角化，那么仍可使用类似的方法；而若递推矩阵无法再对角化，则需要计算若尔当标准型的高次幂。
这个算法又与生成函数的部分因式分解比较相似。

## 浮点运算

### 数值精度

现在，最后的问题是我们能利用浮点数精确计算到数列的第多少项；特别地，我们能否用浮点数（`f32` 和 `f64`）精确计算能被 32 位整型表示的所有项。
为了回答这个问题，我们需要给出浮点误差的保守估计。

对单精度浮点而言，这个答案显然是否定的。
注意到 IEC 60559 标准中 32 位浮点数的尾数只有 24 位，因此其甚至无法精确表示答案本身，遑论计算过程中误差的影响。
事实上，$a_{30}=29\,249\,425$ 已经是一个无法由 `f32` 精确表示的奇数。

现在我们来讨论双精度浮点的误差问题。
对双精度浮点，我们记单位舍入误差为 $u=2^{-53}$，并假设浮点运算采用舍入到最近模式，且计算过程中没有上溢或下溢。
对于上面的两个特征根，注意到：
$$
\vert \lambda_1 \vert > 1, \; \vert \lambda_2 \vert = \vert \lambda_3 \vert \approx 0.74 < 1,
$$
在 $n$ 比较大的时候，通项基本由实数根主导，因此我们可以认为误差的主要来源是 $\lambda_1$ 所在的实数项。
此外，计算式中也不存在两个相近的数相减导致的灾难性抵消，因此误差应该主要来自特征根的估计、计算高次幂和浮点除法。
由于我们最后进行舍入，我们分别考虑这三项的绝对误差。

首先，我们的特征根也是通过浮点计算得到的，因此会带有固有的浮点误差，而这些误差会在计算中进一步传播。
我们用带圆圈的符号来表示浮点计算、用 $\hat \cdot$ 来表示浮点数的估计，以区别精确的实数计算，设浮点算数计算出的实特征根为
$$
\hat \lambda = \lambda + \delta, \; \vert \delta \vert = \mathcal{O}(u),
$$
其中$\delta$是浮点误差，数量级大约和$u$相差不大，并记
$$
f(n; \lambda) = \frac{\lambda^n}{p'(\lambda)} = \frac{\lambda^n}{3\lambda^2 - 2\lambda - 1},
$$
表示实特征值对应的项，那么我们首先计算绝对误差$f(n; \hat \lambda) - f(n; \lambda)$。
利用泰勒展开，我们知道
$$
\begin{aligned}
f(n; \hat \lambda) - f(n; \lambda) &= f'(n; \lambda) \delta + \mathcal{O}(\delta^2) \\
&\approx \left( \frac{n \lambda^{n-1}}{p'(\lambda)} - \frac{\lambda^n p''(\lambda)}{\left(p'(\lambda)\right)^2}\right) \delta \\
&= \frac{\lambda^{n-1}}{\left(p'(\lambda)\right)^2} \left( n p'(\lambda) - \lambda p''(\lambda) \right) \delta,
\end{aligned}
$$
其中求导是关于 $\lambda$ 进行的。忽略关于 $\delta$ 的高阶项，绝对误差为 $\mathcal{O}(n\lambda^n u)$，而相对误差为 $\mathcal{O}(nu)$。
我们在误差最大的 $a_{37}$ 处估计这一项。
此时 $n=38$，并且 $f(38;\lambda_1)\approx a_{37}$，因此
$$
\frac{\vert \Delta f \vert}{\vert f \vert}
\approx \left\vert \frac{38}{\lambda_1} - \frac{p''(\lambda_1)}{p'(\lambda_1)} \right\vert \vert \delta \vert
\approx 19.0 \vert \delta \vert.
$$
若取 $\vert \delta \vert \approx u$ 作为数量级估计，便得到绝对误差
$$
\vert \Delta f \vert \approx 19.0 u \cdot a_{37} \approx 4.4 \times 10^{-6}.
$$
即使根的实际计算误差是若干个 $u$，也只是将上述结果乘以相应的小常数。

然后，我们来考虑浮点高次幂的误差。
对浮点乘法，一般来说有
$$x \otimes y = x \times y \times (1 + \delta), \; \vert \delta \vert \le u.$$
$n$ 次乘法积累的相对误差的大小不超过 $(1+u)^n-1\approx nu$。
即使不按快速幂所需的 $\mathcal{O}(\log n)$ 次乘法估计，而保守地按 $n$ 次乘法计算，高次幂积累的相对误差也因此只有 $\mathcal{O}(n\cdot u)$ 大小。
32 位有符号整数能表示的最后一项是 $a_{37}=2\,082\,876\,103$，下一项 $a_{38}=3\,831\,006\,429$ 已经溢出。
计算 $a_{37}$ 时，代入平移后的通项有 $n=38$，仅上述幂运算造成的绝对误差量级也约为
$$
38u\cdot a_{37}\approx 8.8\times 10^{-6}.
$$

最后，我们来检查除法，浮点除法的误差一般定为
$$
x \oslash y = (x/y) \cdot (1 + \delta), \; \vert \delta \vert \le u,
$$
因此，最后一次除法本身带来的绝对误差不超过 $u\vert x/y\vert$，在 $a_{37}$ 处的量级约为
$$
u \cdot a_{37} \approx 2.3 \times 10^{-7}.
$$
分母 $3\lambda^2-2\lambda-1$ 的求值也只包含固定几次乘法和减法，其相对误差同样为 $\mathcal{O}(u)$，不会改变上述估计的数量级。至于两个复数项，它们的模随 $n$ 增大而衰减，其计算也只贡献很小的绝对误差。

综合以上考虑，取 $\vert \delta \vert \approx u$ 时，$a_{37}$ 处上述三项的绝对误差合计约为
$$
4.4 \times 10^{-6} + 8.8 \times 10^{-6} + 2.3 \times 10^{-7}
\approx 1.34 \times 10^{-5}.
$$
这些估计关于 $u$ 都是线性的，即便为根的计算、分母求值、复数项及其余未逐项展开的运算再留出数十至上百个 $u$ 的余量，总误差仍远小于 $1/2$。
对于 $n\ge 3$，实根项的上述误差估计随 $n$ 增大；$n=1,2$ 又可以直接核验，因此 $a_{37}$ 确实代表了这里的最坏情形。
综上所述，`f64` 足以完成这里的任务：计算结果经 `std::round` 后，可以精确恢复所有能用 `int32_t` 表示的项。

### 示例代码

让我们实际利用 Curry-Howard 同构，并用下面的代码来进行计算和验证：
```cpp
// For some reason std::pow for std::complex is not constexpr, and we need our own implementation.
template <typename T>
constexpr auto constexpr_pow_int(std::complex<T> base, int exp)
    pre(exp >= 0)
{
    std::complex<T> result{T{1}, T{0}};
    while (exp > 0) {
        if (exp & 1) { result *= base; }
        exp >>= 1;
        if (exp > 0) { base *= base; }
    }
    return result;
}

constexpr auto tribonacci_poly(int n) {
    // Compile-time floating point operations have lots of caveats (like the above function), but that's problems for another day.
    constexpr double lambda_1 = (1.0 + std::cbrt(19.0 + 3.0 * std::sqrt(33.0)) + std::cbrt(19 - 3.0 * std::sqrt(33.0))) / 3.0;
    constexpr std::complex<double> lambda_2{(1.0 - lambda_1) / 2.0, 0.5f * std::sqrt(4.0 / lambda_1 - (1.0 - lambda_1) * (1.0 - lambda_1))};
    
    auto p1 = std::pow(lambda_1, n) / (3.0 * lambda_1 * lambda_1 - 2.0 * lambda_1 - 1.0);
    auto p2 = constexpr_pow_int(lambda_2, n) / (3.0 * lambda_2 * lambda_2 - 2.0 * lambda_2 - 1.0);
    return static_cast<int32_t>(std::round(p1 + 2.0 * std::real(p2)));
}

template <int level>
struct TribonacciContainer {
    static constexpr int32_t val = TribonacciContainer<level - 1>::val + TribonacciContainer<level - 2>::val + TribonacciContainer<level - 3>::val;
    static_assert(val == tribonacci_poly(level+1));
};

template<> struct TribonacciContainer<0> { static constexpr int32_t val = 0; };
template<> struct TribonacciContainer<1> { static constexpr int32_t val = 1; };
template<> struct TribonacciContainer<2> { static constexpr int32_t val = 1; };

template <std::size_t N>
constexpr auto make_tribonacci_table() {
    return []<std::size_t... Is>(std::index_sequence<Is...>) {
        return std::array{ TribonacciContainer<Is>::val... };
    }(std::make_index_sequence<N>{});
}
constexpr auto tribonacci_table = make_tribonacci_table<38>();
```
