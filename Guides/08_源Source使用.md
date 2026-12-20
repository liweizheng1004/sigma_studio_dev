# Sigma Studio音频软件_源（Source）使用—DIY音频功放（116）

> - **原视频链接**：[Sigma Studio音频软件_源（Source）使用—DIY音频功放（116）](https://www.bilibili.com/video/BV1Tu4y1W7xm)（`BV1Tu4y1W7xm`）
> - **UP 主**：废土科学实验室（主讲：小梦 / 水印：`Wasteland Science Lab` / `WSL`）
> - **发布时间**：2023-10-21
> - **视频时长**：10 分 50 秒（650 秒）
> - **系列期数**：自己动手 DIY 音频功放系列之（116）—— Sigma DSP（8）
> - **视频简介**：介绍软件工具里面的信号源（Source）大类里面有哪些工具，常用工具的演示。
> - **视频标签**：`软件`、`音频`、`DIY`、`音频DSP`、`Sigma DSP`、`耳放`、`功放`、`放大器`、`数字功放`、`一学就会的技能点`、`新手老师进化论`
> - **数据快照**：播放 1,443 ｜ 点赞 38 ｜ 投币 18 ｜ 收藏 11 ｜ 分享 4 ｜ 弹幕 0 ｜ 评论 0

---

## 一、核心摘要

1. **按大类梳理 SigmaStudio 工具库**：针对 SigmaStudio 工具栏模块繁多、无法逐一演示的情况，UP 主采用“先分类总览、再挑常用模块实操演示”的思路，本集聚焦 **Sources（信号源）** 大类，覆盖其全部 9 个子分类。
2. **明确最核心常用子类**：`Oscillators`（振荡器，包含正弦波、方波、三角波、锯齿波、脉冲及 `Beep Sources` 提示音等）是日常测试与发声最常用的子类；`Linear Sweep` / `Logarithmic Sweep` 常用于扬声器扫频测量；`White Noise` 用于噪声源叠加测试。
3. **直观理解引脚颜色与受控源机制**：纯信号源模块左侧无输入端口，右侧蓝色圆点为音频输出；**橙色圆点**代表受控/控制信号引脚——如 `DC Input Entry` 输出橙色控制量接入 `VCO` 左侧橙色受控输入端，从而调节输出频率。
4. **掌握 DSP 定点格式与软件参数设置**：实操展示了 `Chime Frequency` 的时间-频率包络编辑器、`DC Input Entry` 的 **`5.23` 定点数据格式**（口述误为「5.32」，下文已勘误）、`Sine Tone` / `Square wave` 频率与开关、`Linear Sweep` 四项参数，以及使用 `Signal Merger` 合并白噪声与正弦波。
5. **演示边界清晰**：本集为纯软件功能与连线方式演示，未连接硬件板卡进行实际出声测试。

---

## 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00–00:36` | 开场与背景 | 封面引入（第 116 期 / sigma DSP(8)）；说明软件工具众多，本期讲解 `Sources` 信号源大类 |
| `00:36–00:55` | 主要内容总览 | PPT 明确本集两大板块：「分类简介」与「操作演示」 |
| `00:55–02:00` | 分类简介：`Chime` | 浏览 `Sources` 下 9 个子目录；用 $f\text{-}t$ 坐标图讲解 `Chime` 按时间改变输出频率（如 1s→1000Hz、2s→1300Hz、3s→800Hz） |
| `02:00–02:07` | 分类简介：`DC` | 介绍直流信号类 |
| `02:07–03:13` | 分类简介：`Oscillators` | 重点讲解最常用的振荡器目录：结合右侧展开图说明正弦波、脉冲、锯齿波（斜坡）、方波、三角波、`Beep Sources` 提示音等 |
| `03:13–03:56` | 分类简介：`Sweep` 扫频 | 介绍 `Linear Sweep`（线性扫频）与 `Logarithmic Sweep`（对数扫频），结合扬声器测量举例（板书 `100  50  2000`） |
| `03:56–04:01` | 分类简介：`Switch (0, 1)` | 简要说明其为开关类信号源 |
| `04:01–04:45` | 分类简介：`Voltage Controlled` | 讲解电压受控源；复习**橙色小圆点**代表受控/控制引脚，可输入控制量（如 `0.8`）调节输出频率 |
| `04:45–04:55` | 分类简介：`White Noise` | 介绍白噪声源 |
| `04:55–05:15` | 分类简介：`String Sound Synthesis` | 提及弦乐/声音合成类，UP 主表示平时较少用到 |
| `05:15–05:25` | 实操环境打开 | 切换至 SigmaStudio 空白工程（`ADAU1701`，`48 kHz`），在 `TreeToolbox` 展开 `Sources` |
| `05:25–06:58` | 实操：`Chime Frequency` | 拖入 `Chime1`，打开 `Envelope Control For Chime1` 弹窗，修改 `Maximum Time` 为 `2000 ms`，编辑时间-频率点并演示直接拖拽节点 |
| `06:58–07:19` | 实操：`DC Input Entry` | 拖入 `DC1`，强调注意 DSP 数据存储格式（画面显示 `5.23`，口述误为「5.32」），建议查阅 `ADAU1701` 手册 |
| `07:19–08:01` | 实操：`Oscillators` | 拖入 `Sine Tone`（`Tone1`）与 `Square wave`（`Square1`），说明只需填入目标频率并勾选 `on / off` |
| `08:01–08:52` | 实操：`Linear Sweep` | 展开 `Linear Sweep` 拖入 `Sweep1`，逐项说明 `Start Freq`、`Stop Freq`、`# Steps`、`# Cycles/Step` 参数；说明本集不演示硬件发声 |
| `08:52–09:33` | 实操：`VCO` 受控源 | 展开 `Voltage Controlled` 拖入 `VCO`，并与 `DC1` 的橙色输出圆点连接，演示受控输入接法 |
| `09:33–10:35` | 实操：`White Noise` 与混音 | 展开 `White Noise` 拖入 `W Noise1`，再放回 `Tone1`，从 `Mixers/Splitters` 拖出 `Signal Merger`（`Mg1`），将 `W Noise1` 接入 `Mg1` 绿色输入端并准备接入 `Tone1` |
| `10:35–10:50` | 总结与致谢 | 结束本期介绍，引导关注「废土科学实验室」后续更新 |

---

## 三、SigmaStudio 演示环境与工程概览

根据视频实操画面（`05:22`），本集演示环境参数如下：

| 项目 | 画面实测信息 |
| :--- | :--- |
| 软件名称 | `Analog Devices - SigmaStudio`（工程默认名 `[*Design 1]`，画面未标示具体小版本号） |
| 目标 DSP 芯片 | `(IC 1) ADAU1701` |
| 系统采样率 | `48 kHz` |
| 当前模式 / 缩放 | `Design Mode` / `100%` |
| 资源面板 (`IC 1`) | `Availabl...`: `2000`；输入数（标签截断 `...Inputs`）: `10`；输出数（标签截断 `...Output...`）: `12`；`MaxDataM...`: `2000`；`MaxPara...`: `1024`；`MaxProg...`: `1024`；`Type`: `DSPSigma100` |
| 硬件连接 | 本集未连接物理硬件板卡与仿真探头，仅在 `Schematic` 画布演示模块与参数 |

### 模块引脚颜色速查（本集画面实测）

| 圆点颜色 | 含义 | 本集出现的典型模块与端口 |
| :--- | :--- | :--- |
| **蓝色** | 标准音频信号输出 | `Chime1` 右端、`Tone1` 右端、`Square1` 右端、`Sweep1` 右端、`VCO` 右端、`W Noise1` 右端、`Mg1` 右端 |
| **橙色** | 控制 / 直流参数信号 | `DC1` 右端输出；`VCO` 左端受控输入；`Chime1` 左端控制输入（未接线时呈偏橙/棕红色小点） |
| **绿色** | 多路音频混合输入（合并端） | `Signal Merger`（`Mg1`）左侧两个输入端口 |

---

## 四、`Sources`（信号源）九大子类全览

本节严格依据 `TreeToolbox` → `(IC 1) ADAU1701` → `Sources` 画面展开层级整理（未在视频中展开的文件夹已标明「未展开」）：

```mermaid
flowchart LR
    S["Sources (信号源)"]
    S --> C1["Chime (提示音/变频)"]
    S --> C2["DC (直流信号)"]
    S --> C3["Oscillators (振荡器 ★最常用)"]
    S --> C4["Linear Sweep (线性扫频)"]
    S --> C5["Logarithmic Sweep (对数扫频)"]
    S --> C6["Switch (0, 1) (开关)"]
    S --> C7["Voltage Controlled (电压受控源)"]
    S --> C8["White Noise (白噪声)"]
    S --> C9["String Sound Synthesis (弦乐声音合成)"]
```

| 序号 | 子类名称 | 视频中可见的下一级路径与模块 | 功能简介（依视频口述） | 常用程度 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `Chime` | `Modulated Frequency` → `Chime Frequency`；`Modulated Frequency and Gain`（未展开） | 按预设时间-频率曲线生成变频提示音/钟声信号（注：读音 `/tʃaɪm/`，意为钟声/提示音） | 较高 |
| 2 | `DC` | `DC Input Entry` | 输出恒定直流数值/控制信号，常与受控源或逻辑判断搭配 | 较高 |
| 3 | `Oscillators` | `Beep Sources`、`Pulse with dynamic duty cycle`、`Sawtooth wave`、`With Phase`（未展开）、`Sine Tone`、`Square wave`、`Triangle wave` | 各类基础周期波形与蜂鸣提示音源（正弦波、动态占空比脉冲、锯齿波/斜坡波、方波、三角波等） | **最常用** |
| 4 | `Linear Sweep` | `Continuous Tone if Fstart = F...`（展开后含两项前缀同为 `Sweep (Linear) with on/off...` 的模块，末尾因栏宽截断未见全称）；`Tone Burst if Fstart = Fstop`（未展开） | 频率按**线性**规律递增的扫频信号源，常用于扬声器/系统测试 | 较高 |
| 5 | `Logarithmic Sweep` | （视频中未展开） | 频率按**对数**规律变化的扫频信号源，常用于扬声器/声学测量 | 较高 |
| 6 | `Switch (0, 1)` | （视频中未展开） | 输出 `0` 或 `1` 的开关信号 | 一般 |
| 7 | `Voltage Controlled` | `Pulse`、`VCO`、`Reset Phase`（未展开）、`VCO with Flexible Phase`、`VCO with Quadrature Outputs` | 电压/控制量受控信号源；接收左侧橙色控制量输入并输出对应频率信号 | 较高 |
| 8 | `White Noise` | `Simple`（未展开）、`With Seed`（未展开） | 白噪声发生器，可单独输出或与其他信号叠加测试 | 较高 |
| 9 | `String Sound Synthesis` | （视频中未展开） | 弦乐声音合成类信号源，UP 主表示日常极少使用 | 较少 |

> **层级核对细节**：在 `Voltage Controlled` 目录下，`Reset Phase` 是一个折叠的独立子文件夹，`VCO with Flexible Phase` 与 `VCO with Quadrature Outputs` 与其处于**同一层级**（直接位于 `Voltage Controlled` 下，而非在 `Reset Phase` 内部）。

---

## 五、常用信号源实操演示与参数详解

### 5.1 `Chime Frequency`（时间-频率包络提示音）

- **模块路径**：`Sources → Chime → Modulated Frequency → Chime Frequency`
- **画布默认名**：`Chime1`（左侧有控制输入点，右侧为蓝色音频输出点）
- **操作方式**：点击模块中间的图标，弹出 **`Envelope Control For Chime1`** 编辑窗口：
  - 顶部可设置总时长 **`Maximum Time`**（单位 `ms`，演示中设为 **`2000 ms`**，即 2 秒）。
  - 图表纵轴为频率 `Hz`（对数刻度，`20` ~ `10000+`），横轴为时间 `ms`（线性刻度，`0` ~ `2000`）。
  - 右侧 **`Graph Controls`** 提供 5 个关键点（`Frequency` 与 `Time (ms)` 两列）供精确数值输入；也可**直接用鼠标在坐标图上拖动节点**，自由调整曲线形状。
- **视频演示关键点变化实录**：

| 控制点 | 修改过程中（`06:25`）`Frequency` / `Time (ms)` | 鼠标拖拽后（`06:45`）`Frequency` / `Time (ms)` | 说明 |
| :---: | :---: | :---: | :--- |
| 点 1（起点） | `80` Hz / `0` ms | `80` Hz / `0` ms | 起始频率 |
| 点 2 | `750` Hz / `200` ms | `434` Hz / `205` ms | 演示从 `500` ms 改为 `200` ms，后被拖拽 |
| 点 3 | `1200` Hz / `502` ms | `1200` Hz / `454` ms | 演示手动将频率改为 `1200` Hz |
| 点 4 | `500` Hz / `504` ms | `482` Hz / `985` ms | 阶跃/回落转折点 |
| 点 5（终点） | `500` Hz / `2000` ms | *(拖拽中显示空白)* / `2000` ms | 对应 `Maximum Time = 2000 ms` |

- **功能延伸**：同一父目录下还提供 `Modulated Frequency and Gain`，可同时调制频率和增益（本集未展开演示）。

---

### 5.2 `DC Input Entry`（直流控制量输入）

- **模块路径**：`Sources → DC → DC Input Entry`
- **画布默认名**：`DC1`
- **模块界面参数**（`07:08` 与 `09:22` 实测）：
  - **数值输入框**：演示值 `1`
  - **进制切换单选**：`HEX`（十六进制） / `Dec`（十进制，当前选中）
  - **数据格式（`format`）**：**`5` | `23`**（即 **5.23 定点格式**）
  - **输出端口**：右侧橙色圆点（控制信号）
- **5.23 格式补充说明**（结合 `ADAU1701` 架构）：
  - `ADAU1701` 的 Sigma100 内核为 **28 位**字长，`5.23` 表示 **5 位整数部分（含 1 位符号位）+ 23 位小数部分**；在 I²C/SPI 控制寄存器写入时补齐为 32 位（例如十进制 `1.0` 对应十六进制 `0x00800000`，代表数字音频满量程 0 dB）。
  - 可参考 ADI 官方 `ADAU1701` 数据手册了解定点数据存储格式详情（UP 主亦提示读者若不熟悉可查阅手册，后续视需要专期讲解）。

---

### 5.3 `Sine Tone` 与 `Square wave`（固定频率振荡器）

- **模块路径**：
  - `Sources → Oscillators → Sine Tone`（画布默认名：`Tone1`）
  - `Sources → Oscillators → Square wave`（画布默认名：`Square1`）
- **操作界面与参数**（`07:42`、`08:00` 实测）：
  - **频率输入框**：演示中两模块默认显示 **`500.01`**（Hz），直接输入所需频率即可。
  - **启停复选框**：**`on / off`**，勾选开启输出。
  - **输出端口**：左侧无输入，右侧为蓝色音频输出圆点。
- UP 主说明同目录下的 `Sawtooth wave`、`Triangle wave` 等波形模块用法与此基本一致。

---

### 5.4 `Sweep (Linear) with on/off...`（线性扫频）

- **模块路径**：`Sources → Linear Sweep → Continuous Tone if Fstart = F... → Sweep (Linear) with on/off...`
- **悬停提示（`08:00` 可见）**：`Performs a sine sweep in linear steps.`（以线性步进执行正弦扫频）
- **画布默认名**：`Sweep1`（左侧无输入，纯信号源；右侧为蓝色音频输出圆点）
- **界面参数**（`08:30` 实测）：

| 参数标签 | 视频画面值 | 含义说明 |
| :--- | :---: | :--- |
| `Start Freq` | `20` | 起始频率（Hz） |
| `Stop Freq` | `20000` | 终止频率（Hz） |
| `# Steps` | `4` | 扫频**步数**（把起始到终止频率划分为多少步；详见第六节易错点） |
| `# Cycles/Step` | `5` | 每一步持续的正弦周期数（决定每步驻留时间/扫频速度） |
| 开关按键 | （右下角按钮） | 控制扫频启停（`on / off`） |

---

### 5.5 `VCO`（压控振荡器 / 受控信号源）

- **模块路径**：`Sources → Voltage Controlled → VCO`
- **全称提示**（`09:22` 悬停显示）：`Voltage Controlled Oscillator`
- **连接示例**（`09:22` 实测）：

```mermaid
flowchart LR
    DC["DC1 (DC Input Entry | 值: 1 | 格式: 5.23 | Dec)"] -- "橙色控制信号" --> VCO["VCO (Voltage Controlled Oscillator | 橙色输入 -> 蓝色输出)"]
    VCO --> OUT["后续音频处理 / 输出"]
```

- 通过左侧橙色圆点接入控制量（例如 `DC1` 输出的数值，或口述举例的 `0.8`），`VCO` 右侧蓝色圆点即输出相对应的频率音频信号。

---

### 5.6 `White Noise` 与 `Signal Merger` 混音叠加

- **白噪声模块路径**：`Sources → White Noise`（含 `Simple`、`With Seed` 两个子目录；画布默认名 **`W Noise1`**，外形为滑块/开关样式，右侧为蓝色音频输出圆点）。
- **混音合并模块路径**：`Mixers/Splitters → Mixers → Single Control → No Slew (Standard) → Signal Merger`（画布默认名 **`Mg1`**，左侧 2 个绿色输入圆点，右侧 1 个蓝色输出圆点）。
- **演示拓扑**：将白噪声与正弦波叠加，构成含噪声的正弦测试信号。

```mermaid
flowchart LR
    WN["W Noise1 (White Noise | 蓝色输出)"] --> MG["Mg1 (Signal Merger | 左: 2 个绿色输入, 右: 蓝色输出)"]
    TN["Tone1 (Sine Tone, 500.01 Hz | 蓝色输出)"] -. "视频结束前鼠标正准备拖动连线" .-> MG
    MG --> OUT["含噪声的正弦混合信号"]
```

> **画面如实标注**：在视频 `10:25` 处，UP 主已完成 `W Noise1 → Mg1`（上方绿色输入点）连线，鼠标正点击在 `Tone1` 的蓝色输出圆点上准备连至 `Mg1` 下方绿色输入点，随后视频进入片尾致谢，画面未展示第二根连线的最终完成态。

---

## 六、实用技巧、易错点与勘误说明

### 6.1 口述/画面笔误与勘误（温和说明）

1. **定点数据格式「5.32」应为「5.23」**（`07:08–07:15`）
   - **原口述**：「它的数据存储，5.32 的这种格式啊。」
   - **画面实际与纠正**：`DC1` 模块上的 `format` 明确显示为 **`5` | `23`**，即 **`5.23` 定点格式**（`ADAU1701` 为 28 位核：5 位整数含符号位 + 23 位小数；按 32 位寄存器传输时补齐低/高位）。并非 `5.32`。
2. **`Chime` 演示时间单位「200 秒」应为「200 毫秒（ms）」**（`06:06–06:10`）
   - **原口述**：「比如我这输一个 200……它对应的 200 秒的地方，它就会到 750 赫兹。」
   - **画面实际与纠正**：`Envelope Control For Chime1` 界面总时长 `Maximum Time` 为 **`2000 ms`**（2 秒），表格列标题与横轴单位均为 **`ms`**，故输入 `200` 实际代表 **200 ms（0.2 秒）**。
3. **扫频「步长」与软件参数 `# Steps`（步数）的区别**（`03:40` vs `08:30`）
   - **原口述与板书**：简介阶段举例「从 100 Hz 到 2000 Hz，每隔 50 或 100 的步长」，板书写作 `100  50  2000`。
   - **画面实际**：`Sweep1` 模块中的参数标签是 **`# Steps`**（演示值为 `4`），它表示的是**总步数**（划分段数），而非每步增加多少赫兹的「频率间隔」。实际做扫频测试时需注意区分。
4. **`Linear Sweep` 两个同名截断项提示**（`08:22–09:22`）
   - 视频中 `TreeToolbox` 左侧栏宽度未拉宽，`Continuous Tone if Fstart = F...` 下两项均只显示 `Sweep (Linear) with on/off...`，无法从画面看到完整尾缀，读者在自己软件中可拉宽 `TreeToolbox` 面板区分具体选项（本笔记不做猜测）。
5. **悬停提示文字未逐字转写说明**（`09:40`）
   - 原始拼图 `09:40` 处鼠标悬停在 `W Noise1` 上出现说明框（首行意为 `Outputs a White Noise Signal`），因原拼图字号过小且原始视频文件在二轮核对前已不在工作目录中，其余两行不作臆测转写。

### 6.2 实用技巧与注意事项

- **快速识别模块类型**：纯信号源（如 `Sine Tone`、`Linear Sweep`、`White Noise`）左侧**没有**输入圆点；若左侧出现**橙色圆点**（如 `VCO`），说明该模块需要接收外部控制量才能工作，可用 `DC Input Entry` 等橙色输出模块驱动。
- **叠加测试信号方法**：如需在正弦波、音乐等信号上叠加白噪声做测试，不要直接把两根输出线强行接在同一引脚上，而应从 `Mixers/Splitters → Mixers → Single Control → No Slew (Standard) → Signal Merger`（或各类 Mixer）进行合并。
- **按需求选线性或对数扫频**：视频提示两者均常用于扬声器等测量场景；人耳听感与倍频程分析通常更关注对数扫频，等频率间隔分析则用线性扫频。
- **本集无硬件试听环节**：UP 主考虑接硬件出声演示意义不大且拉长时长，仅做了界面与参数层面的用法讲解；实际连板听音时请务必注意音量控制，尤其是 `Sine Tone` / `White Noise` / `Sweep` 默认输出幅值较高（满量程附近），直连功放/扬声器或耳机前建议先串接音量控制或衰减模块。

---

## 七、评论区补充信息

本集评论区暂无额外技术补充（`meta.json` 显示 `reply: 0`，`replies` 为空）。
