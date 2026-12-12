# SystemVerilog 第9章 功能覆盖率

## 9.1 覆盖率的类型

### 9.1.1 代码覆盖率

代码覆盖率由仿真工具自动插桩统计，不需要额外写 HDL 代码。

| 类型 | 衡量内容 |
|------|----------|
| 行覆盖率 | 哪些代码行执行过 |
| 路径覆盖率 | if/case 等路径是否走过 |
| 翻转覆盖率 | 单比特信号是否出现过 0/1 |
| FSM 覆盖率 | 状态和状态跳转是否出现过 |

代码覆盖率适合发现“实现代码没有被测试到”的问题，但不能证明设计功能完整。

```systemverilog
module dff(
    output logic q, q_l,
    input  logic clk, d, reset_l
);
    always @(posedge clk or negedge reset_l) begin
        q   <= d;                         // BUG：没有处理 reset_l
        q_l <= !d;                        // 每行都可能被执行到
    end
endmodule
```

假设规定低有效复位时 q 必须为 0。代码里的下降沿确实能唤醒进程，可一旦 d 为 1，q 仍然会取 1。每条赋值都执行过，缺失的复位分支却不会出现在“尚未执行的语句”列表里。把复位行为明确写出来以后，才有下面两条可检查的路径。

```systemverilog
always @(posedge clk or negedge reset_l) begin   // 异步复位 D 触发器
    if (!reset_l) begin                          // 复位：q=0, q_l=1
        q   <= 1'b0;
        q_l <= 1'b1;
    end
    else begin                                   // 正常：q 跟随 d
        q   <= d;
        q_l <= !d;
    end
end
```

拿 d=1 的情况做一次复位测试，就可以区分这两个版本。

---

### 9.1.2 功能覆盖率

对照 D 触发器的规格，可以从“数据是否存得进去”和“复位后能否进入已知状态”各列一组要求。功能覆盖用来确认激励和状态确实出现过，断言或检查器再核对该时刻的输出。

| 覆盖类型 | 面向对象 | 能发现的问题 |
|----------|----------|--------------|
| 代码覆盖率 | RTL 实现 | 哪些代码没执行 |
| 功能覆盖率 | 设计意图/验证计划 | 哪些功能没测试 |

---

### 9.1.3 漏洞率

漏洞率是覆盖充分性的间接指标。

| 现象 | 可能含义 |
|------|----------|
| bug 还在持续出现 | 仍有很多状态空间未充分验证 |
| bug 数下降但覆盖率低 | 测试策略可能已经到头 |
| 覆盖率高但 bug 仍多 | 覆盖模型可能没描述真正危险区域 |
| 流片后还发现 bug | 验证计划或覆盖模型存在盲区 |

漏洞率要结合代码覆盖率和功能覆盖率一起看，不能单独作为完成标准。

---

### 9.1.4 断言覆盖率

断言通常用于检查设计行为，也可以用于统计某些序列是否发生过。

| 语句 | 作用 |
|------|------|
| `assert property` | 检查协议/时序关系，失败时报错 |
| `cover property` | 记录某个信号序列是否出现 |
| `covergroup` | 对数值、事务或表达式进行采样 |

例如想知道请求后第几拍收到应答，可以用 `cover property` 匹配一段波形。要分别统计读、写请求的包长，则可以把操作类型和长度放在同一个 `covergroup` 中。

---

## 9.2 功能覆盖策略

### 9.2.1 收集信息而非数据

先看教材里的 FIFO。读指针和写指针各有很多取值，验证计划却常常关心两者反映出的状态。比如还差一个位置就满时，连续写两次会发生什么？可以把存储深度分成几组，再把读写请求和当时的深度一起记下来。

| 覆盖目标 | 为什么重要 |
|----------|------------|
| `empty` | 检查空 FIFO 行为，例如空读是否被阻止 |
| `full` | 检查满 FIFO 行为，例如满写是否被阻止 |
| `almost_full` | 检查即将满时是否还能正确 backpressure |
| `write && read` | 检查同周期读写是否正确更新计数 |
| `empty => full` | 检查 FIFO 能从空填到满 |
| `full => empty` | 检查 FIFO 能从满读到空 |

假设 FIFO 深度为 8，用 `count` 表示时钟沿之前已经保存的元素数。先定义五种深度，再区分这一拍想读还是想写。这里用请求信号采样，哪怕写请求被拒绝，也要记下这次尝试。

