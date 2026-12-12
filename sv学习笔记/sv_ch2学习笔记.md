# SystemVerilog 第2章 数据类型

## 2.1 内建数据类型

### 2.1.1 逻辑（logic）类型

翻开教材例 2.1，`clk` 在过程块里翻转，`rst_l` 由连续赋值产生，`q` 来自触发器的输出。它们都能用 `logic` 声明。读这个例子时，沿着每个信号找到它的驱动源，就能看出分别是谁在改变它。

```systemverilog
module logic_demo(input logic rst_h);
    parameter int CYCLE = 20;
    logic q, q_l, d, clk, rst_l;

    initial begin
        clk = 0;                         // 过程赋值
        forever #(CYCLE/2) clk = ~clk;
    end
    assign rst_l = ~rst_h;               // 连续赋值
    not u_not(q_l, q);                   // 门级驱动
    my_dff u_dff(.q(q), .d(d), .clk(clk), .rst_l(rst_l));
endmodule
```

单独写 `logic q;` 得到四态变量。它能用过程赋值，也能像上面的 `rst_l` 那样接一个连续驱动源。需要解析多个驱动源时，可以明确写成 `wire logic [7:0] data;`。这里 `wire` 指定线网，`logic` 表明每一位能表示 0、1、X 和 Z。

### 2.1.2 双状态数据类型

```systemverilog
bit        b;        // 1 bit，双状态，无符号
bit [31:0] b32;      // 32 bit，无符号
int        i;        // 32 bit，有符号
int unsigned ui;     // 32 bit，无符号
byte       b8;       // 8 bit，有符号（范围 -128~127）
shortint   s;        // 16 bit，有符号
longint    l;        // 64 bit，有符号
```

例如 `8'hff` 放到 `byte` 里按有符号十进制打印会得到 −1。想让它表示 255，可以用 `byte unsigned` 或 `bit [7:0]`。

二态类型的另一个特点是会把 X 和 Z 都转成 0。假设 DUT 应当在复位后给出 0，实际却给出了 `4'b00x0`，先存到 bit 再比较就会漏掉错误。所以先在四态信号上检查。

```systemverilog
if ($isunknown(iport) == 1)
    $display("@%0t: X/Z detected on iport = %b", $time, iport);
```

---

## 2.2 定宽数组

### 2.2.1 定宽数组的声明和初始化

```systemverilog
int lo_hi[0:15];       // 16 个元素，下标 0~15
int c_style[16];        // 16 个元素，下标 0~15，C 风格

// 多维数组
int array2[0:7][0:3];   // 8 行 4 列
int array3[8][4];        // 紧凑写法
array2[7][3] = 1;        // 设置最后一个元素
```

例如 `array2[7][3]` 指向最后一行的最后一项。访问不存在的下标时，普通四态元素读回 X，二态元素读回 0。若 0 本身也可能是有效结果，就要单独检查下标。

### 2.2.2 常量数组

```systemverilog
int ascend[4] = '{0, 1, 2, 3};            // 初始化 4 个元素
int descend[5];
descend = '{4, 3, 2, 1, 0};                // 为 5 个元素赋值
descend[0:2] = '{5, 6, 7};                 // 改前 3 个元素
ascend = '{4{8}};                          // {8,8,8,8}
descend = '{0:9, 1:8, default:1};          // {9,8,1,1,1}
```

| 格式 | 含义 |
|------|------|
| `'{val1, val2, ...}` | 列表初始化 |
| `'{N{val}}` | N 个元素重复同一个值 |
| `'{0:值, default:默认值}` | 逐项指定索引，其余位置取默认值 |

### 2.2.3 基本的数组操作——for和foreach

```systemverilog
bit [31:0] src[5], dst[5];

for (int i = 0; i < $size(src); i++)  // 这里有 5 个元素
    src[i] = i;

foreach (dst[j])                       // j 自动声明，作用域仅限于循环
    dst[j] = src[j] * 2;
```

换成二维数组，`foreach` 在同一对方括号里列出行号和列号。

```systemverilog
int md[2][3] = '{'{0,1,2}, '{3,4,5}};

foreach (md[i, j])                     // 逗号隔开，同一个方括号里
    $display("md[%0d][%0d]=%0d", i, j, md[i][j]);

```

