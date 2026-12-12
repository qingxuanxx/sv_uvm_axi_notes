# UVM实战 第9章 UVM中代码的可重用性

## 9.1 callback机制

### 9.1.1 广义的callback函数

在发包前先随机生成载荷，再根据载荷计算 CRC。若每次都由调用者亲自做这两步，少写最后一行，报文内容就变了，校验值却还停在上一次。

```systemverilog
my_transaction tr;
tr = new("tr");
if (!tr.randomize()) `uvm_fatal("TR", "randomization failed")
// 每次随机化后都必须记得调用，容易遗漏。
tr.crc = tr.calc_crc();
```

`post_randomize` 正好会在随机化成功后执行。下面只保留载荷和校验字段，用一个按字节处理的 CRC-32 例子来观察回调时机。这里的校验只覆盖载荷，完整以太网帧的校验还要包括帧头。

```systemverilog
class my_transaction extends uvm_sequence_item;
    rand byte payload[];
    constraint size_c { payload.size() inside {[46:1500]}; }
    bit [31:0] crc;
    `uvm_object_utils(my_transaction)
    function new(string name = "my_transaction");
        super.new(name);
    endfunction

    function bit [31:0] calc_crc();
        bit [31:0] c = '1;
        foreach (payload[i]) begin
            c ^= {24'b0, payload[i]};
            repeat (8)
                c = (c >> 1) ^ (c[0] ? 32'hEDB88320 : 32'b0);
        end
        return ~c;
    endfunction
    function void post_randomize();
        // randomize 成功后由语言自动回调。
        crc = calc_crc();
    endfunction
endclass
```

谁来调用 `post_randomize`？这里由 SystemVerilog 在约定的时机调用，使用者只要写好函数体。这就是一种回调。前面遇到的 `pre_body`、`post_body` 也有相似之处，只是负责调用它们的是 UVM。

---

### 9.1.2 callback机制的必要性

开发一个可复用的接口验证组件（VIP）时，很难预先知道使用者会在发包前做什么。给某一路报文编号、故意改坏校验、记录第一帧的发送时刻，三件事需要的位置很相近，却不会在所有测试里同时开启。
把一次发送按时间展开，就能看出适合预留回调的位置。

```text
一次发送
    取得 req
       |
    pre_tran      ← 写入调试序号，更新校验
       |
    驱动报文
       |
    post_tran     ← 记录发送完成时间
       |
    item_done
```

下面先实现发送前的 `pre_tran`。没有安装回调时，driver 照旧发包。

---

### 9.1.3 UVM中callback机制的原理

假设从 `my_driver` 派生一个新类，重写 `pre_tran`。如果测试里创建的仍然是旧的 `my_driver`，重写的代码就不会执行。

也可以让扩展动作保存在单独的回调对象里，再把对象登记到指定的 driver 上。driver 取到报文时，顺着自己这份列表调用每个回调的 `pre_tran`。把这一步写成伪代码，大致是下面这样。

```systemverilog
foreach (callback_pool[i]) begin
    // driver 不需要知道具体派生 callback 类型，只调用统一虚接口。
    callback_pool[i].pre_tran(this, req);
end
```

这样，输入端口 0 可以同时安装编号和统计回调，端口 1 仍按原来的方式发包。若两路都要从 1 独立计数，就分别创建两个回调对象。

---

### 9.1.4 callback机制的使用

**定义回调基类**

下面几个类放在同一作用域。由于回调的参数里先用到了 `my_driver`，先声明这个类型，随后再给出完整定义。

```systemverilog
typedef class my_driver;
class driver_callback extends uvm_callback;
    `uvm_object_utils(driver_callback)
    function new(string name = "driver_callback");
        super.new(name);
    endfunction
    virtual task pre_tran(
        my_driver drv,
        ref my_transaction tr
    );
        // 默认空实现，派生 callback 按需重写。
    endtask
