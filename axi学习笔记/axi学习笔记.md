# AMBA AXI4 学习笔记

## 1. AXI4 解决什么问题

### 1.1 一次地址请求可以传多少数据

假设总线宽 32 位，起始地址 `0x1000` 已对齐，DMA 要连续写满 1 KiB。每拍 4 字节，需要 256 个数据拍。

| 接口和发送方式 | AW 握手 | W 握手 | B 握手 |
|---|---:|---:|---:|
| AXI4-Lite 单拍写 | 256 | 256 | 256 |
| AXI4 一笔 256 拍的 INCR 写 | 1 | 256 | 1 |

第二行中，发起方 Master（Manager）只需在地址通道上给出一次起点、每拍大小、拍数和地址变化方式。响应方 Slave（Subordinate）就能推算出后续各拍的地址。这种传输叫 burst（突发传输）。

表里数的是握手次数。AXI 的多个通道可以在同一周期工作，前一笔还没收到响应，后一笔也可能已发出，所以不能把三列相加当作实际时钟周期数。

### 1.2 AXI 定义的是接口协议

AXI 定义的是两个接口之间的信号和时序，不规定 interconnect 内部必须使用总线、crossbar 还是 NoC。

```text
Master interface <--- AXI point-to-point ---> Slave interface
```

例如 CPU 和 DMA 同时访问一片 SRAM，互连先根据地址确定目标，再决定谁先使用目标端口。返回数据时还得找到原来的请求方。CPU、DMA 和 SRAM 各自只需要遵守所在接口上的握手规则。

---

## 2. Transfer 与 Transaction

### 2.1 Transfer / Beat

在 `ACLK` 上升沿，某个通道的 `VALID` 和 `READY` 同时为 1，这个通道就完成一次传输（transfer）。读数据通道上完成一次传输，就收到了一个数据拍（beat）。

例如，读数据通道的接收条件可以写成下面这样。

```systemverilog
// 只有在这个 ACLK 上升沿同时采到 RVALID 和 RREADY，
// Master 才真正消费一个 read data beat。
r_fire = RVALID && RREADY;
```

如果 `RVALID` 保持了三个周期，但只有最后一个周期的 `RREADY` 为 1，就只收了一拍。

### 2.2 Transaction

一笔完整的事务（transaction）会用到几个通道。假设数据有 `N = AxLEN + 1` 拍，把各通道上的握手次数放在一起看。

| 事务 | 地址握手 | 数据握手 | 响应在哪里 |
|---|---|---|---|
| 写 | 1 次 AW | N 次 W | 整笔写有 1 次 B 握手 |
| 读 | 1 次 AR | N 次 R | 每次 R 握手都带读响应 |

所以开头那笔 1 KiB 写入即使有 256 个数据拍，也只算一笔在途写事务。

---

## 3. 五通道与信号

```mermaid
flowchart LR
    M["AXI4 Master"] -->|"AW: 写地址 + burst 属性 + AWID"| S["AXI4 Slave"]
    M -->|"W: 多拍写数据 + WLAST"| S
    S -->|"B: 写响应 + BID"| M
    M -->|"AR: 读地址 + burst 属性 + ARID"| S
    S -->|"R: 多拍读数据 + RID + RLAST"| M
```

五个通道都有各自的 `VALID` 和 `READY`。图中的箭头表示有效信息的发送方向，`READY` 由箭头另一头的接收方给出。比如在 R 通道，是 Slave 给出 `RVALID`，Master 给出 `RREADY`。

发送方有数据就可以置 `VALID`，不能把接收方先置 `READY` 作为前提。接收方可以先表示就绪，也可以等看到 `VALID` 再准备。若本拍 `VALID=1`、`READY=0`，发送方就要把 `VALID` 和这一拍的有效信息保持到握手。接口输入和输出之间不能有组合路径。

### 3.1 AW/AR 地址通道共有字段

下面用 `Ax` 同时指代 `AW` 和 `AR`。例如 `AxLEN` 在写地址通道叫 `AWLEN`，在读地址通道叫 `ARLEN`。

