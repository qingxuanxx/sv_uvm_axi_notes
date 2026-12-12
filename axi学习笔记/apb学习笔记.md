# AMBA APB 学习笔记

## 1. APB 是什么

APB 常用于访问 UART、GPIO、定时器等外设的控制与状态寄存器。

```text
CPU → AXI 互连 → AXI-to-APB 桥 ──┬─ PSEL0 → UART
                               ├─ PSEL1 → GPIO
                               └─ PSEL2 → Timer
```

一次只选中一个外设。桥接器作为请求方 Master（Requester），给出地址、方向和写数据。多个外设可以共用这些信号，各自通过片选线判断自己是否是这次访问的响应方 Slave（Completer）。

```text
APB2: 基础（PSEL/PENABLE，无 PREADY）
APB3: + PREADY（等待状态）、PSLVERR（错误响应）
APB4: + PSTRB（字节使能）+ PPROT（保护属性）
APB5: 增加可选唤醒、用户信号等扩展
```

### 1.1 与 AXI-Lite 的区别

| 对比项 | AXI-Lite | APB |
|---|---|---|
| 通道 | 5 个独立通道 | 一条访问路径，地址和数据随同一笔操作传递 |
| 握手 | 每通道 `VALID/READY` | `PSEL/PENABLE/PREADY` |
| 访问过程 | 每个通道单独握手，写入还有返回响应 | 一笔访问至少经历两个周期 |
| 读写并发 | 可并发 | **不能并发** |
| 写地址和写数据 | AW 和 W 分别握手，先后均可 | 地址与写数据在同一笔访问中保持稳定 |
| 字节使能 | `WSTRB` | `PSTRB` |
| 错误响应 | `BRESP`、`RRESP` | `PSLVERR` |
| 响应粒度 | 整笔写有一个 B 响应，每拍读都有 RRESP | 每笔 1 个 |

### 1.2 为什么最少两个周期

把桥接器发起的一次写展开来看。

```text
SETUP  : 选中外设，给出地址、方向、写数据和属性（PSEL=1, PENABLE=0）
ACCESS : 拉高 PENABLE，等待外设完成（PSEL=1, PENABLE=1）
```

即使外设把 `PREADY` 接到常量 1，SETUP 也要单独占一个周期。紧接着的 ACCESS 才有机会完成。APB 没有并行的地址和数据通道，下一笔访问的 SETUP 要等上一笔的 ACCESS 完成后才能开始。

---

## 2. 信号总览

### 2.1 基础信号

| 信号 | 方向 | 作用 |
|---|---|---|
| `PCLK` | Clock -> all | APB 时钟，上升沿采样 |
| `PRESETn` | System -> all | 低有效复位 |
| `PADDR` | Master -> Slave | **字节地址**，规范允许最高 32 位 |
| `PSELx` | Master -> Slave | 选中本次传输的外设，通常每个外设有各自的片选线 |
| `PENABLE` | Master -> Slave | 表示进入 ACCESS 阶段 |
| `PWRITE` | Master -> Slave | `1` 写，`0` 读 |
| `PWDATA` | Master -> Slave | 写数据，宽度为 8、16 或 32 位 |
| `PRDATA` | Slave -> Master | 读数据，与 `PWDATA` 等宽 |

### 2.2 APB3 常用扩展

| 信号 | 方向 | 作用 |
|---|---|---|
| `PREADY` | Slave -> Master | `0` 延长 ACCESS（反压），`1` 允许传输完成 |
| `PSLVERR` | Slave -> Master | 最后一个 ACCESS 周期报告错误 |

### 2.3 APB4 常用扩展

| 信号 | 方向 | 作用 |
|---|---|---|
| `PSTRB` | Master -> Slave | 每个数据字节一位写使能 |
| `PPROT[2:0]` | Master -> Slave | 特权、安全、数据/指令属性 |

使用不带 `PREADY` 的旧外设时，常在桥接侧按始终就绪处理。例子中的 `PSTRB` 和 `PPROT` 使用 APB4 接口定义。

---

## 3. 三个工作状态

一次传输总会经过 SETUP 和 ACCESS。传输之间如果没有空闲周期，完成 ACCESS 后就直接回到 SETUP。

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> SETUP : 新传输
    SETUP --> ACCESS : 下一拍
    ACCESS --> SETUP : PREADY=1 且还有传输
    ACCESS --> IDLE : PREADY=1 且无后续
    ACCESS --> ACCESS : PREADY=0（等待）
