# UVM实战 第6章 UVM中的sequence

## 6.1 sequence基础

### 6.1.1 从driver中剥离激励产生功能

要连续发送十个随机报文，可以直接在 driver 中创建并随机化事务。

```systemverilog
task my_driver::main_phase(uvm_phase phase);
    my_transaction tr;
    phase.raise_objection(this);
    repeat (10) begin
        tr = new("tr");                 // driver 负责创建
        if (!tr.randomize()) `uvm_fatal("DRV", "randomize failed")
        drive_one_pkt(tr);              // driver 还负责引脚驱动
    end
    phase.drop_objection(this);
endtask
```

接下来要发坏包再发好包，就得把这段 `repeat` 换掉。保留 `drive_one_pkt`，把决定报文内容和发送顺序的代码移到 sequence。driver 每次取一个请求，发完后通知 sequencer。

```systemverilog
task my_driver::main_phase(uvm_phase phase);
    forever begin
        seq_item_port.get_next_item(req);
        drive_one_pkt(req);
        seq_item_port.item_done();
    end
endtask
```

下面两条 sequence 各发十包。假设校验字段在 `post_randomize` 中按 `crc_err` 决定是否翻转。

```systemverilog
class normal_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "normal_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(normal_sequence)
    virtual task body();
        repeat (10)
            `uvm_do_with(req, { crc_err == 0; })
    endtask
endclass

// 换成连续发送 CRC 错包，driver 的代码保持不变。
class crc_error_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "crc_error_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(crc_error_sequence)
    virtual task body();
        repeat (10)
            `uvm_do_with(req, { crc_err == 1; })
    endtask
endclass
```

要验证接收端收到 CRC 错误的包后能否正常接收下一包，在同一个 `body` 里先调用一次 `uvm_do_with(req, { crc_err == 1; })`，紧跟着调用一次 `uvm_do_with(req, { crc_err == 0; })`。信号的驱动方式与原来相同。

**sequence 的继承关系**

```text
uvm_object
   └─ uvm_transaction
       └─ uvm_sequence_item
           └─ uvm_sequence_base
               └─ uvm_sequence #(REQ, RSP)
                   └─ 用户 sequence
```

从这条继承关系可以看出，sequence 也是一种 `uvm_sequence_item`。后面组合测试时，可以把一条完整的子序列交给父序列启动。

### 6.1.2 sequence的启动与执行

创建 sequence 只得到对象。直到调用 `start`，它才会在指定的 sequencer 上执行。这个调用会等整条 sequence 返回，所以下面 test 在 `start` 返回后才撤销 objection。

```systemverilog
task my_test::main_phase(uvm_phase phase);
    normal_sequence seq;
    phase.raise_objection(this);
    seq = normal_sequence::type_id::create("seq");  // sequence 是 object，用 create 创建
    seq.start(env.i_agt.sqr);                       // 启动到指定 sequencer 上
    phase.drop_objection(this);
endtask
```

`start` 还可以指定父 sequence、优先级和是否执行前后回调。

| 参数 | 含义 | 常用值 |
|------|------|--------|
| sequencer | 目标 sequencer | 发 item 时指定实例如 `env.i_agt.sqr` |
| parent_sequence | 父 sequence（嵌套时用） | 顶层启动 = null |
| this_priority | 仲裁优先级 | -1 表示继承父序列优先级，顶层默认 100 |
| call_pre_post | 是否调用 pre/post_body | 默认 1 |

**从 start 到 body**

直接调用 `seq.start(sqr)` 时，sequence 自己的回调按下面的顺序执行。

```text
pre_start → pre_body → body → post_body → post_start
```

发送激励的逻辑通常放在 `body`。如果第四个参数 `call_pre_post` 为 0，`pre_body` 和 `post_body` 会被跳过，`pre_start` 与 `post_start` 仍会执行。下面给前面的 `normal_sequence` 加上前后回调，让它在作为默认序列启动时能保持当前阶段。

```systemverilog
virtual task pre_body();            // 可选：body 前执行
    if (starting_phase != null)
        starting_phase.raise_objection(this);
endtask
virtual task body();
    repeat (10)
        `uvm_do_with(req, { crc_err == 0; })
endtask
virtual task post_body();           // 可选：body 后执行
    if (starting_phase != null)
        starting_phase.drop_objection(this);
endtask
```

**让 sequencer 在指定阶段启动默认序列**

把下面的设置写在 test 的 `build_phase` 里。进入 `main_phase` 时，sequencer 会按配置创建并启动 `normal_sequence`。

```systemverilog
uvm_config_db #(uvm_object_wrapper)::set(
    this,                              // 从当前 test 出发
    "env.i_agt.sqr.main_phase",        // 目标：sequencer 的 main_phase
    "default_sequence",                // 固定字段名
    normal_sequence::type_id::get()
);
```

这里传入类型，启动时由工厂创建对象，可以使用类型替换。若想先填好某个对象的字段，也能通过 `uvm_config_db#(uvm_sequence_base)` 把已经创建好的实例设为默认序列。

教材用 `starting_phase` 记录启动 sequence 的阶段。通过默认序列启动时，框架会设置它。手工调用 `start` 时，可以由 test 管理 objection，或在教材的版本中先设置 `seq.starting_phase = phase;`。较新的类库提供了 `set_starting_phase` 和 `get_starting_phase` 方法。

## 6.2 sequence的仲裁机制

### 6.2.1 在同一sequencer上启动多个sequence

短包和长包由两个 sequence 产生，共用一个发送口。把两次 `start` 放进 `fork...join`，双方就能同时提出请求。

```systemverilog
task my_test::main_phase(uvm_phase phase);
    short_sequence seq0;
    long_sequence  seq1;
    phase.raise_objection(this);
    seq0 = short_sequence::type_id::create("seq0");
    seq1 = long_sequence ::type_id::create("seq1");
    fork
        seq0.start(env.i_agt.sqr);   // 两个 sequence 同时抢同一个 sequencer
        seq1.start(env.i_agt.sqr);
    join                            // 等两个都结束
    phase.drop_objection(this);
endtask
```

