# UVM实战 第8章 UVM中的factory机制

## 8.1 SystemVerilog对重载的支持

### 8.1.1 任务与函数的重载

教材所说的“重载”在这里更接近面向对象中的 override，即子类重写父类虚方法。

```systemverilog
class bird extends uvm_object;
    `uvm_object_utils(bird)       // 注册父类，factory 才能识别 bird
    function new(string name = "bird");
        super.new(name);
    endfunction
    virtual function void hungry();
        // virtual：通过父类句柄调用时，仍会执行实际对象的版本。
        $display("I am a bird, I am hungry");
    endfunction
    function void hungry2();
        // 没有 virtual：通过 bird 句柄调用时固定执行本版本。
        $display("I am a bird, I am hungry2");
    endfunction
endclass
```

```systemverilog
class parrot extends bird;
    `uvm_object_utils(parrot)     // 替代类型也必须注册
    function new(string name = "parrot");
        super.new(name);
    endfunction
    virtual function void hungry();
        // 重写父类虚方法，展示运行时多态。
        $display("I am a parrot, I am hungry");
    endfunction
    function void hungry2();
        $display("I am a parrot, I am hungry2");
    endfunction
endclass
```

把两个方法放进同一个函数，参数声明为父类 `bird`。

```systemverilog
function void print_hungry(bird b_ptr);
    b_ptr.hungry();       // virtual：按对象实际类型动态分派
    b_ptr.hungry2();      // non-virtual：按句柄静态类型调用 bird 版本
endfunction
```

现在传进去一只 `parrot`。两个调用用的是同一个句柄，执行的却是两个类里的方法。

```text
hungry()  -> parrot::hungry()
hungry2() -> bird::hungry2()
```

`hungry` 声明为虚方法，仿真器会去找实际对象 `parrot` 的实现。`hungry2` 没有这个声明，于是按形参 `bird` 的类型调用。UVM 调用 `build_phase` 时也用到了多态。框架手里只有 `uvm_component` 句柄，实际执行的却可以是 `my_driver::build_phase`。

重写虚方法时要保持参数名、类型和方向等签名一致。父类已经声明为 `virtual` 后，子类的对应方法会继续保持虚方法的性质。需要保留原有处理时，再显式调用 `super` 的实现。

### 8.1.2 约束的重载

下面这笔事务有三个注错开关。正常测试中，CRC、帧开始定界符和前导码都保持正确，因此把三个开关约束为 0。

```systemverilog
class my_transaction extends uvm_sequence_item;
    function new(string name = "my_transaction");
        super.new(name);
    endfunction
    `uvm_object_utils(my_transaction)
    bit [31:0] crc;
    rand bit crc_err;
    rand bit sfd_err;
    rand bit pre_err;
    constraint default_cons {
        crc_err == 0;
        sfd_err == 0;
        pre_err == 0;
    }
endclass
```

现在只想让 CRC 出错。在子类里也把约束命名为 `default_cons`，它会整块替换父类的同名约束，所以另外两个开关还要再写一次。

```systemverilog
class crc_err_transaction extends my_transaction;
    function new(string name = "crc_err_transaction");
        super.new(name);
    endfunction
    `uvm_object_utils(crc_err_transaction)
    // 与父类同名，因此替换父类版本，而不是二者同时生效。
    constraint default_cons {
        crc_err == 1;
        sfd_err == 0;
        pre_err == 0;
    }
endclass
```

如果把约束改名为 `crc_cons`，父类和子类的两条约束就会同时生效。

```systemverilog
class bad_transaction extends my_transaction;
    constraint crc_cons {
        crc_err == 1;
    }
endclass
```

此时父类要求 `crc_err == 0`，子类要求 `crc_err == 1`，随机化会失败。如果只是偶尔想让某一包出错，也可以临时关掉当前对象的正常约束，随机化后再恢复。

```systemverilog
tr.default_cons.constraint_mode(0);       // 关闭默认正常约束
if (!tr.randomize() with {
    crc_err == 1;
    sfd_err == 0;
    pre_err == 0;
})
    `uvm_fatal("RAND", "CRC error transaction randomize failed")