```systemverilog
localparam int DEPTH = 8;
covergroup FifoCov with function sample(int count, bit wr_en, bit rd_en);
    coverpoint count {
        bins empty        = {0};
        bins almost_empty = {1};
        bins middle       = {[2 : DEPTH-2]};
        bins almost_full  = {DEPTH-1};
        bins full         = {DEPTH};
    }

    coverpoint wr_en;
    coverpoint rd_en;

    attempts: cross count, wr_en, rd_en;
endgroup
```

例如在上升沿执行 `cg.sample(count, wr_en, rd_en);`。空、将空、中间、将满、满这五种深度分别和两位请求交叉，一共 20 种组合。若把采样条件写成 `wr_en && !full`，恰好会把“满时写”过滤掉。

只看单独的覆盖点也容易误判。把读写同时发生和空闲先放到一边，再把五种深度简化成空、中间、满。假设目前只采到三次。

| 操作 | 空 | 中间 | 满 |
|---|---:|---:|---:|
| 读 | 0 | 0 | 1 |
| 写 | 1 | 1 | 0 |

两种操作和三种深度分别都出现了，可六格中只填了三格。右下角的 0 表示还没测过 FIFO 满时继续写入的情况。接下来可以先写满，再多发一笔写请求，最后逐笔读回来，确认原有内容没有被覆盖。

---

### 9.2.2 只测量你将会使用到的内容

地址总线有 32 位，若验证计划关心的是译码，就先按存储区域划分，再把首尾地址单列出来。下面按字节地址统计，每个区域的第一、最后一个字节都可以独立访问。

| 地址范围 | 含义 | 应该覆盖什么 |
|----------|------|--------------|
| `0x0000_0000` - `0x0000_FFFF` | boot ROM | 普通访问、首地址、末地址 |
| `0x1000_0000` - `0x1000_FFFF` | SRAM | 读写访问、对齐/非对齐边界 |
| `0x2000_0000` - `0x2000_0FFF` | 外设寄存器 | 合法寄存器地址 |

```systemverilog
covergroup BusAddrCov;
    coverpoint addr {
        bins boot_rom_start = {32'h0000_0000};      // 起始地址单独 bin
        bins boot_rom_body  = {[32'h0000_0001 : 32'h0000_FFFE]};
        bins boot_rom_end   = {32'h0000_FFFF};      // 结束地址单独 bin

        bins sram_start     = {32'h1000_0000};
        bins sram_body      = {[32'h1000_0001 : 32'h1000_FFFE]};
        bins sram_end       = {32'h1000_FFFF};

        bins io_regs        = {[32'h2000_0000 : 32'h2000_0FFF]};
        bins unmapped = default;
    }

    coverpoint write;
    cross addr, write;                              // cross：组合覆盖率
endgroup
```

`default` 可以记录落在所有显式范围以外的样本，但不计入普通覆盖率分母。若“访问保留地址并返回错误”本身就是测试目标，就为相应地址范围单独建仓，再用检查器核对错误响应。对只能做 4 字节对齐访问的接口，最后一个合法起始地址也要相应改成以 FFFC 结尾。

---

### 9.2.3 测量的完备性

项目收尾时要同时看代码覆盖率、功能覆盖率和漏洞率。

| 情况 | 解释 | 下一步 |
|------|------|--------|
| 功能覆盖率高，代码覆盖率低 | 验证计划可能漏掉了功能 | 回到设计规范补计划 |
| 代码覆盖率高，功能覆盖率低 | 代码执行过，但没到达关键状态 | 修改约束或测试 |
| 两者都高，但 bug 仍多 | 覆盖模型可能不够深入 | 增加危险组合覆盖 |
| 覆盖率不再增长 | 当前随机策略到头 | 换种子、改约束、写定向测试 |

例如项目组准备结束 FIFO 测试，拿到了以下几行报告。先把每个没测到的点对应到一条设计要求，再考虑该补用例还是修正采样。

| 覆盖项 | 命中情况 | 判断 | 下一步 |
|--------|----------|------|--------|
| `empty` | hit | 空状态测到了 | 保持 |
| `full` | miss | 没测到满状态 | 增加连续写直到满的 sequence |
| `empty_read` | miss | 没测空读 | 写定向空读测试 |
| `rw_same` | hit | 同周期读写测到了 | 保持 |
| `overflow branch` 代码覆盖 | miss | RTL overflow 分支没执行 | 补满写测试，并检查验证计划是否包含 overflow |

---

## 9.3 功能覆盖率的简单例子

