# UVM实战 第4章 UVM中的TLM1.0通信

## 4.1 TLM1.0

### 4.1.1 验证平台内部的通信

假设 monitor 收到一帧，最直接的办法是把它存到 scoreboard 的一个变量里。

```systemverilog
class my_monitor extends uvm_monitor;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    my_scoreboard scb;            // 需要事先取得 scoreboard 的句柄
    task send(packet tr);
        scb.received_tr = tr;
    endtask
endclass
```

问题在第二帧到来时出现了。如果 scoreboard 还没取走第一帧，第二次赋值就把第一帧覆盖了。改成队列可以防止覆盖，但 monitor 还得知道 scoreboard 里面用哪个队列、调用哪个方法。

TLM 把双方的约定放在端口上。只要两边约好传什么类型的报文、支持哪些操作，接收者就可以自己决定如何保存和处理。

---

### 4.1.2 TLM的定义

TLM 是 Transaction Level Modeling，中文常译作“事务级建模”。比如把一帧以太网报文当成一个对象来传，驱动和采样时的时钟、引脚电平留给 driver 和 monitor 处理。

| 抽象层级 | 传递内容 | 典型位置 |
|----------|----------|----------|
| 信号级 | data、valid、ready 等信号 | driver/monitor 与 DUT |
| transaction 级 | packet、bus_item、reg_item | UVM component 之间 |

UVM 支持 TLM1.0 和 TLM2.0，本章讨论 TLM1.0。

**put 操作**

发起者 A 把 transaction 发送给目标 B。

```text
控制流：A(PORT) ------调用------> B(EXPORT/IMP)
数据流：A ----------------------> B
```

**get 操作**

发起者 A 主动向目标 B 索取 transaction。

```text
控制流：A(PORT) ------调用------> B(EXPORT/IMP)
数据流：A <---------------------- B
```

虽然数据从 B 流向 A，但发起调用的仍是 A，所以 A 使用 PORT。

**transport 操作**

发起者先发送 request，再取得 response。

```text
A(PORT) --request--> B(IMP)
A(PORT) <--response-- B(IMP)
```

transport 可理解为一次 request-response 操作。

**PORT/EXPORT 描述控制流**

下表列出三种操作的调用方向和数据方向。

| 操作 | 发起者 | 发起端 | transaction 方向 |
|------|--------|--------|------------------|
| put | 调用 put 的一方 | PORT | PORT -> 目标 |
| get | 调用 get 的一方 | PORT | 目标 -> PORT |
| transport | 调用 transport 的一方 | PORT | 先去后回 |

---

### 4.1.3 UVM中的PORT与EXPORT

端口名称由“阻塞性质 + 操作 + 角色”组成。

```text
uvm_<blocking/nonblocking>_<put/get/...>_<port/export/imp>
```

例如 `uvm_blocking_get_port #(packet) p;` 表示调用者可以通过 `p.get(tr)` 取得一个 packet。没有数据时，调用它的进程可以停在这句上。改成 `uvm_nonblocking_get_port`，调用者要用 `try_get`，返回值说明这次有没有拿到。

在另一侧，相应的 `uvm_blocking_get_export #(packet)` 可以把接口从子组件引到父组件。端口名字里不带 blocking 或 nonblocking 的组合类型通常支持两组操作。

**端口类型的能力**

| 名称 | 支持接口 |
|------|----------|
| blocking_put | put |
| nonblocking_put | try_put、can_put |
| put | put、try_put、can_put |
| blocking_get | get |
| nonblocking_get | try_get、can_get |
| get | get、try_get、can_get |
| blocking_peek | peek |
| nonblocking_peek | try_peek、can_peek |
| blocking_transport | transport |
| nonblocking_transport | nb_transport |

端口一旦选择，就只能执行它定义的操作。需要另一类操作时，应增加匹配端口。

---

## 4.2 UVM中各种端口的互连

### 4.2.1 PORT与EXPORT的连接

