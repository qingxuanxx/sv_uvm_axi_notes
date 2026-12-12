# AMBA AXI4-Lite 学习笔记

## 1. AXI4-Lite 是什么

AXI4-Lite 适合 CPU 读写外设寄存器。每笔事务传输一个数据拍，保留了 AXI 的独立通道握手。

```text
保留 AXI 的五个独立通道和 VALID/READY 握手
去掉 burst、ID、乱序完成和 exclusive access
每次只传输一个 data beat
```

比如 CPU 只想改变一个 DMA 寄存器，或者轮询 UART 的状态，单拍访问就够了。要搬运整块缓存时，完整 [AXI4](axi学习笔记.md) 的 burst 能让多拍数据共用一条地址请求。

### 1.1 与 APB 的关键区别

| 对比项 | APB | AXI4-Lite |
|---|---|---|
| 通道 | 地址、数据共用一次两阶段传输 | 5 个独立通道 |
| 握手 | `PSEL/PENABLE/PREADY` | 每通道 `VALID/READY` |
| 访问过程 | 一次传输至少两个周期 | 地址、数据、响应分别握手，可重叠处理不同请求 |
| 读写并发 | 不支持 | 读、写通路可并发 |
| 写地址和写数据 | 同一传输中同时稳定 | 两个独立通道，可任意先后 |
| 响应 | `PSLVERR` | `BRESP/RRESP` |

---

## 2. 五个通道与信号

```mermaid
flowchart LR
    M["AXI4-Lite Master"] -->|"AW: 写地址"| S["AXI4-Lite Slave"]
    M -->|"W: 写数据"| S
    S -->|"B: 写响应"| M
    M -->|"AR: 读地址"| S
    S -->|"R: 读数据 + 读响应"| M
```

| 通道 | 方向 | 内容 |
|---|---|---|
| AW | Master -> Slave | 写地址和写保护属性 |
| W | Master -> Slave | 写数据和字节使能 |
| B | Slave -> Master | 写响应 |
| AR | Master -> Slave | 读地址和读保护属性 |
| R | Slave -> Master | 读数据和读响应 |

### 2.1 为什么读没有单独响应通道

读操作返回的数据和结果都从 Slave 送往 Master，`RDATA` 与 `RRESP` 可以在同一通道返回。写数据从 Master 发出，写操作的结果从 Slave 返回，方向相反，因此另有 B 通道。

### 2.2 全局信号

| 信号 | 作用 |
|---|---|
| `ACLK` | 所有输入在上升沿采样 |
| `ARESETn` | 低有效复位（平时为 1，拉 0 才复位） |

### 2.3 AW 写地址通道

| 信号 | 方向 | 作用 |
|---|---|---|
| `AWADDR` | M -> S | 写地址 |
| `AWPROT[2:0]` | M -> S | 特权、安全、指令/数据属性 |
| `AWVALID` | M -> S | 写地址有效 |
| `AWREADY` | S -> M | Slave 可以接收写地址 |

### 2.4 W 写数据通道

| 信号 | 方向 | 作用 |
|---|---|---|
| `WDATA` | M -> S | 写数据 |
| `WSTRB` | M -> S | 每字节写使能 |
| `WVALID` | M -> S | 写数据有效 |
| `WREADY` | S -> M | Slave 可以接收写数据 |

### 2.5 B 写响应通道

| 信号 | 方向 | 作用 |
|---|---|---|
| `BRESP[1:0]` | S -> M | 写响应状态 |
| `BVALID` | S -> M | 写响应有效 |
| `BREADY` | M -> S | Master 可以接收写响应 |

### 2.6 AR 读地址通道

| 信号 | 方向 | 作用 |
|---|---|---|
| `ARADDR` | M -> S | 读地址 |
| `ARPROT[2:0]` | M -> S | 访问属性 |
| `ARVALID` | M -> S | 读地址有效 |
| `ARREADY` | S -> M | Slave 可以接收读地址 |