以八端口交换机为例，把报文简化成数据和一个 3 位端口号，看看仿真器怎样把每次随机得到的值记下来。

`covergroup` 把需要一起采样的覆盖点放在一组，每个 `coverpoint` 指出采样时看哪个变量或表达式。

```systemverilog
program automatic test;
    class Transaction;
        rand bit [31:0] data;             // 事务数据
        rand bit [2:0]  port;             // 3 bit，共 8 种端口值
    endclass

    Transaction tr;

    covergroup CovPort;
        coverpoint tr.port;               // 对 tr.port 的取值建 bin
    endgroup

    initial begin
        CovPort ck = new();               // 覆盖组必须实例化

        repeat (32) begin
            tr = new();
            if (!tr.randomize()) $fatal(1, "No transaction");
            ck.sample();                   // 显式采样当前 tr.port
        end
    end
endprogram
```

| 语法 | 含义 |
|------|------|
| `covergroup CovPort` | 定义覆盖组 |
| `coverpoint tr.port` | 定义覆盖点 |
| `CovPort ck = new()` | 实例化覆盖组 |
| `ck.sample()` | 手动触发采样 |

如果 32 次随机只产生了 1 到 7，没有产生 0，覆盖率就是 7/8 = 87.5%。

---

覆盖率报告通常会列出每个 bin 的命中次数。

| 报告项 | 含义 |
|--------|------|
| Coverage | 当前覆盖百分比 |
| Goal | 目标覆盖率，默认 100 |
| Bin | 仓名 |
| # hits | 该仓被采样命中的次数 |
| at_least | 认为该仓被覆盖所需的最少命中次数 |

当某个 bin 命中为 0 时，说明相关场景没有被测到。

---

## 9.4 覆盖组详解

覆盖组可以定义在 module、program、interface 或 class 中。

| 放置位置 | 适合场景 |
|----------|----------|
| program/module | 顶层或简单 testbench |
| interface | 采样接口信号 |
| class | 事务处理器、monitor、coverage collector |
| callback 类 | 在 Driver/Monitor 特定时刻采样 |

不要随便把覆盖组放在每个 transaction 对象里，因为每个事务对象都带一个覆盖组会增加开销。

---

### 9.4.1 在类里定义覆盖组

假设 monitor 每确认一笔传输就把事务放入信箱。想知道这些事务都经过哪些端口，可以把覆盖组定义在消费信箱的 `Transactor` 里。每取出一笔，先让 `tr` 指向它，再采样一次 `tr.port`。

```systemverilog
class Transactor;
    Transaction tr;                       // 当前处理的事务
    mailbox mbx_in;                       // 上游传入事务的 mailbox

    covergroup CovPort;
        coverpoint tr.port;               // 采样类成员 tr 的字段
    endgroup

    function new(mailbox mbx_in);
        CovPort = new();                  // 覆盖组必须在构造函数中实例化
        this.mbx_in = mbx_in;             // 保存 mailbox 句柄
    endfunction

    task main();
        forever begin
            mbx_in.get(tr);
            // 此信箱只接收输入监视器确认已传输的事务
            CovPort.sample();
        end
    endtask
endclass
```

这里 `CovPort = new()` 和 `CovPort.sample()` 做的事不同。前者在类的构造函数中创建这个实例的嵌入式覆盖组，后者才把当前端口值记入统计。信箱里如果先后取出了端口号 2、1、2，端口 2 就应命中两次。

---

## 9.5 覆盖组的触发

覆盖组定义了“采什么”，触发方式决定“什么时候采”。

| 触发方式 | 写法 | 适合场景 |
|----------|------|----------|
| 显式调用 | `cg.sample()` | 事务处理代码中手动控制采样点 |
| 回调采样 | 在 `post_tx()` 或 `post_rx()` 中调用 `sample()` | Driver/Monitor 已经有 callback 钩子 |
| 事件触发 | `covergroup cg @(event_name);` | 已经有事件能表示准确采样时刻 |
| SVA 触发 | SVA 检测协议事件后 `-> event` | 协议事件复杂，适合用断言序列识别 |

采样过早，可能把尚未送到 DUT 的事务算进覆盖率。采样过晚，读到的可能是下一笔事务。

---

最直观的做法是在已经确认有效的地方调用 `sample()`。例如上面每从信箱取到一笔被接收的报文，就采样一次。若这个信箱接在发生器后面，统计的就会变成计划发出的报文。两种统计都能用，含义要分开。

### 9.5.1 使用回调函数进行采样

