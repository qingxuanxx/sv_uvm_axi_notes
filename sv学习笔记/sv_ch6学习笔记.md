# SystemVerilog 第6章 随机化

## 6.1 介绍

验证交换机时，可以先测一条固定的转发路径。比如端口 0 发一包，端口 2 应该收到同样的内容。接下来把入口、出口和包长变成变量，保留检查结果的办法。用约束规定哪些组合能出现，仿真器就可以在这个范围里不断产生新报文。

一条定向测试可以直接把最短包送到指定出口，便于复现某个故障。随机测试适合寻找多个条件凑在一起才出现的问题。两种测试都可以共用自动检查器。跑完再看覆盖报告，决定下次要加强哪一类激励。

## 6.2 什么需要随机化

拿刚才的交换机来说，随机化数据内容只改变了其中一个方面。端口能否同时工作、包之间隔多久、异常帧如何处理，往往涉及不同的控制逻辑。

| # | 方面 | 说明 | 典型例子 |
|---|------|------|---------|
| 1 | 器件配置 | DUT 内部寄存器和模式 | 通道数量、时钟分频、工作模式 |
| 2 | 环境配置 | 连接DUT的外部环境 | 连接器件个数、拓扑结构 |
| 3 | 原始输入数据 | 总线写数据、信元填充 | 数据包 payload |
| 4 | 封装后的输入 | 多层协议控制域 | TCP→IP→Ethernet 各层头部 |
| 5 | 协议异常 | 通信中断、超时 | 握手信号不按预期到达 |
| 6 | 延时 | 协议范围内的随机延时 | 总线 grant 在请求后 1~3 周期到达 |
| 7 | 事务状态 | 多事务交错的随机顺序 | burst 传输中穿插中断 |
| 8 | 错误和违规 | 设计规范之外的输入 | 注入错误 CRC、非法操作码 |

如果要检查“下游长时间不接收时会不会丢包”，最值得改变的是停顿出现的位置和持续时间。可以暂时固定报文内容，让波形上每一笔都容易认出来。

---

## 6.3 SystemVerilog中的随机化

### 6.3.1 带有随机变量的简单类

先写一个只有地址、数据和操作类型的类。为了看出 `rand` 与 `randc` 的区别，同一个对象连续随机化八次。

```systemverilog
class Packet;
    rand  bit [7:0] addr;      // rand  — 随机，可重复（掷骰子）
    rand  bit [7:0] data;
    randc bit [1:0] kind;      // randc — 周期随机，值取完一圈才重复（发牌）

    constraint c_addr {
        addr inside {[0:100]};
    }
endclass

module packet_test;
    initial begin
        Packet p;
        p = new();
        repeat (8) begin
            if (!p.randomize()) $fatal(1, "Packet constraints conflict");
            $display("addr=%0d data=%h kind=%0d", p.addr, p.data, p.kind);
        end
    end
endmodule
```

`addr` 的范围是 0 到 100，`data` 可取任意字节，两者都允许重复。`kind` 有 2 位，没有其他限制，第一次循环用完 0、1、2、3 才会开始下一轮。若每轮都重新 new 一个对象，前一个对象的循环进度也就用不上了。

### 6.3.2 检查随机化（randomize）的结果

`randomize()` 返回一位成功标志。想强制地址为 120，可以试一次 `p.randomize() with { addr == 120; }`。它和类里的范围冲突，返回 0。此时不能把字段里留下的旧值当作一组新激励发送。

用显式的 `if` 检查返回值还有一个好处。若把随机化调用放在某些可以被工具关闭的检查语句里，关闭检查时就可能连产生数据的动作一起跳过。

### 6.3.3 约束求解

把 addr 的每个可行值列成一行，旁边再填入可以配对的 data 和 kind。这个表里的每一行都代表一个合法组合。约束求解器所做的，就是在同时满足各项约束的前提下选出一组值。

### 6.3.4 什么可以被随机化

除了 bit、int、枚举等整型字段，还可以随机化数组和嵌套对象的成员。把一个类成员声明成 `rand Header hdr;` 时，需要先创建 hdr 指向的对象。求解器可以更新其中的随机字段，创建对象这一步仍由程序完成。

---

## 6.4 约束

### 6.4.1 什么是约束

约束列出一组必须成立的关系。想让长度恰好等于 42，写成 `len == 42;`。若又要求长度大于 64，两条条件就没有共同解。交换它们在文件中的位置也得不到结果。

### 6.4.2 简单表达式

假设要随机产生三个严格递增的数。把条件拆成 `lo < med` 和 `med < hi` 两条，求解器要同时满足它们。例如 `lo=2`、`med=5`、`hi=8` 就是其中一组结果。

```systemverilog
class Order;
    rand bit [15:0] lo, med, hi;

    constraint c_good {
        lo < med;
        med < hi;
    }
endclass
```