仲裁通常以一笔 item 为单位。比如短包请求 A0 和长包请求 B0 已经排队，A0 先获准。等 driver 取下一笔时，如果 B0 仍在等而 A1 还没进入队列，B0 就有机会先发。另一种情况下，B0 准备得很晚，前两笔完全可能都是短包。

**改变优先级会怎样**

```systemverilog
fork
    seq0.start(env.i_agt.sqr, null, 100);   // 优先级 100
    seq1.start(env.i_agt.sqr, null, 200);   // 优先级 200（更高）
join
```

优先级是否参与仲裁取决于仲裁模式。默认 FIFO 按请求顺序授权。

**仲裁模式和请求顺序**

| 模式 | 怎么选 | 用在哪 |
|------|--------|--------|
| `SEQ_ARB_FIFO` | 按请求到达顺序，忽略优先级 | 普通流量（默认） |
| `SEQ_ARB_WEIGHTED` | 优先级当权重，随机选 | 模拟 QoS |
| `SEQ_ARB_RANDOM` | 有效请求里随机选 | 压力测试 |
| `SEQ_ARB_STRICT_FIFO` | 先选最高优先级，同优先级按 FIFO | QoS + 顺序 |
| `SEQ_ARB_STRICT_RANDOM` | 先选最高优先级，再随机 | QoS + 随机 |
| `SEQ_ARB_USER` | 调用户自定义仲裁函数 | 复杂业务规则 |

设两个有效请求同时参加仲裁，优先级分别为 100 和 200。在加权模式下，两者本轮被选中的概率分别是 1/3 和 2/3。在严格优先级模式下会先选 200。用默认的 FIFO 模式，先进入队列的请求先获准。

在教材的 UVM 1.1d 中，调用 `env.i_agt.sqr.set_arbitration(SEQ_ARB_WEIGHTED);` 就能切换为加权仲裁。新版库中相应的枚举名带有 `UVM_` 前缀，例如 `UVM_SEQ_ARB_WEIGHTED`。

### 6.2.2 sequencer的lock操作

一组 transaction 需要连续发送时，sequence 可以先申请锁，发送完毕后再释放。

例如下面先发三包，再连发五个控制包，最后还有两包普通数据。只有中间这五包需要独占发送口。

```systemverilog
virtual task body();
    repeat (3)
        `uvm_do(req)
    // 提交锁请求，等待仲裁。
    lock();
    repeat (5) begin
        `uvm_do_with(req, {
            packet_type == CONTROL;   // 持锁期间连续发 5 个控制包，没人能插队
        })
    end
    unlock();
    repeat (2)
        `uvm_do(req)
endtask
```

例如配置地址、写入数据、提交命令这三笔操作必须相邻，就可以在第一笔前申请锁，第三笔结束后释放。`lock` 的申请也需要等待。获得授权后，当前 sequence 和它的子序列可以继续使用这个 sequencer，其他无关序列暂时等待。

持锁时有一种常见的死锁。A 在等 B 发一条确认命令，B 却需要在同一个 sequencer 上取得授权。把等待移到释放锁之后，或者重新安排这组操作，就能解开这层依赖。

### 6.2.3 sequencer的grab操作

`grab()` 把独占请求放到仲裁队列前端。请求获得授权后，sequence 持有独占权，调用 `ungrab()` 时释放。

当恢复流程要优先发送四个紧急包时，可以这样写。

```systemverilog
virtual task body();
    grab();                          // 插队申请：排到普通 lock 请求前面
    repeat (4) begin
        `uvm_do_with(req, {
            packet_type == EMERGENCY;
        })
    end
    ungrab();                        // 释放
endtask
```

**两种请求怎样排队**

| 项目 | `lock()` | `grab()` |
|------|----------|----------|
| 是否独占 | 是 | 是 |
| 请求位置 | 在队尾申请 | 在队首申请 |
| 紧急程度 | 普通原子操作 | 紧急控制流 |
| 释放方法 | `unlock()` | `ungrab()` |

假设 driver 正在发一帧长包，另一个 sequence 此时调用 `grab`。这帧仍然要发完。若已有序列持锁，紧急请求还要等它释放。`grab` 改变的是申请的位置，得到授权以后仍要在操作完成时调用 `ungrab`。

### 6.2.4 sequence的有效性

sequencer 通过 `is_relevant()` 判断眼前的请求能否参与仲裁，这个函数默认返回 1。
例如，前 3 个包照常发送，第 4 个包必须等一个外部条件满足后才能参与仲裁。下面用标志模拟条件，在发送分支之外延迟 10 μs 重新置位。

```systemverilog
class throttled_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "throttled_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(throttled_sequence)
    int sent_count;
    bit ready_again;
    virtual function bit is_relevant();
        // 已发送 3 个 item 且尚未重新就绪时，暂不参与仲裁。
        return !((sent_count >= 3) && !ready_again);
    endfunction
    virtual task wait_for_relevant();
        // 当所有候选 sequence 都无效时，sequencer 可能调用此任务。
        wait (ready_again);
    endtask
    virtual task body();
        sent_count = 0;
        ready_again = 0;
        repeat (3) begin
            `uvm_do(req)
            sent_count++;
        end
        fork
            begin #10us; ready_again = 1; end
            begin repeat (7) `uvm_do(req) end
        join
    endtask
endclass
```

`is_relevant` 是函数，只回答现在是否有资格参与仲裁。所有候选请求都暂时无效时，sequencer 可以调用 `wait_for_relevant` 等待状态变化。若还有其他有效请求，sequencer 可以先处理那些请求，计时分支仍独立运行。

## 6.3 sequence相关宏及其实现

### 6.3.1 uvm_do系列宏

