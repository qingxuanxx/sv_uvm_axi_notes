# UVM实战 第5章 UVM验证平台的运行

## 5.1 phase机制

### 5.1.1 task phase与function phase

phase 按是否允许消耗仿真时间分成两类。

| 类型 | 实现 | 能否等待 | 典型 phase |
|------|------|----------|------------|
| function phase | function | 否 | build、connect、extract、report |
| task phase | task | 可以 | run、reset、main、shutdown |

**function phase**

同一个仿真时刻，env 就能创建 agent 和 scoreboard。`build_phase` 是函数，里面不能直接等复位释放或等时钟。

```systemverilog
function void my_env::build_phase(uvm_phase phase);
    super.build_phase(phase);     // 先保留父类已有的 build 行为

    // build_phase 只创建结构，不在这里等待时钟。
    // this 作为 parent，使两个组件挂到当前 env 下面。
    i_agt = my_agent::type_id::create("i_agt", this);
    scb   = my_scoreboard::type_id::create("scb", this);
endfunction
```

沿着仿真开始到结束的顺序看，函数阶段分别负责这些工作。

| phase | 典型职责 |
|-------|----------|
| build_phase | 创建 component、读取配置 |
| connect_phase | 连接 TLM 端口 |
| end_of_elaboration_phase | 检查最终结构、打印拓扑 |
| start_of_simulation_phase | 仿真开始前最后设置 |
| extract_phase | 从运行结果提取统计 |
| check_phase | 检查队列、状态和遗漏 |
| report_phase | 输出 PASS/FAIL 与汇总 |
| final_phase | 关闭文件、最终清理 |

**task phase**

```systemverilog
task my_driver::main_phase(uvm_phase phase);
    forever begin
        seq_item_port.get_next_item(req); // 阻塞等待 sequence 的下一个请求
        drive_one_packet(req);    // 包含时钟等待，可消耗仿真时间
        seq_item_port.item_done();        // 与 get_next_item 成对，释放当前请求
    end
endtask
```

这里的 `get_next_item` 可以一直等到 sequence 给出请求。取到报文以后，`drive_one_packet` 还要等好几个时钟，直到把最后一字节发出去。这样的行为可以写在 task phase 里。

**总体 phase 顺序**

```mermaid
flowchart TD
    BUILD["build，自顶向下建树"] --> CONN["connect，自底向上连端口"]
    CONN --> EOE["end_of_elaboration，检查结构、打印拓扑"]
    EOE --> SOS["start_of_simulation，仿真前最后设置"]

    SOS --> RUN["run_phase，与 12 个 run-time phase 并行"]
    SOS --> R1["pre_reset → reset → post_reset"]
    R1 --> R2["pre_configure → configure → post_configure"]
    R2 --> R3["pre_main → main → post_main"]
    R3 --> R4["pre_shutdown → shutdown → post_shutdown"]

    RUN --> EX["extract，提取统计"]
    R4 --> EX
    EX --> CH["check，查残留、查遗漏"]
    CH --> REP["report，输出 PASS/FAIL"]
    REP --> FIN["final，清理"]
```

`run_phase` 与 12 个 run-time phase 并行。

---

### 5.1.2 动态运行phase

UVM 把运行期间的工作分成四组。每一组都有前置、主体和后置三个阶段。比如 `pre_reset` 可以先暂停发送，`reset` 复位设计，`post_reset` 再检查复位值。

| 核心 phase | 典型行为 |
|------------|----------|
| reset_phase | 复位 DUT 和验证平台状态 |
| configure_phase | 配置寄存器和工作模式 |
| main_phase | 主要激励、监测和检查 |
| shutdown_phase | 结束流量、断电或收尾 |

假设规格规定复位会丢弃正在传输的包，scoreboard 在 `reset_phase` 也要清掉这些待比较的事务。若规范要求保留某部分状态，就只清除受复位影响的部分。

```systemverilog
task my_scoreboard::reset_phase(uvm_phase phase);
    expected_q.delete();          // 清掉复位前未比较的数据
    // 历史错误仍保留，避免后一次复位抹掉前面的失败。
endtask
```

同一 domain 内，各组件共用这套运行阶段。只要复位控制器还需要时间完成复位，就可以在 `reset_phase` 里提出 objection。即便 scoreboard 提前清完队列，也要等大家一起进入下一阶段。

### 5.1.3 phase的执行顺序