第 8 章的 Driver 在发完报文后会调用 `post_tx(tr)`。把覆盖率采样放在这个回调里，driver 就可以沿用原来的发送代码。回调拿到本次报文，再把句柄交给覆盖组的 `sample(tr)`。

```systemverilog
class Driver_cbs_coverage extends Driver_cbs;
    covergroup CovPort with function sample(Transaction tr);
        coverpoint tr.port;               // 采样 post_tx 传进来的事务字段
    endgroup

    function new();
        CovPort = new();                  // 创建覆盖组实例
    endfunction

    virtual task post_tx(ref Transaction tr);
        CovPort.sample(tr);               // 事务发送后采样当前事务
    endtask
endclass
```

测试程序在启动发送之前，把这个回调对象放进 driver 的回调队列。

```systemverilog
initial begin
    Driver_cbs_coverage dcc;

    env = new();
    env.gen_cfg();
    env.build();

    dcc = new();                          // 创建覆盖率回调对象
    env.drv.cbs.push_back(dcc);           // 放入 Driver 回调队列

    env.run();
    env.wrap_up();
end
```

把回调挂在驱动完成的位置，适合统计发送端真正完成的事务。如果 driver 只提交请求就返回，仍要用监视器观察接口上的握手。在有多个监视器的环境中，还可以将同一个覆盖收集类分别实例化，收到哪个端口的事务就更新相应实例。

### 9.5.2 使用事件触发的覆盖组

covergroup 可以直接绑定事件，当事件触发时自动采样。

```systemverilog
event trans_ready;                        // 表示事务数据已经准备好

covergroup CovPort @(trans_ready);
    coverpoint ifc.cb.port;               // 事件触发时采样接口 port
endgroup
```

每次执行 `-> trans_ready` 时，`CovPort` 自动采样一次。
这里 `trans_ready` 由采样者和发布者共享。先让 tr 指向已经收齐的报文，再触发事件。若两条线程一个负责更新字段、另一个负责触发事件，且它们在同一时刻无序执行，采到的可能还是上一笔。

```systemverilog
module port_coverage;
    bit [2:0] port;
    event trans_ready;

    covergroup Ports @(trans_ready);
        coverpoint port;
    endgroup

    Ports cg = new();
    initial begin
        port = 3;
        -> trans_ready;
        #10;
        port = 6;
        -> trans_ready;
    end
endmodule
```

这段示例只在两笔报文准备好时采样，不统计中间的空闲周期。若要统计每笔报文等待了多久，就在等待时逐拍计数，传输完成时把等待值和端口一起交给覆盖组。

### 9.5.3 使用SystemVerilog断言进行触发

如果需要的条件本身就是一个时序序列，可以直接写成 cover property。例如统计“因为反压停了一拍，紧接着就完成传输”。

```systemverilog
stall_then_accept: cover property (
  @(posedge clk) disable iff (!rst_n)
  (valid && !ready) ##1 (valid && ready)
);
```

这条序列命中，只说明相邻两拍符合条件。要保证等待过程中数据没有变化，还需要单独的断言。

```systemverilog
hold_data: assert property (
  @(posedge clk) disable iff (!rst_n)
  valid && !ready |=> valid && $stable(data)
);
```

两条语句配在一起看很有用。如果 hold_data 从来没失败，但波形里连一次反压都没有，那它还没经受过真正的考验。若要区分“从没停顿”和“连续停顿到仿真结束”，还可以单独统计 `valid && !ready`。

---

## 9.6 数据采样

### 9.6.1 个体仓和总体覆盖率

SystemVerilog 会为 coverpoint 创建 bin，bin 是覆盖率统计的基本单位。

| 概念 | 含义 |
|------|------|
| 域 domain | 覆盖点可能取到的全部值 |
| bin | 一个或多个值的集合 |
| hit | 某个 bin 被采样命中一次 |
| 覆盖率 | 命中的 bin 数 / 总 bin 数 |

### 9.6.2 自动创建仓

```systemverilog
bit [2:0] port;

covergroup CovPort;
    coverpoint port;                     // 默认按 port 的取值建 bin
endgroup
```

`port` 是 3 位变量，一共能表示 0～7。使用默认设置时，每个值各占一个仓。

| 自动 bin | 覆盖的值 |
|----------|----------|
| `port[0]` | `port == 0` |
| `port[1]` | `port == 1` |
| `port[2]` | `port == 2` |
| `...` | `...` |
| `port[7]` | `port == 7` |

让端口依次取 3、5、3，每次赋值后采样一次。

