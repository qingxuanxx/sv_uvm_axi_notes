# SV、UVM、AMBA 总线学习笔记

![最后更新](https://img.shields.io/badge/%E6%9C%80%E5%90%8E%E6%9B%B4%E6%96%B0-2026--12--12-blue)
![License](https://img.shields.io/badge/License-MIT-purple)
![GitHub Stars](https://img.shields.io/github/stars/qingxuanxx/sv_uvm_axi_notes?style=flat&color=yellow)
![面经](https://img.shields.io/badge/%E9%9D%A2%E7%BB%8F-100%E7%AF%87-orange)

> 数字IC验证（Digital IC Verification）学习笔记：SystemVerilog、UVM、AMBA 总线协议 + 面试八股 + 校招面经。

## 内容概览

- 📘 **SystemVerilog 学习笔记**：数据类型、随机化、线程通信、面向对象、功能覆盖率（第 2~9 章）
- 🚀 **UVM 实战学习笔记**：平台搭建、UVM 基础、TLM、phase、sequence、寄存器模型、factory、可重用性（第 1~9 章）
- 🔌 **AMBA 总线协议**：AXI、AXI-Lite、AXI-Stream、AHB、APB
- 🎯 **面试八股**收录 [SV 27 题](./sv学习笔记/sv_八股.md)、[UVM 30 题](./uvm学习笔记/uvm_八股.md)和 [AXI 40 题](./axi学习笔记/axi_八股.md)。
- 📄 **面试书笔记**：《Cracking Digital VLSI Verification Interview》整理
- 📝 **面经**收录 100 篇面试记录，涵盖校招和实习，按[设计（10 篇）](./面经/设计/)和[验证（90 篇）](./面经/验证/)整理。
- 🧩 **场景设计**：模块验证方案、feature 拆分、测试点分解、故障排查（待完成）
- ✍️ **笔试真题**：各公司笔试记录与高频考点归纳（待完成）
- 🖥️ **手撕代码**：面经手撕题目整理（待完成）

> **面经更新近况**：27 届秋招差不多结束了，最近小红书也没有什么新增面经。预计 2027 年 3–4 月，等大家开始找实习、参加春招的时候，我会陆续整理一批新面经放上来。

> 仓库里绝大多数面经整理自小红书，收录的帖子实在太多，没能逐一联系原作者征求同意。如果你是原作者，希望撤下对应的面经，可以[提交 Issue](https://github.com/qingxuanxx/sv_uvm_axi_notes/issues/new)联系我，附上仓库里的面经链接，我会尽快删除。

## 目录

```
sv_uvm_axi_notes/
├── sv学习笔记/         # SystemVerilog 学习笔记
│   ├── sv_ch2学习笔记.md    # 第2章：数据类型
│   ├── sv_ch3学习笔记.md    # 第3章：过程语句和子程序
│   ├── sv_ch4学习笔记.md    # 第4章：连接设计和测试平台
│   ├── sv_ch5学习笔记.md    # 第5章：面向对象编程基础
│   ├── sv_ch6学习笔记.md    # 第6章：随机化
│   ├── sv_ch7学习笔记.md    # 第7章：线程以及线程间的通信
│   ├── sv_ch8学习笔记.md    # 第8章：面向对象编程的高级技巧
│   ├── sv_ch9学习笔记.md    # 第9章：功能覆盖率
│   └── sv_八股.md
├── uvm学习笔记/        # UVM 实战学习笔记
│   ├── uvm_ch1学习笔记.md   # 第1章：与 UVM 的第一次接触
│   ├── uvm_ch2学习笔记.md   # 第2章：一个简单的 UVM 验证平台
│   ├── uvm_ch3学习笔记.md   # 第3章：UVM 基础
│   ├── uvm_ch4学习笔记.md   # 第4章：UVM 中的 TLM1.0 通信
│   ├── uvm_ch5学习笔记.md   # 第5章：UVM 验证平台的运行
│   ├── uvm_ch6学习笔记.md   # 第6章：UVM 中的 sequence
│   ├── uvm_ch7学习笔记.md   # 第7章：UVM 中的寄存器模型
│   ├── uvm_ch8学习笔记.md   # 第8章：UVM 中的 factory 机制
│   ├── uvm_ch9学习笔记.md   # 第9章：UVM 中代码的可重用性
│   └── uvm_八股.md
├── axi学习笔记/        # AMBA 总线协议学习笔记
│   ├── apb学习笔记.md
│   ├── ahb学习笔记.md
│   ├── axi学习笔记.md
│   ├── axi-lite学习笔记.md
│   ├── axi-stream学习笔记.md
│   └── axi_八股.md
├── 面试书_CrackingVLSI/ # 《Cracking Digital VLSI Verification Interview》中文问答（正文 9 章，共 540 题）
│   ├── README.md            # 全书目录与题号索引
│   ├── 00_前言与面试准备.md
│   ├── 01_数字逻辑设计.md
│   ├── 02_计算机体系结构.md
│   ├── 03_编程基础.md
│   ├── 04_硬件描述语言.md
│   ├── 05_验证基础.md
│   ├── 06_验证方法学.md
│   ├── 07_版本控制.md
│   ├── 08_逻辑推理与谜题.md
│   └── 09_非技术与行为面试.md
├── 面经/              # 面试经验（100 篇）
│   ├── 设计/          # 设计方向面经（10 篇）
│   └── 验证/          # 验证方向面经（90 篇）
├── 手撕/              # 面经手撕代码题目整理（待完成）
├── 场景/              # 场景设计题（待完成）
└── 笔试/              # 各公司笔试真题与考点积累（待完成）
```

## 配套代码

- [verilog-learning](https://github.com/qingxuanxx/verilog-learning)：Verilog RTL 练习代码（组合/时序逻辑、状态机、FIFO、仲裁器等，按周组织）
- [systemverilog-learning](https://github.com/qingxuanxx/systemverilog-learning)：SystemVerilog 练习代码（数据类型、过程语句、接口与 clocking、OOP 等，按章节组织）

## 参考资料

### 书籍
- 《SystemVerilog 验证 测试平台编写指南》（张春 译）
- 《UVM 实战》（张强）
- 《Cracking Digital VLSI Verification Interview》（Ramdas Mozhikunnath & Robin Garg）

### 官方协议文档（AMBA）
- ARM AMBA AXI and ACE Protocol Specification（IHI 0022，含 AXI-Lite）：https://developer.arm.com/documentation/ihi0022
- ARM AMBA AXI-Stream Protocol Specification（IHI 0051）：https://developer.arm.com/documentation/ihi0051
- ARM AMBA 3 APB Protocol（IHI 0024）：https://developer.arm.com/documentation/ihi0024
- ARM AMBA AHB Protocol Specification（IHI 0033）：https://developer.arm.com/documentation/ihi0033

> 最后更新：2026-12-12
