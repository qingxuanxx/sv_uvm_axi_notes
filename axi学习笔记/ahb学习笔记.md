# AMBA AHB 学习笔记

## 1. AHB 是什么

在一条 AHB-Lite 链路上，只有一个请求方 Master（Manager）驱动地址和控制信号，选中的响应方称为 Slave（Subordinate）。系统里的 CPU、DMA 都要访问同一块 SRAM 时，可以各接到互连的一个入口，再由互连对 SRAM 这一侧的访问进行仲裁。

```text
CPU ──┐            ┌── SRAM
      ├── 互连 ────┤
DMA ──┘            └── APB 桥 → 低速外设
```

读写数据分别走 `HRDATA` 和 `HWDATA`。同一条链路一次只有一笔处于数据阶段。零等待时，流水线填满后可以每个周期完成一笔传输。

| 版本 | 说明 |
|---|---|
| Issue A | 定义 AHB-Lite 接口 |
| Issue B | 引入 AHB5（在 AHB-Lite 基础上增加能力） |
| Issue C | 增加信号宽度属性、写 strobe、用户信号、奇偶校验接口保护 |

### 1.1 AHB 与 APB 的区别

| 对比项 | AHB | APB |
|---|---|---|
| 定位 | 高性能主干总线 | 低速外设总线 |
| 传输方式 | 地址阶段与上一笔的数据阶段重叠 | 至少两个周期（SETUP 和 ACCESS） |
| burst | 支持 | 不支持 |
| 请求方 | 一个 AHB-Lite 接口由一个 Master 驱动 | 一个 APB 接口由一个请求方驱动 |
| 等待状态 | HREADY | PREADY |
| 错误响应 | HRESP（ERROR 两拍） | PSLVERR（单拍） |
| 读写数据总线 | 分离（HWDATA/HRDATA） | 分离（PWDATA/PRDATA） |

---

## 2. 信号总览

### 2.1 全局信号

| 信号 | 方向 | 作用 |
|---|---|---|
| `HCLK` | Clock -> all | 总线时钟，所有信号时序相对 HCLK 上升沿 |
| `HRESETn` | Reset -> all | 低有效复位，可异步断言、同步撤销 |

### 2.2 Master 发出的信号

| 信号 | 方向 | 作用 |
|---|---|---|
| `HADDR` | → Slave/Decoder | 字节地址，宽度按接口定义 |
| `HTRANS[1:0]` | → Slave | 传输类型：IDLE/BUSY/NONSEQ/SEQ |
| `HWRITE` | → Slave | 1 为写，0 为读，同一突发内保持不变 |
| `HSIZE[2:0]` | → Slave | 传输大小：8/16/32/64...位 |
| `HBURST[2:0]` | → Slave | burst 类型：SINGLE/INCR/WRAP4/INCR4... |
| `HWDATA` | → Slave | 写数据总线 |
| `HWSTRB` | → Slave | 写 strobe：每个字节一位（可选特性） |
| `HPROT` | → Slave | 保护控制：访问类型信息 |
| `HMASTLOCK` | → Slave | 这笔传输属于锁定访问序列 |
| `HNONSEC` | → Slave | 安全属性（AHB5 可选） |
| `HEXCL` | → 独占监测器 | 当前传输属于独占访问序列 |
| `HMASTER` | → 独占监测器 | 用于区分不同的发起端或线程 |

### 2.3 Slave 返回的信号

| 信号 | 方向 | 作用 |
|---|---|---|
| `HRDATA` | → Multiplexor | 读数据总线 |
| `HREADYOUT` | → Multiplexor | 1 表示当前数据阶段结束，0 表示还要等待 |
| `HRESP` | → Multiplexor | 0=OKAY，1=ERROR |
| `HEXOKAY` | → Multiplexor | 独占访问结果（AHB5） |

### 2.4 Decoder 与 Multiplexor 信号