两个同级组件之间，调用方的 PORT 连接到提供方的 EXPORT。

```systemverilog
A_port.connect(B_export);        // 正确：PORT 主动连 EXPORT
// B_export.connect(A_port);     // 错误方向
```

`A_port.connect(B_export)` 表示 A 请求使用 B 提供的接口。即使用 `get` 从 B 拿数据，这条语句也照样写。

**创建端口**

声明端口只得到一个句柄。可以在构造函数或 `build_phase` 中创建它，在 `connect_phase` 进行连接。下面几个例子传递的都是同一种 `packet`。先用一个字节来表示内容，发送时可以随机生成，接收时可以复制和打印。

```systemverilog
class packet extends uvm_sequence_item;
    rand bit [7:0] data;

    `uvm_object_utils_begin(packet)
        `uvm_field_int(data, UVM_ALL_ON)
    `uvm_object_utils_end

    function new(string name = "packet");
        super.new(name);
    endfunction
endclass
```

在发送组件中，`out_port` 用来调用接收方的 `put`。

```systemverilog
class producer extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_blocking_put_port #(packet) out_port;  // 声明

    `uvm_component_utils(producer)

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        out_port = new("out_port", this);
    endfunction
    extern virtual task main_phase(uvm_phase phase);
endclass
```

EXPORT 也要创建。遇到 `connect` 空句柄错误，先检查连接两侧是否都执行了 `new`。

**min_size 与 max_size**

上面的 `uvm_blocking_put_port` 默认要求恰好连到一个实现。如果允许连到一个或两个实现，可以在创建时指定范围。

```systemverilog
out_port = new(
    "out_port",
    this,
    1,                            // min：至少连接 1 个下游
    2                             // max：最多连接 2 个下游
);
```

`min_size` 和 `max_size` 规定的是最终能解析到多少个接口实现。把普通 put 端口的最大连接数改成 2，也不会让一次 `put` 自动广播两份。若需要广播，可以使用 4.3.1 节的 analysis 端口。

---

### 4.2.2 UVM中的IMP

IMP 是 implementation port，是 TLM 调用链的最终实现端。

从发起调用的 PORT 出发，中途可以经过几层转接。在这个例子里，沿着连接一直走到 IMP，就能找到执行 `put` 的组件。

```text
PORT -> IMP                    直连
PORT -> EXPORT -> IMP          中间透传
PORT -> PORT -> EXPORT -> IMP  多层转发
```

**常用 IMP**

```systemverilog
// 第二个参数 IMP 是最终实现 put/get 等方法的 component 类型。
uvm_blocking_put_imp       #(T, IMP);
//                           ↑   ↑
//                      数据类型  实现类
uvm_nonblocking_put_imp    #(T, IMP);
uvm_blocking_get_imp       #(T, IMP);
uvm_nonblocking_get_imp    #(T, IMP);
uvm_blocking_transport_imp #(REQ, RSP, IMP);
uvm_analysis_imp           #(T, IMP);
```

IMP 参数中的 `IMP` 是实现接口方法的 component 类型。

**blocking put 的调用链**

```text
A.port.put(tr)          // A 发起
 -> B.export.put(tr)    // 转发
 -> B.imp.put(tr)       // 到 IMP
 -> B.put(tr)           // 调用 B 的 put 方法
```

IMP 将调用交给组件 B 的 `put()`，具体处理逻辑写在 B 中。

**接收 component**

```systemverilog
class consumer extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_blocking_put_imp #(packet, consumer) in_imp;  // 声明 IMP，指明实现者是 consumer

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        in_imp = new("in_imp", this);                  // new 创建
    endfunction

    task put(packet tr);
        `uvm_info("CONS", "received packet", UVM_LOW)
        tr.print();
    endtask
