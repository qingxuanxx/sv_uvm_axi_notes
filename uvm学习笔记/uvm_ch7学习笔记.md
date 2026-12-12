# UVM实战 第7章 UVM中的寄存器模型

## 7.1 寄存器模型简介

### 7.1.1 带寄存器配置总线的DUT

教材给 `invert` 分配的地址是 `16'h0009`，总线一次传 16 位，实际起作用的只有最低位。

```text
invert = 0：输出原数据
invert = 1：输出取反数据
```

先沿用第 6 章的写法，在 sequence 中组装一笔总线写请求。

```systemverilog
// 总线 sequence 的 body 中
bus_transaction tr;
tr = bus_transaction::type_id::create("tr");
start_item(tr);
tr.addr    = 16'h0009;
tr.bus_op  = BUS_WRITE;
tr.wr_data = 16'h0001;
finish_item(tr);
```

假如地址从 9 改成 11，所有直接写地址的 sequence 都要核对一遍。把这个地址放进寄存器模型的 map，调用点就只剩下寄存器名、写入值和访问路径。

```systemverilog
// map 中已经登记了 invert 的地址。
rm.invert.write(status, 16'h1, UVM_FRONTDOOR);
```

---

### 7.1.2 需要寄存器模型才能做的事情

单独写一个 `invert`，看起来只省了几行代码。等到测试要检查一整组寄存器的复位值，再把同一组测试换到另一条总线上跑，模型中保存的信息就能反复用上。

| 能力 | 说明 |
|------|------|
| 名字访问 | 使用 `rm.ctrl.enable`，不必硬编码地址和位位置 |
| 总线无关 | 同一个寄存器 sequence 可复用到不同 bus adapter |
| 字段访问 | 按 field 读写、随机化与检查 |
| 地址映射 | 支持偏移、子 block、多 map、多地址 |
| 前门访问 | 通过真实总线验证接口和译码逻辑 |
| 后门访问 | 直接访问 DUT 内部对象，速度快 |
| 状态镜像 | 保存 desired/mirrored value |
| 批量操作 | block 级 reset、mirror、update |
| 自动测试 | 复位值、位翻转、前后门一致性检查 |

参考模型也需要知道 `invert` 的状态。每处理一个字节都到总线上读一次会额外产生流量。若能在配置写成功后更新模型里的记录，参考模型就可以直接使用这个值。到了 7.7 节还会遇到另一种情况，软件也能改这个寄存器，验证平台需要从总线监测结果中跟踪变化。

---

### 7.1.3 寄存器模型中的基本概念

先看一个状态寄存器。软件读一次就能拿到下面这些位，验证时却常常只关心其中一个，比如“队列满的时候 overflow 会不会置位”。

```text
bit 0  empty
bit 1  full
bit 2  overflow
bit 3  underflow
bit 15:4 reserved
```

`uvm_reg_field` 描述一个字段。把 `full` 建成宽 1 位、起点为 bit 1 的字段，就可以按名字访问它。`empty`、`overflow` 和 `underflow` 也各是一项，剩下的保留位按设计规格处理。

四个字段合起来属于同一个 16 位的 `uvm_reg`。访问这个寄存器时，模型要知道各字段的位置和访问属性。比如有些标志位写 1 才会清零，下一节就会用到这种区别。

再把状态寄存器、`invert` 和其他相关寄存器放进 `uvm_reg_block`。一个 block 可以包含子 block 和存储器。要让软件通过总线找到它们，还需要一张地址表 `uvm_reg_map`，记录基地址、偏移、总线宽度和大小端。一套寄存器从两个总线接口访问时，可以有两张不同的 map。

后面还会用到下面几个对象。

| 对象 | 作用 |
|------|------|
| `uvm_reg_adapter` | `uvm_reg_bus_op` 与用户 bus item 互转 |
| `uvm_reg_predictor` | 根据 monitor 观测结果更新镜像值 |
| `uvm_mem` | 对 memory 建模，不维护每个存储单元的镜像 |
| `uvm_reg_file` | 对一组寄存器提供逻辑命名层次 |

---

## 7.2 简单的寄存器模型

### 7.2.1 只有一个寄存器的寄存器模型

先看 `invert` 这个寄存器怎么建。总线上一次读写 16 位，控制取反的开关却只占 1 位，所以这两个宽度要填在不同的地方。

```systemverilog
class reg_invert extends uvm_reg;
    `uvm_object_utils(reg_invert)
    rand uvm_reg_field reg_data;
    function new(string name = "reg_invert");
        // 第二个参数是寄存器总宽度，不是有效字段宽度。
        // 第三个参数指定是否建立寄存器覆盖率模型。
        super.new(name, 16, UVM_NO_COVERAGE);
    endfunction
    virtual function void build();
        reg_data = uvm_reg_field::type_id::create("reg_data");
        reg_data.configure(
            this,       // parent：字段属于当前寄存器
            1,          // size：字段宽度为 1 bit
            0,          // lsb_pos：最低位位于 bit 0
            "RW",       // access：可读写
            1,          // volatile：值可能由硬件自行变化
            0,          // reset：复位值为 0
            1,          // has_reset：存在已知复位值
            1,          // is_rand：允许字段参与随机化
            0           // individually_accessible：不能单独总线访问
        );
    endfunction