| 信号 | 产生者 | 作用 |
|---|---|---|
| `HSELx` | Decoder | 每个 Slave 一根选择线，地址译码结果 |
| `HREADY` | Multiplexor | 由当前数据阶段选中的 Slave 返回，置 1 时该阶段完成 |
| `HRDATA`/`HRESP`/`HEXOKAY` | Multiplexor | 从被选中的 Slave 选通给 Master |

`HSELx` 跟着这一拍的地址走，返回信号的选择却要跟着正在进行的数据阶段走。

---

## 3. 传输流程

### 3.1 一次传输的两个阶段

没有等待时，一笔传输需要一个周期给地址、一个周期传数据。先写地址 A，再读地址 B，两笔传输通过流水线只需三个周期。

| 周期 | 地址阶段 | 数据阶段 | HREADY | 周期末的上升沿 |
|---|---|---|---:|---|
| 0 | 写 A | 空闲 | 1 | 接受 A 的地址和方向 |
| 1 | 读 B | 写 A 的数据 | 1 | 写 A 完成，同时接受 B 的地址 |
| 2 | IDLE | 读 B 的数据 | 1 | 采样 B 的读返回 |

周期 1 的 `HWRITE=0`，它描述的是地址 B。要判断当前数据总线上是读还是写，应看上次成功接受的地址阶段保存下来的方向。

### 3.2 等待状态（wait states）

让响应 A 的外设多等两个周期。下面是正常等待，`HRESP` 始终为 OKAY。

| 周期 | 地址阶段 | 数据阶段 | HREADY | 沿上的动作 |
|---|---|---|---:|---|
| 0 | 写 A | 空闲 | 1 | 接受 A |
| 1 | 读 B | 写 A | 0 | A 未完成，B 未接受 |
| 2 | 读 B | 写 A | 0 | 继续等待 |
| 3 | 读 B | 写 A | 1 | A 完成，接受 B |
| 4 | IDLE | 读 B | 1 | B 完成 |

写数据必须保持到 A 完成。B 的有效地址和控制信号同样要保持，这是同一个地址阶段被延长了。在 monitor 里若每次看见 `HSEL_B` 就创建一笔读事务，就会把一次读错记成三次。

再看 `HTRANS`。如果当前给出的是空闲或暂停，等待期间允许按下面的规则改为有效传输。

| 当前 `HTRANS` | 可以改成 | 结果 |
|---|---|---|
| `IDLE` | `NONSEQ` | 开始一笔新的有效传输 |
| 固定长度 burst 的 `BUSY` | `SEQ` | 继续原 burst |
| 不定长 `INCR` 的 `BUSY` | `SEQ` | 继续原 burst |
| 不定长 `INCR` 的 `BUSY` | `IDLE`/`NONSEQ` | 终止原 burst |
| 已经有效的 `NONSEQ/SEQ` | 通常不能改变 | 保持到 `HREADY=1` |

`BUSY` 表示 Master 暂时还给不出突发的下一拍。Slave 对已经接受的 BUSY 要忽略并给出零等待 OKAY。若同一周期看到 `HREADY=0`，那是上一笔的数据阶段还没有完成。

### 3.3 传输类型（HTRANS）

`HTRANS` 表明当前地址阶段是空闲、暂停、一次传输的开始，还是 burst 的后续传输。

| HTRANS[1:0] | 类型 | 当前地址阶段的含义 |
|---|---|---|
| 00 | IDLE | 没有有效传输，Slave 忽略并返回零等待 OKAY |
| 01 | BUSY | Master 在突发中暂时停顿 |
| 10 | NONSEQ | 一次单独传输或一组突发的首拍 |
| 11 | SEQ | 同一突发的后续拍，按传输大小递增或回绕 |

例如一个 INCR4 burst 的地址阶段可以依次是 `NONSEQ → SEQ → BUSY → SEQ → SEQ`。中间的 BUSY 让 Master 稍停一下，不占四次数据传输的名额。若总线还插入等待，也只在 `HREADY=1` 且 `HTRANS[1]=1` 的上升沿记入新的有效地址。

### 3.4 传输大小（HSIZE）

| HSIZE[2:0] | 大小 |
|---|---|
| 000 | 8 位（Byte） |
| 001 | 16 位（Halfword） |
| 010 | 32 位（Word） |
| 011 | 64 位（Doubleword） |
| 100~111 | 128/256/512/1024 位 |

