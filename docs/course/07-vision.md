# 07　机器学习与空间视觉

[总路线](../../README.md) · [在线题单](../PROBLEMS.md)

主课统一采用 [Stanford CS231n 2025 课表](https://cs231n.stanford.edu/2025/schedule.html)。中文教材选《动手学深度学习》。先在纸上推导，用列表实现微型算例。PyTorch、预训练权重和显卡都不影响验收。

[07.1 损失函数与反向传播](#u1) · [07.2 分类、概率与泛化](#u2) · [07.3 卷积、感受野与计算量](#u3) · [07.4 自注意力与空间信息](#u4) · [07.5 跨视角关联与语义地图](#u5)

<a id="u1"></a>

## 07.1　损失函数与反向传播

**精读**　CS231n 第 3、4 讲，配[《动手学深度学习》预备知识](https://zh.d2l.ai/chapter_preliminaries/index.html)的微积分和自动微分。

预测 ŷ=wx+b，单样本损失 L=(ŷ−y)²/2。先求输出误差 δ=ŷ−y，再沿链式法则得 ∂L/∂w=δx，∂L/∂b=δ。梯度下降用同一次前向计算的梯度同步更新参数。多层网络也是从后往前累积各路径贡献。

**练习**　[Deep-ML 15 · 梯度下降拟合直线](https://www.deep-ml.com/problems/15)。平台若用不同损失归一化，先换算梯度系数。

**离线自测**　给 x=2、y=5、w=1、b=0，学习率 0.1。写一步更新并求前后损失。用 02.3 的中心差分检查更新前的 w 梯度。

<details>
<summary>核对结果和思路</summary>

δ=−3，梯度为 (−6,−3)。新参数 (1.6,0.3)，预测 3.5，损失从 4.5 变成 1.125。误差反而增大时先检查减号、学习率和是否中途重算了 b 的梯度。

</details>

<a id="u2"></a>

## 07.2　分类、概率与泛化

**精读**　CS231n 第 2、3 讲，配 [PyTorch Quickstart](https://docs.pytorch.org/tutorials/beginner/basics/quickstart_tutorial.html) 阅读训练和测试循环。

分类器给每一类一个分数 z。Softmax 把 exp(zᵢ) 除以所有指数之和。统一减去最大分数可避免上溢，结果不变。真类为 y 的交叉熵为 −ln pᵧ。训练集拟合参数，验证集选设置，测试集留到最后。若相邻视频帧跨集合重复，模型可能只记住场景。

**练习**　[Deep-ML 22 · Sigmoid](https://www.deep-ml.com/problems/22) → [Deep-ML 23 · Softmax](https://www.deep-ml.com/problems/23) → [Deep-ML 205 · 熵与交叉熵](https://www.deep-ml.com/problems/205)。

**离线自测**　实现稳定的 Softmax。对 [0,ln3] 和 [1000,1000+ln3] 求概率，真类取第二项。另举一个准确率很高却完全没有检出目标的例子。

<details>
<summary>核对结果和思路</summary>

均为 [0.25,0.75]，损失 ln(4/3)≈0.28768。100 个样本中 99 个负类，全部报负的准确率为 99%，正类召回率为 0。按独立场景切分后再比较。

</details>

<a id="u3"></a>

## 07.3　卷积、感受野与计算量

**精读**　CS231n 第 5、6 讲，配[《动手学深度学习》卷积神经网络](https://zh.d2l.ai/chapter_convolutional-neural-networks/index.html)的二维卷积、填充和步幅部分。

把同一小块权重平移到各个位置，逐元素乘后求和。深度学习里常用不翻转核的互相关。设核宽 K、步幅 S、两端各填 P，膨胀率为 1，则输出宽 floor((W+2P−K)/S)+1。连续两层 3×3、步幅 1 的核让一个输出依赖原图 5×5 区域。

**练习**　[LeetCode 661 · 图片平滑器](https://leetcode.com/problems/image-smoother/) 熟悉边界 → [Deep-ML 41 · 二维卷积](https://www.deep-ml.com/problems/41)。补充 [LeetCode 304 · 二维区域和检索](https://leetcode.com/problems/range-sum-query-2d-immutable/) 比较矩形求和与任意权重卷积。

**离线自测**　把 1 至 9 按行填成 3×3，核 [[1,0],[0,−1]]，不填充、步幅 1。写互相关。再求 3 输入通道、8 输出通道、3×3 核且每输出通道一个偏置的参数量。

<details>
<summary>核对结果和思路</summary>

输出 2×2，四格均为 −4。若全是 4，可能翻转了核。参数数目 8×(3×3×3+1)=224，与输入图像宽高无关。

</details>

<a id="u4"></a>

## 07.4　自注意力与空间信息

**精读**　CS231n 第 8 讲 Attention and Transformers，先看单头计算，再看多头与位置编码。

每个查询 q 和每个键 k 做点积，除以键维度的平方根，再逐行做 Softmax，用得到的权重对各个值向量 v 加权求和。若只有内容特征，同时重排键和值不会改变该查询结果。空间推理还需要坐标、相对位置或其他结构信息。

**练习**　[LeetCode 566 · 重塑矩阵](https://leetcode.com/problems/reshape-the-matrix/) 练维度 → [Deep-ML 53 · 自注意力](https://www.deep-ml.com/problems/53)。

**离线自测**　给单个查询的两个缩放后分数 [0,ln3]，对应值 [2,6]，求输出。若有 n 个查询和 n 个键，完整分数矩阵多大？n 翻倍呢？

<details>
<summary>核对结果和思路</summary>

权重 1/4 和 3/4，输出 5。同时交换分数和值仍为 5。完整矩阵 n² 项，翻倍后为原来四倍。若结果超出 [2,6]，检查归一化维度。

</details>

<a id="u5"></a>

## 07.5　跨视角关联与语义地图

**精读**　复习 [Robotics Book §5.4](https://www.roboticsbook.org/S54_diffdrive_perception.html)，读 [ConceptGraphs](https://concept-graphs.github.io/) 的方法图和对象关联部分。

先用深度和位姿把局部观测变到同一参考系，再做关联，最后更新对象位置与类别。几何距离回答“位置是否接近”，特征余弦回答“外观是否相似”。语义相同的两个物体仍可能是两个实例。下面用简化的一维门限规则练习，不能据此声称复现了论文。

**练习**　本地题，复用 06.3 的近邻搜索。

**离线自测**　地图中有 1.0、3.0 米处两把椅子。按顺序收到 1.2、2.9、5.0 米的同类观测。最近距离 ≤0.3 米则按累计次数更新均值，否则新建实例。原实例各见过一次。再给第一把椅子一次 1.4 米观测。

<details>
<summary>核对结果和思路</summary>

前三个结果约为 1.1、2.95、5.0。最后距离刚好 0.3，考虑浮点容差，接受后为 (1+1.2+1.4)/3=1.2。若得到 1.25，就是把旧均值错误地当作单次观测。

</details>

## 章末自查

能从一个像素描述到一个地图对象之间的变换、学习和关联。给出至少一例“分类正确但地图错误”，再说明需要怎样的实例标注才能检验。

[← 状态估计、建图与导航](06-estimation.md) · [总路线](../../README.md) · [下一章 规划、优化与具身决策 →](08-decisions.md)