### 6.4.3 等效表达式

不要把两行合成 `lo < med < hi`。假设 lo=8、med=2、hi=3，第一步 `8 < 2` 得到 0，下一步 `0 < 3` 又为真，原本不该通过的组合就漏了进来。写成 `(lo < med) && (med < hi)` 才和上面两行等效。

### 6.4.4 权重分布

假设端口 0 承担管理流量，端口 1 到 3 分担普通流量。想让端口 0 占 40%，剩下三个端口合计 60%，要先看给出的权重是按单个值算，还是按整个范围算。下面两段放在类体内。

```systemverilog
rand int src, dst;
constraint c_dist {
    // := 每个值的权重相同
    src dist {0 := 40, [1:3] := 60};
    // src=0 概率 40/220, src=1/2/3 各 60/220

    // :/ 权重均分到范围内每个值
    dst dist {0 :/ 40, [1:3] :/ 60};
    // dst=0 概率 40/100, dst=1/2/3 各 20/100
}
```

| 写法 | 端口 0 | 端口 1、2、3 各自的权重 | 总权重 |
|---|---:|---:|---:|
| `[1:3] := 60` | 40 | 60 | 220 |
| `[1:3] :/ 60` | 40 | 20 | 100 |

第二行符合预期。权重描述的是抽取机会，短短十次测试不一定刚好有四次落在端口 0。若想在不同测试中改变权重，也可以把常数改成普通的类成员，在调用随机化之前赋值。

### 6.4.5 集合（set）成员和inside运算符

```systemverilog
rand bit [7:0] addr;
constraint allowed {
    addr inside {0, [2:10], [100:107]};
    !(addr inside {[5:7]});
}
```

先选出 0、2 到 10、100 到 107，再去掉 5 到 7。这里的区间包含两个端点。若把 0 在集合里多写几次，也不会让它更容易出现，调整概率要用 dist。

### 6.4.7 条件约束

有些规则只在特定的操作下生效。比如访问 I/O 空间时要求地址最高位为 1，读操作允许几种长度，写操作只能写一个长字。下面假定地址宽度为 32 位，BYTE、WORD 和 LWRD 是连续的枚举值。

```systemverilog
constraint access_c {
    io_space_mode -> (addr[31] == 1'b1);
    if (op == READ)
        len inside {BYTE, WORD, LWRD};
    else
        len == LWRD;
}
```

`io_space_mode` 为 0 时，第一条规则对地址没有额外要求。若另一条约束明确要求地址最高位为 0，还能让 `io_space_mode` 为 1 吗？

### 6.4.8 双向约束

答案是不能。这两个量需要一起满足条件。如果模式位也是随机变量，就只能取 0。再看一个把三个字段连起来的例子。

```systemverilog
rand logic [15:0] r, s, t;
constraint c_bidir {
    r < t;  t < 30;  s == r;  s > 25;
}
```

s 大于 25，r 又与 s 相等，所以 r 最小是 26。t 比 r 大、还不到 30，可能的取值就只剩 27、28 和 29。约束里没有直接规定 t 的下限，其他字段已经把它推出来了。

---

## 6.5 解的概率

### 6.5.1 没有约束的类

先去掉所有限制。x 是 1 位，y 是 2 位，一共八种组合。若按组合均匀抽样，x 为 0 和 1 的机会各占一半。

```systemverilog
// 无约束的类：x(0/1) × y(0/1/2/3) = 8 种解，各 1/8
class Unconstrained;
    rand bit x;
    rand bit [1:0] y;
endclass
```

### 6.5.2 关系操作

给这个类加上一个条件，x 为 0 时，y 必须为 0。

```systemverilog
class Imp1;
    rand bit x;
    rand bit [1:0] y;
    constraint c_xy { (x == 0) -> (y == 0); }
endclass
```

| x | 可选的 y | 组合数 | 在五种组合中所占比例 |
|---|---|---:|---:|
| 0 | 0 | 1 | 1/5 |
| 1 | 0、1、2、3 | 4 | 4/5 |

少了三种组合，x 的两种取值也就不再各占一半。这对验证很重要。如果 x 是报文类型，y 是长度，某一类报文允许的长度特别少，就可能很少抽到这一类。

### 6.5.3 关系操作和双向约束

如果再加 `y > 0`，表格里的第一行会整个消失。

```systemverilog
constraint c { y > 0; (x==0) -> y==0; }
// y>0 排除了 y=0 的解
// 为了满足 (x==0)->y==0，当 y 非零时 x 必须为 1
// 结果：x=1 概率 1，y=1/2/3 各 1/3
```

### 6.5.4 使用solve...before约束引导概率分布

回到只有五种组合的例子。在类里再加一个约束块。

```systemverilog
constraint pick_kind { solve x before y; }
```

