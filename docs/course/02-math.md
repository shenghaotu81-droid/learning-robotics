# 02　数学建模基础

[总路线](../../README.md) · [在线题单](../PROBLEMS.md)

默认能做四则运算、解一元一次方程。先画坐标轴。角度用弧度，半圈等于 π。长度、时间用米和秒。以下编程题均可用普通列表和标准数学函数，浮点比较用绝对误差 ≤ 10⁻⁶。

[02.1 函数、三角与变化率](#u1) · [02.2 向量、矩阵和可逆性](#u2) · [02.3 导数、梯度与局部近似](#u3) · [02.4 条件概率、均值与方差](#u4) · [02.5 投影、最小二乘与优化](#u5) · [02.6 特征值、微分方程与离散化](#u6)

<a id="u1"></a>

## 02.1　函数、三角与变化率

**精读**　[MIT 18.01SC](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/) 选 Differentiation 与定积分部分。

函数把输入对应到输出。半径 r、角度 θ 的平面点是 (r cosθ,r sinθ)。位置 x(t) 对时间的导数是瞬时速度，定积分把速度累加为位移。若 x=t²，则 [x(t+h)−x(t)]/h=2t+h，令 h 趋于 0 得 2t。相邻采样点间速度若线性变化，位移是平均速度乘时长。

**练习**　本地题，重点是时间间隔的单位。

**离线自测**　写函数累加 (时刻,速度) 样本 [(0,0),(1,2),(3,6)] 的梯形面积。极坐标 (2,π/2) 对应哪个点？

<details>
<summary>核对结果和思路</summary>

位移为 1×1+4×2=9 米，正好是 3²。若当成等间距只会得到 5。平面点约为 (0,2)。重复或倒退时戳应先明确合并或拒绝规则。

</details>

<a id="u2"></a>

## 02.2　向量、矩阵和可逆性

**精读**　[MIT 18.06SC Unit I](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/pages/ax-b-and-the-four-subspaces/) 的 Multiplication and Inverse Matrices，再看 Column Space。

列向量的点积是对应分量相乘再求和。矩阵乘向量可以逐行做点积，也可以把各列按向量分量加权。A=[[1,2],[0,1]] 把 (3,4) 变成 (11,4)。ABx 先做 B 再做 A。矩阵 A 有 m 行 n 列，输入向量必须有 n 个分量，输出有 m 个。Aᵀ 表示交换行列。单位矩阵 I 不改变输入，逆矩阵满足 A⁻¹A=I。方阵可逆意味着不同输入不会被压成同一个输出。二阶矩阵 [[a,b],[c,d]] 的判据是 ad−bc ≠ 0。

**练习**　[Deep-ML 1 · 矩阵乘向量](https://www.deep-ml.com/problems/1) 主练，[Deep-ML 8 · 二阶矩阵求逆](https://www.deep-ml.com/problems/8) 复习可逆性。

**离线自测**　写 matvec，算 A(−1,2)，再从输出反推输入。说明 [[1,2],[2,4]] 为什么做不到。

<details>
<summary>核对结果和思路</summary>

结果 (3,2)。第二坐标不动，从第一坐标减两倍第二坐标得 −1。后一个矩阵两行相关，(−2,1) 和 (0,0) 都映到零。先对输入和输出的维数做检查。

</details>

<a id="u3"></a>

## 02.3　导数、梯度与局部近似

**精读**　[MIT 18.02SC](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) 选偏导数、方向导数、链式法则。

把每个变量单独增加一点，输出变化量除以增量的极限就是偏导。标量函数把各偏导排成梯度，向量函数每个输出占一行，得到雅可比矩阵 J。小扰动满足 Δy≈JΔx。例 f(x,y)=x²+xy，在 (2,3) 梯度为 (7,2)，只把 x 增 0.01，预测增加 0.07，真实增加 0.0701。嵌套函数沿路径乘导数，例如 (3x−1)² 的导数是 6(3x−1)。

**练习**　[Deep-ML 15 · 梯度下降拟合直线](https://www.deep-ml.com/problems/15) 在 [07.1](07-vision.md#u1) 讲完损失梯度后回做。

**离线自测**　写中心差分 [f(x+h)−f(x−h)]/(2h)，用 h=0.01 检查 g(x)=x³ 在 x=2 的斜率。把 h 减半。

<details>
<summary>核对结果和思路</summary>

解析值 12。展开立方得到 12+h²，两次为 12.0001 与 12.000025。误差缩小到四分之一。h 太小时两个接近的浮点数相减也会丢精度。

</details>

<a id="u4"></a>

## 02.4　条件概率、均值与方差

**精读**　H. Pishro-Nik《Introduction to Probability, Statistics, and Random Processes》[§1.4.3](https://www.probabilitycourse.com/chapter1/1_4_3_bayes_rule.php) 与 [§5.3.1](https://www.probabilitycourse.com/chapter5/5_3_1_covariance_correlation.php)。

概率在 0 到 1 之间，互斥且完备的结果概率相加为 1。Σ 是求和符号。P(A|B)=P(A∩B)/P(B)，即发生 B 的样本里 A 所占比例。先验乘似然得到联合概率，再除以所有可能原因的总概率。期望 E[X]=Σpᵢxᵢ，方差 E[(X−μ)²]，协方差 E[(X−μx)(Y−μy)] 描述共同变化。等概率的 1、3 均值是 2，方差是 1。若估计样本协方差，先看题目要求分母 n 还是 n−1。

**练习**　[Deep-ML 336 · 贝叶斯后验](https://www.deep-ml.com/problems/336?from=Probabilistic+Machine+Learning%3A+An+Introduction) 练后验，[Deep-ML 10 · 协方差矩阵](https://www.deep-ml.com/problems/10) 练协方差。

**离线自测**　写函数求报警后有障碍的概率。100 个格子中 10 个有障碍，其中 8 个报警。其余 90 个有 9 个报警。假如根本没有报警样本呢？

<details>
<summary>核对结果和思路</summary>

已报警 17 个，所以后验是 8/17，约 47.06%。8/10 是给定有障碍时报警的概率。条件事件概率为零时该比例无定义，返回明确的缺失标记。

</details>

<a id="u5"></a>

## 02.5　投影、最小二乘与优化

**精读**　[MIT 18.06SC Unit II](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/pages/least-squares-determinants-and-eigenvalues/) 的 Projection Matrices and Least Squares。进阶读 Boyd 与 Vandenberghe [《Convex Optimization》](https://web.stanford.edu/~boyd/cvxbook/) 第 4 章问题形式、第 9 章下降法。

‖r‖² 表示残差向量各项平方之和，目的是让正负误差都产生代价。观测 b 有噪声时，最小化 ‖Ax−b‖²。求导得 2Aᵀ(Ax−b)=0，所以残差垂直于 A 的每一列。满列秩时解唯一，实际数值求解可用 QR，避免显式求逆。例两次测量 2、4 拟合常数，最优值 3。加权后，导数为 2Σwᵢ(x−bᵢ)，权重大的一项更影响解。

**练习**　[Deep-ML 15 · 梯度下降拟合直线](https://www.deep-ml.com/problems/15) 练同一目标的迭代求解。

**离线自测**　写常数加权拟合函数。观测 2、4，权重 3、1，求解并验证加权残差和。再把权重同时乘十。

<details>
<summary>核对结果和思路</summary>

解为 2.5，加权残差 3×0.5−1.5=0。整体缩放权重不会改变解。权重全为零没有唯一解。

</details>

<a id="u6"></a>

## 02.6　特征值、微分方程与离散化

**精读**　MIT [18.06SC Unit II](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/pages/least-squares-determinants-and-eigenvalues/) 的 Eigenvalues and Eigenvectors，接 [18.03SC](https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/) 一阶线性方程。

Av=λv 表示非零方向 v 经过 A 后只缩放。重复作用 k 次会乘 λᵏ。连续模型 x′=−2x 的解 x(t)=x₀exp(−2t) 始终衰减。显式欧拉法用当前位置的斜率外推，得到 xₖ₊₁=(1−2Δt)xₖ。离散结果是否收敛取决于乘子绝对值。

**练习**　本地题，比较连续模型和离散程序。

**离线自测**　写迭代器，x₀=1，步长分别取 0.25、1、1.5，每种算三步。再求对角矩阵 diag(0.5,1.2) 的两个坐标轴方向是否衰减。

<details>
<summary>核对结果和思路</summary>

三步后的值为 0.125、−1、−8。第二组等幅振荡，第三组发散。连续系统稳定也可能被离散化步长破坏。矩阵沿第一轴每次减半，第二轴每次放大到 1.2 倍。

</details>

## 章末自查

给一个随时间变化的位置，能区分位置、速度、积分和采样误差。给两个有噪声的读数，能从目标函数推出估计。如果后续读到雅可比、协方差或离散极点，分别回 02.3、02.4、02.6。

[← 编程语言与数据结构](01-programming.md) · [总路线](../../README.md) · [下一章 图搜索与算法分析 →](03-search.md)
