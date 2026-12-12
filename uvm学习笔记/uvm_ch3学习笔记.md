# UVM实战 第3章 UVM基础

## 3.1 uvm_component与uvm_object

### 3.1.1 uvm_component派生自uvm_object

```text
uvm_void
└── uvm_object
    ├── uvm_transaction
    │   └── uvm_sequence_item
    │       └── uvm_sequence_base
    │           └── uvm_sequence #(REQ, RSP)
    └── uvm_report_object
        └── uvm_component
            ├── uvm_driver
            ├── uvm_monitor
            ├── uvm_agent
            ├── uvm_env
            ├── uvm_scoreboard
            ├── uvm_test
            └── uvm_root
```

沿着图往上找，driver 通过 `uvm_component`、`uvm_report_object` 继承到 `uvm_object`。报文走的是另一条分支。它们都能取名字、注册到 factory，但只有 driver 这类组件才在平台里占据一个固定的位置。

**普通对象和组件有哪些共同点？**

| 能力 | uvm_object | uvm_component |
|------|------------|---------------|
| factory 注册与创建 | 支持 | 支持 |
| print/copy/compare | 支持 | 继承支持，但部分操作受限制 |
| name | 支持 | 支持 |
| parent | 没有 component parent | 有 |
| UVM 树结点 | 否 | 是 |
| phase 自动执行 | 否 | 是 |
| report 层次控制 | 基础能力 | 可沿 component 层次控制 |
| config 层次查找 | 不作为普通树结点 | 支持 |

**继承关系和组件层次**

`my_driver` 是从哪个类派生出来的？看定义里的 `extends`。

```text
my_driver 是哪种类？
my_driver extends uvm_driver
```

这个 driver 实例属于哪一个 agent？看它创建时的父组件。

```text
drv 实例挂在哪个 component 下面？
uvm_test_top.env.i_agt.drv
```

同一个 `my_driver` 类型可以在不同 agent 中创建多个实例，它们类型相同，路径不同。

### 3.1.2 常用的派生自uvm_object的类

先看几种常在仿真过程中创建的对象。报文可能发完就释放，寄存器模型和配置对象却可能一直保留到测试结束。

| 类别 | 常见基类 | 主要作用 |
|------|----------|----------|
| transaction | `uvm_sequence_item` | 封装一次协议事务 |
| sequence | `uvm_sequence` | 组织并产生 sequence item |
| config object | `uvm_object` | 集中保存某个组件或环境的配置 |
| register item | `uvm_reg_item` | 寄存器访问事务 |
| register model 类 | `uvm_reg*` | 描述寄存器、字段、存储器和地址映射 |
| phase object | `uvm_phase` | 表示和控制 phase |

**发送一个 packet 需要哪种基类？**

要把报文交给 sequencer 和 driver，可以让它继承 `uvm_sequence_item`。

```systemverilog
class packet extends uvm_sequence_item;
    rand bit [47:0] dmac;         // 目的 MAC，rand 表示可参与随机化
    rand bit [47:0] smac;         // 源 MAC
    rand byte       payload[];    // 动态数组，长度也可由约束控制
    constraint size_c { payload.size() inside {[46:1500]}; }
    `uvm_object_utils(packet)     // 注册 object，后续可用 factory 创建

    function new(string name = "packet");
        super.new(name);          // object 没有 parent 参数
    endfunction
endclass
```

`uvm_sequence_item` 在 `uvm_transaction` 的基础上保存了序列、事务标识等信息。有了这些信息，同一个 sequencer 上的多条 sequence 才能在收到响应时找到各自的请求。

**sequence 也是 object**

```systemverilog
class packet_sequence extends uvm_sequence #(packet);
    `uvm_object_utils(packet_sequence) // sequence 本身也是 object

    function new(string name = "packet_sequence");
        super.new(name);
    endfunction

    task body();
        packet req;

        repeat (10) begin
            `uvm_do(req)          // 创建、随机化并发送一个 packet
        end
    endtask
endclass
```

`packet_sequence` 启动时与某个 sequencer 建立联系，`body()` 执行完，再经过结束回调，`start()` 就可以返回。它的构造函数只需名字，不需要像组件那样指定一个父组件。

**config object 与 config_db 的区别**

例如想给输入 agent 配置前导字节数、是否主动驱动和虚接口。可以定义一个 `agent_config` 把三项放在一起，再用 `uvm_config_db#(agent_config)` 把这个对象交给 agent。

`agent_config` 负责把参数放在一起，`config_db` 负责把这份配置传给目标实例。

```systemverilog
class agent_config extends uvm_object;
    uvm_active_passive_enum is_active; // 控制 agent 是否包含 driver/sequencer
    int pre_num;                       // 项目自定义配置参数
    virtual my_if vif;                 // 指向 top 中的真实 interface

    `uvm_object_utils(agent_config)    // 配置对象也建议通过 factory 创建

    function new(string name = "agent_config");
        super.new(name);
    endfunction
endclass
```

若输入和输出 agent 的工作模式不同，就分别创建两个配置对象。传给两边同一个对象句柄，后面改一边的 `is_active`，另一边看到的值也会变化。

### 3.1.3 常用的派生自uvm_component的类

**uvm_driver**

driver 从 sequencer 取到一笔报文，再把字段逐拍送到引脚上。例如在 `uvm_driver #(packet)` 里，下面这些成员已经由基类声明。

