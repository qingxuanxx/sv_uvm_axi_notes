# SystemVerilog 第3章 过程语句和子程序

## 3.1 过程语句

| 特性 | 说明 | 示例 |
|------|------|------|
| `for` 内声明变量 | 作用域仅限于循环 | `for (int i=0; i<10; i++)` |
| `++` / `--` | 自增/自减，前缀或后缀 | `i++`, `--j` |
| `do-while` | 先执行再判断，至少一次 | `do i++; while (i < 4);` |
| 块标签 | `begin : label` ↔ `end : label` | 提高可读性、方便调试 |
| `continue` | 跳过本轮，进入下一轮 | 配合 `if` 使用 |
| `break` | 终止整个循环 | 配合 `if` 使用 |

以下代码先把 0 到 9 相加，再打印部分下标。可以先猜一下，输出里会出现 5、8 和 9 吗？

```systemverilog
initial begin : example
    int array[10], sum, j;

    // for 循环内声明 i
    for (int i = 0; i < 10; i++) array[i] = i;

    // do-while
    sum = array[9]; j = 8;
    do sum += array[j]; while (j--);

    // continue 和 break
    for (int i = 0; i < 10; i++) begin
        if (i == 5) continue;   // 跳过 i=5
        if (i == 8) break;      // i=8 退出循环
        $display("i=%0d", i);
    end
    $display("Sum=%4d", sum);
end : example
```

累加结果是 45。第二个循环遇到 5 只跳过这一次，下一次仍然打印 6。遇到 8 就退出循环，所以 8 和 9 都没有出现。把这个区别用到文件读取里，便可以跳过空行和注释，遇到结束标记才停。

```systemverilog
initial begin
    string line, cmd;
    int file;
    file = $fopen("commands.txt", "r");
    if (file == 0) $fatal(1, "Cannot open commands.txt");
    while ($fgets(line, file)) begin
        if ($sscanf(line, "%s", cmd) != 1) continue;
        if (cmd.getc(0) == "#") continue;
        if (cmd == "done") break;
        $display("cmd = %s", cmd);
    end
    $fclose(file);
end
```

每轮先看 `$fgets` 是否真的读到了一行，再解析第一个单词。到达文件末尾时，就不会把上一次留下的命令又执行一遍。

---

## 3.2 任务、函数以及void函数

执行一条总线读命令，需要等授权和返回数据，用 task。拿到数据后计算校验和，可以当场返回结果，用 function。还有一类操作只打印状态，不需要返回值也不等待，这时可声明成 `function void`。

| 调用场景 | task | function |
|---|---|---|
| 等时钟、延时、等待条件成立 | 可以 | 函数自身不能挂起 |
| 在表达式中使用结果 | 通过参数带回 | 有返回值的函数可直接参与运算 |
| 从普通函数中直接调用 | 不可以 | 可以 |

```systemverilog
function void print_state();
    $display("@%0t: state = %s", $time, cur_state.name());
endfunction
```

假设上面的 `cur_state` 是一个枚举变量，`name()` 返回状态名，外层的 `print_state()` 只负责打印。对有返回值的函数，如果确实不需要返回值，可以显式丢弃。下面举例说明语法，解析输入文件时通常要保留扫描结果，像 3.1 那样判断读取是否成功。

```systemverilog
void'($fscanf(file, "%d", value));  // 显式告诉编译器：我不关心返回值
```

---

## 3.3 任务和函数概述

### 3.3.1 在子程序中去掉begin...end

`task...endtask` 和 `function...endfunction` 已能界定子程序边界，内部 `begin...end` 可选。

```systemverilog
task multiple_lines;
    $display("First line");
    $display("Second line");
endtask : multiple_lines
```

---

## 3.4 子程序参数

### 3.4.1 C语言风格的子程序参数

早期写法把参数方向和数据类型分别写在任务里。把方向、类型和名字并排放在括号中，读调用处时就知道哪个参数带进来，哪个参数带回去。

```systemverilog
task automatic expand(output logic [31:0] x, input logic y);
    x = {32{y}};
endtask
```

### 3.4.2 参数的方向

| 方向 | 含义 |
|------|------|
| `input` | 输入，默认方向 |
| `output` | 输出，子程序结束时返回 |
| `inout` | 输入输出，进入时复制进来，退出时复制出去 |
| `ref` | 引用传递，直接操作调用者变量 |

