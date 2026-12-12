# SystemVerilog 第4章 连接设计和测试平台

## 4.1 将测试平台和设计分开

### 4.1.1 测试平台和DUT之间的通信

| 部分 | 作用 |
|------|------|
| DUT | 实现设计功能 |
| Testbench | 产生激励、检查输出、模拟外部环境 |
| Top | 例化 DUT、testbench、interface、clock |

### 4.1.2 与端口的通信

下面把仲裁逻辑简化成一拍寄存，只发一路请求。各节的代码展示同一设计的不同接法，重复出现的模块名代表替代版本。

```systemverilog
// DUT
module arb_port(output logic [1:0] grant,
                input  logic [1:0] request,
                input  logic rst, clk);
    always_ff @(posedge clk or posedge rst) begin
        if (rst) grant <= 2'b00;
        else     grant <= request;
    end
endmodule

// Testbench
module test(input  logic [1:0] grant,
            output logic [1:0] request,
            output logic rst,
            input  logic clk);
    initial begin
        rst <= 1; request <= 0;
        @(posedge clk); rst <= 0; request <= 2'b01;
        repeat (2) @(posedge clk);
        if (grant !== 2'b01) $error("Bad grant");
        $finish;
    end
endmodule

// Top — 每个信号都要手动连接
module top;
    logic [1:0] grant, request;
    logic rst;
    bit clk;
    always #5 clk = ~clk;
    arb_port u_arb(grant, request, rst, clk);
    test     u_tb (grant, request, rst, clk);
endmodule
```

对照三个端口列表，request、grant 和 rst 在三处重复出现。若把仲裁器扩展到四路，三处声明都要同步改动。接口可以把这组属于同一个协议的信号集中起来。

---

## 4.2 接口

### 4.2.1 使用接口来简化连接

先把信号放到 `arb_if`，再让设计和测试共用顶层创建的那个实例。观察下面的 top，与前一版相比，设计和测试现在各接一个接口。

```systemverilog
interface arb_if(input bit clk);
    logic [1:0] grant, request;
    logic rst;
endinterface

// DUT 使用接口
module arb(arb_if arbif);
    always_ff @(posedge arbif.clk or posedge arbif.rst) begin
        if (arbif.rst) arbif.grant <= 2'b00;
        else           arbif.grant <= arbif.request;
    end
endmodule

// Testbench 使用接口
module test(arb_if arbif);
    initial begin
        arbif.rst <= 1; arbif.request <= 0;
        @(posedge arbif.clk); arbif.rst <= 0; arbif.request <= 2'b01;
        repeat (2) @(posedge arbif.clk);
        if (arbif.grant !== 2'b01) $error("Bad grant");
        $finish;
    end
endmodule

// Top — 连线大幅简化
module top;
    bit clk;
    always #5 clk = ~clk;
    arb_if arbif(clk);   // 例化接口
    arb  u_arb(arbif);   // 传入接口
    test u_tb (arbif);
endmodule
```

### 4.2.2 连接接口和端口

如果仲裁器沿用旧的 Verilog 端口，顶层可以把接口里的信号逐一接回原端口。测试程序一侧仍然只接一个接口。

```systemverilog
module top;
    bit clk;
    always #5 clk = ~clk;
    arb_if arbif(clk);
    // .port(ifc.signal) 逐信号连接
    arb_port u_arb(.grant(arbif.grant), .request(arbif.request),
                   .rst(arbif.rst), .clk(arbif.clk));
    test u_tb(arbif);
endmodule
```

### 4.2.3 使用modport将接口中的信号分组

```systemverilog
interface arb_if(input bit clk);
    logic [1:0] grant, request;
    logic rst;

    modport DUT(input request, rst, clk, output grant);
    modport TEST(output request, rst, input grant, clk);
    modport MONITOR(input request, grant, rst, clk);
endinterface

// 各模块端口的写法
// module arb    (arb_if.DUT arbif);
// module test   (arb_if.TEST arbif);
// module monitor(arb_if.MONITOR arbif);
```

| modport | 面向对象 | 信号方向 |
|---------|---------|---------|
| DUT | 设计模块 | request/rst 输入，grant 输出 |
| TEST | 测试平台 | request/rst 输出，grant 输入 |
| MONITOR | 监视器 | 所有信号只读 |

同一个 request，测试端要写，设计端要读，监视器只观察。读 modport 时先把自己放到使用这个端口的模块里，再看 input 和 output 的含义。

### 4.2.5 创建接口监视模块

仲裁器收到请求后过了多久才授权？可以让监视模块通过只读的 `MONITOR` 视图记录两个上升沿的时刻。这里假设一次请求对应一次新的授权上升沿，两次请求之间不会重叠。