看日志时要分清两个问题。`build_phase` 和 `connect_phase` 谁先执行，取决于阶段之间的次序。到了同一个 `build_phase`，先调用 env 还是 agent，则取决于组件树的遍历方向。

**自顶向下执行 build_phase**

```text
test.build → env.build → agent.build → driver.build
```

UVM 自顶向下遍历组件树执行 `build_phase`。在这个例子中，env 先创建 `i_agt`，调度器随后才能进入该 agent，继续构建它的子组件。

```systemverilog
function void env::build_phase(uvm_phase phase);
    super.build_phase(phase);
    i_agt = my_agent::type_id::create("i_agt", this);  // env 先造出 i_agt
    scb   = my_scoreboard::type_id::create("scb", this);
endfunction
```

若日志里看不到某个组件的 build，先打印组件树，确认它是否被创建、父组件和实例名是否与预期一致。

通常在 `build_phase` 内建好组件树。报文这类普通对象不属于组件树，可以等到发送前再创建。

**自底向上执行 connect_phase**

`connect`、`end_of_elaboration`、`start_of_simulation`、`extract`、`check`、`report` 这些函数阶段都先访问子组件。最后的 `final_phase` 和 `build_phase` 一样，从父组件开始。

```text
driver.connect → agent.connect → env.connect → test.connect
```

`connect_phase` 自底向上执行。下面的 agent 先让 `ap` 指向 `mon.ap`，随后 env 通过 `i_agt.ap` 完成跨组件连接。

```systemverilog
// agent 的 connect：把内部 mon 的端口暴露出来
function void my_agent::connect_phase(uvm_phase phase);
    ap = mon.ap;                 // agent.ap 指向 mon.ap
endfunction

// env 的 connect：用 agent 暴露的端口做跨组件连接
function void my_env::connect_phase(uvm_phase phase);
    i_agt.ap.connect(agt_mdl_fifo.analysis_export);
    mdl.port.connect(agt_mdl_fifo.blocking_get_export);
endfunction
```

**任务阶段的并发**

在同一个 `main_phase`，driver 可以等下一笔请求，monitor 可以等输入有效，scoreboard 也可以同时等预期结果。三个任务分别运行，任何一个任务先进入等待都不妨碍其余任务启动。

兄弟组件间若有先后依赖，要把依赖写出来。例如 A 等 B 产生结果时，让 A 在 FIFO 的 `get` 处等待。依赖实例名字典序或创建先后，改一个实例名就可能改变结果。

**什么时候进入 post_main_phase**

同一个 domain 内，调度器根据阶段的 objection 和结束条件决定何时前进。长期运行的 monitor 可以一直写 `forever`，阶段结束时，仍在运行的相关进程会被终止。

例子中，A 和 B 各提出一个 objection，分别在仿真时间 100 和 200 撤销。`main_phase` 的 objection 计数随之变化。

| 时间 | objection 总数 | 状态 |
|------|-----------|------|
| 0 | 2（A、B 各 raise 一次） | main 运行中 |
| 100 | 1（A drop 并结束，B 仍在跑） | A 等 B |
| 200 | 0（B drop 并结束） | 归零，main 结束 |

时刻 200，B 也撤销了 objection。调度器进入 `post_main_phase`，从这里开始，A 和 B 在新阶段里各自提出的 objection 才决定下一次推进的时间。

`run_phase` 与这 12 个动态运行阶段并行。前者有自己的 objection，动态阶段也各有自己的 objection。到了 `extract_phase` 之前，两条路径要汇合。

**phase 时间线示例**

```systemverilog
task A::main_phase(uvm_phase phase);
    phase.raise_objection(this);
    #100;
    phase.drop_objection(this);
endtask

task B::main_phase(uvm_phase phase);
    phase.raise_objection(this);
    #200;
    phase.drop_objection(this);
endtask

task A::post_main_phase(uvm_phase phase);
    phase.raise_objection(this);
    #300;
    phase.drop_objection(this);
endtask

task B::post_main_phase(uvm_phase phase);
    phase.raise_objection(this);
    #200;
    phase.drop_objection(this);
endtask
```

假设两个阶段之间没有额外等待，可以从日志中读出下面这条时间线。

| 时间 | 事件 |
|------|------|
| 0 | A.main、B.main 并发开始 |
| 100 | A.main 完成，等待 B |
| 200 | B.main 完成，A/B.post_main 同时开始 |
| 400 | B.post_main 完成，等待 A |
| 500 | A.post_main 完成，进入后续 phase |