```systemverilog
task T3(input logic a, b, output bit [15:0] u, v);
    // a, b = input logic（1比特）
    // u, v = output bit [15:0]
endtask
```

这里 b 沿用了 a 的方向和类型，v 沿用了 u 的声明。最常见的误读出现在方向由 ref 切回 input 时，见 3.4.6。

### 3.4.3 高级的参数类型

`input` 在调用时取一份值，`output` 在返回时写回，`inout` 两个时刻都要复制。`ref` 则直接引用实参变量，函数里写入，调用者就能看到。`ref` 的实参和形参类型需要匹配，子程序还要有自动存储期。

例如一大段数据只拿来算校验和，可以用 `const ref` 表达只读的意图。清空原数组则需要可写引用。

```systemverilog
function automatic void print_checksum(const ref bit [31:0] a[]);
    bit [31:0] checksum = 0;
    for (int i = 0; i < a.size(); i++)
        checksum ^= a[i];
    $display("The array checksum is %0d", checksum);
endfunction

// ref：需要修改数组时使用
function automatic void clear_array(ref int a[]);
    foreach (a[i])
        a[i] = 0;
endfunction
```

教材还给出一个总线读的例子。任务取到数据以后，还要等 grant 撤销才算结束。若另一个线程想在数据改变时就开始处理，ref 和 output 的差别就能在波形上看出来。

```systemverilog
task automatic bus_read(input logic [31:0] addr, ref logic [31:0] data);
    bus.request = 1'b1;
    @(posedge bus.grant) bus.addr = addr;
    @(posedge bus.enable) data = bus.data;  // data 一变化，外部 @data 立即触发
    bus.request = 1'b0;
    @(negedge bus.grant);
endtask

logic [31:0] addr, data;
initial fork
    bus_read(addr, data);     // ref 让 data 变化立即可见
    begin : thread2
        @data;                // 不等任务结束就能触发
        $display("Read %h from bus", data);
    end
join
```

假设 enable 在 20 ns 到来、grant 到 30 ns 才撤销。若这次数据和原值不同，`@data` 在 20 ns 就能触发。把 data 改成 output，调用方要等任务在 30 ns 返回。连续两笔读到相同数据时，`@data` 不会触发，所以真正统计读次数还需要观察有效信号。

### 3.4.4 参数的缺省值

```systemverilog
function automatic void sum_range(
    const ref bit [31:0] a[],
    input int low = 0,
    input int high = -1
);
    bit [31:0] checksum = 0;
    if (high == -1 || high >= a.size()) high = a.size() - 1;
    for (int i = low; i <= high; i++)
        checksum += a[i];
    $display("checksum = %0d", checksum);
endfunction
```

对同一个动态数组 a，以下三次调用分别处理整个数组、中间三项和从第 1 项开始的后缀。这里假定 a 至少有五项。

```systemverilog
sum_range(a);
sum_range(a, 2, 4);
sum_range(a, 1);
```

### 3.4.5 采用名字进行参数传递

如果只想指定上界，写 `sum_range(.a(a), .high(2));` 就保留了 low 的默认值。遇到好几个类型相同的参数，写清名字还能减少把上下界传反的机会。

### 3.4.6 常见的代码错误

```systemverilog
// 这两行是两种备选声明
// task automatic sticky(ref int array[50], int a, b);
task automatic sticky(ref int array[50], input int a, b);
    for (int i = a; i <= b; i++) array[i] = 0;
endtask
```

第一行即便在 a 前面写了 int，也没有改变上一项的 ref 方向。若调用 `sticky(buf, 2, 4)`，常量 2 和 4 不能作为可写引用。补上 input 后，只有 buf 需要传入实际变量。

---

## 3.5 子程序的返回

### 3.5.1 返回（return）语句

task 和 function 都可以使用 `return`。

```systemverilog
// task 中提前返回
task automatic load_array(input int len, ref int array[]);
    if (len <= 0 || len > array.size()) begin
        $display("Bad len");
        return;                    // 提前退出
    end
    for (int i = 0; i < len; i++)
        array[i] = i;
endtask

function automatic bit success(input logic err);
    return err === 1'b0;
endfunction
```

长度不合适时，任务用一个空的 `return;` 提前结束，后面的循环不会执行。函数还要把值带回去。这里错误信号明确为 0 才返回成功。