| 成员 | 作用 |
|------|------|
| `seq_item_port` | 从 sequencer 拉取请求并完成握手 |
| `req` | 当前请求 item |
| `rsp` | 可选响应 item |
| `rsp_port` | 发布 response |

```systemverilog
class my_driver extends uvm_driver #(packet);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(my_driver)
    task main_phase(uvm_phase phase);
        forever begin
            seq_item_port.get_next_item(req);
            drive_one_packet(req);       // 把 req 转为接口时序
            seq_item_port.item_done();
        end
    endtask
endclass
```

**uvm_monitor**

monitor 沿着相反的方向工作。它观察接口，把已经发生的传输还原成 transaction。用 `uvm_monitor` 作为基类，读到类声明就知道这个组件负责采样。

```systemverilog
class my_monitor extends uvm_monitor;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    uvm_analysis_port #(packet) ap;
    `uvm_component_utils(my_monitor)
endclass
```

**uvm_sequencer**

同一个 driver 可能既要发正常包，又要偶尔发一个错误包。两条 sequence 同时申请时，sequencer 负责仲裁，再通过与 `seq_item_port` 相连的导出端交给 driver。

```systemverilog
class my_sequencer extends uvm_sequencer #(packet);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(my_sequencer)
endclass
```

**uvm_scoreboard**

scoreboard 把参考模型的期望结果与 monitor 收到的实际结果配对。顺序返回的接口可以按队列比较，允许乱序返回的接口还需要按标识找到对应请求。

**reference model**

UVM 没有专门的 `uvm_reference_model` 类。reference model 通常直接继承 `uvm_component`。

```systemverilog
class my_model extends uvm_component;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(my_model)
endclass
```

它可以使用 SystemVerilog 算法，也可以通过 DPI 调用 C/C++ 模型。

**uvm_agent**

同一接口的 sequencer、driver 和 monitor 通常放在一个 agent 里。`uvm_agent` 用 `is_active` 表示它要主动发包，还是只观察。

| 值 | 结构 |
|----|------|
| `UVM_ACTIVE` | sequencer + driver + monitor |
| `UVM_PASSIVE` | monitor |

**uvm_env**

env 容纳平台中固定存在的组件和连接。不同 test 通常复用同一个 env，只改变配置和 sequence。

**uvm_test**

具体用例继承 `uvm_test` 或项目已有的 `base_test`，选定环境、参数和激励。例如，测试用例可以把输入端 driver 的前导字节数 `pre_num` 从 7 改为 100，输出端的观察和比较照常进行。

### 3.1.4 与uvm_object相关的宏

**object 注册宏对照**

| 类是否参数化 | 是否使用 field automation | 注册宏 |
|--------------|---------------------------|--------|
| 否 | 否 | `uvm_object_utils` |
| 是 | 否 | `uvm_object_param_utils` |
| 否 | 是 | `uvm_object_utils_begin/end` |
| 是 | 是 | `uvm_object_param_utils_begin` 到 `uvm_object_utils_end` |

只需要给工厂登记普通对象类型时，一行 `uvm_object_utils` 就够了。

```systemverilog
class packet extends uvm_sequence_item;
    function new(string name = "packet");
        super.new(name);
    endfunction
    `uvm_object_utils(packet)
endclass
```

如果数据宽度可以变，把类参数也带进注册宏。

