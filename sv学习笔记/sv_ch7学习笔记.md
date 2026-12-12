# SystemVerilog 第7章 线程以及线程间的通信

## 7.1 线程的使用

### 7.1.1 使用fork...join和begin...end

先看教材中几条分支有不同延时的例子。把最外面的 initial 当作父线程，fork 中每条独立语句各自启动一个子线程。第三条分支用 begin 和 end 包起来，里面的两次打印仍然按顺序发生。

```systemverilog
initial begin
    $display("@%0t start", $time);
    #10 $display("@%0t before fork", $time);
    fork
        #50 $display("@%0t branch A", $time);
        #10 $display("@%0t branch B", $time);
        begin
            #30 $display("@%0t branch C1", $time);
            #10 $display("@%0t branch C2", $time);
        end
    join
    $display("@%0t after join", $time);    // t=60 时执行
end
```

父线程在时刻 10 进入 fork。B 在 20 打印，C1 在 40、C2 在 50 打印，最慢的 A 到 60 才结束。因此父线程在 60 继续执行。把结尾的 join 换掉，三条分支的工作内容相同，变化的是父线程何时继续。

| 语句 | 父线程行为 | 适用场景 |
|------|----------|---------|
| `fork...join` | 等待**所有**子线程完成 | 多个任务全部完成后再继续 |
| `fork...join_none` | **不等待**，立即继续 | 后台启动 monitor/driver/generator |
| `fork...join_any` | 等待**第一个**子线程完成 | 超时检测、先到先服务 |

### 7.1.2 使用fork...join_none来产生线程

```systemverilog
// join_none：最常用的测试平台形式
fork
    #10 $display("@%0t child", $time);
join_none
$display("@%0t parent continues immediately", $time);
// 输出：@0 parent continues immediately  →  @10 child

```

父线程继续执行时，刚刚派生的子线程还没开始。等父线程发生阻塞或执行结束，子线程才有机会运行。后面循环变量的例子就和这个时刻有关。

### 7.1.3 使用fork...join_any实现线程同步

```systemverilog
fork
    #100 $display("timeout");
    wait (done == 1);
join_any
$display("one branch finished");
```

假设 done 在 20 个时间单位时到来，父线程就能往下走，但等待 100 个单位的分支还在，之后仍会打印 timeout。若只想保留先发生的结果，需要像 7.2 节那样停止另一个分支。

### 7.1.4 在类中创建线程

发生器的构造函数负责保存配置和连接。等所有对象都已建好，测试再调用 run 启动生成线程。下面假设已经定义了可随机化的 Packet 类。

```systemverilog
class Generator;
    task run(int n);
        fork
            repeat (n) begin
                Packet p = new();            // 每次循环必须 new()
                if (!p.randomize()) $fatal(1, "No packet");
                transmit(p);
            end
        join_none                            // 非阻塞启动
    endtask

    task transmit(Packet p);
        // ... 驱动 DUT 接口 ...
    endtask
endclass

Generator gen = new();
initial begin
    gen.run(10);                             // 启动 10 个事务，不阻塞
    // ... 同时启动其他组件 ...
end
```

### 7.1.5 动态线程

有的测试一开始并不知道要同时等待几笔响应。可以每收到一项新任务，就创建一个独立的等待线程。下面用不同延迟模拟三笔响应，观察等待顺序与完成顺序的区别。

```systemverilog
task automatic check_trans(input int id, input int delay_count);
    fork
        begin
            #(delay_count);
            $display("@%0t response %0d", $time, id);
        end
    join_none
endtask

initial begin
    check_trans(0, 30);
    check_trans(1, 10);
    check_trans(2, 20);
    wait fork;
end
```

每次调用都有自己的一份 id 和 delay_count。父线程很快就启动了三次检查，接着等待它们结束。输出编号依次为 1、2、0。

### 7.1.6 线程中的自动变量