```systemverilog
CovPort ck = new();

port = 3;
ck.sample();                             // 命中 port==3 的 bin

port = 5;
ck.sample();                             // 命中 port==5 的 bin

port = 3;
ck.sample();                             // port==3 的 bin 再命中一次
```

三次采样只访问了两个不同的端口。

| bin | 命中次数 |
|-----|----------|
| `port == 3` | 2 |
| `port == 5` | 1 |
| 其他 bin | 0 |

8 个仓中有 2 个命中过，覆盖率为 `2/8 = 25%`。第二次采到 3，只增加这个仓的命中次数。若想要求每个端口多测几次，可以设置后文的 `option.at_least`。

---

### 9.6.3 限制自动创建仓的数目

`option.auto_bin_max` 用来限制自动创建 bin 的最大个数，默认通常是 64。

```systemverilog
covergroup CovPort;
    coverpoint tr.port {
        option.auto_bin_max = 2;          // 3 bit 的 8 个值被分成 2 个 bin
    }
endgroup
```

假设 port 的宽度是 3 位，设置上限为 2 时，自动仓将多个数分到同一组。见过其中两个端口就可能把两个仓都填满。若计划要求端口 0 到 7 各出现一次，就应保留每个端口的独立仓。

### 9.6.4 对表达式进行采样

coverpoint 可以采样表达式，但要特别注意表达式位宽。

```systemverilog
class Transaction;
    rand bit [2:0] hdr_len;               // 0 到 7
    rand bit [3:0] payload_len;           // 0 到 15
    rand bit [3:0] kind;
endclass

Transaction tr;

covergroup CovLen;
    len16: coverpoint (tr.hdr_len + tr.payload_len);
    len32: coverpoint (tr.hdr_len + tr.payload_len + 5'b0);
endgroup
```

例如头部长 7、载荷长 15，正确结果是 22。第一个表达式只有 4 位，得到 6。第二个表达式把计算宽度扩到 5 位，才容得下 22。但 5 位还可以表示 23 到 31，这些值不可能由上面的两个字段相加得到。

---

### 9.6.5 使用用户自定义的仓发现漏洞

自定义 bin 可以给有意义的范围命名，报告更容易读。

```systemverilog
covergroup CovLen;
    len: coverpoint (tr.hdr_len + tr.payload_len + 5'b0) {
        bins len[] = {[0:22]};            // 为 0 到 22 每个值建独立 bin
    }
endgroup
```

这里 0 到 22 正好是所有可能的长度。若把范围写到 23，最后一项始终没有样本。再跑多少随机种子也不能产生超出字段范围的长度。

---

### 9.6.6 命名覆盖点的仓

```systemverilog
covergroup CovKind;
    coverpoint tr.kind {
        bins zero = {0};                  // 1 个 bin：kind == 0
        bins lo   = {[1:3], 5};           // 1 个 bin：1、2、3、5
        bins hi[] = {[8:$]};              // 多个独立 bin：8 到最大值
        bins misc = default;              // 捕捉前面没有列出的值
    }                                     // coverpoint 的大括号后不加分号
endgroup
```

| 写法 | 含义 |
|------|------|
| `bins zero = {0}` | 一个命名 bin |
| `bins lo = {[1:3], 5}` | 多个值合并成一个 bin |
| `bins hi[] = {[8:$]}` | 范围内每个值建独立 bin |
| `bins misc = default` | 捕获剩余值 |

若多个值归入同一个仓，报告只需要其中任何一个值满足命中门槛。用 `bins name[]` 则会为指定范围内的各个值分别建仓，查看报告时注意这个方括号。

---

`$` 在 bin 范围中表示该类型的最小或最大边界。

```systemverilog
int i;

covergroup range_cover;
    coverpoint i {
        bins neg  = {[$:-1]};             // 所有负值
        bins zero = {0};                  // 零
        bins pos  = {[1:$]};              // 所有正值
    }
endgroup
```

---

### 9.6.7 条件覆盖率

`iff` 用来在某些条件下关闭覆盖采样，最常见的是复位期间不采样。

```systemverilog
covergroup CoverPort;
    coverpoint port iff (!bus_if.reset);  // reset 为 1 时不收集覆盖率
endgroup
```

也可以使用 `start()` 和 `stop()` 控制某个覆盖组实例。

```systemverilog
initial begin
    CovPort ck = new();                   // 实例化覆盖组

    #1ns ck.stop();                       // 复位期间暂停覆盖率
    bus_if.reset = 1;

    #100ns bus_if.reset = 0;              // 复位结束
    ck.start();                           // 恢复覆盖率收集
end
```