```systemverilog
class data_item #(int WIDTH = 32) extends uvm_sequence_item;
    function new(string name = "data_item");
        super.new(name);
    endfunction
    rand bit [WIDTH-1:0] data;
    `uvm_object_param_utils(data_item #(WIDTH))
endclass
```

如果还想让工具自动打印和比较 `data`，把单行宏换成下面的写法。

```systemverilog
class packet extends uvm_sequence_item;
    function new(string name = "packet");
        super.new(name);
    endfunction
    rand bit [31:0] data;
    `uvm_object_utils_begin(packet)
        `uvm_field_int(data, UVM_ALL_ON)
    `uvm_object_utils_end
endclass
```

字段宏写在 `_begin` 和 `_end` 之间。参数化类的开始宏多了 `_param`，结束宏仍用 `uvm_object_utils_end`。

### 3.1.5 与uvm_component相关的宏

**component 注册宏对照**

| 类是否参数化 | 是否使用 field automation | 注册宏 |
|--------------|---------------------------|--------|
| 否 | 否 | `uvm_component_utils` |
| 是 | 否 | `uvm_component_param_utils` |
| 否 | 是 | `uvm_component_utils_begin/end` |
| 是 | 是 | `uvm_component_param_utils_begin` 到 `uvm_component_utils_end` |

给 driver 注册时要用组件宏。工厂创建它时，需要把实例名和父组件一起传给构造函数。

```systemverilog
class my_driver extends uvm_driver #(packet);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(my_driver)
endclass
```

现在把前导字节数 `pre_num` 也登记进去。

```systemverilog
class my_driver extends uvm_driver #(packet);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    int pre_num;
    `uvm_component_utils_begin(my_driver)
        `uvm_field_int(pre_num, UVM_ALL_ON)
    `uvm_component_utils_end
endclass
```

`uvm_component_utils` 完成类型注册。带 `_begin` 和 `_end` 的写法还可以把成员交给字段自动化机制处理。这里登记 `pre_num`，到 3.5.3 节可以直接观察它在 `build_phase` 中怎样从初值变为配置值。

### 3.1.6 uvm_component的限制

一包数据可以先留个副本，给参考模型慢慢处理。对于已经实现了字段复制的 `packet`，做法如下。

```systemverilog
packet p1, p2;
p1 = packet::type_id::create("p1");
if (!p1.randomize()) `uvm_fatal("PKT", "randomization failed")
if (!$cast(p2, p1.clone())) `uvm_fatal("PKT", "bad clone type")
```

要得到第二个 driver，就要另建一个组件，给它唯一的同级实例名和正确的父组件，还要连好端口、配置接口。复制字段无法完成这些工作，UVM 也不支持通过 `clone()` 复制组件。
`dst.copy(src)` 把字段写进已有的目标对象。`src.clone()` 会分配新对象并复制内容，返回的是基类句柄，所以示例里还用 `$cast` 检查并转换类型。直接写 `dst = src`，则两个句柄指向同一包。

**同一父结点下名字必须唯一**

下面两个句柄的变量名不同，传给工厂的实例名却相同，第二个组件创建时会报重名错误。

```systemverilog
a1 = comp_a::type_id::create("a1", this);
a2 = comp_a::type_id::create("a1", this); // 错：同一 parent 下重名
```

给第二个实例换个名字，就能从路径分辨两个组件。

```systemverilog
a1 = comp_a::type_id::create("a1", this);
a2 = comp_a::type_id::create("a2", this);
```

### 3.1.7 uvm_component与uvm_object的二元结构

一条测试要发 100 个包。搭建时，`test` 创建 `env`，`env` 再创建 agent、模型和 scoreboard。运行时，driver 一直在同一条路径上等请求，sequence 可以陆续创建 100 个 `packet`。

把测试改成 1000 个包，组件树不用跟着长十倍。相反，若增加一路物理输入，就需要为它再建一个 agent，给里面的 driver 配上另一套接口。判断一个类要用哪种基类，可以先看它是否需要在组件树中有固定位置、由 UVM 调度各个阶段。

---

## 3.2 UVM的树形结构

前面已经看到，两个同类型的 driver 能靠路径区分开来。路径是怎样产生的？从创建 agent 时传入的第二个参数看起。

### 3.2.1 uvm_component中的parent参数

每个组件都把 `parent` 传给父类的构造函数。

```systemverilog
function new(string name, uvm_component parent);
    super.new(name, parent);
endfunction
```

在 env 中创建输入 agent 时，`this` 指向当前 env。

```systemverilog
function void my_env::build_phase(uvm_phase phase);
    super.build_phase(phase);
    i_agt = my_agent::type_id::create(
        "i_agt",                 // child 的实例名
        this                     // parent 是当前 env
    );
endfunction
```

`i_agt` 成为 env 的直接子组件后，`i_agt.get_parent()` 返回 env，env 也可以按名字找到它。

如果改成 `i_agt = new("i_agt", null);`，这个变量仍属于 env，UVM 却会把新组件挂到根下面。现在原来指向 `env.i_agt.drv` 的配置就找不到它了。

### 3.2.2 UVM树的根

`uvm_top` 是组件树的根。由 `run_test()` 创建的测试实例名为 `uvm_test_top`，是它的子节点。

```text
uvm_top : uvm_root
└── uvm_test_top : my_caseN
    └── env : my_env
        ├── i_agt : my_agent
        │   ├── sqr
        │   ├── drv
        │   └── mon
        ├── mdl
        ├── scb
        └── o_agt
            └── mon
```

从最下方的 monitor 逐级调用 `get_parent()`，可以沿着这棵树回到根。

| 结点 | parent |
|------|--------|
| `uvm_top` | null |
| `uvm_test_top` | `uvm_top` |
| test 下的 env | test |
| env 下的 agent/model/scoreboard | env |

**parent 为 null 的 component**

假如另建一个 `extra_env = my_env::type_id::create("extra_env", null);`，它会和 `uvm_test_top` 并列成为根的子组件。

```text
uvm_top
├── uvm_test_top
└── extra_env
```

这样保证系统中仍只有一棵 UVM 树。

**获取 uvm_root**

```systemverilog
uvm_root root;
root = uvm_root::get();           // 获取全局唯一 uvm_root
```

也可以直接用全局变量 `uvm_top`。它和 `uvm_root::get()` 取得的是同一个根实例。

### 3.2.3 层次结构相关函数

**get_parent**

```systemverilog
uvm_component parent;
parent = get_parent();
```

当前 component 只有一个 parent，因此不需要参数。

**get_child**

```systemverilog
uvm_component child;
child = get_child("drv");
```

一个 component 可以有多个 child，因此按实例名获取。

**get_children**

```systemverilog
uvm_component children[$];
get_children(children);           // 把所有直接 child 放入队列
foreach (children[i]) begin
    `uvm_info(
        "CHILD",
        children[i].get_full_name(),
        UVM_LOW
    )
end
```

`get_children` 只返回直接孩子，不会自动递归整个子树。

**get_first_child 与 get_next_child**

```systemverilog
string child_name;
uvm_component child;
if (get_first_child(child_name)) begin
    do begin
        child = get_child(child_name);
        child.print();
    end
    while (get_next_child(child_name));
end
```

`get_first_child` 把第一个子组件的名字写入 `child_name`，`get_next_child` 再依据这个名字找下一个。遍历期间要把同一个变量原样传下去。

**get_num_children**

```systemverilog
int count;
count = get_num_children();
```

返回当前 component 的直接 child 数量。

**常用层次函数速查**

| 函数 | 作用 |
|------|------|
| `get_parent()` | 获取父 component |
| `get_child(name)` | 按实例名获取直接 child |
| `get_children(queue)` | 获取全部直接 child |
| `get_first_child(name)` | 开始 child 迭代 |
| `get_next_child(name)` | 继续 child 迭代 |
| `get_num_children()` | 获取直接 child 数量 |
| `get_name()` | 获取当前实例名 |
| `get_full_name()` | 获取完整 UVM 路径 |

---

## 3.3 field automation机制

给 `packet` 加一个字段，打印、复制和比较都要能看到它。字段自动化的做法是把需要参与这些操作的字段登记在类里，UVM 再根据每个字段的标志决定怎样处理。第 2 章里参考模型调用的 `copy`、记分板调用的 `compare` 都会用到这份登记。

### 3.3.1 field automation机制相关的宏

**标量字段**

| 字段类型 | 宏 |
|----------|----|
| 整数、bit、logic 等 | `uvm_field_int` |
| real | `uvm_field_real` |
| enum | `uvm_field_enum` |
| uvm_object 句柄 | `uvm_field_object` |
| event | `uvm_field_event` |
| string | `uvm_field_string` |

假设一个包有数据、帧类型和来源三项信息。整型和字符串只需给出字段名及标志，枚举还要给出类型名。

```systemverilog
typedef enum {GOOD_FRAME, BAD_FRAME} frame_kind_e;
class packet extends uvm_sequence_item;
    function new(string name = "packet");
        super.new(name);
    endfunction
    rand bit [31:0] data;
    rand frame_kind_e kind;
    string source;
    `uvm_object_utils_begin(packet)                       // 注册 object + 开始字段登记
        `uvm_field_int   (data,   UVM_ALL_ON)             // 登记整数字段：copy/compare/print/pack 全自动
        `uvm_field_enum  (frame_kind_e, kind, UVM_ALL_ON) // 登记枚举字段（必须显式带枚举类型名）
        `uvm_field_string(source, UVM_ALL_ON)             // 登记字符串字段
    `uvm_object_utils_end                                 // 结束字段登记
endclass
```

同样是字节序列，用定长数组、动态数组和队列保存时，要选对应的宏。

| 声明 | 在 `uvm_object_utils_begin` 和 `uvm_object_utils_end` 之间登记 |
|---|---|
| `byte header[14];` | `uvm_field_sarray_int(header, UVM_ALL_ON)` |
| `byte payload[];` | `uvm_field_array_int(payload, UVM_ALL_ON)` |
| `byte pending[$];` | `uvm_field_queue_int(pending, UVM_ALL_ON)` |
| `int counters[string];` | `uvm_field_aa_int_string(counters, UVM_ALL_ON)` |

最后一行按端口名保存计数。关联数组的宏名中先写元素类型 `int`，再写下标类型 `string`。

### 3.3.2 field automation机制的常用函数

**copy**

```systemverilog
packet src;
packet dst;
src = packet::type_id::create("src");
dst = packet::type_id::create("dst");
if (!src.randomize()) `uvm_fatal("PKT", "randomization failed")
dst.copy(src);                    // 调用者 dst 是复制目标
```

复制完成后改动 `src.data`，`dst.data` 仍是复制时的值。

**compare**

```systemverilog
bit same;
same = actual.compare(expected);
```

`compare` 返回一个布尔值。

结果为 1，表示参与比较的字段都一致。若自定义了 `do_compare`，或者某个字段设置了 `UVM_NOCOMPARE`，就要看实际采用了哪些比较规则。

**pack_bytes 与 unpack_bytes**

```systemverilog
byte unsigned bytes[];
int bit_count;
bit_count = tr.pack_bytes(bytes); // 返回打包的 bit 数
```

接收端使用同一套 packer 配置，把字节流还原成对象。

```systemverilog
packet tr2;
tr2 = packet::type_id::create("tr2");
// 若 tr2 含动态数组，必要时先确定数组大小
bit_count = tr2.unpack_bytes(bytes);
```

**pack 与 unpack**

| 函数 | 流元素类型 |
|------|------------|
| `pack`/`unpack` | bit |
| `pack_bytes`/`unpack_bytes` | byte |
| `pack_ints`/`unpack_ints` | int |

打包时按登记顺序处理字段。核对线上字节时，还要看 packer 的端序和动态数组长度的处理方式。像错误注入开关这样的测试参数，通常应该留在测试平台内部。

**print**

`tr.print();` 会按注册信息打印字段。对照期望包和实际包时，可以直接看出哪个字段不一致。

**clone**

```systemverilog
packet copy_tr;
if (!$cast(copy_tr, tr.clone()) || copy_tr == null)
    `uvm_fatal("CLONE", "packet clone failed")
```

`clone()` 先创建对象，再复制原对象的内容，返回类型是 `uvm_object`。转回 `packet` 后，就能访问 `copy_tr.dmac` 等具体字段了。

### 3.3.3 field automation机制中标志位的使用

假设 `crc_err` 决定这次是否故意发错校验。为了在失败日志中看出是哪种包，打印和复制都希望保留它，但传到引脚上的只有数据和校验字段。

```systemverilog
class packet extends uvm_sequence_item;
    function new(string name = "packet");
        super.new(name);
    endfunction
    rand bit [31:0] data;
    rand bit        crc_err;
    bit [31:0]      crc;

    function void post_randomize();
        crc = calc_crc(data);
        if (crc_err) crc[0] = ~crc[0];
    endfunction

    // 练习只演示注错和打包，实际协议换成对应的 CRC 算法
    function bit [31:0] calc_crc(bit [31:0] word_data);
        return {31'b0, ^word_data}; // 用奇偶校验演示字段打包，省略协议 CRC 算法
    endfunction

    `uvm_object_utils_begin(packet)
        `uvm_field_int(data,    UVM_ALL_ON)
        `uvm_field_int(crc,     UVM_ALL_ON)
        `uvm_field_int(crc_err, UVM_ALL_ON | UVM_NOPACK)
    `uvm_object_utils_end
endclass
```

`crc_err` 设置了 `UVM_ALL_ON | UVM_NOPACK`，所以可以打印、复制、比较，但打包时会跳过。上例数据和校验各 32 位，`pack_bytes` 只应得到 64 位。若 monitor 无法从线上恢复这个测试开关，又要让收发两端做普通字段比较，还应给它加上 `UVM_NOCOMPARE`。

**常用 field 标志**

| 功能 | 打开 | 关闭 |
|------|------|------|
| copy | `UVM_COPY` | `UVM_NOCOPY` |
| compare | `UVM_COMPARE` | `UVM_NOCOMPARE` |
| print | `UVM_PRINT` | `UVM_NOPRINT` |
| record | `UVM_RECORD` | `UVM_NORECORD` |
| pack | `UVM_PACK` | `UVM_NOPACK` |

标志用按位或 `|` 组合。对同一项操作，禁止标志优先。例如 `UVM_NOPACK` 只关闭该字段的打包和解包，不会顺带禁止打印。

## 3.4 UVM中打印信息的控制

同一个用例里，driver 每发一个字节都打日志，scoreboard 只在包不匹配时才报错。要让日志既能帮助定位，又不会淹没真正的错误，可以分别设置三项属性。

| 维度 | 回答的问题 |
|------|------------|
| severity | 这条消息有多严重（INFO/WARNING/ERROR/FATAL） |
| verbosity | 这条 info 有多详细 |
| action | 消息出现后执行什么行为（打印/计数/退出） |

另外还可以按 ID、component 路径和日志文件进行控制。

### 3.4.1 设置打印信息的冗余度阈值

**verbosity 等级**

| 级别 | 数值 |
|------|------|
| `UVM_NONE` | 0 |
| `UVM_LOW` | 100 |
| `UVM_MEDIUM` | 200 |
| `UVM_HIGH` | 300 |
| `UVM_FULL` | 400 |
| `UVM_DEBUG` | 500 |

打印一条普通的 INFO 消息时，消息的 verbosity 要小于或等于当前阈值。默认阈值 `UVM_MEDIUM` 为 200，`UVM_LOW` 和 `UVM_MEDIUM` 能通过，`UVM_HIGH` 会被过滤。通过阈值后，还要看消息动作是否包含 `UVM_DISPLAY`。

**查询当前阈值**

```systemverilog
int level;
level = env.i_agt.drv.get_report_verbosity_level();  // 查 driver 当前的阈值
```

**只想看某一个 driver 的详细日志**

在 test 里调用 `env.i_agt.drv.set_report_verbosity_level(UVM_HIGH);`，这个 driver 的详细消息就可以显示。旁边的 sequencer 和 monitor 仍用各自的设置。

**整组 agent 都要打印**

用 `env.i_agt.set_report_verbosity_level_hier(UVM_HIGH);` 可以把设置递归到已有的子组件，包括 `sqr`、`drv` 和 `mon`。

**按 ID 设置 verbosity**

```systemverilog
env.i_agt.drv.set_report_id_verbosity(
    "DRV_DATA",
    UVM_HIGH
);
```

上一段只改变这个 driver 中 `DRV_DATA` 这一类消息的阈值。若还要看同一 agent 中其他组件用这个 ID 发出的消息，可以使用对应的递归方法。

```systemverilog
env.i_agt.set_report_id_verbosity_hier(
    "DRV_DATA",
    UVM_HIGH
);
```

**命令行设置（不改代码）**

在仿真命令后面加 `+UVM_VERBOSITY=UVM_HIGH` 可以提高全局初始阈值。组件后面还可以根据 ID 和层次分别设置。调试完删去命令行参数，重新运行即可。

**为什么例子里常在 connect_phase 设置？**

在 `test.build_phase` 里刚创建完 `env` 时，`env.build_phase` 还没有执行，沿 `env.i_agt.drv` 访问下去很可能遇到空句柄。进入 `connect_phase` 后，子组件都已经创建好。若只是设置 test 自己的打印阈值，则不用等到连接阶段。

### 3.4.2 重载打印信息的严重性

假如第三方 VIP 把协议违规报告成 `UVM_WARNING`，但这个项目要求把它当成错误，怎样保留 VIP 原来的代码？可以在外面调整报告的严重程度。

```systemverilog
env.i_agt.drv.set_report_severity_override(
    UVM_WARNING,                 // 原严重性
    UVM_ERROR                    // 新严重性
);
```

这样 driver 里的所有 warning 都按 error 处理。如果只想改协议违规这一类，就把 ID 也带上。

**按 severity + ID 重载**

```systemverilog
env.i_agt.drv.set_report_severity_id_override(
    UVM_WARNING,
    "DRV_PROTOCOL",
    UVM_ERROR
);
```

相同的设置也能从命令行传入。下面只把目标 driver 的 `DRV_PROTOCOL` 警告改成错误，其他 ID 的警告保持原样。

```text
+uvm_set_severity=uvm_test_top.env.i_agt.drv,DRV_PROTOCOL,UVM_WARNING,UVM_ERROR
```

要覆盖所有 ID，可以把第二项换成 `_ALL_`。降低严重级别之前，先确认这些消息不会影响测试是否通过。

### 3.4.3 UVM_ERROR到达一定数量结束仿真

同一个错误如果每拍都报一次，后面的日志很快就看不清了。下面把整个仿真的退出阈值设为 5。

```systemverilog
function void base_test::build_phase(uvm_phase phase);
    uvm_report_server srv;
    super.build_phase(phase);
    env = my_env::type_id::create("env", this);
    srv = uvm_report_server::get_server();
    srv.set_max_quit_count(5);
endfunction
```

要确认设置是否生效，可以从同一个报告服务器读回。

```systemverilog
uvm_report_server server;
int limit;
server = uvm_report_server::get_server();
limit = server.get_max_quit_count();
```

最大退出计数为 0 时不按次数退出。这个阈值看的是带 `UVM_COUNT` 动作的报告。比如把某一类 warning 也设为计数，三条这样的 warning 加两条默认 error 就可以达到阈值 5。

**命令行设置**

`+UVM_MAX_QUIT_COUNT=6,NO` 把阈值设为 6，第二项 `NO` 表示后续调用不能再覆盖它。

### 3.4.4 设置计数的目标

上一节中的“5 次”具体包括哪些消息？报告有一个 action，带 `UVM_COUNT` 的消息才会参与超限退出。默认情况下普通 error 带这个动作，warning 只显示。比如想让 driver 的协议警告也计入退出次数，可以这样设置。

```systemverilog
env.i_agt.drv.set_report_severity_id_action(
    UVM_WARNING, "DRV_PROTOCOL", UVM_DISPLAY | UVM_COUNT
);
```

假设报告服务器收到两次 error、三次 `DRV_PROTOCOL` 警告，退出计数就到了 5。其他 ID 的警告仍按默认方式处理。根据想改变的范围，还可以选择下面几种接口。

| 要改变哪些消息 | 方法 |
|---|---|
| driver 中的所有 warning | `set_report_severity_action` |
| agent 及其已有子组件中的所有 warning | `set_report_severity_action_hier` |
| 标着某个 ID 的所有级别的消息 | `set_report_id_action` |
| 指定 ID 中某一级别的消息 | `set_report_severity_id_action` |

把 error 的动作改成只有 `UVM_DISPLAY`，会让它退出限次计数。报告里的错误总数是另一项统计，这条消息仍以 error 级别显示和统计。判断用例是否通过时，不能只看有没有触发提前退出。

### 3.4.7 控制打印信息的行为

**action 类型**

| action | 行为 |
|--------|------|
| `UVM_NO_ACTION` | 不执行任何操作 |
| `UVM_DISPLAY` | 输出到标准输出 |
| `UVM_LOG` | 输出到已配置日志文件 |
| `UVM_COUNT` | 增加 quit count |
| `UVM_EXIT` | 退出仿真 |
| `UVM_CALL_HOOK` | 调用 report hook |
| `UVM_STOP` | 停止并进入交互模式 |

动作可以用按位或组合。`UVM_DISPLAY | UVM_COUNT | UVM_LOG` 表示在终端显示、计入退出次数，同时写入已配置的日志文件。

**默认行为**

| severity | 典型默认 action |
|----------|-----------------|
| UVM_INFO | UVM_DISPLAY |
| UVM_WARNING | UVM_DISPLAY |
| UVM_ERROR | UVM_DISPLAY + UVM_COUNT |
| UVM_FATAL | UVM_DISPLAY + UVM_EXIT |

**完全关闭某类信息**

```systemverilog
env.i_agt.drv.set_report_severity_action(
    UVM_INFO,
    UVM_NO_ACTION
);
```

`UVM_NO_ACTION` 取消了动作。这时即使提高 verbosity，driver 的 INFO 也不会重新显示。

**report 控制函数命名规律**

查接口时可以从要匹配的范围入手。只关心一类消息就按 ID 设置，只关心其中的 warning 就同时指定 ID 和严重性。

---

## 3.5 config_db机制

回到前导字节数。两个 driver 的类定义完全相同，却可以在一条线上发 7 个前导字节，另一条线上发 100 个。`config_db` 用组件路径把值交给指定实例，既能传这样的整数，也能传虚接口、配置对象或默认 sequence 的类型。

### 3.5.1 UVM中的路径

**获取完整路径**

```systemverilog
function void my_driver::build_phase(uvm_phase phase);
    super.build_phase(phase);
    `uvm_info("PATH", get_full_name(), UVM_LOW)
endfunction
```

假设日志打印出 `uvm_test_top.env.i_agt.drv`。路径最后的 `drv` 从哪里来？

**路径由实例名决定**

`drv = my_driver::type_id::create("driver", this);` 变量名仍是 `drv`，但路径最后一段是 `driver`。

```text
变量访问：i_agt.drv
UVM 路径：uvm_test_top.env.i_agt.driver
```

如果把创建语句改成 `drv = my_driver::type_id::create("drv", this);`，代码里的变量名和日志里的实例名就对上了。

**uvm_top 的名字通常不显示**

打印组件的完整实例路径时，通常从 `uvm_test_top` 开始。

```text
实际结构：uvm_top → uvm_test_top → env → i_agt → drv
显示路径：uvm_test_top.env.i_agt.drv     ← uvm_top 被省略了
```

给这个实例配置接口，路径中要使用 `create` 指定的实例名。

```systemverilog
uvm_config_db#(virtual my_if)::set(
    null, "uvm_test_top.env.i_agt.drv", "vif", input_if
);
```

根组件本身的完整名字为空字符串，所以 `uvm_top` 不出现在这些路径里。

### 3.5.2 set与get函数的参数

**set**

```systemverilog
uvm_config_db#(int)::set(
    this,                         // 起始上下文
    "env.i_agt.drv",              // 相对 this 的目标路径
    "pre_num",                    // 字段键名
    100                           // 配置值
);
```

| 参数 | 本例取值 | 作用 |
|---|---|---|
| cntxt | `this` | 从当前 test 出发 |
| inst_name | `"env.i_agt.drv"` | 指定接收配置的 driver |
| field_name | `"pre_num"` | 这次要设置的字段名 |
| value | `100` | 写入的前导字节数 |

把前两个参数拼起来，就得到 `uvm_test_top.env.i_agt.drv`。

**get**

```systemverilog
int pre_num;
if (!uvm_config_db#(int)::get(
        this,                     // 当前 driver
        "",                       // 当前实例自身
        "pre_num",                // 必须与 set 的 key 一致
        pre_num                   // 写入此变量
    )) begin
    `uvm_fatal("NO_CFG", "pre_num was not configured")
end
```

