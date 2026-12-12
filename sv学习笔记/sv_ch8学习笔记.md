# SystemVerilog 第8章 面向对象编程的高级技巧指南

## 8.1 继承简介

### 8.1.1 事务基类

用 Transaction 保存报文的源地址、目的地址、八个数据字以及校验字段。为了看清方法调用关系，示例沿用 calc_crc 这个名字，用异或归约简化计算。下面的同名类是分步修改的版本。

```systemverilog
class Transaction;
    rand bit [31:0] src, dst, data[8];   // 随机变量
    bit  [31:0] crc;                     // 计算得到的 CRC

    // virtual：允许派生类覆盖这个方法，实现多态
    virtual function void calc_crc();
        crc = src ^ dst ^ data.xor();
    endfunction

    // prefix 用来给日志增加前缀，例如 "DEBUG " 或层次名
    virtual function void display(input string prefix = "");
        $display("%sTr: src=%h, dst=%h, crc=%h",
                 prefix, src, dst, crc);
    endfunction
endclass
```

| 成员 | 作用 |
|------|------|
| `src`/`dst` | 事务的源地址和目的地址 |
| `data[8]` | 事务携带的数据 |
| `crc` | 校验字段 |
| `calc_crc()` | 根据事务字段计算 CRC |
| `display()` | 打印调试信息 |

后面会让 driver 始终拿着一个 `Transaction` 句柄，再传给它不同的报文对象。这里的 `virtual` 决定它调用谁的校验方法。

---

### 8.1.2 Transaction类的扩展

BadTr 从 Transaction 派生，用来表示“带错误 CRC 的事务”。

```systemverilog
class BadTr extends Transaction;
    rand bit bad_crc;                     // 为 1 时故意制造 CRC 错误

    virtual function void calc_crc();
        super.calc_crc();                // 先计算正确 CRC
        if (bad_crc)
            crc = ~crc;                  // 再制造错误 CRC
    endfunction

    virtual function void display(input string prefix = "");
        $write("%sBadTr: bad_crc=%b, ", prefix, bad_crc); // 先打印子类字段
        super.display();                 // 再复用父类的显示函数
    endfunction
endclass : BadTr
```

| 语法 | 含义 |
|------|------|
| `extends Transaction` | BadTr 继承 Transaction |
| `super.calc_crc()` | 调用父类版本的 `calc_crc()` |
| `bad_crc` | 派生类新增的错误控制字段 |
| 覆盖 `display()` | 在原有显示基础上加入派生类信息 |

通过 `super.calc_crc()` 复用父类计算，随后才判断是否翻转结果。比如原校验值为 00000055，bad_crc 为 1 时变为 FFFFFFAA。

---

### 8.1.3 更多的OOP术语

| 术语 | 英文 | 含义 |
|------|------|------|
| 类 | class | 对象模板 |
| 属性 | property | 类中的变量 |
| 方法 | method | 类中的 task/function |
| 基类/父类/超类 | base/parent/super class | 被继承的类 |
| 派生类/子类/扩展类 | derived/child/extended class | 继承得到的新类 |
| 原型 | prototype | 方法声明头，包括参数和返回类型 |
| 覆盖 | override | 子类重新定义父类的虚方法 |

---

### 8.1.4 扩展类的构造函数

创建派生类对象时，需要先完成基类部分的构造。若基类构造函数有必须传入的参数，可以在派生类构造函数开头用 `super.new(...)` 把参数交给父类。

```systemverilog
class Base1;
    int value;

    function new(input int value);
        this.value = value;
    endfunction
endclass

class Extended extends Base1;
    function new(input int value);
        super.new(value);
        // 这里再写派生类自己的初始化
    endfunction
endclass
```

若父类构造函数没有参数，或者所有参数都有默认值，省略显式调用时，隐式的 `super.new()`也能成立。

---

### 8.1.5 驱动类

驱动器每次从信箱取一笔 Transaction，调用校验方法，接着把字段送到引脚。先看这段代码中有没有对 bad_crc 的判断。