---

### 9.6.8 为枚举类型创建仓

枚举类型会自动为每个枚举值创建 bin。

```systemverilog
typedef enum {INIT, DECODE, IDLE} fsmstate_e;

fsmstate_e pstate, nstate;                // 当前状态和下一状态

covergroup cg_fsm;
    coverpoint pstate;                    // 自动生成 INIT/DECODE/IDLE 的 bin
endgroup
```

`auto_bin_max` 对枚举类型通常不起作用，因为枚举的值域已经由枚举值确定。

---

### 9.6.9 翻转覆盖率

覆盖点不仅可以统计值是否出现，也可以统计值的转换。

```systemverilog
covergroup CoverPort;
    coverpoint port {
        bins t1 = (0 => 1), (0 => 2), (0 => 3); // 统计 0 到 1/2/3 的跳转
    }
endgroup
```

把采样值连起来，还可以描述下面这些相邻采样之间的变化。

| 写法 | 含义 |
|------|------|
| `(1,2 => 3,4)` | 1/2 到 3/4 的所有组合转换 |
| `(0 => 1 => 2)` | 连续三次采样必须依次为 0、1、2 |
| `(0 => 1[*3] => 2)` | 1 连续重复 3 次 |
| `(0 => 1[*3:5] => 2)` | 1 连续重复 3 到 5 次 |

上面的 t1 把三种转移放进同一个仓，出现其中任意一种就能命中。要分别确认三条路径都走过，可以为它们各写一个独立的转移仓。相邻两次采样之间若有十拍空闲，报告里仍可能算一次连续转移。

---

### 9.6.10 在状态和翻转中使用通配符

`wildcard` 把模式里的 X、Z 和 `?` 当作通配位。例如只按端口的奇偶性分组时，保留最低位，高两位都可以取 0 或 1。

```systemverilog
bit [2:0] port;

covergroup CoverPort;
    coverpoint port {
        wildcard bins even = {3'b??0};    // 所有最低位为 0 的值
        wildcard bins odd  = {3'b??1};    // 所有最低位为 1 的值
    }
endgroup
```

---

### 9.6.11 忽略数值

如果当前配置只启用端口 0～5，可以把 6、7 从覆盖目标中排除。`ignore_bins` 不会因为采到了 6、7 而报错。

```systemverilog
bit [2:0] low_ports_0_5;

covergroup CoverPort;
    coverpoint low_ports_0_5 {
        ignore_bins hi = {[6:7]};         // 6、7 不计入覆盖率
    }
endgroup
```

### 9.6.12 不合法的仓

如果 6、7 表示规格明确禁止的端口，则可以改用下面的定义。

```systemverilog
covergroup CoverPort;
    coverpoint low_ports_0_5 {
        illegal_bins hi = {[6:7]};        // 6、7 出现时报错
    }
endgroup
```

| 写法 | 作用 |
|------|------|
| `ignore_bins` | 合法但不关心，不参与覆盖率 |
| `illegal_bins` | 不应该出现，出现要报错 |

---

### 9.6.13 状态机的覆盖率

代码覆盖工具可以提取 RTL 里的状态和跳转路径。若规格还要求“超时之后从等待态回到空闲态”，就把超时条件和状态转换一起观察。单独一次 WAIT 到 IDLE 的转移也可能来自正常完成，无法区分两种原因。

| 方法 | 优点 | 风险 |
|------|------|------|
| 手工 covergroup | 可以只关注关键状态 | 设计改动后容易漏改 |
| 工具 FSM 覆盖 | 自动提取状态和转移 | 只反映代码实现，不代表验证计划完整 |

---

## 9.7 交叉覆盖率

### 9.7.1 基本的交叉覆盖率的例子

交叉覆盖率用于同时统计多个覆盖点的组合。

```systemverilog
class Transaction;
    rand bit [3:0] kind;                  // 16 种事务类型
    rand bit [2:0] port;                  // 8 种端口
endclass

Transaction tr;

covergroup CovPort;
    kind: coverpoint tr.kind;             // 给 coverpoint 起标签
    port: coverpoint tr.port;
    cross kind, port;                     // 创建 kind x port 的组合覆盖
endgroup
```

如果 `kind` 有 16 个 bin，`port` 有 8 个 bin，cross 会产生 16 x 8 = 128 个交叉 bin。

