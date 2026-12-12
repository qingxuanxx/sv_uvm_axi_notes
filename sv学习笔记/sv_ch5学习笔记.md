# SystemVerilog 第5章 面向对象编程基础

## 5.1 概述

假设用三个平行数组保存 100 笔总线事务。下标相同的地址、数据和命令才属于同一笔。

```systemverilog
bit [31:0] addr_array[100];
bit [31:0] data_array[100];
bit [3:0]  cmd_array[100];
```

现在想把第 3 笔和第 8 笔对调，就得把三个数组都交换一次。万一漏掉命令数组，地址和数据都没错，操作类型却对不上。把一笔事务的三个字段放进同一个类，后面只需要交换两个对象的句柄。

```systemverilog
class Transaction;                 // 类：把数据 + 操作封装在一起
    bit [31:0] addr;
    bit [31:0] data;
    bit [3:0]  cmd;

    function void display();       // 类的方法：操作自己的成员
        $display("addr=%h, data=%h", addr, data);
    endfunction
endclass
```

现在只要拿到一笔 Transaction，就可以调用它自己的 display 方法。打印格式改了，也只需要在一处调整。

---

## 5.2 考虑名词，而非动词

假设要追加一个“检查错误校验码”的测试。先列出会用到的对象，想清楚每个对象需要知道哪些信息，后面写方法就容易了。

| 传统思路 | OOP 思路 |
|---------|---------|
| 关注操作流程 | 关注对象和对象之间的关系 |
| 直接操作信号 | 操作 transaction |
| 代码耦合度高 | 组件边界清晰 |
| 难复用 | 易复用 |

| 组件 | 作用 |
|------|------|
| Generator | 产生 transaction |
| Driver | 把 transaction 转换成 DUT 输入信号 |
| Monitor | 从 DUT 输出信号中采样并还原 transaction |
| Scoreboard | 比较实际结果和期望结果 |

```systemverilog
class Generator;
    Transaction tr;

    function Transaction create();   // 方法返回 Transaction 句柄
        tr = new();                  // new 创建对象
        tr.addr = 32'h1000;
        tr.data = 32'h55aa;
        return tr;                   // 返回句柄
    endfunction
endclass
```

例如 Generator 负责选择这次发什么内容。Driver 不需要知道报文是随机生成的，还是从文件中读出来的，只要双方约定用同一种 Transaction 即可。

---

## 5.3 编写第一个类（Class）

以包含地址和八个数据字的事务为例。下面保留教材的 crc 字段名，计算时用异或演示方法如何访问成员。真正计算某种协议的 CRC，还需要按规定的多项式、初值和位序实现。

```systemverilog
class Transaction;
    bit [31:0] addr, crc, data[8];

    function void display();               // 打印方法
        $display("Transaction addr=%h", addr);
    endfunction : display

    function void calc_crc();              // 用异或演示校验字段的更新
        crc = addr;
        foreach (data[i])
            crc ^= data[i];                // 逐个异或
    endfunction : calc_crc
endclass : Transaction
```

调用 `tr.calc_crc()` 时，方法读的是 tr 指向的这笔事务里的地址和数据。下一笔报文可以有相同的字段名，却保存不同的数据。

---

## 5.4 在哪里定义类

一个类只在某个小测试里使用，可以定义在相应的 module 或 program 中。若发生器、驱动器和监视器都要用 Transaction，把它放进同一个 package，再由各处导入，就能共享同一份类型定义。

```systemverilog
package trans_pkg;                // package：把类打包，供多处 import
    class Transaction;
        bit [31:0] addr;
        bit [31:0] data;
    endclass
endpackage

program automatic tb;
    import trans_pkg::*;         // import 后直接用 Transaction
    initial begin
        Transaction tr = new();
    end
endprogram
```

---

## 5.5 OOP术语

| 术语 | 英文 | 含义 | 类比 Verilog |
|------|------|------|-------------|
| 类 | Class | 定义对象模板 | module |
| 对象 | Object | 类的一个实例 | module instance |
| 句柄 | Handle | 指向对象的引用 | 实例名 / 指针类比 |
| 属性 | Property | 类中的变量 | reg/wire |
| 方法 | Method | 类中的 task/function | task/function |
| 原型 | Prototype | 方法声明头 | 函数声明 |

**类、对象、句柄的关系**

```systemverilog
Transaction tr;  // tr 是句柄（初始为 null）
tr = new();       // new 后才创建对象
tr.addr = 32'h10; // 通过句柄访问对象
```