每次传输使用 `2^HSIZE` 字节。32 位总线最多容纳 4 字节，因此只能使用 000、001、010 三种编码。同一个 burst 内 `HSIZE` 保持不变。

### 3.5 突发传输（HBURST）

| HBURST[2:0] | 类型 | 含义 |
|---|---|---|
| 000 | SINGLE | 单笔传输 |
| 001 | INCR | 不定长递增 burst |
| 010 | WRAP4 | 4 拍回卷 burst |
| 011 | INCR4 | 4 拍递增 burst |
| 100 | WRAP8 | 8 拍回卷 burst |
| 101 | INCR8 | 8 拍递增 burst |
| 110 | WRAP16 | 16 拍回卷 burst |
| 111 | INCR16 | 16 拍递增 burst |

INCR 每经过一次有效传输就向后递增，WRAP 到达窗口末尾后回到窗口起点。

下面从第 0 拍开始编号。单拍大小乘以拍数，就是回绕窗口的字节数。

```text
boundary_size = beat_count × bytes_per_beat        // 窗口大小
boundary_base = floor(start / boundary_size) × boundary_size  // 窗口起点（向下对齐）
address(n) = boundary_base + ((start - boundary_base + n × bytes_per_beat) mod boundary_size)
```

例如 WRAP4 每拍 4 字节，从 `0x38` 开始，窗口就是 `0x30～0x3F`。

```text
0x38 → 0x3C → 0x30 → 0x34
```

假设 CPU 正等着 `0x38` 处的字，缓存控制器就能先把这个字取回来，再补齐一整行的其余内容。

**地址和控制限制**

- 所有有效地址必须按 `HSIZE` 对齐。
- `HSIZE`、`HWRITE`、`HBURST` 在同一 burst 内保持一致。
- 正常完成的固定长度多拍 burst 最后一笔为 `SEQ`。发生 ERROR 时可能提前终止。
- `SINGLE` 后不能紧跟 `BUSY`。
- 不定长 `INCR` 可以在 `BUSY` 后用 `IDLE` 或 `NONSEQ` 结束。
- 递增 burst 不能跨越 1 KiB 的地址边界。AXI 的对应边界是 4 KiB。

---

## 4. 总线互联

译码器（Decoder）根据当前的 `HADDR` 产生片选 `HSELx`。多路选择器（Multiplexor）把读数据、响应和完成信号送回 Master。难点在于两者关心的地址可能不同。

### 4.1 地址译码与 1KB 边界

例如周期 1 的地址已经选中 B，当前写数据还属于 A。此时要把 A 的 `HREADYOUT` 送回 Master。只有在 `HREADY=1` 接受下一笔有效地址之后，数据阶段的选择信号才切换。遇到等待时，单纯将译码结果延迟一个固定周期就会选错。

一个逻辑接口分配的最小地址空间为 1 KiB。假设 `INCR4` 每拍 4 字节，从 `0x3F8` 开始，四个地址将是 `0x3F8、0x3FC、0x400、0x404`。第三拍进入下一区间，需要在发出 burst 前重新分段。例如把前两拍和后两拍各自组织为一段不定长 INCR。

### 4.2 默认 Slave

如果地址图里有未分配给任何外设的区域，访问这些区域时由默认 Slave 应答。

| 地址是否命中 | `HTRANS` | 默认响应 |
|---|---|---|
| 否 | `NONSEQ/SEQ` | **两周期 ERROR** |
| 否 | `IDLE/BUSY` | 零等待 OKAY，并忽略 |

这样，发往地址空洞的有效请求能以错误响应结束，空闲周期和暂停周期也不会被误报。

---

## 5. Slave 响应（HRESP + HREADYOUT）

把 `HRESP` 和 `HREADYOUT` 放在一起看，才能分清当前是在等待、正常完成，还是已经开始报错。