```

| 状态 | `PSEL` | `PENABLE` | 含义 |
|---|---|---:|---|
| IDLE | 0 | 0 | 没有传输 |
| SETUP | 1 | 0 | 给出本次传输信息 |
| ACCESS | 1 | 1 | Slave 执行并给出完成状态 |

### 3.1 传输完成条件

**完成条件是 `PSEL && PENABLE && PREADY`**。只有在时钟上升沿同时采到三个信号为 1，当前传输才完成。

`PENABLE=0` 时，`PREADY` 可以取任意值。有些零等待外设甚至把 `PREADY` 常接 1，只看它就会把 SETUP 也算作一次完成。

### 3.2 为什么还要看本外设的片选

`PENABLE` 是共享的访问信号。举例来说，正在访问 Timer 时，UART 也能看见 `PENABLE=1`，但它自己的 `PSEL0` 是 0。

所以每个外设都要用自己的 `PSELx` 和共享的 `PENABLE` 一起判断当前是否轮到自己。

---

## 4. 基本读写传输

### 4.1 零等待写

假设寄存器位于 `0x10`，要写入 `0x1234`。下表每行是一个周期，完成条件在这一周期末的 `PCLK` 上升沿判断。横线表示这次访问无需采样该值。

| 周期 | 阶段 | PSEL | PENABLE | PWRITE | PADDR | PWDATA | PREADY | 结果 |
|---|---|---:|---:|---:|---|---|---|---|
| 1 | SETUP | 1 | 0 | 1 | 0x10 | 0x1234 | — | 选中外设 |
| 2 | ACCESS | 1 | 1 | 1 | 0x10 | 0x1234 | 1 | 写完成 |

第二个周期结束以后，`PENABLE` 必须回到 0。如果没有下一笔访问，片选也一并撤销。

### 4.2 带等待状态的写

仍然写同一个寄存器，这次外设要多等两拍。表中省略始终保持的 `PWRITE=1`、写使能和保护属性。

| 周期 | 阶段 | PSEL | PENABLE | PADDR | PWDATA | PREADY | 结果 |
|---|---|---:|---:|---|---|---|---|
| 1 | SETUP | 1 | 0 | 0x10 | 0x1234 | — | 准备 |
| 2 | ACCESS | 1 | 1 | 0x10 | 0x1234 | 0 | 等待 |
| 3 | ACCESS | 1 | 1 | 0x10 | 0x1234 | 0 | 等待 |
| 4 | ACCESS | 1 | 1 | 0x10 | 0x1234 | 1 | 写完成 |

这里延长的是 ACCESS，SETUP 仍只占一拍。等待期间保持片选、地址、方向、写数据、字节使能和相关请求属性。若目标是一个“写一次就入队一次”的 FIFO 数据口，第四拍才计入一次写，不能三个 ACCESS 周期都入队。

### 4.3 零等待读

读同一个寄存器时，SETUP 周期给出地址 `0x10`，置 `PSEL=1`、`PENABLE=0`、`PWRITE=0`。下一周期拉高 `PENABLE`，若 `PREADY=1`，在这个周期末的上升沿采样 `PRDATA` 和 `PSLVERR`。

### 4.4 带等待读

`PREADY=0` 可以延长 ACCESS 任意多个周期。等待期间 Master 保持地址、方向、选择和属性稳定。

Master 只在最终完成沿采样 `PRDATA`，所以等待期间的数据不应被提前使用。

例如前两拍读数据先后为 `0x12`、`0x13`，但 `PREADY` 一直为 0。直到下一拍 `PREADY=1` 且 `PRDATA=0x14`，这次读回的才是 `0x14`。

### 4.5 读传输时的 `PSTRB`

`PSTRB` 只用于写操作。实现这个信号的接口在读传输中要把它的所有位都置 0。

---

## 5. 连续传输

### 5.1 连续访问同一个 Slave

下一笔仍然访问同一外设时，`PSEL` 可以一直保持为 1。两笔之间仍然需要一个 `PENABLE=0` 的 SETUP 周期。

```text
ACCESS(old) -> SETUP(new) -> ACCESS(new)
PSEL       1       1             1
PENABLE    1       0             1
```

判断两笔访问的分界，要看 `PENABLE` 是否回到了 0。只监测 `PSEL` 的上升沿，会把连续访问同一外设的多笔传输漏掉。

### 5.2 切换到另一个 Slave

每个外设都有自己的片选。从一个外设切换到另一个时，下一笔的 SETUP 周期要撤销旧片选，置起新片选。

```text
old_PSEL = 0
new_PSEL = 1
PENABLE  = 0
```

### 5.3 三次连续访问要用几个周期

把三笔没有等待的访问排在一起，就能数出一共需要几个时钟。

```text
SETUP0 ACCESS0 SETUP1 ACCESS1 SETUP2 ACCESS2
```

三个零等待的访问一共用了六个周期。若其中一笔额外等待两拍，总共就是八个周期。

---

## 6. 写字节使能 PSTRB

在 32 位数据总线上，`PSTRB` 有 4 位，每一位限定一个字节。

```text
PSTRB[0] -> PWDATA[7:0]
PSTRB[1] -> PWDATA[15:8]
PSTRB[2] -> PWDATA[23:16]
PSTRB[3] -> PWDATA[31:24]
```

例如只改寄存器的高两个字节，就把高两位写使能置 1。

| `PSTRB` | 含义 |
|---|---|
| `4'b0001` | 只写最低字节 |
| `4'b0011` | 写低 16 位 |
| `4'b1100` | 写高 16 位 |
| `4'b1111` | 写完整 32 位 |
| `4'b0000` | 没有字节被更新 |