tr.default_cons.constraint_mode(1);
```

上面三种写法适合的场景不同。若希望长时间随机测试中偶尔出现错误，还可以用 `dist` 控制概率。

| 方法 | 优点 | 风险 |
|------|------|------|
| 同名约束重载 | 场景类型清晰，适合 factory | 必须理解同名替换规则 |
| `constraint_mode(0)` | 灵活，可在运行时切换 | 容易忘记恢复或关闭错误对象 |
| `randomize() with` | 局部直观 | 多处重复场景约束 |
| dist 约束 | 适合概率注错 | 无法保证正常测试绝不出错 |

---

## 8.2 使用factory机制进行重载

### 8.2.1 factory机制式的重载

在 test 里登记一条规则，以后凡是通过工厂申请 `bird`，就创建一个 `parrot`。

```systemverilog
function void my_test::build_phase(uvm_phase phase);
    bird bird_inst;
    super.build_phase(phase);
    // 所有后续通过 factory 请求 bird 的地方，改为创建 parrot。
    set_type_override_by_type(
        bird::get_type(),
        parrot::get_type()
    );
    bird_inst = bird::type_id::create("bird_inst");
    print_hungry(bird_inst);
endfunction
```

`bird_inst` 的声明类型仍是 `bird`，实际对象是 `parrot`。所以第一行打印的是鹦鹉的声音，第二行仍用 `bird` 的版本。若把上面创建对象的那一行换成下面这句，会怎样？

```systemverilog
bird_inst = new("bird_inst");             // override 不会生效
```

这次两次调用都用 `bird` 的实现。直接执行 `new` 时，工厂不会参与创建。排查替换有没有生效，可以先打印 `bird_inst.get_type_name()`。

这里能把鹦鹉赋给鸟的句柄，是因为 `parrot` 继承了 `bird`。若替换成没有继承关系的 `bear`，`type_id::create` 在把创建结果转回 `bird` 时就会报错。

---

### 8.2.2 重载的方式及种类

环境中有输入、输出两个 monitor。是两边都换，还是只换输出那一个？这决定了替换范围。确定范围后，代码里既能用类型句柄指定新旧类型，也能用注册名。

**用类型句柄替换所有匹配的 monitor**

```systemverilog
set_type_override_by_type(
    my_monitor::get_type(),
    new_monitor::get_type()
);
```

在创建这两个 monitor 之前设置，输入和输出两边都会用到 `new_monitor`。

**只替换输出侧的 monitor**

```systemverilog
set_inst_override_by_type(
    "env.o_agt.mon",
    my_monitor::get_type(),
    new_monitor::get_type()
);
```

`set_inst_override_by_type` 是组件提供的方法，这里假设在 test 中调用。它把相对路径 `env.o_agt.mon` 接到 test 的全名后，得到 `uvm_test_top.env.o_agt.mon`。输入端的 `env.i_agt.mon` 不会命中这条规则。

**按注册名替换整个类型**

```systemverilog
set_type_override("my_monitor", "new_monitor");
```

**按注册名替换指定实例**

```systemverilog
set_inst_override(
    "env.o_agt.mon",
    "my_monitor",
    "new_monitor"
);
```

类型名写成字符串时，拼错一个字母也可能要到仿真时才发现。源码中使用类型句柄可以让编译器帮忙检查。若想在同一个仿真程序上试两种设置，也能从命令行传入注册名。

替换所有 `my_monitor` 时使用下面的参数。

```text
+uvm_set_type_override=my_monitor,new_monitor
```

只换输出端时，命令行要给出完整实例路径。

```text
+uvm_set_inst_override=my_monitor,new_monitor,uvm_test_top.env.o_agt.mon
```

当类型替换和实例替换同时命中时，先使用实例替换。多个实例规则都能匹配时，按登记顺序取第一个匹配项。假如要单独替换 `env.o_agt.mon`，又想给其余 monitor 一条通配规则，就把这条具体路径放在通配规则之前。

---

### 8.2.3 复杂的重载

**连续重载**

```systemverilog
set_type_override_by_type(
    bird::get_type(),
    parrot::get_type()
);
set_type_override_by_type(
    parrot::get_type(),
    big_parrot::get_type()
);
```

```text
bird -> parrot -> big_parrot
```

工厂先把 `bird` 换成 `parrot`，再沿着第二条规则找到 `big_parrot`。最终创建的对象仍需能赋给 `bird` 句柄。

**替换已有 override**

```systemverilog
set_type_override_by_type(
    bird::get_type(),
    parrot::get_type()
);
set_type_override_by_type(
    bird::get_type(),
    sparrow::get_type(),
    1                    // replace=1：替换之前 bird 的 override
);
```

这次两条规则申请替换的都是 `bird`，第二条的 `replace` 为 1，后面的设置就会覆盖前面的设置。

```text
bird -> sparrow
```

若把 `replace` 改成 0，原来那条 `bird → parrot` 会保留下来。如果又把 `parrot` 换回 `bird`，就形成了循环，工厂会报告错误。

---

### 8.2.4 factory机制的调试

先拿到 factory 句柄，再分别传入父路径和实例名。假设要检查 `uvm_test_top.env.o_agt.mon`，父路径就写到 `o_agt`。如果第二个参数已经写到 `mon`，第三个参数又给 `"mon"`，查找的就成了 `mon.mon`。

```systemverilog
uvm_factory factory;
factory = uvm_factory::get();
```

**按类型检查**

```systemverilog
factory.debug_create_by_type(
    my_monitor::get_type(),
    "uvm_test_top.env.o_agt",
    "mon"
);
```

手头只有日志里的类型名时，也可以按名字检查。

```systemverilog
factory.debug_create_by_name(
    "my_monitor",
    "uvm_test_top.env.o_agt",
    "mon"
);
```

这两个 `debug_create_*` 接口显示给定类型和实例路径会匹配哪条 override，便于检查替换规则。

**打印 factory 配置**

```systemverilog
factory.print();
```

查看输出里的实例替换和类型替换两张表。类型替换只看申请类型和替代类型。实例替换还要对照 `Instance Path`，特别是中间是否少写了一层 agent。

**打印 UVM 拓扑**

```systemverilog
function void base_test::end_of_elaboration_phase(uvm_phase phase);
    super.end_of_elaboration_phase(phase);
    uvm_top.print_topology();