两段耗时不能简单地按同一个组件相加。main 阶段花了 `max(100, 200) = 200`，post_main 又花了 `max(300, 200) = 300`，所以这两段合计 500 个时间单位。

---

### 5.1.4 UVM树的遍历

假设 env 有四个子组件，`i_agt` 下面又挂着 driver、monitor 和 sequencer。按广度优先遍历，要先走完 env 的所有直接子组件。UVM 的构建使用深度优先遍历，走到 `i_agt` 就会继续访问它的子组件。

```mermaid
flowchart TD
    ENV["env"] --> IAGT["i_agt"]
    ENV --> MDL["mdl"]
    ENV --> OAGT["o_agt"]
    ENV --> SCB["scb"]
    IAGT --> DRV["drv"]
    IAGT --> MON["mon"]
    IAGT --> SQR["sqr"]
```

如果调度器先进入 `i_agt`，那么它访问 `drv` 时，旁边的 `scb` 可能还没有执行 `build_phase`。下面的检查就有问题。

```systemverilog
// 错误设计思路：假定 scoreboard.build 必然早于 driver.build
if (!scb.already_ready)
    `uvm_fatal("ORDER", "scoreboard should have run first")
```

两边共用的配置，可以让 env 在创建它们时准备好。两边要互连，等到 `connect_phase` 再做。

---

### 5.1.5 super.phase的内容

是否调用 `super.xxxx_phase` 取决于父类是否实现了必要行为。

**父类怎样处理配置**

```systemverilog
function void my_driver::build_phase(uvm_phase phase);
    super.build_phase(phase);     // 保留父类配置应用等行为
    // 用户自己的 build 代码
endfunction
```

第 3 章的 `pre_num` 示例就依赖教材版本里 `uvm_component::build_phase` 的自动配置。在子类里保留 `super.build_phase(phase)`，字段才能按那种方式取到设置值。

**父类还创建了哪些组件**

```systemverilog
class my_test extends base_test;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase); // base_test 可能设置 report 或检查配置
        // my_test 的额外行为
    endfunction
endclass
```

例如 `base_test::build_phase` 负责创建 env。子类若直接重写 build 而略过父类实现，后面 `env.i_agt` 就可能是空句柄。调试时从直接父类开始看最有效。

---

### 5.1.6 build阶段出现UVM_ERROR停止仿真

教材使用的 UVM 版本会在 elaboration 收尾时检查已经累计的错误。如果构建和连接期间记录了 `UVM_ERROR`，默认流程可能以 `BUILDERR` 终止。

```systemverilog
function void my_driver::build_phase(uvm_phase phase);
    super.build_phase(phase);

    if (!uvm_config_db#(virtual my_if)::get(
            this, "", "vif", vif))
        `uvm_error("NO_VIF", "virtual interface was not configured")
endfunction
```

如果缺了三项独立配置，分别用 `uvm_error` 记录，就能在这一轮日志里看到三处错误。若下一行就要访问一个空句柄，可以在检查失败处直接报 `uvm_fatal`，把原因留在出错的位置。

---

### 5.1.7 phase的跳转

测试要求在发送过程中重新复位时，可以请求当前运行阶段的调度回到 reset。例如，控制组件正在执行 `main_phase`，这时可以调用下面的方法。

```systemverilog
phase.jump(uvm_reset_phase::get());
```

跳转会影响同一调度中的其他组件。回到 reset 后，要重新驱动复位、处理还没结束的激励，按 DUT 约定清理参考模型与计分板的状态。还要记录是否已经触发过本次跳转，否则第二次进入 main 时又会走到相同分支。

### 5.1.8 phase机制的必要性

回到 `i_agt.ap` 的例子。env 在构建时先创建了 agent，但这个时候 agent 的 monitor 可能还没创建，`ap` 也没有指向任何端口。若紧接着就做连接，拿到的很可能是空句柄。

把创建和连接分到两个阶段后，UVM 先让整棵树完成构建，再从下面的 agent 开始连接。以后给 agent 增加一个覆盖率收集器，只需在它内部安排好创建和连接，外层 env 仍然使用原来的 `i_agt.ap`。

---

### 5.1.9 phase的调试

怀疑某个阶段根本没运行，可以在仿真命令后加上 `+UVM_PHASE_TRACE`。

```text
vsim -c work.top_tb +UVM_PHASE_TRACE -do "run -all; quit"
```