`get` 的第二个参数写 `""`，表示在当前组件自身的路径上匹配。找到配置就返回 1，并通过第四个参数写回结果。接收值的局部变量可以改名，查找用的字符串 `"pre_num"` 要与设置时一致。

| 检查项 | 典型失配 |
|---|---|
| 参数化类型 | 一端是 `#(int)`，另一端用不同的类型特化 |
| 实例路径 | 只给 `env.i_agt` 设置，实际却在 `env.i_agt.drv` 读取。精确路径不会自动覆盖后代 |
| 字段名 | 设置时用 `pre_num`，读取时拼成 `pre_number` |
| 调用时间 | driver 第一次读取时，test 尚未执行相应的设置 |

这里把缺少配置当成致命错误。如果允许用默认值，可以像 3.5.3 节那样在查找失败后赋值。

**null 等价于 uvm_root::get()**

在 `top_tb` 中没有作为上下文的组件句柄，这时可以从根组件写完整路径。

```systemverilog
uvm_config_db#(virtual my_if)::set(
    null,                            // context：top_tb 没有 this，用 null
    "uvm_test_top.env.i_agt.drv",    // 完整路径（从 uvm_test_top 开始）
    "vif",                           // 字段名
    input_if                         // 配置值：真实 interface 实例
);
```