endclass
```

`reg_invert` 表示总线上一个 16 位寄存器，里面的 `reg_data` 字段只占 bit 0。教材例程将 volatile 设为 1，表示允许值在模型控制之外变化。实际建模时，应按硬件能否自行更新该字段决定这个标志。

寄存器对象没有组件的自动 phase 调度。创建对象后，还需要在上层 block 中显式调用这里定义的 `build()` 来创建字段。

**字段配置的九个参数**

| 参数 | 含义 | 常见错误 |
|------|------|----------|
| parent | 所属寄存器 | 写成 block 句柄 |
| size | field 位宽 | 写成整个寄存器宽度 |
| lsb_pos | 最低位位置 | 按 1 开始计数 |
| access | 存取属性 | 与 RTL 行为不一致 |
| volatile | 是否可能被硬件改变 | 误认为“是否掉电丢失” |
| reset | 复位值 | 超过 field 位宽 |
| has_reset | 复位值是否有效 | 未知复位值仍写 1 |
| is_rand | 是否可随机化 | 忽略 access 对它的限制 |
| individually_accessible | 是否可单独访问 | 与总线 byte enable 不匹配 |

**常见存取属性**

| 属性 | 写行为 | 读行为 |
|------|--------|--------|
| `RO` | 写无影响 | 正常读 |
| `RW` | 正常写 | 正常读 |
| `RC` | 写无影响 | 读后清零 |
| `RS` | 写无影响 | 读后置位 |
| `WC` | 写操作清零 | 正常读 |
| `WS` | 写操作置位 | 正常读 |
| `W1C` | 写 1 清零，写 0 无影响 | 正常读 |
| `W1S` | 写 1 置位，写 0 无影响 | 正常读 |
| `W1T` | 写 1 翻转，写 0 无影响 | 正常读 |
| `WO` | 正常写 | 没有可用的读回值 |

拿一个初值为 `4'b1011` 的错误标志举例。若访问属性是 W1C，写入 `4'b0010`，只有第 1 位被清掉，结果是 `4'b1001`。同样的写操作若建模成 RW，模型会记成 `4'b0010`，下一次比较就会误报。

**把 invert 加入地址表**

```systemverilog
class reg_model extends uvm_reg_block;
    `uvm_object_utils(reg_model)
    rand reg_invert invert;
    function new(string name = "reg_model");
        super.new(name, UVM_NO_COVERAGE);
    endfunction
    virtual function void build();
        // 参数：名称、基地址、每个总线拍的字节数、大小端、byte addressing。
        default_map = create_map(
            "default_map",
            0,
            2,
            UVM_BIG_ENDIAN,
            0
        );
        invert = reg_invert::type_id::create(
            "invert",
            ,
            get_full_name()
        );
        // 参数：parent block、reg_file、HDL path。
        invert.configure(this, null, "");
        // uvm_reg 的 build 必须手工调用。
        invert.build();
        // 把寄存器加入 map：偏移地址 0x9，map 权限 RW。
        default_map.add_reg(invert, 'h9, "RW");
    endfunction
endclass
```

**map 的地址含义**

```systemverilog
// base_addr 是 map 基地址，n_bytes 是每个总线 beat 的字节数。
// 最后两个参数决定大小端和地址按 byte/word 递增。
create_map("default_map", base_addr, n_bytes, endian, byte_addressing);
```

| 参数 | 含义 |
|------|------|
| `base_addr` | map 的基地址 |
| `n_bytes` | 每个总线 beat 的字节数 |
| `endian` | 大端或小端 |
| `byte_addressing` | 地址步进按 byte 还是按 bus word |

这个 map 的 `n_bytes=2`，最后一个参数为 0，地址按总线字递增。地址 9 和地址 10 相差一个 16 位字。如果设计按字节编址，同样两个相邻的 16 位寄存器通常相差两个字节地址。看波形时，要先确定总线信号使用的是哪种单位。

---

### 7.2.2 将寄存器模型集成到验证平台中

把寄存器模型和适配器放在 test 里创建。下面先看 test 怎样使用 `my_adapter`，下一段再展开它的定义。代码合在一个包里编译时，`my_adapter` 和 `my_env` 的定义要排在 `base_test` 前面。

```systemverilog
class base_test extends uvm_test;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(base_test)
    reg_model  rm;
    my_adapter adapter;
    my_env env;
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        env = my_env::type_id::create("env", this);
        rm = reg_model::type_id::create("rm");
        // root block 的父 block 为 null。
        // 第二个参数设置根 HDL path；暂不后门访问时可为空。
        rm.configure(null, "");
        rm.build();
        // 完成结构后锁定，建立地址查找等内部信息。
        rm.lock_model();
        // 将寄存器模型状态恢复到声明的 reset value。
        rm.reset();
        adapter = my_adapter::type_id::create("adapter");
    endfunction
    extern virtual function void connect_phase(uvm_phase phase);
endclass
```

先建立模型层次和地址表，再在根 block 调用 `lock_model()`。`rm.reset()` 让模型恢复记录的复位值，DUT 的复位信号仍要由平台另外驱动。