> **注意**：cross 很容易产生大量 bin，定义前要确认这些组合真的有验证价值。

---

### 9.7.2 对交叉覆盖仓进行标号

交叉覆盖会使用覆盖点中已有的 bin 名称，提高报告可读性。

```systemverilog
covergroup CovPortKind;
    port: coverpoint tr.port {
        bins port[] = {[0:$]};            // 每个端口单独一个 bin
    }

    kind: coverpoint tr.kind {
        bins zero = {0};
        bins lo   = {[1:3]};              // 多个 kind 合并到一个 bin
        bins hi[] = {[8:$]};
        bins misc = default;
    }

    cross kind, port;                     // cross 报告会带上 zero/lo/hi 等名字
endgroup
```

合并 bin 后，交叉 bin 数也会减少，但覆盖率含义会变粗。

---

### 9.7.3 排除掉部分交叉覆盖仓

`binsof` 选中一个覆盖点或仓，`intersect` 再限定与给定取值范围有交集的仓。对于确认在当前配置下不适用的组合，可以定义交叉项的 `ignore_bins`。

```systemverilog
covergroup CovPort;
    port: coverpoint tr.port {
        bins port[] = {[0:$]};
    }

    kind: coverpoint tr.kind {
        bins zero = {0};
        bins lo   = {[1:3]};
        bins hi[] = {[8:$]};
        bins misc = default;
    }

    cross kind, port {
        ignore_bins hi =
            binsof(port) intersect {7};   // 忽略所有 port==7 的组合

        ignore_bins md =
            binsof(port) intersect {0} &&
            binsof(kind) intersect {[9:11]}; // 忽略 port==0 且 kind 为 9..11

        ignore_bins lo =
            binsof(kind.lo);              // 使用已命名的 kind.lo 仓
    }
endgroup
```

| 语法 | 含义 |
|------|------|
| `binsof(cp)` | 选择某个覆盖点的 bin |
| `intersect {range}` | 只取与指定范围相交的值 |
| `&&` | 组合多个条件 |
| `binsof(kind.lo)` | 引用已命名 bin |

---

### 9.7.4 从总体覆盖率的度量中排除掉部分覆盖点

一个 covergroup 的总体覆盖率会综合 coverpoint 和 cross。可以用权重控制它们对总体的贡献。

```systemverilog
covergroup CovPort;
    kind: coverpoint tr.kind {
        bins zero = {0};
        bins lo   = {[1:3]};
        option.weight = 5;                // kind 在总覆盖率中权重为 5
    }

    port: coverpoint tr.port {
        bins port[] = {[0:$]};
        option.weight = 0;                // 只用于 cross，本身不计入总分
    }

    cross kind, port {
        option.weight = 10;               // 更重视组合覆盖
    }
endgroup
```

---

### 9.7.6 交叉覆盖的替代方式

如果 cross 语法太复杂，可以把多个变量拼接成一个 coverpoint。

```systemverilog
covergroup CrossManual;
    ab: coverpoint {tr.a, tr.b} {
        bins a0b0 = {2'b00};              // a=0, b=0
        bins a1b0 = {2'b10};              // a=1, b=0
        wildcard bins b1 = {2'b?1};       // b=1，不关心 a
    }
endgroup
```

| 方法 | 适合场景 |
|------|----------|
| 普通 `cross` | 组合比较自然，bin 数可控 |
| `binsof/intersect` | 需要精确忽略部分组合 |
| 拼接 coverpoint | 组合规则少，想写得更直观 |

---

## 9.8 通用的覆盖组

### 9.8.1 通过数值传递覆盖组参数

covergroup 可以带参数，让同一份定义复用到不同范围。

```systemverilog
bit [2:0] port;                           // 0 到 7

covergroup CoverPort(input int mid);
    coverpoint port {
        bins lo = {[0:mid-1]};            // 低区间
        bins hi = {[mid:$]};              // 高区间
    }
endgroup

CoverPort cp;

initial begin
    cp = new(5);                          // lo=0..4, hi=5..7
end
```

这里 `mid` 只是在构造覆盖组时传入的值。

---

### 9.8.2 通过引用传递覆盖组参数

如果希望 covergroup 在仿真过程中持续采样某个变量，要用 `ref`。

```systemverilog
bit [2:0] port_a, port_b;

covergroup CoverPort(ref bit [2:0] port, input int mid);
    coverpoint port {
        bins lo = {[0:mid-1]};
        bins hi = {[mid:$]};
    }
endgroup

CoverPort cpa, cpb;

initial begin
    cpa = new(port_a, 4);                  // 采样 port_a，分界点 4
    cpb = new(port_b, 2);                  // 采样 port_b，分界点 2
end
```

