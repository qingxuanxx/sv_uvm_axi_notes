# AMBA AXI4-Stream 学习笔记

## 1. AXI4-Stream 是什么

AXI4-Stream 是单向、无地址的数据流协议。

```text
Transmitter  -- TDATA + sideband -->  Receiver
Transmitter  -- TVALID ----------->  Receiver
Transmitter  <- TREADY ------------  Receiver
```

常见的场景是 DMA 从内存取出报文，经 Stream 接口交给网络模块。内存侧以字节地址查找数据，流接口这一侧只需按顺序交付报文。视频像素、音频采样和流水线计算结果也可以这样传输。

| 本文主要术语 | 常见旧称 | 方向 |
|---|---|---|
| Transmitter | Master / Source | 驱动 `TVALID` 和 payload |
| Receiver | Slave / Sink | 驱动 `TREADY` |

### 1.1 它没有地址

接口信号描述每一拍的数据、有效字节和包边界。看波形时可以依次检查下面几项。

```text
现在有一个 beat，可否接收？
这个 beat 哪些字节有效？
它是不是 packet 的最后一拍？
它属于哪个 stream、要去哪个 destination？
```

### 1.2 用两套接口实现双向通信

例如 A 和 B 要互发数据，可以各用一套接口。两条通路分别握手，互相独立。

```text
A -> B : 一套 AXI4-Stream
B -> A : 另一套 AXI4-Stream
```

| 对比项 | AXI4 memory-mapped | AXI4-Stream |
|---|---|---|
| 地址 | 有 AW/AR 地址 | 无地址 |
| 通道 | AW、W、B、AR、R 五通道 | 一个主数据流通道 |
| 方向 | 一套接口同时支持读写 | 一套接口单向 |
| 响应 | BRESP/RRESP | 没有通用 response |
| Burst | 地址定义的 burst | 连续 beat，可用 TLAST 划 packet |
| ID | 事务 ID | TID 表示 stream 标识 |
| 路由 | 地址译码 | 可用 TDEST |
| 典型用途 | 访问内存和寄存器 | 搬运连续数据/packet |

在这里，`TID` 与 `TDEST` 一起标识数据流。一个流可以包含很多个包，接收方不需要为每个包返回一笔写响应。

---

## 2. 信号总览

### 2.1 时钟、复位、握手与数据

| 信号 | 方向 | 作用 |
|---|---|---|
| `ACLK` | Clock -> all | 上升沿采样 |
| `ARESETn` | Reset -> all | 低有效复位 |
| `TVALID` | Transmitter -> Receiver | 当前 payload 有效 |
| `TREADY` | Receiver -> Transmitter | 可以接收当前 payload |
| `TDATA` | Transmitter -> Receiver | 数据 |

### 2.2 常用 sideband

| 信号 | 作用 |
|---|---|
| `TKEEP` | 每字节是否必须保留/传输 |
| `TSTRB` | 已保留字节是 data byte 还是 position byte |
| `TLAST` | packet 边界，表示最后一个 transfer |
| `TID` | stream identifier |
| `TDEST` | 目的地/路由信息 |
| `TUSER` | 用户自定义信息 |

具体接口会选用其中一部分信号。比如固定宽度、始终能接收的接口可以省去物理 `TREADY`，按始终就绪处理。使用这种接口之前要确认接收方确实不需要反压。

---

## 3. VALID/READY 与阻塞稳定性

在 `ACLK` 上升沿采样时，用下面的条件判断这一拍有没有被接收。

```systemverilog
// 必须在 ACLK 上升沿采样；只有双方同时为 1 才消费当前 beat。
t_fire = TVALID && TREADY;
```

### 3.1 三种合法关系

波形里两个信号可以有三种先后关系。能不能传走这拍数据，仍然只看当前上升沿两者是不是同时为 1。

```text
TVALID 先，TREADY 后
TREADY 先，TVALID 后
TVALID 与 TREADY 同拍
```

### 3.2 发送端对 TVALID 和数据的保持要求