| 信号 | 作用 |
|---|---|
| `AxID` | 事务 ID |
| `AxADDR` | burst 第一个 transfer 的字节地址 |
| `AxLEN` | burst beat 数减 1 |
| `AxSIZE` | 每个 beat 的最大字节数，`bytes = 2^AxSIZE` |
| `AxBURST` | FIXED、INCR 或 WRAP |
| `AxLOCK` | exclusive access 属性 |
| `AxCACHE` | memory/cache 属性 |
| `AxPROT` | 特权、安全、指令/数据属性 |
| `AxQOS` | QoS 标识 |
| `AxREGION` | 同一物理接口中的逻辑区域 |
| `AxUSER` | 用户自定义 sideband |
| `AxVALID/AxREADY` | 地址通道握手 |

### 3.2 W 通道

| 信号 | 作用 |
|---|---|
| `WDATA` | 写数据 |
| `WSTRB` | 每字节写使能 |
| `WLAST` | 当前 beat 是 burst 最后一拍 |
| `WUSER` | 用户 sideband |
| `WVALID/WREADY` | 写数据握手 |

AXI4 的写数据上没有 `WID`，因此两笔写的数据按写地址事务的顺序配对。第 7 节会看到，数据仍然可以比自己的地址先到。

### 3.3 B 通道

| 信号 | 作用 |
|---|---|
| `BID` | 对应写事务 ID |
| `BRESP` | 写响应 |
| `BUSER` | 用户 sideband |
| `BVALID/BREADY` | 写响应握手 |

### 3.4 R 通道

| 信号 | 作用 |
|---|---|
| `RID` | 对应读事务 ID |
| `RDATA` | 读数据 |
| `RRESP` | 每个 read beat 的响应 |
| `RLAST` | 当前 beat 是该读 burst 最后一拍 |
| `RUSER` | 用户 sideband |
| `RVALID/RREADY` | 读数据握手 |

---

## 4. Burst 三要素

拿开头那笔 1 KiB 写入，地址通道上的 `AWLEN=255`、`AWSIZE=2`、`AWBURST=INCR` 分别说明总共 256 拍、每拍最多 4 字节、后续地址递增。读地址里也有相应的三个字段。

### 4.1 `AxLEN`

```systemverilog
// AxLEN 使用"拍数减 1"编码，所以 8'h00 代表 1 beat，8'hFF 代表 256 beats。
beats = int'(AxLEN) + 1;  // beats 要能保存 256
```

字段值 0 表示一拍，实际拍数要在编码值上加一。

| `AxLEN` | beat 数 |
|---:|---:|
| 0 | 1 |
| 3 | 4 |
| 15 | 16 |
| 255 | 256 |

AXI4 的 `AxLEN` 是 8 位，AXI3 是 4 位。若把 `8'hff + 1` 的结果放回一个 8 位计数器，就会回到 0。验证时可以用 `int unsigned` 或至少 9 位的变量记录实际拍数。

长度上限还和突发类型有关。普通 INCR 最多 256 拍，FIXED 最多 16 拍，WRAP 允许 2、4、8 或 16 拍。独占访问还有额外限制，见第 12 节。

### 4.2 `AxSIZE`

```systemverilog
// 左移等价于 2^AxSIZE：SIZE=0/1/2/3 分别表示 1/2/4/8 bytes。
bytes_per_beat = 1 << AxSIZE;
```

| `AxSIZE` | 每 beat 最大字节数 |
|---|---:|
| `3'b000` | 1 |
| `3'b001` | 2 |
| `3'b010` | 4 |
| `3'b011` | 8 |
| `3'b100` | 16 |
| `3'b101` | 32 |
| `3'b110` | 64 |
| `3'b111` | 128 |

`2^AxSIZE` 表示每拍最多能传的字节数，不能超过数据总线一拍能承载的字节数。

例如，64 位总线一次能放 8 个字节，所以最大合法值为 `AxSIZE=3`。若只访问一个 32 位字，填 2 即可。

### 4.3 `AxBURST`

| 编码 | 类型 | 地址行为 | 常见用途 |
|---|---|---|---|
| `2'b00` | FIXED | 每拍地址相同 | 连续访问 FIFO 数据口 |
| `2'b01` | INCR | 从对齐基址按拍递增 | 连续内存读写 |
| `2'b10` | WRAP | 到达边界后回绕 | 填充缓存行 |
| `2'b11` | Reserved | 不允许 | - |

把起始地址都设为 `0x1008`，连续传四拍，每拍 4 字节，三种方式就有了三条不同的地址序列。