endfunction
```

factory 表说明“应该创建什么”，topology 说明“实际建出了什么 component”。
object 不在 component topology 中，需要通过类型名或对象打印确认。

遇到“规则查得到，创建出来仍然是旧类型”时，重点看创建时刻。比如 `base_test::build_phase` 里已经创建了 env，子类在 `super.build_phase` 之后才设置 env 的 override，就不会改变刚刚建好的 env。若要替换的只是 env 下尚未创建的 monitor，这个时刻仍然来得及。

---

## 8.3 常用的重载

### 8.3.1 重载transaction

先让 sequence 连发十包，报文都交给工厂创建。

```systemverilog
class normal_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "normal_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(normal_sequence)
    virtual task body();
        repeat (10) begin
            // 必须由 factory 创建，transaction override 才会生效。
            `uvm_do(req)
        end
    endtask
endclass
```

8.1.2 节已经定义了 `crc_err_transaction`，它用同名约束把 CRC 注错开关固定为 1。假设驱动端按这个开关决定是否破坏校验，在 test 里换掉事务类型就能沿用上面的发包循环。

```systemverilog
function void crc_test::build_phase(uvm_phase phase);
    super.build_phase(phase);
    set_type_override_by_type(
        my_transaction::get_type(),
        crc_err_transaction::get_type()
    );
endfunction
```

