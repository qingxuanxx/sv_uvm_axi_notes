# SV 八股

## 目录

- [第2章 数据类型（Q1-Q6）](#第2章-数据类型q1-q6)
  - [1. wire、reg 和 logic 有什么区别？](#1-wirereg-和-logic-有什么区别)
  - [2. bit 与 logic 有什么区别？什么时候使用二态类型？](#2-bit-与-logic-有什么区别什么时候使用二态类型)
  - [3. packed 数组和 unpacked 数组有什么区别？](#3-packed-数组和-unpacked-数组有什么区别)
  - [4. 动态数组、队列和关联数组如何选择？](#4-动态数组队列和关联数组如何选择)
  - [5. 动态数组如何扩容并保留原数据？](#5-动态数组如何扩容并保留原数据)
  - [6. 关联数组适合什么场景？常用方法有哪些？](#6-关联数组适合什么场景常用方法有哪些)
- [第3章 过程语句和子程序（Q7-Q8）](#第3章-过程语句和子程序q7-q8)
  - [7. task 和 function 有什么区别？](#7-task-和-function-有什么区别)
  - [8. SystemVerilog 支持函数重载吗？需要不同的参数列表时怎么办？](#8-systemverilog-支持函数重载吗需要不同的参数列表时怎么办)
- [第4章 连接设计和测试平台（Q9-Q11）](#第4章-连接设计和测试平台q9-q11)
  - [9. interface 的作用是什么？](#9-interface-的作用是什么)
  - [10. modport 与 clocking block 分别解决什么问题？](#10-modport-与-clocking-block-分别解决什么问题)
  - [11. 类中为什么用 virtual interface 访问接口？](#11-类中为什么用-virtual-interface-访问接口)
- [第6章 随机化（Q12-Q15）](#第6章-随机化q12-q15)
  - [12. 调用对象的 randomize() 时会依次执行哪些步骤？](#12-调用对象的-randomize-时会依次执行哪些步骤)
  - [13. inside、dist 和 unique 分别做什么？](#13-insidedist-和-unique-分别做什么)
  - [14. solve before 会改变合法解集合吗？它怎样影响概率？](#14-solve-before-会改变合法解集合吗它怎样影响概率)
  - [15. 约束动态数组时有哪些要点？](#15-约束动态数组时有哪些要点)
- [第7章 线程以及线程间的通信（Q16-Q20）](#第7章-线程以及线程间的通信q16-q20)
  - [16. fork...join、join_any 和 join_none 有什么区别？](#16-forkjoinjoin_any-和-join_none-有什么区别)
  - [17. wait fork 与 disable fork 分别做什么？](#17-wait-fork-与-disable-fork-分别做什么)
  - [18. 为什么 for 循环里的 fork 经常打印出相同的值？](#18-为什么-for-循环里的-fork-经常打印出相同的值)
  - [19. semaphore 的作用是什么？](#19-semaphore-的作用是什么)
  - [20. mailbox 的作用是什么？有界和无界 mailbox 有何区别？](#20-mailbox-的作用是什么有界和无界-mailbox-有何区别)
- [第8章 面向对象编程的高级技巧指南（Q21）](#第8章-面向对象编程的高级技巧指南q21)
  - [21. 基类句柄指向派生类对象时，virtual 有什么作用？](#21-基类句柄指向派生类对象时virtual-有什么作用)
- [第9章 功能覆盖率（Q22-Q27）](#第9章-功能覆盖率q22-q27)
  - [22. 代码覆盖率和功能覆盖率有什么区别？](#22-代码覆盖率和功能覆盖率有什么区别)
  - [23. covergroup、coverpoint、bin 和 cross 的关系是什么？](#23-covergroupcoverpointbin-和-cross-的关系是什么)
  - [24. ignore_bins、illegal_bins、wildcard bins 和 transition bins 分别是什么？](#24-ignore_binsillegal_binswildcard-bins-和-transition-bins-分别是什么)
  - [25. 为什么 cross 的 bin 数量增长很快？怎样控制规模？](#25-为什么-cross-的-bin-数量增长很快怎样控制规模)
  - [26. 高代码覆盖率是否代表高功能覆盖率？两者不一致说明什么？](#26-高代码覆盖率是否代表高功能覆盖率两者不一致说明什么)
  - [27. 功能覆盖率应在什么时候采样？per_instance 有什么作用？](#27-功能覆盖率应在什么时候采样per_instance-有什么作用)

## 第2章 数据类型（Q1-Q6）

### 1. wire、reg 和 logic 有什么区别？

**题目来源**

- [平头哥-数字IC验证-秋招-一面-01](../面经/验证/平头哥-数字IC验证-秋招-一面-01.md)（wire、reg、logic 三者的区别）
- [集益威-数字IC验证-秋招-一面](../面经/验证/集益威-数字IC验证-秋招-一面.md)（logic、reg、wire 三者的区别）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（logic 与 bit 的区别，logic 额外特性以及和 wire 的区别）
- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（inout 端口能否用 logic 类型）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q18](../面试书_CrackingVLSI/04_硬件描述语言.md#q18-systemverilog-中的-regwire-和-logic-有什么区别)（reg、wire 与 logic 的区别）

### 2. bit 与 logic 有什么区别？什么时候使用二态类型？

**题目来源**

- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（logic 与 bit 的核心区别）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（logic 与 bit 的区别）
- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（四值逻辑 vs 二值逻辑：初值问题）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q19](../面试书_CrackingVLSI/04_硬件描述语言.md#q19-bit-和-logic-数据类型有什么区别)（bit 与 logic 数据类型）

### 3. packed 数组和 unpacked 数组有什么区别？

**题目来源**

- [合见工软-数字IC验证-校招-一面](../面经/验证/合见工软-数字IC验证-校招-一面.md)（packed 数组与 unpacked 数组的核心区别）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q26](../面试书_CrackingVLSI/04_硬件描述语言.md#q26-packed-数组和-unpacked-数组有什么区别)（packed 数组与 unpacked 数组）

### 4. 动态数组、队列和关联数组如何选择？

**题目来源**

- [字节跳动-SoC验证-校招-面试记录](../面经/验证/字节跳动-SoC验证-校招-面试记录.md)（动态数组、关联数组、队列三者的区别）
- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（动态数组与队列的区别）
- [知存科技-数字IC验证-秋招-一至二面](../面经/验证/知存科技-数字IC验证-秋招-一至二面.md)（动态数组、队列、关联数组）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（动态数组、关联数组、队列的区别）
- [合见工软-数字IC验证-校招-一面](../面经/验证/合见工软-数字IC验证-校招-一面.md)（动态数组的使用优势）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q21](../面试书_CrackingVLSI/04_硬件描述语言.md#q21-给-32-kb-的存储器建模动态数组和关联数组怎么选)（存储器建模中的动态数组和关联数组）

### 5. 动态数组如何扩容并保留原数据？

**题目来源**

- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（动态数组初始化扩容方法）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q29](../面试书_CrackingVLSI/04_硬件描述语言.md#q29-怎样把长度-100-的动态数组扩到-200并保留原来的-100-个元素)（动态数组扩容并保留原值）

### 6. 关联数组适合什么场景？常用方法有哪些？

**题目来源**

- [字节跳动-数字IC验证-秋招-一面](../面经/验证/字节跳动-数字IC验证-秋招-一面.md)（关联数组的使用场景、核心优势与内置函数）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q21](../面试书_CrackingVLSI/04_硬件描述语言.md#q21-给-32-kb-的存储器建模动态数组和关联数组怎么选)（存储器建模中的动态数组和关联数组）

## 第3章 过程语句和子程序（Q7-Q8）

### 7. task 和 function 有什么区别？

**题目来源**

- [小鹏汽车-SoC验证-秋招-一面](../面经/验证/小鹏汽车-SoC验证-秋招-一面.md)（function 和 task 的区别）
- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（function 与 task 的区别）
- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（task vs function：区别 + 参数输入类型）
- [通用-数字IC验证-实习-题目汇总](../面经/验证/通用-数字IC验证-实习-题目汇总.md) · 基础面经（function 与 task 的区别）
- [ArmChina-数字IC设计验证-校招-三面](../面经/验证/ArmChina-数字IC设计验证-校招-三面.md)（task 和 function 区别）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（task 与 function 的区别、常用数据类型转换函数）
- [汇顶科技-数字IC验证-校招-一面-02](../面经/验证/汇顶科技-数字IC验证-校招-一面-02.md)（function 和 task 的区别）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q17](../面试书_CrackingVLSI/04_硬件描述语言.md#q17-verilog-的-task-和-function-有什么区别)（task 与 function 的区别）

### 8. SystemVerilog 支持函数重载吗？需要不同的参数列表时怎么办？

**题目来源**

- [合见工软-数字IC验证-校招-一面](../面经/验证/合见工软-数字IC验证-校招-一面.md)（函数重载 function overloading 的实现方式）
- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（重载 overload 的条件）
- [昆仑芯-数字IC验证-校招-二面](../面经/验证/昆仑芯-数字IC验证-校招-二面.md)（SV 中重载的实现方式）
- 《Cracking Digital VLSI Verification Interview》第 3 章 [Q44](../面试书_CrackingVLSI/03_编程基础.md#q44-什么是方法重写和方法重载两者有什么区别)（方法重载 Overloading 与方法重写 Overriding）

## 第4章 连接设计和测试平台（Q9-Q11）

### 9. interface 的作用是什么？

**题目来源**

- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（interface 的作用与使用场景）
- [乐鑫科技-数字IC验证-秋招-一面-02](../面经/验证/乐鑫科技-数字IC验证-秋招-一面-02.md)（interface 和 DUT 连接）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q41](../面试书_CrackingVLSI/04_硬件描述语言.md#q41-什么是-systemverilog-接口它能把哪些内容放在一起)（接口 interface）

### 10. modport 与 clocking block 分别解决什么问题？

**题目来源**

- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（clocking block 的作用与意义）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q42](../面试书_CrackingVLSI/04_硬件描述语言.md#q42-接口中的-modport-有什么作用)、[Q44](../面试书_CrackingVLSI/04_硬件描述语言.md#q44-什么是-clocking-block把它放进接口有什么好处)（modport 构造、clocking block 时钟块）

### 11. 类中为什么用 virtual interface 访问接口？

**题目来源**

- [字节跳动-数字IC验证-实习-题目汇总](../面经/验证/字节跳动-数字IC验证-实习-题目汇总.md) · 高频题（virtual interface 的作用，相关差异，没有 virtual interface 能否实现对应功能）
- [蔚来-AI计算芯片验证-校招-一面](../面经/验证/蔚来-AI计算芯片验证-校招-一面.md)（interface 传递至组件的方式、传递层级以及不能传递真实物理接口的原因）
- [字节跳动-AI芯片研发-校招-一面](../面经/验证/字节跳动-AI芯片研发-校招-一面.md)（config_db 中 virtual 的用途）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q81](../面试书_CrackingVLSI/04_硬件描述语言.md#q81-什么是虚接口virtual-interface它用在哪里)（虚拟接口 virtual interface）

## 第6章 随机化（Q12-Q15）

### 12. 调用对象的 randomize() 时会依次执行哪些步骤？

**题目来源**

- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（随机化完整流程：类内声明 rand 属性、类外调用 randomize 的执行逻辑）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q52](../面试书_CrackingVLSI/04_硬件描述语言.md#q52-pre_randomize-和-post_randomize-在什么时候执行)（pre_randomize() 与 post_randomize()）

### 13. inside、dist 和 unique 分别做什么？

**题目来源**

- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（常用约束关键字：inside、unique、solve before 的用法）
- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（constraint 中 dist 的几种权重约束）
- [乐鑫科技-数字IC验证-秋招-一面-02](../面经/验证/乐鑫科技-数字IC验证-秋招-一面-02.md)（约束变量权重分配）
- [昕原-数字IC验证-实习-多轮面试](../面经/验证/昕原-数字IC验证-实习-多轮面试.md)（信号取值 h0/h4/hF 概率各 30%、其余总概率 10% 如何实现随机化——dist 权重）
- [字节跳动-AI芯片研发-校招-一面](../面经/验证/字节跳动-AI芯片研发-校招-一面.md)（约束数组元素 100~1000，前段权重更高）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q49](../面试书_CrackingVLSI/04_硬件描述语言.md#q49-什么是-unique-约束怎样让一组随机值互不相同)（unique 约束）

### 14. solve before 会改变合法解集合吗？它怎样影响概率？

**题目来源**

- [燧原科技-AI芯片验证-校招-一面](../面经/验证/燧原科技-AI芯片验证-校招-一面.md)（solve before 对约束随机的影响）
- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（常用约束关键字：inside、unique、solve before 的用法）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q48](../面试书_CrackingVLSI/04_硬件描述语言.md#q48-这两组约束产生的取值和概率分布有区别吗)（solve...before 与概率分布）

### 15. 约束动态数组时有哪些要点？

**题目来源**

- [字节跳动-SoC验证-校招-面试记录](../面经/验证/字节跳动-SoC验证-校招-面试记录.md)（动态数组大小的约束方式）
- [小米-处理器验证-校招-一至二面](../面经/验证/小米-处理器验证-校招-一至二面.md)（随机生成 10bit 数据，恰好 3bit 为 1）
- [字节跳动-数字IC验证-秋招-一面](../面经/验证/字节跳动-数字IC验证-秋招-一面.md)（约束生成 5~10 元素单峰数组，左递增右递减）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q53](../面试书_CrackingVLSI/04_硬件描述语言.md#q53-怎样约束动态数组-abc使长度小于-10每个元素也小于-10)、[Q54](../面试书_CrackingVLSI/04_硬件描述语言.md#q54-怎样随机生成长度在-10-到-16-之间且元素严格递减的整数数组)、[Q55](../面试书_CrackingVLSI/04_硬件描述语言.md#q55-怎样生成一个元素随机且彼此不同的动态数组)、[Q56](../面试书_CrackingVLSI/04_硬件描述语言.md#q56-怎样约束-32-位地址使它恰有-10-个-1而且任意两个-1-都不相邻)（约束动态数组、降序数组、随机唯一数组、$countones 约束）

## 第7章 线程以及线程间的通信（Q16-Q20）

### 16. fork...join、join_any 和 join_none 有什么区别？

**题目来源**

- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（三类 fork join 语句的区别）
- [知存科技-数字IC验证-秋招-一至二面](../面经/验证/知存科技-数字IC验证-秋招-一至二面.md)（三种 fork join / fork join_any / fork join_none 的区别）
- [集益威-数字IC验证-秋招-一面](../面经/验证/集益威-数字IC验证-秋招-一面.md)（fork join / join_any / join_none 的区别）
- [达摩院-数字IC验证-校招-一面](../面经/验证/达摩院-数字IC验证-校招-一面.md)（三类 fork join 语句的区别）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（三种 fork 语句的区别）
- [行云集成电路-数字IC验证-实习-面试记录](../面经/验证/行云集成电路-数字IC验证-实习-面试记录.md)（fork join / join_any / join_none 三者区别）
- [集益威-数字IC验证-秋招-面试记录](../面经/验证/集益威-数字IC验证-秋招-面试记录.md)（fork 系列语句区别）
- [昆仑芯-数字IC验证-秋招-一面](../面经/验证/昆仑芯-数字IC验证-秋招-一面.md)（通信机制、三种 fork）
- [昆仑芯-数字IC验证-秋招-二面](../面经/验证/昆仑芯-数字IC验证-秋招-二面.md)（fork join 线程控制）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q57](../面试书_CrackingVLSI/04_硬件描述语言.md#q57-forkjoinjoin_anyjoin_none-对父进程分别有什么影响)（fork-join / fork-join_any / fork-join_none）

### 17. wait fork 与 disable fork 分别做什么？

**题目来源**

- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（挂起后阻塞等待所有线程结束的实现方式）
- [达摩院-数字IC验证-校招-一面](../面经/验证/达摩院-数字IC验证-校招-一面.md)（终止 fork join_none 创建的进程的方法）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（fork join 内 while(1) 循环的终止实现）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q58](../面试书_CrackingVLSI/04_硬件描述语言.md#q58-wait-fork-和-disable-fork-各自控制哪些进程)（wait fork 与 disable fork）

### 18. 为什么 for 循环里的 fork 经常打印出相同的值？

**题目来源**

- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（fork_join_none 代码题，分析输出结果）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q60](../面试书_CrackingVLSI/04_硬件描述语言.md#q60-下面的循环启动多个线程各线程最终打印的-result-是多少)、[Q61](../面试书_CrackingVLSI/04_硬件描述语言.md#q61-下面的-fork-中写了一个-for-循环一共启动几个并行进程)（线程中的共享变量陷阱、fork 内嵌 for 循环产生几个并行进程）

### 19. semaphore 的作用是什么？

**题目来源**

- [字节跳动-数字IC验证-实习-题目汇总](../面经/验证/字节跳动-数字IC验证-实习-题目汇总.md) · 高频题（旗语 semaphore 的含义与典型使用场景）
- [昆仑芯-数字IC验证-校招-一面](../面经/验证/昆仑芯-数字IC验证-校招-一面.md)（什么是 semaphore）
- [集益威-数字IC验证-秋招-一面](../面经/验证/集益威-数字IC验证-秋招-一面.md)（是否使用过旗语 semaphore）
- [通用-数字IC验证-实习-题目汇总](../面经/验证/通用-数字IC验证-实习-题目汇总.md) · 基础面经（线程同步方式：event、旗语 semaphore）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q66](../面试书_CrackingVLSI/04_硬件描述语言.md#q66-什么是信号量semaphore什么时候会用到它)（信号量 semaphore）

### 20. mailbox 的作用是什么？有界和无界 mailbox 有何区别？

**题目来源**

- [小鹏汽车-NoC IP验证-校招-一至二面](../面经/验证/小鹏汽车-NoC%20IP验证-校招-一至二面.md)（mailbox 的定义与典型使用场景）
- [国科微-数字IC验证-实习-一至二面](../面经/验证/国科微-数字IC验证-实习-一至二面.md)（driver 如何利用 mailbox 完成 ID 解耦）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q67](../面试书_CrackingVLSI/04_硬件描述语言.md#q67-什么是-mailbox它可以怎样在线程间传递数据)、[Q68](../面试书_CrackingVLSI/04_硬件描述语言.md#q68-有界和无界-mailbox-有什么区别怎样创建无界-mailbox)（信箱 mailbox、有界与无界 mailbox）

## 第8章 面向对象编程的高级技巧指南（Q21）

### 21. 基类句柄指向派生类对象时，virtual 有什么作用？

**题目来源**

- [小鹏汽车-SoC验证-秋招-一面](../面经/验证/小鹏汽车-SoC验证-秋招-一面.md)（virtual function/task 未声明 virtual 会出现什么问题）
- [芯动科技-PCIe验证-校招-一至二面](../面经/验证/芯动科技-PCIe验证-校招-一至二面.md)（讲解多态时结合 virtual 关键字说明子类重写）
- [字节跳动-AI芯片研发-校招-一面](../面经/验证/字节跳动-AI芯片研发-校招-一面.md)（父类子类句柄关系；virtual 实现多态）
- [行云集成电路-数字IC验证-实习-面试记录](../面经/验证/行云集成电路-数字IC验证-实习-面试记录.md)（面向对象多态的理解）
- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（父类句柄与子类句柄互相赋值，分析输出）
- [达摩院-数字IC验证-校招-多轮面试](../面经/验证/达摩院-数字IC验证-校招-多轮面试.md)（多态概念、virtual 用法、父类/子类指针指向规则）
- [芯动科技-PCIe验证-校招-一面-01](../面经/验证/芯动科技-PCIe验证-校招-一面-01.md)、[芯动科技-PCIe验证-校招-一面-02](../面经/验证/芯动科技-PCIe验证-校招-一面-02.md)（OOP 多态理解）
- 《Cracking Digital VLSI Verification Interview》第 4 章 [Q74](../面试书_CrackingVLSI/04_硬件描述语言.md#q74-这两种派生类重写方法的写法有区别吗)、[Q75](../面试书_CrackingVLSI/04_硬件描述语言.md#q75-下面的基类和派生类代码有问题吗通过句柄能访问哪些成员)、[Q76](../面试书_CrackingVLSI/04_硬件描述语言.md#q76-packet-和-badpacket-都定义了-compute_crc示例会按什么顺序调用它们)（派生类覆盖是否必须加 virtual、基类句柄指向派生类对象、virtual 函数的调用顺序）

## 第9章 功能覆盖率（Q22-Q27）

### 22. 代码覆盖率和功能覆盖率有什么区别？

**题目来源**

- [小鹏汽车-NoC IP验证-校招-一至二面](../面经/验证/小鹏汽车-NoC%20IP验证-校招-一至二面.md)（代码覆盖率与功能覆盖率的分类，是否做过断言验证）
- [芯原-数字IC验证-校招-一至三面](../面经/验证/芯原-数字IC验证-校招-一至三面.md)（功能覆盖率与代码覆盖率的区别）
- [地平线-数字IC验证-校招-一至二面](../面经/验证/地平线-数字IC验证-校招-一至二面.md)（功能覆盖率与代码覆盖率区别）
- [大疆-数字IC验证-校招及初级社招-一至二面](../面经/验证/大疆-数字IC验证-校招及初级社招-一至二面.md)（多种覆盖率区别）
- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（代码覆盖率与功能覆盖率的关联）
- [兆易创新-传感器芯片验证-校招-一至四面](../面经/验证/兆易创新-传感器芯片验证-校招-一至四面.md)（code coverage 的组成）
- [某公司-数字IC验证-实习-面试记录](../面经/验证/某公司-数字IC验证-实习-面试记录.md)（功能覆盖率与代码覆盖率的细分类型）
- [通用-数字IC验证-实习-题目汇总](../面经/验证/通用-数字IC验证-实习-题目汇总.md) · 基础面经（功能覆盖率、代码覆盖率、断言覆盖率）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q100](../面试书_CrackingVLSI/06_验证方法学.md#q100-代码覆盖率与功能覆盖率各衡量什么)（代码覆盖率与功能覆盖率的区别）

### 23. covergroup、coverpoint、bin 和 cross 的关系是什么？

**题目来源**

- [字节跳动-SoC验证-校招-面试记录](../面经/验证/字节跳动-SoC验证-校招-面试记录.md)（功能覆盖率 fcov 的写法：bins / coverpoint / covergroup；cross 交叉覆盖率的实现）
- [某公司-数字IC验证-实习-一面](../面经/验证/某公司-数字IC验证-实习-一面.md)（covergroup 所使用的 item 来源、内部成员变量；现场手写 coverpoint）
- [达摩院-数字IC验证-校招-多轮面试](../面经/验证/达摩院-数字IC验证-校招-多轮面试.md)（covergroup 相关代码编写）
- [昕原-数字IC验证-实习-多轮面试](../面经/验证/昕原-数字IC验证-实习-多轮面试.md)（指定两个数值时如何做覆盖率收集）
- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（交叉覆盖率相关知识点）
- [芯原-数字IC验证-校招-一至三面](../面经/验证/芯原-数字IC验证-校招-一至三面.md)（功能覆盖率的 bins 设计，是否实现 cross）
- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（功能覆盖率的配置项与设计思路）
- [泰凌微-数字IC验证-校招-一至二面](../面经/验证/泰凌微-数字IC验证-校招-一至二面.md)（覆盖率收集 bins）
- [芯动科技-PCIe验证-校招-一面-01](../面经/验证/芯动科技-PCIe验证-校招-一面-01.md)（功能覆盖率写法；覆盖率采样信号选择）
- [字节跳动-AI芯片研发-校招-一面](../面经/验证/字节跳动-AI芯片研发-校招-一面.md)（覆盖 array[0] 的 200、300、500、800）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q104](../面试书_CrackingVLSI/06_验证方法学.md#q104-systemverilog-可以用哪两类构造来实现功能覆盖率)、[Q106](../面试书_CrackingVLSI/06_验证方法学.md#q106-什么是-coverpoint什么是-bin两者有什么关系)（功能覆盖率在 SV 中的两种构造、coverpoint 和 bins）

### 24. ignore_bins、illegal_bins、wildcard bins 和 transition bins 分别是什么？

**题目来源**

- [字节跳动-SoC验证-校招-面试记录](../面经/验证/字节跳动-SoC验证-校招-面试记录.md)（无效 bins 的定义：ignore_bins / illegal_bins）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q108](../面试书_CrackingVLSI/06_验证方法学.md#q108-ignore_bins-和-illegal_bins-有什么区别)、[Q109](../面试书_CrackingVLSI/06_验证方法学.md#q109-怎样写-coverpoint-记录表达式在不同采样之间的变化)、[Q112](../面试书_CrackingVLSI/06_验证方法学.md#q112-什么是-wildcard-bins哪些位可以参与通配)（ignore_bins 与 illegal_bins、transition bins、wildcard bins）

### 25. 为什么 cross 的 bin 数量增长很快？怎样控制规模？

**题目来源**

- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q113](../面试书_CrackingVLSI/06_验证方法学.md#q113-什么是交叉覆盖率什么场景需要用-cross)、[Q114](../面试书_CrackingVLSI/06_验证方法学.md#q114-下面的-cross-会建立多少个交叉-bin)（交叉覆盖率 cross、cross 创建了多少个 bins）

### 26. 高代码覆盖率是否代表高功能覆盖率？两者不一致说明什么？

**题目来源**

- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（代码覆盖率高是否代表功能覆盖率一定高；代码覆盖率高但功能覆盖率低的场景分析方法）
- [达摩院-数字IC验证-校招-二面](../面经/验证/达摩院-数字IC验证-校招-二面.md)（不同覆盖率矛盾场景：高代码覆盖率低功能覆盖率、低代码覆盖率高功能覆盖率）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q102](../面试书_CrackingVLSI/06_验证方法学.md#q102-功能覆盖率接近-100代码覆盖率却不足-60可能是什么原因)、[Q103](../面试书_CrackingVLSI/06_验证方法学.md#q103-代码覆盖率接近-100功能覆盖率却不足-60可能是什么原因)（高功能+低代码说明什么、高代码+低功能说明什么）

### 27. 功能覆盖率应在什么时候采样？per_instance 有什么作用？

**题目来源**

- [某公司-数字IC验证-实习-一面](../面经/验证/某公司-数字IC验证-实习-一面.md)（covergroup 所使用的 item 来源、内部成员变量）
- [寒武纪-数字IC验证-秋招-一面](../面经/验证/寒武纪-数字IC验证-秋招-一面.md)（功能覆盖率收集时机）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q116](../面试书_CrackingVLSI/06_验证方法学.md#q116-有哪些办法触发-covergroup-采样)、[Q120](../面试书_CrackingVLSI/06_验证方法学.md#q120-按实例和按类型统计覆盖率有什么区别怎样设置选项)（covergroup 有哪几种采样方式、per-instance 与 per-type 的区别）