发送端有了有效数据就可以拉高 `TVALID`，不能等对方先置 `TREADY`。如果这个上升沿接收方还没准备好，`TVALID` 就要保持为 1，当前数据、字节限定、包尾和路由信息也都要保持到握手。

### 3.3 Receiver 的自由度

接收端有空位时，可以提前置 `TREADY`，也可以看到 `TVALID` 后再置位。若还没收到有效数据，缓冲区却被别的输入占满了，它也可以撤回 `TREADY`。

### 3.4 Backpressure

`TREADY=0` 表示下游暂时不能接收。遇到 `TVALID=1` 就会阻塞当前传输。

```text
TVALID=1, TREADY=0 -> 当前 beat 被阻塞，没有 transfer
TVALID=1, TREADY=1 -> 当前 beat 在上升沿被接收
```

### 3.5 连续满带宽传输

```text
Cycle       1      2      3      4
TVALID      1      1      1      1
TREADY      1      1      1      1
TDATA      D0     D1     D2     D3
```

每拍完成一个 transfer。`TVALID` 不需要在相邻 beat 之间拉低。

用 32 位接口发送一个 10 字节的包。下表假设从低字节位置开始连续放数据，每一行是一次上升沿采样。

| 沿 | TVALID | TREADY | 内容 | TKEEP | TLAST | 已接收字节数 |
|---|---|---|---|---|---|---:|
| 1 | 1 | 1 | A B C D | 1111 | 0 | 4 |
| 2 | 1 | 1 | E F G H | 1111 | 0 | 8 |
| 3 | 1 | 0 | I J — — | 0011 | 1 | 8 |
| 4 | 1 | 0 | I J — — | 0011 | 1 | 8 |
| 5 | 1 | 1 | I J — — | 0011 | 1 | 10 |

第 3、4 个沿看到的都是同一拍。发送端要把 `I J`、`0011` 和包尾标记一起保持到第 5 个沿。有三次成功握手，最后只收到一个包。

---

## 4. Byte、Beat 与 TKEEP/TSTRB

### 4.1 Byte lane

`TDATA` 每 8 位构成一个字节通道，编号从最低字节开始。

```text
byte 0 -> TDATA[7:0]
byte 1 -> TDATA[15:8]
byte 2 -> TDATA[23:16]
byte 3 -> TDATA[31:24]
```

### 4.2 Transfer / Beat

每完成一次握手，就传了一拍。3.5 节的 32 位接口一拍有四个字节位置，末拍只有两个位置带数据。

### 4.3 Packet

一组相关 transfer 可以组成一个 packet，最后一拍用 `TLAST=1` 标记。

```text
beat0 TLAST=0
beat1 TLAST=0
beat2 TLAST=1  -> packet end
```

### 4.4 Stream

相同 `TID` 和 `TDEST` 的 transfer 属于同一个 stream。不同 stream 可以共享一条物理 AXI4-Stream link。

接着把视线放回一拍里的每个字节。规范区分数据字节、位置字节和空字节，区别在于哪些内容和位置要保留。

### 4.5 Data byte

包含有效数据，必须保留内容和相对顺序。

### 4.6 Position byte

不包含有效数据值，但它的位置有意义，必须保留这个位置。常用于部分更新或保持字节位置关系。

### 4.7 Null byte

既不包含有效数据，位置也无须保留。interconnect 可以插入或移除 null byte，只要不破坏其他字节语义。

例如要传“A、保留一个位置、C”，中间的位置能否删掉，会直接决定 C 最后排在第几个字节。检查时先看 `TKEEP` 是否保留当前位置，再看 `TSTRB` 是否携带有效数据。

对于字节位置 x，信号对应关系如下。

```text
TKEEP[x] <-> TDATA[8*x +: 8]
TSTRB[x] <-> TDATA[8*x +: 8]
```

| `TKEEP` | `TSTRB` | byte 类型 |
|---:|---:|---|
| 0 | 0 | Null byte，可移除 |
| 0 | 1 | 保留组合，不应产生 |
| 1 | 0 | Position byte，位置保留，数据值无效 |
| 1 | 1 | Data byte，有效数据 |