endclass
```

这里的虚任务默认什么也不做，用户在派生类里写具体动作。`drv` 用来访问当前 driver。对象句柄按值传递就可以改对象的成员，`ref` 还允许回调把调用者的句柄换成另一个对象。

**声明可安装到 driver 的回调类型**

```systemverilog
typedef uvm_callbacks #(
    my_driver,          // 哪一种组件会执行这些 callback
    driver_callback     // pool 中允许保存的 callback 基类
) driver_callback_pool;
```

**在 driver 中注册**

```systemverilog
class my_driver extends uvm_driver #(my_transaction);
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(my_driver)
    `uvm_register_cb(my_driver, driver_callback)
    extern virtual task main_phase(uvm_phase phase);
    extern virtual task drive_one_pkt(my_transaction tr);  // 任务体沿用原有驱动代码
endclass
```

**在拿到请求之后执行回调**

```systemverilog
task my_driver::main_phase(uvm_phase phase);
    forever begin
        seq_item_port.get_next_item(req);
        // 依次执行挂到当前 driver 实例上的全部 callback。
        `uvm_do_callbacks(
            my_driver,
            driver_callback,
            pre_tran(this, req)
        )
        drive_one_pkt(req);
        seq_item_port.item_done();
    end
endtask
```

`uvm_register_cb` 声明哪种组件能安装哪一类回调。真正调用它们的是 `uvm_do_callbacks`。把这个宏放在 `drive_one_pkt` 前面，回调对载荷的改动就会反映在这次发送中。

**写入调试序号**

```systemverilog
class append_id_callback extends driver_callback;
    function new(string name = "append_id_callback");
        super.new(name);
    endfunction
    `uvm_object_utils(append_id_callback)
    int unsigned packet_id;
    virtual task pre_tran(
        my_driver drv,
        ref my_transaction tr
    );
        if (tr == null) `uvm_fatal("CB", "missing transaction")
        if (tr.payload.size() == 0) `uvm_fatal("CB", "empty payload")
        packet_id++;
        // 在驱动前写入调试序号。
        tr.payload[tr.payload.size()-1] = packet_id[7:0];
        tr.crc = tr.calc_crc();
        `uvm_info("CALLBACK",
                  $sformatf("append packet id %0d", packet_id),
                  UVM_MEDIUM)
    endtask
endclass
```

**给指定的 driver 安装回调**

```systemverilog
// 以下成员写在 my_test 类内
append_id_callback cb;
function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    cb = append_id_callback::type_id::create("cb");
    driver_callback_pool::add(env.i_agt.drv, cb);
endfunction
```

发包之前安装好这个回调，第 37 个包的末尾就会出现 `8'h25`。这里改的是最后一个载荷字节，包长保持不变，CRC 随之重算。8 位序号每 256 个包就会重复，较长的测试可以再对照日志中的完整计数。

不再需要编号时，使用同一个 driver 句柄和回调对象删除注册。

```systemverilog
driver_callback_pool::delete(env.i_agt.drv, cb);
```

若同时安装两个回调，顺序也会影响结果。比如先写序号再计算 CRC，得到一帧带序号的正常包。若先计算 CRC 再改最后一个字节，接收端算出的 CRC 就可能与帧尾不符。测试是要跟踪正常流量，还是要故意注错，决定了这两个动作该怎样排。

---

### 9.1.5 子类继承父类的callback机制

从已有 driver 派生新 driver 时，希望继续使用针对父类注册的 callback。

```systemverilog
class new_driver extends my_driver;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(new_driver)
    // 告诉 callback 系统：new_driver 的 callback 超类型是 my_driver。
    `uvm_set_super_type(new_driver, my_driver)
    // ...
endclass
```

如果派生类继续使用父类的 `main_phase`，原来的回调点就还在。若要重写这个任务，在新任务里保留原有调用。

```systemverilog
`uvm_do_callbacks(
    my_driver,
    driver_callback,
    pre_tran(this, req)
)
```

`uvm_set_super_type` 登记继承关系，执行回调仍要靠任务里的宏。换了 driver 后看不到编号时，可以先查新任务是否真的执行到了这个位置。

---

### 9.1.6 使用callback函数/任务来实现所有的测试用例

想用 callback 实现“先复位，再配置，两路并行发包”也能写出来，但调用回调的时机取决于 driver 什么时候取到请求。若第一笔请求本身就要等回调生成，driver 会一直停在 `get_next_item`。

把复位、配置和发送顺序放回第 6 章的 virtual sequence，把报文编号留在 `pre_tran`，两段代码就都能在合适的时刻执行。