endclass
```

没有定义匹配的 `put`，编译或展开 IMP 时会报找不到接口方法。

---

### 4.2.3 PORT与IMP的连接

这是最直接的 TLM 连接。

```systemverilog
function void my_env::connect_phase(uvm_phase phase);
    super.connect_phase(phase);

    // 控制流从 producer 的 PORT 指向 consumer 的 IMP。
    // 连接完成后，prod.out_port.put(tr) 最终会调用 cons.put(tr)。
    prod.out_port.connect(cons.in_imp);
endfunction
```

让 producer 连发十个包，每次单独创建一个对象。这里由发送方在最后一次 `put` 返回后撤销 objection，第 5 章再看它如何影响仿真结束时间。

```systemverilog
task producer::main_phase(uvm_phase phase);
    packet tr;

    phase.raise_objection(this);
    repeat (10) begin
        tr = packet::type_id::create("tr");
        if (!tr.randomize()) `uvm_fatal("SRC", "packet randomization failed")
        out_port.put(tr);         // 阻塞：没收到 consumer.put 返回就不继续
    end
    phase.drop_objection(this);
endtask
```

`out_port.put(tr)` 要等接收组件的 `put` 任务返回。接收端可以等待空间，也可以立即入队返回。blocking 表示调用允许等待，实际花几拍取决于方法实现。

**完整的层次化 put 链路**

这个例子中，`packet_source` 发起调用，两个 agent 转发，`packet_sink` 接收事务。

| 角色 | 组件 | 职责 |
|------|------|--------|
| 发起端 | `packet_source` | 调用 `put()` 发送数据 |
| 发送端 agent | `source_agent` | 将内部 PORT 接到对外端口 |
| 接收端 agent | `sink_agent` | 通过 EXPORT 转发调用 |
| 实现端 | `packet_sink` | 实现 `put()` 并将数据存入队列 |

发送方改用 `packet_source`。它生成八个包，仍然只对自己的 `tx_port` 调用 `put`。

```systemverilog
class packet_source extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_blocking_put_port #(packet) tx_port;

    `uvm_component_utils(packet_source)

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        tx_port = new("tx_port", this);        // 端口也要 new
    endfunction

    task main_phase(uvm_phase phase);
        packet tr;
        phase.raise_objection(this);
        repeat (8) begin
            tr = packet::type_id::create("tr");
            if (!tr.randomize()) `uvm_fatal("SRC", "packet randomization failed")
            tx_port.put(tr);                   // 发起调用，沿链传播
        end
        phase.drop_objection(this);
    endtask
endclass
```

**把内部端口引到发送 agent**

```systemverilog
class source_agent extends uvm_agent;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    packet_source src;
    uvm_blocking_put_port #(packet) tx_port;   // agent 自己也开一个 PORT
    `uvm_component_utils(source_agent)
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        src = packet_source::type_id::create("src", this);
        tx_port = new("tx_port", this);
    endfunction
    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase);
        src.tx_port.connect(this.tx_port);     // 内部 PORT → 自己 PORT，透传
    endfunction
endclass
```

**接收 agent 把调用转给内部组件**

```systemverilog
class packet_sink extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_blocking_put_imp #(packet, packet_sink) rx_imp;   // IMP：实现者是 packet_sink
    packet received[$];
    `uvm_component_utils(packet_sink)
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        rx_imp = new("rx_imp", this);
    endfunction
    task put(packet tr);
        packet copy_tr;
        if (!$cast(copy_tr, tr.clone())) `uvm_fatal("SINK", "clone failed")
        received.push_back(copy_tr);
    endtask
endclass

class sink_agent extends uvm_agent;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    packet_sink sink;
    uvm_blocking_put_export #(packet) rx_export;          // EXPORT：转发用
    `uvm_component_utils(sink_agent)
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        sink = packet_sink::type_id::create("sink", this);
        rx_export = new("rx_export", this);
    endfunction
    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase);
        rx_export.connect(sink.rx_imp);                   // EXPORT → 内部 IMP
    endfunction
endclass
```

两个 agent 都已把端口引到外面。环境只需连接这两个端口，内部的 `src` 和 `sink` 各自留在原来的 agent 里。

