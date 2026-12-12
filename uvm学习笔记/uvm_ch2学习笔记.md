# UVM实战 第2章 一个简单的UVM验证平台

## 2.1 验证平台的组成

从手工看波形到自动判断结果，需要下面四项能力。

| 能力 | 对应组件 | 核心问题 |
|------|----------|----------|
| 产生并施加激励 | sequence、driver | DUT 要经历哪些输入场景 |
| 采集 DUT 行为 | monitor | DUT 实际接收和输出了什么 |
| 计算期望结果 | reference model | 正确结果应该是什么 |
| 自动判断结果 | scoreboard | 实际结果与期望结果是否一致 |

同一个接口，既要看单独一包能否传过去，也要试最短帧、最长帧、连续发包、长时间空闲后再发包，以及复位前后各发一包。若规格规定了异常输入时的行为，还要单独检查错误响应。

**一包数据走哪两条路**

一条路经过真实的 DUT，输出 monitor 收到的是实际结果。另一条路从输入接口取样，参考模型按规格计算期望结果。环回 DUT 的模型很简单，完整地复制输入包就够了。换成丢弃错误帧的 DUT，模型还要判断这一包是否应该出现在输出口。

把驱动和采样同一个接口的组件放在一起，就得到一个 agent。

| 组件 | 输入端 agent | 输出端 agent |
|------|--------------|--------------|
| sequencer | 有，需要发送激励 | 没有，不需要生成输出 |
| driver | 有，需要驱动输入 | 没有，输出由DUT驱动 |
| monitor | 有，监控实际输入 | 有，监控实际输出 |
| 工作模式 | active | passive |

输入 agent 既产生驱动，也监测真正送到 DUT 的内容。输出 agent 只监测 DUT 输出，不应主动驱动输出端。

```text
sequence → sequencer → driver → 输入接口 → DUT → 输出接口
                                  │                │
                             输入 monitor      输出 monitor
                                  ↓                │
                             参考模型              │
                                  ↓                ↓
                                期望包 ─→ 比较 ←─ 实际包
```

两边不一定同时到达。例如，输入 monitor 收完一帧后，输出口还差最后一个字节。后面会用 FIFO 暂存先到的那一包。

---

## 2.2 只有driver的验证平台

### 2.2.1 最简单的验证平台

**教材 DUT**

本章使用一个非常简单的环回 DUT。输入有效时，DUT 把 `rxd` 延迟后送到 `txd`，并把 `rx_dv` 送到 `tx_en`。

```systemverilog
module dut (
    input  logic       clk,      // 时钟
    input  logic       rst_n,    // 复位，低有效
    input  logic [7:0] rxd,      // 接收数据（输入）
    input  logic       rx_dv,    // 接收数据有效标志
    output logic [7:0] txd,      // 发送数据（输出）
    output logic       tx_en     // 发送数据有效标志
);
    always_ff @(posedge clk) begin
        if (!rst_n) begin
            txd   <= '0;          // 复位时清空输出数据
            tx_en <= 1'b0;        // 复位时输出无效
        end
        else begin
            txd   <= rxd;         // 把输入数据转发到输出
            tx_en <= rx_dv;       // 把输入有效信号转发到输出
        end
    end
endmodule
```

这里是同步低有效复位。假设在第 n 个上升沿之前 `rx_dv=1`、`rxd=A5` 已经稳定，DUT 在这个沿采下它们，并在这个时间步的非阻塞赋值更新区更新输出。同样在上升沿读取旧值的下游，到第 n+1 个沿才采到这一拍的结果。

`always_ff` 要求被写的变量不能再由别的进程写入。这里用 `<=` 描述时序更新，让各级寄存器在同一个沿看到前一级的旧值。

| 信号 | 方向 | 含义 |
|------|------|------|
| `clk` | 输入 | 工作时钟 |
| `rst_n` | 输入 | 低有效复位 |
| `rxd[7:0]` | 输入 | 接收数据 |
| `rx_dv` | 输入 | 接收数据有效 |
| `txd[7:0]` | 输出 | 发送数据 |
| `tx_en` | 输出 | 发送数据有效 |

**只加一个 driver**

各小节逐步扩展验证平台，同名类的代码分步给出。定义 UVM 组件前，先引入宏定义并导入 UVM 包。

```systemverilog
`include "uvm_macros.svh"
import uvm_pkg::*;
```

先不分包，复位释放后连续送 256 个字节。为了看清 driver 做了什么，这一步和书里一样，直接访问顶层的信号，类定义放在可以解析这些层次名的作用域。到 2.2.4 节，再改成通过接口访问。

```systemverilog
class my_driver extends uvm_driver;
    function new(
        string name = "my_driver",
        uvm_component parent = null
    );
        super.new(name, parent);  // 把实例名和父结点交给 uvm_component
    endfunction
    extern virtual task main_phase(uvm_phase phase);
endclass
task my_driver::main_phase(uvm_phase phase);
    top_tb.rxd   <= '0;           // 先初始化 DUT 输入
    top_tb.rx_dv <= 1'b0;
    while (!top_tb.rst_n)
        @(posedge top_tb.clk);    // 等待复位释放
    for (int i = 0; i < 256; i++) begin
        @(posedge top_tb.clk);
        top_tb.rxd   <= $urandom_range(255, 0);
        top_tb.rx_dv <= 1'b1;
        `uvm_info("DRV", "one byte driven", UVM_LOW)
    end
    @(posedge top_tb.clk);
    top_tb.rx_dv <= 1'b0;         // 所有数据发送完成后撤销 valid
endtask
```

在 `top_tb` 中可以先手工启动这个版本。这里的 `main_phase` 还没使用参数 `phase`，等加入 objection 后就要交给 UVM 调用。

```systemverilog
initial begin
    my_driver drv;
    drv = new("drv", null);
    drv.main_phase(null);
end
```

**构造函数里的 name 和 parent**

`new("drv", null)` 中，`"drv"` 是实例名，`null` 表示由 UVM 根组件接收这个顶层组件。后面在环境里创建 driver 时，会把第二个参数换成环境自身的句柄 `this`。上面构造函数中的 `super.new(name, parent)` 就是把这两项交给父类，建立组件层次。

**main_phase**

上例的 `main_phase` 每等到一次 `@(posedge top_tb.clk)` 才送一个新字节，光发数据就要经过 256 个时钟沿。这样的代码需要写在能消耗仿真时间的 task 里。后面等待信箱、信号量或 TLM 请求的代码也一样。