### 4.8 省略字节限定信号

若省略 `TKEEP`，默认所有字节位置都保留。若省略 `TSTRB`，它默认与 `TKEEP` 相同，此时保留的位置都当作数据字节。很多只在包尾出现空字节的接口采用后一种方式。

### 4.9 `TKEEP='0`

一拍的 `TKEEP` 可以全部为 0。若 `TLAST=0`，这拍全是可删除的空字节，互连可以不传。若 `TLAST=1`，它还承担着结束当前包的作用，包尾仍然要传到接收方。

### 4.10 数据内容和字节位置

看一个比包尾更容易混淆的例子。下表按 `lane 0` 到 `lane 3` 顺序列出各个位置，信号向量则按高位到低位书写。

| lane | TKEEP | TSTRB | 含义 |
|---|---:|---:|---|
| 0 | 1 | 1 | 数据 A |
| 1 | 1 | 0 | 保留位置，内容无效 |
| 2 | 0 | 0 | 可移除的空字节 |
| 3 | 1 | 1 | 数据 C |

这拍的 `TKEEP=4'b1011`、`TSTRB=4'b1001`。去掉 null byte 后仍然有三个位置，C 位于第三个位置。若错误地把 `TSTRB=0` 的字节都删掉，C 就会提前到第二个位置。

---

## 5. TLAST 与 packet 边界

`TLAST` 和数据一起被接收。第 3.5 节中，包尾连续出现了三个周期，只有 `TVALID && TREADY && TLAST` 同时成立的沿才结束当前包。统计包数时直接数 `TLAST` 为高的周期，会把一个包算成三个。

### 5.1 `TLAST` 的价值

例如一个位宽转换器收到了两个连续的短包。第一个包还没装满输出端的一拍就已经结束。即使旁边还有空位，也要保留它的包尾，下一包从新的传输开始。共享链路还可以在这里切换要服务的数据流。

### 5.2 packet 内的 ID/DEST

同一个包内各拍的 `TID` 和 `TDEST` 要一致。若某拍的组合变了，说明此刻传的是另一个流的数据。之前那个包可能还没结束，后面仍能继续传。

### 5.3 零数据的 TLAST transfer

假设上游已经送完最后一批数据，后来才得知包到这里结束。可以再送一拍 `TKEEP=0`、`TLAST=1`，只补充包尾。若接收方前面还没收到这个包的任何数据，这种传输也可以表示空包。

如果同一流的前一拍还在转换器里等待输出，并且尚未带包尾，允许把这个结束标记并到前一拍。检查转换前后的结果时，比较字节序列和包边界就能识别这种情况。

---

## 6. TID 与 TDEST

### 6.1 `TID`

两路视频共享一条链路时，可以用 `TID` 区分来源。

```text
TID=0 -> video channel 0
TID=1 -> video channel 1
```

### 6.2 `TDEST`

提供粗粒度路由信息，例如选择输出端口或目标处理单元。

### 6.3 stream 的唯一性

在同一个接口上把两个值合起来，就能确定当前是哪一条流。

```text
stream_key = {TID, TDEST}
```

### 6.4 Interleaving

若接口支持交织，两条流可以轮流使用物理链路。下面四行分别表示四次成功握手。

```text
(ID=0, DEST=2, packet A beat0)
(ID=1, DEST=3, packet B beat0)
(ID=0, DEST=2, packet A beat1, TLAST)
(ID=1, DEST=3, packet B beat1, TLAST)
```

例如第 3 次握手结束 A，接下来仍要把 B 的末拍接到之前的 B0 后面。monitor 可以按 `{TID,TDEST}` 分别维护当前包。在约定只支持连续包的接口上，还要遵守接口对交织的限制。

### 6.5 Ordering

IHI 0051B 第 4.2 节要求保持传输顺序。交织描述的是发送时怎样安排两条流。比如上游已经按 `A0、B0、A1、B1` 发给一个等宽直通模块，这个模块就不能把同一条输出链路上的四拍重新排成 `A0、A1、B0、B1`。只按流分别比对数据，发现不了这种错误，还要核对链路上的先后次序。