```systemverilog
class Driver;
    mailbox gen2drv;                     // Generator 到 Driver 的事务通道

    function new(input mailbox gen2drv);
        this.gen2drv = gen2drv;          // 保存外部传进来的 mailbox 句柄
    endfunction

    task main;
        Transaction tr;                  // 基类句柄，可接收 Transaction/BadTr

        forever begin
            gen2drv.get(tr);             // 阻塞等待下一个事务对象
            tr.calc_crc();               // virtual 决定实际调用哪个版本
            // 这里按协议驱动引脚，实际发送会等待时钟
        end
    endtask
endclass
```

只要对象实现了 Transaction 的接口，Driver 就能调用 `tr.calc_crc()`。到底会不会翻转校验值，由传进来的对象决定。

### 8.1.6 简单的发生器类

最直接的发生器会在循环里创建一个 Transaction，随机化后放入 mailbox。

```systemverilog
class Generator;
    mailbox gen2drv;                     // 输出通道：把事务送给 Driver
    Transaction tr;                      // 当前正在生成的事务句柄

    function new(input mailbox gen2drv);
        this.gen2drv = gen2drv;          // 连接到 Environment 创建的 mailbox
    endfunction

    task run;
        repeat (10) begin
            tr = new();                  // 写死为 Transaction
            if (!tr.randomize()) $fatal(1, "No transaction");
            gen2drv.put(tr);             // 将对象句柄传给 Driver
        end
    endtask
endclass
```

这段代码每次都在 Generator 里直接构造 Transaction。即便我们已经写好了 BadTr，也没有入口让测试把它交给发生器。可以把要创建的事务样式交给测试来选。

---

## 8.2 蓝图（Blueprint）模式

在发生器里留一个 `blueprint` 句柄，默认指向普通事务。每轮先随机化这个对象，再把它的副本交给 driver。`copy()` 由事务类实现，具体代码见 8.5 节。

```systemverilog
class Generator;
    mailbox gen2drv;                     // 发生器到驱动器的通道
    Transaction blueprint;               // 蓝图对象：决定每轮生成哪种事务

    function new(input mailbox gen2drv);
        this.gen2drv = gen2drv;
        blueprint = new();               // 默认蓝图
    endfunction

    task run;
        Transaction tr;                  // 本轮真正要发送的事务副本

        repeat (10) begin
            if (!blueprint.randomize()) $fatal(1, "No transaction");
            tr = blueprint.copy();        // 复制蓝图，而不是直接发送蓝图
            gen2drv.put(tr);             // 每次 put 的都是独立对象
        end
    endtask
endclass
```

第一轮产生报文 A，第二轮接着在同一张蓝图上生成 B。若把蓝图直接交给信箱，驱动器来取 A 时内容可能已变成 B。复制后再发送，两次操作就有各自的对象。

### 8.2.1 environment类

教材使用 Build、Run、Wrap-up 三阶段组织测试平台。

| 阶段 | 作用 |
|------|------|
| `build()` | 创建组件、连接 mailbox/interface |
| `run()` | 启动 Generator、Driver、Monitor 等线程 |
| `wrap_up()` | 检查结果、打印报告、清理资源 |

发生器和驱动器共享同一个信箱。build 结束时对象和连接已经齐全，run 还没开始，这个时间点正适合选择本次测试需要的事务类型。

### 8.2.2 一个简单的测试平台

普通测试按顺序调用 `env.build()`、`env.run()` 和 `env.wrap_up()`。若 driver 一直循环取包，环境还要按计划发送的数量等到最后一笔完成，才能做收尾检查。

### 8.2.3 使用扩展的Transaction类

下面将默认蓝图换成 BadTr。这样生成的事务就多了一个可随机化的 bad_crc 字段。

