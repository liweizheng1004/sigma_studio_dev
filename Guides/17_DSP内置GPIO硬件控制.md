# 使用DSP内置GPIO进行硬件控制—DIY音频功放（129）

> - **原视频链接**：[使用DSP内置GPIO进行硬件控制—DIY音频功放（129）](https://www.bilibili.com/video/BV1h1sFezEg7)（BV1h1sFezEg7）
> - **UP 主**：废土科学实验室（主讲：小梦老师）
> - **发布时间**：2024-08-24
> - **视频时长**：13:16（796 秒）
> - **系列期数**：自己动手 DIY 音频功放系列之（129）—— Sigma DSP（17）
> - **视频数据**：播放 1,890 / 点赞 44 / 投币 19 / 收藏 48 / 评论 34（截至抓取时）
> - **视频简介**：介绍不使用单片机，仅使用 Sigma DSP 内置 GPIO + 控件进行硬件控制。ADI 应用笔记：AN-951《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》。SigmaDSP 系列多款器件均内置通用输入/输出（GPIO）引脚，这些引脚可与外部硬件元件（如：LED、按钮或旋转编码器）连接。
> - **标签**：制作、DIY、音频、教程、硬件、功放、电子制作、音响、DSP、科技猎手2024第2季、赛博星人挑战赛

---

## 一、核心摘要

1. **免单片机实现功放硬件控制**：对于常规的音量调节、静音、EQ/滤波器切换、多路选择、LED 指示等非复杂逻辑需求，无需外接 MCU，仅依靠 SigmaDSP 内置的 GPIO 引脚配合 SigmaStudio 图形化控件即可完成。
2. **两大核心控件分类**：SigmaStudio 中主要使用 `IO → GPIO`（通用输入/输出、辅助 ADC 输入、`Interface Read/Write` 状态读写）和 `GPIO Conditioning`（按键消抖与逻辑、音量控制、旋转编码器等调理模块）两大类控件。
3. **官方权威参考文档 AN-951**：本集重点推荐 ADI 官方应用笔记 **AN-951**（《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》），涵盖瞬时按钮、单极开关、旋转编码器、电位器、LED 等硬件接口接法及 8 个经典软件示例。
4. **实操简化方案（`Rotary Volume`）**：以 ADAU1701 为例，AN-951 中的旧式旋转编码器音量控制需要 `RotEnc` + `UpDownLUT` + `SW vol` 三个模块串联；而在新版 SigmaStudio 中可直接使用集成的 `Rotary Volume` 单模块，内置查找表与 `SW Slew Rate` 平滑速率设置，连线更简洁。
5. **关键工程注意事项**：实操中 `Table Editor` 数值代表**线性增益倍数**而非直接的刻度或 dB 数（演示值 `9.0 / 9.5 / 10` 仅作操作展示）；且 `Interface Read/Write` 若要实现**断电记忆**，必须配合 ADAU1701 的外部 Self-Boot EEPROM 与 Writeback（WB）硬件机制。

---

## 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| 00:00 - 02:38 | 开场与选题背景 | 回应观众关于“如何用单片机调节 EQ”的留言，澄清无需单片机也能用 SigmaDSP 内置 GPIO 实现常见功放控制，避免误导观众 |
| 02:38 - 03:20 | 主要内容概览 | 介绍本期四部分内容：控件、内置 GPIO、ADI 应用笔记、实操（定位为入门概览，不展开底层细节） |
| 03:20 - 05:16 | 控制控件介绍 | 讲解 SigmaStudio `TreeToolBox` 中的 `GPIO Conditioning` 和 `IO → GPIO` 两大类控件，重点说明 `Interface Read` 与 `Interface Write` 的状态读写用途 |
| 05:16 - 05:47 | 内置 GPIO 与引脚 | 以 ADAU1701 为例，展示 48 脚封装中 12 个通用/多功能引脚 `MP0`~`MP11` 及软件 GPIO 配置界面 |
| 05:47 - 06:38 | 推荐 AN-951 文档 | 介绍 ADI 官方应用笔记 **AN-951** 的标题、定位与获取途径（ADI 官网检索编号） |
| 06:38 - 09:20 | AN-951 目录与示例图 | 导读 AN-951 硬件接口与软件示例目录（第 3~14 页）；逐模块剖析旋转编码器音量控制经典示例图（含音频流、控制流与接口读写流） |
| 09:20 - 10:15 | 实操：硬件与控件树 | 在 SigmaStudio `Hardware Configuration` 查看 `GPIO` 寄存器设置面板，切至 `Schematic` 展开 `GPIO Conditioning` 与 `IO` 控件树 |
| 10:15 - 12:55 | 实操：搭建 `Rotary Volume` | 拖入 `Input1`、`Output1 (DAC0)`、2 个 `GPI`、`Rotary Volume`、`Interface Read/Write`；演示打开 `Table Editor` 并完成全部连线 |
| 12:55 - 13:16 | 总结与结语 | 提示如需精确计算 dB 增益可查阅 AN-951 表格说明；鼓励观众留言反馈是否需要继续出深入教程 |

---

## 三、背景与选型思路：何时无需单片机

本集源于 UP 主对评论区读者提问的反思：此前有读者询问“如何用单片机控制 SigmaStudio 中的 EQ 调节”，UP 主给出方案后担心造成误导——读者可能误以为**必须**加一块 MCU 才能脱离 PC 调试软件去控制功放。

- **无需单片机的场景（纯 DSP 内置 GPIO + 控件）**：
  - 旋钮/编码器/按键调节音量、静音
  - 模拟电位器（通过辅助 ADC）控制音量、高低音或振荡器/多路复用器
  - 按键切换预设 EQ / 滤波器组或多路输入/输出通道
  - 驱动外部 LED 做状态指示或闪烁
- **需要单片机的场景**：
  - 控制逻辑非常复杂（如多级菜单、OLED/LCD 屏幕显示、红外遥控解码、与蓝牙/Wi-Fi 协议栈深度联动、复杂上位机通信等）

---

## 四、SigmaStudio 内置 GPIO 控件体系

在 SigmaStudio 左侧 `TreeToolBox` 中，与硬件控制直接相关的模块主要分布在 `GPIO Conditioning` 和 `IO → GPIO` 两个分支下：

```text
├── GPIO Conditioning
│   ├── PushButton
│   │   ├── Toggle OnOff          # 按键自锁/翻转开关
│   │   ├── Index Counter         # 按键索引计数器（多档切换常用）
│   │   ├── Push & Hold           # 按住保持/长按触发
│   │   └── Up & Down             # 加/减计数控制
│   ├── Volume Control
│   │   ├── Push Button           # 按键音量控制
│   │   └── Rotary
│   │       └── Rotary Volume     # 旋转编码器音量控制（本集实操所用）
│   ├── Rotary Encoder            # 旋转编码器解码
│   ├── Software Debounce         # 软件消抖
│   └── Unclassified              # 未分类扩展控件
└── IO
    ├── GPIO
    │   ├── Input
    │   │   ├── General Purpose Input   # 通用数字输入（读取按键/开关等）
    │   │   ├── Interface Read          # 接口寄存器读取（开机恢复设置）
    │   │   └── Auxiliary ADC Input     # 辅助 ADC 输入（读取模拟电位器）
    │   └── Output
    │       ├── General Purpose Output  # 通用数字输出（驱动 LED 等）
    │       └── Interface Write         # 接口寄存器写入（保存当前设置）
    ├── Input                     # 音频输入（ADC / 数字串口）
    └── Output                    # 音频输出（DAC / 数字串口）
```

### `IO → GPIO` 核心控件说明

| 分类 | 控件名称 | 作用说明 | 典型外设 |
| :--- | :--- | :--- | :--- |
| Input | `General Purpose Input` | 将芯片 `MPx` 数字输入电平送入算法流 | 机械按键、单极开关、旋转编码器 A/B 相 |
| Input | `Interface Read` | 从芯片内部 `Interface Register`（如 `INTFACE_0`）读出已保存的控制状态/档位索引 | 配合 `Rotary Volume` / `UpDownLUT` 使用 |
| Input | `Auxiliary ADC Input` | 读取芯片复用引脚的辅助 ADC 模拟电压（UP 主口述简称“AD”） | 线性/模拟电位器 |
| Output | `General Purpose Output` | 将算法流逻辑电平输出至 `MPx` 引脚 | 状态指示 LED 等外部电路 |
| Output | `Interface Write` | 将当前档位索引/控制值写入 `Interface Register`（如 `INTFACE_0`） | 配合 `Interface Read` 与自启动回写使用 |

> **关于 `Interface Read/Write` 掉电记忆的补充说明**：UP 主口述时将其简化表述为“把音量数值存在芯片里，下次开机再读出来”。在工程实现上，`Interface Register` 本身属于芯片内部的易失寄存器；在 ADAU1701 上若要实现**断电不丢失、下次上电自动恢复**，需要配合外部 **Self-Boot EEPROM** 以及 **Writeback（回写）硬件机制**（利用第 20 脚 `ADDR1/CDATA/WB` 在掉电检测触发时将 `Interface Register` 内容回写到 EEPROM，上电自启动后再加载）。若仅连线这两个模块而无 EEPROM 回写硬件，则只在通电运行期间维持寄存器值。

---

## 五、ADAU1701 内置 GPIO 引脚与寄存器配置

本集课件及实操演示均以 **ADAU1701**（`Type: DSPSigma100`，48 引脚 LQFP 封装，顶部视图）为例，其内置 **12 个多功能通用引脚（`MP0` ~ `MP11`）**。

### ADAU1701 的 `MP0` ~ `MP11` 引脚分布

| 封装位置 | 引脚号 | 引脚名称 | 说明 |
| :--- | :---: | :--- | :--- |
| 左侧（Pins 1-12） | 8 | `MP4` | 多功能 GPIO |
| 左侧（Pins 1-12） | 9 | `MP5` | 多功能 GPIO |
| 左侧（Pins 1-12） | 10 | `MP1` | 多功能 GPIO（实操 `GPIO_1` 对应） |
| 左侧（Pins 1-12） | 11 | `MP0` | 多功能 GPIO（实操 `GPIO_0` 对应） |
| 底侧（Pins 13-24） | 14 | `MP7` | 多功能 GPIO |
| 底侧（Pins 13-24） | 15 | `MP6` | 多功能 GPIO |
| 底侧（Pins 13-24） | 16 | `MP10` | 多功能 GPIO |
| 底侧（Pins 13-24） | 19 | `MP11` | 多功能 GPIO |
| 右侧（Pins 25-36） | 26 | `MP9` | 多功能 GPIO |
| 右侧（Pins 25-36） | 27 | `MP8` | 多功能 GPIO |
| 右侧（Pins 25-36） | 28 | `MP3` | 多功能 GPIO |
| 右侧（Pins 25-36） | 29 | `MP2` | 多功能 GPIO |

> 注：底侧 Pin 20 为 `ADDR1/CDATA/WB`，在自启动写回模式下与 EEPROM 回写功能相关。

### `Hardware Configuration → IC 1 - 170x\140x Register Control` 配置要点

在 SigmaStudio 中使用任意 `MPx` 引脚前，需先在 `Hardware Configuration` 页面的 `GPIO` 面板完成引脚功能分配：

- **顶部选项**：
  - `Forced By SPI`：复选框（默认未勾选），勾选后引脚状态由 SPI/I²C 寄存器强制控制而非算法流。
  - `Debounce`：硬件消抖时间下拉框，画面默认 **`20ms`**。
- **引脚列表（`MP0` ~ `MP11`）**：
  - `Pin`：引脚名 `MP0` ~ `MP11`。
  - `Value`：当前电平状态（默认显示 `Low`）。
  - `Direction`：方向与复用模式下拉框，默认均为 **`Input GPIO Debounce`**（可按需改为输出、辅助 ADC、无消抖输入等）。
  - `Inv`：反相复选框（默认未勾选），用于反转输入/输出高低电平逻辑。
- **画面可见其他参考信息**：
  - 采样率工具栏：`48 kHz`
  - `Program Length`：`1x (1024 Instructions)`，`RAM Modulo`：`8`
  - `Serial Input`：`I2S`；`Serial Output 1 (channels 0-7)`：`LRCLK`、`24 bits`、`delay by 1`
  - 寄存器速览表可见地址：`GpioAll` = `2056`（0x0808）、`Core` = `2076`、`RAM` = `2077`、`SerialOut1` = `2078`、`SerialInput` = `2079`
  - `Interface Register` 独立配置卡片位于 `DSP Core` 下方偏右位置（可见 `Force By SPI` 复选框与 `Reg0`）。

---

## 六、ADI 官方应用笔记 AN-951 导读与示例对比

### 6.1 AN-951 基本信息与完整目录

- **文档编号**：Analog Devices **AN-951**
- **中文标题**：《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》
- **获取方式**：在 ADI 官网搜索 `AN-951` 即可下载。

| 章节 | 子项 | 页码 |
| :--- | :--- | :---: |
| **硬件接口** | 瞬时按钮输入 | 3 |
| | 单极开关输入 | 3 |
| | 旋转编码器输入 | 3 |
| | 电位器输入 | 3 |
| | LED 输出 | 3 |
| **在 SigmaStudio 项目中使用 GPIO** | 在 SigmaStudio 寄存器窗口中设置 GPIO 引脚 | 4 |
| **软件中 GPIO 的示例** | 按钮音量控制—音量增大/音量减小/静音 | 8 |
| | 旋转编码器音量控制 | 10 |
| | 按钮控制的多路输出选择器 | 11 |
| | 按钮控制的滤波器（含 EQ 预设切换思路） | 12 |
| | 辅助 ADC 音量控制 | 13 |
| | 辅助 ADC 电压控制振荡器 | 13 |
| | 辅助 ADC 转换多路复用器 | 14 |
| | 闪烁 LED | 14 |

> **UP 主提示**：此前回答观众“如何控制 EQ”时提到的方案——设置多组滤波器并在查找表 `Table` 中配置对应索引，通过按键或旋钮切换不同滤波器设置——其思路即源自 AN-951 第 12 页「按钮控制的滤波器」示例。

### 6.2 AN-951 经典示例：旋转编码器音量控制（三模块架构）

PPT 下方展示的 AN-951 经典示意图将信号分为**控制输入流**、**状态读写流**与**音频流**三部分：

```mermaid
flowchart LR
    GPI1["GPI1 (GPIO_0 / A相)"] --> RotEnc["RotEnc 1 (旋转编码器, 20)"]
    GPI2["GPI2 (GPIO_1 / B相)"] --> RotEnc
    RotEnc -->|"左/右转脉冲"| LUT["UpDownLUT 1 (33项 Table)"]
    IFRead["Interface Read1 (INTFACE_0)"] --> LUT
    LUT --> IFWrite["Interface Write1 (INTFACE_0)"]
    LUT -->|"增益控制值"| SWVol["SW vol 1 (Single slew ext vol, Rate=12)"]
    In1["Input1 (勾选通道 1)"] --> SWVol
    SWVol --> Out1["Output1 (DAC0)"]
    SWVol --> Out2["Output2 (DAC1)"]
```

*(注：画面截图中 `Input1` 勾选了通道 `1`，而 `GPI1`/`GPI2` 下方标签因裁剪显示为 `Purpose Input`，完整名称为 `General Purpose Input`。)*

### 6.3 经典示例 vs 新版 `Rotary Volume` 实操对比

| 对比维度 | AN-951 旧示例 | 本集实操方案 |
| :--- | :--- | :--- |
| 核心模块数量 | 3 个（`RotEnc 1` + `UpDownLUT 1` + `SW vol 1`） | **1 个**（`Rotary Volume` / `RotVol1`） |
| 控件路径 | 编码器、查表计数、外部音量分开拖入 | `GPIO Conditioning → Volume Control → Rotary → Rotary Volume` |
| 查找表 (`Table`) | 位于 `UpDownLUT 1` 中（默认 `33` 项） | 直接内置于 `Rotary Volume` 中（默认 `33` 项） |
| 平滑速率 (`SW Slew Rate`) | 位于 `SW vol 1` 中（`12`） | 直接内置于 `Rotary Volume` 中（`12`） |
| 演示音频声道 | 1 路输入（通道 `1`）→ 2 路输出（`DAC0`、`DAC1`） | 1 路输入（通道 `0`）→ 1 路输出（`DAC0`） |

---

## 七、SigmaStudio 实操：`Rotary Volume` 音量控制搭建

### 7.1 搭建步骤

1. **硬件配置确认**：在 `Hardware Configuration` 中确认使用 `IC 1`（`ADAU1701` / `DSPSigma100`），且所需 `MP0`、`MP1` 引脚在 `GPIO` 窗口中处于 `Input GPIO Debounce` 模式（默认消抖 `20ms`）。
2. **拖入音频 I/O 模块**：
   - 从 `IO → Input` 拖出 `Input1`，仅勾选通道 `0` 作为单路演示输入；
   - 从 `IO → Output` 拖出 `Output1`，下拉框默认为 `DAC0`。
3. **拖入 GPIO 与接口读写模块**：
   - 从 `IO → GPIO → Input` 拖出两个 `General Purpose Input`：`GPI1`（`GPIO_0`）和 `GPI2`（`GPIO_1`）；
   - 拖出一个 `Interface Read`（`Interface Read1`，默认 `INTFACE_0`）；
   - 从 `IO → GPIO → Output` 拖出一个 `Interface Write`（`Interface Write1`，默认 `INTFACE_0`）。
4. **拖入核心控制模块并配置查找表**：
   - 从 `GPIO Conditioning → Volume Control → Rotary` 拖出 `Rotary Volume`（`RotVol1`）；
   - 控件默认参数：顶部框 `20`、档位数 `33`、带 `Table` 按钮、底部 `SW Slew Rate` 为 `12`；
   - 点击 `Table` 打开 `Table Editor`，表格包含第 `1` ~ `33` 行（默认所有行数值均为 `1`）。UP 主在此演示了如何编辑步进值（修改了第 `31`、`32`、`33` 行为 `9.0`、`9.5`、`10`，实际工程请参见第八节勘误/计算公式）。
5. **完成连线**：

```mermaid
flowchart LR
    GPI1["GPI1 (GPIO_0)"] -->|"控制端口1 (橙)"| RV["RotVol1 (Rotary Volume: 20 / 33 / SW Slew Rate 12)"]
    GPI2["GPI2 (GPIO_1)"] -->|"控制端口2 (橙)"| RV
    IFR["Interface Read1 (INTFACE_0)"] -->|"控制端口3 (橙)"| RV
    IN1["Input1 (仅勾选通道 0)"] -->|"音频输入 (绿)"| RV
    RV -->|"状态输出 (橙)"| IFW["Interface Write1 (INTFACE_0)"]
    RV -->|"音频输出 (绿)"| OUT1["Output1 (DAC0)"]
```

### 7.2 工程资源面板参考（`Resources` - `IC 1`）

| 指标 | 空工程（仅加载 `ADAU1701`） | 实操连线完成后 |
| :--- | :---: | :---: |
| `Type` | `DSPSigma100` | `DSPSigma100` |
| `AvailableDataMem` / `MaxDataMem` | `2000` / `2000` | `2000` / `2000` |
| `MaxParameterMem` | `1024` | `1024` |
| `MaxProgramMem` | `1024` | `1024` |
| `HWInputs` | `10` | `0`（注：画面显示随拖入/未编译刷新前状态） |
| `HWOutputs` | `12` | `11`（占用了 `DAC0`） |

*(注：本集仅为概念演示与连线展示，未执行 `Link Compile Download` 编译下载及实物测试。)*

---

## 八、实用技巧、易错点与勘误说明

1. **`Table Editor` 数值含义勘误（重要）**：
   - **画面与口述记录**：UP 主演示时将第 31、32、33 行改为了 `9.0`、`9.5`、`10`（同时第 1~30 行仍为默认的 `1`），口头举例称“比如设置 1 到 10，每拧一下从 9.0 变 9.5 或 8.5”。
   - **实际工程含义**：在 SigmaStudio 的 `Rotary Volume` / `UpDownLUT` + `SW vol` 表格中，填入的值通常为**线性增益系数（linear gain factor）**而非刻度编号或 dB 值——默认值 **`1` 代表 `0 dB`（直通不衰减）**，`0` 代表静音，`0.5` 约 `-6 dB`。如果填入 `10`，相当于约 **+20 dB 的数字放大**，极易造成严重削波失真！
   - **换算公式**：按目标分贝值 $G_{\text{dB}}$ 计算表格数值应使用：
     $$\text{Gain} = 10^{G_{\text{dB}} / 20}$$
     （正如 UP 主在结尾补充提醒：如果要精确计算多少 dB 的增益，请查阅 AN-951 文档中的表格计算说明。）
2. **「按键」与「旋转编码器」口述区分**：
   - UP 主在讲解 `GPI1`/`GPI2` 连线时多次口述“接外部按键”，但实际上 **`RotEnc 1` 与 `Rotary Volume` 对应的是正交旋转编码器（如 EC11 的 A/B 相脉冲输出）**。
   - 若外部硬件只是**两个普通点动按钮（音量+ / 音量-）**，应选用 `GPIO Conditioning → Volume Control → Push Button` 或 `GPIO Conditioning → PushButton → Up & Down` 控件，而不是直接套用 `Rotary Volume`。
3. **断电保存的硬件前提**：
   - 单靠 `Interface Read` / `Interface Write` 不能凭空让 ADAU1701 在断电后记住音量；必须在硬件上配备 **Self-Boot EEPROM** 并按手册实现 **Writeback（回写）触发电路**（联动 Pin 20 `ADDR1/CDATA/WB`），掉电时才可将接口寄存器写回 EEPROM。
4. **未演示编译与引脚方向切换**：
   - 演示结束前未展示将工程编译下载至开发板实测；实际使用若引入 LED 输出（`General Purpose Output`）或电位器（`Auxiliary ADC Input`），务必记得回到 `Hardware Configuration → GPIO` 将对应 `MPx` 引脚的 `Direction` 从默认的 `Input GPIO Debounce` 改为对应模式。
5. **合理利用 `AN-951`**：
   - 本集是概览引导性质，AN-951 的 3~14 页还包含电位器防抖、LED 驱动电阻接法、按键切多路复用器与滤波器等完整电路和流程，非常适合作为手册随时查阅。

---

## 九、评论区补充信息

1. **电位器调节高中低音（EQ/音调）**：
   - `@someone-_-` 提问能否通过电位器调节高中低音。
   - **UP 主回复**：SigmaStudio 内有软件分频器控件，先分出高中低音三段后，再各自接上旋钮（电位器→辅助 ADC）与音量控制模块即可。
2. **自锁机械按钮如何设置**：
   - `@尽头向左` 提问若使用自锁机械按钮应如何设置。
   - **UP 主回复**：在 `GPIO Conditioning` 分类里有按键相关控件，可设置 `hold` 时间、重复次数、按下等信号。*(编者注：若为单极自锁开关 SPST 保持高低电平，也可直接用 `General Purpose Input` 读取其电平状态；`Toggle OnOff` / `Push & Hold` 等多用于点动轻触按键。)*
3. **ADC 输入底噪排查建议**：
   - `@转眼已变一大叔` 反映 ADC 输入引脚悬空也有底噪。
   - **UP 主回复**：底噪原因复杂无法一言断定，但至少**不要让 ADC 引脚悬空**，可接音源（不播放）或直接接地测试。
4. **必须使用单片机时的后续计划**：
   - `@终归__` 提问功放无增益引脚且找不到双联数字电位器、必须用单片机控音量时该怎么办。
   - **UP 主回复**：可先看本集评估免单片机方案是否够用；若控制逻辑较复杂确实需要 MCU，后续计划单独出视频讲解。
5. **汽车 DSP 上位机控制原理（热心读者补充）**：
   - `@空军大师ZC` 询问汽车 DSP 调音软件如何用电脑控制 DSP（UP 主表示无资料不了解）。
   - `@marcolee1989` 补充：一般采用上位机控制下位机的方式——上位机根据 UI 设置生成对应的 **I²C 控制指令**，通过仿真器的 I²C 总线下发到下位机 DSP 中。
6. **其他待讨论/未解决提问**：
   - `@Iconi-` 询问如何在 SigmaStudio 软件里用按键控制显示 3 个 FIR 滤波器的曲线（UP 主追问是否指在软件界面显示，尚待后续解答）。
   - `@仙剑信仰QQ` 反馈参照教程搭建的高通 5125 蓝牙模块 + STA350BW 数字功放模块暂无声音输出，准备继续排查。
   - `@阿铴` 询问能否出 STM32 读取 SigmaStudio 导出文件并写对应寄存器的教程；UP 主表示可能不太打算涉及这方面。