```systemverilog
class packet_env extends uvm_env;
    `uvm_component_utils(packet_env)
    source_agent src_agt;
    sink_agent   sink_agt;

    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        src_agt  = source_agent::type_id::create("src_agt", this);
        sink_agt = sink_agent::type_id::create("sink_agt", this);
    endfunction

    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase);
        src_agt.tx_port.connect(sink_agt.rx_export);
    endfunction
endclass
```

**`put()` 的调用路径**

```text
src.tx_port → src_agt.tx_port → sink_agt.rx_export → sink.rx_imp → sink.put(tr)
```

仿真结束时，`sink_agt.sink.received` 里应有八个对象。`sink` 每次都调用 `clone()`，因此收到的是独立副本。`packet` 中的字段宏让复制操作也包含 `data`。

---

### 4.2.4 EXPORT与IMP的连接

例子里的 `rx_export.connect(sink.rx_imp)` 把 agent 对外提供的 put 接口交给内部的 sink 实现。外面只需要连接 `rx_export`，内部换一个 sink 也不会改变环境的接线方式。

### 4.2.5 PORT与PORT的连接

发送侧的 `src.tx_port.connect(this.tx_port)` 由子组件的 PORT 接到父组件的 PORT。沿着 `put` 的调用方向看，请求先从发送者出来，再经过它所在的 agent。

### 4.2.6 EXPORT与EXPORT的连接

如果接收端在 agent 与 sink 之间还有一层子环境，外面的 EXPORT 可以继续连接里面的 EXPORT，最终由 IMP 提供方法。

```text
子 PORT → 父 PORT → 对端父 EXPORT → 对端子 EXPORT → IMP
```

读这条链时，可以想象自己在找最终执行的那一行 `received.push_back(copy_tr)`。接线中间每多一层，数据包都不需要跟着复制一次。

### 4.2.7 blocking_get端口的使用

get 中，调用者主动索取数据，因此调用者使用 PORT。

```text
控制流：consumer.PORT ------> producer.IMP
数据流：consumer <----------- producer
```

**数据提供者**

```systemverilog
class producer extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_blocking_get_imp #(packet, producer) get_imp;
    packet queue[$];

    `uvm_component_utils(producer)

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        get_imp = new("get_imp", this);
    endfunction

    task get(output packet tr);
        wait (queue.size() != 0); // blocking get 可以等待
        tr = queue.pop_front();
    endtask
endclass
```

**数据使用者**

```systemverilog
class consumer extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_blocking_get_port #(packet) get_port;

    task main_phase(uvm_phase phase);
        packet tr;
        forever begin
            get_port.get(tr);     // 主动请求下一笔 transaction
            tr.print();
        end
    endtask
endclass
```

**连接**

```systemverilog
cons.get_port.connect(prod.get_imp);
```

用 `get` 时，接收数据的一方持有 PORT 并发起调用，报文沿相反方向返回。

---

### 4.2.9 nonblocking端口的使用

nonblocking 操作必须立即返回，因此接口是 function。

**try_put 与 can_put**

```systemverilog
class producer extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_nonblocking_put_port #(packet) put_port;
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        put_port = new("put_port", this);
    endfunction
    task main_phase(uvm_phase phase);
        packet tr;

        repeat (10) begin
            tr = packet::type_id::create("tr");
            if (!tr.randomize()) `uvm_fatal("SRC", "randomization failed")
            while (!put_port.try_put(tr)) #10;
        end
    endtask
endclass
```

**IMP 实现**

```systemverilog
class consumer extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_nonblocking_put_imp #(packet, consumer) put_imp;
    packet queue[$];
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        put_imp = new("put_imp", this);
    endfunction
    function bit can_put();
        return queue.size() < 4;  // 当前是否还有缓存空间
    endfunction

    function bit try_put(packet tr);
        if (!can_put())
            return 0;

        queue.push_back(tr);
        return 1;
    endfunction