**adapter 的职责**

模型只知道“将 1 写到地址 9”，driver 要接收的却是有 `bus_op`、`wr_data` 等字段的 `bus_transaction`。适配器负责在两种表示之间转换。

```text
uvm_reg_bus_op  --reg2bus--> bus_transaction
uvm_reg_bus_op  <--bus2reg-- bus_transaction
```

以一次读操作为例，发出时需要地址和方向，读完后要把返回的数据和错误标志再交给寄存器模型。

```systemverilog
class my_adapter extends uvm_reg_adapter;
    `uvm_object_utils(my_adapter)
    function new(string name = "my_adapter");
        super.new(name);
        // 若 driver 返回独立 response，应设置为 1。
        provides_responses = 0;
        // 若总线 transaction 使用 byte enable，可设为 1。
        supports_byte_enable = 0;
    endfunction
    virtual function uvm_sequence_item reg2bus(
        const ref uvm_reg_bus_op rw
    );
        bus_transaction tr;
        tr = bus_transaction::type_id::create("tr");
        tr.addr = rw.addr;
        if (rw.kind == UVM_READ) begin
            tr.bus_op = BUS_READ;
        end
        else begin
            tr.bus_op  = BUS_WRITE;
            tr.wr_data = rw.data;
        end
        return tr;
    endfunction
    virtual function void bus2reg(
        uvm_sequence_item bus_item,
        ref uvm_reg_bus_op rw
    );
        bus_transaction tr;
        if (!$cast(tr, bus_item)) begin
            `uvm_fatal("ADAPTER", "bus_item type mismatch")
            return;
        end
        rw.addr = tr.addr;
        rw.kind = (tr.bus_op == BUS_READ) ? UVM_READ : UVM_WRITE;
        rw.data = (rw.kind == UVM_READ) ? tr.rd_data : tr.wr_data;
        // 必须把协议执行状态转换成 UVM 状态。
        rw.status = tr.error ? UVM_NOT_OK : UVM_IS_OK;
    endfunction
endclass
```

如果总线波形里读到的是 1，测试里拿到的却一直是 0，可以先看 `bus2reg` 取的是 `rd_data` 还是 `wr_data`。再看 `rw.status`，失败的访问要能从这个字段看出来。若总线支持按字节写，还要让 `reg2bus` 传递字节使能。

**绑定 sequencer**

```systemverilog
function void base_test::connect_phase(uvm_phase phase);
    super.connect_phase(phase);

    // 告诉 default_map：前门访问在哪个总线 sequencer 上启动，
    // 以及使用哪个 adapter 在 uvm_reg_bus_op 与 bus item 之间转换。
    rm.default_map.set_sequencer(
        env.bus_agt.sqr,
        adapter
    );
    rm.default_map.set_auto_predict(1); // 本例所有读写都通过 RAL 发起
endfunction
```

这次写操作会由 `env.bus_agt.sqr` 发出。这里还开启了自动预测，访问成功后模型会根据操作结果更新自己的记录。

---

### 7.2.3 在验证平台中使用寄存器模型

**读取寄存器**

```systemverilog
uvm_status_e   status;
uvm_reg_data_t value;
rm.invert.read(
    status,
    value,
    UVM_FRONTDOOR
);
if (status != UVM_IS_OK)
    `uvm_error("REG", "invert read failed")
```

**写入寄存器**

```systemverilog
rm.invert.write(
    status,
    16'h0001,
    UVM_FRONTDOOR
);
if (status != UVM_IS_OK)
    `uvm_error("REG", "invert write failed")
```

读写时还可以指定地址表和父序列。

| 参数 | 含义 |
|------|------|
| `status` | 输出操作状态 |
| `value` | 读出值或待写值 |
| `path` | `UVM_FRONTDOOR`、`UVM_BACKDOOR` 或默认路径 |
| `map` | 指定使用哪个地址 map |
| `parent` | 父 sequence，用于 sequence 路由和层次 |

例如在 virtual sequence 中，假设 `p_sequencer.p_rm` 已指向刚才创建的模型，写操作就可以把当前序列作为 `parent` 传入。

```systemverilog
class cfg_vseq extends uvm_sequence;
    function new(string name = "cfg_vseq");
        super.new(name);
    endfunction
    `uvm_object_utils(cfg_vseq)
    `uvm_declare_p_sequencer(my_virtual_sequencer)
    virtual task body();
        uvm_status_e status;
        p_sequencer.p_rm.invert.write(
            status,
            16'h1,
            UVM_FRONTDOOR,
            p_sequencer.p_rm.default_map,
            this                              // 当前 sequence 作为 parent
        );
        if (status != UVM_IS_OK)
            `uvm_fatal("REG", "invert write failed")
    endtask
endclass
```

这里 `provides_responses=0`，driver 要在 `item_done()` 之前把读数据和状态填回原请求。比如写入 1 后，先读回寄存器，再送一个 `8'h3C`。读回值为 1 只能说明配置通路正常，收到 `8'hC3` 才说明数据通路真的使用了这个配置。

---

## 7.3 后门访问与前门访问

### 7.3.1 UVM中前门访问的实现

前门访问通过 DUT 对外暴露的真实寄存器总线完成。

```text
reg.read/write
      |