教材使用的 UVM 1.1d 会在日志里打印这些标记。

| 标记 | 含义 |
|------|------|
| STRT | phase 开始 |
| SKIP | 没有 objection 要求继续等待，阶段可以向前推进 |
| DONE | phase 完成 |
| SCHEDULED | 后续 phase 已调度 |

例如 `main` 的 `STRT` 和 `SKIP` 在同一时刻出现，先找负责启动激励的 test 或 sequence，看看它有没有及时在这个阶段提出 objection。若只看到 `STRT` 却迟迟不见 `DONE`，可以接着用 5.2.5 节的办法查谁还没完成。

---

### 5.1.10 超时退出

假设最长的一组合法激励能在 400 ns 内完成。某次仿真时钟一直在跳，计分板却再也等不到最后一包。可以把全局超时设在 500 ns，让这次仿真停下来并报错。

```systemverilog
function void base_test::build_phase(uvm_phase phase);
    super.build_phase(phase);

    uvm_top.set_timeout(
        500ns,                    // 最大仿真时间
        0                         // 0 表示不允许后续覆盖
    );
endfunction
```

达到 timeout 后，UVM 报 fatal 并结束。

`set_timeout` 的第二个参数是 `overridable`。设成 1 允许之后再改，设成 0 会锁定这次设置。命令行也可以通过 `+UVM_TIMEOUT` 指定超时值，时间单位要和所用仿真环境核对。

全局超时依赖仿真时间向前走。若程序困在一个没有任何等待的 `forever` 循环里，连 1 ns 都走不到，这个超时也不会触发。

---

## 5.2 objection机制

### 5.2.1 objection与task phase

可以把 objection 理解为对调度器说“这部分工作还没完成”。对同一个 task phase，提出一次就多记一次，完成时再撤销。

```systemverilog
task my_sequence::body();
    if (starting_phase != null)              // sequence 通常由 phase 启动才有 starting_phase
        starting_phase.raise_objection(this);

    // 需要仿真时间的测试行为

    if (starting_phase != null)
        starting_phase.drop_objection(this);
endtask
```

假设只有 driver 提出 objection，100 个时间单位后撤销。monitor 自己没有提出 objection，在这段时间里也能继续采集信号。

```systemverilog
task driver::main_phase(uvm_phase phase);
    phase.raise_objection(this);
    #100;
    phase.drop_objection(this);
endtask

task monitor::main_phase(uvm_phase phase);
    forever collect_one_packet(); // 每次采集都会等待接口信号
endtask
```

没有额外等待时，时刻 100 之后调度器就可以结束这个阶段，monitor 的循环也随之停止。再把 driver 的两句 objection 都拿掉。

```systemverilog
task driver::main_phase(uvm_phase phase);
    #100;                         // 不保证能执行完
endtask
```

如果其他组件也没有提出 objection，调度器可以在 `#100` 结束前就进入下一个阶段。

假设 test 在 `run_phase` 里保持了 1 μs 的 objection，而 driver 在 `main_phase` 中等待复位。如果没有任何组件保持 `main_phase`，它可能在复位完成之前就已经结束。波形上的时钟仍会走完 1 μs，driver 却已经停止工作。
`run_phase` 和各动态运行阶段都有自己的 objection。它们可以并行推进，到了 `extract_phase` 之前才需要汇合。

---

### 5.2.2 参数phase的必要性

假设同一个 driver 在复位时等 100 个时间单位，在发包时又要等 200 个时间单位。两次等待要分别记在哪个阶段？

```systemverilog
class my_driver extends uvm_driver;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    task reset_phase(uvm_phase phase);     // 复位阶段的回调
        phase.raise_objection(this);
        #100;
        phase.drop_objection(this);
    endtask

    task main_phase(uvm_phase phase);      // 主激励阶段的回调
        phase.raise_objection(this);
        #200;
        phase.drop_objection(this);
    endtask
endclass
```

`reset_phase` 和 `main_phase` 的形参都叫 `phase`，接收到的阶段对象却不同。在 `phase.raise_objection(this)` 中，`phase` 选中本次运行的阶段，`this` 记录提出请求的对象。

| 用途 | 说明 |
|------|------|
| `phase.raise_objection(this)` | 在当前 phase 计数器 +1 |
| `phase.drop_objection(this)` | 在当前 phase 计数器 -1 |
| `phase.jump(uvm_reset_phase::get())` | 让当前 phase 所在 schedule 跳到别的 phase（5.1.7） |
| `phase.phase_done` | 教材版本中保存该阶段 objection 的对象，可用来设置 drain time |
| `phase.get_name()` | 返回阶段名，便于在日志里区分 reset 和 main |

