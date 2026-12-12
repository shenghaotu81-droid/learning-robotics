# 06　状态估计、建图与导航

[总路线](../../README.md) · [在线题单](../PROBLEMS.md)

前面把位姿当成已知量。这一章把位置视为带不确定性的估计。先从一维和二维的手算模型做起。主教材是 Dellaert 等人的在线 Robotics Book，视频补充用 [Cyrill Stachniss · Robot Mapping](https://www.ipb.uni-bonn.de/robot-mapping/) 的滤波与图优化主题。

[06.1 贝叶斯滤波与一维卡尔曼](#u1) · [06.2 相机投影与深度](#u2) · [06.3 点云配准与迭代最近点](#u3) · [06.4 里程计漂移与因子图](#u4) · [06.5 占据栅格与导航接口](#u5) · [06.6 奇异值与不可观测方向](#u6) · [06.7 从线性拟合到非线性优化](#u7)

<a id="u1"></a>

## 06.1　贝叶斯滤波与一维卡尔曼

**精读**　[Robotics Book §4.4](https://www.roboticsbook.org/S44_logistics_perception.html) 先看离散定位，再看 Kalman filtering。

先把旧分布通过运动模型向前推，再乘上观测的似然并归一化。在线性、独立高斯噪声且直接测位置的一维模型里，先验均值 m 加上已知位移，方差 P 加过程方差 Q。用观测 z 和观测方差 R 更新。令估计为 m+K(z−m)，独立误差下方差为 (1−K)²P+K²R，求导得 K=P/(P+R)，更新方差为 (1−K)P。这里 m、P 指预测之后的值。

**练习**　[Deep-ML 336 · 贝叶斯后验](https://www.deep-ml.com/problems/336?from=Probabilistic+Machine+Learning%3A+An+Introduction) 从离散情形开始。连续情形用下题，注意输入是方差。

**离线自测**　写 predict 和 update 两个纯函数。初始位置 0、方差 3，向前 2，过程方差 1，测得 5，测量方差 2。再把测量方差增到 400。

<details>
<summary>核对结果和思路</summary>

预测 (2,4)。第一次 K=2/3，更新 (4,4/3)。第二种情形从相同预测出发，K=1/101，均值约 2.0297。噪声大时更接近预测。漏测只预测。P+R=0 需单独处理。

</details>

<a id="u2"></a>

## 06.2　相机投影与深度

**精读**　[Robotics Book §5.3](https://www.roboticsbook.org/S53_diffdrive_sensing.html) → [OpenCV 标定教程](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) 的相机矩阵、畸变与重投影误差。

约定相机 z 向前，x 向右，y 向下。忽略畸变时，由相似三角形得 u=fx X/Z+cx、v=fy Y/Z+cy。相同的 X/Z、Y/Z 会投到同一像素，因此单个像素只给出射线。已知 Z 才能反投影到确定的点。标定误差要在未参与拟合的数据上检查。

**练习**　[LeetCode 1232 · 缀点成线](https://leetcode.com/problems/check-if-it-is-a-straight-line/) 练共线判据，避免竖直线除零。投影本身做下题。

**离线自测**　写投影与反投影。fx=fy=400，主点 (320,240)，投影 (1,−0.5,4)。把三个坐标都加倍，再仅把 Z 加倍。

<details>
<summary>核对结果和思路</summary>

原像素 (420,190)，整体加倍不变，仅 Z 加倍变成 (370,215)。将原像素按 Z=4 反投影可回到原三维点 (1,−0.5,4)。Z≤0 时拒绝。注意光轴深度和到相机中心的欧氏距离不同。

</details>

<a id="u3"></a>

## 06.3　点云配准与迭代最近点

**精读**　[Open3D 的 ICP 教程](https://www.open3d.org/docs/release/tutorial/pipelines/icp_registration.html) 先看点到点目标，再比较点到面。

配准要找一个刚体变换让两组点对齐。ICP 交替执行近邻关联和误差最小化。已知对应且只许平移时，最小化 Σ‖pᵢ+t−qᵢ‖²，导数为零给出 t=平均(qᵢ−pᵢ)。允许旋转时一般要联合求 R、t。近邻选错可能收敛到错误位置，残差小也不能消除环境的对称性。

**练习**　[LeetCode 973 · 最接近原点的 K 个点](https://leetcode.com/problems/k-closest-points-to-origin/) 练距离和选择。这里还需对每个源点单独找目标近邻。

**离线自测**　先实现已知对应的二维平移估计。源点 (0,0),(2,0),(0,2)，目标点 (1,2),(3,2),(1,4)。再把目标次序打乱，解释为什么这道特例可能查不出错误关联。

<details>
<summary>核对结果和思路</summary>

t=(1,2)，对应正确时残差为零。打乱顺序不改变两个质心，仍得到同样的平移，但逐对残差可能大增。还要测配准后的残差及对应关系。空点集不能取均值。

</details>

<a id="u4"></a>

## 06.4　里程计漂移与因子图

**精读**　[Robotics Book §6.4](https://www.roboticsbook.org/S64_driving_perception.html) → [GTSAM 教程第 2、4 节](https://gtsam.org/tutorials/intro.html)。

SLAM 联合估计轨迹与地图。变量表示位姿或地标，因子表示测量约束。相对位移 d 的残差为 xⱼ−xᵢ−d，按方差倒数加权平方求和。只用相对位移，所有位置一起平移也不改变代价，所以需要固定参考。回环让相隔很久的两个位姿重新发生联系，错误回环也会牵动整段轨迹。

**练习**　本地题。先用枚举验证解析解，之后再看稀疏求解器。

**离线自测**　令 x₀=0，连续测得位移 1、1，另测起终点位移为 1.7。三项等权，写目标函数并求 x₁、x₂。再去掉最后一项。

<details>
<summary>核对结果和思路</summary>

目标 (x₁−1)²+(x₂−x₁−1)²+(x₂−1.7)²。求偏导得 2x₁=x₂、2x₂−x₁=2.7，所以为 0.9、1.8，残差绝对值均 0.1。无末项时是 1、2。若只改最后一点，就没用好整张图的约束。

</details>

<a id="u5"></a>

## 06.5　占据栅格与导航接口

**精读**　[Robotics Book §5.5](https://www.roboticsbook.org/S55_diffdrive_planning.html) 与 [Nav2 Jazzy](https://github.com/ros-navigation/navigation2/tree/jazzy) 中的 costmap、planner、controller 模块。

占据概率表示某处有障碍的可信度，规划代价还要考虑车体尺寸和通行偏好。用对数几率 l=ln(p/(1−p))，条件独立的观测可把似然比的对数依次相加。定位提供机器人在哪里，规划器选路，控制器尝试执行。栅格图中的一个点能通过，不代表有宽度的车能通过。

**练习**　[LeetCode 200 · 岛屿数量](https://leetcode.com/problems/number-of-islands/) 检查连通分量，再把每个障碍的上下左右一格也标为禁行，重复检查。

**离线自测**　先验 0.5，连续两次独立观测的占据似然比分别为 3 和 2，求后验。再画两堵平行墙，中间仅一列可走，按上述膨胀后还通吗？

<details>
<summary>核对结果和思路</summary>

先验几率为 1，后验为 6，所以 p=6/7。走廊会消失。相邻视频帧的误差可能高度相关，不能盲目独立相乘。若路线突然断开，先检查膨胀、未知格策略和分辨率。

</details>

<a id="u6"></a>

## 06.6　奇异值与不可观测方向

**精读**　[MIT 18.06SC Unit III](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/pages/positive-definite-matrices-and-applications/) 的 Singular Value Decomposition，复习 [GTSAM 教程](https://gtsam.org/tutorials/intro.html) 中的先验因子。

把观测关系写成 y=Ax。若 Av=0，x 与 x+v 给出同样观测。奇异值分解 A=UΣVᵀ 先将输入转到一组正交轴上，再按非负奇异值伸缩，最后转到输出坐标。小奇异值对应弱约束，逆求解会把该方向的测量误差放大。这里分析一个固定线性观测模型，动态系统还要看跨时刻的观测。

**练习**　本地题，对角矩阵不需要数值库。

**离线自测**　A=diag(1,0.001)，真实 x=(2,3)，若第二项观测多了 0.01，反解误差是多少？再把 0.001 改为 0，解释增加同类观测是否有用。

<details>
<summary>核对结果和思路</summary>

原观测 (2,0.003)，带噪时第二维反解为 13，误差 10。改成 0 后第二维任意取值都不影响观测。需要引入含第二维信息的独立约束，多重复原测量仍无法辨识。

</details>

<a id="u7"></a>

## 06.7　从线性拟合到非线性优化

**精读**　[Ceres 非线性最小二乘](https://ceres-solver.readthedocs.io/latest/nnls_tutorial.html) 读 Hello World、鲁棒损失和 Bundle Adjustment。

对残差 r(x) 在当前位置做一阶近似 r(x+δ)≈r(x)+Jδ。高斯–牛顿法先解线性最小二乘 Jδ≈−r，再更新 x。若导数接近零，步长可能过大，需检查代价变化，考虑阻尼或换初值。视觉中可以把多帧观测与重投影之间的差用作残差，同时优化点和相机位姿。

**练习**　本地题，手写单变量迭代。

**离线自测**　令 r(x)=x²−4，从 x=3 出发，写两步高斯–牛顿更新。若从 0 或 −3 开始会怎样？

<details>
<summary>核对结果和思路</summary>

δ=−(x²−4)/(2x)。两步依次得到 13/6、313/156，约 2.00641。0 处导数消失，局部线性模型无法决定步长。负初值会趋向另一根 −2，残差小不保证解唯一。

</details>

## 章末自查

给同一条出错轨迹提出三个可以区分的原因。用里程计、回环残差与膨胀后地图分别反驳其中一个。能说清哪些量来自测量、哪些是估计、哪些需要额外真值才能评价，就进入 07。

[← 机电、运动学与控制](05-control.md) · [总路线](../../README.md) · [下一章 机器学习与空间视觉 →](07-vision.md)