```systemverilog
// 三个子线程读取同一个 j
program no_auto;
    initial begin
        for (int j = 0; j < 3; j++)
            fork
                $write(j);
            join_none
        wait fork;
        $display;                       // 333
    end
endprogram

// 正确：每轮循环创建局部副本
program automatic bug_free;
    initial begin
        for (int j = 0; j < 3; j++) begin
            int k = j;                       // 保存 j 的副本
            fork
                $write(k);
            join_none
        end
        wait fork;
        $display;                       // 0、1、2 各出现一次，顺序不限
    end
endprogram
```

第一段代码在整个 for 循环中没有阻塞，三个子线程开始执行时，j 已经是 3。第二段把 j 的值提前存到自动变量 k，每进入一次循环体就有一份新副本。若把初始化挪进子线程的 begin 块，取值又会推迟到子线程启动时。

### 7.1.7 等待所有衍生线程

`wait fork` 等待调用进程已经派生且仍在运行的所有直接子进程。它没有指明某一组 fork 的名字。如果同一个进程之前启动过一个永不退出的时钟或监视器，等待范围就比想象的大。需要分组等待时，可以用额外的进程隔开。

### 7.1.8 在线程间共享变量

自动变量解决的是每轮都有自己的存储。若存进去的是对象句柄，两个局部变量仍可能引用同一个对象。把报文交给并发线程前，要决定后面是否还会修改它，必要时先复制一份。

---

## 7.2 停止线程

### 7.2.1 停止单个线程

最容易观察的是一次性的计时器。给它起一个名字，收到应答后就可以停止这一次计时。

```systemverilog
initial begin
    fork
        begin : timer
            #1000;
            $error("No response");
        end
        begin
            @response;
            disable timer;
        end
    join
end
```

这个例子只展示应答先到时怎样取消计时器。若一直没有应答，另一个分支还会等下去。实际写超时检查，要让两条分支中的任何一条都能结束等待。

### 7.2.2 停止多个线程

```systemverilog
task automatic receive_with_timeout();
    bit received = 0;
    fork
        begin
            fork
                begin
                    receive_packet();
                    received = 1;
                end
                #1us;
            join_any
            disable fork;
        end
    join
    if (!received) $error("No packet within 1 us");
endtask
```

外层 fork 里只有一个 begin 块，它为这次等待创建了独立的进程。内层谁先完成，这个进程就执行 `disable fork`，清理它自己尚未结束的后代。之前由测试启动的其他监视线程仍然保留。这里假设数据不会恰好在超时边界到达。若有这种可能，先按规格约定边界是否算成功，再用同一个采样事件判断。

---

## 7.3 线程间的通信

| 机制 | 线程在等什么 | 先发生、后等待时会怎样 |
|---|---|---|
| `event` | 一次通知 | `@e` 会错过先前的触发 |
| `semaphore` | 可用的钥匙 | 归还的钥匙留在池中，可供之后的请求使用 |
| `mailbox` | 一笔消息或空位 | 放进去的消息会保留，直到接收方取走 |

---

## 7.4 事件

用一个事件表示“发生器发完了最后一笔”，等待者就得考虑自己从什么时候开始等。事件不保存报文内容，也不累计触发次数。

### 7.4.1 在事件的边沿阻塞

```systemverilog
event done;
initial begin
    #10 -> done;
end
initial begin
    #20;
    @done;
    $display("Observed done");
end
```

第一个线程在时刻 10 触发。第二个线程到 20 才开始等待，错过了唯一的一次触发。即使两个线程都在时刻 10 运行，若触发语句先执行，等待语句同样会错过它。

### 7.4.2 等待事件的触发

```systemverilog
event e1, e2;
initial begin
    -> e1;
    wait(e2.triggered);
    $display("after trigger");     // 两个线程都能执行到这里
end
initial begin
    -> e2;
    wait(e1.triggered);
    $display("after trigger");
end
```

`triggered` 在事件触发的整个仿真时间槽内保持为真。两个 initial 都在同一时刻启动，先后次序不会改变结果。若像前一节那样晚了 10 个时间单位才开始等，就需要一个持久的完成标志或一条信箱消息。