**UVM 日志宏**

教材使用 `uvm_info` 代替普通 `$display`。

```systemverilog
`uvm_info("DRV", "begin to drive packet", UVM_LOW)
```

把这一行和 driver 每发一个字节时的打印对照一下。

| 参数 | 示例 | 含义 |
|------|------|------|
| ID | `"DRV"` | 日志分类标签 |
| message | `"begin..."` | 具体信息 |
| verbosity | `UVM_LOW` | 冗余度级别 |

想保留发包记录，又不想在每次仿真中都打印每个字节，可以给两类消息设置不同的 verbosity。

| 级别 | 使用建议 |
|------|----------|
| `UVM_LOW` | 默认希望看到的重要过程 |
| `UVM_MEDIUM` | 普通调试信息 |
| `UVM_HIGH` | 更详细的过程信息 |

默认日志里能看到消息级别、文件和行号、时间、组件路径、ID 和正文。比如同时例化了两个 driver，想分清消息是谁打印的，可以直接打印组件的完整路径。

```systemverilog
`uvm_info("PATH", get_full_name(), UVM_LOW)
```

与普通打印相比，UVM 日志更容易过滤、统计和定位。

### 2.2.2 加入factory机制

**component 注册**

要让 UVM factory 认识一个 component，需要注册类型。

```systemverilog
class my_driver extends uvm_driver;
    `uvm_component_utils(my_driver) // 把 my_driver 注册到 factory
    function new(string name = "my_driver",
                 uvm_component parent = null);
        super.new(name, parent);
    endfunction
    extern virtual task main_phase(uvm_phase phase);
endclass
```

注册以后，可以按名字查到 `my_driver` 这个类型。保留上一节的 `main_phase` 实现，把顶层手工创建 driver、调用任务的代码换成下面的 `run_test`。这样就由 UVM 创建组件并调度阶段。

```systemverilog
initial begin
    run_test("my_driver");        // 按注册类型名创建测试顶层
end
```

运行 `run_test("my_driver")` 时，UVM 向 factory 请求创建指定类型的组件，实例名固定为 `uvm_test_top`。它挂在 UVM 根组件下。

| 名称 | 示例 | 作用 |
|------|------|------|
| 类型名 | `my_driver` | factory 查找哪个类 |
| 实例名 | `uvm_test_top` | 这一次创建的顶层组件在树中的名字 |

**为什么要使用 type_id::create**

把 `drv = new("drv", this);` 改成 `drv = my_driver::type_id::create("drv", this);` 后，创建时会查询 factory。以后要暂时换成一个能注入错误的 driver，就能在测试里指定替换关系。第 8 章会用到这一点。

### 2.2.3 加入objection机制

**为什么 main_phase 刚开始就结束**

UVM 不会因为某个 component 的 `main_phase` 仍有后续代码，就自动一直等待。如果当前任务 phase 中没有 objection，UVM 可以结束该 phase，并终止仍在其中运行的进程。因此，driver 可能只打印“main_phase is called”，还没来得及等待时钟就被结束。

**raise 与 drop**

```systemverilog
task my_driver::main_phase(uvm_phase phase);
    phase.raise_objection(this);
    top_tb.rx_dv <= 0;
    top_tb.rxd   <= '0;
    wait (top_tb.rst_n === 1'b1);
    repeat (256) begin
        @(posedge top_tb.clk);
        top_tb.rxd   <= $urandom_range(255);
        top_tb.rx_dv <= 1'b1;
    end
    @(posedge top_tb.clk);
    top_tb.rx_dv <= 0;
    @(posedge top_tb.clk);
    phase.drop_objection(this);
endtask
```

`raise_objection(this)` 告诉当前阶段还有任务没完成，`drop_objection(this)` 在最后一个字节发完并留出采样时间后释放这份请求。其他组件若还持有 objection，阶段仍会继续。

**如果先等到时钟沿才提出 objection，会怎样？**

下面是一个反例，假设当前阶段没有其他组件在等待工作完成。

```systemverilog
task my_driver::main_phase(uvm_phase phase);
    @(posedge top_tb.clk);      // 此处还使用顶层路径
    phase.raise_objection(this);  // 可能已经等不到这一行
    phase.drop_objection(this);
endtask
```

如果先等一个时钟沿，再提出 objection，仿真可能在等到那个沿之前就结束了。通常在任务开始时先 raise，等真正需要的工作做完再 drop。

这个版本里，driver 知道发完 256 个字节就可以停。后面会把它改成长期等待下一笔请求的组件。到那时，由 test 或有限长度的 sequence 管理 objection 更合适，还得给最后一包留出采样和比较的时间。

### 2.2.4 加入virtual interface

**层次路径变了，driver 也要跟着改吗？**

上面的 driver 直接写出顶层名字。

```systemverilog
top_tb.rxd   <= data;
@(posedge top_tb.clk);
```

一旦 testbench 层次变化，driver 就要修改。例如时钟从 `top_tb.clk` 变成 `top_tb.clk_gen.clk`，所有引用都可能失效。宏只能缓解单一路径变化，不能真正消除信号与层次结构的耦合。

**定义 interface**

```systemverilog
interface my_if(input logic clk, input logic rst_n);
    logic [7:0] data;             // 协议数据
    logic       valid;            // 数据有效
endinterface
```

在 `top_tb` 中创建输入和输出 interface。

```systemverilog
my_if input_if (clk, rst_n);
my_if output_if(clk, rst_n);
dut u_dut (
    .clk   (clk),
    .rst_n (rst_n),
    .rxd   (input_if.data),
    .rx_dv (input_if.valid),
    .txd   (output_if.data),
    .tx_en (output_if.valid)
);
```

**类中使用 virtual interface**

`top_tb` 中的接口在仿真运行前就已经例化。driver 是后来创建的类对象，给它一个 `virtual my_if` 句柄，就可以让它访问那个已经存在的接口。

```systemverilog
class my_driver extends uvm_driver;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(my_driver)
    virtual my_if vif;
    extern virtual function void build_phase(uvm_phase phase);
    extern virtual task main_phase(uvm_phase phase);
endclass
```

在 `main_phase` 中，把原先的 `top_tb.clk`、`top_tb.rxd`、`top_tb.rx_dv` 和 `top_tb.rst_n` 分别换成 `vif.clk`、`vif.data`、`vif.valid` 和 `vif.rst_n`。例如驱动一个字节时可以这样写。

```systemverilog
@(posedge vif.clk);
vif.data  <= 8'hA5;
vif.valid <= 1'b1;
```

这样 driver 不再知道 interface 在 HDL 层次中的绝对路径。

**config_db 的 set**

在 `top_tb` 中把 interface 放入 config_db。

```systemverilog
initial begin
    uvm_config_db#(virtual my_if)::set(
        null,                    // top_tb 不是 component，没有 this
        "uvm_test_top",          // 本小节的顶层组件就是 driver
        "vif",                   // 字段名，必须与 get 保持一致
        input_if                 // 真正传递的 interface 实例
    );
    run_test("my_driver");        // 同一 initial 中先 set，后启动