对 sequence item，`uvm_do` 封装了创建、申请仲裁、随机化和发送。宏的不同变体可以指定 sequencer、优先级和内联约束。

**宏及其参数**

| 宏 | 指定 sequencer | 优先级 | 附加约束 |
|----|:---:|:---:|:---:|
| `uvm_do(obj)` | 当前 | 否 | 否 |
| `uvm_do_pri(obj, pri)` | 当前 | 是 | 否 |
| `uvm_do_with(obj, c)` | 当前 | 否 | 是 |
| `uvm_do_pri_with(obj, pri, c)` | 当前 | 是 | 是 |
| `uvm_do_on(obj, sqr)` | 显式 | 否 | 否 |
| `uvm_do_on_pri(obj, sqr, pri)` | 显式 | 是 | 否 |
| `uvm_do_on_with(obj, sqr, c)` | 显式 | 否 | 是 |
| `uvm_do_on_pri_with(obj, sqr, pri, c)` | 显式 | 是 | 是 |

后缀 `_on` 指定 sequencer，`_pri` 指定优先级，`_with` 附带内联约束。下面换成总线请求来读这些宏。

```systemverilog
`uvm_do(req)                                    // 最简：发一个随机 req
`uvm_do_with(req, {                             // 加约束：地址范围 + 固定长度
    addr inside {[16'h1000 : 16'h1fff]};
    length == 64;
})
`uvm_do_on_pri_with(req, p_sequencer.bus_sqr, 200, {  // 指定别的 sequencer + 优先级 200 + 约束
    kind == WRITE;
})
```

**把一笔 item 的发送过程展开**

```systemverilog
// `uvm_do(req) ≈ 下面四步：
`uvm_create(req)              // factory 创建
start_item(req);              // 请求授权（排队等仲裁）
if (!req.randomize())         // 随机化（失败要报错，不能发未知内容）
    `uvm_fatal("SEQ", "req randomize failed")
finish_item(req);             // 发送并等 driver 的 item_done
```

这里显式把随机化失败处理为 fatal，以免继续发送无效请求。教材的宏在随机化失败时可能只给出 warning，逐步调试时可以把代码展开检查。

**内联约束里的名字指向谁**

```systemverilog
`uvm_do_with(req, {
    addr[1:0] == 0;   // 直接写字段，默认作用在 req 上
    data != 0;
})
```

若 item 与 sequence 里都有 `length`，可以用 `local::length` 明确引用外层变量。

```systemverilog
`uvm_do_with(req, {
    length == local::length;
})
```

### 6.3.2 uvm_create与uvm_send

这里的 `payload` 对应第 2 章的载荷数组 `pload`。假设每一包的最后一个字节要带上发送序号。让求解器先决定包长，再写入序号，最后发送，这时就需要把创建和发送分开。

```systemverilog
virtual task body();
    int sequence_number;
    repeat (10) begin
        sequence_number++;
        `uvm_create(req)                       // 只创建
        if (!req.randomize() with {
            payload.size() >= 64;              // 手动随机化（带约束）
        })
            `uvm_fatal("RAND", "req randomize failed")
        req.payload[req.payload.size()-1] = sequence_number;
        req.crc = req.calc_crc();  // 若 CRC 依赖载荷，修改后重新计算
        `uvm_send(req)                         // 只发送
    end
endtask
```

`uvm_create` 创建对象，`uvm_send` 使用手头已经准备好的对象，发送时不会再随机化。若改用 `uvm_do`，宏会重新创建并随机化请求，刚刚填好的序号就保不住了。

### 6.3.3 uvm_rand_send系列宏

`uvm_rand_send` 复用已经创建的对象，在每次发送前重新随机化它。

```systemverilog
virtual task body();
    `uvm_create(req)              // 先创建一次
    repeat (10) begin
        `uvm_rand_send(req)       // 每次重新随机化同一个对象再发送
    end
endtask
```

假设把第一次发送的 `req` 存进队列，第十次发送后再读队首，里面可能已经是第十次随机化的值。因为队列只保存了句柄，十次操作修改的是同一个对象。
接收方若要保留事务历史，应在源对象再次随机化前复制它。并行发送时，每个发送者应有独立的可变对象。

### 6.3.4 start_item与finish_item

`start_item` 会等到 sequencer 授权。`finish_item` 提交请求并等待 driver 确认。比如下面这笔总线请求要求地址按 4 字节对齐。

```systemverilog
virtual task body();
    req = my_transaction::type_id::create("req");   // 创建（用 factory）
    start_item(req);                                 // 申请发送许可（排队等授权）
    if (!req.randomize() with {
        addr[1:0] == 0;
    })
        `uvm_fatal("RAND", "request randomization failed")
    finish_item(req);                                // 交给 driver，等 item_done
endtask
```

对 item 来说，`uvm_do` 也是先取得授权，再随机化，再提交。可以等总线空闲后再申请授权，但从 `start_item` 返回到调用 `finish_item` 之间不能插入等待时间或 delta 周期。下面这段代码违反了这个约定。

```systemverilog
start_item(req);
#100us;                // 已获授权，此处不能再等待
finish_item(req);
```

把等待移到申请之前。这样在本条 sequence 等待的 100 μs 里，其他 sequence 仍有机会发送。

```systemverilog
#100us;                 // 等待放前面（还没申请，不占授权）
start_item(req);
finish_item(req);
```

**同一笔请求，driver 用哪一种方式接收？**

先看最常用的组合。假设处理请求要花五拍，driver 等五拍后才调用 `item_done`，sequence 的 `finish_item` 也就等了这五拍。

```systemverilog
seq_item_port.get_next_item(req);   // 取请求
drive(req);                          // 驱动
seq_item_port.item_done();           // 显式通知完成
```

另一种写法是 `get`。请求一取出，sequencer 侧的握手就结束了，sequence 可以准备下一笔。driver 仍要花五拍驱动，这部分时间不会计入上一笔 `finish_item` 的等待。

```systemverilog
seq_item_port.get(req);   // 取请求（取出时 sequencer 侧握手已自动完成）
drive(req);               // 驱动
// get 已完成握手，不能再为这笔请求调用 item_done。
```

如果此时 sequence 复用了同一个对象，第一次驱动还没结束，里面的字段就可能被下一次随机化改掉。可以为每笔请求单独创建对象，或者明确约定什么时候允许复用。

| 观察到的现象 | 从哪里查 |
|---|---|
| `start_item` 一直不返回 | driver 是否已经取请求，是否有其他 sequence 持锁，当前请求是否有资格参与仲裁 |
| `finish_item` 一直不返回 | driver 拿到请求后停在哪个握手，是否漏了 `item_done` |
| `finish_item` 返回了，DUT 却还没输出 | driver 使用了 `get`，或在请求接收后就完成了握手，输出另外走返回通路 |

### 6.3.5 pre_do、mid_do与post_do

发送一笔 item 时，父 sequence 的三个回调可以分别观察授权后、提交前和确认后的状态。

```text
获得 grant
   ↓