第一个参数传 `null` 时，类库从 `uvm_root::get()` 开始。上例中的路径已经从 `uvm_test_top` 写起，所以不必再加一层根节点的名字。

**灵活拆分 context 和相对路径**

下面两条语句都写在 test 中，假设 `env` 已经创建。它们的出发点不同，最终指向同一个 driver。

```systemverilog
// 从 test 出发
uvm_config_db#(int)::set(
    this,
    "env.i_agt.drv",
    "pre_num",
    100
);
// 从 env 出发
uvm_config_db#(int)::set(
    env,
    "i_agt.drv",
    "pre_num",
    100
);
```

把上下文从 test 换成 env，路径就少写一段 `env.`。在构建期，上下文还影响设置的优先级，这一点在 3.5.4 节会看到。

### 3.5.3 省略get语句

教材在 UVM 1.1d 下还演示了一种自动应用配置的方式。把前导字节数的初值设为 3，在调用父类 `build_phase` 前后各打印一次，观察值在哪里变化。

```systemverilog
class my_driver extends uvm_driver #(packet);
    int pre_num;
    `uvm_component_utils_begin(my_driver)          // 条件[1]：begin/end 版注册宏
        `uvm_field_int(pre_num, UVM_ALL_ON)        // 条件[2]：字段登记
    `uvm_component_utils_end
    function new(string name = "my_driver",
                 uvm_component parent = null);
        super.new(name, parent);
        pre_num = 3;
    endfunction
    function void build_phase(uvm_phase phase);
        `uvm_info(
            "CFG",
            $sformatf("before super: pre_num=%0d", pre_num),   // super 前打印：3
            UVM_LOW
        )
        super.build_phase(phase);                  // 条件[3]：super 自动 get 同名配置，覆盖 pre_num
        `uvm_info(
            "CFG",
            $sformatf("after super: pre_num=%0d", pre_num),    // super 后打印：100
            UVM_LOW
        )
    endfunction