例如原寄存器为 `0x1234_5678`，写入 `0xAABB_CCDD`，`PSTRB=4'b1100`。这次只改高 16 位，写后得到 `0xAABB_5678`。

如果写后读到的是 `0xAABB_CCDD`，说明低两个字节也被覆盖了。可以先看波形里 `PSTRB` 是否一直保持 `1100`，再看寄存器写入逻辑有没有逐字节判断使能。

---

## 7. 错误响应 PSLVERR

`PSLVERR` 只在 `PSEL && PENABLE && PREADY` 同时成立的最后一个 ACCESS 周期有协议意义。

例如向只读寄存器写入，外设可以返回错误。某个地址未实现，或写使能组合不受支持时如何处理，要看这个外设自己的规定。

### 7.1 报错以后，外设的状态可能已经变化

Arm 规范允许一笔报错的访问已经改变外设状态。比如发起一次 FIFO 写，接口报告错误时，接收逻辑可能已经把这一项存进去了。判断能否重试，要看外设对该错误的具体约定。

| 场景 | 报错时可能已经发生 |
|---|---|
| 写 FIFO | 数据可能已 push 进 FIFO |
| 读 status（read-to-clear） | 中断标志可能已被清除 |
| 写 command 寄存器 | 外设可能已被启动 |

### 7.2 桥接后的响应

在 AXI 到 APB 的桥接器里，读写错误会分别送回 AXI 的两个响应通道。

```text
APB read  PSLVERR -> AXI RRESP
APB write PSLVERR -> AXI BRESP
```

常见的 AXI-to-APB 桥把外设返回的错误映射成 AXI 的 SLVERR。若地址在 AXI 侧就无法译码，则可能在发起 APB 访问之前得到 DECERR。只看 `PSLVERR` 这一位，无法区分不同错误的原因。

---

## 8. 保护属性 PPROT

`PPROT` 的三个比特与 AXI 的 `AxPROT` 含义相对应。

| 位 | `0` | `1` |
|---|---|---|
| `PPROT[0]` | Normal | Privileged |
| `PPROT[1]` | Secure | Non-secure |
| `PPROT[2]` | Data | Instruction |

`PPROT[2]` 用来提示这次访问是否用于取指。

一个外设可以根据 `PPROT` 实现权限检查，例如只有 privileged access 才能写看门狗控制寄存器。

---

## 9. 地址与寄存器映射

### 9.1 `PADDR` 是字节地址

一个 32 位寄存器占 4 个字节。假设寄存器从地址 0 开始连续排布，各自的起始地址如下。

| 地址 | 寄存器 |
|---|---|
| `0x00` | CTRL |
| `0x04` | STATUS |
| `0x08` | DATA |
| `0x0C` | IRQ_EN |

例如访问 `0x04` 就会选中第二个寄存器。若想只修改 CTRL 的高字节，可以使用 CTRL 的对齐地址和相应的 `PSTRB`。

### 9.2 非对齐地址

规范允许 `PADDR` 出现相对数据宽度非对齐的值，但结果是 UNPREDICTABLE。Slave 可能使用原地址、对齐后的地址或报错。

工程上通常约束 32 位访问满足 `addr[1:0]==0`，除非测试目标就是验证非法或非对齐访问。

---

## 10. 一个简单的 APB interface

```systemverilog
interface apb_if #(
    parameter int ADDR_WIDTH = 32,   // 地址宽度，字节寻址
    parameter int DATA_WIDTH = 32    // 数据宽度，8/16/32 可选
) (
    input logic PCLK,     // APB 时钟，所有信号上升沿采样
    input logic PRESETn   // 低有效复位
);
    logic [ADDR_WIDTH-1:0]      PADDR;    // 字节地址
    logic                       PSEL;     // 本外设被选中（地址译码结果）
    logic                       PENABLE;  // ACCESS 阶段标志
    logic                       PWRITE;   // 1=写 0=读
    logic [DATA_WIDTH-1:0]      PWDATA;   // 写数据
    logic [DATA_WIDTH/8-1:0]    PSTRB;    // 字节写使能（APB4+）
    logic [2:0]                 PPROT;    // 保护属性（APB4+）
    logic                       PREADY;   // 外设就绪（0 则反压延长 ACCESS）
    logic [DATA_WIDTH-1:0]      PRDATA;   // 读数据，完成沿采样
    logic                       PSLVERR;  // 错误响应，完成沿有效
endinterface
```

在这个接口上写 monitor 时，可以在 `PCLK` 上升沿检查 `PSEL && PENABLE && PREADY`，条件成立再记录一次访问。写操作记录 `PWDATA` 和 `PSTRB`，读操作记录 `PRDATA`，两者都要记录同一次完成时的 `PSLVERR`。

---

依据 Arm [AMBA APB Protocol Specification，IHI 0024D](https://documentation-service.arm.com/static/60d5b505677cf7536a55c245) 的第 2 章信号说明和第 3 章传输时序，错误响应见 3.4 节。另见 [Arm 协议文档入口](https://developer.arm.com/documentation/ihi0024)。例子主要用 APB3、APB4 的常见信号。