`foreach` 还会沿声明的方向遍历。把范围由 `[0:3]` 改为 `[3:0]`，最先访问的下标就变成了 3。

### 2.2.4 基本的数组操作——复制和比较

```systemverilog
bit [31:0] src[5] = '{0,1,2,3,4}, dst[5] = '{5,4,3,2,1};

if (src == dst)                        // 聚合比较
    $display("src == dst");
dst = src;                             // 聚合复制

if (src[1:4] == dst[1:4])              // 数组片段比较
    $display("src[1:4] == dst[1:4]");
```

整组赋值适合复制，想把每个元素都加一，仍要像前面那样用循环逐个计算。

### 2.2.5 同时使用位下标和数组下标

`src` 里有 5 个元素，每个元素 32 位。读 `src[0][2:1]` 时，先取第 0 个元素，再从这个 32 位数里取第 2 位和第 1 位。这里每个元素都是 5，二进制末三位为 `101`，所以取到的是 `10`。

```systemverilog
bit [31:0] src[5] = '{5{5}};
$displayb(src[0],         // 'b101 或 'd5
          src[0][0],      // 'b1
          src[0][2:1]);   // 'b10
```

### 2.2.6 合并数组

把 `bit [7:0] b[4];` 和 `bit [3:0][7:0] a;` 并排看。b 是四个字节元素，a 则是一个能按字节索引的 32 位向量。位置在变量名前的维度合并成一串位，变量名后的维度用来区分不同元素。

### 2.2.7 合并数组的例子

把 `32'hCAFE_DADA` 存到 `bytes` 后，可以一次读完整的 32 位，也能只读最高字节 `CA`。再给这个类型加一层非合并数组，`barray[0][1][6]` 就是第 0 个字、第 1 个字节中的第 6 位。

```systemverilog
bit [3:0][7:0] bytes;
bit [3:0][7:0] barray[3];
initial begin
    bytes = 32'hCafe_Dada;
    $display("%h %h %b", bytes, bytes[3], bytes[3][7]); // cafedada ca 1
    barray[0] = 32'h0123_0567;
    barray[0][1][6] = 1'b1;  // 改完以后，第二个字节从 05 变成 45
    $display("%h", barray[0]); // 01234567
end
```

### 2.2.8 合并数组和非合并数组的选择

要整字移位、切片，合并数组用起来顺手。要按条目保存一批独立的字，外层就用非合并维度。

---

## 2.3 动态数组

定宽数组的长度在编译时已经确定。若包头告诉我们后面有多少字节，可以到运行时再分配。下面两种 `new` 的差别，正好决定旧数据能否留下来。

```systemverilog
int dyn[], d2[];

initial begin
    dyn = new[5];              // 分配 5 个元素
    foreach (dyn[i])
        dyn[i] = i;            // 初始化

    d2 = dyn;                  // 复制（两个数组独立）
    d2[0] = 99;
    $display("dyn[0]=%0d d2[0]=%0d", dyn[0], d2[0]); // 0 vs 99

    dyn = new[20](dyn);        // 扩容到 20，保留旧数据
    dyn = new[100];            // 分配 100 个新元素，旧数据丢弃
    dyn.delete();              // 删除所有元素
end
```

`d2 = dyn` 复制了数组元素，所以改 d2 的第一项，dyn 仍是 0。`new[20](dyn)` 保留原来的五项，其余 int 初始化为 0。省略括号中的旧数组会重新分配并初始化。用 `size()` 查询当前长度，`delete()` 后长度回到 0。

---

## 2.4 队列

再换一种情况，报文一笔笔进来，前一笔处理完就从队首拿走。这时队列可以直接增减元素，省去反复分配和搬运数组的代码。下面从缺了 1、3、4 的一组数开始。

```systemverilog
int q[$]  = {0, 2, 5};         // 队列常量不需要单引号
int q2[$] = {3, 4};
int j = 1;

initial begin
    q.insert(1, j);            // {0,1,2,5}  在位置 1 前插入
    q = {q[0:2], q2, q[3:$]};  // 拼入整个 q2，得到 {0,1,2,3,4,5}
    q.delete(1);               // {0,2,3,4,5} 删除位置 1

    q.push_front(6);           // {6,0,2,3,4,5}
    j = q.pop_back();          // {6,0,2,3,4}, j=5
    q.push_back(8);            // {6,0,2,3,4,8}
    j = q.pop_front();         // {0,2,3,4,8}, j=6

    q.delete();                // {} 清空
end
```