uvm_reg_item / uvm_reg_bus_op
      |
adapter.reg2bus
      |
bus sequencer
      |
bus driver
      |
DUT bus pins
```

沿着这条路径读 `invert`，map 先找到地址 9，适配器把读操作交给总线 agent。等 driver 在总线上取到数据，`bus2reg` 再把读回值和状态交给调用 `read` 的测试。这里有个容易漏掉的约定，driver 把数据填到哪个对象里？

| driver 怎样交回读数据 | 适配器中的设置 |
|---|---|
| 把结果填回原请求，再调用 `item_done()` | `provides_responses = 0` |
| 创建独立响应，用 `item_done(rsp)` 或 `put_response(rsp)` 返回 | `provides_responses = 1` |

下面改用第二种约定。`bus2reg` 需要通过响应知道读的是哪个地址，所以除了用 `set_id_info` 保留 ID，还要复制地址和操作类型。

```systemverilog
seq_item_port.get_next_item(req);
drive_bus(req);
rsp = bus_transaction::type_id::create("rsp");
rsp.addr   = req.addr;
rsp.bus_op = req.bus_op;
rsp.wr_data = req.wr_data;
rsp.set_id_info(req);
rsp.rd_data = sampled_data;
rsp.error   = sampled_error;
seq_item_port.item_done(rsp);
```

如果适配器配置为等待独立响应，driver 却只改了原请求并调用 `item_done()`，前门读就可能一直等下去。反过来，适配器只读原请求，也拿不到独立响应里的数据。

---

### 7.3.2 后门访问操作的定义

后门访问绕过寄存器总线，直接读写 DUT 内部变量。

```text
reg.peek/poke 或 read/write(UVM_BACKDOOR)
                     |
                  HDL path
                     |
                 DUT signal
```

比如软件通过总线写了 `invert=1`。这时从后门观察 `top_tb.dut.invert`，就能直接检查地址 9 的写操作有没有落到预期的存储位。反过来，为了快速准备一个不容易出现的计数器值，也可以先从后门写进去，再通过总线读回来。

后门写不经过地址译码，也不产生总线握手。要检查译码、权限或时序，仍然要安排相应的前门操作。

---

### 7.3.3 使用interface进行后门访问操作

教材把 DUT 扩展为带 32 位计数器的版本。调试时如果想直接看计数器当前值，可以把读取动作放在一个专门的 interface 中。假设 RTL 把它拆成了高低两个 16 位信号。

```systemverilog
interface counter_probe;
    function automatic logic [31:0] read_count();
        return {top_tb.dut.counter_high, top_tb.dut.counter_low};
    endfunction
endinterface
```

在顶层例化这个 interface，再把它的虚接口交给需要读数的组件。这样层次路径只出现在探针里。要让 `rm.counter.peek` 也能使用这条路径，还需要把它接入 RAL 的后门实现，或采用下节的字符串路径。

### 7.3.4 UVM中后门访问操作的实现：DPI+VPI

UVM 自带的 HDL 后门通过 DPI 调用外部代码，再通过 VPI 按层次名访问设计对象。比如顶层实例的名字是 `u_dut`，却把路径写成了模块类型名 `dut`，前门读写依然正常，后门查找却会失败。

```systemverilog
if (!uvm_hdl_check_path("top_tb.dut.invert"))
    `uvm_error("HDL", "cannot find invert in top_tb.dut")
```

路径写对仍找不到时，检查仿真器优化后是否保留了这个对象，以及仿真时是否开放了相应的读写权限。

### 7.3.5 UVM中后门访问操作接口

**为寄存器设置 HDL path**

回到 7.2 节，把根 block 创建时的空路径换成真实的实例路径。

```systemverilog
rm.configure(null, "top_tb.dut");
```

假设 DUT 中的 `invert` 是 1 位信号。在 `reg_model::build` 里给寄存器补上相对于根路径的片段。

```systemverilog
invert.add_hdl_path_slice(
    "invert",     // 相对于 block 根路径的 RTL 对象名
    0,            // 放入寄存器模型值的起始位
    1              // slice 宽度
);
```

这样最终路径就是 `top_tb.dut.invert`。前面那个分开存放高低半字的计数器，则要登记两条路径。

```systemverilog
counter.add_hdl_path_slice("counter_low",  0, 16);
counter.add_hdl_path_slice("counter_high", 16, 16);
```

两个偏移量 0 和 16 决定了读回来时的拼接位置。

```text
counter[15:0]  <- counter_low
counter[31:16] <- counter_high
```

**`read/write` 的后门模式**

```systemverilog
rm.counter.read(status, value, UVM_BACKDOOR);
rm.counter.write(status, 32'h1234, UVM_BACKDOOR);
```

这类操作仍按寄存器访问策略处理模型状态和字段语义。

**`peek/poke`**

```systemverilog
rm.counter.peek(status, value);
rm.counter.poke(status, 32'h1fffd);
```