end
```

从根组件开始找实例 `uvm_test_top`，把 `input_if` 保存到名为 `vif` 的配置项中。`set` 放在 `run_test` 前面，才能保证 driver 构建时已经有接口可以取。

**config_db 的 get**

driver 在 `build_phase` 中取出 interface。

```systemverilog
function void my_driver::build_phase(uvm_phase phase);
    super.build_phase(phase);     // 保留父类必要行为
    if (!uvm_config_db#(virtual my_if)::get(
            this,                 // 从当前 driver 上下文查找
            "",                   // 当前实例自身
            "vif",                // 必须与 set 的字段名相同
            vif                   // 获取结果写入成员变量
        )) begin
        `uvm_fatal("NO_VIF", "virtual interface vif was not configured")
    end
endfunction
```

在类内声明 `extern virtual function void build_phase(uvm_phase phase);`，就可以像上面这样把实现写在类外。找不到接口时，后面的驱动没有办法继续。这里用 `uvm_fatal` 报出缺失的字段名，默认动作会结束仿真，出错位置就停在配置阶段。

**config_db 类型必须匹配**

`config_db` 的类型参数也参与查找。传包数时，顶层可以写 `uvm_config_db#(int)::set(null, "uvm_test_top", "packet_num", 100);`，读取时仍要用 `int`。

```systemverilog
int packet_num;
if (!uvm_config_db#(int)::get(this, "", "packet_num", packet_num))
    `uvm_fatal("NO_CFG", "packet_num was not configured")
```

`get` 失败时，按下面三项核对。

| 匹配项 | set 写什么 | get 写什么 | 对不上会怎样 |
|--------|------------|------------|--------------|
| 参数化类型 | `#(int)` | `#(int)` | 查找的配置类型不同 |
| 路径 | `"uvm_test_top"` | 顶层组件中的 `this, ""` | 精确路径只匹配指定组件，传给子组件时需写出子路径或合适的通配符 |
| 字段名 | `"packet_num"` | `"packet_num"` | 拼写或大小写不同会查不到 |

**build_phase**

`build_phase` 在仿真时间 0 自顶向下执行。父组件先读配置，决定建几个子组件，再轮到子组件准备自己的端口和成员对象。它是函数阶段，可以调用 `get` 读取配置，不能停下来等一个时钟沿。

---

## 2.3 为验证平台加入各个组件

### 2.3.1 加入transaction

前面的 driver 连发了 256 个字节。现在希望把一帧作为整体交给 driver，由它决定每一拍要送哪个字节。先用一个 transaction 把帧里的字段放在一起。

以太网帧的目的地址有 6 字节，源地址也有 6 字节，类型字段占 2 字节。算上 46 字节的最小载荷和 4 字节校验字段，一帧正好 64 字节。下面的练习只模拟这些字段的收发，省略前导码、帧起始标志和真实 CRC 运算。

**transaction 定义**

```systemverilog
class my_transaction extends uvm_sequence_item;
    rand bit [47:0] dmac;         // 目的 MAC 地址
    rand bit [47:0] smac;         // 源 MAC 地址
    rand bit [15:0] ether_type;   // 以太网类型
    rand byte       pload[];      // 可变长 payload
    bit [31:0] crc;               // 随机化结束后据其他字段计算
    constraint payload_c {
        pload.size() inside {[46:1500]};
    }
    function bit [31:0] calc_crc();
        return 32'h0;             // 教材示例省略真实 CRC 算法
    endfunction
    function void post_randomize();
        crc = calc_crc();         // 随机化后根据其他字段重新计算 CRC
    endfunction
    `uvm_object_utils(my_transaction)
    function new(string name = "my_transaction");
        super.new(name);          // object 没有 parent 参数
    endfunction
endclass
```

**component 与 object 的区别**

| 对比项 | uvm_component | uvm_object |
|--------|---------------|------------|
| 典型类型 | driver、monitor、env、agent | transaction、sequence |
| 生命周期 | 通常贯穿整个仿真 | 按需创建和销毁 |
| 是否进入 UVM 树 | 是 | 否 |
| new 参数 | name、parent | 通常只有 name |
| 注册宏 | `uvm_component_utils` | `uvm_object_utils` |
| 创建方式 | `type_id::create(name, parent)` | `type_id::create(name)` |

`uvm_sequence_item` 最终继承自 `uvm_object`。一场测试可以创建上千个这样的包，组件树里的 driver 仍然只有原来那一个。

**driver 把 transaction 串行化**

接口宽度是 8 位，一帧要拆成多个时钟周期。沿用本节例程的约定，先发 `dmac` 的最低字节，再向高位取。例如 `48'h11_22_33_44_55_66` 在这个练习中依次送出 `66 55 44 33 22 11`。这是示例自己的打包顺序，实现真实以太网接口时要按协议约定字段和字节顺序。

```systemverilog
task my_driver::drive_one_pkt(my_transaction tr);
    byte unsigned data_q[$];                       // 字节队列：串行化缓冲
    // 按协议规定顺序把字段压入队列
    for (int i = 0; i < 6; i++)
        data_q.push_back(tr.dmac[8*i +: 8]);       // 压入 dmac（目的MAC，6字节）
    for (int i = 0; i < 6; i++)
        data_q.push_back(tr.smac[8*i +: 8]);       // 压入 smac（源MAC，6字节）
    data_q.push_back(tr.ether_type[7:0]);          // 压入 ether_type（低字节在前）
    data_q.push_back(tr.ether_type[15:8]);         // 压入 ether_type（高字节）
    foreach (tr.pload[i])
        data_q.push_back(tr.pload[i]);             // 压入 pload（载荷，长度随机）
    for (int i = 0; i < 4; i++)
        data_q.push_back(tr.crc[8*i +: 8]);        // 压入 crc（校验，4字节）
    `uvm_info("DRV", "begin to drive one packet", UVM_LOW)
    while (data_q.size() != 0) begin               // 队列非空就继续发
        @(posedge vif.clk);                        // 每个时钟沿发 1 字节
        vif.valid <= 1'b1;                         // 拉高有效标志
        vif.data  <= data_q.pop_front();           // 弹出队头驱动到 data
    end
    @(posedge vif.clk);                            // 再等一拍
    vif.valid <= 1'b0;                             // 拉低有效标志，发送结束