endclass
```

即使由父类自动应用配置，test 仍然要设置目标字段。

```systemverilog
uvm_config_db#(int)::set(
    this,
    "env.i_agt.drv",
    "pre_num",                    // 必须与成员变量名一致
    100
);
```

自动配置要走到父类的配置处理，字段也要登记，配置名、目标路径和类型都要匹配。不同版本对自动应用配置的支持有差异。实际写代码时，如果想区分“没有人设置”和“有人故意设成 0”，可以显式读取。下面的写法与前面的自动配置择一使用，`set` 和 `get` 都用 `#(int)`。

```systemverilog
if (!uvm_config_db#(int)::get(this, "", "pre_num", pre_num))
    pre_num = 3;
```

`get` 的返回值表示是否找到匹配项。配置为 0 时，返回值仍然是 1，`pre_num` 保留 0。只有查找失败时才会回到 3。

### 3.5.4 跨层次的多重设置

同一个目标字段可能被多个层次 set。在 build 阶段，UVM 主要按“设置者的层次”决定优先级。

**高层设置优先**

假设 test 先把值设为 999。

```systemverilog
uvm_config_db#(int)::set(
    this,
    "env.i_agt.drv",
    "pre_num",
    999
);
```

接着执行 env 的 `build_phase`，它用自己的路径把值设为 100。