pre_do(is_item)        ← 发送前：准备/观察（is_item=1 是 item，0 是子 sequence）
   ↓
随机化
   ↓
mid_do(item_or_seq)    ← 随机化后：可以改字段（如算 CRC）
   ↓
发送并等待完成
   ↓
post_do(item_or_seq)   ← 完成后：收尾（统计/日志）
```

例如想在提交前按最终载荷计算 CRC，可以把计算写进 `mid_do`。

```systemverilog
// pre_do：区分"发 item"还是"发子 sequence"，做相应准备
virtual task pre_do(bit is_item);
    if (is_item)
        `uvm_info("SEQ_CB", "prepare an item", UVM_HIGH)
    else
        `uvm_info("SEQ_CB", "prepare a child sequence", UVM_HIGH)
endtask

// mid_do：随机化已完成，此时可计算派生字段（典型：CRC）
virtual function void mid_do(uvm_sequence_item this_item);
    my_transaction tr;
    if ($cast(tr, this_item)) begin
        tr.crc = tr.calc_crc();
    end
endfunction

// post_do：发送完成，收尾
virtual function void post_do(uvm_sequence_item this_item);
    `uvm_info("SEQ_CB", "item completed", UVM_HIGH)
endfunction
```

如果 CRC 总是由载荷计算，可以放在事务自身的 `post_randomize`。这里选择在 `mid_do` 做，是为了让这条 sequence 在最后一次修改载荷之后更新校验值。

## 6.4 sequence进阶应用

### 6.4.1 嵌套的sequence

有一组测试要反复检查两种情况。先送一个 CRC 错包，再送一个校验正常、载荷为 1500 字节的长包。把两种包分开写，日后也能单独重跑其中一种。

```systemverilog
class crc_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "crc_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(crc_sequence)
    virtual task body();
        `uvm_do_with(req, { crc_err == 1; })
    endtask
endclass

class long_packet_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "long_packet_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(long_packet_sequence)
    virtual task body();
        `uvm_do_with(req, { payload.size() == 1500; crc_err == 0; })
    endtask
endclass
```

在父 sequence 的 `body` 中把两条子 sequence 各启动一次，循环十轮就能交替发出二十个包。

```systemverilog
class mixed_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "mixed_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(mixed_sequence)
    virtual task body();
        crc_sequence         crc_seq;   // 声明子 sequence 句柄
        long_packet_sequence long_seq;
        repeat (10) begin
            `uvm_do(crc_seq)
            `uvm_do(long_seq)
        end
    endtask
endclass
```

**同一个宏为什么既能发包，又能启动序列？**

`uvm_do` 会判断传入的对象是不是一条 sequence。传入 `req` 时，它完成一笔 item 的申请、随机化和发送。传入 `crc_seq` 时，它把当前 sequence 设为父序列，启动子序列并等待返回。

```text
mixed_sequence.body
   └─ uvm_do(crc_seq)
        └─ crc_sequence 启动 → body 执行 → 发 1 个 CRC 错包 → 跑完返回
   └─ uvm_do(long_seq)
        └─ long_packet_sequence 启动 → body 执行 → 发 1 个长包 → 跑完返回
   └─ 循环下一轮……
```

用这个宏启动子序列时，`call_pre_post` 取 0。若把子序列必要的初始化写在 `pre_body` 里，单独调用 `start` 时一切正常，放到这里就可能漏掉。可以把这部分工作移到 `pre_start` 或 `body` 开头。

### 6.4.2 在sequence中使用rand类型变量

先随机决定要发多少包，再让每包按这次选中的载荷长度随机生成内容。这两次随机化分别发生在 sequence 和 item 上。

```systemverilog
class burst_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "burst_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(burst_sequence)
    rand int unsigned packet_count;     // sequence 自己的随机字段
    rand int unsigned packet_length;
    constraint c_count { packet_count inside {[10:30]}; }      // 场景级约束：10~30 包
    constraint c_length { packet_length inside {64, 128, 256, 512}; }  // 包长四选一

    virtual task body();
        repeat (packet_count) begin
            `uvm_do_with(req, {
                payload.size() == local::packet_length;   // item 引用 sequence 的随机值
            })
        end
    endtask
endclass
```

`payload.size()` 取的是 item 中的动态数组长度，`local::packet_length` 明确使用外层 sequence 的成员。这里同一次启动的各包载荷一样长，数据内容仍可各不相同。

直接调用 `start` 不会自动替 sequence 的随机字段求值。这里先把包数限制为 20，包长仍从约束允许的四个值中选一个。

```systemverilog
seq = burst_sequence::type_id::create("seq");
if (!seq.randomize() with {
    packet_count == 20;
})
    `uvm_fatal("RAND", "sequence randomization failed")
seq.start(env.i_agt.sqr);
```