---

## 7. TUSER

`TUSER` 的业务含义由两端约定。比如一条视频链路可以另行规定某一位标记帧起点，`TLAST` 表示行尾。此时每看到一次 `TLAST` 就统计一帧，得到的其实是行数。

若附加信息与字节关联，位宽转换时它应跟着对应字节移动。若信息与包的起止有关，双方还要约定合并或拆分时把标志放在哪一拍。

---

## 8. Reset

`ARESETn` 低有效，可以异步置低，释放时与 `ACLK` 上升沿同步。

Transmitter 在复位期间必须将 `TVALID` 拉低。复位释放后，最早在检测到 `ARESETn=1` 的时钟上升沿之后开始断言 `TVALID`。

其他 payload 在 `TVALID=0` 时可以是任意值，但工程上常清零以便波形调试。

Receiver 的 `TREADY` 复位值取决于实现容量。无论取何值，都不能让复位期间的无效 payload 被当成有效 transfer。

---

## 9. Width Conversion

### 9.1 Downsizing

一拍 64 位数据拆成两拍 32 位数据时，较早的字节先输出，字节限定和对应的用户位也要一起拆分。如果输入带 `TLAST`，只有最后一次输出传输带这个标志。

假设输入的八个字节全都有效，输出的两拍就这样标记包尾。

```text
input : 8 bytes, TLAST=1
output0: lower 4 bytes, TLAST=0
output1: upper 4 bytes, TLAST=1
```

若高 4 字节全是可删除的空字节，转换器可以只输出低 4 字节，并把 `TLAST` 放在唯一的输出拍上。

### 9.2 Upsizing

反过来，两拍 32 位数据可以合成一拍 64 位数据。两拍的 `TID`、`TDEST` 要相同，前一拍不能已经带有 `TLAST`。合并时保持字节次序，和字节绑定的 `TUSER` 信息也要放到相应位置。

### 9.3 Packing

假设一拍里依次放着 A、位置字节、空字节、C。打包时移除空字节，留下的是 A、位置字节、C。这样 `C` 仍在第三个需要保留的位置上。

---

## 10. 一个 AXI4-Stream interface

```systemverilog
interface axi_stream_if #(
    // TKEEP/TSTRB 的宽度是 byte lane 数，因此 DATA_WIDTH 应为 8 的整数倍。
    parameter int DATA_WIDTH = 32,
    parameter int ID_WIDTH   = 4,
    parameter int DEST_WIDTH = 4,
    parameter int USER_WIDTH = 4
) (
    input logic ACLK,
    input logic ARESETn
);
    // Transmitter 驱动的数据与 sideband payload。
    logic [DATA_WIDTH-1:0]   TDATA;
    logic [DATA_WIDTH/8-1:0] TKEEP;
    logic [DATA_WIDTH/8-1:0] TSTRB;
    logic                    TLAST;
    logic [ID_WIDTH-1:0]     TID;
    logic [DEST_WIDTH-1:0]   TDEST;
    logic [USER_WIDTH-1:0]   TUSER;
    // TVALID 由 Transmitter 驱动，TREADY 由 Receiver 驱动。
    logic                    TVALID;
    logic                    TREADY;
endinterface
```

用这个接口写 monitor 时，可以把第 3.5 节的五行波形当成一组输入。预期结果为三次握手、十个数据字节、一个包尾。再把最后一拍改成“全空字节但带 TLAST”，预期变成八个数据字节和一个包尾。

---

依据 Arm [AMBA AXI-Stream Protocol Specification，IHI 0051B](https://documentation-service.arm.com/static/64819f1516f0f201aa6b963c) 的第 2 章接口信号、第 3 章默认信号及第 4 章传输与互连规则。另见 [Arm 协议文档入口](https://developer.arm.com/documentation/ihi0051)。这里讨论 AXI4-Stream，Issue B 新增的 AXI5-Stream 唤醒等扩展另有适用范围。