### 2.7 R 读数据通道

| 信号 | 方向 | 作用 |
|---|---|---|
| `RDATA` | S -> M | 读数据 |
| `RRESP[1:0]` | S -> M | 读响应状态 |
| `RVALID` | S -> M | 读数据和响应有效 |
| `RREADY` | M -> S | Master 可以接收读返回 |

---

## 3. AXI4-Lite 去掉了什么

每笔事务只有一个数据拍，接口宽度为 32 位或 64 位。标准 Lite 接口省去了突发长度、ID 和末拍标志等信号，也不支持独占访问。

从完整 AXI4 接到 Lite 接口时，可以这样理解被省去的字段。

| 完整 AXI4 字段 | AXI4-Lite 等效含义 |
|---|---|
| `AxLEN` | 固定为 0，即 1 beat |
| `AxSIZE` | 整个数据总线宽度，32 位对应 2，64 位对应 3 |
| `AxBURST` | 无意义，因为只有 1 beat |
| `AxLOCK` | 固定 Normal access |
| `AxCACHE` | 固定 Non-modifiable、Non-bufferable |
| `WLAST/RLAST` | 每笔都是最后一拍，等效为 1 |
| ID 信号 | 标准 Lite 接口省去，读响应之间、写响应之间各自保序 |

**可以同时有几笔请求在途？**

假设连续接收了地址 `0x10` 和 `0x14` 的两个读请求，第一个还没返回时，第二个也已经在途。没有 ID 区分这两笔读，所以第一个 R 握手返回的必须是 `0x10` 的结果，第二个才能返回 `0x14`。同样，写响应也要按写请求顺序返回。读通路与写通路之间不能靠这一规则推断先后。

协议允许多笔在途。一个只有单个返回槽的外设也可以用 `ARREADY` 限制接收，在上次读结果被取走前不再接受新地址。

---

## 4. VALID/READY 握手

以写地址通道为例，外设接收地址的条件可以写成下面这样。

```systemverilog
// 在 ACLK 上升沿采样
aw_fire = AWVALID && AWREADY;
```

在 `ACLK` 上升沿，若 `VALID` 和 `READY` 同时为高，当前通道就传输一次。

### 4.1 Source 与 Destination

Source 是这个通道上提供有效信息的一方，负责 `VALID`。Destination 是接收方，负责 `READY`。判断谁负责保持数据时，先看是哪一个通道。

| 通道 | 发送方（驱动 VALID） | 接收方（驱动 READY） |
|---|---|---|
| AW | Master | Slave |
| W | Master | Slave |
| B | Slave | Master |
| AR | Master | Slave |
| R | Slave | Master |

### 4.2 三种合法时序

假设一次传输只需等到第 2 个沿，下表每格按 `VALID/READY` 排列。

| 情况 | 沿 1 | 沿 2 | 何时接收 |
|---|---|---|---|
| 发送方先给出信息 | 1/0 | 1/1 | 沿 2 |
| 接收方先准备好 | 0/1 | 1/1 | 沿 2 |
| 双方同时就绪 | 0/0 | 1/1 | 沿 2 |

若第 3 个沿两者仍然都为 1，就又传输一次。数据碰巧相同也要计为两次。

### 4.3 Source 何时拉高 VALID

Master 已经准备好写地址，就要独立给出 `AWVALID`，即使此时 `AWREADY=0`。要是 Master 等待 `AWREADY`，而 Slave 又想先看到 `AWVALID` 才准备缓冲区，双方就会一直等下去。

`AWVALID` 一旦置高，地址和保护属性就要随它一起保持到握手完成。

### 4.4 Destination 可以等待 VALID

Slave 可以预先拉高 `AWREADY`，也可以在看见 `AWVALID` 后再拉高。如果它每拍都能接收一个地址，`AWREADY` 就可以一直为高。缓冲区满时要及时撤销就绪，避免覆盖已经保存的地址。

### 4.5 反压（Backpressure）