| 层级 | 决定内容 | 例子 |
|------|----------|------|
| **sequence 随机化** | 场景级参数 | 发几包、长短包比例、模式 |
| **item 随机化** | 单包字段 | 每包的地址/数据/标志 |

### 6.4.3 transaction类型的匹配

下面三种类型都用 `my_transaction`。sequence 负责构造它，sequencer 负责传递它，driver 负责把它驱动到接口上。先省去具体操作，只看类型参数。

```systemverilog
class my_sequence extends uvm_sequence #(my_transaction);
endclass

class my_sequencer extends uvm_sequencer #(my_transaction);
    int port_id;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
endclass

class my_driver extends uvm_driver #(my_transaction);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
endclass
```

如果 `extended_transaction` 继承了约定的请求类型，driver 可以用基类句柄接住它。要读派生类才有的字段时，用 `$cast` 先检查对象的实际类型。

```systemverilog
extended_transaction ext;
if (!$cast(ext, req))                    // 把 req 安全转成扩展类型
    `uvm_fatal("TYPE", "driver received unexpected request type")
```

### 6.4.4 p_sequencer的使用

上一节的 `my_sequencer` 新增了字段 `port_id`。sequence 里的 `m_sequencer` 声明为 `uvm_sequencer_base`，无法直接访问这个字段。可以用宏声明一个具体类型的句柄 `p_sequencer`。

```systemverilog
class cfg_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "cfg_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(cfg_sequence)
    `uvm_declare_p_sequencer(my_sequencer)   // 宏：声明 p_sequencer 并自动做类型转换
    virtual task body();
        if (p_sequencer == null)
            `uvm_fatal("PSEQ", "p_sequencer is null")
        `uvm_info("PSEQ",
                  $sformatf("port_id=%0d", p_sequencer.port_id),  // 直接访问自定义字段
                  UVM_LOW)
    endtask
endclass
```

`uvm_declare_p_sequencer` 会尝试把框架提供的句柄转换成 `my_sequencer`。传来不兼容的非空类型时，宏会报 `DCLPSQ` fatal。传入 null 则还需要在使用前检查。

| 句柄 | 静态类型 | 用途 |
|------|----------|------|
| `m_sequencer` | `uvm_sequencer_base`（通用基类） | 通用 sequence 基础机制 |
| `p_sequencer` | 用户指定 sequencer 类型 | 访问自定义字段和子 sequencer |

如果一条 sequence 只是需要一个端口号，启动前直接给它的配置字段赋值也可以。这样换到另一种 sequencer 时还能复用。

### 6.4.5 sequence的派生与继承

同一个发包过程，有些测试需要正常校验，有些需要故意让校验出错。基类保留循环，把发一包的动作写成虚任务，派生类只重写这一步。

```systemverilog
class base_data_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "base_data_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(base_data_sequence)
    rand int unsigned count = 10;        // 默认发 10 包
    virtual task body();
        repeat (count)
            send_one();                  // 调虚方法（钩子：具体发什么由派生类定）
    endtask
    virtual task send_one();             // 默认实现：发正常包
        `uvm_do_with(req, { crc_err == 0; })
    endtask
