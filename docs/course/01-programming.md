# 01　编程语言与数据结构

[总路线](../../README.md) · [在线题单](../PROBLEMS.md)

从输入、状态和输出开始。Python 用来快速验证数学，C++ 用来掌握类型、资源和性能。零基础第一次只学 01.1。第一次看到函数时，按“输入什么、哪一行改变状态、最后返回什么”的顺序读。在线题选对应语言，保留平台给的函数签名。本地可用 Python 3 运行 .py 文件，C++ 采用 C++17。以下数值和数据都是练习用的，不连接硬件。

[01.1 从零写一个有状态的程序](#u1) · [01.2 容器、函数契约与测试](#u2) · [01.3 C++ 的值、引用和编译](#u3) · [01.4 指针、链表、生命周期与 RAII](#u4) · [01.5 用不变量读程序](#u5) · [01.6 递归、树和排序](#u6) · [01.7 现代 C++ 的抽象与代价](#u7) · [01.8 程序从哪里出错](#u8)

<a id="u1"></a>

## 01.1　从零写一个有状态的程序

**精读**　[Harvard CS50P](https://cs50.harvard.edu/python/) 依次学 0 Functions、1 Conditionals、2 Loops。配 [Python 官方中文教程](https://docs.python.org/zh-cn/3/tutorial/) 第 3、4 章。

程序接收值、按规则更新状态、产生输出。变量名指向一个值，= 赋值，== 比较，缩进决定哪些语句属于同一段。函数接收参数，用 return 交回结果。下面这个完整小例子可以直接保存为 first.py，运行 `python3 first.py`。

```python
def count_positive(samples):
    count = 0
    for x in samples:
        if x > 0:
            count = count + 1
    return count

print(count_positive([2, -1, 0, 4]))
```

在终端进入文件所在目录后运行上述命令，或在 Python 3 交互环境中逐段输入。每轮后 count 依次是 1、1、1、2。方括号表示列表，下标从 0 开始。用空列表想一想为什么要在循环外初始化。

**练习**　[LeetCode 1480 · 一维数组的动态和](https://leetcode.com/problems/running-sum-of-1d-array/) 把“计数”换成“累计值”。先写出每轮的纸笔结果。

**离线自测**　写 above(samples,t)，统计严格大于 t 的元素。对 [3,3,5,−2] 使用 t=3、t=−3，再传空列表。

<details>
<summary>核对结果和思路</summary>

分别返回 1、4、0。若只得到第一项的判断结果，检查 return 是否写在循环内部。若重复调用结果累加，检查 count 是否在函数内初始化。

</details>

<a id="u2"></a>

## 01.2　容器、函数契约与测试

**精读**　[CS50P](https://cs50.harvard.edu/python/) 第 3、5、6 单元，配 [Python 中文教程](https://docs.python.org/zh-cn/3/tutorial/) 第 5、8 章。

列表保序，可重复。集合去重。字典按键查询。哈希表在通常条件下平均常数时间查找。栈后进先出，适合配对嵌套结构。例：读到左括号就压栈，右括号只能匹配最近一个尚未闭合的左括号。对外约定输入、返回值及非法数据的处理，再写断言验证。

用一个例子区分几种结构。依次读入 A、B、A，列表留下三个值，集合只保留 A 和 B，计数字典记录 A 出现两次、B 一次。Python 中用 `seen = set()` 创建空集合，用 `x in seen` 判断是否见过，用 `seen.add(x)` 登记。断言 `assert len(seen) == 2` 能在结果不符合预期时停下来。

**练习**　[LeetCode 1 · 两数之和](https://leetcode.com/problems/two-sum/) 练字典，[LeetCode 20 · 有效的括号](https://leetcode.com/problems/valid-parentheses/) 练栈。

**离线自测**　返回第一个重复出现时的下标，例如 [4,2,4,2]，没重复返回 −1。检查 [2,2]、[]。再解释输入字符串 "2" 与整数 2 为什么可能被当成两个键。

<details>
<summary>核对结果和思路</summary>

结果为 2、1、−1。应该先查是否见过，再登记本项。字符串和整数类型不同，读文件时需按约定转换。

</details>

<a id="u3"></a>

## 01.3　C++ 的值、引用和编译

**精读**　[LearnCpp](https://www.learncpp.com/) 读 Chapter 0–3，随后按题名看 References、Passing by const lvalue reference、std::vector。配 [Stanford CS106L](https://web.stanford.edu/class/cs106l/) 的 Types、Initialization & References、Streams。

源文件先编译再链接成程序。例中 const 引用表示借用原容器读取，不复制整份数组。按值传参会建立参数自己的值，普通非 const 引用可修改原对象。两个整数相除会向零截断。

```cpp
#include <iostream>
#include <vector>
int total(const std::vector<int>& xs) {
    int s = 0;
    for (int x : xs) s += x;
    return s;
}
int main() { std::cout << total({2, 3, 4}) << '\n'; }
```

读法：`#include` 引入声明，`int` 表示整数，`std::vector<int>` 是可变长整数序列，`&` 在这个参数声明里表示引用。`for (int x : xs)` 依次取元素，`s += x` 等于 `s = s + x`。程序从 main 开始运行，`std::cout` 写入标准输出。

保存为 main.cpp，在 Linux 下用 `g++ -std=c++17 -Wall -Wextra -g main.cpp -o demo && ./demo`，输出 9。在线评测通常只交指定函数。

**练习**　[LeetCode 88 · 合并两个有序数组](https://leetcode.com/problems/merge-sorted-array/) 练原地写入。先解释为什么从后往前处理更容易保护未读数据。

**离线自测**　写两个函数，一个按值、一个按引用接收非空 vector，把首元素加一。对 [7,8] 依次调用，打印调用者看到的数组。如何处理空数组？

<details>
<summary>核对结果和思路</summary>

按值后仍为 [7,8]，按引用后为 [8,8]。空数组先判断 empty()，约定返回失败或不修改。用 at(0) 可在越界时得到异常。

</details>

<a id="u4"></a>

## 01.4　指针、链表、生命周期与 RAII

**精读**　[CS106L](https://web.stanford.edu/class/cs106l/) 的 Iterators & Pointers、Classes、Special Member Functions。配 [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) 的 R.1、R.3、R.20、C.20。

在 C++ 中，若 `int x = 7;`，则 `int* p = &x;` 保存 x 的地址，`*p = 8;` 会让 x 变成 8。空指针 nullptr 不指向有效对象。指针记录地址，解引用要求目标仍然活着。容器扩容重新分配后，指向原元素的地址会失效。RAII 让资源的释放跟随拥有者的析构。优先用容器或 unique_ptr 表达所有权。std::move 只允许后续操作把对象当作可移动来源，真正转移发生在相应构造或赋值时。

**练习**　[LeetCode 206 · 反转链表](https://leetcode.com/problems/reverse-linked-list/) 练指针重连。节点由平台管理，专注修改链接关系。

**离线自测**　把 A→B→C 反向，逐步写下“已处理链、当前节点、保存的后继”。再判断返回一个函数内局部 vector 首元素的引用是否可行。

<details>
<summary>核对结果和思路</summary>

第一步保存 B，改为 A→空。第二步保存 C，改为 B→A。最后 C→B→A。空链仍为空。返回局部容器元素引用会悬空。需要独立结果时返回值。

</details>

<a id="u5"></a>

## 01.5　用不变量读程序

**精读**　[MIT 6.006](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/lecture-notes/) 第 1、2 讲，重点看数据结构接口和渐近复杂度。

复杂度中的 n 表示输入规模，O(1) 表示工作量有常数上界，O(n) 表示最多按线性规模增长。把输入扩大一倍，若只需多比较大约一次，就要想到 O(log n)。

不变量是每轮循环前都成立的条件。二分找第一个 ≥ x 的位置，维护半开区间 [l,r)，初值 l=0、r=n，中点 mid=l+⌊(r−l)/2⌋。左侧已排除的元素都小于 x，右侧已排除的元素都至少是 x。若 a[mid] < x，令 l=mid+1，否则 r=mid。每轮区间严格缩小，l=r 时它们指向插入位置。每次大约减半，n 个元素只需 O(log n) 次比较，前提是有序且能常数时间索引。

**练习**　[LeetCode 704 · 二分查找](https://leetcode.com/problems/binary-search/) 练区间收缩。原题要求命中下标，注意和插入位置的区别。

**离线自测**　写 lower(a,x)，返回第一个 ≥ x 的零基下标，不存在就返回长度。用 [1,3,3,7] 查 0、3、8，再试空数组。

<details>
<summary>核对结果和思路</summary>

依次为 0、1、4、0。遇到相等立刻返回 mid 可能漏掉更左的 3。空数组一轮也不进。先写一个从左到右扫描的版本作对照。

</details>

<a id="u6"></a>

## 01.6　递归、树和排序

**精读**　[MIT 6.006](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/lecture-notes/) 第 3、6–8 讲，先归并排序，再树与二叉堆。

递归必须有直接返回的基本情形，每次调用缩小问题。中序遍历按左子树、根、右子树访问。归并排序把序列对半切分，排序子序列后线性合并。各层总工作量 O(n)，约 log₂n 层。堆只维持父子偏序，适合反复取极值，不保证整段有序。

**练习**　[LeetCode 94 · 二叉树的中序遍历](https://leetcode.com/problems/binary-tree-inorder-traversal/) → [LeetCode 215 · 数组中的第 K 个最大元素](https://leetcode.com/problems/kth-largest-element-in-an-array/)。想验证归并排序再做 [LeetCode 912 · 排序数组](https://leetcode.com/problems/sort-an-array/)。

**离线自测**　写 merge，合并两个有序序列 [1,4,4] 与 [2,4,6]，相等优先取左边。标出三个 4 的来源。另测一边为空。

<details>
<summary>核对结果和思路</summary>

结果 [1,2,4左一,4左二,4右,6]。每步移动一个读指针，最后追加余下部分，时间 O(m+n)。若相等先取右边，数值仍正确但可能破坏稳定性。

</details>

<a id="u7"></a>

## 01.7　现代 C++ 的抽象与代价

**精读**　[CS106L](https://web.stanford.edu/class/cs106l/) 按主题读 Containers、Class Templates、Function Templates、Lambdas。配 [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) 的 F.16、F.53、C.67。

模板让编译器按实际类型生成实现，lambda 把行为当参数。传给排序的“更小”应满足严格弱序，特别是不能说 x 比自己小。引用捕获的对象要活得比使用它的回调久。运行时需要切换策略时可以用虚函数，按基类值复制派生对象会切掉派生部分。

读现代 C++ 时留意对象存在于哪里。类把数据与操作放在一起，构造函数负责建立初始状态，析构函数在对象生命周期结束时清理。对于经常按键查找又要调整先后顺序的 LRU，向量中间的删除会移动元素。用双向链表维护顺序，哈希表记录每个键对应的链表位置，就能分开分析这两类操作。

**练习**　[LeetCode 146 · LRU 缓存](https://leetcode.com/problems/lru-cache/) 综合使用哈希索引、双向链表和迭代器。建议先画出结构，再尝试平均 O(1) 的读取与更新。

**离线自测**　为记录 (耗时,编号) 写比较器，耗时小者优先，平局按编号从小到大。用 (3,2),(1,4),(3,1),(3,1) 验证。再写一个引用捕获的反例。

<details>
<summary>核对结果和思路</summary>

顺序为 (1,4),(3,1),(3,1),(3,2)。相等时两个方向都应为假，用 ≤ 会出错。反例是返回引用捕获局部计数变量的 lambda，函数返回后该变量已销毁。

</details>

<a id="u8"></a>

## 01.8　程序从哪里出错

**精读**　[MIT Missing Semester](https://missing.csail.mit.edu/2020/) 选 Shell、Git、Debugging and Profiling。再读 [CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) 的第一个可执行目标。

编译器检查单个翻译单元，链接器把各处符号定义拼起来。声明让调用方知道接口，定义提供实现。调试时把失败缩成最小输入，用断言固定预期，最后再测性能。Git 中工作区、暂存区、提交通常代表三个不同快照，git diff 与 git diff --cached 分别检查前两者和后两者的差异。

**练习**　[LeetCode 121 · 买卖股票的最佳时机](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) 练用小规模穷举核对线性算法。

**离线自测**　把 total 的声明、实现、调用分开。预测只编译链接调用文件，以及去掉声明后首次编译，分别在哪里失败。另写两种方法计算序列中先买后卖的最大非负差，核对 [5,1,4,2] 与 [4,2]。

<details>
<summary>核对结果和思路</summary>

只见声明且调用时，缺实现通常在链接时报 undefined reference。调用前没有声明会在编译时报错。差值为 3、0。若得到 4，可能把时间顺序忽略了。

</details>

## 章末自查

能独立写一个读取序列、返回结果的函数，说明时间和空间复杂度，并用空输入、重复值、极端值找错。写得出来但不清楚所有权时重看 01.4，分不清错误发生在哪一步时回 01.8。

[总路线](../../README.md) · [下一章 数学建模基础 →](02-math.md)