接收方暂时处理不了当前传输，可以拉低 `READY`。这种情况称为反压。

假设写数据在沿 1 成功传输 D0，接下来 D1 要等两个周期。D1 第一次出现后，和它配套的写使能也得保持。

```text
上升沿        1      2      3      4
WVALID        1      1      1      1
WREADY        1      0      0      1
WDATA        D0     D1     D1     D1
WSTRB      1111   0011   0011   0011
已接收       D0      —      —     D1
```

### 4.6 接口组合路径限制

AXI 接口输入到输出之间不能存在组合路径。实际设计通常使用寄存器、FIFO 或 skid buffer 断开组合依赖。

例如下面这行代码把写数据通道的输入直接接到了地址通道的输出。

```systemverilog
// 错误示例，接口输入直接组合驱动了输出。
assign AWREADY = WVALID;
```

---

## 5. 写事务与写响应

一笔写要完成三次握手。AW 传地址，W 传数据和写使能。两者都已被接收后，Slave 才能给出这笔写的 `BVALID`，并且不能等待 Master 先拉高 `BREADY`。

### 5.1 三种合法到达顺序

```text
顺序 1：AW 先，W 后
顺序 2：W 先，AW 后
顺序 3：AW 与 W 同拍
```

如果 Slave 先接收了其中一项，就要记住它，等另一项到来时按顺序配对。

### 5.2 地址和数据分开握手时，为什么会丢写

```systemverilog
// 错误示例：这个条件要求 AW 与 W 恰好同一拍握手。
// 如果地址先被接收、数据几拍后才到，本次写事务就会丢失。
if (AWVALID && AWREADY && WVALID && WREADY)
    do_write();
```

问题出在接收端已经分别允许两路握手，却只处理恰好同沿完成的情况。另一种设计可以等到两路信息都有效，再通过寄存后的 READY 同时接收。只要尚未完成握手，发送方就要保持原来的内容。

### 5.3 分别保存地址和数据

```text
AW handshake -> 保存地址，置 aw_hold_valid
W  handshake -> 保存数据/STRB，置 w_hold_valid
两者都有效   -> 执行写操作，产生 B response
```

CPU 向地址 `0x20` 写入 `1`。假设 Slave 只有一组地址和数据缓冲，两个通道的接收逻辑各有一个有效标志。

| 沿 | AW 通道 | W 通道 | B 通道 | 外设动作 |
|---|---|---|---|---|
| 1 | 接收 `0x20` | 空闲 | 空闲 | 保存地址，暂停接收下一笔地址 |
| 2 | 无握手 | 空闲 | 空闲 | 保留地址 |
| 3 | 无握手 | 接收 `1` | 空闲 | 地址与数据齐全，执行一次写操作 |
| 4 | 无握手 | 无握手 | `BVALID=1, BREADY=0` | 保持响应 |
| 5 | 无握手 | 无握手 | `BVALID=1, BREADY=1` | 响应被接收 |

沿 4 没有完成响应握手。外设必须保留这一笔响应，并防止把已经执行过的写再次提交。若这个寄存器控制“发起一次 DMA”，重复写就会意外启动第二次。

写响应的 `BRESP` 使用下面的编码。读响应 `RRESP` 的编码含义相同。

| 值 | 名称 | AXI4-Lite 含义 |
|---|---|---|
| `2'b00` | OKAY | 正常完成 |
| `2'b01` | EXOKAY | AXI4-Lite 不支持这个响应 |
| `2'b10` | SLVERR | Slave 能译码，但访问失败 |
| `2'b11` | DECERR | 通常由 interconnect 表示地址无法译码 |

Slave 拉高 `BVALID` 后，必须保持 `BRESP` 稳定，直到 `BVALID && BREADY` 握手。

---

## 6. 读事务

读操作只有两次握手。外设先在 AR 通道接受地址，等读回值就绪，再在 R 通道给出 `RDATA`、`RRESP` 和 `RVALID`。和写响应一样，给出 `RVALID` 不能以 `RREADY` 为前提。