```systemverilog
program automatic test;
    Environment env;                     // 顶层测试环境句柄

    initial begin
        env = new();                     // 创建环境对象
        env.build();                     // 创建 gen/drv/mailbox

        begin
            BadTr bad = new();           // 创建派生事务作为新蓝图
            env.gen.blueprint = bad;      // 用 BadTr 替换默认蓝图
        end

        env.run();                       // 此后 Generator 会产生 BadTr
        env.wrap_up();                   // 收尾检查
    end
endprogram
```

### 8.2.4 使用扩展类改变随机约束

继承不仅可以增加字段和方法，也可以增加或覆盖约束。

```systemverilog
class Nearby extends Transaction;
    constraint c_nearby {
        if (dst >= src) dst - src <= 100;
        else            src - dst <= 100;
    }
endclass
```

例如 src 为 10，dst 可以在 0 到 110 之间。若直接用无符号的 `src-100` 当下界，它可能回绕成一个很大的数。这里先比较大小，再用大数减小数。

测试把 `Nearby` 对象赋给 `env.gen.blueprint` 后，这条约束就参与随机化。若派生类增加一个新名字的约束，原来的条件仍然生效。若与基类约束同名，派生类中的定义会覆盖相应的基类约束。后续若要保留 Nearby 自身类型，也要给它实现相应的复制方法。

---

## 8.3 类型向下转换（downcasting）和虚方法

### 8.3.1 使用$cast作类型向下转换

可以把 BadTr 赋给 Transaction 句柄，因为 BadTr 具备基类的字段和方法。反过来，看到一个 Transaction 句柄，却还不知道它指向普通事务还是带错误开关的事务。若要访问 `bad_crc`，先检查实际对象的类型。

```systemverilog
Transaction tr;                          // 基类句柄
BadTr bad, bad2;                         // 派生类句柄
bad = new();                             // 创建 BadTr 对象
tr = bad;                                // 向上赋值

// 任务形式：失败时仿真器报错
$cast(bad2, tr);                         // tr 实际指向 BadTr，所以成功

// 函数形式：失败时返回 0，可自己处理
if (!$cast(bad2, tr))
    $display("cannot assign tr to bad2");
```

| `$cast` 形式 | 失败时行为 | 使用场景 |
|-------------|------------|---------|
| `$cast(dst, src);` | 运行时报错 | 类型必须正确 |
| `if (!$cast(dst, src))` | 返回 0，不自动报错 | 允许失败并自行处理 |

> **注意**：`$cast` 复制的是句柄，不是对象内容。转换成功后，两个句柄仍然指向同一个对象。

---

### 8.3.2 虚方法

先让 `tr` 指向普通事务，再让它指向一笔要注错的 `BadTr`。调用语句始终写成 `tr.calc_crc()`。把基类的方法声明为 `virtual` 后，仿真器会根据 `tr` 此刻指向的对象选择实现。

```systemverilog
class Transaction;
    rand bit [31:0] src, dst, data[8];   // 事务随机字段
    bit  [31:0] crc;                     // 派生计算字段

    virtual function void calc_crc();
        crc = src ^ dst ^ data.xor();    // 用异或演示校验字段的计算
    endfunction
endclass

class BadTr extends Transaction;
    rand bit bad_crc;                    // 子类新增字段

    virtual function void calc_crc();
        super.calc_crc();                // 复用父类算法，避免重复代码
        if (bad_crc)
            crc = ~crc;                  // 在父类结果上注入错误
    endfunction
endclass
```

```systemverilog
Transaction tr;
BadTr bad;

initial begin
    tr = new();                          // 创建普通事务
    tr.calc_crc();                        // Transaction::calc_crc()

    bad = new();                         // 创建错误事务
    bad.bad_crc = 1;                     // 让派生类把计算结果翻转
    bad.calc_crc();                      // BadTr::calc_crc()

    tr = bad;                            // 基类句柄指向派生类对象
    tr.calc_crc();                        // BadTr::calc_crc()
end
```