| API | 访问方式 | 是否强调寄存器语义 |
|-----|----------|--------------------|
| `read(..., UVM_BACKDOOR)` | 后门 | 是，按 read 语义处理 |
| `write(..., UVM_BACKDOOR)` | 后门 | 是，按 write 语义处理 |
| `peek()` | 后门 | 直接观察当前值 |
| `poke()` | 后门 | 直接 deposit 指定值 |

例如读清零的状态位，`peek` 适合观察它当前是否置位，后门 `read` 会尝试按读清零策略更新状态。`poke` 可以直接改变可写入的 HDL 存储对象，即使它在软件视角下是 RO。下一拍如果 RTL 又给它赋值，刚写入的值仍可能变化。

---

## 7.4 复杂的寄存器模型

### 7.4.1 层次化的寄存器模型

一颗芯片里可能已经有全局控制、缓存和 MAC 三套寄存器模型。假设它们各自占用下面的一段地址。

```text
global block : 0x0000 - 0x0fff
buffer block : 0x1000 - 0x1fff
mac block    : 0x2000 - 0x2fff
```

子模型继续使用原来的局部地址。顶层创建它们，再用 `add_submap` 指明各自的起始地址。

```systemverilog
class chip_reg_model extends uvm_reg_block;
    `uvm_object_utils(chip_reg_model)
    rand global_block global_blk;
    rand buffer_block buffer_blk;
    rand mac_block    mac_blk;
    function new(string name = "chip_reg_model");
        super.new(name, UVM_NO_COVERAGE);
    endfunction
    virtual function void build();
        default_map = create_map(
            "default_map", 0, 2, UVM_BIG_ENDIAN, 0
        );
        global_blk = global_block::type_id::create("global_blk");
        global_blk.configure(this, "global");
        global_blk.build();
        default_map.add_submap(global_blk.default_map, 'h0000);
        buffer_blk = buffer_block::type_id::create("buffer_blk");
        buffer_blk.configure(this, "buffer");
        buffer_blk.build();
        default_map.add_submap(buffer_blk.default_map, 'h1000);
        mac_blk = mac_block::type_id::create("mac_blk");
        mac_blk.configure(this, "mac");
        mac_blk.build();
        default_map.add_submap(mac_blk.default_map, 'h2000);
    endfunction
endclass
```

例如缓存模块里一个偏移为 `0x3` 的寄存器，接到顶层后，在这里相同的地址单位下，它的地址就是 `0x1000 + 0x3 = 0x1003`。换到下一个项目，若缓存模块被移到 `0x3000`，只要改挂接处的基地址即可。全部子 map 加入后，再对根 block 调用 `lock_model()`，它会递归锁定子 block。

---

### 7.4.3 多个域的寄存器

书里举了一个逻辑寄存器分布在三个 RTL 变量中的例子。最低 2 位是 fieldA，往上 3 位是 fieldB，再往上 4 位是 fieldC。先画位置，再填 `configure` 的宽度和最低位编号。

```text
 bit 15         9 8        5 4      2 1    0
    +------------+----------+--------+------+
    |  reserved  |  fieldC  | fieldB |fieldA|
    +------------+----------+--------+------+
```

```systemverilog
// three_field_reg::build，三个字段都是 uvm_reg_field 句柄
fieldA = uvm_reg_field::type_id::create("fieldA");
fieldB = uvm_reg_field::type_id::create("fieldB");
fieldC = uvm_reg_field::type_id::create("fieldC");
fieldA.configure(this, 2, 0, "RW", 0, 0, 1, 1, 0);
fieldB.configure(this, 3, 2, "RW", 0, 0, 1, 1, 0);
fieldC.configure(this, 4, 5, "RW", 0, 0, 1, 1, 0);
add_hdl_path_slice("fieldA", 0, 2);
add_hdl_path_slice("fieldB", 2, 3);
add_hdl_path_slice("fieldC", 5, 4);
```

若 A=1、B=3、C=5，把它们放回相应位置，得到 `1 + (3 << 2) + (5 << 5) = 16'h00AD`。用这个图样检查前门读回值和三条 HDL 路径，比全部写 0 更容易看出字段错位。

---

### 7.4.4 多个地址的寄存器

32 位的 counter 放在 16 位总线上，一次前门读取要拆成两次物理访问。可以分别建两个 16 位寄存器，再由使用者移位拼接。也可以在模型中直接建立一个 32 位寄存器，把拆分交给 map。

例如，采用 16 位字编址的大端 map，起始偏移为 `'h10`，值为 `32'h1234_5678`。低地址 `'h10` 对应高半字 `1234`，下一个字地址 `'h11` 对应低半字 `5678`。如果切换成字节编址，两次地址就要相差 2。

还有一个独立的问题。读完高半字之后，硬件计数器可能发生进位。两次拼起来的读数能否当成同一时刻的值，取决于硬件有没有锁存快照，或规格有没有约定一致的读取步骤。

---

### 7.4.5 加入存储器

另看一块独立的缓冲存储器。它有 1024 个单元，每个单元宽 32 位。这里用字节编址的 32 位总线，首地址为 `0x400`。

```systemverilog
class mem_block extends uvm_reg_block;
    `uvm_object_utils(mem_block)
    function new(string name = "mem_block");
        super.new(name, UVM_NO_COVERAGE);
    endfunction
    uvm_mem packet_mem;
    virtual function void build();
        default_map = create_map(
            "default_map", 0, 4, UVM_LITTLE_ENDIAN, 1
        );
        packet_mem = new(
            "packet_mem",
            1024,               // depth：1024 个存储单元
            32,                 // 每个单元 32 bit
            "RW",
            UVM_NO_COVERAGE
        );
        packet_mem.configure(this, "packet_mem");
        default_map.add_mem(packet_mem, 'h400, "RW");
    endfunction
endclass
```

`uvm_mem` 的读写参数里要给出单元下标。比如下标 10 对应的前门字节地址是 `0x400 + 10 × 4 = 0x428`。后两行使用后门，还需要配置可访问的 HDL 路径。

```systemverilog
packet_mem.write(status, 10, 32'h1234_5678);
packet_mem.read(status, 10, value);
packet_mem.poke(status, 10, 32'hffff_0000);
packet_mem.peek(status, 10, value);
```

`uvm_mem` 不会为每个单元保留一份期望值和镜像值。要检查写入的数据，可以自己按下标记住写入值，等实际读取完成后再比对。

---

## 7.5 寄存器模型对DUT的模拟

### 7.5.1 期望值与镜像值

向模型设置一个值以后，DUT 会马上跟着变吗？把下面三项分开看就清楚了。

| 值 | 所在位置 | 含义 |
|----|----------|------|
| actual value | DUT | RTL 中当前真实值 |
| desired value | RAL | 希望下一次 update 写入 DUT 的值 |
| mirrored value | RAL | 模型认为 DUT 当前应该具有的值 |

下面假设 `invert` 是普通 RW 字段，DUT 和模型已分别复位，访问成功，map 已开启自动预测，期间没有其他写入。

| 时刻 | DUT 实际值 | 模型期望值 | 模型镜像值 |
|---|---|---|---|
| 复位完成 | 0 | 0 | 0 |
| 执行 `set(1)` | 0 | 1 | 0 |
| `update` 前门写成功并完成预测 | 1 | 1 | 1 |

停在第二行时，`get()` 已经能读到 1，`get_mirrored_value()` 仍然返回 0。此时看总线波形，还找不到任何写操作。

```systemverilog
rm.invert.set(16'h1);                   // 只更新 desired
desired = rm.invert.get();              // 读取 desired
mirror  = rm.invert.get_mirrored_value();
rm.invert.update(status, UVM_FRONTDOOR);
rm.invert.peek(status, actual);         // 后门读取 DUT actual
```

前两个查询只读取模型。最后的 `peek` 才会通过已经配置好的后门路径去看 DUT，也会把读回的值反映到模型里。

---

### 7.5.2 常用操作及其对期望值和镜像值的影响

下表以可预测的普通 RW 字段为例，前门访问完成后预测也已经生效。访问策略有副作用时，模型按相应策略计算新状态。例如 RC 读出的值可以是 1，读完以后镜像却应为 0。

| 操作 | 是否访问 DUT | desired | mirrored |
|------|--------------|---------|----------|
| `get()` | 否 | 返回 | 不变 |
| `set(v)` | 否 | 设为 v | 不变 |
| `get_mirrored_value()` | 否 | 不变 | 返回 |
| `read()` | 是 | 按读结果更新 | 按读结果更新 |
| `write(v)` | 是 | 按写结果更新 | 按写结果更新 |
| `peek()` | 是，后门 | 按结果更新 | 按结果更新 |
| `poke(v)` | 是，后门 | 按结果更新 | 按结果更新 |
| `update()` | 必要时写 DUT | 作为目标值 | 成功后追上 desired |
| `mirror()` | 读 DUT | 按实际值更新 | 按实际值更新 |
| `predict(v)` | 否 | 设为预测值 | 设为预测值 |
| `randomize()` | 否 | 设为随机值 | 不变 |
| `reset()` | 否 | 设为模型 reset | 设为模型 reset |

**`update()`**

```systemverilog
rm.ctrl.set('h5);
if (rm.ctrl.needs_update())
    rm.ctrl.update(status, UVM_FRONTDOOR);
```

若这次改了好几个寄存器，也可以在 block 上调用一次 `update`。

```systemverilog
rm.update(status, UVM_FRONTDOOR);
```

它会递归检查 block 中需要更新的寄存器。

**`mirror()`**

```systemverilog
rm.status.mirror(
    status,
    UVM_CHECK,       // 与旧 mirrored value 不同则报告错误
    UVM_FRONTDOOR
);
```

调用 `mirror` 时选 `UVM_CHECK`，模型会用读回的值核对先前的镜像。若只是想让模型跟上硬件当前的状态，可以选 `UVM_NO_CHECK`。

以一个每拍都可能变化的计数器为例。总线从发出请求到取回数据已经过去几拍，旧镜像很可能已经过时。要检查计数值，可以先让计数器停在约定的状态，或者让参考模型按采样时刻计算应有的读数。

---

## 7.6 寄存器模型中一些内建的sequence

### 7.6.1 检查后门访问中hdl路径的sequence

`uvm_reg_mem_hdl_paths_seq` 检查已配置 HDL path 是否可访问。

```systemverilog
uvm_reg_mem_hdl_paths_seq path_seq;
path_seq = uvm_reg_mem_hdl_paths_seq::type_id::create("path_seq");
path_seq.model = rm;
// 它依赖 model，不依赖总线 sequencer。
path_seq.start(null);
```

它逐项检查寄存器和存储器已经配置的路径。假设 RTL 把 `dut` 改名为 `u_dut`，这里就能发现旧路径已经失效。没填路径的对象不会因此自动得到一条可用的路径。

---

### 7.6.2 检查默认值的sequence

`uvm_reg_hw_reset_seq` 检查 DUT 复位值与模型声明是否一致。

```systemverilog
uvm_reg_hw_reset_seq reset_seq;
reset_seq = uvm_reg_hw_reset_seq::type_id::create("reset_seq");
reset_seq.model = rm;
reset_seq.start(null);
```

在教材版本中，默认的 `reset_blk` 是空任务，平台要先驱动 DUT 完成复位，或者在派生序列里实现这个任务。该序列会重置模型里的记录，再通过已绑定的总线读回寄存器，和模型里的复位值比较。
如果自由运行计数器在复位释放的第一个周期就会变化，等总线读到它时已经不是复位值了。可以针对这一项使用单独的复位断言，再把它从通用复位值检查中排除。不要把整块寄存器的读写测试都关闭。

---

### 7.6.3 检查读写功能的sequence

**`uvm_reg_access_seq`**

对适合读写的寄存器，从一条路径写入，再从另一条路径读回，可以把前面手工检查 `invert` 的过程推广到整个 block。

```text
frontdoor write -> backdoor read -> compare
backdoor write  -> frontdoor read -> compare
```

```systemverilog
uvm_reg_access_seq access_seq;
access_seq = uvm_reg_access_seq::type_id::create("access_seq");
access_seq.model = rm;
access_seq.start(null);
```

运行前先确认前后门都可用，测试期间也没有其他主设备改写同一个寄存器。像自由计数器这样的特殊寄存器，可以在启动测试前单独排除。

```systemverilog
uvm_resource_db #(bit)::set(
    {"REG::", rm.counter.get_full_name()},
    "NO_REG_ACCESS_TEST",
    1,
    this
);
```

**`uvm_mem_access_seq`**

检查 memory 前后门读写一致性。

```systemverilog
uvm_mem_access_seq mem_seq;
mem_seq = uvm_mem_access_seq::type_id::create("mem_seq");
mem_seq.model = rm;
mem_seq.start(null);
```

大 memory 全遍历可能非常耗时，应根据回归等级控制范围。

**其他常见内建 sequence**

| sequence | 目的 |
|----------|------|
| `uvm_reg_bit_bash_seq` | 对可写 bit 逐位写 0/1 并读回 |
| `uvm_reg_mem_built_in_seq` | 组合执行多种寄存器/memory 检查 |
| `uvm_mem_walk_seq` | 对 memory 执行 walking pattern |

---

## 7.7 寄存器模型的高级用法

### 7.7.1 使用reg_predictor

**自动预测从哪里得到数据**

在前面的环境里，每一次前门写都是测试调用 `rm.invert.write` 发起的。打开自动预测，模型就能从这次操作的返回结果得知寄存器的新状态。

```systemverilog
rm.default_map.set_auto_predict(1);
```

现在让另一个主设备也能访问总线。它把 `invert` 从 1 改回了 0，却没有调用测试里的 `write`。此时 DUT 已经恢复直通，参考模型仍会取反。输入 `8'h3C`，输出就会和预测的 `8'hC3` 对不上。

**从 monitor 观测到的总线操作更新镜像**

如果两个主设备的请求都经过同一个监测点，就可以把 monitor 收到的完整事务交给 `uvm_reg_predictor`。

```text
bus monitor
     |
analysis_port
     |
uvm_reg_predictor
     |
adapter.bus2reg
     |
reg map / mirrored value
```

在 test 中声明预测器和供它使用的适配器。

```systemverilog
uvm_reg_predictor #(bus_transaction) predictor;
my_adapter monitor_adapter;
```

在 `build_phase` 中把它们创建出来。

```systemverilog
predictor = uvm_reg_predictor #(bus_transaction)::type_id::create(
    "predictor",
    this
);
monitor_adapter = my_adapter::type_id::create("monitor_adapter");
```

接下来把 7.2 节的 `connect_phase` 换成下面的实现。

```systemverilog
function void base_test::connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    rm.default_map.set_sequencer(env.bus_agt.sqr, adapter);
    predictor.map     = rm.default_map;
    predictor.adapter = monitor_adapter;
    env.bus_agt.mon.ap.connect(predictor.bus_in);
    // 使用 predictor 时关闭 auto predict，避免同一访问被预测两次。
    rm.default_map.set_auto_predict(0);
endfunction
```

再看那次写 0。monitor 采到地址 9 和写数据 0，适配器还原写操作，预测器按地址找到 `invert` 并更新镜像。参考模型要在预测生效之后取值。如果监测点漏掉了另一个主设备的请求，或者比对线程在预测器之前就读了镜像，仍然会看到旧值。

---

### 7.7.2 使用UVM_PREDICT_DIRECT功能与mirror操作

`predict()` 只修改模型，不访问 DUT。

```systemverilog
bit ok;
ok = rm.counter.predict(
    expected_count,
    -1,                  // byte enable 全部有效
    UVM_PREDICT_DIRECT,
    UVM_FRONTDOOR
);
if (!ok)
    `uvm_error("PRED", "counter prediction failed")
```

| 类型 | 含义 |
|------|------|
| `UVM_PREDICT_DIRECT` | 参考模型直接指定模型值 |
| `UVM_PREDICT_READ` | 按一次读操作语义预测 |
| `UVM_PREDICT_WRITE` | 按一次写操作语义预测 |

对 W1C 字段，`UVM_PREDICT_WRITE` 的参数表示写入的数据，模型还要计算清零后的状态。`UVM_PREDICT_DIRECT` 的参数则是已经算好的最终值。
例如一个按帧累计字节数的计数器，每帧统计载荷、14 字节首部和 4 字节校验。若载荷长 46 字节，参考模型就要把计数加 64。

```systemverilog
task my_model::process_packet(packet tr);
    uvm_reg_data_t count;
    count = p_rm.counter.get_mirrored_value();
    count += tr.payload.size() + 18;
    // 只更新 desired/mirrored，不写 DUT counter。
    if (!p_rm.counter.predict(count))
        `uvm_error("PRED", "counter prediction failed")
endtask
```

等 DUT 处理完最后一帧、计数稳定后，读回计数器进行核对。

```systemverilog
p_rm.counter.mirror(
    status,
    UVM_CHECK,
    UVM_FRONTDOOR
);
```

`mirror(UVM_CHECK)` 会将读回值与镜像中的期望值相比较，再按寄存器的预测规则更新镜像。`mirror(UVM_NO_CHECK)` 跳过这次比较。

---

### 7.7.3 寄存器模型的随机化与update

如果希望测试随机选择哪些功能开启，可以对整块寄存器模型做随机化。也可以给某个字段加约束。比如要求初始化期间始终直通，就把这条约束加到 7.2 节的 `reg_invert` 类中。

```systemverilog
constraint c_default {
    reg_data.value == 0;
}
```

只想生成一个新值时，下面三种范围任选一种。

```systemverilog
if (!rm.randomize()) `uvm_fatal("RAND", "block randomization failed")
if (!rm.invert.randomize()) `uvm_fatal("RAND", "register randomization failed")
if (!rm.invert.reg_data.randomize()) `uvm_fatal("RAND", "field randomization failed")
```

若要从 block 一直随机到字段，沿途的寄存器、字段句柄都要声明为 `rand`，字段的 `is_rand` 要打开，访问属性也要允许随机化。成功后改变的是期望值。为了将它们写入 DUT，还需要调用 `update`。

```systemverilog
if (!rm.randomize())
    `uvm_fatal("REG_RAND", "register model randomization failed")
rm.update(status, UVM_FRONTDOOR);
```

可以把时钟使能这样的关键控制位约束在工作值，单独测试关闭时钟的场景。否则一次随机写就可能关掉正在使用的接口，后续访问都等不到响应。

---

## 7.8 寄存器模型的其他常用函数

### 7.8.1 get_root_blocks

测试里若只有一个模型，直接传递它的句柄就很方便。调试一套有多块模型的环境时，`get_root_blocks` 可以列出所有没有父 block 的顶层模型，再按名字和类型找到目标。

```systemverilog
uvm_reg_block blocks[$];
reg_model     typed_rm;
uvm_reg_block::get_root_blocks(blocks);
foreach (blocks[i]) begin
    if (blocks[i].get_full_name() == "rm" && $cast(typed_rm, blocks[i]))
        break;
end
if (typed_rm == null)
    `uvm_fatal("RAL", "reg_model named rm not found")
```

---

### 7.8.2 get_reg_by_offset函数

调试日志里只有地址时，可以在模型锁定之后用 map 反查寄存器。第二个参数指明访问方向，这样同一地址上读和写对应两个寄存器的情况也能区分。

```systemverilog
uvm_reg target;
target = rm.default_map.get_reg_by_offset(
    addr,
    1'b1             // read：按读访问查找
);
if (target == null) begin
    `uvm_error("RAL", $sformatf("no register at 0x%0h", addr))
end
else begin
    target.read(status, value, UVM_FRONTDOOR, rm.default_map);
end
```

例如 7.4.1 节的 buffer 子模块，在顶层 map 中要用加过基地址的偏移查找。

```text
buffer block base = 0x1000
register offset   = 0x0003
top map lookup    = 0x1003
```

如果查到了目标寄存器，还可以取出它在这张 map 上占用的所有访问地址。例如 32 位计数器挂在 16 位总线上，通常会得到两个地址。

```systemverilog
uvm_reg_addr_t addresses[];
if (target == null)
    `uvm_fatal("RAL", "lookup failed")
void'(target.get_addresses(rm.default_map, addresses));
foreach (addresses[i])
    `uvm_info("RAL",
              $sformatf("address[%0d]=0x%0h", i, addresses[i]),
              UVM_LOW)
```