现在先从两个可行的 x 值里抽取，再从相应那一行选择 y。x 为 0 时，唯一的组合 (0,0) 占 1/2。x 为 1 时，四个组合平分另外的 1/2，每个占 1/8。这里改变了分布，表里的合法组合仍然是五个。

---

## 6.6 控制多个约束块

同一个包类可以有几种使用方式。平时发短包，压力测试要发长包。若把两段互斥的范围同时打开，求解一定失败。给约束块起名，就能单独控制它们。

```systemverilog
class Frame;
    rand int unsigned len;
    rand bit [15:0] addr;
    constraint legal   { len inside {[1:1518]}; }
    constraint c_short { len inside {[1:10]}; }
    constraint c_long  { len inside {[100:200]}; }
endclass

module frame_test;
    initial begin
        Frame p;
        p = new();
        p.c_long.constraint_mode(0);
        if (!p.randomize()) $fatal(1, "short packet failed");
        $display("short %0d", p.len);

        p.c_short.constraint_mode(0);
        p.c_long.constraint_mode(1);
        if (!p.randomize()) $fatal(1, "long packet failed");
        $display("long %0d", p.len);
    end
endmodule
```

`constraint_mode(0)` 会一直影响这个对象，直到重新打开相应的约束。若下一条测试沿用同一个对象，别忘了它仍处在长包模式。

## 6.7 有效性约束

上例中 legal 写的是这台设备实际能处理的长度，c_short 和 c_long 则描述本次测试想多发哪一类包。把这两层分开，切换到普通流量时只需关掉两个场景约束。测试非法长度时，再明确选择要违反哪条协议规则，同时准备好检查错误响应。

## 6.8 内嵌约束

如果只想试一次长度为 150 的长包，不必再给类增加第三个场景开关。在刚才的长包模式下，可以把这次需要的条件写在调用处。

```systemverilog
if (!p.randomize() with { len == 150; addr[1:0] == 0; })
    $fatal(1, "Cannot generate aligned frame");
```

改成 `len == 5` 就会和 c_long 冲突。内嵌的硬约束要和所有已启用的硬约束同时成立。如果某个范围只是日常偏好，可把它写成 `constraint preferred { soft len inside {[1:10]}; }`，这样明确指定长包时，这个默认偏好可以让步。

## 6.9 pre_randomize和post_randomize函数

有些字段适合等其他数据确定后再计算。例如载荷随机化完毕，再把每个字节异或起来得到校验值。

```systemverilog
class Payload;
    rand bit [7:0] data[];
    int unsigned max_len;
    bit [7:0] checksum;

    constraint range_c { data.size() inside {[1:max_len]}; }

    function void pre_randomize();
        max_len = $urandom_range(64, 8);
    endfunction

    function void post_randomize();
        checksum = 0;
        foreach (data[i]) checksum ^= data[i];
    endfunction
endclass
```

先执行 `pre_randomize` 确定这次允许的最大长度，再求解数组长度和内容，最后执行 `post_randomize`。若求解失败，最后一步不会发生。这里演示的是逐字节异或校验。两个回调都是函数，不能在里面等待总线返回。

## 6.10 随机数函数

如果只是想在相邻报文之间停几个周期，直接产生一个数就够了。

| 函数 | 说明 | 示例 |
|------|------|------|
| `$random()` | 32 位有符号随机数 | `a = $random();` |
| `$urandom()` | 32 位无符号随机数 | `b = $urandom();` |
| `$urandom_range(max, min)` | 指定范围的无符号随机数 | `c = $urandom_range(0, 3);` |
| `$urandom_range(n)` | 等价于 `$urandom_range(n, 0)` | `d = $urandom_range(255);` |

```systemverilog
repeat ($urandom_range(5, 1)) @(posedge clk);
```

`$urandom_range` 的两个端点都能取到。需要地址、长度、包类型互相配合时，写在同一个对象的约束里更容易核对它们之间的关系。

## 6.11 约束的技巧和技术

### 6.11.2 使用非随机值

若只想随机地址，可以先固定长度。以下片段沿用前面已切到长包模式的 p。

```systemverilog
p.len = 120;
p.len.rand_mode(0);
if (!p.randomize()) $fatal(1, "Fixed length is illegal");
p.len.rand_mode(1);
```

固定的字段仍要满足约束。若把 120 换成 5，关闭 `rand_mode` 也不会让它通过 c_long。

### 6.11.3 用约束检查值的有效性

把以前从日志中读到的一笔数据装进对象后，可以用 `p.randomize(null)` 检查当前字段是否满足已启用的约束。它不会要求求解器给随机字段挑新值，但对象的随机化回调仍可能执行。重放测试时要注意回调是否会改写原来的内容。

## 6.12 随机化的常见错误