endtask
```

这一过程叫 serialization 或 packing。monitor 执行相反的 deserialization 或 unpacking。

### 2.3.2 加入env

**为什么需要 env**

`run_test` 只创建一个测试顶层。完整平台却有 driver、monitor、model 和 scoreboard 等多个组件。因此需要一个容器统一创建这些组件。UVM 中这个容器通常派生自 `uvm_env`。

```systemverilog
class my_env extends uvm_env;                 // env 容器：负责统一创建平台组件
    my_driver drv;                            // 声明 driver 句柄
    `uvm_component_utils(my_env)              // 注册到 factory
    function new(string name = "my_env",
                 uvm_component parent = null);
        super.new(name, parent);              // 调用父类构造函数
    endfunction
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);             // 先执行父类 build
        drv = my_driver::type_id::create("drv", this);  // 创建 driver 并挂到 env 树下
    endfunction
endclass
```

`create("drv", this)` 中的 `this` 就是正在创建子组件的 env。这个 driver 将以 `drv` 为名，出现在该 env 下面。

当 `run_test("my_env")` 创建顶层环境时，driver 的完整路径变成 `uvm_test_top.drv`。等它被装进输入 agent，再在环境上面加一层 test，完整路径就会变成 `uvm_test_top.env.i_agt.drv`。

如果原本能取到的 `vif` 突然取不到，可以先打印 `get_full_name()`，把实际路径和顶层 `set` 的第二个参数放在一起看。

### 2.3.3 加入monitor

**monitor 的职责**

monitor 与 driver 方向相反。

| driver | monitor |
|--------|---------|
| transaction -> signal | signal -> transaction |
| 主动驱动接口 | 被动观察接口 |
| 了解发送时序 | 了解采样时序 |
| 不能用于输出端主动驱动 | 可用于输入端和输出端 |

monitor 应该是非侵入式的，不能改变 DUT 信号。

**monitor 骨架**

```systemverilog
class my_monitor extends uvm_monitor;            // monitor：观察 DUT 接口，不驱动信号
    virtual my_if vif;                            // 接口句柄（从 config_db 获取）
    uvm_analysis_port #(my_transaction) ap;       // 分析端口：把采集到的包广播出去
    `uvm_component_utils(my_monitor)              // 注册到 factory
    function new(string name = "my_monitor",
                 uvm_component parent = null);
        super.new(name, parent);                  // 调用父类构造函数
    endfunction
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);                 // 先执行父类 build
        if (!uvm_config_db#(virtual my_if)::get(
                this, "", "vif", vif))            // 从 config_db 取 interface
            `uvm_fatal("NO_VIF", "monitor vif was not configured")  // 取不到直接终止仿真
        ap = new("ap", this);                     // analysis_port 必须先创建
    endfunction
    task main_phase(uvm_phase phase);
        my_transaction tr;
        while (1) begin                           // monitor 是常驻组件
            tr = my_transaction::type_id::create("tr");   // 创建空包
            collect_one_pkt(tr);                  // 从接口恢复出一个完整包
            ap.write(tr);                         // 广播给后续订阅者
        end
    endtask
    extern task collect_one_pkt(my_transaction tr);
endclass
```

**怎样知道一包收完了**

这个接口约定，连续为高的 `valid` 表示同一帧，两帧之间至少有一拍无效。先等第一个有效字节，连续采集，遇到无效拍就可以拆字段了。

```systemverilog
task my_monitor::collect_one_pkt(my_transaction tr);
    byte unsigned q[$];
    do @(posedge vif.clk); while (vif.rst_n !== 1 || vif.valid !== 1);
    while (vif.valid === 1) begin
        if ($isunknown(vif.data))
            `uvm_error("MON", "data contains X/Z")
        q.push_back(vif.data);
        @(posedge vif.clk);
    end
    if (q.size() < 18)
        `uvm_fatal("SHORT", "incomplete header or CRC")
    for (int i = 0; i < 6; i++) tr.dmac[8*i +: 8] = q.pop_front();
    for (int i = 0; i < 6; i++) tr.smac[8*i +: 8] = q.pop_front();
    tr.ether_type[7:0]  = q.pop_front();
    tr.ether_type[15:8] = q.pop_front();
    tr.pload = new[q.size()-4];
    foreach (tr.pload[i]) tr.pload[i] = q.pop_front();
    for (int i = 0; i < 4; i++) tr.crc[8*i +: 8] = q.pop_front();
endtask
```

这里检查 18 字节是为了安全地拆出头部和 CRC。以太网最小帧长还需要按 64 字节单独检查。例子假设发包期间没有复位，若允许中途复位，应丢弃正在收集的半包。

driver 计划送出 64 个字节，若 `valid` 提早一拍拉低，输入 monitor 实际只会收到 63 个字节。它把这 63 个字节交给模型，才能正确反映 DUT 看见了什么。再把输入与发送计划核对，才有机会发现这次驱动本身出了问题。

### 2.3.4 封装成agent

**agent 封装协议组件**

driver、monitor 和 sequencer 都围绕同一接口协议工作。UVM 通常把它们封装成 agent。不同 agent 通常代表不同协议或接口实例。

```systemverilog
class my_agent extends uvm_agent;
    my_sequencer sqr;
    my_driver    drv;
    my_monitor   mon;
    uvm_analysis_port #(my_transaction) ap;
    `uvm_component_utils(my_agent)
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    extern virtual function void build_phase(uvm_phase phase);
    extern virtual function void connect_phase(uvm_phase phase);
endclass
```

**active 与 passive**

`uvm_agent` 自带 `is_active`。其类型是 `uvm_active_passive_enum`。

| 模式 | sequencer | driver | monitor | 用途 |
|------|-----------|--------|---------|------|
| `UVM_ACTIVE` | 创建 | 创建 | 创建 | 主动产生和驱动流量 |
| `UVM_PASSIVE` | 不创建 | 不创建 | 创建 | 只观察接口 |

```systemverilog
function void my_agent::build_phase(uvm_phase phase);
    super.build_phase(phase);
    if (is_active == UVM_ACTIVE) begin
        sqr = my_sequencer::type_id::create("sqr", this);
        drv = my_driver   ::type_id::create("drv", this);
    end
    mon = my_monitor::type_id::create("mon", this);