endclass
```

这里的队列最多存四笔，实际使用还要有消费进程取走队首。`can_put` 只能查看当前是否有空位，并不会预留这个位置。两个发送者同时尝试时，仍应以 `try_put` 的返回值为准。

**blocking 与 nonblocking**

| 特性 | blocking | nonblocking |
|------|----------|-------------|
| 接口实现 | task 或兼容函数 | function |
| 可消耗时间 | 可以 | 不可以 |
| 无资源时 | 调用阻塞等待 | 立即返回失败 |
| 重试策略 | 接收方/通道内部 | 调用方负责 |

**nonblocking get 模板**

如果接收方这拍还有别的事要做，可以用 `try_get`。成功就处理这笔数据，失败就先处理别的事，到下一个时钟再试。

```systemverilog
class requester extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_nonblocking_get_port #(packet) get_port;

    task main_phase(uvm_phase phase);
        packet tr;

        forever begin
            if (get_port.can_get()) begin
                if (get_port.try_get(tr))
                    consume(tr);          // 成功取得并消费 transaction
            end
            else begin
                @(posedge vif.clk);       // 当前无数据，调用者自行等待
            end
        end
    endtask
endclass
```

对应的提供端要能回答“现在有数据吗”，也要能在取出数据时报告成功或失败。

```systemverilog
function bit can_get();
    return queue.size() != 0;
endfunction

function bit try_get(output packet tr);
    if (!can_get())
        return 0;

    tr = queue.pop_front();
    return 1;
endfunction
```

**get 与 peek 的实现对照**

```systemverilog
task get(output packet tr);
    wait (queue.size() != 0);
    tr = queue.pop_front();       // 取出并删除队头
endtask

task peek(output packet tr);
    wait (queue.size() != 0);
    tr = queue[0];                // 只查看，队头仍留在队列中
endtask
```

`peek` 留下了队首元素。若这个元素是类对象，返回的是指向它的句柄，修改字段也会改到队列里的对象。想在副本上做修改时，先调用 `clone()`。

**连接合法性速查**

| 起点 | 可连接到 | 能否成为最终终点 |
|------|----------|------------------|
| PORT | PORT、EXPORT、IMP | 否 |
| EXPORT | EXPORT、IMP | 否 |
| IMP | 不向下发起连接 | 是 |

例如，`uvm_blocking_get_port` 需要接收方提供 `get`。能同时提供 `get` 和 `try_get` 的接口也能满足它，只提供 `try_get` 的接口就不行。连接报错时，再核对两端的事务类型、`connect` 的方向，以及端口最终能找到几个实现。

---

## 4.3 UVM中的通信方式

### 4.3.1 UVM中的analysis端口

同一个 monitor 采到一帧，scoreboard 要检查数据，覆盖率收集器也要统计长度。将两个订阅者都连到一个 analysis port，monitor 每收到一帧只调用一次 `ap.write(tr)`。

`write` 是函数，端口会同步调用各订阅者的 `write`，它们都返回后，monitor 才往下执行。整个调用不推进仿真时间。如果有个订阅者想等几拍再处理，就把报文暂存下来，交给另外的任务。

```systemverilog
// 在 monitor 的 build_phase 中创建 ap，采集任务每收完一包就发布一次。
task my_monitor::main_phase(uvm_phase phase);
    packet tr;
    forever begin
        tr = packet::type_id::create("tr");
        collect_one_pkt(tr);
        ap.write(tr);
    end
endtask
```

**用 analysis_imp 接收并采样报文**

```systemverilog
class coverage_collector extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_analysis_imp #(packet, coverage_collector) imp;
    int unsigned packets_seen;
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        imp = new("imp", this);
    endfunction
    function void write(packet tr);
        packets_seen++;
    endfunction