`insert` 每次插入一个元素。要插入一整段，可以把前段、待插队列和后段拼接起来，`$` 表示最后一个下标。把队列用作记分板时，写入用 `push_back`，取最早的一笔用 `pop_front`。弹出之前先检查 `q.size()`，以便区分空队列和真正的数据。

---

## 2.5 关联数组

若地址有 64 位，而测试只访问了 8 个地址，为每个可能的地址留一个位置会浪费大量空间。关联数组把地址当作键，实际写过哪些位置，就保存哪些条目。

```systemverilog
bit [63:0] assoc[bit [63:0]], idx = 1;

initial begin
    repeat (8) begin
        assoc[idx] = idx;         // 写入稀疏元素：1,2,4,8...
        idx = idx << 1;
    end

    foreach (assoc[i])
        $display("assoc[%h] = %h", i, assoc[i]);

    // first/next 遍历
    if (assoc.first(idx))
        do
            $display("assoc[%h]=%h", idx, assoc[idx]);
        while (assoc.next(idx));

    if (assoc.first(idx)) assoc.delete(idx);
end
```

索引也可以是名字。下面把两个配置参数放到一个字符串索引的数组里。

```systemverilog
int switch[string];   // 关联数组：以字符串为索引

initial begin
    switch["min_address"] = 42;      // 插入元素（key 不存在时自动创建）
    switch["max_address"] = 1492;

    if (switch.exists("max_address"))   // exists 检查 key 是否存在
        $display("max = %0d", switch["max_address"]);
    else
        $display("max = 1000");

    foreach (switch[s])                // foreach 遍历：s 是 key
        $display("switch['%s'] = %0d", s, switch[s]);
end
```

`exists` 可以判断某项有没有被写过，`num` 返回已有的条目数。想从最小的键开始，用 `first` 取第一项，之后反复用 `next`。遍历这八个地址时，不需要检查中间没写过的地址。

## 2.7 数组的方法

已经有了一批数据，接下来常做三件事，统计、查找和排序。先看统计。十个开关里有几个打开了？

### 2.7.1 数组缩减方法

```systemverilog
bit on[10];
int total;
initial begin
    foreach (on[i]) on[i] = i[0];
    total = on.sum() with (int'(item));
    $display("%0d", total);   // 5
end
```

| 方法 | 说明 |
|------|------|
| `sum()` | 所有元素求和 |
| `product()` | 所有元素求积 |
| `and()` / `or()` / `xor()` | 按位缩减 |

这里有五个 1。直接对单比特元素做 `sum()`，结果类型只有一位。`with` 把每个元素先变成 int，再累加，避免中间结果溢出。

### 2.7.2 数组定位方法

```systemverilog
int d[] = '{9, 1, 8, 3, 4, 4}, tq[$];

tq = d.min();                          // {1} — 返回队列
tq = d.max();                          // {9}
tq = d.unique();                       // 去重后有 5 项

tq = d.find() with (item > 3);             // {9, 8, 4, 4}
tq = d.find_index() with (item > 3);       // {0, 2, 4, 5} 返回索引
tq = d.find_first_index() with (item == 4); // {4}
tq = d.find_last_index() with (item == 4);  // {5}
```

`find` 找到的是元素，`find_index` 找到的是位置。没有符合条件的项时，返回空队列。若只关心大于 7 的有几个，可以用 `d.sum() with (int'(item > 7))`。9 和 8 各贡献 1，得到 2。

### 2.7.3 数组的排序

```systemverilog
int d[] = '{9, 1, 8, 3, 4, 4};

d.reverse();    // '{4,4,3,8,1,9} — 改变原数组
d.sort();       // '{1,3,4,4,8,9}
d.rsort();      // '{9,8,4,4,3,1}
d.shuffle();    // 随机打乱
```

`find` 等定位方法返回一个新队列，排序方法直接修改原数组。`reverse` 和 `shuffle` 不接受 `with` 子句。

### 2.7.4 使用数组定位方法建立记分板

记分板里存着等待比对的报文。下面假设每个地址最多只有一笔未完成的请求。用地址找到报文后，匹配成功才把它移出队列。