### 6.12.1 小心使用有符号变量

若把长度声明成 `rand byte len;`，只限制 `len < 100`，负数也可能符合条件。长度为正时可以声明成无符号类型，再明确规定最小值。要表示最大 1518 字节的报文，8 位连范围都不够，还要先加宽字段。

## 6.13 迭代和数组约束

### 6.13.1 数组的大小

动态数组需要先决定本次有几项。长度为零时，一条 `foreach` 约束没有任何元素需要检查，所以先给出允许的长度。

```systemverilog
class Block;
    rand bit [7:0] data[];
    constraint len_c { data.size() inside {[4:8]}; }
    constraint sum_c { data.sum() with (int'(item)) < 1024; }
    constraint order_c {
        foreach (data[i])
            if (i > 0) data[i] > data[i-1];
    }
endclass
```

### 6.13.2 元素的和

`sum()` 按元素表达式的类型累加。八个字节相加可能超过 255，所以先把每一项转换为 int，再同 1024 比较。若累加过程已经截掉了进位，最后再加宽结果就晚了。

### 6.13.4 约束数组和队列的每一个元素

上例从 i=1 才开始比较前一项，因为下标 0 没有前驱。若还想把每个字节限制在 0 到 15，增加 `foreach (data[i]) data[i] inside {[0:15]};` 就能让每一项都参与检查。

### 6.13.5 产生具有唯一元素值的数组

递增已经保证元素互不相同。若只要求互异、顺序任意，可以把 order_c 换成 `constraint distinct_c { unique {data}; }`。从 16 个值里取 8 个不同的数有解，取 17 个就没有。检查约束冲突时先算一算候选值的数量。

### 6.13.6 随机化句柄数组

假设报文里有四个首部对象。声明数组只创建了四个句柄的位置，还要分别创建首部。

```systemverilog
class Header;
    rand bit [7:0] port_no;
endclass

class Batch;
    rand Header hdr[4];
    function new();
        foreach (hdr[i]) hdr[i] = new();
    endfunction
    constraint ports {
        foreach (hdr[i]) hdr[i].port_no inside {[0:3]};
    }
endclass
```

## 6.14 产生原子激励和场景

### 6.14.1 和历史相关的原子发生器

一次访问有地址、数据和方向。若要测写后读，第二笔就要知道第一笔写到了哪里。可以把上次成功写入的地址保存为非随机字段，在生成读请求时限制地址。

```systemverilog
class ReadAfterWrite;
    bit [31:0] last_write_addr;
    rand bit [31:0] read_addr;
    constraint same_location { read_addr == last_write_addr; }
endclass
```

这里的历史值要在写入被接收后再更新。若只是发出了请求，实际被拒绝，直接拿它约束下一笔读就改变了要测的场景。

### 6.14.4 组合序列

要验证一次 DMA 搬运，可以把启动前的寄存器配置固定下来，再随机源地址、长度和中间的等待。几笔相关事务可以一起产生，也可以等上一笔执行完成后再生成下一笔。

| 生成方式 | 适用场景 |
|---|---|
| 一次生成整组请求 | 各段长度之和必须等于指定总长度 |
| 每次只生成下一笔 | 下一笔的地址或方向取决于刚收到的响应 |
| 固定主要步骤，局部随机 | 配置、启动、等待中断、读状态，步骤顺序固定 |

## 6.15 随机控制

### 6.15.1 用randcase建立决策树

如果下一步要在几个已经写好的任务中选一个，`randcase` 可以给各分支设置权重。

```systemverilog
randcase
    1: cfg_read();
    2: io_read();
    5: mem_read();
endcase
```

权重合计为 8。配置读、I/O 读、内存读对应的选择概率依次为 1/8、2/8、5/8。每个分支还可以在任务内部继续随机化地址和数据。

## 6.16 随机数发生器

伪随机序列由初始种子和后续调用决定。遇到一个只出现过一次的坏包，除了记录失败时间，还要保存测试名、种子、仿真器版本、代码版本和运行参数。在相同设置下重跑，先看第一处不同从哪里开始。

对象和线程各有随机状态。改了创建对象的顺序、在线程里增加一次随机调用，都可能改变后续结果。调试时可以把失败前几笔实际发出的事务一起记下来，方便在换版本后重放。

## 6.17 随机器件配置

教材最后回到了多端口设备。一次测试究竟打开哪些端口，可以先交给配置对象决定。

```systemverilog
class PortConfig;
    rand bit [3:0] in_use;
    constraint active { in_use != 4'b0000; }
endclass
```

普通测试随机得到 `4'b0101`，就让 0、2 号端口工作。要专门测四路竞争，生成配置时加上 `with { in_use == 4'b1111; }`。先确定配置，再建立环境、启动对应的发生器，检查端也按同一份配置判断哪些端口应当有流量。