endclass
```

**在派生类里改写发包动作**

```systemverilog
class error_data_sequence extends base_data_sequence;
    function new(string name = "error_data_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(error_data_sequence)
    virtual task send_one();             // 只覆盖 send_one：90% 正常、10% 错包
        `uvm_do_with(req, {
            crc_err dist {0 := 9, 1 := 1};
        })
    endtask
endclass
```

基类的 `body` 每次循环都调用虚任务 `send_one`。当实际对象是 `error_data_sequence` 时，执行的是派生类的版本。9∶1 给出的是每次随机化的权重，发十包可能一个错误也没有。若测试目标是恰好一个错误，还要明确指定出错的包号。

## 6.5 virtual sequence的使用

### 6.5.1 带双路输入输出端口的DUT

把第 2 章的环回 DUT 复制一组数据口，两路都能独立收发。教材在 test 中创建两个 `my_env`。每个环境都有自己的输入 agent、driver、sequencer 和输出检查路径。

```text
env0.i_agt.sqr → driver0 → DUT 端口 0 → env0.o_agt.mon
env1.i_agt.sqr → driver1 → DUT 端口 1 → env1.o_agt.mon
```

```systemverilog
// base_test 的 build_phase
env0 = my_env::type_id::create("env0", this);
env1 = my_env::type_id::create("env1", this);
```

两套环境使用相同的类，实例路径和接口不同。顶层要把 `input_if0` 配给 `uvm_test_top.env0.i_agt.*`，把 `input_if1` 配给 `uvm_test_top.env1.i_agt.*`，两个输出接口也分别设置。若只写一个覆盖两套环境的通配符，两路 driver 就可能在同一个接口上驱动。

### 6.5.2 sequence之间的简单同步

现在加一条要求，端口 0 必须先发完一帧最大载荷的包，端口 1 才能开始发包。后面两路可以并行。教材先让两个 sequence 共用一个事件。

```systemverilog
// 两个 sequence 都可见的作用域
event send_over;

// drv0_seq::body
`uvm_do_with(req, { payload.size() == 1500; })
-> send_over;
repeat (10) `uvm_do(req)

// drv1_seq::body
@send_over;
repeat (10) `uvm_do(req)
```

这里的“发完”以 driver 在最后一个字节之后调用 `item_done` 为准。若要求对端已经收到完整一包，就得等输出 monitor 的确认。

还有一个时序条件，端口 1 要先开始等事件。否则触发已经过去，再执行 `@send_over` 会一直等下一次。若想让迟到的一方也能知道首包已完成，可以保存一个共享标志，再用 `wait(first_done)`。

### 6.5.3 sequence之间的复杂同步

一次同步用一个事件还能看清。再加上“发完首包、两路并发、两路都结束后再发收尾包”，事件就多了起来。可以让一个 virtual sequence 负责这些先后关系，实际发包仍交给两路已有的 sequence。

**保存两路 sequencer 句柄**

```systemverilog
class my_vsqr extends uvm_sequencer;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(my_vsqr)
    my_sequencer p_sqr0;
    my_sequencer p_sqr1;
endclass
```

在 `base_test::build_phase` 中创建 `v_sqr`。等两个 env 的子组件都建好，再连接下面两个句柄。

```systemverilog
function void base_test::connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    v_sqr.p_sqr0 = env0.i_agt.sqr;
    v_sqr.p_sqr1 = env1.i_agt.sqr;
endfunction
```

**把发送次序写进同一处**

假设 `max_pkt_seq` 只发一帧载荷为 1500 字节的包，`drv_seq` 发一组普通包，`tail_seq` 发收尾包。这里的 `first`、`s0`、`s1` 和 `last_pkt` 是四个独立的 sequence 对象。

```systemverilog
class case0_vseq extends uvm_sequence;
    function new(string name = "case0_vseq");
        super.new(name);
    endfunction
    `uvm_object_utils(case0_vseq)
    `uvm_declare_p_sequencer(my_vsqr)
    virtual task body();
        max_pkt_seq first;
        drv_seq s0, s1;
        tail_seq last_pkt;

        `uvm_do_on(first, p_sequencer.p_sqr0)
        fork
            `uvm_do_on(s0, p_sequencer.p_sqr0)
            `uvm_do_on(s1, p_sequencer.p_sqr1)
        join
        `uvm_do_on(last_pkt, p_sequencer.p_sqr0)
    endtask
endclass
```

第一条宏返回后，端口 0 的首包已经完成。`fork` 开始两路并发传输，`join` 等较慢的一路完成。最后一条宏只在端口 0 运行。把同步条件写在这里，两条 `drv_seq` 就都不需要知道另一个端口的存在。

### 6.5.4 仅在virtual sequence中控制objection

前一节的子 sequence 由宏启动，教材版本中它们的 `starting_phase` 通常为空。如果每个子 sequence 都指望通过这个字段保持阶段，就可能一个 objection 都没提出。

将 `case0_vseq` 设为 virtual sequencer 的 `main_phase` 默认序列时，可以只在最外层的 `body` 里控制一次。

```systemverilog
if (starting_phase != null)
    starting_phase.raise_objection(this);

// 执行 6.5.3 中的首包、并行流量、收尾包，并等最后的检查完成。

if (starting_phase != null)
    starting_phase.drop_objection(this);
```

若改用 test 手工启动，直接在 test 的 `phase.raise_objection(this)` 与 `phase.drop_objection(this)` 之间调用 `vseq.start(v_sqr)`、等待检查条件即可。

例如下面这段配置写在 `base_test::build_phase` 中，`v_sqr` 是 `my_vsqr::type_id::create("v_sqr", this)` 创建的组件。

```systemverilog
uvm_config_db#(uvm_object_wrapper)::set(
    this, "v_sqr.main_phase", "default_sequence",
    case0_vseq::type_id::get()
);
```

检查日志时，应当看到的是最外层 sequence 提出一次 objection。端口 0 发完首包后，这个计数仍然保持，直到端口 1 和后续的收尾操作也完成。

### 6.5.5 在sequence中慎用fork join_none

把 DUT 扩成四路，常会想到在循环中用 `fork...join_none` 启动四条 sequence。父进程在循环结束后直接返回时，子进程很可能才刚开始。若外层接着撤销 objection，正在发的包就会被截断。

```systemverilog
virtual task body();
    drv_seq dseq[4];
    for (int i = 0; i < 4; i++) begin
        fork
            automatic int j = i;
            begin
                dseq[j] = drv_seq::type_id::create($sformatf("dseq%0d", j));
                dseq[j].start(p_sequencer.p_sqr[j], this);
            end
        join_none
    end
    wait fork;
endtask
```

这里假设四路版的 `my_vsqr` 声明了 `my_sequencer p_sqr[4]`。`automatic int j = i` 在创建分支时保存当前下标，避免四条线程都去读循环结束后的 4。`wait fork` 则保证当前进程派生的四条线程都结束后，`body` 才返回。

## 6.6 在sequence中使用config_db

### 6.6.1 在sequence中获取参数

sequence 是对象，没有独立的组件路径。若要让同一个 sequencer 上的不同序列共用包数配置，可以把 `m_sequencer` 传给 `get`。

```systemverilog
virtual task body();
    int packet_count;
    if (!uvm_config_db #(int)::get(
            m_sequencer,        // 用 m_sequencer 当 context（它在树上有路径）
            "",                 // 空串：从 m_sequencer 自己开始找
            "packet_count",
            packet_count)) begin
        `uvm_fatal("CFG", "packet_count not found")   // 找不到就 fatal
    end
    repeat (packet_count)
        `uvm_do(req)
endtask
```

test 设置包数时也使用这个 sequencer 的路径。

```systemverilog
uvm_config_db #(int)::set(
    this,
    "env.i_agt.sqr",        // set 在 sequencer 的路径上
    "packet_count",
    100
);
```

如果只有当前 test 关心包数，可以给 sequence 定义一个 `packet_count` 成员，启动前直接赋值。

```systemverilog
seq.packet_count = cfg.packet_count;   // 从配置对象取值，直接赋给字段
seq.start(env.i_agt.sqr);
```

### 6.6.2 在sequence中设置参数

假设 virtual sequence 想通知 `env0.scb` 流量已经开始。从根组件给出完整路径，可以这样写。

```systemverilog
uvm_config_db #(bit)::set(
    null,
    "uvm_test_top.env0.scb",
    "traffic_started",
    1'b1
);
```

若上下文换成 `m_sequencer`，UVM 会在路径前面再加上它的完整实例名。把绝对路径直接接到这里，实际就变成了两条路径拼在一起。接收端也要在配置变化后重新读取，先前存下来的 bit 不会自己改变。

### 6.6.3 wait_modified的使用

`wait_modified` 等待目标配置项被重新设置。比如配置通路打开以后才允许开始发包，可以先读一次当前值。若已经允许，直接发送，若还不允许，再等待修改通知。

```systemverilog
bit enabled;
while (!uvm_config_db#(bit)::get(m_sequencer, "", "enable_traffic", enabled)
       || !enabled) begin
    uvm_config_db#(bit)::wait_modified(m_sequencer, "", "enable_traffic");