这条规则会影响后续所有匹配的 `my_transaction` 创建请求，连 monitor 创建的接收对象也可能变成 `crc_err_transaction`。不过约束只在随机化时起作用，接收端直接从引脚填值，不会仅仅因为类型变了就改写收到的 CRC。

如果只想在一个发包序列中注入错误，可以缩小实例路径范围，也可以像下一节一样替换发包序列。

---

### 8.3.2 重载sequence

换一种测试要求。现在每轮要发几包也会变化，可以把每轮的发送动作放进子序列，让父序列只管重复的次数。

```systemverilog
class case_sequence extends uvm_sequence #(my_transaction);
    function new(string name = "case_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(case_sequence)
    virtual task body();
        normal_sequence nseq;
        repeat (10)
            `uvm_do(nseq)
    endtask
endclass
```

用下面这条子序列替换 `normal_sequence`。它每次只发一个错包。

```systemverilog
class abnormal_sequence extends normal_sequence;
    function new(string name = "abnormal_sequence");
        super.new(name);
    endfunction
    `uvm_object_utils(abnormal_sequence)
    virtual task body();
        `uvm_create(req)
        req.default_cons.constraint_mode(0);
        `uvm_rand_send_with(req, {
            crc_err == 1;
            sfd_err == 0;
            pre_err == 0;
        })
    endtask
endclass
```

在 test 里登记替换规则。

```systemverilog
set_type_override_by_type(
    normal_sequence::get_type(),
    abnormal_sequence::get_type()
);
```

这里父 sequence 重复启动十次子 sequence。原来每次子序列发十包，总共 100 包。替换后每次只发一包，变成十包。若本意只改 CRC，还得让新的 `body` 保留原来的循环次数。

---

### 8.3.3 重载component

如果要在校验已经算好、驱动器正准备送上接口的时候翻转一位，可以换掉 driver。这里假设 `drive_one_pkt` 直接发送传入的 CRC，不会重新计算。

```systemverilog
class crc_driver extends my_driver;
    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
    `uvm_component_utils(crc_driver)
    virtual function void inject_crc_err(my_transaction tr);
        // 故意破坏已经计算好的 CRC。
        tr.crc ^= 32'h1;
    endfunction
    virtual task main_phase(uvm_phase phase);
        forever begin
            seq_item_port.get_next_item(req);
            inject_crc_err(req);
            drive_one_pkt(req);
            seq_item_port.item_done();
        end
    endtask
endclass
```

下面的规则会影响所有经过工厂创建的 `my_driver`。

```systemverilog
set_type_override_by_type(
    my_driver::get_type(),
    crc_driver::get_type()
);
```

如果输入侧和输出侧都有同类型的 driver，只想改一路时，就用前面的实例替换。类似地，参考模型也能把公共的报文解析留在父类里，只为需要不同处理的测试派生子类。

```systemverilog
set_type_override_by_type(
    normal_model::get_type(),
    crc_error_model::get_type()
);
```

---

### 8.3.4 重载driver以实现所有的测试用例

当然也可以把每一种用例写成一个新的 driver，再按测试替换。这样做的代价是，一旦发包时序改变，就得核对每个版本的驱动逻辑。

比如“先发两包正确的，再发一包坏的”，变化的是发送顺序，写成 sequence 很合适。若想让 `valid` 故意提早一拍撤销，变化的是接口时序，这时替换 driver 才能直接触及要改的地方。

| 变化位置 | 首选机制 |
|----------|----------|
| item 字段和约束 | transaction override |
| transaction 发送流程 | sequence override |
| 多接口系统流程 | virtual sequence |
| 引脚级异常或协议驱动 | driver override |
| 比较或预测算法 | model/scoreboard override |

---

## 8.4 factory机制的实现

### 8.4.1 创建一个类的实例的方法

已经知道具体类型 `A` 时，最直接的写法是调用构造函数。

```systemverilog
A a;
a = new();
```

再把类型变成参数。`holder#(bird)` 里创建的是 `bird`，`holder#(parrot)` 里创建的就是 `parrot`。

```systemverilog
class holder #(type T = bird);
    T item;
    function new();
        item = new();
    endfunction
endclass
```