```text
FIXED:  0x1008 → 0x1008 → 0x1008 → 0x1008   （地址不变）
INCR:   0x1008 → 0x100C → 0x1010 → 0x1014   （每拍 +4）
WRAP:   0x1008 → 0x100C → 0x1000 → 0x1004   （到 16 字节边界回绕）
```

4 拍乘以 4 字节得到一个 16 字节的回绕区间 `0x1000～0x100F`。假如 CPU 最先需要的是 `0x1008` 处的字，就从它读起，读到区间末尾后再补齐前半段。

---

## 5. Burst 地址计算

从地址通道拿到 `AxADDR`、`AxSIZE` 和 `AxLEN` 之后，先算出单拍字节数、总拍数以及向下对齐的起始地址。

```text
Start_Address   = AxADDR
Number_Bytes    = 2^AxSIZE
Burst_Length    = AxLEN + 1
Aligned_Address = floor(Start_Address / Number_Bytes) * Number_Bytes
```

对 INCR 类型，按下面的公式从第 1 拍开始编号。

```text
Address_1 = Start_Address（首拍用原始地址）
Address_N = Aligned_Address + (N-1) × Number_Bytes（第 N 拍，N≥2）
```

### 5.1 INCR burst

第一拍地址就是 `Start_Address`。后续 beat 按 `Number_Bytes` 递增，非对齐首拍之后从对齐边界继续。

例如从 `0x1008` 开始，每次增加 4，第一拍正好对齐。

```text
64-bit data bus
AxADDR  = 0x1008
AxSIZE  = 2  -> 4 bytes/beat
AxLEN   = 3  -> 4 beats
AxBURST = INCR

拍1: 0x1008
拍2: 0x100C
拍3: 0x1010
拍4: 0x1014
```

再把起点改到 `0x1003`。第二拍会从 `0x1004` 开始，这一点从下面的计算能看出来。

```text
64-bit data bus
AxADDR  = 0x1003
AxSIZE  = 2  -> 4 bytes/beat
AxLEN   = 3  -> 4 beats
AxBURST = INCR

Number_Bytes = 4
Aligned_Address = floor(0x1003 / 4) * 4 = 0x1000

拍1: 0x1003   ← 非对齐首拍，用原始地址
拍2: 0x1000 + 1×4 = 0x1004
拍3: 0x1000 + 2×4 = 0x1008
拍4: 0x1000 + 3×4 = 0x100C
```

写操作还要根据总线宽度和 `WSTRB` 判断哪几个字节会更新。

### 5.2 FIXED burst

```text
Address_N = Start_Address
```

比如往 FIFO 的数据寄存器里连续写四个字，四拍使用同一个地址，允许的字节通道范围也一样。具体写入哪些字节，可以逐拍改变 `WSTRB`。

### 5.3 WRAP burst

WRAP 的起点要按每拍的字节数对齐，长度只能取 2、4、8、16 拍。回绕区间的大小等于一笔事务的总字节数。

```text
total_bytes   = Number_Bytes * Burst_Length
wrap_boundary = floor(Start_Address / total_bytes) * total_bytes
upper_boundary = wrap_boundary + total_bytes
```

例如从 `0x1C` 开始读四个 32 位字，回绕区间为 `0x10～0x1F`。第一个字就在区间末端，所以下一拍直接回到 `0x10`。

```text
Start = 0x1C
Size  = 4 bytes
Len   = 4 beats
总范围 = 16 bytes
wrap boundary = 0x10
地址序列 = 0x1C, 0x10, 0x14, 0x18
```

### 5.4 4KB 边界规则

同一笔 burst 的传输必须落在同一个 4 KiB 地址区间内。这样一条地址请求不会横跨两个按这一边界划分的目标。只检查最后一次握手时的 `WSTRB` 会漏掉违反地址规则的请求。

对 INCR，先将起始地址向下对齐到单拍字节数，再计算最后一个可能访问的字节。这里假设地址计算已扩位，能保存最高位进位。

```text
last_byte = Aligned_Address + Burst_Length × Number_Bytes - 1
合法条件   = floor(Start_Address / 4096) == floor(last_byte / 4096)
```

设 `AxADDR=0x1FFC`，`AxSIZE=3`，`AxLEN=3`。对齐基址为 `0x1FF8`，最后一个字节为 `0x1FF8 + 4×8 - 1 = 0x2017`。