### 7.4.3 在循环中使用事件

```systemverilog
// 反例。事件一触发，下面的循环可能在同一时间槽内反复执行
forever begin
    wait(handshake.triggered);  // 本时间槽内仍为真，循环可能无法前进
    process_in_zero_time();
end

```

一旦 `handshake.triggered` 为真，它在当前时间槽内都会保持为真。若处理函数不消耗时间，下一轮 `wait` 也会立即通过，仿真时间就无法推进。希望每次处理完再等新的通知，可以单独改写为下面的循环。

```systemverilog
forever begin
    @handshake;
    process_in_zero_time();
end
```

### 7.4.4 传递事件

把事件传给发生器的构造函数。发生器只知道要触发 `done`，不用知道外面的程序叫什么、位于哪个层次。

```systemverilog
class Generator;
    event done;
    function new(event done);
        this.done = done;
    endfunction
    task run();
        fork
            begin
                // 这里完成事务生成
                -> done;           // 通知外部：完成
            end
        join_none
    endtask
endclass

program automatic test;
    event gen_done;
    Generator gen = new(gen_done);  // 传入事件句柄
    initial begin
        gen.run();
        wait(gen_done.triggered);
    end
endprogram
```

传入构造函数的事件和测试程序中的 gen_done 指向同一事件。若需要等好几个发生器都完成，而且各自完成的时刻相差很远，可以让它们各自返回一条带编号的消息，计数收齐后再结束。后面的信箱可以保存这些消息。

---

## 7.5 旗语

### 7.5.1 旗语的操作

假设两个线程都要执行一次“送地址，再送数据”。若 A 刚送完地址，B 又把地址改掉，A 的数据就会写错地方。用带一把钥匙的旗语（semaphore）保护这两步，就能让一次访问完整执行。

```systemverilog
semaphore bus_lock = new(1);

task automatic send_trans(input int addr, input int data);
    bus_lock.get(1);
    send_address(addr);
    send_data(data);
    bus_lock.put(1);
endtask

initial fork
    send_trans('h10, 'haa);
    send_trans('h20, 'hbb);
join
```

`get` 在没有钥匙时等待，`try_get` 则立即报告有没有取到。上例中的两次调用谁先运行都可以，关键是送地址和送数据之间始终持有钥匙。

### 7.5.2 带多个钥匙的旗语

如果同时有两条等价的资源可用，可以建立 `new(2)`。每个任务只申请一把时，最多允许两个任务进入。遇到提前返回、报错或超时，还要检查取走的钥匙有没有归还。旗语不会替程序维护初始容量上限。

---

## 7.6 信箱

事件通知某件事发生，旗语控制谁能使用资源。若还要把一笔带地址和数据的事务从发生器传给驱动器，信箱（mailbox）可以同时完成传递和等待。

| 操作 | 正常结果 | 无法立即完成时 |
|---|---|---|
| `put(t)` | 消息放在队尾 | 满时等待 |
| `get(t)` | 取走队首消息 | 空时等待 |
| `peek(t)` | 查看队首，保留消息 | 空时等待 |
| `try_put / try_get / try_peek` | 尝试相同操作 | 立即返回状态 |

### 7.6.1 测试平台里的信箱

```systemverilog
class Generator;
    mailbox #(Transaction) mbx;
    function new(mailbox #(Transaction) mbx); this.mbx = mbx; endfunction

    task run(int count);
        Transaction tr;
        repeat (count) begin
            tr = new();               // 每次必须 new 新对象！
            if (!tr.randomize()) $fatal(1, "No transaction");
            mbx.put(tr);              // 放入信箱
        end
    endtask
endclass

class Driver;
    mailbox #(Transaction) mbx;
    function new(mailbox #(Transaction) mbx); this.mbx = mbx; endfunction

    task run(int count);
        Transaction tr;
        repeat (count) begin
            mbx.get(tr);              // 从信箱取出
            drive_to_dut(tr);         // 驱动 DUT
        end
    endtask
endclass

// 在测试程序的 initial 块中创建并连接两端
initial begin
    automatic mailbox #(Transaction) mbx = new();
    automatic Generator gen = new(mbx);
    automatic Driver drv = new(mbx);
    fork
        gen.run(8);
        drv.run(8);
    join
end
```