```systemverilog
typedef struct packed {
    bit [7:0]  addr;
    bit [7:0]  pr;
    bit [15:0] data;
} Packet;

Packet scb[$];

function automatic void check_packet(bit [7:0] addr, bit [15:0] actual);
    int intq[$];
    intq = scb.find_index() with (item.addr == addr);
    case (intq.size())
        0: $error("Addr %h not found", addr);
        1: begin
            if (scb[intq[0]].data != actual)
                $error("Bad data at %h", addr);
            scb.delete(intq[0]);
        end
        default: $error("Multiple hits");
    endcase
endfunction
```

---

## 2.8 选择存储类型

| 需求 | 推荐类型 | 理由 |
|------|---------|------|
| 索引连续、长度预先确定 | 定宽数组 | 下标范围明确 |
| 索引连续、运行时才知道 | 动态数组 | 灵活 |
| 元素数量频繁变化 | 队列 | 方便在两端增删 |
| 稀疏索引（随机地址） | 关联数组 | 按需分配 |
| 超大稀疏存储器建模 | 关联数组 | 只存写入的值 |
| 字符串→值映射 | 字符串索引关联数组 | 天然映射 |
| 记分板（频繁增删） | 队列 | 增删方便 |

一份网络报文就可能同时用到三种结构。按长度分配动态数组来装载荷，用队列保存尚未发完的报文，再用关联数组按目的地址查转发表。

---

## 2.9 使用typedef创建新的类型

一个操作数宽度会在很多地方出现。用 `typedef` 给它起名，以后只需在定义处改位宽。

```systemverilog
parameter int OPSIZE = 8;
typedef reg [OPSIZE-1:0] opreg_t;     // 创建新类型
opreg_t op_a, op_b;                   // 等价于 reg [7:0] op_a, op_b

typedef int unsigned uint_t;

// 数组类型 — 维度写在类型名后面
typedef int fixed_array5[5];
fixed_array5 f5;
```

---

## 2.10 创建用户自定义结构

### 2.10.1 使用struct创建新类型

一个像素有红、绿、蓝三个分量。把三个字节放进同一个结构，用 `typedef` 给它取名 `pixel_s`，以后就能像声明一个整数那样声明一个像素。

```systemverilog
typedef struct {
    bit [7:0] r, g, b;
} pixel_s;

pixel_s my_pixel;
```

### 2.10.2 对结构进行初始化

用字段名给像素赋初值，读代码时能直接看出每个颜色分量取了多少。这里绿色分量为 `8'h80`。

```systemverilog
initial begin
    my_pixel = '{r:8'hff, g:8'h80, b:8'h00};
    $display("green=%h", my_pixel.g); // 80
end
```

### 2.10.3 创建可容纳不同类型的联合

三个颜色分量各自占有一段存储。有时还想把同一个像素当作一个 24 位数来读。`union packed` 的不同成员可以为同一组位提供不同的访问方式。

### 2.10.4 合并结构

```systemverilog
typedef struct packed {
    bit [7:0] r, g, b;
} rgb_t;
typedef union packed {
    rgb_t rgb;
    bit [23:0] raw;
} pixel_u;
pixel_u p;
initial begin
    p.raw = 24'hff_80_00;
    $display("r=%h g=%h b=%h", p.rgb.r, p.rgb.g, p.rgb.b);
end
```

`rgb_t` 的第一个字段 r 占高 8 位，b 占低 8 位。若只要按名字访问成员，普通结构就够了。需要规定每一位在总线上的位置时，合并结构能把位序也表达出来。

---

## 2.11 类型转换

### 2.11.1 静态转换

`int'(表达式)` 会按目标类型的转换规则给出结果。这里先算出实数 9.9，再转成整数，得到 10。若想直接舍去小数部分，可以用 `$rtoi(9.9)`，结果为 9。

```systemverilog
int i;
real r;
i = int'(10.0 - 0.1);    // 实数转整数时四舍五入，得到 10
r = real'(42);
```

### 2.11.2 动态转换

```systemverilog
typedef enum {RED, BLUE, GREEN} color_e;
color_e color;
int c = 2;

if (!$cast(color, c))     // 有边界检查，失败返回 0，不修改目标
    $display("cast failed");
```

`color_e'(c)` 直接转换，哪怕 c 为 9 也不会自动检查枚举名。`$cast` 会检查能否转换，函数形式在失败时返回 0，原变量保持不变。

### 2.11.3 流操作符