| 拍号 | 起始地址 | 允许的字节范围 |
|---|---|---|
| 1 | `0x1FFC` | `0x1FFC～0x1FFF` |
| 2 | `0x2000` | `0x2000～0x2007` |
| 3 | `0x2008` | `0x2008～0x200F` |
| 4 | `0x2010` | `0x2010～0x2017` |

第二拍已经进入下一个区间。这笔请求不合法。要传完这 28 字节，可以拆成一笔从 `0x1FFC` 开始的 4 字节单拍传输，以及一笔从 `0x2000` 开始、每拍 8 字节的三拍 INCR。拆分后每笔都要有自己的请求和完成响应。

## 6. 非对齐传输与 byte lane

### 6.1 非对齐的含义

若 `AxADDR` 不是 `2^AxSIZE` 的整数倍，就是非对齐起始地址。

取 `AxSIZE=2`，一拍最多传 4 个字节。

```text
AxSIZE=2 -> 每 beat 最多 4 bytes
自然对齐地址低 2 位应为 00
AxADDR=0x1002 -> 非对齐
```

INCR 的非对齐起点会缩小首拍允许的范围。后续地址从对齐基址继续递增。FIXED 每拍仍使用相同地址，WRAP 则要求起始地址按单拍大小对齐。

### 6.2 byte lane 是什么

把 64 位数据总线按每 8 位一组编号，就得到 8 个 byte lane。

```text
lane 7  lane 6  lane 5  lane 4  lane 3  lane 2  lane 1  lane 0
[63:56] [55:48] [47:40] [39:32] [31:24] [23:16] [15:8]  [7:0]
```

在 64 位总线上，一个总线字包含 8 个字节。字节地址的低三位就是它对应的 lane 号。比如 `0x1005` 的低三位是 `101`，这个字节放在 lane 5。

### 6.3 首拍可以用哪几个字节

假设 64 位总线上的一笔 INCR 写从 `0x1005` 开始，`AWSIZE=2`，`AWLEN=3`。计算时会用到两个不同的宽度。

- 看单拍大小。4 字节对齐的范围是 `0x1004～0x1007`，从 `0x1005` 起还剩 `4 - (0x1005 mod 4) = 3` 个字节。
- 看数据总线宽度。`0x1005 mod 8 = 5`，因此这三个字节使用 lane 5、6、7。

假设把每一拍允许写入的字节都写满，波形中的 `WSTRB` 如下。

| 拍 | 地址 | 起点 lane | 有效 lane | WSTRB | 覆盖字节 |
|---|---|---|---|---|---|
| 拍1 | 0x1005 | lane 5 | lane 5~7 | `1110_0000` | 0x1005~0x1007 |
| 拍2 | 0x1008 | lane 0 | lane 0~3 | `0000_1111` | 0x1008~0x100B |
| 拍3 | 0x100C | lane 4 | lane 4~7 | `1111_0000` | 0x100C~0x100F |
| 拍4 | 0x1010 | lane 0 | lane 0~3 | `0000_1111` | 0x1010~0x1013 |

四拍分别写了 3、4、4、4 字节，合起来正好覆盖 `0x1005～0x1013` 这连续的 15 个字节。

### 6.4 写数据由 `WSTRB` 最终限定

在 SystemVerilog 中，`WSTRB[n]` 对应 `WDATA[8*n +: 8]`。

对支持逐字节写入的存储器，只有对应 `WSTRB` 位为 1 的字节才会更新。即使整拍 `WSTRB` 为 0，只要发生了握手，这拍仍计入 burst 长度。

回到上表，首拍只能在 lane 5～7 上置写使能。如果这一拍观察到 `WSTRB=1111_0000`，多出来的 lane 4 就会指向起始地址之前的 `0x1004`。

### 6.5 窄传输

单拍大小比总线宽度小，称为窄传输。例如 64 位总线上做 4 字节的对齐 INCR 写，从 `0x1000` 开始时，第一拍用低四个字节通道，下一拍地址为 `0x1004`，改用高四个字节通道。两拍都是 `AWSIZE=2`。

---

## 7. 写事务

一笔写包含一次 AW、若干次 W 和一次 B。下面设 `AWID=2`，`AWLEN=3`，`AWSIZE=2`，起点为 `0x1000`。只列出各上升沿实际发生的握手，横线表示该通道这一拍没有传输。

