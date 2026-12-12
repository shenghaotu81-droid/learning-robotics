# 03　图搜索与算法分析

[总路线](../../README.md) · [在线题单](../PROBLEMS.md)

起点是会写循环、能用数组存一张图。生疏就先读 [01 编程语言与数据结构](01-programming.md)。主教材选 MIT 6.006（2020 春）的讲义和习题课，第一次只打开第 9 讲。四节始终区分三种量：步数、实际代价和搜索工作量。

[03.1 为什么队列能保证最少步数](#u1) · [03.2 有权图与 Dijkstra](#u2) · [03.3 A* 的启发函数能大胆到什么程度](#u3) · [03.4 算法比较与反例](#u4)

<a id="u1"></a>

## 03.1　为什么队列能保证最少步数

**精读**　[MIT 6.006 第 9 讲与习题课](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/lecture-notes/) → [Red Blob 的 BFS 动图](https://www.redblobgames.com/pathfinding/a-star/introduction.html)。

图由顶点集合 V 和边集合 E 构成。邻接表为每个顶点存下与之相邻的顶点。队列先进先出，栈后进先出。BFS 从距离 0 开始，每次取出队首，把没见过的邻点标记并排到队尾，距离加一，记下前驱。处理第 d 层时，队尾新加入的只能属于 d+1 层。假如第一次发现的距离还可以更短，更短路线的倒数第二点就应该更早出队，形成矛盾。这个证明保证边数最少。邻接表下每点最多入队一次，每条边只检查常数次，总计 O(|V|+|E|)，队列和前驱表 O(|V|)。

例：S 连 A、B，A 和 B 都连 G。先入 A 再入 B，处理完 A 后队列为 [B,G]。处理 B 时 G 已发现，无需覆盖前驱。

**练习**　[LeetCode 733 · 图像渲染](https://leetcode.com/problems/flood-fill/) 用队列实现 → [LeetCode 1091 · 二进制矩阵中的最短路径](https://leetcode.com/problems/shortest-path-in-binary-matrix/)。后者允许八方向，路径长度数格子，起点也算一个。若队列不熟，先做 [LeetCode 232 · 用栈实现队列](https://leetcode.com/problems/implement-queue-using-stacks/)。

**离线自测**　手推[岔路口地图](../ROBOTICS.md)，暂把 8 当成 1。写 shortest(grid,S,G)，四邻接，返回边数与一条路径。再测 2×2 全空图的对角点、同一点和完全隔断。

<details>
<summary>核对结果和思路</summary>

岔路口队列在取出 (0,1) 后为 [(1,0),(0,2)]，再取出 (1,0) 后为 [(0,2),(2,0)]。沿顶行走 4 条边。2×2 对角点是 2 步，有两条最短路。同点返回 0 和单点路径，隔断返回 −1 和空路径。重复入队先查是否等到出队才标记。

</details>

<a id="u2"></a>

## 03.2　有权图与 Dijkstra

**精读**　[MIT 6.006 第 8、11、13 讲](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/lecture-notes/)，顺序是二叉堆、带权最短路、Dijkstra。再读 [Erickson《Algorithms》第 8 章](https://jeffe.cs.illinois.edu/teaching/algorithms/book/08-sssp.pdf) 对应部分。

堆只保证最小元素在顶，插入和弹出耗时 O(log n)。把已知花费记为 g，起点为 0，其他为无穷。若 g(u)+w(u,v)<g(v)，就更新 g(v) 和前驱，把新记录入堆，这叫松弛。出堆代价大于当前记录时丢弃旧项。非负权保证从未确定区域绕回来不会把当前最小值变小，所以目标以有效最小值出堆时可以结束。

例：S→G 花 10，S→A 花 1，A→G 花 1。第一次发现 G 的代价是 10，最终是 2。把 BFS 的“一经发现就锁定”搬过来会失败。

**练习**　[LeetCode 743 · 网络延迟时间](https://leetcode.com/problems/network-delay-time/) 主练。加练 [LeetCode 1631 · 最小体力消耗路径](https://leetcode.com/problems/path-with-minimum-effort/)，把沿途求和改为取路径上最大高差，重新解释松弛条件。

**离线自测**　恢复 8，写按进入格子计费的最小代价函数。另测 S→A 花 2、S→B 花 5、B→A 花 −6。为什么这里不能在 A 首次有效出堆时结束？

<details>
<summary>核对结果和思路</summary>

岔路口直接走代价 11，下绕为 8。负边例中先取出 A 得 2，但经 B 花 −1。非负假设被破坏，输入不满足条件时应拒绝或换算法。

</details>

<a id="u3"></a>

## 03.3　A* 的启发函数能大胆到什么程度

**精读**　[Berkeley CS188 在线书 §1.4](https://inst.eecs.berkeley.edu/~cs188/textbook/search/informed.html) 的 A* 与启发函数，再看 [Red Blob](https://www.redblobgames.com/pathfinding/a-star/introduction.html) 的搜索区域。

按 f=g+h 取最小值，g 仍保存真实花费。h 是到终点的估计。可采纳要求不高估真实剩余代价。一致性要求每条边 h(u)≤w(u,v)+h(v)，且终点为 0。这让路径上的 f 不下降，已正确出堆的点无需重开。只保证可采纳时，如发现更小的 g，允许重开。

四邻接且每步至少花 c 时，h=c×(|Δ行|+|Δ列|) 一致，因为一步至多消去一个坐标单位。若 c=0，这个下界退化为零。

**练习**　重做 [LeetCode 1091 · 二进制矩阵中的最短路径](https://leetcode.com/problems/shortest-path-in-binary-matrix/)，这次用 A*。先把步数和题目返回值分开。可用 [LeetCode 752 · 打开转盘锁](https://leetcode.com/problems/open-the-lock/) 练习在隐式图上定义状态。

**离线自测**　实现可切换 h 的搜索。八方向每步花 1，从 (0,0) 到 (2,3)，比较曼哈顿与 max(|Δ行|,|Δ列|)。在空图和带墙图上核对 h=0 的结果。

<details>
<summary>核对结果和思路</summary>

空图两次斜走加一次直走，3 步。曼哈顿给 5，高估。max 给 3，每步至多减少 1，添墙不会破坏其下界。h=0 应与 Dijkstra 代价相同。若不同，检查是否把 f 当作 g 累加。

</details>

<a id="u4"></a>

## 03.4　算法比较与反例

**精读**　[MIT Missing Semester 2020](https://missing.csail.mit.edu/2020/) 选 Debugging and Profiling，再读[第一次对照实验](../PLAN_NOTES.md#第一次对照实验)。

比较时先固定邻接、终止和平局规则，再数实际扫描邻居的次数。复杂度描述增长趋势，单次耗时还受堆操作、缓存和计时方式影响。若起点到终点的所有最短路线能覆盖整张图，即使 h 很准也可能有很多平局。

例：四邻接空方格从左上到右下，每个格子的最优 g 加曼哈顿 h 都相同。平局时优先小 g 和优先大 g 可能导致截然不同的展开次序。

**练习**　[LeetCode 994 · 腐烂的橘子](https://leetcode.com/problems/rotting-oranges/) 练多源 BFS。所有源都从第 0 层开始，比较与逐源搜索的重复工作。

**离线自测**　写比较器，在 3×3 全空图从左上到右下运行 A*。先优先小 g，再优先大 g。有效出堆且扫描邻居才计一次，终点不计。再封住终点两个入口。

<details>
<summary>核对结果和思路</summary>

两法代价都是 4。小 g 先展开其余 8 个点，大 g 沿一条最短路展开 4 个点。封路后均不可达。若计数多 1，先检查有没有把目标也算一次。把同一设置重复跑几次，耗时可以不同。

</details>

## 章末自查

关掉笔记，给一张所有边代价均为 2 的地图选择算法并解释，再把一条边改为 0。前者最少步数乘二即可，后者应重新考虑带权搜索和启发下界。能给出反例就进入 04。

[← 数学建模基础](02-math.md) · [总路线](../../README.md) · [下一章 计算机系统、ROS 2 与坐标系 →](04-systems.md)