### 9.1.7 callback机制、sequence机制和factory机制

| 变化需求 | 推荐机制 |
|----------|----------|
| 改变 transaction 字段/发送组合 | sequence |
| 协调多个接口 | virtual sequence |
| 在稳定 driver 流程中插入少量动作 | callback |
| 整体替换 driver/model/monitor 算法 | factory override |
| 修改简单参数 | config object/config_db |

例如要让第 5 帧 CRC 出错，可以让 sequence 生成这笔特殊请求。如果要查看已有 VIP 最后实际送出的帧，可以在它提供的回调点上记录。若改动涉及整个采样时序，预留的回调点又不够，用 factory 换掉 monitor 更直接。

---

## 9.2 功能的模块化：小而美

### 9.2.1 Linux的设计哲学：小而美

在 Linux 中，按行筛选和统计行数可以交给两个工具，前一个的输出就是后一个的输入。比如从一份仿真日志里找出包含 `append packet id` 的记录，再数数有多少行。

```bash
grep 'append packet id' sim.log | wc -l
```

同样，验证环境中可以让一个 sequence 生成正常流量，让回调给报文编号，让 monitor 记录输出。下一次只想拿掉编号时，取消那个回调即可。

---

### 9.2.2 小而美与factory机制的重载

假设同一个驱动任务要兼容几个项目，最初可能只写了几条分支。

```systemverilog
if (mode == NORMAL)
    run_normal();
else if (mode == CRC_ERROR)
    run_crc_error();
else if (mode == TIMEOUT)
    run_timeout();
else if (mode == SPECIAL_PROJECT_B)
    run_project_b();
```

如果第二个项目连握手时序也不同，原来每个分支里就会有一套相似的驱动过程。可以把共同的接口操作放在基类，变化的部分交给不同的派生类。

```text
base_driver
  |-- crc_error_driver
  |-- timeout_driver
  `-- project_b_driver
```

由 test 用 factory 选择需要的实现。
这种拆分适合几种驱动方式真正有差别的场合。若只是时钟间隔从两拍变成三拍，给 driver 一个配置字段就够了。

---

### 9.2.3 放弃建造强大sequence的想法

假设原来的发包序列只产生随机包。后来又要从文件回放，还要指定长短包的比例。把它们做成同一组开关后，就有了一个难回答的问题。文件里的包长已经定了，这时配置的长短包比例还要生效吗？

可以把文件回放和随机生成分开，再按测试需要选用。

```text
normal_sequence
crc_error_sequence
read_from_text_sequence
short_packet_sequence
mixed_length_sequence
```

比如想先跑正常流量，再送一组 CRC 错包，父序列只需要安排两者的先后顺序。

```systemverilog
virtual task body();
    normal_sequence    normal_seq;
    crc_error_sequence error_seq;
    `uvm_do(normal_seq)
    `uvm_do(error_seq)
endtask
```

同样的正常流量，今天发十包、明天发二十包，给 `normal_sequence` 一个包数参数就够了。两次测试仍然可以用同一个类。

---

## 9.3 参数化的类

### 9.3.1 参数化类的必要性

第 6 章既用过传报文的 sequence，也用过发送读请求、接收读响应的 sequence。两者都有 `start_item`、`finish_item` 和响应机制，差别主要在传递的对象类型。看看 UVM 基类声明里的两个参数。

```systemverilog
virtual class uvm_sequence #(
    type REQ = uvm_sequence_item,
    type RSP = REQ
) extends uvm_sequence_base;
    // 这里只看类型参数，省略库中的方法。
endclass
```

如果总线的请求和响应都用 `bus_transaction`，只填第一个参数就可以了。

```systemverilog
class bus_sequence extends uvm_sequence #(
    bus_transaction
);
endclass
```

第二个参数 `RSP` 默认等于 `REQ`。若总线使用独立的响应类型，就写成 `uvm_sequence#(bus_request, bus_response)`。

同样，地址线从 16 根变到 32 根，字段声明和接口类型都要跟着变，适合用参数描述。一次测试发几包、是否检查 CRC 可以在运行时决定，用配置对象保存就行。

---

### 9.3.2 UVM对参数化类的支持

**参数化 transaction**