```systemverilog
uvm_config_db#(int)::set(
    this,
    "i_agt.drv",
    "pre_num",
    100
);
```

driver 通常得到 999，因为 test 的设置层次高于 env。

```text
uvm_test_top     高层，优先级高
└── env          低一层
    └── i_agt
        └── drv
```

这一规则让 test 可以改动可复用环境提供的默认值。若 test 和 env 都以根作上下文，并且都填写相同的完整路径，两个设置的层级优先级就相同。此时 env 后写入的 100 会生效。

因此在组件内部，从 `this` 出发写相对路径，既能保留层级关系，也能在环境换了上级后继续使用。

### 3.5.5 同一层次的多重设置

当两次 set 来自同一层次时，通常**后写入者生效**。

```systemverilog
uvm_config_db#(int)::set(
    this, "env.i_agt.drv", "pre_num", 100
);
uvm_config_db#(int)::set(
    this, "env.i_agt.drv", "pre_num", 109
);
```

最终通常得到 109。

**base_test 默认值 + 子 test 覆盖**

```systemverilog
class base_test extends uvm_test;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        // 绝大多数测试使用的默认值
        uvm_config_db#(int)::set(
            this,
            "env.i_agt.drv",
            "pre_num",
            7
        );
    endfunction
endclass
```