endfunction
```

monitor 无论 active 还是 passive 都应创建。

**env 中创建两个 agent**

```systemverilog
function void my_env::build_phase(uvm_phase phase);
    super.build_phase(phase);
    i_agt = my_agent::type_id::create("i_agt", this);
    o_agt = my_agent::type_id::create("o_agt", this);
    i_agt.is_active = UVM_ACTIVE;   // 输入端需要产生并驱动流量
    o_agt.is_active = UVM_PASSIVE;  // 输出端只允许观察
endfunction
```

更完整的项目常通过 config_db 配置 `is_active`，减少 env 对 agent 内部的直接控制。
加入 `base_test` 后，顶层的配置可以按接口分别写。两个 monitor 获取的字段名相同，实例路径决定它们各自拿到哪个接口。

```systemverilog
initial begin
    uvm_config_db#(virtual my_if)::set(null, "uvm_test_top.env.i_agt.*", "vif", input_if);
    uvm_config_db#(virtual my_if)::set(null, "uvm_test_top.env.o_agt.mon", "vif", output_if);
    run_test();
end
```

### 2.3.5 加入reference model

输入 monitor 接收到一包数据，哪一包应该从出口出来？本章的 DUT 只延迟一拍，不改内容，所以参考模型复制输入包就得到了期望包。换成协议转换模块，模型还要按配置重排字段，必要时维护寄存器状态或调用 C/C++ 算法模型。

**model 的端口**

```systemverilog
class my_model extends uvm_component;
    uvm_blocking_get_port #(my_transaction) port; // 获取输入事务
    uvm_analysis_port     #(my_transaction) ap;   // 广播期望事务
    `uvm_component_utils(my_model)
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        port = new("port", this);
        ap   = new("ap", this);
    endfunction
    task main_phase(uvm_phase phase);
        my_transaction in_tr;
        my_transaction exp_tr;
        while (1) begin
            port.get(in_tr);      // 阻塞，直到收到输入 monitor 的事务
            exp_tr = my_transaction::type_id::create("exp_tr");
            exp_tr.copy(in_tr);   // 本章 DUT 是环回，所以期望值等于输入
            ap.write(exp_tr);     // 把期望事务送给 scoreboard
        end
    endtask
endclass
```

如果让 `exp_tr = in_tr`，两个句柄都指向同一包，后面改写目的地址，输入记录也会跟着变。这里创建新对象再调用 `copy`。为了让 `copy` 能复制自定义字段，需要把 2.3.7 节的字段宏加入事务类，或自己实现 `do_copy`。后面的 `compare` 也有同样的前提。

**两个组件怎样交换事务**

输入 monitor 调用 `ap.write(tr)`，依次执行每个订阅者的 `write` 函数，全部返回后才继续。函数不能等下一个时钟沿。参考模型调用的 `get` 是任务，没收到输入时可以一直等。

| 对比项 | analysis_port | blocking_get_port |
|--------|---------------|-------------------|
| 动作 | `ap.write(tr)` | `port.get(tr)` |
| 调用行为 | 同步广播，不能消耗仿真时间 | 取走一笔数据，空时可以等待 |
| 接收方 | 可有多个（订阅） | 通常一个 |
| 谁在用 | monitor、model（发布方） | model、scoreboard（消费方） |

**analysis FIFO**

在 env 里声明 `uvm_tlm_analysis_fifo #(my_transaction) agt_mdl_fifo;`，并在 `build_phase` 用 `agt_mdl_fifo = new("agt_mdl_fifo", this);` 创建实例。FIFO 两侧接受的调用方式不同。

- monitor 调用 `ap.write(tr)` 时，FIFO 的 `analysis_export` 收到事务并入队。
- 模型调用 `port.get(tr)` 时，FIFO 的 `blocking_get_export` 返回队首事务。先有 `get` 时，模型会停在这一句，直到 monitor 写入。

假如 monitor 在 100 ns 和 120 ns 发布两帧，模型到 130 ns 才开始取，第一次 `get` 取到 100 ns 那帧，第二次取到 120 ns 那帧。FIFO 里保存的是句柄，所以 monitor 每次收包都单独创建对象。

**connect_phase**

连接在 `connect_phase` 中完成。

```systemverilog
function void my_env::connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    // 输入 monitor -> FIFO
    i_agt.ap.connect(agt_mdl_fifo.analysis_export);
    // FIFO -> reference model
    mdl.port.connect(agt_mdl_fifo.blocking_get_export);
endfunction
```

`connect_phase` 从子组件向父组件执行。先看 agent 怎样把 monitor 的端口交给上层使用。

**agent 暴露 monitor 端口**

agent 可以把 monitor 的 analysis port 暴露为自己的 `ap`。

```systemverilog
function void my_agent::connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    ap = mon.ap;                  // agent.ap 指向 monitor.ap
endfunction
```

agent 的 `connect_phase` 先于 env 执行。因此 env 连接 `i_agt.ap` 时，它已经指向 monitor 的端口。

### 2.3.6 加入scoreboard

scoreboard 要同时拿到两份记录。参考模型送来的期望包从 `exp_port` 取，输出 monitor 采集的实际包从 `act_port` 取。

```systemverilog
class my_scoreboard extends uvm_scoreboard;
    my_transaction expect_queue[$];
    int unsigned compared_count = 0;
    uvm_blocking_get_port #(my_transaction) exp_port;
    uvm_blocking_get_port #(my_transaction) act_port;
    `uvm_component_utils(my_scoreboard)
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    extern virtual task main_phase(uvm_phase phase);
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        exp_port = new("exp_port", this);
        act_port = new("act_port", this);
    endfunction
endclass
```

**并行接收与比较**

```systemverilog
task my_scoreboard::main_phase(uvm_phase phase);
    my_transaction get_expect;   // 只由期望事务进程写入
    my_transaction get_actual;   // 只由实际事务进程写入
    my_transaction expected;     // 从期望队列弹出的待比较事务
    fork
        // 进程一：持续收集期望事务
        forever begin
            exp_port.get(get_expect);
            expect_queue.push_back(get_expect);
        end
        // 进程二：持续收集 DUT 实际输出并比较
        forever begin
            act_port.get(get_actual);
            if (expect_queue.size() == 0) begin
                `uvm_error("SCB", "actual transaction arrived before expected")
            end
            else begin
                expected = expect_queue.pop_front();
                compared_count++;
                if (get_actual.compare(expected))
                    `uvm_info("SCB", "compare successfully", UVM_LOW)
                else begin
                    `uvm_error("SCB", "compare failed")
                    expected.print();   // 打印期望值便于定位
                    get_actual.print(); // 打印实际值便于定位
                end
            end
        end
    join
endtask
```