```systemverilog
class bus_transaction #(
    int ADDR_WIDTH = 16,
    int DATA_WIDTH = 32
) extends uvm_sequence_item;
    rand bit [ADDR_WIDTH-1:0] addr;
    rand bit [DATA_WIDTH-1:0] data;
    `uvm_object_param_utils(
        bus_transaction #(ADDR_WIDTH, DATA_WIDTH)
    )
    function new(string name = "bus_transaction");
        super.new(name);
    endfunction
endclass
```

参数化 object 使用 `uvm_object_param_utils`。
参数化 component 使用 `uvm_component_param_utils`。

**参数化 interface**

```systemverilog
interface bus_if #(
    int ADDR_WIDTH = 16,
    int DATA_WIDTH = 32
)(
    input logic clk,
    input logic rst_n
);
    logic                  valid;
    logic                  write;
    logic [ADDR_WIDTH-1:0] addr;
    logic [DATA_WIDTH-1:0] wdata;
    logic [DATA_WIDTH-1:0] rdata;
endinterface
```

假设顶层的接口实例叫 `vif`。把虚接口类型起个别名，设置和读取时共用这个别名，就能避免两边的位宽写得不一样。

```systemverilog
typedef virtual bus_if #(16, 32) bus_vif_t;
uvm_config_db #(bus_vif_t)::set(
    null,
    "uvm_test_top.env.bus_agt.*",
    "vif",
    vif
);
```

driver 里取得接口时也使用 `bus_vif_t`。

```systemverilog
bus_vif_t vif;
if (!uvm_config_db #(bus_vif_t)::get(this, "", "vif", vif))
    `uvm_fatal("VIF", "parameterized virtual interface not found")
```

`bus_if #(16, 32)` 与 `bus_if #(32, 32)` 是不同类型。

**参数化 sequencer**

```systemverilog
class bus_sequencer #(
    int ADDR_WIDTH = 16,
    int DATA_WIDTH = 32
) extends uvm_sequencer #(
    bus_transaction #(ADDR_WIDTH, DATA_WIDTH)
);
    `uvm_component_param_utils(
        bus_sequencer #(ADDR_WIDTH, DATA_WIDTH)
    )
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
endclass
```

**factory 与默认参数**

如果测试需要地址 16 位、数据 32 位的 agent，声明和创建时都把这组参数写出来。

```systemverilog
bus_agent #(16, 32) bus_agt;
bus_agt = bus_agent #(16, 32)::type_id::create(
    "bus_agt",
    this
);
```

即使它们都叫 `bus_agent`，这三种特化也属于不同类型。

```text
bus_agent #(16, 32)
bus_agent #(32, 32)
bus_agent #(32, 64)
```

factory override 也必须针对相同参数化基类的兼容派生类型。

---

## 9.4 模块级到芯片级的代码重用

### 9.4.1 基于env的重用

假设芯片由 A、B、C 三个模块串联。
模块级验证时，每个模块有自己的输入 active agent 和输出 monitor。

```text
module env
  input active agent -> DUT block -> output passive agent
             |                         |
             +------ model/scb --------+
```

芯片里，A 的输出直接接 B 的输入，B 的输出再接 C 的输入。B、C 的输入信号已经有人驱动了。保留模块级的主动 driver，就可能让两边同时驱动同一根线。

需要独立观察内部接口时，可以把 B、C 的输入 agent 改为 passive。若上下游看到的是完全相同的一笔传输，也可以去掉下游的输入 agent，把上游 monitor 的结果直接交给下游的参考模型。下面采用第二种做法。如果中间有仲裁、过滤或位宽转换，就要重新确认两边的事务能否一一对应。

**可复用模块 env**

```systemverilog
class block_env extends uvm_env;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(block_env)
    bit in_chip;
    uvm_analysis_port   #(my_transaction) ap;
    uvm_analysis_export #(my_transaction) i_export;
    my_agent input_agt;
    my_agent output_agt;
    uvm_tlm_analysis_fifo #(my_transaction) model_fifo;
    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        output_agt = my_agent::type_id::create("output_agt", this);
        output_agt.is_active = UVM_PASSIVE;
        model_fifo = new("model_fifo", this);
        if (!in_chip) begin
            // 模块级：自己驱动和监测输入。
            input_agt = my_agent::type_id::create("input_agt", this);
            input_agt.is_active = UVM_ACTIVE;
        end
        else begin
            // 芯片级：输入 transaction 由上游 env 提供。
            i_export = new("i_export", this);
        end
    endfunction
    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase);
        // 向下游模块输出本模块实际输出 transaction。
        ap = output_agt.ap;
        if (in_chip)
            i_export.connect(model_fifo.analysis_export);
        else
            input_agt.ap.connect(model_fifo.analysis_export);
    endfunction