```systemverilog
bit [7:0] j[4] = '{8'h0a, 8'h0b, 8'h0c, 8'h0d};
bit [31:0] h;
initial begin
    h = {>>{j}};       // 0a0b0c0d
    h = {<<byte{j}};   // 0d0c0b0a
end
```

第一个表达式顺着数组顺序打包。第二个以字节为单位倒过来排，每个字节内部的位序保持不变。若省略 `byte` 写成 `{<<{j}}`，就会按单个位翻转整个比特流。

---

## 2.12 枚举类型

### 2.12.1 定义枚举值

```systemverilog
typedef enum {INIT, DECODE, IDLE} fsmstate_e;   // 默认 0,1,2
fsmstate_e pstate, nstate;

case (pstate)
    IDLE   : nstate = INIT;
    INIT   : nstate = DECODE;
    default: nstate = IDLE;
endcase

$display("Next state is %s", nstate.name());  // 打印状态名
```

同一组名字还可以显式指定编码。默认基类型是 int，未初始化的值为 0。若指定四态基类型，起始值就可能为 X。因此状态机通常在复位时明确给出起始状态。

### 2.12.2 枚举类型的子程序

要把所有颜色各打印一遍，可以从 `first()` 开始，沿着声明顺序调用 `next()`。到最后一个成员后再调用一次就会回到开头，因此循环可以用“是否回到第一项”判断结束。

```systemverilog
typedef enum {RED, BLUE, GREEN} color_e;
color_e color;

color = color.first();     // RED
color = color.last();      // GREEN
color = color.next();      // 下一个（环形绕回）
color = color.next(2);     // 往后第 2 个
color = color.prev();      // 前一个

// 遍历所有成员
color = color.first();
do begin
    $display("%0d/%s", color, color.name());
    color = color.next();
end while (color != color.first());  // 环形绕回时完成
```

### 2.12.3 枚举类型的转换

把枚举值 `BLUE` 赋给整数，得到的是它的编码。反过来，从文件读到的整数可能超出三个颜色的范围。用 `$cast` 检查一下，失败时还能保留原来的颜色。

```systemverilog
int c;
color = BLUE;               // 合法常量直接赋值
c = color;                  // 枚举→整数：自动
if (!$cast(color, c))       // 整数→枚举：必须显式！推荐 $cast
    $display("cast failed");
// color = color_e'(c);     // 静态转换：不推荐，越界也不报错
```

---

## 2.13 常量

```systemverilog
initial begin
    const byte colon = ":";
    // colon = ";";    // 编译错误：const 变量不能修改
end
```

参数 `parameter` 可在展开时确定端口宽度。`const` 更适合运行时初始化后不再改变的值，例如根据配置文件读到的设备编号。

---

## 2.14 字符串

```systemverilog
string s;

initial begin
    s = "IEEE ";
    $display("%0d", s.getc(0));      // 73 ('I')
    $display("%s", s.tolower());     // "ieee "

    s.putc(s.len()-1, "-");          // 改最后一个字符
    s = {s, "P1800"};                // 字符串串接
    $display("%s", s.substr(2, 5));  // "EE-P"

    my_log($sformatf("%s %5d", s, 42));
end

task my_log(string message);
    $display("@%0t: %s", $time, message);
endtask
```

`getc(0)` 取第一个字节，`putc` 改动指定位置。上面先把末尾空格替换成连字符，再拼成 `IEEE-P1800`。`substr(2,5)` 两端都算，所以取到的是 `EE-P`。

---

## 2.15 表达式的位宽

一个比特能保存 0 和 1。两个单比特的 1 相加要得到二进制 10，需要两位。如果把结果直接交给打印函数，表达式本身有多宽就很重要。

```systemverilog
bit one = 1'b1;
bit [7:0] b8;

// 单比特 + 单比特 = 单比特溢出：1+1=0
$displayb(one + one);

// 方法 1：赋值给宽位变量
b8 = one + one;                 // 1+1=2

// 方法 2：加宽位常数
$displayb(one + one + 2'b0);    // 1+1=2

// 方法 3：强制类型转换
$displayb(2'(one) + one);       // 1+1=2
```

赋值给较宽的左值时，上下文可以影响这个加法的计算位宽。若结果先在窄表达式里截断，再把结果扩宽，已经丢掉的进位就找不回来了。