objection 用于可以耗时的任务阶段。函数阶段不能靠它延长仿真时间。

---

### 5.2.3 控制objection的最佳选择

driver、monitor、model 通常有 forever 循环，不适合自己决定测试结束。

**把一对操作写在 forever 两边会怎样？**

```systemverilog
task driver::main_phase(uvm_phase phase);
    phase.raise_objection(this);

    forever begin
        seq_item_port.get_next_item(req);
        drive_one_packet(req);
        seq_item_port.item_done();
    end

    phase.drop_objection(this);
endtask
```

这里的 `drop_objection` 永远执行不到。哪怕最后一个包早已比对完成，调度器仍然在等 driver 撤销 objection。

**在 get_next_item 后 raise 也不可靠**

如果等 `get_next_item` 返回后才 raise，又会遇到相反的问题。测试可能在第一个请求到来之前就已经结束。所以可以让知道目标包数的 scoreboard 管理，也可以由控制场景起止的 test 或 sequence 管理。

**让 scoreboard 等到比对完成**

```systemverilog
task my_scoreboard::main_phase(uvm_phase phase);
    phase.raise_objection(this);

    fork
        forever begin                        // 一直收期望数据
            packet expected;
            exp_port.get(expected);
            expected_q.push_back(expected);
        end

        begin
            repeat (packet_num) begin        // 收够实际数据就停
                packet actual;
                act_port.get(actual);
                compare_one(actual);
            end
        end
    join_any                                 // 等"收够实际数据"先完成

    phase.drop_objection(this);
endtask
```

这里约定期望值先到，并且每个输入对应一个输出。收到 `packet_num` 个实际包并完成比较，计分板就撤销 objection。若 DUT 可能丢掉符合过滤规则的包，目标数量要由模型给出，同时设置超时，避免漏包时一直等待。

**由 sequence 控制发送过程**

```systemverilog
task case_sequence::body();
    if (starting_phase != null)
        starting_phase.raise_objection(this);

    repeat (packet_num)
        `uvm_do(req)                            // 按计划发完激励

    if (starting_phase != null)
        starting_phase.drop_objection(this);
endtask
```

这里使用了教材 1.1d 的 `starting_phase`。由 test 手工启动 sequence 时，这个字段可能为空，可以让 test 在 `seq.start(...)` 前后管理 objection。

这段代码撤销 objection 时，最后一次发送已经结束。若 DUT 还在处理最后一包，计分板需要再等一段时间才能比对。

---

### 5.2.4 set_drain_time的使用

DUT 有流水延迟，最后一个输入 transaction 发送完成后，输出可能尚未出现。

```text
输入最后一包完成时间 n → DUT 处理延迟 p → 最后输出时间 n+p
```

如果 n 时刻恰好撤销了最后一个 objection，阶段可能就此结束，monitor 便看不到 n+p 时刻的输出。一个直观的办法是发完后多等一会儿。

```systemverilog
phase.raise_objection(this);
repeat (10)
    `uvm_do(req)

#100;
phase.drop_objection(this);
```

包长或流水级数一变，写在各个 sequence 里的 `#100` 都要跟着改。已知等待上限时，可以把它设在 test 里。

**设置 drain time**

```systemverilog
task base_test::main_phase(uvm_phase phase);
    phase.phase_done.set_drain_time(this, 200ns);
    phase.raise_objection(this);
    seq.start(env.i_agt.sqr);  // seq 已在 test 中创建
    phase.drop_objection(this);
endtask
```

这里把 200 ns 设置在 test 对象上。当该对象对应的总计数降到零时，向上层传播最后一次 drop 前要等这段时间。等待期间 monitor 仍然采样，scoreboard 也能继续比较。若又有新的 objection，原来的排空过程会被打断。

各阶段分别设置 drain time，默认值是 0。固定等待 200 ns 有个缺点。包早就到了，测试仍要等满这段时间。要是包一直没到，时间一过，测试依然可能结束。

如果输出延迟随包长和下游背压变化，可以由 test 等待“发送已完成，预期的输出全部比对完毕”，再配合超时。仅仅看到队列为空也可能是因为第一包还没到达。

---

### 5.2.5 objection的调试