endclass
```

在芯片环境里，A 仍然连接外部输入，B 和 C 则从前一级接收数据。

```systemverilog
function void chip_env::build_phase(uvm_phase phase);
    super.build_phase(phase);
    env_a = block_env::type_id::create("env_a", this);
    env_b = block_env::type_id::create("env_b", this);
    env_b.in_chip = 1;
    env_c = block_env::type_id::create("env_c", this);
    env_c.in_chip = 1;
endfunction
function void chip_env::connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    env_a.ap.connect(env_b.i_export);
    env_b.ap.connect(env_c.i_export);
endfunction
```

把 `env_b.in_chip` 置 1 之后，B 不创建输入 driver，A 的输出 monitor 通过 `env_a.ap` 把事务送进 B 的 `model_fifo`。B 原有的参考模型仍然从这个 FIFO 取输入。C 也用同样的方法接在 B 后面。

`in_chip` 的赋值放在父组件 build 中，因为子组件自己的 `build_phase` 稍后就要据此决定创建哪些组件。等到 `connect_phase` 才改，input agent 已经建出来了。

---

### 9.4.2 寄存器模型的重用

在模块级测试中，A、B、C 都能独立驱动自己的配置总线。

```text
block bus agent -> block register interface
```

接到芯片级后，三个模块可能共用一个总线入口。

```text
chip bus agent -> interconnect -> A/B/C register interface
```

因此，模块测试可以在 `base_test` 里创建专用的 bus agent，芯片测试则使用顶层的共享 agent。原来的 `block_env` 保留一个寄存器模型句柄。

```systemverilog
// 加到上一节的 block_env 类中
reg_model p_rm;
```

单测 B 时，test 把单独创建的模型交给 B。到了芯片里，先把三个模块的模型接到同一张顶层地址表里。

```systemverilog
class chip_reg_model extends uvm_reg_block;
    `uvm_object_utils(chip_reg_model)
    rand reg_model a_rm;
    rand reg_model b_rm;
    rand reg_model c_rm;
    function new(string name = "chip_reg_model");
        super.new(name, UVM_NO_COVERAGE);
    endfunction
    virtual function void build();
        default_map = create_map(
            "default_map", 0, 2, UVM_BIG_ENDIAN, 0
        );
        a_rm = reg_model::type_id::create("a_rm");
        a_rm.configure(this, "A");
        a_rm.build();
        default_map.add_submap(a_rm.default_map, 16'h0000);
        b_rm = reg_model::type_id::create("b_rm");
        b_rm.configure(this, "B");
        b_rm.build();
        default_map.add_submap(b_rm.default_map, 16'h4000);
        c_rm = reg_model::type_id::create("c_rm");
        c_rm.configure(this, "C");
        c_rm.build();
        default_map.add_submap(c_rm.default_map, 16'h8000);
    endfunction
endclass
```

在顶层把三个子模型的句柄分别交给对应的 env。

```systemverilog
chip_rm = chip_reg_model::type_id::create("chip_rm");
chip_rm.configure(null, "top_tb.dut");
chip_rm.build();
chip_rm.lock_model();
chip_rm.reset();
env_a.p_rm = chip_rm.a_rm;
env_b.p_rm = chip_rm.b_rm;
env_c.p_rm = chip_rm.c_rm;
```

以 B 的 `invert` 为例，模块内偏移仍是 `'h9`，在芯片里的基址是 `16'h4000`。若使用相同的编址单位，芯片级访问地址就是 `16'h4009`。调用处仍然写 `env_b.p_rm.invert.write(...)`，由顶层 map 完成地址转换。根 map 需要绑定芯片级总线 sequencer 和 adapter。