例如 `Transaction a, b;` 声明了两个句柄。要知道有几个对象，得接着看调用了几次 `new()`，还要看后面有没有把一个句柄赋给另一个。

---

## 5.6 创建新对象

### 5.6.1 没有消息就是好消息

只写类的字段而不自定义构造函数，仍然可以调用 `new()`。仿真器不会自动打印“对象已经创建”，可通过下面的默认值理解这一刻对象里的内容。

```systemverilog
Transaction tr;  // 声明句柄（初始 null）
tr = new();       // 创建对象：分配空间、初始化、返回句柄
```

| 类型 | 默认值 |
|------|--------|
| 二值变量 `bit` | `0` |
| 四值变量 `logic` | `X` |
| 句柄 | `null` |

### 5.6.2 定制构造函数（Constructor）

构造函数名字固定为 `new`，不能有返回类型。

```systemverilog
class Transaction;
    logic [31:0] addr;
    logic [31:0] data[8];

    function new(logic [31:0] a = 32'h0, logic [31:0] d = 32'h5);
        addr = a;
        foreach (data[i])
            data[i] = d;
    endfunction
endclass

Transaction tr;
initial begin
    tr = new(32'h2000);  // addr=2000, data 使用默认值 5
end
```

### 5.6.3 将声明和创建分开

`Transaction tr = new();` 适合构造参数已经齐备的情形。若地址要从配置文件读取，就先声明句柄，在读取成功后再执行 `tr = new(base_addr);`，此时构造函数能拿到正确的参数。

### 5.6.4 new（）和new[]的区别

| 写法 | 作用 | 示例 |
|------|------|------|
| `new()` | 创建一个类对象 | `tr = new();` |
| `new[10]` | 创建动态数组空间 | `arr = new[10];` |

### 5.6.5 为对象创建一个句柄

```systemverilog
Transaction t1, t2;

initial begin
    t1 = new();   // t1 指向对象A
    t2 = t1;      // t1 和 t2 都指向对象A（句柄复制，不是对象复制）
    t1 = new();   // t1 指向对象B，t2 仍指向对象A
end
```

| 语句 | 含义 |
|------|------|
| `t2 = t1;` | 复制句柄，不复制对象 |
| `t1 = new();` | t1 改指向新对象 |

---

## 5.7 对象的解除分配（deallocation）

SystemVerilog 会自动回收不再被句柄引用的对象。

```systemverilog
Transaction t;
initial begin
    t = new();   // 创建第一个对象
    t = new();   // 第一个对象没有句柄指向 → 可被回收
    t = null;    // 若没有其他引用，第二个对象也可被回收
end
```

如果发送队列里还留着这笔事务，局部句柄赋成 null 后，队列仍然可以访问它。排查仿真占用内存持续增加时，可以先看看有没有只入队、从来不出队的历史记录。

---

## 5.8 使用对象

下面沿用带 display 方法的版本。点号左边选定对象，右边才是要访问的数据或方法。

```systemverilog
Transaction tr;
initial begin
    tr = new();
    tr.addr = 32'h42;    // 直接访问变量
    tr.display();         // 调用方法
end
```

构造错误激励时，先计算正确的校验字段，再执行 `tr.crc ^= 1;` 翻转其中一位。这样能确定注入了一处错误。直接写入固定常数，有可能恰巧等于这笔报文的正确校验结果。

---

## 5.9 静态变量和全局变量

### 5.9.1 简单的静态变量

假设想让每笔事务都有独立的编号。下一次可用的编号需要所有对象共享，已经分配的编号却属于每笔事务自己。把 count 声明成 static，把 id 声明成普通成员，就能分别保存这两种信息。相比在类外放一个全局计数器，这个计数器的用途和作用域都更明确。

```systemverilog
class Transaction;
    static int count = 0;  // 所有实例共享，只存一份
    int id;                // 每个实例独有

    function new();
        id = count++;      // 为每个对象分配唯一 ID
    endfunction
endclass

Transaction t1, t2;
initial begin
    t1 = new();  // id=0, count=1
    t2 = new();  // id=1, count=2
end
```

### 5.9.2 通过类名访问静态变量

`count` 统计的是这个类创建过多少个对象。即使还没有可以使用的对象句柄，也能通过 `Transaction::count` 读它。写成 `t1.count` 时，读到的仍是大家共用的那一份。

```systemverilog
$display("count=%0d", Transaction::count);  // 推荐
$display("count=%0d", t1.count);           // 可以但不推荐
```

### 5.9.3 静态变量的初始化

统计总共创建过多少个对象时，可以在静态变量声明处把计数器置零。若在构造函数里清零，每次 `new()` 都会把旧记录擦掉。