这些二态字段在示例中都从 0 开始。普通事务计算得到 0，`BadTr` 则先调用父类方法，再把结果按位取反，得到 `32'hFFFF_FFFF`。把 `bad` 赋给 `tr` 只改变了句柄指向，最后一次调用仍会发生这次取反。

| 基类方法是否声明为 virtual | `tr = bad; tr.calc_crc();` 调用 |
|-------------|--------------------------------|
| 是 | `BadTr::calc_crc()` |
| 否 | `Transaction::calc_crc()` |

---

### 8.3.3 签名

重写时保持方法名、参数名字、方向、类型和顺序一致。这里也沿用相同的返回类型。若只想增加一个日志前缀，可以在基类一开始就给它提供默认值。

```systemverilog
class Base;
    // 父类先确定统一接口
    virtual function void display(string prefix = "");
    endfunction
endclass

class Child extends Base;
    virtual function void display(string prefix = ""); // 正确
    endfunction
    // virtual function void display();                 // 错误：签名不同
endclass
```

一条已有的 `tr.display()` 调用能继续工作，调试时还可以写 `tr.display("RX ")`。只在子类里临时增加参数，经过基类句柄调用时就找不到这个接口了。

---

## 8.4 合成、继承和其他替代的方法

### 8.4.1 在合成和继承之间取舍

选择合成还是继承，最简单的判断是看关系。

| 关系 | 适合方法 | 例子 |
|------|----------|------|
| “有一个” | 合成 | 数据包有 header 和 payload |
| “是一个” | 继承 | BadTr 是一种 Transaction |

例如 Driver 已经能发送 `Transaction`。现在只想让某类包故意算错 CRC，保留原有发送流程，就让 `BadTr` 继承 `Transaction`。若只是给包加一份时间统计，用一个独立的统计对象更自然。

---

### 8.4.2 合成的问题

以以太网帧为例，如果一个 MAC 帧对象中再包含一个 VLAN 对象，字段访问会变深。

```systemverilog
class Vlan;
    rand bit [15:0] vlan;
endclass

class EthMacFrame;
    typedef enum {II, IEEE} kind_e;
    rand kind_e kind;
    rand bit [47:0] da, sa;
    rand bit [15:0] len;
    rand Vlan vlan_h;

    function new();
        vlan_h = new();
    endfunction
endclass
```

现在要读 VLAN 字段，访问路径变成了 `eth_h.vlan_h.vlan`。如果某种帧根本不带 VLAN 呢？在调用 `randomize()` 之前，`kind` 还没有选定，而随机化不会自动为一个空句柄创建对象。这里先在构造函数里创建 `vlan_h`，再由帧格式决定打包时是否写入这个字段。

---

### 8.4.3 继承的问题

继承可以减少字段访问层次，但也有代价。

| 代价 | 说明 |
|------|------|
| 需要虚方法 | 可扩展行为要提前声明为 virtual |
| 需要 `$cast` | 基类句柄转派生类句柄时要做运行时检查 |
| 签名固定 | 虚方法参数后续不好改 |
| 初始化复杂 | 基类无法约束派生类才有的字段 |
| 不支持多继承 | SystemVerilog 一个类只能继承一个父类 |

当事务类型共享一套接口、只有部分行为随类型变化时，可以用继承。

---

### 8.4.4 现实世界中的其他方法

对于协议帧这种字段很多、变体很多的对象，有时一个不分层的大类反而更实用。

| 方案 | 优点 | 缺点 |
|------|------|------|
| 合成 | 层次清楚 | 随机化和字段访问可能麻烦 |
| 继承 | 替换方便 | 需要虚方法和类型转换 |
| 扁平类 | 约束集中、调试直接 | 类可能比较大 |

扁平类通常使用 `kind` 这类判别字段，再配合条件约束控制不同格式下哪些字段有效。

---

## 8.5 对象的复制

前面每次都调用 `blueprint.copy()`。最容易出错的是用 BadTr 做蓝图，copy 却固定创建一个普通 Transaction。即使地址和数据都复制对了，驱动器也收不到 bad_crc，调用的还是普通事务的方法。先看基类怎样实现。