```systemverilog
module monitor(arb_if.MONITOR arbif);   // 用 modport 指定只读视角
    always @(posedge arbif.request[0]) begin   // 监测 request 拉高
        $display("@%0t request[0] asserted", $time);
        @(posedge arbif.grant[0]);             // 再等 grant 拉高
        $display("@%0t grant[0] asserted", $time);
    end
endmodule
```

### 4.2.6 接口的优缺点

接口能把端口声明、时序和协议检查放到一起。遇到只有一根复位线的简单连接，直接传端口也很清楚。接口更适合 request、grant 这样经常成组出现、又要被多处使用的信号。

---

## 4.3 激励时序

即使线全接对，如果测试端和 DUT 都在上升沿用阻塞语句读写 request，DUT 可能看到更新前的值，也可能看到新值。可以在接口里给这一组同步信号规定统一的采样和驱动时间。

### 4.3.1 使用时钟块控制同步信号的时序

```systemverilog
interface arb_if(input bit clk);
    logic [1:0] grant, request;
    logic rst;

    clocking cb @(posedge clk);
        default input #1step output #0;
        output request;
        input  grant;      // TB 采样
    endclocking

    modport TEST(clocking cb, output rst);
    modport DUT(input request, rst, clk, output grant);
    modport MONITOR(input request, grant, rst, clk);
endinterface
```

```systemverilog
program automatic test(arb_if.TEST bus);
    initial begin
        bus.rst = 1;
        @bus.cb;
        bus.rst = 0;
        bus.cb.request <= 2'b01;
        @bus.cb;
        bus.cb.request <= 2'b00;
        @bus.cb;
        if (bus.cb.grant !== 2'b01) $error("Expected grant 01");
    end
endprogram
```

这里沿用前面寄存一拍的设计。先标出设计在每个沿采到了什么，再看测试端读到什么。

```text
上升沿                   T1        T2        T3
DUT 采到的请求          复位       01        00
DUT 在沿后更新的授权     00         01        00
测试端沿前采样的授权      -         00        01
```

在 T1 的时钟事件之后驱动请求，DUT 在 T2 接收并安排更新 grant。时钟块输入默认取沿前值，因此到 T3 才能通过 `bus.cb.grant` 看到 01。

### 4.3.2 接口中的logic和wire对比

| 类型 | 特点 | 使用建议 |
|------|------|---------|
| `logic` | 可过程赋值，单驱动更安全 | interface 中常用 |
| `wire` | 需要连续赋值，适合多驱动网络 | 多驱动或三态总线使用 |

例如 request 只由测试端写入，可以用 logic。若换成需要两端轮流驱动的共享数据总线，定义线网，再约定哪一端应当释放它。

### 4.3.3 Verilog的时序问题

两个 `always @(posedge clk)` 在同一时刻被唤醒时，代码在文件中的先后顺序无法规定它们谁先执行。给其中一端加 `#0` 只是把语句推到同一时间槽中另一个区域，DUT 的非阻塞赋值可能还没更新。

### 4.3.4 测试平台—设计间的竞争状态

教材举了一个存储器的例子。如果测试端先拉高 start，存储器马上醒来读地址，而测试端随后才给出 addr 和 data，这次操作就可能用到上一笔的数据。把地址、控制和数据按同一套时序准备好，再让接收端采样，才能避免这种偶发错误。

教材还用 `program` 解释仿真调度。普通模块里的时钟过程通常在 Active 区执行，非阻塞赋值在 NBA 区更新，program 中的过程在 Reactive 区运行。使用类来写测试平台时，同样需要看启动它的上下文和访问接口的时刻。

### 4.3.7 指定设计和测试平台之间的延时

时钟块默认的 `input #1step` 表示采样紧靠时钟事件之前的值。`output #0` 安排在当前时钟事件之后驱动。假设时钟沿在 10 ns，接口规定提前 1 ns 采样，写 `input #1ns` 读到的是 9 ns 的值。若信号在 9.5 ns 翻转，两种采样结果就会不同。

---

## 4.4 接口的驱动和采样

### 4.4.1 接口同步

要等下一个采样点，用 `@bus.cb`。要等授权值变成 1，则要分清是等它从 0 变到 1，还是只关心当前已经为 1。后一种情况下，`wait` 的条件若已经成立，就会立即返回。

```systemverilog
// 以下是独立的等待写法
@bus.cb;                       // 等下一个时钟块事件
repeat (3) @bus.cb;            // 等三个时钟块事件
@(posedge bus.cb.grant[0]);    // 等采样到的第 0 位出现上升沿
wait (bus.cb.grant == 2'b01);  // 若当前条件已满足，就直接继续
```

### 4.4.2 接口信号采样