end
send_one_item();
```

通知只说明有人写过这条配置。即使把 0 又写成 0，也可能唤醒等待者，所以收到通知后要回到循环条件，再读一次值。

## 6.7 response的使用

### 6.7.1 put_response与get_response

当 sequence 发出一笔读请求，driver 会去操作总线。若下一笔请求的地址取决于这次读回来的数据，sequence 就需要一条从 driver 返回的路径。

**在 sequence 中等待返回的读数据**

```systemverilog
class read_sequence extends uvm_sequence #(bus_item);
    function new(string name = "read_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(read_sequence)
    virtual task body();
        `uvm_do_with(req, {
            op == BUS_READ;                // 发一个读请求
        })
        get_response(rsp);                 // 阻塞等 driver 返回的 response
        `uvm_info("RSP",
                  $sformatf("read_data=0x%0h", rsp.rdata),   // 用 rsp 里的结果
                  UVM_LOW)
    endtask
endclass
```

读请求完成握手后，`get_response` 从当前 sequence 的响应队列取走一条返回。如果队列为空，这次调用就会等待。

**driver 在确认请求的同时返回读数据**

```systemverilog
task bus_driver::main_phase(uvm_phase phase);
    bus_item rsp;
    forever begin
        seq_item_port.get_next_item(req);   // 取请求
        drive_request(req);                 // 执行
        rsp = bus_item::type_id::create("rsp");   // 创建 response
        rsp.set_id_info(req);               // 让响应带上请求的两个 ID
        rsp.rdata  = sample_read_data();    // 填结果
        rsp.status = BUS_OK;
        seq_item_port.item_done(rsp);       // 完成请求 + 同时返回 response
    end
endtask
```

**两种返回时机**

```systemverilog
// 请求完成时，读数据已经就绪
seq_item_port.item_done(rsp);

// 请求先完成，响应稍后返回
seq_item_port.item_done();
// 等到读数据就绪，再填入先前保存好 ID 的 rsp。
seq_item_port.put_response(rsp);
```

`set_id_info(req)` 把请求的 sequence ID 和 transaction ID 复制给响应。前者帮助 sequencer 找到发起请求的 sequence。后者能让同一条 sequence 区分自己发出的多笔请求，例如 `get_response(rsp, saved_id)` 可以等待指定事务。

如果总线能先接受地址、稍后返回数据，driver 也可以先 `item_done()`，等读数据回来再 `put_response(rsp)`。应在释放请求之前保存关联信息和后续还要用的字段，避免 sequence 复用请求对象。

**两笔读请求，第二笔先回来**

设 R0 读地址 `0x20`，R1 读地址 `0x24`。若 driver 等每一笔读数据回来才调用 `item_done`，同一个顺序发送的 sequence 没法在 R0 等待期间发出 R1。若总线允许多笔在途，可以在请求被接收时确认请求，等响应到达后单独返回它。

```text
时刻      请求通道                     响应通道
 10       接受 R0，item_done()
 20       接受 R1，item_done()
 40                                    返回 R1，put_response(rsp1)
 60                                    返回 R0，put_response(rsp0)
```

下面假设两个请求对象分别保存在 `r0`、`r1` 中。请求对象由 sequencer 分配好事务 ID，driver 返回时按各自的原请求调用了 `set_id_info`。

```systemverilog
bus_item r0, r1, rsp0, rsp1;
`uvm_do_with(r0, { op == BUS_READ; addr == 'h20; })
`uvm_do_with(r1, { op == BUS_READ; addr == 'h24; })
get_response(rsp0, r0.get_transaction_id());
get_response(rsp1, r1.get_transaction_id());
```

在时刻 40，R1 的响应已经入队，第一条 `get_response` 仍在等 R0。到时刻 60，R0 也到了，两条调用就可以依次完成。去掉第二个参数，读到的顺序就是 R1、R0。这里的 transaction ID 是 UVM 对象中的标识，真实总线的响应如何与请求配对还要由 driver 按协议处理。

### 6.7.2 response的数量问题

默认情况下，一条 sequence 有自己的响应队列。若 driver 每次都用 `item_done(rsp)` 返回一笔，而这条 sequence 从来不取，响应就会累积。

**只发请求、不取响应会怎样？**

```systemverilog
repeat (100) begin
    `uvm_do(req)         // 发了 100 个请求
    // driver 每次都返回 rsp，但这里从不 get_response！← [2] 队列塞满 100 个没人取
end
```

教材版本的默认深度为 8。一直不取，收到第 9 条响应就可能报告队列溢出并丢掉响应。

**下一笔要用到读回值时，发一笔收一笔**

```systemverilog
repeat (100) begin
    `uvm_do(req)
    get_response(rsp);   // 发一个、收一个，队列永远不满
end
```

**能同时有多笔请求在途时，发送和接收分别进行**

```systemverilog
fork
    begin : send_thread
        repeat (100)
            `uvm_do(req)                // 只管发
    end
    begin : response_thread
        repeat (100) begin
            get_response(rsp);          // 并行地收
            process_response(rsp);
        end
    end
join
```

**调整响应队列深度**

```systemverilog
set_response_queue_depth(32);   // 把队列调大
```

若最多同时有 32 条返回还没处理，可以按这个上限预留空间。设成 -1 会取消深度限制，持续写入而没有读取仍会占用越来越多的内存。

### 6.7.3 response handler与另类的response

若请求和响应能并行流动，不想每发一条就停在 `get_response`，可以启用响应回调。开启后，框架把返回值直接交给 `response_handler`。

```systemverilog
class async_response_sequence extends uvm_sequence #(bus_item);
    function new(string name = "async_response_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(async_response_sequence)

    int unsigned received;
    virtual task pre_start();
        received = 0;
        use_response_handler(1);        // 默认关闭，必须显式开启
    endtask

    virtual function void response_handler(
        uvm_sequence_item response      // rsp 到达时自动调这个函数
    );
        bus_item typed_rsp;
        if (!$cast(typed_rsp, response)) begin   // 类型转换检查
            `uvm_error("RSP", "unexpected response type")
            return;
        end
        received++;
        `uvm_info("RSP", typed_rsp.sprint(), UVM_HIGH)
    endfunction

    virtual task body();
        repeat (100)
            `uvm_do(req)                // 只管发，rsp 到了自动走 handler
        wait (received == 100);  // 测试还应设置超时
    endtask
endclass
```

| 项目 | get_response | response_handler |
|---|---|---|
| 方式 | **主动等**（阻塞） | **被动收**（自动回调） |
| 场景 | 需要读回值再发下一笔 | 持续发送，响应到达时单独处理 |
| 是否阻塞 | 阻塞 body | 不阻塞（function） |

回调是函数，不能在里面等待时钟。耗时处理可以另外放到任务里。走 handler 的响应不会再排入普通响应队列，如果再对同一笔调用 `get_response`，就可能一直等不到。示例中假设每个请求恰好有一个响应，等 100 个都收到再让 sequence 结束。

教材还介绍了通过请求对象本身带回结果的做法。若 driver 在 `item_done()` 前就把读数据填进双方共享的 `req`，sequence 可以在 `finish_item` 返回后直接读取。要支持延迟响应和多笔在途，用独立响应对象更便于保留各自的结果。

### 6.7.4 rsp与req类型不同

读请求中需要地址和命令，响应中需要返回数据和状态码。可以把它们定义成两个类型，分别作为 REQ 和 RSP 传入。

**让返回对象有自己的类型**

```systemverilog
class read_sequence extends uvm_sequence #(
    bus_request,     // REQ 类型
    bus_response     // RSP 类型（独立）
);
    `uvm_object_utils(read_sequence)
    function new(string name = "read_sequence");
        super.new(name);
    endfunction
    virtual task body();
        `uvm_do_with(req, { op == READ; })
        get_response(rsp);             // 收的是 bus_response
    endtask
endclass
```

sequencer 和 driver 的参数顺序也都是请求在前、响应在后。

```systemverilog
class bus_sequencer extends uvm_sequencer #(
    bus_request, bus_response
);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
endclass
class bus_driver extends uvm_driver #(
    bus_request, bus_response
);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
endclass
```

此时 `req` 是 `bus_request`，`rsp` 是 `bus_response`。即使它们的数据字段完全不同，响应仍然可以通过 `set_id_info(req)` 找到原来的请求。

## 6.8 sequence library

### 6.8.1 随机选择sequence

已经写好了短包、长包和 CRC 错包三种 sequence，想让每次测试随机选一种，可以把这些类型登记到同一个 sequence library。

```systemverilog
class traffic_sequence_library extends uvm_sequence_library #(
    my_transaction
);
    `uvm_object_utils(traffic_sequence_library)
    `uvm_sequence_library_utils(traffic_sequence_library)
    function new(string name = "traffic_sequence_library");
        super.new(name);
        init_sequence_library();          // 初始化已注册的 sequence 类型
    endfunction