### 5.9.4 静态方法

```systemverilog
class Transaction;
    static int count = 0;

    static function void display_count();
        $display("count=%0d", count);    // 可以访问静态变量
    endfunction
endclass

module count_demo;
    initial Transaction::display_count();  // 还没有实例，输出 count=0
endmodule
```

调用静态方法时没有隐含的 this。要读取某个实例的 id，可以把那个对象的句柄作为参数传入。

---

## 5.10 类的方法

类中的 `task` 或 `function` 称为**方法（Method）**，可以直接访问类成员。

```systemverilog
class Transaction;
    bit [31:0] addr, crc, data[8];

    function void display();       // 类方法：访问自身成员（this 隐含）
        $display("addr=%h crc=%h", addr, crc);
    endfunction
endclass
```

在类的方法中直接写 addr，读到的是当前对象的成员。类方法的形参和局部变量默认是自动存储的，两次调用可以各有一份局部数据。

---

## 5.11 在类之外定义方法

当类变大时，可以在类内写方法原型，在类外写方法体。

```systemverilog
class Transaction;
    bit [31:0] addr, crc;

    extern function void display();   // 原型声明
endclass

function void Transaction::display();  // 类外实现，必须加 类名::
    $display("addr=%h crc=%h", addr, crc);
endfunction
```

| 常见错误 | 说明 |
|---------|------|
| 忘记写 `Transaction::` | 方法变成全局函数，无法访问类成员 |
| 原型和实现不匹配 | 返回类型、参数列表必须完全一致 |

---

## 5.12 作用域规则

在方法体里，名字先在局部作用域查找。如果构造函数的参数也叫 addr，直接写 `addr = addr;` 会把形参赋给它自己。怎样指明左边的 addr 属于对象？

### 5.12.1 this是什么

`this` 就是当前对象的句柄。同一个构造函数被不同对象调用时，`this.addr` 访问的也是各自的地址。

```systemverilog
class Transaction;
    bit [31:0] addr;

    function new(bit [31:0] addr);
        this.addr = addr;  // this.addr = 成员变量, addr = 参数
    endfunction
endclass
```

---

## 5.13 在一个类内使用另一个类

```systemverilog
class Statistics;
    time startT, stopT;

    function void start();
        startT = $time;
    endfunction
endclass

class Transaction;
    bit [31:0] addr;
    Statistics stats;        // 句柄

    function new();
        stats = new();       // 每笔事务单独保存起止时间
    endfunction
endclass

module stats_demo;
    initial begin
        Transaction tr;
        tr = new();
        tr.stats.start();
    end
endmodule
```

`Statistics stats;` 只声明了句柄。上面的构造函数给它创建了一个对象，所以在调用 `tr.stats.start()` 时，这条访问路径上的两个句柄都有效。

当多个 Transaction 都持有 Statistics 句柄时，要决定统计信息是按事务独立保存，还是由几个事务共同更新同一个统计对象。这个选择会直接影响后面怎样复制报文。

---

## 5.14 理解动态对象

在 OOP 中，对象是在仿真运行过程中动态创建的。一个 testbench 可以创建成百上千个 transaction 对象，但实际代码里可能只有几个句柄在操作它们。

| 项目 | Verilog module | SystemVerilog class |
|------|---------------|-------------------|
| 实例创建时间 | 编译/展开时 | 仿真运行时 |
| 数量是否固定 | 固定 | 可动态变化 |
| 主要用途 | 描述硬件结构 | 描述测试平台对象 |

### 5.14.1 将对象传递给方法

默认的 input 传入一份句柄副本。两个句柄指向同一个对象，因此方法可以通过副本更新报文时间戳。

```systemverilog
task transmit(Transaction t);
    t.stats.startT = $time;  // 可以修改对象成员
    // t = new();            // 只修改局部句柄，不影响外部
endtask

Transaction tr = new();
transmit(tr);  // tr 指向的对象被修改
```

### 5.14.2 在任务中修改句柄

```systemverilog
function automatic void create_local(input Transaction tr);
    tr = new();     // 只替换局部的句柄
endfunction

function automatic void create_for_caller(ref Transaction tr);
    tr = new();     // 替换调用者持有的句柄
endfunction
```

如果想把新建对象交回去，还可以用 output 参数，或者让函数直接返回 Transaction。选 ref 的理由是需要在方法内直接操作调用者的变量。

### 5.14.3 在程序中修改对象