这个写法有一个前提，期望包先入队，实际包后到。书中的环回电路有一拍延迟，模型只需复制输入对象，所以这个顺序成立。换成耗时模型，或者两路可能同一时刻返回，先执行哪个进程就会影响比较结果。顺序固定的接口可以给两路各接一个 FIFO，按顺序各取一个再比较。

```systemverilog
// 在 my_env 中声明 mdl_scb_fifo 和 agt_scb_fifo，与 agt_mdl_fifo 同类型。
// 在 build_phase 创建它们，在 connect_phase 追加以下连接。
mdl.ap.connect(mdl_scb_fifo.analysis_export);
scb.exp_port.connect(mdl_scb_fifo.blocking_get_export);
o_agt.ap.connect(agt_scb_fifo.analysis_export);
scb.act_port.connect(agt_scb_fifo.blocking_get_export);
```

如果原本应当收到十帧，却只比对了九帧，九次比较都成功依旧有问题。因此测试结束时还要检查总数、未匹配的期望包和 FIFO 的残留，并且为一直等不到的包设置超时。

**uvm_error**

```systemverilog
`uvm_error("SCB", "compare failed")
```

`uvm_error` 表示检查失败，但通常不会立即结束仿真。这允许一次回归收集多个错误。

| 宏 | 用途 | 一般行为 |
|----|------|----------|
| `uvm_info` | 普通信息 | 受 verbosity 控制 |
| `uvm_warning` | 可疑但可继续 | 继续仿真 |
| `uvm_error` | 明确错误 | 计数并继续 |
| `uvm_fatal` | 无法继续的平台错误 | 结束仿真 |

### 2.3.7 加入field_automation机制

假设包里新加了一个字段，打印、复制、比较、打包、解包五个方法都要跟着改。如果写漏了比较，即使新字段传错了，scoreboard 也可能报告通过。UVM 提供的字段宏可以把这些操作用到的字段集中登记。

**注册字段**

```systemverilog
// 在 2.3.1 的 my_transaction 类内，以下代码替换原来的单行注册宏。
    `uvm_object_utils_begin(my_transaction)          // 开启字段注册
        `uvm_field_int      (dmac,       UVM_ALL_ON) // 登记整型字段（bit/logic/int 都用它）
        `uvm_field_int      (smac,       UVM_ALL_ON)
        `uvm_field_int      (ether_type, UVM_ALL_ON)
        `uvm_field_array_int(pload,      UVM_ALL_ON) // 数组字段用 array 版（长度可变，处理方式不同）
        `uvm_field_int      (crc,        UVM_ALL_ON)
    `uvm_object_utils_end                            // 结束注册
```

`uvm_field_int` 处理整数类字段，动态数组 `pload` 用 `uvm_field_array_int`。这里用 `UVM_ALL_ON` 为这些字段开启自动操作。增加一个字段后，可故意只改它再做一次 `compare`，确认比较器能报出差异。

**自动方法**

用下面三行分别试一下复制、比较和打印。

```systemverilog
dst.copy(src);                    // 复制已注册字段
same = actual.compare(expected);  // 比较已注册字段
tr.print();                       // 打印已注册字段
```

把事务转换成字节数组时，用 `pack_bytes` 接住打包结果。

```systemverilog
byte unsigned data_array[];
int bit_count;
bit_count = tr.pack_bytes(data_array);
```

`pack_bytes` 返回位数。书里的例子所有字段都占整数个字节，所以用位数除以 8 就得到发送的字节数。接收端要采用相同的 packer 配置来 `unpack_bytes`。例如在教材这种不附带长度元数据的格式里，先根据帧长减去固定的 18 字节，分配好 `pload`，再解包。

```systemverilog
tr.pload = new[payload_size];
bit_count = tr.unpack_bytes(data_array);
```

**能解包回来，就能确定发对了吗？**

还差一步。若把 `smac` 和 `dmac` 的注册顺序同时颠倒，收发两端使用同一份定义，自测仍可能通过。取一组值各不相同的地址，独立写出前 14 字节应有的顺序，再和实际接口逐字节比对。字段顺序、位序、动态数组元数据都会影响结果。若默认格式与接口不符，可以沿用 2.3.1 的显式打包方式。

---

## 2.4 UVM的终极大作：sequence

### 2.4.1 在验证平台中加入sequencer

前面的 driver 已经会发送任意一帧。接下来想写两个测试，一个总发最小帧，另一个随机改变帧长。把随机化移到 sequence 里，driver 就可以原样复用。两条 sequence 如果同时想发包，由 sequencer 决定先接收哪一条的请求。

**sequencer 定义**

```systemverilog
class my_sequencer extends uvm_sequencer #(my_transaction);
    `uvm_component_utils(my_sequencer)
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
endclass
```

sequencer 是 parameterized component。参数 `my_transaction` 表示它传递哪种 sequence item。

**driver 也要参数化**

```systemverilog
class my_driver extends uvm_driver #(my_transaction);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(my_driver)
    virtual my_if vif;
    extern virtual function void build_phase(uvm_phase phase);
    extern virtual task drive_one_pkt(my_transaction tr);
    extern virtual task main_phase(uvm_phase phase);
endclass
```

参数化后，driver 内建的 `req` 句柄就是 `my_transaction` 类型。`build_phase` 沿用 2.2.4 的实现，`drive_one_pkt` 沿用 2.3.1 的发送逻辑。下一节再改写 `main_phase`，让 driver 等 sequencer 送来下一包。

### 2.4.2 sequence机制

**sequence 定义**

```systemverilog
class my_sequence extends uvm_sequence #(my_transaction);
    my_transaction m_trans;
    `uvm_object_utils(my_sequence)
    function new(string name = "my_sequence");
        super.new(name);
    endfunction
    virtual task body();
        repeat (10) begin
            `uvm_do(m_trans)     // 创建、随机化并发送 transaction
        end
    endtask
