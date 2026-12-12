# UVM 八股

## 目录

- [第2章 一个简单的UVM验证平台（Q1-Q4）](#第2章-一个简单的uvm验证平台q1-q4)
  - [1. 验证平台的基本组成是什么？各组件之间如何配合？](#1-验证平台的基本组成是什么各组件之间如何配合)
  - [2. monitor 的作用是什么？验证环境能否省略 monitor？](#2-monitor-的作用是什么验证环境能否省略-monitor)
  - [3. run_test() 是如何启动整个 UVM 平台的？](#3-run_test-是如何启动整个-uvm-平台的)
  - [4. agent 是什么？包含哪些组件？可以配置什么？](#4-agent-是什么包含哪些组件可以配置什么)
- [第3章 UVM基础（Q5-Q13）](#第3章-uvm基础q5-q13)
  - [5. uvm_object 与 uvm_component 有什么区别？](#5-uvm_object-与-uvm_component-有什么区别)
  - [6. config_db 完成 set 后，若源变量发生变化，get 到的值是否同步更新？](#6-config_db-完成-set-后若源变量发生变化get-到的值是否同步更新)
  - [7. uvm_info 有哪些详细程度？它和消息的严重程度有什么关系？](#7-uvm_info-有哪些详细程度它和消息的严重程度有什么关系)
  - [8. uvm_config_db 的 set 和 get 各有哪四个参数？](#8-uvm_config_db-的-set-和-get-各有哪四个参数)
  - [9. UVM 组件怎样组成一棵树？根节点和测试用例在哪里？](#9-uvm-组件怎样组成一棵树根节点和测试用例在哪里)
  - [10. 多个组件给同一项配置赋值，最后读到的是哪一个？](#10-多个组件给同一项配置赋值最后读到的是哪一个)
  - [11. 用 config_db 配置一组 agent 时，agt_* 应该写在哪个参数里？](#11-用-config_db-配置一组-agent-时agt_-应该写在哪个参数里)
  - [12. config_db 的 set 和 get 怎样匹配组件路径？](#12-config_db-的-set-和-get-怎样匹配组件路径)
  - [13. 一个 uvm_component 从创建到测试结束会经历什么？](#13-一个-uvm_component-从创建到测试结束会经历什么)
- [第4章 UVM中的TLM1.0通信（Q14-Q15）](#第4章-uvm中的tlm10通信q14-q15)
  - [14. TLM 中的 port、export 和 imp 各起什么作用？](#14-tlm-中的-portexport-和-imp-各起什么作用)
  - [15. 验证环境中为什么用 tlm_fifo？它解决了什么问题？](#15-验证环境中为什么用-tlm_fifo它解决了什么问题)
- [第5章 UVM验证平台的运行（Q16-Q21）](#第5章-uvm验证平台的运行q16-q21)
  - [16. UVM 的 phase 分为哪两大类？](#16-uvm-的-phase-分为哪两大类)
  - [17. run_test 从哪里开始执行？UVM 各阶段的先后顺序是怎样的？](#17-run_test-从哪里开始执行uvm-各阶段的先后顺序是怎样的)
  - [18. run_phase 和 main_phase 有什么区别？它们怎样配合？](#18-run_phase-和-main_phase-有什么区别它们怎样配合)
  - [19. 为什么 build_phase 是自顶向下执行？](#19-为什么-build_phase-是自顶向下执行)
  - [20. 运行时检测到复位，怎样用 phase jump 跳回 reset_phase？](#20-运行时检测到复位怎样用-phase-jump-跳回-reset_phase)
  - [21. UVM 的 objection 机制是什么？有什么用？](#21-uvm-的-objection-机制是什么有什么用)
- [第6章 UVM中的sequence（Q22-Q30）](#第6章-uvm中的sequenceq22-q30)
  - [22. seq.start() 与 start_item、finish_item 分别用来启动什么？](#22-seqstart-与-start_itemfinish_item-分别用来启动什么)
  - [23. driver 和 sequencer 怎样握手交付一笔请求？](#23-driver-和-sequencer-怎样握手交付一笔请求)
  - [24. sequence 的生命周期回调有哪些？顺序是什么？](#24-sequence-的生命周期回调有哪些顺序是什么)
  - [25. m_sequencer 和 p_sequencer 有什么区别？](#25-m_sequencer-和-p_sequencer-有什么区别)
  - [26. 使用 uvm_do 宏时 sequence 会不会阻塞？](#26-使用-uvm_do-宏时-sequence-会不会阻塞)
  - [27. sequence 脱离 sequencer 时，如何直接向 driver 发送激励？](#27-sequence-脱离-sequencer-时如何直接向-driver-发送激励)
  - [28. virtual sequence 是什么？和普通 sequence 有什么区别？如何协调多个 sequencer？](#28-virtual-sequence-是什么和普通-sequence-有什么区别如何协调多个-sequencer)
  - [29. sequence 怎样通过 config_db 读取组件的配置？](#29-sequence-怎样通过-config_db-读取组件的配置)
  - [30. driver 怎样把响应 rsp 送回发出请求的 sequence？](#30-driver-怎样把响应-rsp-送回发出请求的-sequence)

## 第2章 一个简单的UVM验证平台（Q1-Q4）

### 1. 验证平台的基本组成是什么？各组件之间如何配合？

**题目来源**

- [达摩院-数字IC验证-校招-一面](../面经/验证/达摩院-数字IC验证-校招-一面.md)（凉经）（Testbench 的基本组成）
- [小米-数字IC验证-实习-多轮面试](../面经/验证/小米-数字IC验证-实习-多轮面试.md)（简单 UVM 平台包含的组件；各组件之间的配合逻辑）
- [海光-数字IC验证-校招-一至二面](../面经/验证/海光-数字IC验证-校招-一至二面.md)（验证平台结构与数据流向）
- [昆仑芯-数字IC验证-校招-一面](../面经/验证/昆仑芯-数字IC验证-校招-一面.md)（UVM 有哪些组件）
- [地平线-数字IC验证-校招-一至二面](../面经/验证/地平线-数字IC验证-校招-一至二面.md)（UVM 的 Driver、Sequencer、Monitor、Agent 四大组件各自功能）
- [蔚来-AI计算芯片验证-校招-一面](../面经/验证/蔚来-AI计算芯片验证-校招-一面.md)（验证环境组件与构建顺序）
- [字节跳动-AI芯片研发-校招-一面](../面经/验证/字节跳动-AI芯片研发-校招-一面.md)（sequence 和 monitor 的数据传输方式）
- [昕原-数字IC验证-实习-多轮面试](../面经/验证/昕原-数字IC验证-实习-多轮面试.md)（monitor 和 scoreboard 之间的通信方式）
- [集益威-数字IC验证-秋招-面试记录](../面经/验证/集益威-数字IC验证-秋招-面试记录.md)（项目框架、各组件功能、组件之间的通信方式）
- [集益威-数字IC验证-秋招-一面](../面经/验证/集益威-数字IC验证-秋招-一面.md)（UVM 框架：验证环境的基本框架）
- [中茵微-数字IC验证-校招-一面](../面经/验证/中茵微-数字IC验证-校招-一面.md)（UVM 环境整体框架结构）
- [字节跳动-数字IC验证-秋招-一面](../面经/验证/字节跳动-数字IC验证-秋招-一面.md)（UVM 整体框架讲解）
- [字节跳动-SoC验证-校招-面试记录](../面经/验证/字节跳动-SoC验证-校招-面试记录.md)（环境整体架构）
- [芯原-数字IC验证-校招-一至三面](../面经/验证/芯原-数字IC验证-校招-一至三面.md)（UVM 验证环境的整体架构）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q12](../面试书_CrackingVLSI/06_验证方法学.md#q12-uvm-中的-agent-是什么为什么要把接口相关的组件放在一起)、[Q13](../面试书_CrackingVLSI/06_验证方法学.md#q13-一个-uvm-agent-可以包含哪些组件)、[Q17](../面试书_CrackingVLSI/06_验证方法学.md#q17-sequencer-和-driver-分别负责什么为什么要分开)、[Q18](../面试书_CrackingVLSI/06_验证方法学.md#q18-uvm-中-monitor-与-scoreboard-的职责有什么不同)（Agent 包含哪些组件、sequencer 和 driver 是什么、monitor 与 scoreboard 的区别）

### 2. monitor 的作用是什么？验证环境能否省略 monitor？

**题目来源**

- [某公司-数字IC验证-校招-一面](../面经/验证/某公司-数字IC验证-校招-一面.md)（monitor 采样数据流向，验证环境能否省略 monitor）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q18](../面试书_CrackingVLSI/06_验证方法学.md#q18-uvm-中-monitor-与-scoreboard-的职责有什么不同)（monitor 与 scoreboard 的区别）

### 3. run_test() 是如何启动整个 UVM 平台的？

**题目来源**

- [字节跳动-数字IC验证-实习-题目汇总](../面经/验证/字节跳动-数字IC验证-实习-题目汇总.md) · 高频题（在 TB 中调用 run_test 后触发整个 UVM 平台执行的原理）
- [墨芯-数字IC验证-秋招-一至二面](../面经/验证/墨芯-数字IC验证-秋招-一至二面.md)（case package 中多 case 场景下，UVM 通过命令行指定启动 case 的底层原理）
- [韬润-数字IC验证-实习-一面](../面经/验证/韬润-数字IC验证-实习-一面.md)（uvm 环境的启动流程）
- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（UVM 环境的启动流程）
- [泰凌微-数字IC验证-校招-一至二面](../面经/验证/泰凌微-数字IC验证-校招-一至二面.md)（uvm 启动流程）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q19](../面试书_CrackingVLSI/06_验证方法学.md#q19-用哪个方法启动-uvm-测试平台怎样调用)（run_test 如何启动 testbench）

### 4. agent 是什么？包含哪些组件？可以配置什么？

**题目来源**

- [中茵微-数字IC验证-校招-一面](../面经/验证/中茵微-数字IC验证-校招-一面.md)（agent 支持的可配置选项，可配置设计的目的）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q12](../面试书_CrackingVLSI/06_验证方法学.md#q12-uvm-中的-agent-是什么为什么要把接口相关的组件放在一起)、[Q13](../面试书_CrackingVLSI/06_验证方法学.md#q13-一个-uvm-agent-可以包含哪些组件)、[Q15](../面试书_CrackingVLSI/06_验证方法学.md#q15-主动-agent-与被动-agent-的工作方式有什么不同)、[Q16](../面试书_CrackingVLSI/06_验证方法学.md#q16-怎样把一个-agent-配置成主动或被动)（Agent 可以包含哪些组件、如何把 agent 配置为 ACTIVE 或 PASSIVE）

## 第3章 UVM基础（Q5-Q13）

### 5. uvm_object 与 uvm_component 有什么区别？

**题目来源**

- [小米-ASIC验证-实习-一至二面](../面经/验证/小米-ASIC验证-实习-一至二面.md)（uvm_object 与 uvm_component 的区别）
- [平头哥-数字IC验证-秋招-一面-01](../面经/验证/平头哥-数字IC验证-秋招-一面-01.md)（uvm_object 与 uvm_component 的区别）
- [新凯来-数字IC验证-校招-多轮面试](../面经/验证/新凯来-数字IC验证-校招-多轮面试.md)（uvm_object 与 uvm_component 的区别）
- [集益威-数字IC验证-秋招-一面](../面经/验证/集益威-数字IC验证-秋招-一面.md)（component 与 object 的区别）
- [集益威-数字IC验证-秋招-面试记录](../面经/验证/集益威-数字IC验证-秋招-面试记录.md)（component 和 object 的区别）
- [字节跳动-SoC验证-校招-面试记录](../面经/验证/字节跳动-SoC验证-校招-面试记录.md)（component 与 object 的区别）

### 6. config_db 完成 set 后，若源变量发生变化，get 到的值是否同步更新？

**题目来源**

- [合见工软-数字IC验证-校招-一面](../面经/验证/合见工软-数字IC验证-校招-一面.md)（config_db 完成 set 后，若源变量发生变化，get 到的值是否同步更新）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q58](../面试书_CrackingVLSI/06_验证方法学.md#q58-uvm_config_db-用来解决什么问题)、[Q59](../面试书_CrackingVLSI/06_验证方法学.md#q59-怎样用-uvm_config_db-的-set-和-get-传递配置)（uvm_config_db 是什么、用来做什么、get 和 set 方法怎么用）

### 7. uvm_info 有哪些详细程度？它和消息的严重程度有什么关系？

**题目来源**

- [合见工软-数字IC验证-校招-一面](../面经/验证/合见工软-数字IC验证-校招-一面.md)（uvm_info 的消息等级分类）

### 8. uvm_config_db 的 set 和 get 各有哪四个参数？

**题目来源**

- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（config_db 四个参数含义）
- [通用-数字IC验证-实习-题目汇总](../面经/验证/通用-数字IC验证-实习-题目汇总.md) · 基础面经（config_db 机制）
- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（config_db 核心作用与各参数含义）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（config_db 的参数数量与含义）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q59](../面试书_CrackingVLSI/06_验证方法学.md#q59-怎样用-uvm_config_db-的-set-和-get-传递配置)（uvm_config_db 的 get 和 set 方法怎么用和四参数含义）

### 9. UVM 组件怎样组成一棵树？根节点和测试用例在哪里？

**题目来源**

- [燧原科技-AI芯片验证-校招-一面](../面经/验证/燧原科技-AI芯片验证-校招-一面.md)（描述 UVM 的树形结构）
- [小鹏汽车-NoC IP验证-校招-一至二面](../面经/验证/小鹏汽车-NoC%20IP验证-校招-一至二面.md) · 一面（UVM 的层次结构介绍）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q65](../面试书_CrackingVLSI/06_验证方法学.md#q65-uvm_root-是什么类它在组件树的什么位置)、[Q66](../面试书_CrackingVLSI/06_验证方法学.md#q66-uvm_test-的直接基类是谁测试实例的父组件又是谁)（uvm_root 是什么、uvm_test 的父类是谁）

### 10. 多个组件给同一项配置赋值，最后读到的是哪一个？

**题目来源**

- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（多层级组件对同一变量执行 set 操作时的生效规则）
- [汇顶科技-数字IC验证-校招-一面-01](../面经/验证/汇顶科技-数字IC验证-校招-一面-01.md)（set 操作的前后顺序）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q60](../面试书_CrackingVLSI/06_验证方法学.md#q60-层次较低的组件能通过配置数据库把句柄交给上层吗)（低层组件能把句柄传给高层组件吗和配置流向）

### 11. 用 config_db 配置一组 agent 时，agt_* 应该写在哪个参数里？

**题目来源**

- [汇顶科技-数字IC验证-校招-一面-01](../面经/验证/汇顶科技-数字IC验证-校招-一面-01.md)（config_db 字段名的前缀匹配规则）

### 12. config_db 的 set 和 get 怎样匹配组件路径？

**题目来源**

- [合见工软-数字IC验证-校招-一面](../面经/验证/合见工软-数字IC验证-校招-一面.md)（config_db 中 set/get 操作的层级匹配规则）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q59](../面试书_CrackingVLSI/06_验证方法学.md#q59-怎样用-uvm_config_db-的-set-和-get-传递配置)（uvm_config_db 的 get 和 set 方法怎么用和参数匹配）

### 13. 一个 uvm_component 从创建到测试结束会经历什么？

**题目来源**

- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q54](../面试书_CrackingVLSI/06_验证方法学.md#q54-什么是-uvm-的阶段机制phasing)、[Q55](../面试书_CrackingVLSI/06_验证方法学.md#q55-组件会经历哪些阶段运行期的细分阶段与-run_phase-是什么关系)（什么是 phasing、UVM 组件有哪些 phase）

## 第4章 UVM中的TLM1.0通信（Q14-Q15）

### 14. TLM 中的 port、export 和 imp 各起什么作用？

**题目来源**

- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（对 TLM 端口 port、export、import 的理解）
- [通用-数字IC验证-实习-题目汇总](../面经/验证/通用-数字IC验证-实习-题目汇总.md) · 基础面经（TLM 通信：port / export / imp / analysis_port）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q4](../面试书_CrackingVLSI/06_验证方法学.md#q4-tlm-的-port-和-export-各起什么作用)（什么是 TLM port 和 export）

### 15. 验证环境中为什么用 tlm_fifo？它解决了什么问题？

**题目来源**

- [平头哥-数字IC验证-秋招-一面-01](../面经/验证/平头哥-数字IC验证-秋招-一面-01.md)（验证环境中使用 tlm_fifo 的必要性）
- [小米-处理器验证-校招-一至二面](../面经/验证/小米-处理器验证-校招-一至二面.md)（是否接触过 TLM 通信——开放题，可借此展开）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q5](../面试书_CrackingVLSI/06_验证方法学.md#q5-什么是-tlm-fifo为什么要在组件之间加一个-fifo)、[Q8](../面试书_CrackingVLSI/06_验证方法学.md#q8-analysis-portanalysis-fifo-与常用的-tlm-端口fifo-有什么区别用在什么地方)（什么是 TLM FIFO、Analysis port/FIFO 与 TLM port/FIFO 的区别）

## 第5章 UVM验证平台的运行（Q16-Q21）

### 16. UVM 的 phase 分为哪两大类？

**题目来源**

- [中兴通讯-数字IC验证-校招-一至二面](../面经/验证/中兴通讯-数字IC验证-校招-一至二面.md) · 领军计划（耗时与不耗时 phase 的区分）
- [蔚来-AI计算芯片验证-校招-一面](../面经/验证/蔚来-AI计算芯片验证-校招-一面.md)（uvm phase 机制完整分类以及可放置延时的 phase）
- [泰凌微-数字IC验证-校招-一至二面](../面经/验证/泰凌微-数字IC验证-校招-一至二面.md)（uvm phase 机制）
- [行云集成电路-数字IC验证-实习-面试记录](../面经/验证/行云集成电路-数字IC验证-实习-面试记录.md)（task phase 和 function phase 的理解、属于 task phase 的类型）
- [国科微-数字IC验证-实习-一至二面](../面经/验证/国科微-数字IC验证-实习-一至二面.md)（静态 phase 和动态 phase 区别）
- [韬润-数字IC验证-实习-一面](../面经/验证/韬润-数字IC验证-实习-一面.md)（uvm 包含哪些 phase）
- [昆仑芯-数字IC验证-秋招-二面](../面经/验证/昆仑芯-数字IC验证-秋招-二面.md)（phase 机制；各 phase 工作内容）
- [思朗-数字IC验证-校招-一至二面](../面经/验证/思朗-数字IC验证-校招-一至二面.md)（UVM：phase 机制）
- [芯动科技-PCIe验证-校招-一面-01](../面经/验证/芯动科技-PCIe验证-校招-一面-01.md)（phase 机制）
- [小米-数字IC验证-秋招-一面](../面经/验证/小米-数字IC验证-秋招-一面.md)（phase 机制，举例 factory 特性）
- [小米-ASIC验证-实习-一至二面](../面经/验证/小米-ASIC验证-实习-一至二面.md)（UVM phase 机制的详细讲解）
- [ArmChina-数字IC设计验证-校招-一面](../面经/验证/ArmChina-数字IC设计验证-校招-一面.md)（UVM 各类机制：factory、config、phase）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q55](../面试书_CrackingVLSI/06_验证方法学.md#q55-组件会经历哪些阶段运行期的细分阶段与-run_phase-是什么关系)（公共阶段和运行期阶段）

### 17. run_test 从哪里开始执行？UVM 各阶段的先后顺序是怎样的？

**题目来源**

- [通用-数字IC验证-实习-题目汇总](../面经/验证/通用-数字IC验证-实习-题目汇总.md) · 基础面经（phase 机制：各 phase 执行顺序）
- [字节跳动-数字IC验证-实习-题目汇总](../面经/验证/字节跳动-数字IC验证-实习-题目汇总.md) · 高频题（run_test 开始执行的是哪个 phase、UVM 中 phase 的完整分类与分组）
- [中兴通讯-数字IC验证-校招-一至二面](../面经/验证/中兴通讯-数字IC验证-校招-一至二面.md) · 领军计划（UVM Phase 机制的总体执行顺序）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（build 与 connect 的先后顺序、执行流程以及顺序原因）
- [韬润-数字IC验证-实习-一面](../面经/验证/韬润-数字IC验证-实习-一面.md)（build phase 的执行顺序以及顺序原因）
- [行云集成电路-数字IC验证-实习-面试记录](../面经/验证/行云集成电路-数字IC验证-实习-面试记录.md)（build 和 connect phase 的顺序）
- [国科微-数字IC验证-实习-一至二面](../面经/验证/国科微-数字IC验证-实习-一至二面.md)（phase 运行顺序、顺序设计原因）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q55](../面试书_CrackingVLSI/06_验证方法学.md#q55-组件会经历哪些阶段运行期的细分阶段与-run_phase-是什么关系)（UVM 各阶段的执行顺序）

### 18. run_phase 和 main_phase 有什么区别？它们怎样配合？

**题目来源**

- [小米-处理器验证-校招-一至二面](../面经/验证/小米-处理器验证-校招-一至二面.md)（run_phase 与 main_phase 的区别）
- [芯动科技-PCIe验证-校招-一至二面](../面经/验证/芯动科技-PCIe验证-校招-一至二面.md)（run_phase 与 main_phase 的区别）
- [小鹏汽车-SoC验证-秋招-一面](../面经/验证/小鹏汽车-SoC验证-秋招-一面.md)（区别；main_phase 写了 raise_objection 而 run_phase 没写，run_phase 能否正常运行）
- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（两者关系；main_phase 里 raise/drop objection 时 run_phase 是否继续执行）
- [蔚来-AI计算芯片验证-校招-一面](../面经/验证/蔚来-AI计算芯片验证-校招-一面.md)（run phase 和 main phase 能否同时使用）
- [行云集成电路-数字IC验证-实习-面试记录](../面经/验证/行云集成电路-数字IC验证-实习-面试记录.md)（run phase 和 12 个子 phase 的关系，能否同时使用）
- [飞腾-数字IC验证-校招-一面](../面经/验证/飞腾-数字IC验证-校招-一面.md)（main_phase 执行 drop 后是否影响 run_phase）
- [大疆-数字IC验证-校招及初级社招-一至二面](../面经/验证/大疆-数字IC验证-校招及初级社招-一至二面.md)（main 与 run 的区别，二者同时存在的风险）
- [中兴通讯-数字IC验证-校招-一至二面](../面经/验证/中兴通讯-数字IC验证-校招-一至二面.md) · 领军计划（run_phase 与 main_phase 的关联）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q55](../面试书_CrackingVLSI/06_验证方法学.md#q55-组件会经历哪些阶段运行期的细分阶段与-run_phase-是什么关系)（与 run_phase 并行的 12 个运行期阶段）

### 19. 为什么 build_phase 是自顶向下执行？

**题目来源**

- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（build_phase / main_phase / configure_phase 中 AXI VIP 和 APB VIP 的配置——应用型）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q56](../面试书_CrackingVLSI/06_验证方法学.md#q56-为什么-build_phase-沿组件层次自顶向下执行)（为什么 build_phase 在组件层次中自顶向下执行）

### 20. 运行时检测到复位，怎样用 phase jump 跳回 reset_phase？

**题目来源**

- [思朗-数字IC验证-校招-一至二面](../面经/验证/思朗-数字IC验证-校招-一至二面.md)（main_phase 运行中途需要触发复位时的跳转方式）
- [飞腾-数字IC验证-校招-一面](../面经/验证/飞腾-数字IC验证-校招-一面.md)（phase.jump 相关问题）

### 21. UVM 的 objection 机制是什么？有什么用？

**题目来源**

- [蔚来-AI计算芯片验证-校招-一面](../面经/验证/蔚来-AI计算芯片验证-校招-一面.md)（objection 机制）
- [昆仑芯-数字IC验证-秋招-二面](../面经/验证/昆仑芯-数字IC验证-秋招-二面.md)（raise_objection 与 drop_objection 用法）
- [小鹏汽车-SoC验证-秋招-一面](../面经/验证/小鹏汽车-SoC验证-秋招-一面.md)（main_phase 写了 raise_objection 而 run_phase 没写，run_phase 能否正常运行）
- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（main_phase 里 raise/drop objection 时 run_phase 是否继续执行）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q52](../面试书_CrackingVLSI/06_验证方法学.md#q52-什么是-objection什么时候需要它)（什么是 objection？有什么用？）

## 第6章 UVM中的sequence（Q22-Q30）

### 22. seq.start() 与 start_item、finish_item 分别用来启动什么？

**题目来源**

- [平头哥-数字IC验证-秋招-一面-01](../面经/验证/平头哥-数字IC验证-秋招-一面-01.md)（凉经）（seq.start() 与 start_item...end_item 的差异）
- [某公司-数字IC验证-实习-面试记录](../面经/验证/某公司-数字IC验证-实习-面试记录.md)（UVM 中 sequence 的启动机制）
- [昆仑芯-数字IC验证-秋招-二面](../面经/验证/昆仑芯-数字IC验证-秋招-二面.md)（sequence 启动方法）
- [昆仑芯-数字IC验证-校招-二面](../面经/验证/昆仑芯-数字IC验证-校招-二面.md)（sequence 启动方式，项目中的实际使用案例）
- [小米-数字IC验证-秋招-一面](../面经/验证/小米-数字IC验证-秋招-一面.md)（sequence 启动方式、优缺点）
- [中兴通讯-数字IC验证-校招-一至二面](../面经/验证/中兴通讯-数字IC验证-校招-一至二面.md) · 领军计划（Sequence 启动方式）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q20](../面试书_CrackingVLSI/06_验证方法学.md#q20-怎样在-sequencer-上运行一个-sequence)、[Q23](../面试书_CrackingVLSI/06_验证方法学.md#q23-sequence-的-start-是阻塞调用还是非阻塞调用)（运行一个 sequence 需要哪些步骤、start 是阻塞还是非阻塞）

### 23. driver 和 sequencer 怎样握手交付一笔请求？

**题目来源**

- [小米-ASIC验证-实习-一至二面](../面经/验证/小米-ASIC验证-实习-一至二面.md)（UVM 中 sequencer 与 driver 的握手机制）
- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（driver 与 sequence 的握手机制）
- [字节跳动-SoC验证-校招-面试记录](../面经/验证/字节跳动-SoC验证-校招-面试记录.md)（driver 驱动 sequence 的方式）
- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（driver 向 sequence 传递 item 的方式）
- [燧原科技-AI芯片验证-校招-一面](../面经/验证/燧原科技-AI芯片验证-校招-一面.md)（sequence、driver、sequencer 三者工作交互逻辑）
- [某公司-数字IC验证-校招-一面](../面经/验证/某公司-数字IC验证-校招-一面.md)（sequencer 与 driver 交互逻辑）
- [泰凌微-数字IC验证-校招-一至二面](../面经/验证/泰凌微-数字IC验证-校招-一至二面.md)（seq 和 drv 握手）
- [泰凌微-数字IC验证-实习-面试记录](../面经/验证/泰凌微-数字IC验证-实习-面试记录.md)（sequence、sequencer、driver 的功能与互相通信机制）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q21](../面试书_CrackingVLSI/06_验证方法学.md#q21-sequencesequencer-和-driver-怎样完成一次请求握手)（sequencer 与 driver 之间的协议握手是怎样的）

### 24. sequence 的生命周期回调有哪些？顺序是什么？

**题目来源**

- [泰凌微-数字IC验证-校招-一面](../面经/验证/泰凌微-数字IC验证-校招-一面.md)（pre_body/body/post_body 执行顺序是 sequence 生命周期考点）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q22](../面试书_CrackingVLSI/06_验证方法学.md#q22-sequence-的-pre_body-和-post_body-有什么作用每次都会被调用吗)（pre_body 和 post_body 是什么？它们总会被调用吗）

### 25. m_sequencer 和 p_sequencer 有什么区别？

**题目来源**

- [平头哥-数字IC验证-秋招-一面-01](../面经/验证/平头哥-数字IC验证-秋招-一面-01.md)（凉经）（p_sqr 与 m_sqr 的区别）
- [达摩院-数字IC验证-校招-一面](../面经/验证/达摩院-数字IC验证-校招-一面.md)（凉经）（m sequencer 与 p sequencer 的区别；p sequencer 的定义与用途）
- [某TPU公司-AI训练芯片验证-校招-一至二面](../面经/验证/某TPU公司-AI训练芯片验证-校招-一至二面.md)（m_sequencer 与 p_sequencer 的关系）
- [海光-数字IC验证-校招-多轮面试](../面经/验证/海光-数字IC验证-校招-多轮面试.md)（m_sequencer 和 p_sequencer 的区别及转化方式）
- [乐鑫科技-数字IC验证-秋招-一面-02](../面经/验证/乐鑫科技-数字IC验证-秋招-一面-02.md)（m_sequencer 与 p_sequencer）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q30](../面试书_CrackingVLSI/06_验证方法学.md#q30-m_sequencer-是什么句柄)、[Q31](../面试书_CrackingVLSI/06_验证方法学.md#q31-p_sequencer-是什么与-m_sequencer-有什么区别)（m_sequencer 与 p_sequencer 是什么？有何区别）

### 26. 使用 uvm_do 宏时 sequence 会不会阻塞？

**题目来源**

- [达摩院-数字IC验证-校招-一面](../面经/验证/达摩院-数字IC验证-校招-一面.md)（凉经）（使用 uvm_do 宏时 sequence 是否会出现阻塞）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q23](../面试书_CrackingVLSI/06_验证方法学.md#q23-sequence-的-start-是阻塞调用还是非阻塞调用)（start 是阻塞还是非阻塞）

### 27. sequence 脱离 sequencer 时，如何直接向 driver 发送激励？

**题目来源**

- [字节跳动-AI芯片验证-批次未注明-一面](../面经/验证/字节跳动-AI芯片验证-批次未注明-一面.md)（sequence 脱离 sequencer 时，如何直接向 driver 发送激励）

### 28. virtual sequence 是什么？和普通 sequence 有什么区别？如何协调多个 sequencer？

**题目来源**

- [字节跳动-数字IC验证-实习-题目汇总](../面经/验证/字节跳动-数字IC验证-实习-题目汇总.md) · 高频题（virtual sequence vs 普通 sequence 的差异 + 为什么命名为 virtual）
- [豪威科技-数字IC验证-校招-一面](../面经/验证/豪威科技-数字IC验证-校招-一面.md)（virtual sequencer 怎么调度多个 AXI sequence）
- [合见工软-数字IC验证-校招-一面](../面经/验证/合见工软-数字IC验证-校招-一面.md)（virtual sequence 与物理接口的连接方法）
- [达摩院-数字IC验证-校招-一面](../面经/验证/达摩院-数字IC验证-校招-一面.md)（凉经）（virtual sequencer 与 virtual sequence 的用法）
- [兆易创新-传感器芯片验证-校招-一至四面](../面经/验证/兆易创新-传感器芯片验证-校招-一至四面.md)（virtual sequence 内激励在随机化时如何同步）
- [达摩院-数字IC验证-校招-二面](../面经/验证/达摩院-数字IC验证-校招-二面.md)（virtual sequencer 和 virtual sequence 的作用）
- [蔚来-AI计算芯片验证-校招-一面](../面经/验证/蔚来-AI计算芯片验证-校招-一面.md)（virtual sequence/sequencer 原理与使用意义）
- [ArmChina-数字IC设计验证-校招-三面](../面经/验证/ArmChina-数字IC设计验证-校招-三面.md)（virtual sequence 和 sequence 区别）
- [泰凌微-数字IC验证-校招-一至二面](../面经/验证/泰凌微-数字IC验证-校招-一至二面.md)（virtual sequence）
- [昕原-数字IC验证-实习-多轮面试](../面经/验证/昕原-数字IC验证-实习-多轮面试.md)（virtual sequence 的意义）
- [韬润-数字IC验证-实习-一面](../面经/验证/韬润-数字IC验证-实习-一面.md)（是否使用 virtual sequence 及其作用）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q43](../面试书_CrackingVLSI/06_验证方法学.md#q43-什么是-virtual-sequence用它协调多个接口有什么好处)（什么是 virtual sequence？有什么好处）

### 29. sequence 怎样通过 config_db 读取组件的配置？

**题目来源**

- [汇顶科技-数字IC验证-校招-一面-01](../面经/验证/汇顶科技-数字IC验证-校招-一面-01.md)（sequence 获取组件 config 的方式）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q58](../面试书_CrackingVLSI/06_验证方法学.md#q58-uvm_config_db-用来解决什么问题)、[Q59](../面试书_CrackingVLSI/06_验证方法学.md#q59-怎样用-uvm_config_db-的-set-和-get-传递配置)（uvm_config_db 是什么、get 和 set 方法怎么用）

### 30. driver 怎样把响应 rsp 送回发出请求的 sequence？

**题目来源**

- [字节跳动-数字IC验证-秋招-一面](../面经/验证/字节跳动-数字IC验证-秋招-一面.md)（driver 向 sequence 返回 rsp 的方式，`get_rsp` 相关机制）
- 《Cracking Digital VLSI Verification Interview》第 6 章 [Q29](../面试书_CrackingVLSI/06_验证方法学.md#q29-同一个-sequencer-上有多个-sequence-时driver-怎样把响应送回正确的-sequence)、[Q37](../面试书_CrackingVLSI/06_验证方法学.md#q37-item_done-是否带响应参数有什么区别)（多个 sequence 时如何保证响应送回正确的 sequence、item_done 带参数与不带参数的区别）