```systemverilog
// 错误：反复修改同一个对象
task automatic generator_bad(int n);
    Transaction t = new();
    repeat (n) begin
        t.addr = $random();
        transmit(t);           // 传入的都是同一个对象
    end
endtask

// 正确：每次循环创建新对象
task automatic generator_good(int n);
    Transaction t;
    repeat (n) begin
        t = new();             // 每次创建新对象
        t.addr = $random();
        transmit(t);
    end
endtask
```

假设 transmit 把句柄保存到队列，等整批报文生成完再检查。第一种写法入队 n 次，却一直指向同一个对象，最后看到的都可能是最后一个地址。第二种写法在循环内创建对象，之前的记录就能保留下来。

### 5.14.4 句柄数组

```systemverilog
Transaction fixed_tr[10];   // 容量固定，初始有 10 个空句柄
Transaction dynamic_tr[];   // 长度待定

initial begin
    foreach (fixed_tr[i]) begin
        fixed_tr[i] = new();
        fixed_tr[i].addr = i;
    end

    dynamic_tr = new[10];
    foreach (dynamic_tr[i])
        dynamic_tr[i] = new();
end
```

`new[10]` 分配了 10 个句柄位置。循环里的 `new()` 才为每个位置创建对象。

---

## 5.15 对象的复制

### 5.15.1 使用new操作符复制一个对象

`new src` 创建了一个新的外层对象。普通字段按值复制，`stats` 这样的成员复制的是句柄。于是修改 `dst.stats.startT` 后，沿着 `src.stats` 读到的时间也变成了 96。

```systemverilog
Transaction src = new();
Transaction dst = new src;   // 浅复制：只复制顶层变量
// src.stats 和 dst.stats 指向同一个 Statistics 对象！
dst.stats.startT = 96;
$display("%t", src.stats.startT);  // 输出 96，两边都被改了
```

### 5.15.2 编写自己的简单复制函数

只有地址、数据这类值字段时，创建目标对象再逐项赋值就能得到独立副本。例如下面的方法写在 `Transaction` 类里。

```systemverilog
function Transaction copy();
    Transaction dst = new();
    dst.addr = addr;
    dst.data = data;
    dst.cmd  = cmd;
    return dst;
endfunction
```

如果类里还记录对象编号，可以让构造函数给新对象分配新编号。这样比较两份数据时，就能从日志看出它们来自两个不同的对象。

### 5.15.3 编写自己的深层复制函数

有了 stats 这个嵌套对象后，还要决定它是否跟着复制。下面让每个对象负责复制自己的字段，外层调用内层的 copy 方法。

```systemverilog
class Statistics;
    time startT, stopT;

    function Statistics copy();
        copy = new();
        copy.startT = startT;
        copy.stopT  = stopT;
    endfunction
endclass

class Transaction;
    bit [31:0] addr, crc, data[8];
    Statistics stats;
    static int count = 0;
    int id;

    function new();
        stats = new();
        id = count++;
    endfunction

    function Transaction copy();
        copy = new();                 // 创建新对象（id 自动递增）
        copy.addr = addr;
        copy.crc  = crc;
        copy.data = data;
        copy.stats = stats.copy();    // 递归深复制内部对象
    endfunction
endclass
```

| 操作 | 写法 | 顶层对象 | stats 对象 |
|---|---|---|---|
| 句柄赋值 | `dst = src;` | 共用 | 共用 |
| 浅复制 | `dst = new src;` | 独立 | 共用 |
| 上例的深复制 | `dst = src.copy();` | 独立 | 独立 |

---

## 5.16 公有和私有

```systemverilog
class Packet;
    bit [31:0] addr;           // public — 默认
    protected bit [15:0] crc;  // protected — 仅本类和子类可访问
    local string str;          // local — 仅本类内部可访问
endclass
```

想让用例直接操纵的地址和数据可以公开。若 crc 必须跟着 data 一起更新，可以把它收在类内，通过方法计算。若派生类还要实现错误注入，则可以把需要扩展的部分设为 protected。

---

## 5.18 建立一个测试平台

教材把前面定义的事务交给长期运行的处理对象。发生器选择地址和数据，驱动器把它们送上引脚，监视器再把引脚的变化还原成另一笔事务。

```text
发生器 ── Transaction ──→ 驱动器 ── 信号 ──→ DUT
                                               │
检查器 ←─ Transaction ── 监视器 ←── 信号 ──────┘
```

发生器可能已经准备好下一笔，驱动器却还在等上一次的授权。如何让两个对象按各自的速度工作，又不丢掉中间的事务？第 7 章的线程和信箱正好用来解决这个问题。