endclass
```

sequence 用 `uvm_object_utils` 注册。它按场景创建，启动后执行 `body()`，不会在组件树中增加一个结点。

**uvm_do 做了什么**

上面每执行一次 `uvm_do(m_trans)`，就完成一次这样的交接。

1. 创建 `m_trans`。
2. 等待 sequencer 授权。
3. 随机化 transaction。
4. 把 transaction 交给 sequencer。
5. 等待 driver 确认这笔请求已处理。

第 6 章会用 `start_item` 和 `finish_item` 展开同样的过程。这里只想让某一次发送的载荷恰好是 60 字节，可以给这次调用加一个临时约束。

```systemverilog
`uvm_do_with(m_trans, {
    m_trans.pload.size() == 60;
})
```

**连接 driver 与 sequencer**

active agent 在 build_phase 中同时创建二者。

```systemverilog
if (is_active == UVM_ACTIVE) begin
    sqr = my_sequencer::type_id::create("sqr", this);
    drv = my_driver   ::type_id::create("drv", this);
end
```

接下来把这个连接追加到 `my_agent::connect_phase` 里，保留前面的 `ap = mon.ap;`。

```systemverilog
if (is_active == UVM_ACTIVE) begin
    drv.seq_item_port.connect(sqr.seq_item_export);
end
```

passive agent 没有 driver 和 sequencer，因此连接前必须判断 `is_active`。

**driver 获取 item**

```systemverilog
task my_driver::main_phase(uvm_phase phase);
    vif.data  <= '0;
    vif.valid <= 1'b0;
    while (!vif.rst_n)
        @(posedge vif.clk);
    forever begin
        seq_item_port.get_next_item(req); // 阻塞等待下一个事务
        drive_one_pkt(req);               // 按接口协议完成驱动
        seq_item_port.item_done();        // 确认该事务已经处理完成
    end
endtask
```

假如 `get_next_item` 已经取到请求，driver 却忘了调用 `item_done`，sequence 就会停在等待确认的地方。对照下面的时序，可以看出是没有等到授权，还是没有收到完成通知。

```mermaid
sequenceDiagram
    participant Seq as sequence
    participant Sqr as sequencer
    participant Drv as driver

    Note over Seq,Sqr: 第一段：请求与授权（start_item）
    Seq->>Sqr: 请求发送 item
    Drv->>Sqr: get_next_item 请求下一笔事务
    Sqr-->>Seq: 授权（grant）

    Note over Seq,Sqr: 第二段：交付与完成（finish_item）
    Seq->>Sqr: 随机化后交付 item
    Sqr-->>Drv: 转发 req
    Drv->>Drv: 驱动接口信号（drive）
    Drv->>Sqr: item_done 确认完成
    Sqr-->>Seq: uvm_do 返回
```

`uvm_do` 通常要等 driver 调用 `item_done` 后才完成。这保证 sequence 产生事务的节奏与 driver 实际处理能力同步。

**手工启动 sequence**

可以在 env 的 main_phase 中创建并启动 sequence。

```systemverilog
task my_env::main_phase(uvm_phase phase);
    my_sequence seq;
    phase.raise_objection(this);
    seq = my_sequence::type_id::create("seq");
    seq.start(i_agt.sqr);
    // 本例固定发 10 包，scb 在每次比较完成后递增 compared_count。
    wait (scb.compared_count == 10);
    phase.drop_objection(this);
endtask
```

`start` 的参数是目标 sequencer。前面 scoreboard 里的 `compared_count` 每比完一包递增一次。等待计数达到 10 还要配合测试超时，否则 DUT 丢了一包就会一直等下去。

### 2.4.3 default_sequence的使用

也可以在环境的 `build_phase` 里提前指定某个 sequencer 在 `main_phase` 默认启动哪条 sequence。采用这种方式时，去掉上一节的手工 `start`，避免重复发包。

```systemverilog
uvm_config_db#(uvm_object_wrapper)::set(
    this,
    "i_agt.sqr.main_phase",          // 从 env 出发定位到组件和阶段
    "default_sequence",
    my_sequence::type_id::get()      // 传入注册类型的代理对象
);
```

路径最后的 `main_phase` 也参与匹配。同一个 sequencer 可以在不同任务阶段使用不同的默认序列。
上面的路径相对于 `env`。若在 `top_tb` 中为最后的完整平台做同一项设置，用 `null` 作上下文时要写全路径。

```systemverilog
uvm_config_db#(uvm_object_wrapper)::set(
    null,
    "uvm_test_top.env.i_agt.sqr.main_phase",
    "default_sequence",
    my_sequence::type_id::get()
);
```

**default_sequence 的 objection**

默认序列需要有人维持阶段。教材使用 UVM 1.1d 的 `starting_phase` 字段。把下面的 `body()` 换进 `my_sequence`，就能让它在作为默认序列时自行管理 objection。

```systemverilog
virtual task body();
    if (starting_phase != null)
        starting_phase.raise_objection(this);
    repeat (10)
        `uvm_do(m_trans)
    #1000;                       // 给 DUT 和 scoreboard 留出处理时间
    if (starting_phase != null)
        starting_phase.drop_objection(this);
endtask
```

手工调用 `start` 时，`starting_phase` 可能为 `null`。使用 UVM 1.2 或较新的类库时，可以在 `body` 的开头用 `uvm_phase ph = get_starting_phase();` 取得阶段，后面的判空和两次调用都改用 `ph`。
这里的 `#1000` 是教材留给末包的等待时间，改变时钟周期或增加模型延迟之后就未必够用。若需要精确控制结束时间，可以把 objection 交给 test，等待比较计数达到预期再撤销。

---

## 2.5 建造测试用例

### 2.5.1 加入base_test

现在给 env 加一个父组件 `base_test`。它负责创建公共环境，指定默认序列，并在最后读取报告计数。具体测试继承它，只改与本次场景有关的配置。UVM 树的根仍是 `uvm_root`，测试实例的全名为 `uvm_test_top`。

```systemverilog
class base_test extends uvm_test;            // test 基类（组件）
    my_env env;                              // 持有 env 句柄（平台容器）
    `uvm_component_utils(base_test)          // 注册进 factory
    function new(string name = "base_test",
                 uvm_component parent = null);
        super.new(name, parent);
    endfunction
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        env = my_env::type_id::create("env", this);
        uvm_config_db#(uvm_object_wrapper)::set(      // 给 sequencer 挂默认序列
            this,                                     // test 自己放
            "env.i_agt.sqr.main_phase",               // 路径：env 下 sequencer 的 main_phase
            "default_sequence",                       // 固定字段名
            my_sequence::type_id::get()               // 挂哪个序列（类句柄）
        );
    endfunction
    function void report_phase(uvm_phase phase);      // 仿真结束时汇报
        uvm_report_server server;
        int error_num;
        super.report_phase(phase);
        server = uvm_report_server::get_server();
        error_num = server.get_severity_count(UVM_ERROR);  // 数整个仿真的 ERROR 数
        $display("UVM_ERROR count = %0d", error_num);
    endfunction