endclass
```

**一对多连接**

```systemverilog
mon.ap.connect(scb.input_imp);   // 连 scoreboard
mon.ap.connect(cov.imp);         // 第二个订阅者负责收集覆盖率
```

`uvm_analysis_port` 可以没有订阅者。若发包日志正常、接收数一直是零，可以在连接解析后查 `mon.ap.size()`，看它实际连到了几个实现。

**订阅者拿到的是同一个句柄。** 假如先执行的 scoreboard 把 `tr.data` 清成 0，下一位订阅者就可能看到被改过的数据。因此把收到的对象当作只读数据。要修改时先复制，发布者也别把已经发出的对象拿回来填下一包。

### 4.3.2 一个component内有多个IMP

计分板同时接收模型给出的期望值（expected）和输出 monitor 采到的实际值（actual）。两边发来的对象都是 `packet`，怎么知道某次 `write` 应该把包存到哪一边？

若两个端口都使用普通的 `uvm_analysis_imp`，它们都会调用同一个 `write`。模型和 monitor 传过来的又都是 packet，单看参数无法区分来源。教材用带后缀的宏生成两个 IMP 类型，让一个调用 `write_expected`，另一个调用 `write_actual`。

下面的写法假设期望包先到、实际包按同样的顺序返回。两个宏在类外声明一次即可。

```systemverilog
`uvm_analysis_imp_decl(_expected)     // 宏：生成"期望输入口"类型
`uvm_analysis_imp_decl(_actual)       // 宏：生成"实际输入口"类型

class my_scoreboard extends uvm_scoreboard;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_analysis_imp_expected #(packet, my_scoreboard) exp_imp;   // 期望输入口
    uvm_analysis_imp_actual   #(packet, my_scoreboard) act_imp;   // 实际输入口
    packet expected_q[$];
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        exp_imp = new("exp_imp", this);
        act_imp = new("act_imp", this);
    endfunction
    function void write_expected(packet tr);   // 期望来了：入队（先复制防被改）
        packet copy_tr;
        if (!$cast(copy_tr, tr.clone())) `uvm_fatal("SCB", "clone failed")
        expected_q.push_back(copy_tr);
    endfunction

    function void write_actual(packet tr);     // 实际来了：取队头期望来比
        packet expected;
        if (expected_q.size() == 0) begin
            `uvm_error("SCB", "unexpected actual packet")   // 实际先到 = 有异常
            return;
        end
        expected = expected_q.pop_front();
        if (!tr.compare(expected))
            `uvm_error("SCB", "actual packet differs from expected")
    endfunction
endclass
```

在 env 中，把模型和 monitor 分别接到对应的 IMP。

```systemverilog
mdl.ap.connect(scb.exp_imp);
o_agt.ap.connect(scb.act_imp);     // 实际路
```

若模型需要花时间，实际包可能先到。此时看到空队列就报错会误判，`write_actual` 里又不能等待。可以先把它保存下来，等两边都有数据再比较。

### 4.3.3 使用FIFO通信

两路各有一个 FIFO，就不必约定谁先到。monitor 通过 `analysis_export` 写入，scoreboard 从另一端的 `blocking_get_export` 取出。

```text
monitor.analysis_port
        |
        v
FIFO.analysis_export -> FIFO buffer -> FIFO.blocking_get_export
                                             |
                                             v
                                scoreboard.blocking_get_port
```

**在 env 中创建 FIFO，在 scoreboard 中创建 get 端口**

在 env 中给期望包和实际包各创建一个 FIFO。

```systemverilog
uvm_tlm_analysis_fifo #(packet) exp_fifo;
uvm_tlm_analysis_fifo #(packet) act_fifo;
// build_phase 里 new("exp_fifo", this) / new("act_fifo", this)
```

scoreboard 中的两个获取端口也要在使用前分别创建。

```systemverilog
uvm_blocking_get_port #(packet) exp_port;
uvm_blocking_get_port #(packet) act_port;
```

**连接写端和读端**

```systemverilog
mdl.ap.connect(exp_fifo.analysis_export);           // 模型写入期望包
scb.exp_port.connect(exp_fifo.blocking_get_export); // 计分板取出期望包

o_agt.ap.connect(act_fifo.analysis_export);
scb.act_port.connect(act_fifo.blocking_get_export);
```

