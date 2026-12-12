# 04　计算机系统、ROS 2 与坐标系

[总路线](../../README.md) · [在线题单](../PROBLEMS.md)

目标是读懂一条带时间戳的机器人观测从产生到消费的全过程。例子使用 ROS 2 Jazzy 的概念。用普通数组模拟事件就能完成全章，运行 ROS 2、录包和联网都可留到有条件时。

[04.1 进程、线程与生产者消费者](#u1) · [04.2 ROS 2 的计算图与 QoS](#u2) · [04.3 时间戳、排队与回放](#u3) · [04.4 坐标系、刚体变换与 tf2](#u4) · [04.5 C 的数据表示与嵌入式通信](#u5)

<a id="u1"></a>

## 04.1　进程、线程与生产者消费者

**精读**　[OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) 选 Processes、Threads、Locks、Condition Variables。

进程拥有自己的虚拟地址空间，同进程的线程共享数据。读、加、写三步交错会丢失更新，锁保护共享状态的不变量。条件变量让消费者在队列为空时等待，醒来后重新检查条件。若长期生产快于消费，增大队列只能延缓溢出。

**练习**　[LeetCode 622 · 设计循环队列](https://leetcode.com/problems/design-circular-queue/) 练固定容量。并发的正确性仍需单独分析。

**离线自测**　模拟一个容量 2 的先进先出队列。满时丢最旧项，依次写 A、B、C，读一次，再写 D，最后读空。另给出两线程各加 1 却只增加 1 的执行顺序。

<details>
<summary>核对结果和思路</summary>

丢 A，依次读出 B、C、D。两线程都先读 0，分别算得 1，再各写 1。只给写操作加锁仍可能丢更新，保护范围要覆盖读取与修改。

</details>

<a id="u2"></a>

## 04.2　ROS 2 的计算图与 QoS

**精读**　[Jazzy 入门教程](https://github.com/ros2/ros2_documentation/tree/jazzy/source/Tutorials/Beginner-CLI-Tools) 按 Nodes、Topics、Services、Actions 阅读，再查[服务质量策略](https://github.com/ros2/ros2_documentation/blob/jazzy/source/Concepts/Intermediate/About-Quality-of-Service-Settings.rst)。

节点表示职责，话题传连续数据，服务适合一次请求与响应，动作适合可取消且有反馈的长任务。执行器调度就绪回调，一个长回调可能拖住同一单线程执行器的其他任务。QoS 要比较发布方提供的能力与订阅方的要求。只看可靠性时，尽力发送不能满足要求可靠的订阅者。反过来可以。

**练习**　[LeetCode 207 · 课程表](https://leetcode.com/problems/course-schedule/) 把任务依赖画成有向图。只给必须先完成的依赖做拓扑排序，反馈话题允许成环。

**离线自测**　为相机帧、读取当前配置、前往目标且可取消分别选接口。写一个两档可靠性兼容表，列举四种组合。

<details>
<summary>核对结果和思路</summary>

依次用话题、服务、动作。假设名称、类型及其他策略都匹配，只有尽力发布配可靠订阅失败。能匹配也不保证每帧按期送达。

</details>

<a id="u3"></a>

## 04.3　时间戳、排队与回放

**精读**　[rosbag2 Jazzy](https://github.com/ros2/rosbag2/tree/jazzy) 读 record、info、play，结合 [C++ 话题示例](https://github.com/ros2/examples/tree/jazzy/rclcpp/topics) 定位发布和回调。

把采样、到达、开始处理、结束处理分开记。时间相减要求同一时基。消息头通常携带数据产生时间，接收进程记录的本地时间可能不同，先统一时钟原点与单位。单线程、无抢占、按到达顺序处理时，开始时刻是到达与上次结束的较大值。相机帧到结果可用的年龄是结束减采样。回放中处理时钟、消息头和录制时钟可能不同，先核对用的是哪一列。

**练习**　[LeetCode 933 · 最近的请求次数](https://leetcode.com/problems/number-of-recent-calls/) 练时间窗口。加练 [LeetCode 239 · 滑动窗口最大值](https://leetcode.com/problems/sliding-window-maximum/)，区分按帧数和按毫秒定义的窗口。

**离线自测**　写回调模拟器。三帧的采样毫秒为 [0,10,20]，到达为 [2,12,22]，各处理 15 ms，队列不限长。求三个结果的年龄。

<details>
<summary>核对结果和思路</summary>

结束于 17、32、47，年龄为 17、22、27 ms。若误算为固定 17，漏了排队。若只处理最新帧，需另外报告丢弃数。

</details>

<a id="u4"></a>

## 04.4　坐标系、刚体变换与 tf2

**精读**　[Modern Robotics 第 3 章](https://modernrobotics.northwestern.edu/chapters/chapter3/) 选旋转矩阵和 §3.3.1。再读 [REP 105](https://raw.githubusercontent.com/ros-infrastructure/rep/master/rep-0105.rst) 中 map、odom、base_link 的区别。

约定 T_AB 把 B 系坐标变到 A 系，p_A=R_AB p_B+t_AB。平面逆时针转 θ 时两行是 (cosθ,−sinθ)、(sinθ,cosθ)。逆变换先减 t 再乘 Rᵀ。连续变换从右向左乘，T_AC=T_AB T_BC。展开可得 R_AC=R_AB R_BC，t_AC=R_AB t_BC+t_AB，不能直接把两个不同参考系的位移相加。odom 追求局部连续，map 容许全局定位修正。把旧测量放进地图时要查采样时刻的变换。

**练习**　[Deep-ML 9 · 矩阵乘法](https://www.deep-ml.com/problems/9) 练组合。[LeetCode 48 · 旋转图像](https://leetcode.com/problems/rotate-image/) 练下标映射，记住像素行向下和数学 y 轴向上不同。

**离线自测**　写正反变换。传感器在地图的 (2,1)，逆时针 90°，局部点 (3,0)。若延迟期间传感器向地图 x 正向平移 1 米而朝向不变，误用新位姿会怎样？

<details>
<summary>核对结果和思路</summary>

正确点 (2,4)，新位姿会画在 (3,4)。正变换后再逆变换应回到 (3,0)。若得到 (2,−2)，检查旋转方向。可选看[离线 tf2 示例](../ROBOTICS.md)。

</details>

<a id="u5"></a>

## 04.5　C 的数据表示与嵌入式通信

**精读**　[CMU 15-213](https://www.cs.cmu.edu/~213/schedule.html) 选 Bits, Bytes, & Integers，配《Computer Systems: A Programmer’s Perspective》第 3 版 §2.1–2.3。

一个字节在此为 8 位，十六进制一位代表 4 比特。无符号 16 位数的范围是 0…65535。协议指定小端表示时，先收到低字节。按 16 位补码解释有符号量时，若无符号值 u≥32768，数学值为 u−65536。C 结构体的填充和主机字节序会影响内存布局，要逐字段理解线上格式。

**练习**　[LeetCode 136 · 只出现一次的数字](https://leetcode.com/problems/single-number/) 用异或练习逐位运算。解包练习可用 C、C++ 或 Python。

**离线自测**　写 decode(lo,hi)，先按小端 16 位补码解码，再乘 0.01 得到米每秒。分别输入十六进制字节 [34,12]、[9C,FF]、[00,80]，并考虑只收到一个字节。

<details>
<summary>核对结果和思路</summary>

无符号值是 4660、65436、32768，解码后速度为 46.6、−1、−327.68。少一个字节时等后续数据或报告截断，不能把缺失字节假定为 0。

</details>

## 章末自查

从带时间戳的点推算地图坐标，能分别解释消息不匹配、回调积压与位置错位。分不清到达和采样时回 04.3。下一站把轮速和传感器的量纲也加入模型。

[← 图搜索与算法分析](03-search.md) · [总路线](../../README.md) · [下一章 机电、运动学与控制 →](05-control.md)