这里假设 Driver 已实现 `drive_to_dut`。发生器每次循环都创建新对象，因为信箱中排队的是句柄。若一直修改同一个对象，驱动器来取第一笔时，它的内容可能早已被最后一笔改掉。

### 7.6.2 定容信箱

不带参数的 `new()` 创建无界信箱。用 `new(1)` 限定一个位置，第二次放入消息时会发生什么？

```systemverilog
module mailbox_demo;
    timeunit 1ns;
    timeprecision 1ps;
    mailbox #(int) mb = new(1);
    initial fork
        begin
            mb.put(12);
            mb.put(34);
            $display("%0d ns second put finished", $time);
        end
        begin
            int value;
            repeat (2) begin
                #5ns;
                mb.get(value);
                $display("%0d ns got %0d", $time, value);
            end
        end
    join
endmodule
```

0 ns 放进 12，信箱满了。5 ns 消费者取走 12，第二个 put 才能返回。10 ns 消费者取出 34。5 ns 的两条打印先后可能互换，但第二次 put 不可能在 0 ns 完成。

### 7.6.6 使用两个信箱来实现线程的同步

消息被取走时，驱动器可能才刚开始操作总线。若发生器要等总线真正完成，可以再开一只响应信箱。

```text
发生器  ── request.put     → request.get ── 驱动器
发生器  ←─ response.get    ← response.put ─ 驱动完成
```

---

## 7.7 构筑带线程并可实现线程间通信的测试程序

把前面的三个机制放进一个小程序。发生器产生五笔访问，驱动器每笔花 10 个时间单位。gen_done 表示“最后一笔已放进信箱”，最终的 wait fork 则保证消费也结束了。

```systemverilog
program automatic tb;
    class Transaction;
        rand bit [7:0] addr;
        rand bit [7:0] data;
    endclass

    mailbox #(Transaction) mbx;
    semaphore bus_sem;    // 旗语：总线互斥（1 把钥匙）
    event gen_done;       // 事件：generator 完成通知

    task generator(int n);   // 生产者：产生 n 个事务
        Transaction tr;
        repeat (n) begin
            tr = new();
            if (!tr.randomize()) $fatal(1, "Randomization failed");
            $display("@%0t GEN put addr=%0h data=%0h", $time, tr.addr, tr.data);
            mbx.put(tr);     // 放进信箱（driver 会来取）
        end
        -> gen_done;         // 触发事件：告诉主线程"我发完了"
    endtask

    task driver(int n);      // 消费者：取事务并"驱动"
        Transaction tr;
        repeat (n) begin
            mbx.get(tr);     // 从信箱取（没货就阻塞等）
            bus_sem.get(1);  // 拿总线钥匙（互斥，防止两个 driver 同时用总线）
            $display("@%0t DRV drive addr=%0h data=%0h", $time, tr.addr, tr.data);
            #10;
            bus_sem.put(1);  // 用完还钥匙
        end
    endtask

    initial begin
        mbx = new();
        bus_sem = new(1);    // 初始化：1 把钥匙
        fork
            generator(5);    // 并发启动：生产 5 个
            driver(5);       // 并发启动：消费 5 个
        join_none            // 不等待两个线程
        wait(gen_done.triggered);
        wait fork;           // 等所有派生线程结束
        $display("@%0t all threads finished", $time);
    end
endprogram
```

| 对应关系 | 知识点 |
|---------|--------|
| `fork...join_none` | generator 和 driver 并发运行 |
| `mailbox mbx` | Generator → Driver 传递事务 |
| `semaphore bus_sem` | Driver 使用总线前获取钥匙 |
| `event gen_done` | Generator 完成通知主线程 |
| `wait fork` | 等待所有派生线程结束 |