```systemverilog
class Transaction;
    rand bit [31:0] src, dst, data[8];   // 需要复制的随机字段
    bit  [31:0] crc;                     // 需要复制的计算字段

    virtual function Transaction copy();
        copy = new();                    // 创建新的 Transaction 对象
        copy.src  = src;                 // 逐字段复制
        copy.dst  = dst;
        copy.data = data;
        copy.crc  = crc;
    endfunction
endclass
```

基类版本创建新的 Transaction。与单纯赋句柄相比，复制后的地址和数据已经可以独立修改。

派生类创建的对象也要是派生类型，这样才能把它新增的 bad_crc 一起带过去。

```systemverilog
class BadTr extends Transaction;
    rand bit bad_crc;                    // 子类自己的字段也要复制

    virtual function Transaction copy();
        BadTr bad;                       // 用子类句柄创建子类对象
        bad = new();
        bad.src     = src;               // 复制父类字段
        bad.dst     = dst;
        bad.data    = data;
        bad.crc     = crc;
        bad.bad_crc = bad_crc;           // 复制子类字段
        return bad;                      // 返回类型仍可写成 Transaction
    endfunction
endclass : BadTr
```

这里使用 Transaction 作为统一的返回类型。把返回值放进一个基类句柄里，实际对象仍然是 BadTr。

### 8.5.1 copy_data方法

直接在每个派生类 copy 中复制所有字段，会导致重复代码。更好的方式是拆成 `copy()` 和 `copy_data()`。

```systemverilog
class Transaction;
    rand bit [31:0] src, dst, data[8];
    bit  [31:0] crc;

    // 只负责复制“当前类”拥有的数据
    virtual function void copy_data(input Transaction to);
        to.src  = src;
        to.dst  = dst;
        to.data = data;
        to.crc  = crc;
    endfunction

    // 负责创建对象，并调用 copy_data 填充数据
    virtual function Transaction copy();
        copy = new();
        copy_data(copy);
    endfunction
endclass
```

在 BadTr 版本中，先确认目标能保存派生类的字段，再让父类复制公共数据，最后拷贝错误开关。以下两个方法放进同一个 BadTr 类，用来替换上面的逐字段实现。

```systemverilog
virtual function void copy_data(input Transaction to);
    BadTr target;
    if (!$cast(target, to) || target == null)
        $fatal(1, "BadTr destination required");
    super.copy_data(to);
    target.bad_crc = bad_crc;
endfunction

virtual function Transaction copy();
    BadTr target = new();
    copy_data(target);
    return target;
endfunction
```

### 8.5.2 指定复制的目标

若目标本来就存在，可以直接用 `source.copy_data(target)`。决定是否复用之前，要先确认没有其他线程还拿着旧的 target 等待比对。

---

## 8.6 抽象类和纯虚方法

如果不仅有报文，还要让寄存器访问和总线请求都能比较、复制、打印，可以把公共接口抽出来。BaseTr 提供统一的编号分配，具体怎样判断两笔事务相等，交给每种事务自己定义。

```systemverilog
virtual class BaseTr;
    static int count;                    // 所有事务共享的计数器
    int id;                              // 每个事务自己的唯一编号

    function new();
        id = count++;                    // 创建对象时自动分配 id
    endfunction

    // 纯虚方法：只规定接口，具体行为留给派生类实现
    pure virtual function bit compare(input BaseTr to);
    pure virtual function BaseTr copy(input BaseTr to = null);
    pure virtual function void display(input string prefix = "");
endclass : BaseTr
```

抽象类允许声明句柄，不能直接创建对象。继承 BaseTr 的具体类需要为三个纯虚方法提供实现。这里用 extern 把声明和方法体分开。下例展示类内声明，实际编译时要提供类外方法体。

