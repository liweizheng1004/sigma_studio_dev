# Sigma Studio音频软件用GPIO调音量实例 — DIY音频功放（117）

> - **原视频**：[Sigma Studio音频软件用GPIO调音量实例—DIY音频功放（117）](https://www.bilibili.com/video/BV1KG411C7FB)（`BV1KG411C7FB`）
> - **UP 主**：废土科学实验室（小梦）
> - **发布时间**：2023-10-28
> - **视频时长**：12:49（769 秒）
> - **系列期数**：自己动手 DIY 音频功放系列（117） / sigma DSP（9）
> - **视频简介**：介绍软件中的工具控件，包括IO类、GPIO类、GPIO Conditioning中的工具用法。通过ADI官方应用笔记当中的实例演示用按键控制音量调节
> - **标签**：软件、音频、DIY、音频DSP、Sigma DSP、功放、耳放、实例、数字功放、一学就会的技能点、新手老师进化论
> - **互动数据**：1580 播放 · 31 点赞 · 20 投币 · 25 收藏 · 11 评论 · 4 分享

---

## 一、核心摘要

1. **控制思路升级**：不同于此前用电位器配合辅助 ADC 采样的音量调节方式，本集演示如何利用 SigmaDSP 内置 GPIO 引脚接**两个实体按键**，实现音量增大、音量减小与双键同时按下静音（并预留掉电状态接口寄存器通道）。
2. **工具箱两大类模块**：系统梳理了 SigmaStudio 中 `IO`（音频 `Input`/`Output` 与 `GPIO` 下的通用输入输出、接口读写、`Auxiliary ADC Input`）以及与 GPIO 配套的 `GPIO Conditioning`（按键、音量控制、旋转编码器、软件去抖等）模块目录。
3. **官方实例来源**：完整拆解 ADI 官方应用笔记 **AN-951**（《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》，作者 Brett Gildersleeve，文档基于 SigmaStudio 3.1 演示）第 8 页的**图 20 信号流**与**图 19 的 33 级音量查找表**。
4. **核心控件 `Push and Hold` 与查找表联动**：重点讲解 `Push and Hold` 的 `Hold (ms)`（长按触发延迟，示例 500 ms）与 `Repeat (ms)`（连发间隔，示例 250 ms）参数，以及与 `Up/Down Control w/ Lookup Table`（`Up/Down/Simultaneous + INTF`）、`Interface Read/Write`、`Single slew ext vol` 的连接方式。
5. **勘误与边界提示**：本集为 SigmaStudio **Design Mode 纯软件搭图**（目标芯片 `(IC 1) ADAU1701`，48 kHz），未连接硬件实测与配置 EEPROM Writeback；文中对 UP 主的 3 处口述小笔误（Down/Up 方向、250 秒/毫秒、双击/同时按下静音）逐一对照官方 AN-951 原文做了修正说明。

---

## 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| 00:00 – 00:35 | 开场引入 | 期数介绍；回顾早期电位器 + ADC 采样调音量方案，引出 GPIO 调音量主题 |
| 00:35 – 01:18 | 内容提纲 | 明确本集四部分：GPIO 类、实例、Push and Hold、实操 |
| 01:18 – 03:33 | GPIO 类与 GPIO Conditioning | 逐项介绍 `IO` → `GPIO`（输入/输出/接口读写/Aux ADC）、音频 `Input`/`Output` 及 `GPIO Conditioning` 子目录 |
| 03:33 – 06:00 | AN-951 官方实例解析 | 展示 AN-951 图 20 按键调音量/静音信号流；说明蓝/绿/红(橙)/黄四类引脚含义与各模块分工 |
| 06:00 – 08:25 | Push and Hold 详解 | 结合 ADI 文档说明 `Hold (ms)` 与 `Repeat (ms)` 参数及查找表步进机制（含口述笔误说明） |
| 08:25 – 09:56 | 实操①：音频主通路 | 打开 SigmaStudio（ADAU1701，48 kHz），拖出 `Input`、`Output` 与 `Single slew ext vol` 并扩展为双声道连接 |
| 09:56 – 11:02 | 实操②：按键与查找表 | 拖出两个 `General Purpose Input`（`GPIO_0`/`GPIO_1`）、`Push and Hold`（Muted Output / 2 In - 2 Out）及 `Up/Down Control w/ Lookup Table` 并连线 |
| 11:02 – 12:00 | 实操③：接口寄存器与填表 | 连接 `Interface Read`/`Write`（`INTFACE_0`），将查找表输出接音量模块控制脚，打开 `Table Editor` 演示填入数值 |
| 12:00 – 12:49 | AN-951 原文对照与结语 | 切换至 `AN-951_cn` PDF 第 8 页核对图 19（33 级音量系数表）与图 20 信号流，结束本期 |

---

## 三、SigmaStudio `IO` / `GPIO` 与 `GPIO Conditioning` 模块分类总览

在 SigmaStudio（本集工程：`Design 1`，目标芯片 `(IC 1) ADAU1701`，采样率 `48 kHz`）左侧 `TreeToolBox` 中，与输入输出及硬件控制相关的两大类模块如下（整理自 01:20 幻灯片与 08:20–10:45 软件界面）：

### 3.1 `IO` 大类

| 模块路径 | 模块名称 | 核心用途与说明 |
| :--- | :--- | :--- |
| `IO → Input` | `Input` | 音频信号输入（如立体声模拟/数字输入通道 `0`、`1`） |
| `IO → Output` | `Output` | 音频信号输出（如 `DAC0`、`DAC1`） |
| `IO → GPIO → Input` | `General Purpose Input` | 通用数字输入，读取外部引脚高低电平（如按键输入） |
| `IO → GPIO → Input` | `Interface Read` | 接口寄存器读取（如 `INTFACE_0`），从接口寄存器读回保存的参数值 |
| `IO → GPIO → Input` | `Auxiliary ADC Input` | 将对应多功能管脚配置为辅助 ADC，读取外部模拟量（如电位器分压）并转为数字量 |
| `IO → GPIO → Output` | `General Purpose Output` | 通用数字输出，控制外部 LED、继电器/功放使能等 |
| `IO → GPIO → Output` | `Interface Write` | 接口寄存器写入（如 `INTFACE_0`），配合外部 EEPROM Writeback 实现掉电记忆 |

### 3.2 `GPIO Conditioning` 大类（与 GPIO 配合使用）

| 子分类 | 展开可见的子项 | 用途概要 |
| :--- | :--- | :--- |
| `PushButton` | `Toggle OnOff` | 单键开关/翻转控制（本集未展开） |
| `PushButton` | `Index Counter`（`Rising Edge` / `Falling Edge`） | 边沿触发索引计数（本集未展开） |
| `PushButton` | `Push & Hold`（`Unmuted Output` / `Muted Output` → `2 In - 2 Out` → `Push and Hold`） | 按键短按触发与长按连发脉冲；`Muted Output` 版支持双键同时按下产生静音脉冲 |
| `PushButton` | `Up & Down`（`Up/Down control, index output`；两个 `Up/Down Control w/ Lookup Table`） | 接收加/减（及静音）脉冲，按索引或查找表输出控制值 |
| `Volume Control` | `Push Button` / `Rotary` | 集成化的按键/旋转式音量控制（本集 10:42 展开查看过，未采用） |
| `Rotary Encoder` | （未展开） | 旋转编码器处理 |
| `Software Debounce` | （未展开） | 按键软件消抖 |
| `Unclassified` | （未展开） | 其他未分类 GPIO 调理模块 |

### 3.3 连线引脚颜色规范

视频 04:10–04:55 及 AN-951 文档中明确了 SigmaStudio 引脚的颜色含义，连线时务必核对：

| 引脚颜色（菱形） | 类型含义 | 本集出现位置 |
| :--- | :--- | :--- |
| **绿色** | 音频信号输入 | `Single slew ext vol` 左侧 2 个音频输入脚、`Output` 模块输入脚 |
| **蓝色** | 音频信号输出 | `Input1` 右侧通道输出脚、`Single slew ext vol` 右侧 2 个音频输出脚 |
| **红色 / 橙色** | 控制信号输入/输出 | `GPI1`/`GPI2` 输出、`pushhold_U1` 输入输出、`UpDownLUT 1` 控制输入输出、`SW vol 1` 左上方控制输入 |
| **黄色** | 接口寄存器（Interface）信号 | `Interface Read1` 输出、`Interface Write1` 输入、`UpDownLUT 1` 左下输入与右下输出 |

---

## 四、AN-951 官方应用笔记实例解析（图 20）

本集案例源自 **Analog Devices 应用笔记 AN-951**（中文版文件名：`AN-951_cn 使用SigmaDSP内置 GPIO引脚进行硬件控制.pdf`，第 8/20 页），对应 **SigmaStudio 3.1** 版本。

### 4.1 信号流结构图（对应图 20）

```mermaid
flowchart LR
    GPI1["GPI1 (GPIO_0): 按键1"] --> PH["pushhold_U1 (Push and Hold, hold=500ms, repeat=250ms)"]
    GPI2["GPI2 (GPIO_1): 按键2"] --> PH

    PH -- "Up Pulse (红)" --> LUT["UpDownLUT 1 (Up/Down Control w/ Lookup Table, 33级)"]
    PH -- "Down Pulse (红)" --> LUT
    PH -- "Mute Pulse (红)" --> LUT

    IR["Interface Read1 (INTFACE_0, 黄)"] --> LUT
    LUT -- "接口寄存器值 (黄)" --> IW["Interface Write1 (INTFACE_0, 黄)"]

    IN0["Input1 Ch0 (蓝)"] --> VOL["SW vol 1 (Single slew ext vol, SW Slew Rate=12)"]
    IN1["Input1 Ch1 (蓝)"] --> VOL
    LUT -- "查找表增益系数 0~1 (红)" --> VOL

    VOL -- "左声道输出 (蓝)" --> DAC0["Output1 (DAC0)"]
    VOL -- "右声道输出 (蓝)" --> DAC1["Output2 (DAC1)"]
```

> **说明**：AN-951 第 8 页正文明确指出，两个按键连接到 `pushhold_U1` 的输入端，通过「两按钮静音算法」运行按下/保持操作，其右侧三个控制输出引脚依次为 **Up Pulse**、**Down Pulse** 与 **Mute Pulse**，分别接入 `UpDownLUT 1` 的三个红色控制输入端。

### 4.2 模块清单与参数配置

| 实例标签 | 控件名称 | 关键参数 / 下拉配置 | 作用说明 |
| :--- | :--- | :--- | :--- |
| `GPI1` / `GPI2` | `General Purpose Input` | `GPIO_0` / `GPIO_1` | 接入两个实体音量调节按键 |
| `pushhold_U1` | `Push and Hold` | `hold (ms)` = `500`；`repeat (ms)` = `250` | 短按出单脉冲，长按满 500 ms 后每 250 ms 连发脉冲，双键同按出静音脉冲 |
| `Interface Read1` | `Interface Read` | `INTFACE_0` | 上电/运行从接口寄存器读取上次索引或参数 |
| `Interface Write1` | `Interface Write` | `INTFACE_0` | 写入接口寄存器；AN-951 说明掉电时可配合触发从 ADAU1701 写回外部 EEPROM |
| `UpDownLUT 1` | `Up/Down Control w/ Lookup Table` | 表格长度 = `33` | 接收脉冲并按 33 级查找表输出线性增益系数（0 ~ 1） |
| `Input1` | `Input` | 勾选通道 `0`、`1` | 双声道音频输入 |
| `SW vol 1` | `Single slew ext vol` | `SW Slew Rate` = `12`（已扩展为双声道） | 外部控制的带软件斜坡平滑音量模块，避免跳变爆音 |
| `Output1` / `Output2` | `Output` | `DAC0` / `DAC1` | 立体声 DAC 输出（实操中第二路自动命名为 `Output1_2`） |

> **关键机制补充（`Interface Read`/`Write`）**：AN-951_cn 原文写明：「掉电时，这些单元可启动将参数值从 ADAU1701 写回到外部 EEPROM 的功能。」需要注意，实际工程要实现**真正的掉电记忆**，还必须搭配外部 EEPROM 硬件电路、自举（Self-boot）与 Writeback 配置，并非只拖出并连上这两个模块就自动保存。本集未涉及 EEPROM 硬件与 Writeback 寄存器配置。

### 4.3 图 19 完整 33 级音量查找表（`RMS Table Editor`，编号 `07177-020`）

以下数值逐行核对自视频 12:15–12:25 展示的 `AN-951_cn` 第 8 页图 19 截图（范围 `0` ~ `1`，前段步进细腻以匹配人耳对低音量的敏感度，中后段以 `0.05` 均匀步进）：

| 索引 | 增益系数 | 索引 | 增益系数 | 索引 | 增益系数 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `0` | 12 | `0.08` | 23 | `0.55` |
| 2 | `0` | 13 | `0.09` | 24 | `0.6` |
| 3 | `0.002` | 14 | `0.1` | 25 | `0.65` |
| 4 | `0.008` | 15 | `0.15` | 26 | `0.7` |
| 5 | `0.01` | 16 | `0.2` | 27 | `0.75` |
| 6 | `0.02` | 17 | `0.25` | 28 | `0.8` |
| 7 | `0.03` | 18 | `0.3` | 29 | `0.85` |
| 8 | `0.04` | 19 | `0.35` | 30 | `0.9` |
| 9 | `0.05` | 20 | `0.4` | 31 | `0.95` |
| 10 | `0.06` | 21 | `0.45` | 32 | `0.99` |
| 11 | `0.07` | 22 | `0.5` | 33 | `1` |

> **注**：点击 `UpDownLUT 1` 上的 `Table` 按钮即可打开 `Table Editor` 手动输入或通过 `Save table values` / `Load table values` 导入导出表格文件；图 19 标题栏显示为旧版 SigmaStudio 3.1 的 `RMS Table Editor`，本集新版软件中标题栏为 `Table Editor -`。

---

## 五、`Push and Hold` 模块原理与参数详解

视频 06:20–08:20 展示了 ADI 官方关于 `Push and Hold` 的说明（页面标有 `ADAU1701 Mini Evaluation Board` 字样）：

> 「该块可用于按钮等功能，以调节 GPIO 输入以响应用户按下或按住按钮而产生脉冲。一个典型的应用程序是包括两个按钮的音量控制，一个用于向上，另一个用于向下。」

### 5.1 参数表

| 参数 | 官方英文说明 | 中文释义 | 本集示例值 |
| :--- | :--- | :--- | :---: |
| **`Hold (ms)`** | *Determines how long the signal is held before the repeat pulses are generated.* | 按住按键保持多长时间后，才开始产生重复（连发）脉冲 | `500` ms |
| **`Repeat (ms)`** | *Sets the interval between repeated pulses. Enter the time in milliseconds in the field.* | 进入连发模式后，相邻两次重复脉冲之间的时间间隔（毫秒） | `250` ms |

### 5.2 按键响应行为

```mermaid
stateDiagram-v2
    [*] --> Idle: 未按键
    Idle --> SinglePulse: 按下单个按键（立刻发出1个 Up 或 Down 脉冲）
    SinglePulse --> Idle: 在 Hold(500ms) 内松开
    SinglePulse --> RepeatPulse: 持续按住超过 Hold(500ms)
    RepeatPulse --> RepeatPulse: 每隔 Repeat(250ms) 重复发出1个同向脉冲
    RepeatPulse --> Idle: 松开按键
    Idle --> MutePulse: 同时按下两个按键（发出 Mute 脉冲）
    MutePulse --> Idle: 松开按键
```

---

## 六、SigmaStudio 实操搭建步骤（`ADAU1701`，`48 kHz`）

按视频 08:25–12:00 实操顺序整理，全部路径均已逐帧核对：

1. **建立音频主通路**
   - 从 `IO → Input` 拖入 `Input`（`Input1`，保持通道 `0`、`1` 勾选）。
   - 从 `IO → Output` 拖入两个 `Output`（分别选 `DAC0`、`DAC1`）。
   - 从 `Volume Controls → Adjustable Gain → Ext Control → Clickless SW Slew` 拖入 **`Single slew ext vol`**（默认单声道，标签 `SW vol 1`，`SW Slew Rate` 默认 `12`）。
   - **右键 `SW vol 1` → `Grow Algorithm` → `1. Ext vol (SW slew)`**，将其扩展为**双声道**（2 个绿色输入 + 2 个蓝色输出 + 1 个红色控制输入）。
   - 将 `Input1` 的 `0`、`1`（蓝点）连到 `SW vol 1` 左侧两个**绿点**输入；将 `SW vol 1` 右侧两个**蓝点**输出连到 `DAC0`、`DAC1` 的绿点输入。
2. **添加 GPIO 按键输入与 `Push and Hold`**
   - 从 `IO → GPIO → Input` 拖入两个 **`General Purpose Input`**，分别选择 `GPIO_0`、`GPIO_1`。
   - 从 `GPIO Conditioning → PushButton → Push & Hold → Muted Output → 2 In - 2 Out` 拖入 **`Push and Hold`**（`pushhold_U1`，默认 `hold (ms) = 500`、`repeat (ms) = 250`）。
   - 将 `GPIO_0`、`GPIO_1` 的输出分别连到 `pushhold_U1` 左侧两个红色输入端。
3. **添加带查找表与接口寄存器的加减控制模块**
   - 展开 `GPIO Conditioning → PushButton → Up & Down`，该目录下可见 3 个项：
     1. `Up/Down control, index output`
     2. `Up/Down Control w/ Lookup Table`（第 1 个，本集未选）
     3. **`Up/Down Control w/ Lookup Table`**（**第 2 个，本集选用**；鼠标悬停提示为 **`Up/Down/Simultaneous + INTF`**，左侧有 3 个控制输入 + 1 个接口输入，右侧有 1 个控制输出 + 1 个接口输出）
   - 将 `pushhold_U1` 右侧的 3 个红色输出端依次连到 `UpDownLUT 1` 左侧的 3 个红色控制输入端。
4. **连接接口寄存器与音量控制线**
   - 从 `IO → GPIO → Input` 拖入 **`Interface Read`**（`INTFACE_0`），将其黄色输出端连到 `UpDownLUT 1` 左下方黄色接口输入端。
   - 从 `IO → GPIO → Output` 拖入 **`Interface Write`**（`INTFACE_0`），将 `UpDownLUT 1` 右下方黄色接口输出端连到 `Interface Write1` 黄色输入端。
   - 将 `UpDownLUT 1` 右上方红色输出端连到 `SW vol 1` 左上方红色控制输入端。
5. **编辑音量查找表**
   - 点击 `UpDownLUT 1` 上的 `Table` 按钮，打开 **`Table Editor -`** 窗口（默认全为 `1`）。
   - 逐行输入 0 ~ 1 范围内的增益系数（可参照上文图 19 的 33 级曲线），点击 `Update` 确认（实操演示中 UP 主仅示范修改第 1 行为 `0`、第 2 行为 `0.1` 后直接切换至 `AN-951_cn` PDF 展示完整表格）。

---

## 七、实用技巧、易错点与勘误说明

### 7.1 实操易错点

- **区分 `Single slew ext vol` 左右引脚**：实操 09:25 时，UP 主扩为双声道后曾短暂误将 `Input1` 的输出接到 `SW vol 1` 右侧蓝点（输出端），随即改回左侧绿点（输入端）。连线时牢记「**绿进蓝出**」。
- **同名 `Up/Down Control w/ Lookup Table` 别选错**：`Up & Down` 子目录下存在两个完全同名的 `Up/Down Control w/ Lookup Table`。本实例必须选择**第 2 个**（悬停提示为 `Up/Down/Simultaneous + INTF`，带第 3 路静音输入和黄色 `INTF` 接口脚）。
- **默认表值全为 `1`**：新建 `UpDownLUT 1` 后内部查找表默认填入 `1`，必须点击 `Table` 手动修改（或通过 `Load table values` 加载）并点击 `Update`，否则按键调节不会改变音量。
- **单键 vs 双键与硬件消抖**：本例 `AN-951` 图 20 直接把 `GPIO_0`/`GPIO_1` 接入 `pushhold_U1`，如实际机械按键抖动明显，可关注 `GPIO Conditioning → Software Debounce` 与外围硬件 RC 消抖。

### 7.2 口述笔误与原文排版勘误

1. **Up / Down 索引方向口误（约 06:55–07:05）**：UP 主在 PPT 右侧手写示例 `1 → 0`、`2 → 0.1`、`3 → 0.15` 后口述：「我现在在 2（0.1 的音量）上，你按**下**（Down），它就调到 0.15。」**实际应为**：按**下（Down）**返回上一项（索引 `1` → `0`），按**上（Up）**才会跳至下一项（索引 `3` → `0.15`）。（另：AN-951 官方图 19 中 `0.1` 和 `0.15` 实际位于索引 `14` 和 `15`。）
2. **Repeat 间隔单位口误（约 07:45）**：UP 主前面正确说出「间隔 250 毫秒的脉冲……隔 250 发一个」，紧接着口误为「相当于每 **250 秒**就会上升或者是下降一个」。**实际应为每 `250 毫秒`（`0.25 秒`）**。
3. **静音触发方式口误（约 10:22）**：UP 主在拖入 `Muted Output` 版 `Push and Hold` 时口述：「好像是**双击**就可以了……你双击的话可能是就静音了。」**对照 AN-951_cn 第 8 页原文**：实为「**同时按下这两个按钮**可使音频输出静音」，并非双击。
4. **`AN-951_cn` 官方中文译本排版瑕疵（第 8 页左侧第 3 段）**：原画面 PDF 写作「按下该单元的音量增大(按钮，可输出表格中的下一数字。……需要注意的是，音量增大(音量减小(Down)按钮在图19中不可见。」括号不闭合且漏译 `Up`，原意应为「音量增大 (Up) / 音量减小 (Down) 按钮在图 19 中不可见」。
5. **未涵盖范围提醒**：本集仅在 `Design Mode` 下完成原理图搭接，未进行 `Link Compile Download` 下载到硬件板卡，也未演示 `Hardware Configuration` 中把 `MP` 引脚分配为 `GPIO` 及 `EEPROM Writeback` 设置。

---

## 八、评论区补充信息

- **离线仿真疑问**（用户「其次陌伤」）：提问是否有离线仿真教程系列 → UP 主回复：**可以不连接硬件设备**（即本集所示 `Design Mode` 下可完成搭图与检查）。
- **多组输入用按键切换通道**（用户「宇儿他爸比」）：提问多个输入（如 `0/1`、`2/3`、`4/5`）固定输出，能否用按键在 SigmaStudio 里循环切换 → UP 主回复：**可以，应该在 `Mux` 里面实现路径选择，由外部管脚控制**。（跨集提示：后续可配合 `Index Counter` + 外部控制 `Mux` 模块实现。）
- **ADAU145x / 146x 的 MP 引脚紧张经验**（用户「突类」）：分享实际工程痛点——「`145x/146x` 的 `MP` 脚还是不太够用，目前还得凑合把多组 `I2S` 输出共用其中一组的 `LRCK` 和 `BCLK`，挤出两三个 `LRCK` 做 `MP` 用」，获 UP 主点赞支持。
- **入门路径说明**（用户「sudosky」）：咨询是否有从入门到精通系列 → UP 主说明第 117 期前已有分主题合集（偏前期为模拟功放，后期偏数字），但不涉及基础电路/模电知识，需自行补充。
