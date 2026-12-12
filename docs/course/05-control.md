# 05　机电、运动学与控制

[总路线](../../README.md) · [在线题单](../PROBLEMS.md)

从电压到数字量，从计数到位姿，再从误差到反馈。默认使用理想元件和纸面参数。下面的数字只定义练习模型，不可直接当作实车参数。

[05.1 电路与数字接口](#u1) · [05.2 采样、滤波与嵌入式时序](#u2) · [05.3 传动、力矩与能量](#u3) · [05.4 编码器与差速运动学](#u4) · [05.5 机械臂正逆运动学与奇异性](#u5) · [05.6 反馈为什么会振荡](#u6)

<a id="u1"></a>

## 05.1　电路与数字接口

**精读**　[MIT 6.002](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/pages/lecture-notes/) 第 1–3 讲，配 [Arduino 内置例题](https://docs.arduino.cc/built-in-examples/) 的 Analog Read Serial，读输入输出即可。

电压是两点电势差，电流是单位时间通过的电荷。理想电阻 V=IR，串联电流相同，节点处流入与流出相等。两电阻串联、输出端无负载时，下方电阻分得 Vin×R下/(R上+R下)。练习约定把 [0,Vref] 线性映到 [0,2ⁿ−1]，先限幅再就近取整，半整数向上。实际转换器需按器件定义。

**练习**　本地题。复习 04.5 的位宽与无符号数，先算能表示的最大码值。

**离线自测**　输入 3 V，上下各 1 kΩ。求电流、下方电压和 10 位、参考 3 V 的读数。下方再并联一个 1 kΩ 的负载后重新计算。

<details>
<summary>核对结果和思路</summary>

起初总电阻 2 kΩ，电流 1.5 mA，分压 1.5 V，读数 512。并联后下方等效 500 Ω，电流 2 mA，电压 1 V，读数 341。若一直读出一半，模型忽略了负载。

</details>

<a id="u2"></a>

## 05.2　采样、滤波与嵌入式时序

**精读**　[MIT 6.003](https://ocw.mit.edu/courses/6-003-signals-and-systems-fall-2011/pages/lecture-notes/) 第 21、22 讲。配 [Arduino 示例](https://docs.arduino.cc/built-in-examples/) Blink Without Delay 看非阻塞状态机。

采样间隔 T 秒对应频率 1/T。不同连续信号可能产生完全相同的离散样本，这叫混叠。以 10 Hz 采样 8 Hz 余弦，cos(2π×8n/10)=cos(2π×2n/10)。采样后仅靠滤波已分不清两者。长度 k 的滑动均值可用新样本加进来、旧样本减出去的办法更新，会带来滞后。

**练习**　[LeetCode 643 · 子数组最大平均数 I](https://leetcode.com/problems/maximum-average-subarray-i/) 练定长窗口。

**离线自测**　对 [0,0,0,9,9,9] 求只保留完整窗口的三点均值。串口每字节按 1 起始位、8 数据位、1 停止位算，115200 bit/s 发 32 字节需多久？500 Hz 周期够吗？

<details>
<summary>核对结果和思路</summary>

均值为 0、3、6、9。传输需 320/115200 秒，约 2.78 ms，超过 2 ms。即使计算完全不耗时也跟不上。区分 bit 和 byte。

</details>

<a id="u3"></a>

## 05.3　传动、力矩与能量

**精读**　[MIT 8.01SC](https://ocw.mit.edu/courses/8-01sc-classical-mechanics-fall-2016/) 选功与能量、转动与力矩。再看 [Modern Robotics 第 8 章](https://modernrobotics.northwestern.edu/chapters/chapter8/) 的质量矩阵解释。

力矩大小等于力乘垂直力臂，转动功率 P=τω。设减速比 i=输入角速度/输出角速度，效率 η，稳态下输出力矩 ηiτ入、转速 ω入/i。轮缘无滑移时线速度 rω，切向力 F=τ/r。惯量决定同一力矩下角加速度，简单定轴模型为 τ净=Iα。

**练习**　本地题，写一个检查功率收支的函数。

**离线自测**　输入 0.2 N·m、100 rad/s，减速比 5，效率 0.8，轮半径 0.1 m。求轮端力矩、线速度、理想切向力和损耗。把轮径加倍会怎样？

<details>
<summary>核对结果和思路</summary>

轮端 0.8 N·m，20 rad/s，2 m/s，8 N。输入 20 W，输出 16 W，损耗 4 W。轮径加倍则速度加倍、力减半，功率不变。忽略滑移和牵引力限制。

</details>

<a id="u4"></a>

## 05.4　编码器与差速运动学

**精读**　[Modern Robotics §13.3.1、13.4](https://modernrobotics.northwestern.edu/chapters/chapter13/) 配 [Robotics Book §5.2](https://www.roboticsbook.org/S52_diffdrive_actions.html)。

已把减速和编码倍率折算为每轮一转 N 个计数时，位移为 2πrΔn/N。设车体向前为正，左右轮线速 vL、vR，轮距 b。车心速度 v=(vL+vR)/2，逆时针角速度 ω=(vR−vL)/b。短时间 Δt 内，位移近似 vΔt(cosθ,sinθ)，航向增量为 ωΔt。差速车不能直接沿车体侧向平移。

**练习**　[LeetCode 1041 · 困于环中的机器人](https://leetcode.com/problems/robot-bounded-in-circle/) 追踪朝向，[LeetCode 874 · 模拟行走机器人](https://leetcode.com/problems/walking-robot-simulation/) 练离散运动与障碍。连续运动另做下题。

**离线自测**　写一步积分器，轮距 0.4 m。分别输入 (1,1)、(−0.2,0.2)、(0,0.4) m/s，持续 1 s。求航向变化，第三组求转弯半径，和精确圆弧终点比较。

<details>
<summary>核对结果和思路</summary>

航向变化依次为 0、1、1 rad。第三组半径 v/ω=0.2 m，从原点沿 x 正向出发到 (0.2sin1,0.2(1−cos1))，约 (0.1683,0.0919)。大步长欧拉会算成 (0.2,0)，可把时间步缩小验证。

</details>

<a id="u5"></a>

## 05.5　机械臂正逆运动学与奇异性

**精读**　[Modern Robotics 第 4 章](https://modernrobotics.northwestern.edu/chapters/chapter4/) → [第 5 章](https://modernrobotics.northwestern.edu/chapters/chapter5/) 的雅可比与奇异性 → [第 6 章](https://modernrobotics.northwestern.edu/chapters/chapter6/) 的数值逆解。

两段单位长度的平面手臂，第二关节角相对第一段。令 u(t)=(cos t,sin t)，末端 p=u(a)+u(a+b)。由点积得 ‖p‖²=2+2cos b，先解 b 再定整体朝向。对 a、b 求偏导得到雅可比的两列，直接展开行列式为 sin b。行列式为零时，末端某个瞬时速度方向无法由关节速度产生。

**练习**　本地题，写正解和可达性判断。

**离线自测**　求 (a,b)=(0,π/2) 的位置，再为同一位置找另一组角度。对 (3,0) 和 (2,0) 判断可达与奇异。

<details>
<summary>核对结果和思路</summary>

位置 (1,1)，另一组 (π/2,−π/2)。半径 3 不可达，半径 2 可达却完全伸直，b=0，此时不能产生沿手臂伸长方向的一阶速度。不要把奇异和不可达混为一谈。

</details>

<a id="u6"></a>

## 05.6　反馈为什么会振荡

**精读**　Åström 与 Murray [《Feedback Systems》第二版](https://fbsbook.org/) 第 2、5、11 章。再看 [Modern Robotics §13.3.4](https://modernrobotics.northwestern.edu/chapters/chapter13/) 的轨迹跟踪。

设位置 x，每步输入 u，xₖ₊₁=xₖ+Tuₖ。目标 r 恒定，误差 e=r−x，比例控制 u=Ke，代入得 eₖ₊₁=(1−TK)eₖ。收敛要求 |1−TK|<1。积分项累加过去误差，可补偿恒定偏差，但限幅时会积累过量。微分项根据误差变化响应，也会放大高频噪声。

**练习**　本地题，写误差递推器。

**离线自测**　T=0.1、初始误差 1，分别取 K=5、15、25，打印前三次更新。若反馈晚一拍，递推式怎样变？

<details>
<summary>核对结果和思路</summary>

三组分别为 (0.5,0.25,0.125)、(−0.5,0.25,−0.125)、(−1.5,2.25,−3.375)。延迟后 eₖ₊₁=eₖ−TK eₖ₋₁，必须保留两步历史，原来的单乘子判据不再适用。

</details>

## 章末自查

用一页纸从计数推到位姿，再写误差反馈。对每个量标单位、采样周期和坐标系。能说明采样混叠、机械打滑和控制延迟为何是三类不同问题。硬件实测留作自选。

[← 计算机系统、ROS 2 与坐标系](04-systems.md) · [总路线](../../README.md) · [下一章 状态估计、建图与导航 →](06-estimation.md)