| 上升沿 | AW | W | B |
|---|---|---|---|
| 1 | — | D0 | — |
| 2 | 地址和 ID 2 | D1 | — |
| 3 | — | D2 | — |
| 4 | — | D3，WLAST=1 | — |
| 5 | — | — | BID=2，OKAY |

这里第一拍数据比地址早到。接收端如果能暂存数据，可以先握手。没有缓冲空间时，可以等收到地址再拉高 `WREADY`。

### 7.1 AW 与 W 没有固定时序关系

除了上面的数据先到，地址也可以先到，还可以和首拍数据一起握手。互连拿到地址后才能确定要把数据送往哪个目标。

### 7.2 W beat 计数

在每个上升沿检查 `WVALID && WREADY`。这个条件成立，才把已接收的数据拍数加一。如果数据早于地址到达，可以先记录它们和 `WLAST`，等 AW 到达后再核对长度。

```text
总 W fire 数 = AWLEN + 1
最后一个 W fire 时 WLAST=1
其他 W fire 时 WLAST=0
```

### 7.3 WLAST 与反压对齐

假设 `AWLEN=3`，前三拍数据已经传完，接收端在最后一拍突然拉低 `WREADY`。发送端已经给出末拍 D3，就要同时保持 `WVALID`、`WDATA`、`WSTRB` 和 `WLAST`，直到握手。以下各列取自时钟上升沿。

```text
上升沿       1   2   3   4   5   6
WVALID       1   1   1   1   1   1
WREADY       1   1   1   0   0   1
WDATA       D0  D1  D2  D3  D3  D3
WLAST        0   0   0   1   1   1
累计接收     1   2   3   3   3   4
```

第 4 个沿就能看到 `WLAST=1`，到第 6 个沿才真正接收末拍。把 `WLAST` 和 `WREADY` 相与之后再输出，会让发送方的有效信息依赖接收方是否就绪。

### 7.4 B 响应依赖

AXI4 中给出对应的 `BVALID` 之前，Slave 要等两件事都完成。

- 写地址已握手。
- 最后一个写数据 beat 已握手，即 `WVALID && WREADY && WLAST`。

条件都满足以后，Slave 不得等 `BREADY` 拉高才给出 `BVALID`。如果 Master 已经准备好接收响应，`BREADY` 可以更早为 1。

### 7.5 写数据顺序

AXI4 没有 WID，Master 必须按照 AW 地址事务的顺序发送完整 W burst。

```text
AW(ID=3, burst A)
AW(ID=7, burst B)
W burst A 的全部 beats
W burst B 的全部 beats
```

可以在同一笔 W 数据中间插入空闲周期，但不能把另一笔的 W 数据穿插进来。AXI3 中存在可选的写数据交织，AXI4 已取消 `WID`。

### 7.6 写响应可以乱序吗

不同 ID 的写响应可以乱序返回，只要 Slave/interconnect 支持。

在同一个 Master 接口上，同一 ID 的写响应必须按写请求顺序返回。即便请求分给不同目标，也要由互连在这个接口上维护顺序。

---

## 8. 读事务

一笔读先在 AR 通道给出地址，再从 R 通道接收数据和每拍的状态。下面只列出成功握手的拍。

```text
AR(ID=2, ADDR=0x1000, LEN=3, SIZE=2)   请求 4 拍数据
R(ID=2, data0, RLAST=0)
R(ID=2, data1, RLAST=0)
R(ID=2, data2, RLAST=0)
R(ID=2, data3, RLAST=1)                末拍握手，这笔读完成
```

### 8.1 从读请求到第一拍数据

AR 握手时，Slave 收到这笔突发的地址、ID、长度、大小和其他属性。对应的读数据必须等这次请求被接收后才能给出。Slave 可以花几个周期访问存储器，有了可返回的数据就要独立给出 `RVALID`，不能等 Master 先置 `RREADY`。

### 8.2 怎样识别最后一拍

每次 R 握手都同时收到 `RID`、`RDATA`、`RRESP` 和 `RLAST`。看 `RID` 找到对应的请求，再按这笔请求已经接收的拍数检查 `RLAST`。上例 `ARLEN=3`，前三拍的 `RLAST` 应为 0，第四拍为 1。