### 3.5.2 从函数中返回一个数组

若校验函数的输出有五项，可以先用 typedef 给整个数组命名，再把这个类型用作函数返回类型。

```systemverilog
typedef int fixed_array5[5];

function automatic fixed_array5 init(input int start);
    foreach (init[i])
        init[i] = i + start;
endfunction

initial begin
    fixed_array5 f5;
    f5 = init(5);                // 整个数组被复制
    foreach (f5[i])
        $display("f5[%0d] = %0d", i, f5[i]);
end
```

上例把新数组赋给 f5，得到 5 到 9。若想就地填写已经存在的数组，可以把它作为引用传入。

```systemverilog
function automatic void fill_array(ref int f[5], input int start);
    foreach (f[i])
        f[i] = i + start;
endfunction

initial begin
    int fa[5];
    fill_array(fa, 5);
end
```

---

## 3.6 局部数据存储

### 3.6.1 自动存储

假设同一个任务要被两个进程同时调用，第一次等 10 ns，第二次只等 2 ns。两个进程需要各自记住编号和延时。

```systemverilog
module delays;
    timeunit 1ns;
    timeprecision 1ps;
    task automatic show_after(input int id, input time delay_time);
        #(delay_time);
        $display("%0d ns id=%0d", $time, id);
    endtask
    initial fork
        show_after(1, 10ns);
        show_after(2, 2ns);
    join
endmodule
```

第二次调用先结束，2 ns 打印 id 2，10 ns 打印 id 1。模块里默认静态的任务会共享形参和局部变量，两次调用可能相互覆盖。声明成 automatic，每次调用就各有一份。类的方法默认具有自动存储期。

### 3.6.2 变量的初始化

```systemverilog
task automatic log_addr(input logic [7:0] addr);
    static int calls = 0;
    logic [7:0] local_addr = addr << 2;
    calls++;
    $display("call=%0d addr=%h", calls, local_addr);
endtask
```

连续调用 `log_addr(1)` 和 `log_addr(2)`，会打印第 1 次地址 04、第 2 次地址 08。`calls` 只初始化一次，`local_addr` 则在每次进入任务时重新计算。若需要每次都重新取值，也可以把声明和赋值分成两行。

---

## 3.7 时间值

### 3.7.1 时间单位和精度

在模块里写明时间单位和时间精度，读代码时就能直接换算每一次延时。下面的四个延时依次执行，所以打印出来的是累积时间。

```systemverilog
module timing;
    timeunit 1ns;            // 时间单位：1 纳秒
    timeprecision 1ps;        // 时间精度：1 皮秒

    initial begin
        $timeformat(-9, 3, "ns", 8);
        // 参数：时间标度(-9=ns)、小数位数(3)、后缀("ns")、最小宽度(8)
        #1        $display("%t", $realtime);  // 1.000ns
        #2ns      $display("%t", $realtime);  // 3.000ns
        #0.1ns    $display("%t", $realtime);  // 3.100ns
        #41ps     $display("%t", $realtime);  // 3.141ns
    end
endmodule
```

### 3.7.2 时间参数

在上面的模块中，`#1` 和 `#1ns` 等价。把延时传给另一个模块的任务时，调用点带上单位更容易核对。`$timeformat(-9, 3, "ns", 8)` 指定时间的显示单位、小数位数、后缀和最小宽度，显示格式不会改变事件的调度时刻。

### 3.7.3 时间和变量

```systemverilog
module measure;
    timeunit 1ns;
    timeprecision 1ps;
    initial begin
        time whole;
        realtime fraction;
        whole = 2.4ns;
        fraction = 2.4ns;
        $display("%0d %0.1f", whole, fraction); // 2 2.4
        #2.4ns;
        $display("%0d %0.1f", $time, $realtime); // 2 2.4
    end
endmodule
```

`time` 以整数存储当前作用域时间单位下的数值，`realtime` 可以保留小数。实际调度还会受到时间精度的限制。

### 3.7.4 $time与$realtime的对比

上例的仿真已经走到 2.4 ns。`$time` 给出以 ns 表示的整数，`$realtime` 能返回 2.4。若在两个时钟沿之间测延迟，用两个 realtime 变量记录起止时刻再相减，可以避免两次整数舍入引入误差。