特殊用例先执行父类的设置，再用同一个 `this` 写入 100。

```systemverilog
class long_preamble_test extends base_test;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    function void build_phase(uvm_phase phase);
        super.build_phase(phase); // 先执行默认 set
        // 同层次、后执行，覆盖默认值
        uvm_config_db#(int)::set(
            this,
            "env.i_agt.drv",
            "pre_num",
            100
        );
    endfunction
endclass
```

两次 `set` 虽然写在父类和子类里，执行时 `this` 都指向同一个 test 实例，所以第二次的 100 生效。要分清类的继承层次和组件树的层次。

以上优先级规则讲的是 build 阶段。build 之后新写入的设置使用默认优先级，后写的设置可以覆盖之前的设置。已经读到局部变量里的整数不会自动跟着改变，还要再次调用 `get`。

### 3.5.7 config_db机制对通配符的支持

如果输入 monitor 和 driver 要共享同一套接口，先把两个目标的完整路径写出来。

```systemverilog
uvm_config_db#(virtual my_if)::set(
    null,
    "uvm_test_top.env.i_agt.drv",
    "vif",
    input_if
);
uvm_config_db#(virtual my_if)::set(
    null,
    "uvm_test_top.env.i_agt.mon",
    "vif",
    input_if
);
```

两个实例都在输入 agent 下面，可以把最后一级换成 `*`。

```systemverilog
uvm_config_db#(virtual my_if)::set(
    null,
    "uvm_test_top.env.i_agt.*",
    "vif",
    input_if
);
```

这个通配符同时覆盖 `i_agt.drv` 和 `i_agt.mon`。保留 `i_agt` 后面的点很重要。若写 `i_agt*`，以后多加的 `i_agt2.drv` 也会匹配，两个输入口就可能接到同一个接口。

### 3.5.8 check_config_usage

下面把路径里的 `i_agt` 误写成了 `i_atg`。两者都是合法的字符串，编译器不会替我们检查组件是否存在。

```systemverilog
uvm_config_db#(int)::set(
    this,
    "env.i_atg.drv",              // 错把 i_agt 写成 i_atg
    "pre_num",
    7
);
```

这条设置找不到对应的 driver。如果读取失败时回退到默认值，仿真还能继续，帧的前导字节数却与预期不同。

**检查写入但未读取的配置**

```systemverilog
function void my_test::connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    check_config_usage();           // 检查：有没有写了没人读的配置？
endfunction
```

这里选择 `connect_phase`，因为多数配置会在构建期间读完。打算在运行阶段才读取的配置，这时也可能被列为未使用，需要结合实际读取时间判断。

### 3.5.10 config_db的调试

**print_config**

```systemverilog
function void my_test::connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    print_config(1);              // 1：递归打印子树可见配置
endfunction
```

`print_config` 的第一个参数决定打印范围。

| 值 | 含义 |
|----|------|
| 0 | 只打印当前 component 可见配置 |
| 1 | 递归打印整个子树 |

输出可能很长，适合定位某个字段是否对目标 component 可见。

**UVM_CONFIG_DB_TRACE**

在仿真命令中加 `+UVM_CONFIG_DB_TRACE`，筛出与 `pre_num` 有关的记录。先找到 driver 的 `get`，再向前找相应的 `set`。

- 没有 `set`，检查测试是否启动，配置语句是否晚于读取。
- 有 `set` 却查不到，把 `get_full_name()` 和目标路径逐段对齐，检查字段名与参数化类型。
- 查到了却读出 7 而非 100，比较两次设置的上下文、执行阶段和先后顺序。