若末拍被反压，发送端持续给出 `RVALID=1`、`RLAST=1` 和相同的数据、ID、响应。Master 在 `RVALID && RREADY && RLAST` 同时成立的上升沿才把这笔读从在途列表里移除。

### 8.3 读数据交织与乱序

两笔读使用不同 ID，返回顺序可能改变。若接口支持读数据交织，还能像下面这样轮流返回两笔读的数据。

```text
R(ID=1, beat0)
R(ID=2, beat0)
R(ID=1, beat1, last)
R(ID=2, beat1, last)
```

这里两笔读的末拍仍按 ID 1、ID 2 的顺序出现。若两笔读用了相同的 ID，就得先返回第一笔的全部数据，才能开始第二笔。

---

## 9. Response 编码

| 编码 | 名称 | 含义 |
|---|---|---|
| `2'b00` | OKAY | 普通访问成功，也用于表示独占操作未取得独占成功响应 |
| `2'b01` | EXOKAY | exclusive access 成功 |
| `2'b10` | SLVERR | 已到达 Slave，但操作失败 |
| `2'b11` | DECERR | interconnect 无法译码到目标 |

### 9.1 `SLVERR` 与 `DECERR`

同样是写一个不存在的寄存器，如果地址落在未映射区域，互连通常返回 `DECERR`。如果已选中了某个外设，只是这个外设拒绝该偏移的写入，它可以返回 `SLVERR`。两种情况应从不同的位置开始查。

### 9.2 写响应与读响应粒度

```text
写：整个 burst 只有一个 BRESP
读：每个 data beat 都有一个 RRESP
```

比如四拍读的第二拍报告 SLVERR，接收端仍要完成余下的传输。可以丢弃出错数据，但不能因为发生了一次错误就把整笔 burst 提前截断。

---

## 10. ID、Outstanding 与乱序

### 10.1 Outstanding

从接口上统计已接受的读请求，每次 AR 握手加一，每次带 `RLAST` 的 R 握手减一。假设下面两笔请求各有两拍数据。

| 上升沿 | 请求 | 接收的数据 | 沿后在途笔数 |
|---|---|---|---:|
| 1 | ARID=0 | — | 1 |
| 2 | ARID=1 | — | 2 |
| 3 | — | RID=1，第 1 拍 | 2 |
| 4 | — | RID=1，末拍 | 1 |
| 5 | — | RID=0，第 1 拍 | 1 |
| 6 | — | RID=0，末拍 | 0 |

这个接口最多同时观察到两笔读请求。实际能保持多少笔在途，取决于发起方、互连和接收方各自的接收能力及缓冲资源。可以多次使用同一个 ID，所以仅看 ID 位宽算不出在途深度。

### 10.2 为什么需要 ID

如果返回顺序与请求不同，Master 需要知道每个响应属于哪笔请求。

假设连续发出 ARID 为 5、5、8 的三笔读。收到 `RID=8` 时可以直接去找第三笔，收到第一个 `RID=5` 时则要匹配第一笔。

```text
ARID -> RID
AWID -> BID
```

写检查器时，可以为每个 ID 维护一个按发出顺序排好的队列。收到一拍 R，按 RID 找队列，检查队首的拍号和末拍标志。直到最后一拍握手，才把队首弹出。

### 10.3 基本顺序保证

在同一个发起接口上，读和写分开看。同 ID 的读要按读请求顺序返回，同 ID 的写要按写请求顺序返回。不同 ID 可以有不同的完成顺序。

同时发出 `AWID=5` 的写和 `ARID=5` 的读，并不能靠数字相同就保证读到新值。若读依赖前面的写，发起方要先满足相应的完成和排序条件。对外设，还要考虑写响应与外设内部动作完成之间的差别。

### 10.4 ID 不是地址

ID 表示逻辑事务流，不用于地址译码。相同 ID 可以访问不同地址，不同 ID 也可以访问同一地址，但会影响可用的顺序保证和冲突处理。

### 10.5 Interconnect 扩展 ID

假设 CPU 和 DMA 都发出了 ID 为 3 的读请求。互连可以在原 ID 前面拼上发起端口号，区分这两笔请求。

```text
{master_port, original_id}
```

返回时用附加位路由到正确 Master，再移除附加位。

### 10.6 乱序与交织的区别

先发两笔读 A 和 B，ID 不同，各有两拍数据。按每次 R 通道握手列出四种合法的返回序列。这里假设接收接口支持读交织。