endclass
```

在短包类里加一行 `uvm_add_to_seq_lib`，把它登记到刚才定义的库里。长包和 CRC 错包也可以用同样的方式登记。

```systemverilog
class short_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "short_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(short_sequence)
    `uvm_add_to_seq_lib(short_sequence, traffic_sequence_library)
    virtual task body();
        `uvm_do_with(req, {
            payload.size() inside {[46:128]};
        })
    endtask
endclass
```

创建并随机化这个库，再像启动一条普通 sequence 那样调用 `start`。

```systemverilog
traffic_sequence_library lib;
lib = traffic_sequence_library::type_id::create("lib");
if (!lib.randomize()) `uvm_fatal("LIB", "randomization failed")
lib.start(env.i_agt.sqr);
```

如果只登记了短包这一种类型，每次选到的都会是它。登记三种后，库才能在三种场景中进行选择。像 6.4.1 节那样规定“错包之后紧跟一个好包”时，把顺序写在父序列里更清楚。

---

### 6.8.2 控制选择算法

把三种场景记作 A、B、C。每次选完能不能立刻再选到同一个场景，由 `selection_mode` 决定。

| 模式 | 含义 |
|------|------|
| `UVM_SEQ_LIB_RAND` | 每次随机选择，可重复 |
| `UVM_SEQ_LIB_RANDC` | 随机循环，一轮选完后再开始下一轮 |
| `UVM_SEQ_LIB_ITEM` | 直接随机生成 item |
| `UVM_SEQ_LIB_USER` | 使用用户自定义选择算法 |

```systemverilog
lib.selection_mode = UVM_SEQ_LIB_RANDC;
```

例如第一轮选出了 B、A、C。`RAND` 模式也可能连续三次选中 B。`RANDC` 关心的是序列的选择顺序，至于长包序列有没有产生边界长度，还要看这一轮实际生成的报文。

---

### 6.8.3 控制执行次数

如果希望每次仿真从库里选 20 到 50 次，就在随机化前设置上下限。

```systemverilog
lib.min_random_count = 20;
lib.max_random_count = 50;
```

设置好上下限，再对 library 随机化，然后调用 `start`。这里的 20～50 指一次运行中选择并执行的序列次数。某条序列一次就能发送十个包，所以它和实际发出的报文数是两个不同的量。