| HRESP | HREADYOUT | 含义 |
|---|---|---|
| 0（OKAY） | 0 | 传输挂起（还在等待） |
| 0（OKAY） | 1 | **传输成功完成** |
| 1（ERROR） | 0 | **ERROR 响应第一拍** |
| 1（ERROR） | 1 | **ERROR 响应第二拍** |

### 5.1 三种完成方式

以一次写为例，外设立即接收时，一个数据周期就能成功完成。若先让 `HREADYOUT` 保持为 0 两拍，再给出成功响应，数据阶段就是三个周期。若要报错，普通等待之后还需要连续两个错误响应周期。

### 5.2 ERROR 为什么占两个周期

AHB 已经把下一笔的地址放在总线上。若当前传输出错，Master 需要有机会取消下一笔。根据 [IHI 0033C 第 5.1.3 节](https://documentation-service.arm.com/static/6141bf0d674a052ae36ca811)，错误响应的两个周期按下面的顺序给出。

| 数据阶段 | HRESP | HREADYOUT | 发生的事 |
|---|---:|---:|---|
| 普通等待，可有零拍或多拍 | 0 | 0 | 外设还没有给出最终结果 |
| ERROR 第 1 拍 | 1 | 0 | 当前传输延长，Master 可以调整下一笔 |
| ERROR 第 2 拍 | 1 | 1 | 当前传输以错误结束 |

例如 A 写入了只读区域，B 的地址已经出现。若 Master 决定取消后续传输，可以在第二个错误周期把 `HTRANS` 改成 IDLE。也可以继续剩余传输。普通等待时的地址保持检查要和这个例外区分开。

### 5.3 HREADYOUT 与 HREADY 的分工

每个 Slave 的 `HREADYOUT` 表示自己是否完成数据阶段，`HREADY` 是互连选出的当前完成信号。一个 Slave 既要产生自己的 `HREADYOUT`，又要接收 `HREADY`，因为它需要知道上一笔访问是否完成，自己当前被选中的地址能否接收。

```systemverilog
// Slave 的地址阶段。HREADY 为低时，保留原来的数据阶段信息。
always_ff @(posedge HCLK or negedge HRESETn) begin
    if (!HRESETn) begin
        data_valid <= 1'b0;
        data_write <= 1'b0;
        data_addr  <= '0;
    end else if (HREADY) begin
        data_valid <= HSEL && HTRANS[1];
        data_write <= HWRITE;
        data_addr  <= HADDR;
    end
end
```

这里的 `data_valid` 表示已保存的地址属于这个 Slave。写寄存器时还要结合数据阶段是否成功完成，避免等待周期造成多次更新。

---

## 6. 数据总线与端序

写操作遇到等待时，Master 要把 `HWDATA` 的有效字节保持到传输完成。读操作则在成功完成的上升沿采样 `HRDATA`，普通等待周期里出现的读数据不参与比较。

### 6.1 窄传输与 byte lane

`HSIZE` 表示本拍真正传输多少字节，数据总线宽度表示接口最多能同时搬运多少字节。32 位总线上的 byte 或 halfword 访问只使用部分 byte lane。

例如小端 32 位总线在地址 `0x1002` 写一个 16 位数，`HSIZE=001`，用到的是 `HWDATA[31:16]`。若实现了字节写使能，还要看这两个字节各自的 `HWSTRB`。

### 6.2 端序

例如在 32 位数据总线上读取地址偏移为 0 的单个字节，可以用下面的三个位置核对端序设置。

| 端序 | 偏移 0 的单字节访问 | 一个 32 位字里最低地址存放的字节 |
|---|---|---|
| 小端 | DATA[7:0] | 最低有效字节 |
| 字节不变大端 | DATA[7:0] | 最高有效字节 |
| 字不变大端 | DATA[31:24] | 最高有效字节 |

前两种模式下，访问同一个字节地址用到的数据线相同。把四个字节解释成一个 32 位数时，才看出有效位顺序的差异。对应的完整表格见规范第 6 章。

### 6.3 写 strobe `HWSTRB`

AHB5 可以选择支持 `HWSTRB`。`HWSTRB[n]` 对应 `HWDATA[8*n +: 8]`，这个对应关系和端序无关。

- `HWSTRB` 与 `HWDATA` 同相位，等待期间必须保持。
- 每个 burst beat 的 `HWSTRB` 可以不同。
- 全部 strobe 为 0 是允许的，表示这一拍不更新任何字节。
- 非活动 byte lane 对应的 strobe 被 Slave 忽略。

---

## 7. 时钟、复位与信号有效性

`HRESETn` 低有效，可以异步拉低，释放时与 `HCLK` 的上升沿同步。复位期间，Master 让 `HTRANS` 保持 IDLE，其他地址和控制信号保持合法值，Slave 让 `HREADYOUT` 保持为高。

复位释放后，每个信号在哪一拍需要有效，取决于它属于哪个阶段。

| 条件 | 必须有效的主要信号 |
|---|---|
| `HTRANS != IDLE` | 地址和控制属性 |
| 写数据阶段 | `HWDATA/HWSTRB` |
| 成功完成读数据阶段 | `HRDATA` 的有效字节 |
| 数据阶段 | `HRESP/HREADYOUT` |

错误结束的读不能当成成功返回的数据交给比较器。窄传输时，也只比较本次访问选中的字节位置。

---

## 8. AHB5 扩展：属性、原子性与独占访问

### 8.1 `HPROT` 和内存类型

先确认接口是否采用扩展内存属性。基础接口的 `HPROT[3]` 表示 Cacheable。下表按 AHB5 启用扩展内存属性时的定义列出各位。

| 位 | 名称 | 作用 |
|---|---|---|
| `HPROT[0]` | Data/Instruction | 1 为数据访问，0 为取指 |
| `HPROT[1]` | Privileged | 1 为特权访问 |
| `HPROT[2]` | Bufferable | 说明写响应能否来自中间点 |
| `HPROT[3]` | Modifiable | 传输特征是否允许修改 |
| `HPROT[4]` | Lookup | 是否必须查询 cache |
| `HPROT[5]` | Allocate | 是否建议进行 cache 分配 |
| `HPROT[6]` | Shareable | 是否与其他 Master 共享 |

这些属性会影响互联是否允许缓冲、预取、合并或改变响应点，不能把它们当成没有作用的 sideband。

### 8.2 安全访问 `HNONSEC`

接口声明支持 Secure_Transfers 时，`HNONSEC=0` 表示 Secure，`HNONSEC=1` 表示 Non-secure。权限检查通常由互联或目标完成，属性必须与地址阶段一起采样。

### 8.3 锁定和独占访问

锁定传输用 `HMASTLOCK` 标识一组需要连续获得访问权的操作。独占访问则用 `HEXCL` 标识请求，监测器结合 `HMASTER` 等信息跟踪独占读和后续的独占写。

假设 CPU 对一个共享计数器执行独占读，准备把读到的 7 加一写回。如果期间有别的主设备更新了这个位置，独占写可能失败。`HRESP` 告诉我们这次总线访问有没有报错，`HEXOKAY` 才能说明独占操作有没有成功。检查一对独占读写时，除了地址和大小，还要核对发起端标识、突发类型和访问属性。独占操作采用单次传输，地址按传输大小对齐。

### 8.4 单副本原子性

假设设计保证对齐的 32 位字具有单副本原子性。对这个字做一次完整写入，把 `0xAAAA_AAAA` 改成 `0x5555_5555`。另一个观察者可以看到旧值或新值，不能读到只改了一半的 `0xAAAA_5555`。至于更宽的数据能否获得相同保证，要看系统给出的原子性范围和地址对齐条件。

---

依据 Arm [AMBA AHB Protocol Specification，IHI 0033C](https://documentation-service.arm.com/static/6141bf0d674a052ae36ca811) 的第 3～6 章核对传输、互连、响应和数据总线。复位时序见第 7 章，原子性和独占访问见第 9、10 章。另见 [Arm 协议文档入口](https://developer.arm.com/documentation/ihi0033)。时序示例按单个 AHB-Lite 接口讲解，另外标出 AHB5 的可选功能。