> **注意**：covergroup 参数方向遵循就近缺省。如果前一个参数是 `ref`，后一个没写方向也可能被当成 `ref`，常量就不能传入。

---

## 9.9 覆盖选项

### 9.9.1 单个实例的覆盖率

两个端口共用同一个覆盖组定义。端口 A 只发短包，端口 B 只发长包，若把命中信息合在一起看，可能看不出每个端口各缺了一种长度。需要分别验收时，给每个端口建立实例并保留实例统计。

```systemverilog
covergroup PacketLen with function sample(int len);
    option.per_instance = 1;
    lengths: coverpoint len {
        option.at_least = 3;
        bins short_pkt = {[1:64]};
        bins long_pkt  = {[65:1518]};
    }
endgroup
```

### 9.9.3 覆盖阈值

这段代码给 lengths 设置了 `option.at_least = 3`。假设短包出现 80 次，长包只出现 2 次。两个仓都见过样本，但只有短包达到门槛，按这两个等权仓计算，覆盖率是 50%。再来一个长包，第二个仓才达标。

### 9.9.5 覆盖率目标

`option.goal` 规定目标百分比，`option.weight` 决定汇总时该项占多大比重。若某项要求每个端口都测到最长包，先去看各实例的实际命中记录。只调低目标值，原先缺失的测试仍然没有执行。

---

## 9.10 覆盖率数据的分析

遇到空仓，先拿一条有代表性的波形核对采样条件。若已经出现目标操作，就查触发时机、位宽和分组边界。若没有发生，再回到激励和约束。

| 报告现象 | 判断 |
|----------|------|
| 覆盖率持续增长 | 继续跑更多种子 |
| 某些 bin 一直 0 | 约束可能到不了目标区域 |
| 某些 bin 只命中一次 | 激励概率太低，可能要引导 |
| 增长完全停滞 | 换约束或定向测试 |

---

**为什么中间的长度总比两端更常见？**

两个随机变量相加得到的长度，分布不一定均匀，类似两个骰子点数和中间值概率更大。

```systemverilog
class Transaction;
    rand bit [2:0] hdr_len;
    rand bit [3:0] payload_len;
    rand bit [4:0] len;

    constraint length {
        len == hdr_len + payload_len;     // len 被两个变量共同决定
    }
endclass
```

如果想让 `len` 更均匀，可以先求解 `len`。

```systemverilog
constraint length {
    len == hdr_len + payload_len;
    solve len before hdr_len, payload_len; // 先决定 len，再决定两个组成部分
}
```

这里用 `solve before` 控制分布。先让求解器选择 `len`，再选择能满足 `len == hdr_len + payload_len` 的 `hdr_len` 和 `payload_len`。

| 写法 | 随机分布倾向 |
|------|--------------|
| 只有 `len == hdr_len + payload_len` | `hdr_len`/`payload_len` 的组合更自然，中间 `len` 更容易出现 |
| 加 `solve len before hdr_len, payload_len` | 先选择 `len`，让 `len` 的分布更接近均匀 |

例如 `len=0` 只有 `0+0` 一种组合，`len=7` 却有 `0+7`、`1+6` 一直到 `7+0` 共 8 种。先在可行长度中选择 `len`，两端的长度就有更多机会出现。

要判断是否真的改善，可以在相同的事务数下比较修改前后的长度分布，然后再看剩余空仓。

---

## 9.11 在仿真过程中进行覆盖率统计

SystemVerilog 支持在仿真过程中查询覆盖率。

| 函数 | 作用 |
|------|------|
| `$get_coverage()` | 查询所有覆盖组的总覆盖率 |
| `CoverGroup::get_coverage()` | 查询某个覆盖组类型的覆盖率 |
| `cg_inst.get_coverage()` | 通过实例查询所属类型的覆盖率 |
| `cg_inst.get_inst_coverage()` | 查询单个实例覆盖率 |

```systemverilog
initial begin
    repeat (10000) begin
        run_one_transaction();

        if ($get_coverage() >= 95.0) begin // 全局覆盖率达到 95%
            $display("coverage target reached");
            break;
        end
    end
end
```

整体进度适合在仿真过程中观察趋势。若这次测试专门验证八个端口，结束条件还要看这八个端口对应的覆盖项，并等已经发出的事务全部完成比对。