读 `bus.cb.grant`，拿到的是时钟块在指定时刻保存的值。两次采样之间底层信号即使发生变化，这个采样值也会保持到下一次采样。

```systemverilog
if (bus.cb.grant !== 2'b01)
    $display("ERROR");
```

### 4.4.3 接口信号驱动

上面 TEST 这个 modport 通过 cb 暴露 request，所以测试程序沿着 `bus.cb.request` 驱动。

```systemverilog
bus.cb.request <= 2'b01;   // 正确：通过 cb 驱动
```

### 4.4.4 通过时钟块驱动接口信号

```systemverilog
@bus.cb;
bus.cb.request <= 2'b01;
repeat (2) @bus.cb;
bus.cb.request <= 2'b00;
```

两次赋值相隔两个时钟事件。若在两次事件之间对同一时钟块输出连续安排多个值，就不能指望接收端在一个采样沿看到中间每个变化。

### 4.4.5 接口中的双向信号

同一组数据线有时由测试端写，有时由 DUT 返回数据。轮到 DUT 驱动时，测试端要把自己的驱动值置为高阻 `Z`。切回写操作前，也要确保 DUT 已经释放这组线。

```systemverilog
interface master_if(input bit clk);
    wire [7:0] data;             // 双向信号用 wire
    clocking cb @(posedge clk);
        inout data;
    endclocking
    modport TEST(clocking cb);
endinterface

program automatic test(master_if.TEST bus);
    initial begin
        bus.cb.data <= 'z;       // 三态释放
        @bus.cb;
        $displayh(bus.cb.data);  // 读总线
        @bus.cb;
        bus.cb.data <= 8'h5a;    // 驱动总线
        @bus.cb;
        bus.cb.data <= 'z;       // 释放
    end
endprogram
```

### 4.4.6 为什么在程序（program）中不允许使用always块

`program` 中的测试过程有明确的结束时刻，语言不允许在其中声明 `always`。需要持续观察时，可以在单独的监视模块中写循环。若在 program 中使用 `initial forever`，还要有主动结束这条线程或测试的方式。

### 4.4.7 时钟发生器

教材把时钟发生器放在顶层 module。设计和接口都从顶层拿同一个时钟，测试端通过 `@bus.cb` 与它同步。

---

## 4.5 将这些模块都连接起来

回到开头的例子。现在把接口、带有时钟块的测试程序和监视模块连在一起。DUT 用 4.2 节里的简化逻辑，接口采用 4.3 节带 cb 的版本。

```systemverilog
module top;
    bit clk;
    always #5 clk = ~clk;    // 产生时钟（周期 10）

    arb_if arbif(clk);       // 例化 interface
    arb     u_arb(arbif);    // 连 DUT
    test    u_tb (arbif);    // 连 testbench（program）
    monitor u_mon(arbif);    // 连 monitor
endmodule
```

### 4.5.1 端口列表中的接口必须连接

`arb_if arbif(clk)` 创建了真正的接口实例。DUT、测试程序、监视模块都要接到这个实例。普通端口有时能留空，接口端口在展开时必须有匹配的接口。若使用 `.*` 按名连接，实例名和端口名也要能对应。

---

## 4.6 顶层作用域

在 module、interface、package 等结构之外声明的类型和函数，属于编译单元作用域 `$unit`。两个文件是不是同一个编译单元，会受到编译方式的影响。若好几个模块都要用同一个超时值，可以把它放进 package。

```systemverilog
package timing_pkg;
    parameter int TIMEOUT_CYCLES = 1000;
endpackage
```

在测试里写 `repeat (timing_pkg::TIMEOUT_CYCLES) @bus.cb;` 就能按周期等待。需要直接定位实例时，可用 `$root.top.arbif.grant` 表示从设计根开始的层次路径。顶层名改变后，这条路径也得相应修改。

---

## 4.7 程序——模块交互

测试程序可以通过接口发起一次正常的读写，也可以通过层次路径直接调用设计内部任务。后者常用来预装存储器内容，正式验证读写协议时还需经过真实接口。

```systemverilog
module mem_model;
    logic [7:0] mem[256];

    task backdoor_write(input int addr, input byte data);
        mem[addr] = data;
    endtask
endmodule

program automatic test;
    initial begin
        $root.top.u_mem.backdoor_write(8'h10, 8'h5a);  // 后门写入
    end
endprogram
```

| 场景 | 推荐方式 |
|------|---------|
| 初始化大存储器 | 后门写入 |
| 查询 DUT 内部状态 | module function 封装读取 |
| 避免误解内部编码 | 不直接读裸信号，用 function 返回抽象结果 |
| 正常协议验证 | 走前门接口，不要只用后门 |

---

## 4.8 SystemVerilog断言