这两种方式在编译时已经知道要调用哪个构造函数。若运行时才从命令行读到字符串 `"parrot"`，怎样让这个字符串找到对应的构造函数？

---

### 8.4.2 根据字符串来创建一个类

可以在编译时为每个类型准备一个会创建它的对象，叫作类型代理。下面只写出代理负责创建普通对象的部分。

```systemverilog
class registry #(type T = bird, string Tname = "");
    string name = Tname;
    virtual function uvm_object create_object(string inst_name);
        T obj;
        obj = new(inst_name);
        return obj;
    endfunction
endclass
```

登记时把名字和类型代理配成一对。普通对象和组件的构造参数不同，UVM 为它们准备了不同的代理。

```text
"my_transaction" -> uvm_object_registry    #(my_transaction, "my_transaction")
"my_driver"      -> uvm_component_registry #(my_driver, "my_driver")
```

类中的 `uvm_object_utils` 宏给出了 `type_id`、`get_type()` 和 `get_type_name()` 等定义。运行时，工厂查到与注册名对应的代理，再按替换规则找到最终类型，交给它调用具体构造函数。这样从命令行读到的 `"parrot"` 就能指向一个真正会创建鹦鹉的对象。

---

### 8.4.3 用factory机制创建实例的接口

先看对象的两种创建方式。这里沿用前面取得的 `factory` 句柄，下面两次调用任选一种。底层接口返回基类句柄，使用具体字段之前还要检查类型。

```systemverilog
uvm_object raw_obj;
my_transaction tr;
raw_obj = factory.create_object_by_name("my_transaction", "", "tr");
// 也可以用类型代理创建
// raw_obj = factory.create_object_by_type(my_transaction::get_type(), "", "tr");
if (raw_obj == null || !$cast(tr, raw_obj))
    `uvm_fatal("FACTORY", "cannot create my_transaction")
```

日常使用 `type_id::create`，类型转换由代理完成。

```systemverilog
tr = my_transaction::type_id::create("tr");
```

**按名字创建组件**

```systemverilog
uvm_component raw_comp;
my_scoreboard scb;
raw_comp = factory.create_component_by_name(
    "my_scoreboard",
    get_full_name(),
    "scb",
    this
);
if (raw_comp == null || !$cast(scb, raw_comp))
    `uvm_fatal("FACTORY", "component cast failed")
```

**按类型创建组件**

```systemverilog
uvm_component raw_comp;
my_scoreboard scb;
raw_comp = factory.create_component_by_type(
    my_scoreboard::get_type(),
    get_full_name(),
    "scb",
    this
);
if (raw_comp == null || !$cast(scb, raw_comp))
    `uvm_fatal("FACTORY", "component cast failed")
```

把同一个 scoreboard 挂到当前组件下，常用的写法如下。

```systemverilog
scb = my_scoreboard::type_id::create("scb", this);
```

父组件通常在自己的 `build_phase` 中创建子组件。等到连接完成以后才创建，它就错过了前面的构建和连接。

**四种底层接口对比**

| 接口 | 目标 | 标识方式 | 关键附加参数 |
|------|------|----------|--------------|
| `create_object_by_name` | object | 字符串 | path、name |
| `create_object_by_type` | object | wrapper | path、name |
| `create_component_by_name` | component | 字符串 | path、name、parent |
| `create_component_by_type` | component | wrapper | path、name、parent |

---

### 8.4.4 factory机制的本质

对照两条创建路径，差别出现在调用构造函数之前。

```text
直接创建     bird 句柄 → new() → bird
工厂创建     请求 bird → 检查实例路径和类型替换 → parrot 的代理 → new() → parrot
```

回到开头的例子。factory 决定的是创建 bird 还是 parrot，虚方法决定的是 `b_ptr.hungry()` 最终调用谁。即使 factory 成功创建了 parrot，通过 bird 句柄调用没有声明为虚方法的 `hungry2`，结果仍然是 bird 的版本。