```systemverilog
class Transaction extends BaseTr;
    rand bit [31:0] src, dst, crc, data[8]; // Transaction 的具体字段

    extern virtual function bit compare(input BaseTr to);          // 类外实现
    extern virtual function BaseTr copy(input BaseTr to = null);   // 类外实现
    extern virtual function void display(input string prefix = ""); // 类外实现
    extern function new();                                         // 构造函数
endclass
```

`pure virtual` 在抽象类里只规定方法的接口。`extern virtual` 表示当前类提供实现，方法体写在类外。下面以 `display` 为例。

```systemverilog
function void Transaction::display(input string prefix = "");
    $display("%sid=%0d src=%h dst=%h", prefix, id, src, dst);
endfunction
```

---

## 8.7 回调

### 8.7.1 创建一个回调任务

有时想在 driver 发送前随机丢掉一笔事务，有时只想在发送完成后统计数量。把两个调用点留在 driver 中，让测试给它注册需要的动作，就能分别启用这两种行为。

```systemverilog
virtual class Driver_cbs;
    // 发送前回调：可修改事务，也可把 drop 置 1 来丢弃事务
    virtual task pre_tx(ref Transaction tr, ref bit drop);
        // 默认不做任何动作
    endtask

    // 发送后回调：适合做覆盖率采样、日志记录等
    virtual task post_tx(ref Transaction tr);
        // 默认不做任何动作
    endtask
endclass
```

| 方法 | 调用时机 | 常见用途 |
|------|----------|----------|
| `pre_tx()` | 发送事务前 | drop、delay、错误注入、记分板期望值 |
| `post_tx()` | 发送事务后 | 覆盖率采样、日志记录 |

这里的 `pre_tx()` 和 `post_tx()` 不是纯虚方法，因为很多回调只需要实现其中一个。

---

下面的 driver 片段沿用环境提供的 agt2drv 信箱和 transmit 任务。每一笔开始前先清掉上一笔的 drop 标记。

```systemverilog
class Driver;
    Driver_cbs cbs[$];                   // 回调队列，可注册多个回调

    task run();
        bit drop;                        // 是否丢弃当前事务
        Transaction tr;                  // 当前要处理的事务

        forever begin
            drop = 0;                    // 每个事务开始时先清零
            agt2drv.get(tr);             // 从上游取一个事务

            foreach (cbs[i])
                cbs[i].pre_tx(tr, drop); // 发送前依次调用回调

            if (drop)
                continue;                // 回调要求丢弃时，不发送

            transmit(tr);                // 真正驱动 DUT

            foreach (cbs[i])
                cbs[i].post_tx(tr);      // 发送后依次调用回调
        end
    endtask
endclass
```

| 代码 | 含义 |
|------|------|
| `Driver_cbs cbs[$]` | 保存多个回调对象 |
| `foreach (cbs[i])` | 按队列顺序调用回调 |
| `drop` | 回调可控制是否丢弃事务 |
| `transmit(tr)` | 真正发送事务 |

一笔报文若在 pre_tx 被标记为丢弃，执行 continue 后会跳过发送和 post_tx。因此记录真正发出去的包时，应考虑把记录动作放在后面。

---

### 8.7.2 使用回调来注入干扰

```systemverilog
class Driver_cbs_drop extends Driver_cbs;
    virtual task pre_tx(ref Transaction tr, ref bit drop);
        // 每次独立抽取，单次丢弃概率为 1%
        if ($urandom_range(99, 0) == 0) drop = 1;
    endtask
endclass
```

创建 `Driver_cbs_drop drop_cb = new();`，在启动前调用 `env.drv.cbs.push_back(drop_cb);`。若队列中还有其他回调，后面的回调要保留已经确定的丢弃决定。

| 队列操作 | 效果 |
|----------|------|
| `push_back()` | 放到队尾，较晚执行 |
| `push_front()` | 放到队首，较早执行 |

回调顺序会影响语义，例如先 drop 再采样覆盖率，和先采样再 drop，统计结果不同。

---

### 8.7.3 记分板简介