### 6.1 R 通道阻塞

若 `RVALID=1`、`RREADY=0`，外设要保持 `RVALID`、`RDATA` 和 `RRESP`。只有一个返回槽时，外设也要防止新地址带来的结果覆盖它。

例如 CPU 读取一个不断递增的硬件计数器。返回时若 `RREADY` 还没拉高，外设应保留这次读取得到的数值。哪怕内部计数器又加了三次，当前有效的 `RDATA` 也不能随之变化。

---

## 7. 写字节使能 WSTRB

32 位写数据分成四个字节。每个字节是否写入，由 `WSTRB` 中对应的一位决定。

```text
WSTRB[0] -> WDATA[7:0]
WSTRB[1] -> WDATA[15:8]
WSTRB[2] -> WDATA[23:16]
WSTRB[3] -> WDATA[31:24]
```

假设已经把握手时的写数据和写使能分别存到 `wdata_q` 和 `wstrb_q`。在寄存器更新的那个时钟沿，对每个选中的字节单独赋值。

```systemverilog
// WSTRB 每一位对应 WDATA 的一个 8-bit byte lane。
for (int i = 0; i < DATA_WIDTH/8; i++) begin
    // 未选中的字节不赋值，保持原值。
    if (wstrb_q[i])
        reg_data[i*8 +: 8] <= wdata_q[i*8 +: 8];
end
```

`[i*8 +: 8]` 从第 `i*8` 位开始向高位取 8 位。比如 `i=1` 时，选中的就是 `[15:8]`。

例如原值为 `0xAABB_CCDD`，写数据是 `0x1234_5678`，写使能为 `4'b0011`。只有低两个字节被选中，最后读回应是 `0xAABB_5678`。

IHI 0022H 的 B1.1 对存储器和普通外设作了区分。提供存储器访问的 Slave 必须完整支持 `WSTRB`。普通寄存器外设还可以选择忽略写使能、把每次写当作全宽写，或检测不支持的组合并返回错误。做部分写测试前，先查清寄存器采取了哪种规则。

### 7.1 `WSTRB='0`

全 0 写 strobe 的事务仍可在 AXI4-Lite 接口上传递。设计不能假设 interconnect 一定会抑制它。

对支持逐字节写入的普通存储单元，全零使能不会选中任何字节。若外设明确忽略 `WSTRB`，就不能据此假定没有副作用。只要已接收整笔写，仍要按规则给出 B 响应。

---

## 8. AxPROT 访问属性

写地址携带 `AWPROT`，读地址携带 `ARPROT`。两者的三位编码含义相同。

| 位 | `0` | `1` |
|---|---|---|
| `[0]` | Unprivileged | Privileged（特权，如内核） |
| `[1]` | Secure | Non-secure |
| `[2]` | Data | Instruction |

简单外设经常忽略 `AxPROT`，安全系统可能据此拒绝访问。

---

## 9. 复位规则

`ARESETn` 低有效，可以异步拉低，释放时与 `ACLK` 的上升沿同步。复位期间，Master 把 `AWVALID`、`WVALID`、`ARVALID` 置低，Slave 把 `BVALID`、`RVALID` 置低。协议不要求所有 READY 一起拉低。

检查寄存器接口时，可以在“地址已经接收、数据尚未到达”和“写响应正在等 BREADY”这两个位置分别插入复位。复位后再发一笔新请求，检查实现是否按复位约定清掉了旧的地址、数据和待返回响应。

---

依据 Arm [AMBA AXI and ACE Protocol Specification，IHI 0022H](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/IHI0022H_amba_axi_protocol_spec.pdf) 的 B1.1（AXI4-Lite 信号、数据宽度、写使能和事务顺序）及 A3（握手与通道依赖）。另见 [Arm 协议文档入口](https://developer.arm.com/documentation/ihi0022)。