| R 握手顺序 | 谁先完成 | 是否交织 |
|---|---|---|
| A0 A1 B0 B1 | A，按序 | 否 |
| B0 B1 A0 A1 | B，乱序 | 否 |
| A0 B0 A1 B1 | A，按序 | 是 |
| A0 B0 B1 A1 | B，乱序 | 是 |

看末拍的先后，可以判断完成顺序。看一笔还没结束时有没有插入另一笔的数据，可以判断是否交织。最后一行同时发生了这两件事。无论采用哪种组合，A0 都必须排在 A1 前面。

---

## 11. Ordering

### 11.1 写响应与数据可见性

某些允许缓冲的写事务可以由中间组件提前响应。发起方已经接收 B，数据却可能还在写缓冲区里。此时响应方要继续满足协议对顺序和可观察性的要求。分析另一处理器何时能看见这个值，还要结合目标地址的存储属性和系统同步规则。

### 11.2 Peripheral region 为什么更敏感

例如先写配置寄存器，再写命令寄存器启动传输。如果命令先到，硬件可能用旧配置启动。分析这类访问时，要同时看地址区域的存储属性、请求顺序和设备对启动条件的规定。

---

## 12. Exclusive Access

假设两个处理器都想给同一个计数器加一。两边同时读到 7，又都写回 8，就会少算一次。独占读写允许发起方发现“从上次读到现在，独占条件已经失效”。

1. 先发独占读。支持独占监测且成功建立记录时，返回 `EXOKAY`。
2. 发起方根据读到的值计算新结果。另一方在此期间仍能访问该位置。
3. 向支持独占的目标发出匹配的独占写。条件仍成立，写入并返回 `EXOKAY`。条件失效，目标不更新，返回 `OKAY`，发起方可以重新读、计算和尝试写入。

如果最初的独占读只得到 `OKAY`，就不能假定已经建立独占记录。不支持独占的目标可能把独占写当普通写处理，所以不能只凭一次写的 `OKAY` 断言存储内容没变。

### 12.1 常见限制

一对独占读写要使用相同的 ID、地址、长度、单拍大小、突发类型和相应的访问属性。Arm IHI 0022H 的 A7.2.4 还要求独占突发不超过 16 拍，总字节数是 2 的幂，最大 128 字节，起始地址按总字节数对齐。

例如每拍 4 字节、连续 4 拍的独占访问，总长 16 字节。`0x1010` 满足对齐条件，`0x1004` 虽然按单拍大小对齐，却不满足整笔独占访问的要求。

---

## 13. 地址属性

### 13.1 `AxPROT`

| 位 | `0` | `1` |
|---|---|---|
| `[0]` | Unprivileged | Privileged |
| `[1]` | Secure | Non-secure |
| `[2]` | Data | Instruction |

### 13.2 `AxCACHE`

`AxCACHE` 描述事务可否 buffer、可否修改以及 cache 分配提示。它会影响 interconnect 能否拆分、合并、提前响应或经过缓存。

查 `AxCACHE` 时，把各位的编码与项目 memory map 中相应地址区域的属性对照。

### 13.3 `AxQOS`

提供 QoS 标识，interconnect 可以据此仲裁，但协议不规定唯一的 QoS 算法。

### 13.4 `AxREGION`

让一个物理 Slave 接口表示多个逻辑区域，区域可以有不同内部行为或属性。

### 13.5 `AxUSER/xUSER`

这组旁带信号供系统自定义。比如项目约定用某几位记录请求来源，检查器也要按这份接口约定来解释它们。

---

## 查阅规范

Arm [AMBA AXI and ACE Protocol Specification，IHI 0022H](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/IHI0022H_amba_axi_protocol_spec.pdf) 的 Part A 规定了 AXI4 的接口行为。A2 列出各通道的信号，A4 说明事务属性。另见 [Arm 协议文档入口](https://developer.arm.com/documentation/ihi0022)。

[Arm IHI 0022H](https://developer.arm.com/documentation/ihi0022/h) 的 A3.2～A3.4 可对照握手依赖、地址计算和数据字节位置，A5～A7 分别查事务标识、顺序模型和独占访问。单拍寄存器接口见 [AXI4-Lite 学习笔记](axi-lite学习笔记.md)。