假设设计把报文原样转发，同一个源地址最多有一笔在途。记分板可以按源地址找到对应的期望项，再检查目的地和内容。这里沿用 8.5 节定义了 copy 方法的 Transaction 版本。

```systemverilog
class Scoreboard;
    Transaction scb[$];                  // 保存期望事务

    function void save_expect(input Transaction tr);
        scb.push_back(tr.copy());
    endfunction

    function void compare_actual(input Transaction tr);
        int q[$];                        // 保存匹配到的队列下标

        q = scb.find_index(x) with (x.src == tr.src); // 简化示例：按 src 匹配

        case (q.size())
            0: $error("No match found");
            1: begin
                if (scb[q[0]].dst != tr.dst || scb[q[0]].data != tr.data)
                    $error("Payload or destination mismatch");
                scb.delete(q[0]);
            end
            default: $error("More than one pending transaction for this source");
        endcase
    endfunction : compare_actual
endclass : Scoreboard
```

| 匹配数量 | 含义 |
|----------|------|
| 0 | 没有找到期望事务 |
| 1 | 理想情况，删除该期望项 |
| 多个 | 匹配条件太弱，需要更复杂比较 |

---

### 8.7.4 与使用回调的记分板进行连接

```systemverilog
class Driver_cbs_scoreboard extends Driver_cbs;
    Scoreboard scb;                      // 保存记分板句柄

    function new(input Scoreboard scb);
        this.scb = scb;                  // 构造时连接到环境中的记分板
    endfunction

    virtual task post_tx(ref Transaction tr);
        scb.save_expect(tr);       // 发送成功后才登记
    endtask
endclass
```

test 中注册记分板回调。

```systemverilog
begin
    Driver_cbs_scoreboard dcs = new(env.scb); // 创建带 scb 句柄的回调
    env.drv.cbs.push_back(dcs);               // 注册到 Driver 回调队列
end
```

Monitor 也可以有自己的回调，用来把 DUT 实际输出送入 `compare_actual()`。
这里假设 transmit 成功返回后，输出还未交给检查器。若输出可能在同一拍到达，可让输入、输出监视器各自入队，收齐后再配对，避免组件执行先后导致误报。

---

### 8.7.5 使用回调来调试事务处理器

如果事务处理器行为不符合预期，可以临时添加一个 debug 回调。

```systemverilog
class Driver_cbs_debug extends Driver_cbs;
    virtual task pre_tx(ref Transaction tr, ref bit drop);
        $display("%m before transmit");  // %m 打印当前层次路径
        tr.display("DEBUG ");            // 打印事务内容
    endtask
endclass
```

把这个回调放到队首，能看到驱动器刚取到的内容。放到队尾，则会看到前面各个回调修改后的结果。若两次打印不一样，再逐个查看哪些回调改变了事务。

---

## 8.8 参数化的类

### 8.8.1 一个简单的堆栈（stack）

堆栈无论保存整数还是事务，操作都是后进先出。只要把元素类型做成参数，压入和弹出的代码就可以共用。

```systemverilog
class Stack #(type T = int);
    local T entries[$];

    function void push(input T value);
        entries.push_back(value);
    endfunction

    function bit try_pop(output T value);
        if (entries.size() == 0) return 0;
        value = entries.pop_back();
        return 1;
    endfunction
endclass
```

```systemverilog
module stack_test;
    Stack #(int) numbers;
    initial begin
        int value;
        numbers = new();
        numbers.push(10);
        numbers.push(20);
        while (numbers.try_pop(value))
            $display("%0d", value); // 先 20，后 10
    end
endmodule
```

### 8.8.2 关于参数化类的建议

把类型换成 `Stack #(Transaction)` 就可以保存事务句柄。此时压入的仍然是句柄。要保留对象在这个时刻的内容，可以先调用 copy 再入栈。若一组类需要共用同一种参数组合，可以用 typedef 给这组参数起名，减少各处重复的类型声明。