endclass
```

`report_phase` 只负责汇报。一次测试可能零报错，也零收包。先在 `check_phase` 核对处理的包数、未匹配队列和超时标志，让遗漏也能触发 `uvm_error`，再看报告才有意义。独立的 SystemVerilog 断言失败也要纳入回归判定。

**加入 base_test 后的 UVM 树**

```text
uvm_test_top : my_caseN / base_test    ← run_test 创建的测试实例
└── env : my_env
    ├── i_agt : my_agent [ACTIVE]       ← 输入 agent：主动发激励
    │   ├── sqr : my_sequencer
    │   ├── drv : my_driver             ← 发信号
    │   └── mon : my_monitor            ← 采集输入端已接收的数据
    ├── mdl : my_model                  ← 参考模型：算期望
    ├── scb : my_scoreboard             ← 计分板：对比
    └── o_agt : my_agent [PASSIVE]      ← 输出 agent：只看
        └── mon : my_monitor            ← 采输出（passive 只有 monitor）
```

图里省略了用来连接各组件的 FIFO。transaction 和 sequence 是普通对象，不占组件树中的结点。

### 2.5.2 UVM中测试用例的启动

第一个测试调用原有约束随机发十包。第二个测试把每包的载荷限定为 60 字节。两条 sequence 都在 `main_phase` 启动，下面沿用教材 1.1d 的 `starting_phase` 写法。

**case0**

```systemverilog
class case0_sequence extends uvm_sequence #(my_transaction);
    my_transaction m_trans;
    `uvm_object_utils(case0_sequence)          // object 注册宏（sequence 不上树）
    function new(string name = "case0_sequence");
        super.new(name);
    endfunction
    task body();
        if (starting_phase != null)
            starting_phase.raise_objection(this);
        repeat (10)
            `uvm_do(m_trans)     // 使用 transaction 原有约束（发 10 个默认约束的包）
        #1000;  // 沿用 2.4.3 的固定等待
        if (starting_phase != null)
            starting_phase.drop_objection(this);
    endtask
endclass
class my_case0 extends base_test;              // 具体测试：继承 base_test（平台已搭好）
    `uvm_component_utils(my_case0)             // 注册进 factory（+UVM_TESTNAME 靠它查找）
    function new(string name = "my_case0",
                 uvm_component parent = null);
        super.new(name, parent);
    endfunction
    function void build_phase(uvm_phase phase);
        super.build_phase(phase); // 由 base_test 创建 env
        uvm_config_db#(uvm_object_wrapper)::set(   // 只做一件事：换默认序列
            this,
            "env.i_agt.sqr.main_phase",            // 还是那个 sequencer 的 main_phase
            "default_sequence",
            case0_sequence::type_id::get()         // 换成 case0 的序列
        );
    endfunction
endclass
```

**case1 与 uvm_do_with**

```systemverilog
class case1_sequence extends uvm_sequence #(my_transaction);
    my_transaction m_trans;
    `uvm_object_utils(case1_sequence)
    function new(string name = "case1_sequence");
        super.new(name);
    endfunction
    task body();
        if (starting_phase != null)
            starting_phase.raise_objection(this);
        repeat (10) begin
            `uvm_do_with(m_trans, {                 // 带临时约束发包
                m_trans.pload.size() == 60; // 本 test 固定 payload 长度（只这次生效）
            })
        end
        #1000;
        if (starting_phase != null)
            starting_phase.drop_objection(this);
    endtask
endclass
```

60 字节载荷加上 18 字节固定字段，线路上一帧应有 78 个有效字节。`uvm_do_with` 添加的约束只对这次随机化生效。如果把 60 改成 20，它就会与原来 46～1500 的约束冲突。

照 `my_case0` 的结构定义并注册 `my_case1`，把 `default_sequence` 对应的类型改为 `case1_sequence::type_id::get()`。

**命令行选择 test**

在顶层的接口配置之后调用无参数的 `run_test()`，仿真命令追加 `+UVM_TESTNAME=my_case0` 或 `+UVM_TESTNAME=my_case1`。这里写的是已注册的测试类型名，启动之后两个测试的实例名都叫 `uvm_test_top`。

如果换了测试却仍然看到随机长度的包，可以沿下表定位是哪一步没有切换成功。

| 阶段 | 关键检查 |
|------|----------|
| run_test | test 类型已注册，根实例为 uvm_test_top |
| build_phase | UVM 树完整，active/passive 配置正确 |
| config_db | driver/monitor 均取得正确 virtual interface |
| connect_phase | driver-sqr、monitor-FIFO、FIFO-scoreboard 已连接 |
| sequence | objection 已提起，item 能够持续产生 |
| driver | get_next_item 与 item_done 成对 |
| monitor | 每个完整协议包只发布一次 |
| model | 输入事务转换为独立的期望事务 |
| scoreboard | expected/actual 数量一致且最终队列清空 |
| report_phase | ERROR/FATAL 数量和残留事务共同决定 PASS/FAIL |

想核对实际建起来的层次，可以在 `base_test` 中声明 `extern virtual function void end_of_elaboration_phase(uvm_phase phase);`，然后在类外实现它。

```systemverilog
function void base_test::end_of_elaboration_phase(  // build+connect 之后自动执行
    uvm_phase phase
);
    super.end_of_elaboration_phase(phase);

    uvm_top.print_topology();     // 打印整棵 UVM 树：检查实例名、父子关系和 active 结构
endfunction
```

如果只想核对接口配置路径，在 `my_env::connect_phase` 的连接完成后打印这两个实例名即可。

```systemverilog
`uvm_info("PATH", i_agt.drv.get_full_name(), UVM_LOW)
`uvm_info("PATH", o_agt.mon.get_full_name(), UVM_LOW)
```

若已经能看到输入包，却迟迟没有比对记录，沿数据流找最后一次成功传递。输入 monitor 已经写进 FIFO，而模型的 `get` 没返回，重点查连接。如果期望包已入队，实际包一直没到，就去看 `tx_en`、输出 monitor 和末包的等待时间。