**模块和芯片各自创建的对象**

| 资源 | 推荐所有者 |
|------|------------|
| 模块数据路径 monitor/model | block env |
| 模块级独立配置 bus agent | block base_test |
| 芯片级共享配置 bus agent | chip env/test |
| 模块寄存器 block 定义 | 可复用 RAL package |
| 芯片 root reg block | chip 层 |
| 子 reg model 指针 | 传给对应 block env |

---

### 9.4.3 virtual sequence与virtual sequencer

单测 B 时，virtual sequencer 可以同时保存 B 的输入 sequencer 和配置寄存器模型。把 B 接到 A 后面，输入从芯片内部来，原先负责发包的 sequencer 已经不在了。此时再启动原来的 virtual sequence，就算寄存器能写，数据也发不出去。

模块测试把原来的 virtual sequencer 留在自己的 `base_test` 里。芯片测试则从真正能发包的边界接口重新组织。假设除了 A，芯片边界还有 D、F 两个输入，可以把这三路和顶层寄存器模型放在一起。

```systemverilog
class chip_virtual_sequencer extends uvm_sequencer;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(chip_virtual_sequencer)
    a_sequencer p_a_sqr;
    d_sequencer p_d_sqr;
    f_sequencer p_f_sqr;
    chip_reg_model p_rm;
endclass
```

连接好这几个句柄，就可以在芯片级的 virtual sequence 里并行启动原先给 A、D、F 写的普通序列。

```systemverilog
class chip_vseq extends uvm_sequence;
    function new(string name = "chip_vseq");
        super.new(name);
    endfunction
    `uvm_object_utils(chip_vseq)
    `uvm_declare_p_sequencer(chip_virtual_sequencer)
    virtual task body();
        a_data_sequence a_seq;
        d_data_sequence d_seq;
        f_data_sequence f_seq;
        fork
            `uvm_do_on(a_seq, p_sequencer.p_a_sqr)
            `uvm_do_on(d_seq, p_sequencer.p_d_sqr)
            `uvm_do_on(f_seq, p_sequencer.p_f_sqr)
        join
    endtask
endclass
```

三个分支使用各自的 sequence 实例，分别送往 A、D、F 的真实 sequencer。内部 B、C 的数据则通过芯片连线到达。

**复用寄存器配置序列**

下面这段序列只写一个开关，使用的却是模块 A 专用的 `a_virtual_sequencer`。若芯片级换了 sequencer 类型，`p_sequencer` 的类型转换就可能失败。

```systemverilog
class a_cfg_seq extends uvm_sequence;
    `uvm_declare_p_sequencer(a_virtual_sequencer)
    virtual task body();
        uvm_status_e status;
        p_sequencer.p_rm.invert.write(status, 1);
    endtask
endclass
```

它实际需要的只有 A 的寄存器模型。把这个句柄直接传给序列，两级测试就能共用同一个 `body`。

```systemverilog
class a_cfg_seq extends uvm_sequence;
    function new(string name = "a_cfg_seq");
        super.new(name);
    endfunction
    `uvm_object_utils(a_cfg_seq)
    reg_model p_rm;
    virtual task body();
        uvm_status_e status;
        if (p_rm == null)
            `uvm_fatal("RAL", "p_rm is null")
        p_rm.invert.write(status, 1, UVM_FRONTDOOR);
        if (status != UVM_IS_OK) `uvm_error("RAL", "invert write failed")
    endtask
endclass
```

单测时传入独立的模块模型。

```systemverilog
cfg_seq = a_cfg_seq::type_id::create("cfg_seq");
cfg_seq.p_rm = module_rm;
cfg_seq.start(null);
```

芯片级传入顶层模型中属于 A 的那个子模型。

```systemverilog
cfg_seq = a_cfg_seq::type_id::create("cfg_seq");
cfg_seq.p_rm = chip_rm.a_rm;
cfg_seq.start(null);
```

`cfg_seq.start(null)` 之所以能工作，是因为这条 sequence 自己不向 sequencer 发送 item。它调用模型的 `write`，再由寄存器 map 使用已经绑定好的总线 sequencer 发出请求。换成要直接调用 `start_item` 发包的 sequence，就需要给它相应的 sequencer。