### 4.8.1 立即断言（Immediate Assertion）

立即断言在执行到这条语句时判断表达式。例如已知此时应该授权第 0 路，可以直接写 `assert (bus.cb.grant == 2'b01);`。条件为 0、X 或 Z 都算失败。

### 4.8.2 定制断言行为

```systemverilog
a1: assert (bus.cb.grant == 2'b01)
    grant_received++;                    // then：成功时执行
    else $error("Grant not asserted");   // else：失败时执行
```

上例的 `$error` 会报告错误。换一个系统任务就能改变消息的严重程度。

| 函数 | 严重程度 |
|------|---------|
| `$info` | 信息 |
| `$warning` | 警告 |
| `$error` | 错误 |
| `$fatal` | 致命（终止仿真） |

### 4.8.3 并发断言

```systemverilog
interface arb_if(input bit clk);
    logic [1:0] request, grant;
    logic rst;

    property request_2state;
        @(posedge clk) disable iff (rst)
            !$isunknown(request);           // 非复位期间 request 不能 X/Z
    endproperty

    assert_request_2state:
        assert property(request_2state) else $error("request has X/Z");
endinterface
```

只要不在复位，断言就会在每个时钟上升沿检查 request 有没有未知值。若还想检查开头那段简化逻辑，可以把下面的断言放在接口中。

```systemverilog
a_grant: assert property (
    @(posedge clk) disable iff (rst)
    request == 2'b01 |=> grant == 2'b01
);
```

`|=>` 从前件匹配后的下一拍开始检查，`|->` 则从前件匹配结束的那一拍开始。这里 grant 由寄存器更新，所以用前者。

---

## 4.9 四端口的ATM路由器

两路仲裁器只有几根线，换成教材里的四端口 ATM 路由器，输入和输出各有四组握手、数据和时钟信号。可以分别定义接收接口 Rx_if 和发送接口 Tx_if，为每个端口各建一个实例。

```text
Rx0 ─┐                ┌─ Tx0
Rx1 ─┤                ├─ Tx1
Rx2 ─┤   ATM 路由器    ├─ Tx2
Rx3 ─┘                └─ Tx3
```

例如从 Rx0 注入一个目的地为 Tx2 的信元。输入监视器记录被接收的信元，四个输出监视器分别观察去向。既要在 Tx2 核对内容，也要确认其他端口没有多出副本。这样扩展端口数时，收发时序仍然写在各自的接口里。

---

## 4.10 ref端口的方向

`ref` 端口引用外部变量。下面的模块对 `x` 加一，连接到它的变量也随之改变。

```systemverilog
module m(ref int x);
    initial x = x + 1;   // 直接修改外部变量
endmodule
```

| 项目 | ref | inout |
|------|-----|-------|
| 对象 | 变量 variable | 线网 net |
| 驱动解析 | 没有 | 根据驱动值和强度解析 |
| 多驱动 | 容易竞争 | 可正确解析 |
| 典型用途 | 共享变量、任务参数 | 双向总线 |

这里比较的是模块端口。`ref` 让模块直接引用外面的变量，两个过程同时写它仍有竞争。任务的 `inout` 形参采用传入、传出时复制值的语义，和双向线网端口的用法不同。

---

## 4.11 仿真的结束

使用 `program` 时，程序中的 `initial` 都执行完就会退出。最后一个 `program` 退出时仿真结束。如果测试平台里只有模块和一个持续翻转的时钟，通常在最后一笔检查完成后调用 `$finish`。结束前可以用 `final` 输出统计。

```systemverilog
program automatic test;
    int errors, warnings;

    initial begin
        // 主测试流程...
    end

    final begin
        $display("Test done with %0d errors and %0d warnings",
                 errors, warnings);
    end
endprogram
```

final 里不能再等待时钟。因此有待返回的响应时，需要在运行中的过程里等齐或报告超时。

---

## 4.12 LC3取指模块的定向测试（directed test）

教材最后把接口用在 LC3 处理器的取指模块上。先选择取指模块驱动地址总线的状态，观察 PC 寄存器。复位值为 `16'h3000`，顺序执行时取 `PC + 1`，分支成立则采用目标地址 taddr。

| 当前 PC | br_taken | taddr | 更新后的 PC | 更新后的 npc |
|---|---|---|---|---|
| 3000 | 0 | 任意 | 3001 | 3002 |
| 3001 | 1 | 3040 | 3040 | 3041 |
| 3040 | 0 | 任意 | 3041 | 3042 |

先跑一拍顺序取指，再让分支跳到 3040，最后撤掉分支。第三行能验证取指是否真的从目标地址继续。表里列的是寄存器更新后的值，测试平台若在沿前采样，需要等下一个采样沿再比较。