在命令行加上 `+UVM_OBJECTION_TRACE`。比如仿真一直停在 main，可以先在日志里找到最后几次 `raise`，再按对象全名查对应的 `drop`，对照每次操作后的计数。

**一次 raise 多个 objection**

```systemverilog
phase.raise_objection(
    this,
    "case traffic",
    2                             // 一次 +2
);

phase.drop_objection(
    this,
    "case traffic",
    2                             // 必须对称 -2
);
```

这里一次提出两份工作，可以一次撤销两份，也可以在各自完成时分两次各撤销一份。最后要能对上总数。

**objection 沿树传播**

```text
sequence raise → sequencer total +1
               → agent total +1
               → env total +1
               → test total +1
               → uvm_top total +1
```

一个组件的总数包括它自己提出的份数和子节点传上来的份数。比如同一个 agent 里的两个 sequence 各提出一次，其中一个完成后，agent 仍有一份工作没结束。

**常见 objection 故障**

| 现象 | 可能原因 |
|------|----------|
| phase 0 时间跳过 | 没有任何 raise |
| 仿真永不结束 | 漏掉 drop 或数量不对称 |
| 最后一包未比较 | drop 太早，缺少 drain/完成条件 |
| jump 出现清理 warning | 跳转前仍有 objection |
| sequence 卡住 | driver 未 item_done，不一定是 objection |

## 5.3 domain的应用

### 5.3.1 domain简介

默认情况下，子组件继承父组件的运行域。UVM 1.1d 的根组件使用名为 `uvm` 的运行域。处在同一运行域里的组件共同推进 reset、configure、main、shutdown 及其前后阶段，一共 12 个。

例如 A 区复位花 300 个时间单位，B 区只花 100。两个区域若必须一起进入主测试，就用同一个 domain。若 B 区复位一结束就要开始运行，观察它在 A 区仍复位时的行为，就可以让两者分开推进。

公共阶段仍由 common domain 统一调度，`run_phase` 与各个运行域的这 12 个阶段并行。分开运行域后，B 可以先开始发包，A 仍在等复位结束。

---

### 5.3.2 多domain的例子

先让 B 拥有自己的运行域。

```systemverilog
class block_b extends uvm_component;
    uvm_domain local_domain;

    `uvm_component_utils(block_b)

    function new(string name, uvm_component parent);
        super.new(name, parent);
        local_domain = new("local_domain");
    endfunction

    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase);

        set_domain(
            local_domain,
            1                     // 递归把所有后代放入该 domain
        );
    endfunction
    extern virtual task reset_phase(uvm_phase phase);
    extern virtual task main_phase(uvm_phase phase);
endclass
```

`connect_phase` 开始时，B 下面的子组件已经建好。`set_domain(local_domain, 1)` 的第二个参数表示连这些子组件一起切换过去。

**不同 domain 独立推进**

A 在默认的 UVM 运行域中，B 在单独建立的 local_domain 中。下面假设尚未列出的其他动态阶段都不耗时。

```systemverilog
class block_a extends uvm_component;
    `uvm_component_utils(block_a)
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    extern virtual task reset_phase(uvm_phase phase);
    extern virtual task main_phase(uvm_phase phase);
endclass

task block_a::reset_phase(uvm_phase phase);
    phase.raise_objection(this);
    #300;
    phase.drop_objection(this);
endtask

task block_a::main_phase(uvm_phase phase);
    phase.raise_objection(this);
    #200;
    phase.drop_objection(this);
endtask
```

B 在自己的运行域里复位 100 个时间单位，随后运行 500 个时间单位。

```systemverilog
task block_b::reset_phase(uvm_phase phase);
    phase.raise_objection(this);
    #100;
    phase.drop_objection(this);
endtask

task block_b::main_phase(uvm_phase phase);
    phase.raise_objection(this);
    #500;
    phase.drop_objection(this);
endtask
```

把 A、B 的日志按时间放在一起，就能看出两边什么时候在做不同的事。

```mermaid
flowchart TD
    T0["time 0：A.reset / B.reset 开始"] --> T100["time 100：B.reset 完成，B.main 开始"]
    T100 --> T300["time 300：A.reset 完成，A.main 开始"]
    T300 --> T500["time 500：A.main 完成"]
    T500 --> T600["time 600：B.main 完成"]
```

时刻 100 到 300 之间，B 已经在执行主测试，A 还在复位。时刻 500，A 先完成了主测试，整个环境仍要等 B 到时刻 600 才能一起收尾。