**按到达顺序逐包比对**

```systemverilog
forever begin
    exp_port.get(expected);
    act_port.get(actual);
    if (!actual.compare(expected))
        `uvm_error("SCB", "compare failed")   // 比较
end
```

例如，实际包 A 在第 8 拍到，期望包 A 在第 12 拍到。第 8 拍时，比较线程还停在 `exp_port.get`，实际包已经存入 `act_fifo`。第 12 拍，线程取得期望包，紧接着就能取走实际包并比较。交换两路到达顺序，结果相同。

顺序比较要求两端按相同顺序出包。若返回允许乱序，可以按事务 ID 分别排队，再在同一个 ID 内按序比较。测试结束前还要核对输入数、实际返回数和已比较数，因为线程可能已经取走一边的数据，停在第二个 `get`，这时两个 FIFO 看起来都是空的。

### 4.3.4 FIFO上的端口及调试

比较器一直等在 `get` 时，先查 FIFO 是否真的收到过包。

**两种 FIFO**

| FIFO 类型 | 能力 |
|-----------|------|
| `uvm_tlm_fifo` | put/get/peek 等基础接口 |
| `uvm_tlm_analysis_fifo` | 增加 `analysis_export`，可直接接收广播，容量不设上限 |

**get 与 peek 的区别**

| 操作 | 返回队头 transaction | 从 FIFO 删除 |
|------|:---:|:---:|
| get | 是 | **是** |
| peek | 是 | **否**（只看不取） |

**FIFO 自带的两个广播口（put_ap / get_ap）**

```text
put → 存入 FIFO 缓冲区 + put_ap.write(tr)   // 存进去时广播一份
get → 从 FIFO 弹出     + get_ap.write(tr)   // 取出来时广播一份
```

`put_ap` 可以帮助确认哪些包进入了 FIFO。统计实际移除的数量时，直接在成功的 `get` 处计数，查看队首的 `peek` 不应算作消费。

**FIFO 的状态与操作**

| 函数 | 作用 |
|------|------|
| `used()` | 当前缓存多少笔 |
| `is_empty()` | 是否为空 |
| `is_full()` | 是否已满 |
| `size()` | 容量上限 |
| `flush()` | 清空缓存 |

**FIFO 容量**

```systemverilog
uvm_tlm_fifo #(packet) fifo;
fifo = new("fifo", this, 16);   // 普通 TLM FIFO 的第三个参数是容量
```

这里的 16 是容量上限，`used()` 才是当前存了多少笔。容量设成 0 表示不设上限。

**复位时清空**

```systemverilog
function void my_env::flush_fifos();
    exp_fifo.flush();
    act_fifo.flush();
endfunction
```

复位时同时检查 FIFO、scoreboard 的待比对队列，以及 DUT 中尚未完成的事务。还在等待 `get()` 的进程也要和复位流程协调，避免把复位前后的数据配成一对。

### 4.3.5 用FIFO还是用IMP

订阅者能在 `write()` 中直接处理事务时，可以用 IMP。需要缓存事务、由接收方按自己的节奏处理时，可以用 FIFO。

| 对比 | 直接 IMP | FIFO |
|------|----------|------|
| 代码路径 | 短，write 立即进接收者 | 中间加缓存 |
| 接收方式 | 被动回调（数据来就触发） | 主动 get（自己拉） |
| 等待 | write 内不能等待 | 读端可以等下一笔数据 |
| 多输入 | 要多个 IMP 后缀 | 可用 FIFO/port 数组 |
| 延迟 | 基本无缓冲 | 由队列解耦 |
| 调试 | 连接直接 | 可看 used/empty/full |
| 适合 | coverage、简单订阅 | scoreboard、速率不匹配 |

例如统计目的地址分布，收到一帧就能采样，连一个 IMP 即可。要把输入经过的模型结果和输出按包配对，先到的一路需要等另一路，两个 FIFO 更直观。
