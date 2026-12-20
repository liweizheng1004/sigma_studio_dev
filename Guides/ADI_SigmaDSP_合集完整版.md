# ADI Sigma DSP（DIY 音频功放系列）合集总览与学习索引

> **原合集**：B 站「废土科学实验室（小梦老师）」— [ADI Sigma DSP 合集](https://www.bilibili.com/video/BV1fm4y1x7kC/)（`season_id: 1403630`）
> **收录期数**：共 **18 期**（DIY 音频功放系列第 107 – 130 期中 Sigma DSP 相关正片） | **总时长**：**3 小时 45 分 47 秒** | **更新跨度**：2023-05-27 ~ 2025-01-19
> **整理说明**：本目录每期视频均有独立详尽的 Markdown 笔记（含时间线、模块路径、参数表、Mermaid 信号流图、口述/画面勘误与评论区技术问答），同时提供单文件合订本 [ADI_SigmaDSP_合集完整版.md](./ADI_SigmaDSP_合集完整版.md)。

---

## 一、合集目录与快速导航

| # | 期数 | BV 号 | 时长 | 发布日期 | 主题阶段 | 笔记文档 | 一句话核心内容 |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| 01 | 107 | `BV1fm4y1x7kC` | 13:50 | 2023-05-27 | ① 入门基础 | [01_107_开发环境准备及演示.md](./01_107_开发环境准备及演示.md) | 软硬件准备三要素（DSP 板/SigmaStudio/USBi）、硬件配置与基础信号流演示 |
| 02 | 108 | `BV1ok4y1W7D4` | 14:03 | 2023-06-02 | ① 入门基础 | [02_108_元件库与输入输出.md](./02_108_元件库与输入输出.md) | ADI Wiki/`F1` 文档、15 大元件库梳理、`IO` 模块与 `MP0–MP11` 复用配置 |
| 03 | 109 | `BV1wh4y1V7yE` | 15:52 | 2023-06-11 | ② 信号处理 | [03_109_去除直流和噪声.md](./03_109_去除直流和噪声.md) | `Real Time Display`、`DC Blocking` 去直流、`RMS (no gain)` 压缩/限幅/噪声门 |
| 04 | 110 | `BV1rh411N7Em` | 17:14 | 2023-06-18 | ② 信号处理 | [04_110_EQ均衡器的使用.md](./04_110_EQ均衡器的使用.md) | `Medium Size Eq`（推子式）与 `Parametric EQ`（13 种滤波类型表）及离线仿真 |
| 05 | 112 | `BV1m8411S7cg` | 14:06 | 2023-07-21 | ② 信号处理 | [05_112_一阶二阶滤波器.md](./05_112_一阶二阶滤波器.md) | 一阶/二阶通用滤波器、`Text-In (unlinked)` 参数设置与全数字平台初步构想 |
| 06 | 113 | `BV1VH4y1Q7JC` | 11:35 | 2023-09-15 | ② 信号处理 | [06_113_FIR滤波器设计与频率响应.md](./06_113_FIR滤波器设计与频率响应.md) | MATLAB `Filter Designer` 设计 FIR 系数导入 `SigmaStudio` 及幅相曲线仿真 |
| 07 | 115 | `BV1Vh4y1z7rb` | 10:37 | 2023-10-13 | ③ 硬件雏形 | [07_115_硬件平台开发进度.md](./07_115_硬件平台开发进度.md) | 自研 `ADAU1701` + ST `STA339` 全数字验证板飞线跑通两分频与 4 项整改计划 |
| 08 | 116 | `BV1Tu4y1W7xm` | 10:50 | 2023-10-21 | ② 信号处理 | [08_116_源Source使用.md](./08_116_源Source使用.md) | `Sources` 信号源 9 子类梳理（正弦/方波/白噪/扫频/Chime/VCO/5.23 DC） |
| 09 | 117 | `BV1KG411C7FB` | 12:49 | 2023-10-28 | ④ 交互控制 | [09_117_GPIO调音量实例.md](./09_117_GPIO调音量实例.md) | 依据 `AN-951` 搭建双按键 `Push & Hold` + 33 级查找表 + 静音音量控制 |
| 10 | 118 | `BV15g4y1R7xf` | 16:47 | 2023-11-04 | ⑤ 数字分频 | [10_118_数字分频器实例.md](./10_118_数字分频器实例.md) | 立体声二分频参考框架、`Crossover` 10 种类型/斜率对比与 `Parametric EQ` 联调 |
| 11 | 119 | `BV1DG411U7rW` | 11:43 | 2023-11-25 | ③ 硬件雏形 | [11_119_DSP与ST数字功放硬件平台开发.md](./11_119_DSP与ST数字功放硬件平台开发.md) | USB 界面 + `ADAU1701` + `STA339` 单声道全数字原型与双 `STA339` 入箱规划 |
| 12 | 121 | `BV1ow411t7KF` | 06:44 | 2023-12-16 | ③ 开源平台 | [12_121_开源DSP与数字功放硬件平台.md](./12_121_开源DSP与数字功放硬件平台.md) | 三板开源验证平台（`AD01_v2.0` + `STA339`）直驱惠威 `TN25`/`S5N` 试听展示 |
| 13 | 123 | `BV1jb4y1F78S` | 11:29 | 2023-12-31 | ⑤ 开源实战 | [13_123_开源项目简易数字二分频.md](./13_123_开源项目简易数字二分频.md) | 开源双板全 `I²S` 链路从零搭建简易二分频（`Ch 2` → `DIG0/DIG1`） |
| 14 | 124 | `BV1xN4y1q7Vc` | 14:47 | 2024-01-07 | ⑤ 开源实战 | [14_124_开源项目DSP硬件资源配置.md](./14_124_开源项目DSP硬件资源配置.md) | `ADAU1701` 硬件资源全景、`Serial Output 1` 主模式与 `MP0–MP11`/`DIG0–7` 映射 |
| 15 | 125 | `BV1qe411n7g8` | 13:05 | 2024-01-22 | ⑤ 开源实战 | [15_125_开源项目DSP数字分频器1.md](./15_125_开源项目DSP数字分频器1.md) | 自制数字分频音箱四步法、`Auto-EQ Filter Designer` 6 标签页与 MLSSA 格式 |
| 16 | 126 | `BV1Hp421U79a` | 08:55 | 2024-03-16 | ⑤ 开源实战 | [16_126_开源项目DSP数字分频器2.md](./16_126_开源项目DSP数字分频器2.md) | `Automatic Speaker EQ` 完整二分频实操：导入曲线、15 阶拟合、分频与延时对齐 |
| 17 | 129 | `BV1h1sFezEg7` | 13:16 | 2024-08-24 | ④ 交互控制 | [17_129_DSP内置GPIO硬件控制.md](./17_129_DSP内置GPIO硬件控制.md) | 免单片机内置 `GPIO` 控制方案、`AN-951` 导读与 `Rotary Volume` 单模块简化 |
| 18 | 130 | `BV1EZw6eVEsp` | 08:05 | 2025-01-19 | ④ 进阶控制 | [18_130_单片机控制SigmaStudio程序.md](./18_130_单片机控制SigmaStudio程序.md) | 外部 MCU 经 `I²C` 替代 `USBi` 控音/EQ 的抓包思路与 `Sequence` 导出 `*.h` |

> *合集未收录但被视频提及的关联期数*：
> - **第 120 期**：《误差前馈乙类放大器—DIY音频功放（120）》（`https://b23.tv/SOygjDS`，见第 12 集评论区）
> - **第 122 期**：`BV1wu4y1T79B`（开源双板项目的原理图与 BOM 物料清单说明，见第 13、14 集）

---

## 二、合集知识脉络与推荐学习路线

```mermaid
flowchart TD
    S1["阶段一：入门与环境 (107, 108)"] --> S2["阶段二：基础信号处理 (109, 110, 112, 113, 116)"]
    S2 --> S3["阶段三：数字分频专题 (118)"]
    S2 --> S4["阶段四：全数字硬件演进 (115, 119, 121)"]
    S3 --> S5["阶段五：开源二分频音箱实战 (123, 124, 125, 126)"]
    S4 --> S5
    S5 --> S6["阶段六：人机交互与控制 (117, 129, 130)"]
```

- **只想快速入门软件操作**：按 `107 → 108 → 109 → 110 → 112 → 116 → 113` 顺序学习，无需硬件也能用 `Simulation Stimuli` + `Simulation Probe` 离线仿真。
- **想 DIY 有源电子二分频音箱**：重点看 `118 → 121 → 123 → 124 → 125 → 126`（顺带参考第 `122` 期电路与 BOM）。
- **想给功放加电位器/按键/旋钮或接单片机**：按 `117（按键） → 129（编码器与内置 GPIO） → 130（外部 MCU I²C 控制）` 学习。

---

## 三、全系列核心硬件架构演进

整个合集最核心的主线是从「**官方/网购 ADAU1701 开发板模拟输入输出**」逐步演进为「**纯数字无额外 AD/DA 链路的两分频有源功放平台**」：

```mermaid
flowchart LR
    USB["PC / 音乐源"] --> UI["成品 USB 数字界面 (意大利/Amanero 类)"]
    UI -->|"I²S 数字音频"| DSP["自制 ADAU1701 DSP 板 (AD01_v2.0)"]
    DSP -->|"I²S (Master Mode, DIG0/DIG1)"| AMP["自制 ST STA339 全数字功放板"]
    AMP -->|"PWM → 片外 LC 滤波"| SPK["无分频器两分频音箱 (惠威 TN25 / S5N)"]
    MCU["可选：外部单片机 / 电位器 / 编码器"] -.->|"I²C (0x68/0xA0) / AUX_ADC / MP GPIO"| DSP
```

- **核心 DSP 芯片**：全程围绕 **`ADAU1701`**（LQFP-48、2 ADC / 4 DAC、4 路 AUX ADC、8 入 8 出 I²S、1024 指令长度、48 kHz 默认采样率、配 `E2Prom` 自启动）。
- **仿真下载器**：`USBi`（官方 `EVAL-ADUSB2EBZ`），默认 I²C 8 位地址 `ADAU1701 = 0x68 (104)`、`E2Prom = 0xA0 (160)`（对应 7 位地址 `0x34`、`0x50`）。
- **数字功放板**：采用意法半导体 ST **`STA339`（`STA339BW`/`BWS`）** 全数字功放（无传统片内 DAC 模拟级，数字 PWM 直驱 H 桥；电子二分频下单块板驱动一只音箱，双声道立体声需两块 `STA339`）。
- **参考官方资料**：
  - SigmaStudio Toolbox Wiki：`https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox`（软件内选中模块按 **`F1`** 直达）
  - FIR 滤波器专题页：`https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox/filters/firfilter`
  - GPIO 与控制官方应用笔记：**`AN-951`**（含按键音量、编码器、按钮切换滤波器等标准例程）
  - 官方微型评估板：**`EVAL-ADAU1701MINIZ`**（手册 `UG-072`）

---

## 四、高频 SigmaStudio 模块与路径速查表

| 功能需求 | 模块名称 | `TreeToolBox` 参考路径 | 对应期数 |
| :--- | :--- | :--- | :--- |
| 通信与下载 | `USBi` / `ADAU1701` / `E2Prom` | `Hardware Configuration` → `Communication Channels` / `Processors` | 107, 124 |
| 音频输入/输出 | `Input` (0–9) / `Output` (`DAC0–3`, `DIG0–7`) | `IO` → `Input` / `Output` | 107, 108, 124 |
| 电位器控音 | `Auxiliary ADC Input` (`AUX_ADC_0–3`) | `IO` → `GPIO` → `Input` → `Auxiliary ADC Input` | 107, 108, 123, 124 |
| 软件音量 | `SW vol` / `Single slew ext vol` | `Volume Controls` | 107, 117, 118, 123 |
| 信号源 | `Sine Tone` / `White Noise` / `Sweep` / `VCO` / `DC` | `Sources`（9 大子类） | 116 |
| 去直流 / 动态压缩 | `DC Blocking` / `RMS (no gain)` | `Filters` / `Dynamics Processors` | 109 |
| 实时波形显示 | `Real Time Display` | `Level Detectors/Lookup Tables` 等（注意 `Format: 9.0`） | 109 |
| 电平表 | `Single Level Detector` (`1X RTA1` / `7X RTA`) | `Level Detectors/Lookup Tables` → `Level Detectors` | 107, 108, 121 |
| 推子式均衡器 | `Medium Size Eq` | `Filters` → `Second Order` → `Single/Double Precision` → `Medium Size Eq` | 107, 110, 112 |
| 参量式均衡器 | `Parametric EQ`（13 种滤波类型，最多 15 级） | `Filters` → `Second Order` → `Multichannel` → `Parametric EQ` | 110, 118, 123 |
| 一阶/二阶通用滤波 | `General (1st/2nd order)` / `Text-In (unlinked)` | `Filters` → `First Order` / `Second Order` | 112 |
| FIR 滤波器 | `FIR Filter`（外部工具如 MATLAB 生成系数） | `Filters` → `FIR` → `FIR Filter` | 113 |
| 分频器 | `Crossover`（LR / Butterworth / Bessel） | `Filters` → `Crossover` | 118, 123 |
| 自动均衡/二分频 | `Automatic Speaker EQ` (`Auto EQ1`) | `ADI Algorithms` → `Automatic EQ` → `Two-Way Automatic EQ` | 115, 119, 121, 125, 126 |
| 离线仿真工具 | `Simulation Stimuli` / `Probe` / `Speaker Response : MLSSA` | `Schematic Design`（树目录最顶部） | 107, 110, 112, 113, 125, 126 |
| 按键/编码器控制 | `Push & Hold` / `Up/Down w/ LUT` / `Rotary Volume` | `GPIO Conditioning` / `IO` → `GPIO` → `Interface Read/Write` | 117, 129 |
| 单片机抓包导出 | `Capture` 窗口 / `Sequence` → `*.h` | 底部 `Capture` 面板（需先编译下载退出 `Design Mode`！） | 130 |

---

## 五、全合集核心踩坑与勘误汇总（防踩坑必读）

以下是整理全部 18 期音视频过程中，对照画面原界面、官方手册与数据原理核实出来的**高价值勘误与工程陷阱**：

| 期数 | 视频原说法 / 画面问题 | 核实后的正确结论 |
| :---: | :--- | :--- |
| 107 | ADI 中文页截图写「UG-072：ADAU1401 评估板用户指南」 | 实际对应的是 **`ADAU1701`** 微型评估板（`EVAL-ADAU1701MINIZ`） |
| 108 | 口述 `Mixers/Splitters` 为「混响」 | 实际为**混音器/分路器**；混响 `Reverb` 在 `ADI Algorithms` 下；另 `ADAU1701` 不支持 `FFT`/`IFFT`（需 `ADAU145x/146x` 等） |
| 109 | 口述压缩曲线纵轴为「衰减量（0 为原样输出）」 | 纵轴实为**输出电平（dB）**，`1:1` 对角线（如 `-20 → -20`）才是原样输出 |
| 110, 112 | PPT 将 `Shelf EQ` 写作「高切/低切滤波器」 | 准确应为**高架/低架（搁架式）均衡器**，而非无限滚降的高通/低通 |
| 112 | `Simulated Response` 图例标 `phase(rad)`；开关口述「enable」 | 复合图右 Y 轴单位实际是 **`degrees`（度）**（UI 瑕疵）；一阶模块开关悬停文字为 **`Bypassed`** |
| 113 | MATLAB 设 `Fs=1000, Fc=200`，导入 `48 kHz` SigmaStudio | 导致实际截止频率等比变成 **`9.6 kHz`**（`0.2 × 48000`）；设计系数时 `Fs` 必须匹配工程采样率 |
| 116 | 口述「5.32 格式」、「200 秒」 | 画面实为 **`5.23` 定点格式**、`Chime` 包络时间单位为 **`ms`（毫秒）** |
| 117 | 口述「连发间隔 250 秒」、「双击静音」 | 实为 **`250 ms`**；对照 `AN-951` 原文实为**同时按下两键**触发静音；另需 `Self-Boot EEPROM + Writeback` 才能掉电记忆 |
| 118 | 按 `-3 dB` 找 `Linkwitz-Riley 24` 分频点；实操连线与 PPT 不一致 | `Linkwitz-Riley` 转折点定义为 **`-6 dB`**（`-3 dB` 是 `Butterworth`）；实操中将 L 的高低音误接进同一个 EQ 模块，勿照搬 |
| 123 | PPT 与实操结构不同；口述 `Pink` 滤波器 | 实操把高低音接进**同一个**双路 `Param EQ1`（共用参数），实际应拆分为独立 EQ；口述 `Pink` 实为 **`Peaking Filter`** |
| 124 | `MP10/11` 下拉项显示 `In Lrclk_out / In Bclk_out` | SigmaStudio 原文命名如此，在 `Master Mode` 下仍正常对外输出时钟；另 `MP8` 作 `ADC3` 后与 `SDATA_OUT2` 互斥 |
| 125 | 口述导入「脉冲响应」，且 PPT 表头仅写两列 | 实际勾选的是 **`Frequency Response`**；MLSSA 示例数据实际为逗号分隔**三列** |
| 126 | 口述 `Delay` 可「延迟或提高」 | `Delay` 仅做非负延迟补偿，单位为**采样点（Samples）** |
| 129 | `Table Editor` 第 31~33 行填 `9.0 / 9.5 / 10` | 表格数值为**线性增益倍数**（`1` = `0 dB`），填 `10` 相当于 **`+20 dB`** 会严重削波 |
| 130 | 抓包演示全程处于 `Design Mode` | 导致 `Capture` 中 `Address` 全为 **`0x0000`**；实操必须先执行 `Link Compile Download` 才能抓到真实参数地址 |

---

## 六、常见跨集问题速答（来自评论区）

- **官方推荐 `SigmaStudio+` 怎么办？**：入门学习 `ADAU1701` 仍广泛使用经典 `SigmaStudio`（本合集全程基于此）；新项目与新芯片可同步关注 `SigmaStudio+`。
- **`VisualDSP++` / `CCES` 与 `SigmaStudio` 的区别？**：前两者偏向传统 C/汇编代码 IDE，适合专业算法开发；`SigmaStudio` 为图形化免代码工具，对音频 DIY 极友好。
- **`ADAU1701` 能做 FFT 吗？**：不能（官方 `Frequency Domain` 仅支持 `ADAU145x`/`ADAU146x`/`ADSP-2158x`/`SC58x` 等更高阶型号）。
- **没有单片机怎么实现调音与模式切换？**：少量按键/旋钮/电位器可直接用 `ADAU1701` 的 `AUX_ADC` 和 `MP` GPIO（见第 `117`、`129` 期）；涉及屏幕、红外、多状态复杂逻辑时再用 MCU 经 `I²C` 控制（见第 `130` 期）。
- **为什么数字分频后不能跳过声学测量？**：IIR 数字分频依然引入相移，且箱体、单元频响和摆放声学中心偏移都需通过 `REW`/MLSSA 实测导入 `Auto EQ`、配合延时（`Delay`）对齐才能获得良好听感。


---

<a id="01_107_开发环境准备及演示"></a>

## ADI Sigma DSP 开发环境准备及演示 — 视频总结

> **原视频**：[ADI sigma DSP开发环境准备及演示—DIY音频功放(107)](https://www.bilibili.com/video/BV1fm4y1x7kC/)
> **UP 主**：废土科学实验室（小梦老师） | **发布时间**：2023-05-27 | **时长**：13:50（830 秒）
> **系列**：DIY 音频功放（107） / Sigma DSP 专题（1）
> **视频简介**：介绍 Sigma DSP 开发需要简单准备的软硬件环境，对 SigmaStudio 进行简单操作演示，包含输入输出、音量控制、EQ、电平指示等。
> **标签**：`DIY` `音频` `Sigma DSP` `Sigma Studio` `功放` `电子制作` `数字` `音响` `分频器`

---

### 一、核心摘要

本视频是「废土科学实验室」开设 **ADI Sigma DSP 专题**的第 1 期入门教程，定位为零基础环境搭建与快速上手演示：

1. **硬件与软件只需准备 3 样东西**：SigmaDSP 处理器（开发板/评估板）、`SigmaStudio` 图形化开发软件、以及 `USBi`（`EVAL-ADUSB2EBZ`）USB 仿真器。
2. **全程图形化编程，无需写代码**：在 `SigmaStudio` 的 `Hardware Configuration` 中配置通信与芯片，在 `Schematic` 中像搭积木一样拖拽并连接模块即可生成音频信号流。
3. **实战搭建双声道示例链路**：基于 `ADAU1701` 芯片，完成「音频输入 → 外部 ADC 控制音量 → 多段双精度 EQ → RMS 电平表 → DAC 输出」的完整信号流演示。
4. **预览进阶功能**：简要展示 `FIR` 滤波器、`Crossover` 分频器、`Automatic EQ` 自动均衡/分频，以及使用 `Speaker Response : MLSSA` 导入扬声器频响数据（`.txt`）查看幅频/相频仿真曲线。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00 – 00:58` | 开场与背景 | 介绍本系列由来：前几期提到 ADI Sigma DSP 后观众关注度高，决定专门开设 Sigma DSP 专题 |
| `00:58 – 01:12` | 本期目录 | 软硬件准备、USB 仿真器、音频处理器、软件操作演示 |
| `01:12 – 02:18` | 软硬件准备总览 | 梳理三要素：SigmaDSP 处理器、SigmaStudio 软件、USBi 仿真器（均可在 ADI 官网获取资料） |
| `02:18 – 03:54` | USB 仿真器（USBi） | 介绍 `EVAL-ADUSB2EBZ` 功能与规格、Windows 驱动安装步骤、以及在 SigmaStudio 中添加 `USBi` 模块的方式 |
| `03:54 – 04:56` | 音频处理器与评估板 | 说明自制板卡、网购成品与官方评估板三条路线；展示 `EVAL-ADAU1701MINIZ` 及手册 `UG-072` 目录 |
| `04:56 – 07:10` | 软件演示：硬件配置 | 新建工程、拖入 `USBi` / `ADAU1701` / `E2Prom`、I2C 地址连线、查看 `IC 1` 寄存器与硬件资源面板 |
| `07:10 – 11:36` | 软件演示：原理图编程 | 在 `Schematic` 中搭建双声道输入、ADC 旋钮控音、多段 EQ、RMS 电平指示、DAC 输出并编译下载 |
| `11:36 – 13:29` | 进阶功能预览 | 介绍 `FIR`、`Crossover`、`Automatic EQ` 及 `Speaker Response : MLSSA` 导入频响曲线与仿真查看 |
| `13:29 – 13:50` | 结语 | 总结本期内容，预告后续分期逐步深入讲解 |

---

### 三、开发环境准备（三要素）

#### 1. SigmaDSP 音频处理器（芯片 / 开发板）

- **定位**：完全可编程的单芯片音频 DSP，可集成采样率转换器（ASRC）、ADC、DAC 与输出放大器，常用于车载与便携音频产品。
- **获取方式**：仅靠裸芯片无法开发，需要配套电路板，常见三种选择：
  1. **自己打板制作**：网上可找到参考原理图。
  2. **网购第三方成品板**：多参考官方评估板电路设计，可直接使用官方资料，性价比高、功能正常（UP 主本人演示即采用此类板子）。
  3. **ADI 官方评估板**：如 `EVAL-ADAU1701MINIZ`（资料最全，但价格相对较贵）。
- **官方评估板参考资料**（画面展示 `UG-072` 与 `EVAL-ADAU1701MINIZ` 文档）：
  - 手册目录涵盖：硬件框图、跳线与开关配置（`S1`、`S5`）、模拟输入/输出（`J5`/`J6`）、D 类功放输出（`J4`）、电源接口（`J2`）、控制端口（`J8`）、自启动 EEPROM、GPIO 接口、原理图、丝印布局及 BOM 清单。
  - *注：视频中 ADI 中文网页截图将手册标题显示为「UG-072：ADAU1401评估板用户指南」，实际紧跟其下对应的设计文件为 `ADAU1701微型评估板 (EVAL-ADAU1701MINIZ)`，查阅时以型号 `ADAU1701` 为准。*

#### 2. SigmaStudio 软件

- 在 ADI 官网 **SigmaDSP Processors: Software and Tools** 页面下载安装即可（视频跳过安装向导过程）。
- 特点：**图形化编程工具**，无需编写 C/汇编代码，通过拖拽和连线实现音频处理逻辑。

#### 3. USBi 仿真器（`EVAL-ADUSB2EBZ`）

- **作用**：类似于单片机开发中的下载器/仿真器，连接 PC 的 USB 口与 SigmaDSP 开发板的数据接口，用于通信、在线调试与程序下载。
- **连接链路**：`PC` —(USB)→ `USBi` —(I²C / SPI)→ `SigmaDSP 开发板`
- **硬件规格**（取自视频 PPT）：
  - 官方型号：`EVAL-ADUSB2EBZ`（可通过网购获得第三方兼容板，价格相对略贵）。
  - 接口与协议：兼容外部 SPI / I²C 连接头（Aardvark Header），支持 **SPI 与 I²C 通信**（用户可选）。
  - 供电与电平：`IOVDD` 可选 `3.3V` 或 `1.8V`，本体由电脑 USB 端口供电。
- **驱动安装步骤**（PPT 说明，注：文案沿用较早期 Windows 向导表述）：
  1. 用 USB 线将 USBi 板连接到 PC 空闲 USB 端口，等待系统弹出「发现新硬件向导」。
  2. 选择「从列表或特定位置安装」→「在这些位置查找最佳驱动程序」，勾选「包含以下搜索位置」。
  3. 浏览定位至默认目录：`C:\Program Files\Analog Devices Inc\Sigma Studio\USB drivers`，选中 `CyUSB.inf`。
  4. 若提示「本软件未通过 Windows 标志测试」，点击「仍然继续」完成安装。

---

### 四、SigmaStudio 操作演示详解

视频以 **ADAU1701**（采样率 `48 kHz`）为例，演示了从新建工程到完整音频链路运行的流程。

#### 1. 硬件配置（`Hardware Configuration` 标签页）

1. **新建工程**（示例工程名 `*Design 1`）。
2. **添加通信模块**：在左侧 `TreeToolBox` → `Communication Channels` 中拖入 `USBi`。
   - **状态指示**：模块顶部标题栏显示 **绿色（`USB`）** 表示 USBi 设备已正常连接识别；若为 **红色** 则表示未插好或未识别。
3. **添加芯片与存储**：在 `Processors (ICs / DSPs)` 中拖入：
   - `ADAU1701`（自动编号为 `IC 1`，最大程序长度 `1024`）
   - `E2Prom`（自动编号为 `IC 2`，可选；**仅在线调试时可不加**，需要将程序固化到板载 EEPROM 断电保存时才需要添加）
4. **连线与地址配置**：从 `USBi` 右侧蓝色引脚拉线连接至各器件左侧绿色引脚，系统会自动分配 I²C 地址：
   - 示例配置：`I2C 0x68 (104)` → `ADAU1701 (IC 1)`
   - 示例配置：`I2C 0xA0 (160)` → `E2Prom (IC 2)`
   - *（PPT 示意图中同时挂接了 `AD1940` 对应 `I2C 0x1 (1)` 作为多器件扩展示例）*
5. **查看硬件资源面板**：点击底部 `IC 1 - 170x\140x Register Control` 标签页，可图形化配置芯片内部硬件资源：
   - 模拟输入（`ADC_IN0` / `ADC_IN1`，静音/掉电控制）
   - 串口数字输入（`SDATA_IN0~3`，支持 I²S 格式、极性、字长等）
   - DSP 核心（`Program Length: 1x (1024 Instructions)`、`RAM Modulo: 8`）
   - 模拟输出（`DAC_OUT0~3`，对应 4 路 DAC / 2 组立体声）
   - 串口数字输出（`SDATA_OUT0~3`，支持 TDM、主/从模式等）
   - GPIO 复用引脚（`MP0` 等）

```mermaid
flowchart LR
    PC["PC (SigmaStudio)"] -->|USB| USBi["USBi (EVAL-ADUSB2EBZ)"]
    USBi -->|"I2C 0x68 (104)"| DSP["IC 1: ADAU1701"]
    USBi -->|"I2C 0xA0 (160)"| EEP["IC 2: E2Prom (可选/固化程序)"]
```

#### 2. 原理图图形化编程（`Schematic` 标签页）

切换到 `Schematic` 标签页，按信号流向拖拽并连接模块：

```mermaid
flowchart LR
    IN["Input1 (通道 0/1 模拟输入)"] --> VOL["SW vol 1 (2声道软件音量)"]
    ADC["ADC In1 (AUX_ADC_3)"] --> VOL
    VOL --> EQ["Mid EQ1 (2Ch 双精度多段EQ)"]
    EQ --> L1["1XRTA1 (左声道 RMS 电平表)"] --> DAC0["Output1 (DAC0)"]
    EQ --> L2["1XRTA1_2 (右声道 RMS 电平表)"] --> DAC1["Output1_2 (DAC1)"]
```

| 环节 | 模块 / 界面显示名 | 在工具箱中的大致路径 | 演示操作与要点 |
| :--- | :--- | :--- | :--- |
| 音频输入 | `Input1` | `IO` → `Input` → `Input` | 通道 `0`、`1` 为模拟输入（ADC）；`2`–`9` 共 8 路为 I²S 数字输入；演示勾选 `0`、`1` |
| 外部控音输入 | `ADC In1`（`AUX_ADC_3`） | `IO` → `GPIO` → `Input` → `Auxiliary ADC Input` | 提供 4 路辅助 ADC 可选，此处选 `AUX_ADC_3` 接入音量模块黄色控制端 |
| 音量控制 | `SW vol 1`（`SW Slew Rate: 12`） | `Volume Controls`（工具箱最下方） | 初始仅单声道，**右键增加通道**为双声道，分别接左右输入 |
| 均衡器（EQ） | `Mid EQ1` | `Filters` → `Second Order` → `Double Precision` → `2 Ch` → `Medium Size Eq` | 通过**右键 → `Grow Algorithm`** 扩展频段（下拉列表中可见支持多达 14 段，取决于 DSP 资源）；示例扩展为 6 段，可调中心频率、增益、滤波器类型与 Q 值并查看曲线 |
| 电平指示 | `1XRTA1` | `Level Detectors/Lookup Tables` → `Level Detectors` → `Single Band` → `Single Level Detector` | 显示范围 `-45dB ~ 3dB`（RMS）；运行后需点击模块上的 **`On` 开关**才会出现电平跳动 |
| 音频输出 | `Output1` / `Output1_2` | `IO` → `Output` → `Output` | ADAU1701 共 4 个模拟 DAC 输出口（`0/1/2/3`，对应两组立体声），演示分别选 `DAC0`、`DAC1` |

**实用操作技巧**：
- **快速复制模块**：选中已有模块直接 `Ctrl+C` / `Ctrl+V`（如复制第二个 `1XRTA1` 电平表），不必反复去左侧树形目录查找。
- **实时参数观察**：调节 EQ 滑块时，下方 `Capture` 窗口会实时显示发送给 DSP 的 `Safeload Write` 数据包（地址、值与字节数）。
- **编译与下载**：完成连线后，点击顶部工具栏的 **编译连接 / 编译下载** 图标即可将程序下发至 DSP 板卡运行。

---

### 五、进阶功能预览

视频末尾简要展示了 `SigmaStudio` 中更适合音响 DIY / 分频调试的内置模块（未展开细讲，留待后续分期）：

1. **`FIR` 滤波器与 `Crossover` 分频器**：位于 `Filters` 目录下，可直接拖拽搭建电子分频方案。
2. **`Automatic EQ`（自动均衡 / 分频设计）**：位于 `ADI Algorithms` → `Automatic EQ` 下，包含：
   - `Single Band Automatic EQ`
   - `Two-Way Automatic EQ`
   - `Three-Way Automatic EQ`
3. **`Speaker Response : MLSSA` 扬声器响应导入与仿真**：
   - 位于 `Schematic Design` 顶部工具目录。
   - 演示中导入本地 `.txt` 格式扬声器实测数据文件（`Speaker Response1`），配合 `Simulation Stimuli`（激励）与 `Simulation Probe`（探针），打开 `Simulated Response` 窗口即可实时查看 **`Magnitude`（幅频）**、**`Phase`（相频）** 与 **`Mag + Phase`（幅相叠加）** 曲线（横轴 `20 ~ 20000 Hz`，纵轴 `-15 ~ 15 dB`）。

---

### 六、评论区补充信息

> 摘录自视频发布后评论区中有参考价值的互动问答：

- **工具版本提示**：有观众提到「现在官方推荐 `SigmaStudio+`」，UP 主回复会逐步推进讲解。
- **`VisualDSP++` 与 `SigmaStudio` 的区别**：UP 主解释，`VisualDSP++` 偏向传统代码编程 IDE，而 `SigmaStudio` 是图形化编程工具，无需写代码，对非专业人士/音频 DIY 玩家更友好。
- **硬件关注点**：另有观众询问 `AUX_ADC_3` 硬件上如何连接（如电位器或按键）以及 `ADAU1452` 车载 DSP 应用（UP 主后续分期继续展开了 GPIO 调音与分频器实例）。


---

<a id="02_108_元件库与输入输出"></a>

## ADI Sigma Studio 元件库、输入输出 — 视频总结

> **原视频**：[ADI Sigma Studio元件库、输入输出—DIY音频功放(108)](https://www.bilibili.com/video/BV1ok4y1W7D4/)
> **UP 主**：废土科学实验室（小梦老师） | **发布时间**：2023-06-02 | **时长**：14:03（843 秒）
> **系列**：DIY 音频功放（108） / Sigma DSP 专题（2）
> **视频简介**：ADI官方对于SigmaStudio Toolbox给出的帮助信息，非常全面详细。大力推荐！！对于树形工具箱内控件的大致排列简单介绍。介绍IO控件库中，音频输入输出的使用，GPIO端口的使用，以及配置方法。
> **标签**：`音频` `制作` `DIY` `Sigma DSP` `Sigma Studio` `电子制作` `数字` `功放` `分频器` `科技猎手2023`

---

### 一、核心摘要

本视频是「废土科学实验室」**ADI Sigma DSP 专题**的第 2 期教程，正式进入 `SigmaStudio` 软件本身的使用讲解，重点覆盖官方帮助文档、`TreeToolBox` 元件库分类与 `IO` 输入输出及引脚复用配置：

1. **强推 ADI 官方 Wiki 文档**：`SigmaStudio Toolbox` 帮助页面（支持在软件内选中模块按 `F1` 直达）逐一说明了各算法模块的引脚定义、数据格式、界面编号与参数用途，非常适合作为案头查询手册。
2. **理清 `ADAU1701` 树形工具箱的 15 大分类**：以 `ADAU1701` 为例，从下往上按功能梳理 `Volume Controls`、`Sources`、`Mixers/Splitters`、`Level Detectors/Lookup Tables`、`IO`、`GPIO Conditioning`、`Filters`、`Basic DSP`、`Counters`、`Custom Algorithms`、`Advanced DSP` 与 `ADI Algorithms` 等目录，按英文分类名即可快速定位所需控件。
3. **掌握音频 `Input` / `Output` 与芯片硬件通道的对应关系**：`Input` 共 `0–9` 十路（`0–1` 为模拟 `ADC_IN0/1`，`2–9` 为 `I2S` 数字输入，对应 4 条 `SDATA_IN` × 左右声道）；`Output` 含 `DAC0–DAC3` 四路模拟输出和 `DIG0–DIG7` 八路数字输出（对应 4 条 `SDATA_OUT` × 左右声道）。
4. **掌握 `GPIO`、`AuxADC` 与 `MP0–MP11` 多功能引脚复用配置**：使用辅助 ADC（`AUX_ADC_0–3` 控音等）或数字音频串行口（`Sdata_in` / `Sdata_out` / `Bclk_in`）时，必须在 `Hardware Configuration → IC 1 - 170x\140x Register Control` 的 `GPIO` 面板中将对应 `MPx` 管脚切换到指定 `Direction` 激活复用，否则功能无法正常工作。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00 – 00:40` | 开场与回顾 | 回顾第 107 期 Sigma DSP 系统组成，引出本期开始讲解 SigmaStudio 元件库与最常用的输入输出功能 |
| `00:40 – 01:48` | 本期目录与 PPT 概览 | 展示本期四大板块（官方资源、元件库、输入输出库、软件操作演示），预览 Wiki 网址、15 大元件库清单、`IO` 库目录与 GPIO 配置面板 |
| `01:48 – 03:29` | 官方资源演示（ADI Wiki） | 浏览 `SigmaStudio Toolbox` 官方 Wiki，依次点开 `ADI Algorithms` 与 `Automatic Speaker EQ`，演示引脚说明表、`Source Tab` 与 `Target Response Tab` 的编号对照说明 |
| `03:29 – 08:25` | 元件库分类梳理 | 在 `SigmaStudio` 的 `TreeToolBox`（`ADAU1701`）中，从下往上依次展开演示各大控件类别及代表模块 |
| `08:25 – 10:42` | 音频输入/输出与硬件映射 | 拖入 `Input` 与 `Output` 控件，结合 `Hardware Configuration` 芯片框图说明模拟/数字通道数量及 I2S 双声道复用 |
| `10:42 – 11:36` | `GPIO` 与 `AuxADC` 控件 | 展开 `IO → GPIO`，拖入 `Auxiliary ADC Input`（`ADC In1`）与 `General Purpose Input`（`GPI1`），概览通用 IO 与接口读写模块 |
| `11:36 – 13:26` | `MP0–MP11` 引脚复用配置 | 在寄存器控制面板演示 `MP0`、`MP1`、`MP5`、`MP8`、`MP9` 下拉选项，实操激活 `Input Sdata_in0` 与 `ADC3` 并观察寄存器值变化 |
| `13:26 – 14:03` | 总结与预告 | 提醒务必在 `GPIO` 面板激活复用功能；预告后续分期介绍实用与有趣的算法控件 |

---

### 三、官方帮助资源：ADI Wiki（强烈推荐）

- **官方网址**（PPT `01:00` 展示）：
  ```text
  https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox
  ```
- **快捷访问方式**：在 `SigmaStudio` 中**选中任意算法模块后按 `F1`**，大多数情况下可直接跳转至该模块对应的 Wiki 帮助页（Wiki 首页说明）。
- **页面结构亮点**（以 `ADI Algorithms → Automatic Speaker EQ` 为例，`02:20 – 03:25`）：
  1. **引脚说明表（Input / Output Pins）**：明确给出单/双/三分频等模式下每个引脚的名称、数据格式（如 `decimal - audio`）与功能描述：
     - `One Speaker System`：`Pin 0: Audio Out`
     - `Two Speaker System`：`Pin 0: Audio Out, Low Band`、`Pin 1: Audio Out, High Band`
     - `Three Speaker System`：`Pin 0: Audio Out, Low Band`、`Pin 1: Audio Out, Mid Band`、`Pin 2: Audio Out, High Band`
  2. **界面功能分块编号详解**：对 `Source Tab`（支持单行脉冲响应数据及 `MLSSA file format` 频响文件）和 `Target Response Tab` 的界面截图都标注了数字序号（如 `1–11`、`1–7`），下方按编号逐项解释每个工具、滑块与曲线的用途（如 `Pointer Tool`、`Gain Sliders`、`Individual Band Target Graph`、`Cutoff Points` 等）。
  3. **芯片相关性说明**：Wiki 明确指出 *“The available blocks will depend on the DSP processor(s) used in the project”*，不同型号 DSP 在软件中可见的元件库类别会有所差异。

> **Wiki 页面显示但 `ADAU1701` 工具箱未包含的分类**（画面 `02:00 – 02:10`）：
> - `Frequency Domain`（仅 `ADAU145x`、`ADAU146x`、`ADSP-2158x`、`ADSP-SC58x` 支持）：`FFT`、`IFFT`、`Windows`
> - `Master Control Port`（仅 `ADAU145x`、`ADAU146x`）：`I2C Writes/Reads`、`SPI Writes/Reads` 等
> - `Multi Rate Processing`（仅 `ADAU145x`、`ADAU146x`）：`Upsample`、`Downsample`、`Synchronous SRC`
> - `Miscellaneous`（仅 `ADSP-2158x`、`ADSP-SC58x`）：`PCM/PCMx Converters`
> - 另有 `System`、`Licensed Algorithms`

> **Wiki `ADI Algorithms` 页面列出的部分内置算法**（画面 `02:20`）：
> `ADI Surround`、`ADI Virtual`、`Automatic Speaker EQ`、`Automatic Volume Control`、`Dynamic Bass Boost`、`Dynamic Enhancement`、`Enhanced Stereo Capture (ESC)`、`Flanger`、`Generic Gain Envelope`、`Loudness (Low and High)`、`Loudness (Low and High) External Control`、`Loudness (Lower End)`、`Midnight Mode`、`Mono2Stereo`、`Noise Removal (ADAU144x, ADAU176x)`、`Offline Microphone Match`、`Phat-Stereo`、`Pitch Modification`、`Reverb`、`Superbass`、`SuperPhat`、`Vocal Chorus`、`Voice Activity Detector`。

---

### 四、`TreeToolBox` 元件库分类总览（以 `ADAU1701` 为例）

在 `Schematic` 视图左侧的 `TreeToolBox` 顶部是通用绘图/仿真辅助项（`Schematic Design`）：`User Image`、`User Comment`、`Hierarchy Board`、`Hierarchy Input`、`Hierarchy Output`、`Simulation Probe`、`Simulation Stimuli`、`T Connection`、`Speaker Response : MLSSA`。

其下 `(IC 1) ADAU1701` 按字母序包含 **15 大元件分类**（UP 主演示时按**从下往上**顺序逐一浏览）：

| # | 分类名称 | 视频中展开的子目录 / 演示控件 | 用途概览 |
| :--- | :--- | :--- | :--- |
| 1 | `ADI Algorithms` | `Surround & 3D Audio`、`Pitch Modification`、`Dynamic Bass`、`Effects`、`Loudness`、`SubHarmonic Synth`、`Automatic EQ`、`Beam Forming` | ADI 专有增强音频算法（环绕、响度、重低音、自动均衡/分频、混响等） |
| 2 | `Advanced DSP` | `Dynamic Mixers`（`Dual Graph` / `Single Graph`）、`Transforms`、`Unclassified` | 进阶 DSP 算法（动态混合、变换等） |
| 3 | `Basic DSP` | `Arithmetic Operations`、`Logic`、`DSP Functions`（`Delay`、`Real Time Display`、`DSP Readback`、`Value Hold`、`Feedback`）、`Index LUT`、`Adjustable Gain` | 最常用的基础运算：加减乘除、逻辑操作、延时、反馈、数值保持、回读、实时显示、查表等 |
| 4 | `Counters` | `Stop Watches`、`Counters` | 计数与秒表计时模块 |
| 5 | `Custom Algorithms` | `Second Order`（`Double Precision` / `Single Precision`） | 自定义算法（如单/双精度二阶滤波算法） |
| 6 | `Dynamics Processors` | *未展开*（Wiki 列出：`Single-Band Compressors`、`Multi-Band Compressors`、`Limiters`） | 动态范围处理：压缩器、限幅器 |
| 7 | `Filters` | `Nth Order`、`Miscellaneous`、`Second Order`、`First Order`、`FIR`、`Crossover` | 核心滤波器库：一阶/二阶/N 阶、FIR、分频器等 |
| 8 | `GPIO Conditioning` | `PushButton`、`Volume Control`、`Rotary Encoder`、`Software Debounce`、`Unclassified` | 硬件交互信号调理：按键、旋钮音量控制、旋转编码器、软件消抖 |
| 9 | `IO` | `GPIO`（输入/输出）、`Input`（`Input`）、`Output`（`Output`） | 音频输入输出、通用 GPIO、辅助 ADC 及接口读写（**本期重点**） |
| 10 | `Level Detectors/Lookup Tables` | `Look Up Tables`、`Signal Detect`、`Level Detectors`（`Multiple Bands`、`Single Band` → 演示拖出 `1X RTA1` RMS 电平表） | 信号存在检测、RMS 电平检测/指示表、查找表 |
| 11 | `Mixers/Splitters` | `Mixers`（`NxM Control`、`Single Control`、`Stereo Mixer`、`8 Ch`、`3 Ch`、`2 Ch`、`Multiple Control`）、`Splitters` | 信号混音/混合与分路（分配）——*注：UP 主口述误读为「混响」，详见第六节勘误* |
| 12 | `Muxes/Demuxes` | `State Machine`、`Demultiplexers`、`Multiplexers`、`Cross Fade` | 多路选择/信号分支合并、状态机与淡入淡出切换 |
| 13 | `Non Linear Processors` | `Clippers`（拼图 `05:20` 可见；Wiki 列出 `Soft` / `Hard` / `Asymmetric`） | 非线性削波处理（软/硬/不对称削波等） |
| 14 | `Sources` | `Chime`、`DC`、`Oscillators`（`Beep Sources`、`Pulse with dynamic duty cycle`、`Sawtooth wave`、`With Phase`、`Sine Tone`、`Square wave`、`Triangle wave`）、`Linear Sweep`、`Logarithmic Sweep`、`Switch (0, 1)`、`Voltage Controlled`、`White Noise`、`String Sound Synthesis` | 各类内部信号源（演示拖出 `Tone1` 500.01 Hz 正弦波与 `W Noise1` 白噪声发生器） |
| 15 | `Volume Controls` | `Mute`、`Adjustable Gain`（`Single/Multiple Controls`、`Shared Slider`、`Ext Control` → `Clickless SW Slew`）、`Surround`、`Unclassified` | 静音、滑条增益、外部控制音量（演示拖出 `SW vol 1`，带 `SW Slew Rate: 12` 及外部控制端） |

> 另注：`Level Detectors → Single Band` 目录下可见 `Single Level Detector`、`Single Level Detector w ...`、`Low Data Instructions` 等子项（受限于分辨率，未完全展开的后半名不做猜测）。

---

### 五、`IO` 控件库与 `MP0–MP11` 引脚复用配置

#### 1. `IO` 目录结构

```text
IO
├── GPIO
│   ├── Input
│   │   ├── General Purpose Input   （通用数字输入，拖出后如 GPI1 / GPIO_0）
│   │   ├── Interface Read          （接口寄存器读取）
│   │   └── Auxiliary ADC Input     （辅助 ADC 输入，拖出后如 ADC In1 / AUX_ADC_0）
│   └── Output
│       ├── General Purpose Output  （通用数字输出，可用于驱动 LED 等）
│       └── Interface Write         （接口寄存器写入）
├── Input
│   └── Input                       （音频输入模块，含 0–9 共 10 个通道）
└── Output
    └── Output                      （音频输出模块，下拉可选 DAC0–3 / DIG0–7）
```

#### 2. 音频输入输出通道与芯片硬件映射

```mermaid
flowchart LR
    subgraph IN_HW["ADAU1701 硬件输入与控制端"]
        ADC_IN["ADC_IN0 / ADC_IN1 (2路模拟)"]
        SD_IN["SDATA_IN0–SDATA_IN3 (4线I2S，8声道)"]
        AUX_IN["AUX_ADC_0–3 (4路控制用AD)"]
        GPI_HW["GPIO_0–11 (通用数字输入)"]
    end

    subgraph SCH["Schematic 原理图控件"]
        IN_BLK["Input1 (通道 0–1 / 2–9)"]
        AUX_BLK["ADC In1 (AUX_ADC_0)"]
        GPI_BLK["GPI1 (GPIO_0)"]
        CORE["DSP Core (1024 Instructions)"]
        OUT_BLK["Output1 (DAC0–3 / DIG0–7)"]
    end

    subgraph OUT_HW["ADAU1701 硬件输出端"]
        DAC_OUT["DAC_OUT0–DAC_OUT3 (4路模拟)"]
        SD_OUT["SDATA_OUT0–SDATA_OUT3 (4线I2S，8声道)"]
    end

    ADC_IN --> IN_BLK
    SD_IN --> IN_BLK
    AUX_IN --> AUX_BLK
    GPI_HW --> GPI_BLK
    IN_BLK --> CORE
    AUX_BLK --> CORE
    GPI_BLK --> CORE
    CORE --> OUT_BLK
    OUT_BLK --> DAC_OUT
    OUT_BLK --> SD_OUT
```

| 控件 | 选项 / 通道 | 数量 | 对应硬件资源 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| **`Input`** | `0`、`1` | 2 路 | `ADC_IN0`、`ADC_IN1` | 默认勾选启用，右侧为**蓝色菱形**音频输出端 |
| **`Input`** | `2` – `9` | 8 路 | `SDATA_IN0` – `SDATA_IN3` | 默认未勾选（灰色）；4 条 `I2S` 数据线，每条含 L/R 左右声道，共 8 路数字输入 |
| **`Output`** | `DAC0` – `DAC3` | 4 路 | `DAC_OUT0` – `DAC_OUT3` | 模拟音频输出；左侧为**绿色菱形**音频输入端 |
| **`Output`** | `DIG0` – `DIG7` | 8 路 | `SDATA_OUT0` – `SDATA_OUT3` | 数字音频输出；4 条 `I2S` 数据线 × 左右声道，共 8 路数字输出 |
| **`Auxiliary ADC Input`**（`ADC In1`） | `AUX_ADC_0` – `AUX_ADC_3`（UP 主口述 0–3） | 4 路 | `MP` 复用的 `ADC0–ADC3` | **橙红色/橘黄色菱形**控制输出端，可连接 `SW vol 1` 等外部控音模块的控制端（接入电位器旋钮等） |
| **`General Purpose Input`**（`GPI1`） | 如 `GPIO_0` | — | `MP` 复用的通用输入口 | 用于读取按键、开关等数字电平信号 |

> **硬件配置界面补充参数**（`f_0620`、`f_0700`）：
> - `Audio ADCs`：提供 `Mute` 按钮、`Power Down` 勾选框；`Audio DACs`：提供 `Mute` 与 `Power Down 0–3`。
> - `Serial Input`：协议下拉默认 `I2S`，含 `LRCLK polarity` 与 `BCLK data change` 极性设置。
> - `Serial Output 1 (channels 0-7)`：默认从模式（`Master Mode` 未勾选），`Frame Sync Type: LRCLK`、`Frame Sync Freq: internal clock/1`、`MSB Position: delay by 1`、`Word length: 24 bits`、`BCLK Frequency: internal clock/1`，另有 `TDM Enable` 选项；画面右侧引脚排布顺序自上而下为 `SDATA_OUT1`、`SDATA_OUT2`、`SDATA_OUT3`、`SDATA_OUT0`。
> - `DSP Core`：`Program Length: 1x (1024 Instructions)`、`RAM Modulo: 8`、`Zero In/Out Registers`。
> - `Control ADC`（面板左下）：`Enable` 默认勾选，`Forced by SPI` 默认未勾选。

#### 3. `MP0–MP11` 多功能引脚复用配置（重点）

```mermaid
flowchart TD
    A["1. 在 Schematic 中拖入 IO / GPIO / AuxADC 控件"] --> B["2. 选择具体通道 (如 Input 2-9 / AUX_ADC_x / GPIO_x)"]
    B --> C["3. 切换至 Hardware Configuration 标签页"]
    C --> D["4. 在 IC 1 Register Control 的 GPIO 面板找到对应 MPx"]
    D --> E["5. 通过 Direction 下拉菜单选择所需复用功能"]
    E --> F["6. 确认右侧 MpCfg0 / MpCfg1 寄存器值已更新并下载到硬件"]
```

`GPIO` 配置面板包含 `Forced By SPI` 勾选框、`Debounce` 消抖时间下拉（默认 `20ms`），以及 `MP0`–`MP11` 共 **12 个多功能管脚**（列项：`Pin`、`Value`、`Direction`、`Inv`）。视频中逐个点开演示的引脚选项如下：

| 引脚 | 下拉菜单可见全部选项（画面核对） | 视频演示选中项与寄存器变化 |
| :--- | :--- | :--- |
| **`MP0`** | `Input GPIO Debounce` / `Input GPIO No Debounce` / `Output GPIO` / `Output GPIO Open Collector` / **`Input Sdata_in0`** / `Reserved0` / `Reserved1` / `NA` | 设为 **`Input Sdata_in0`** → `MpCfg0`（地址 `2080`）由全 `0` 变为 `b 000000000000000000000100` |
| **`MP1`** | `Input GPIO Debounce` / `Input GPIO No Debounce` / `Output GPIO` / `Output GPIO Open Collector` / **`Input Sdata_in1`** / `Reserved0` / `Reserved1` / `NA` | 仅展示选项 |
| **`MP5`** | `Input GPIO Debounce` / `Input GPIO No Debounce` / `Output GPIO` / `Output GPIO Open Collector` / **`Input Bclk_in`** / `NA` / `Reserved1` / `NA` | 仅展示选项 |
| **`MP8`** | `Input GPIO Debounce` / `Input GPIO No Debounce` / `Output GPIO` / `Output GPIO Open Collector` / **`Output Sdata_out2`** / `NA` / `NA` / **`ADC3`** | 设为 **`ADC3`** → `MpCfg1`（地址 `2081`）由全 `0` 变为 `b 000000000000111100000000`（且 `Inv` 自动勾选置灰） |
| **`MP9`** | `Input GPIO Debounce` / `Input GPIO No Debounce` / `Output GPIO` / `Output GPIO Open Collector` / **`Output Sdata_out3`** / `Reserved0` / `Reserved1` / **`ADC0`** | 仅展示选项 |

> *其余未在视频中展开下拉菜单的 `MP` 引脚复用功能，请以 `ADAU1701` 官方数据手册为准。*

相比单片机在 `Keil` 中编写大量寄存器初始化代码才能启用引脚复用，`SigmaStudio` 只需在下拉列表中勾选对应功能即可同步修改 `MpCfg0`（地址 `2080`、`MP0–MP5`）/ `MpCfg1`（地址 `2081`、`MP6–MP11`）寄存器，非常直观高效。

---

### 六、实用技巧、易错点与勘误说明

#### 实用技巧
1. **善用 `F1` 快捷查文档**：在原理图中选中某个算法模块直接按 `F1`，即可跳转 ADI 官方 Wiki 查引脚、数据格式与界面参数解释。
2. **先看英文大类再找控件**：无需死记所有子模块名称，记住 `TreeToolBox` 的 15 大类英文含义（如音量去 `Volume Controls`、滤波去 `Filters`、信号源去 `Sources`、外部旋钮按键去 `GPIO Conditioning` / `IO`），即可按类检索。
3. **旋钮控音别选错 ADC**：主音频输入用 `IO → Input` 的 `0/1`（`ADC_IN0/1`），接电位器做音量/参数控制的辅助 AD 应使用 `IO → GPIO → Input → Auxiliary ADC Input`（`AUX_ADC_0–3`）。

#### 易错点
- **忘记在 `GPIO` 面板激活复用功能**：这是新手最常踩的坑——即便在 `Schematic` 中拖出了 `Input` 的数字通道（`2–9`）、`Output` 的 `DIG0–7`、`AUX_ADC` 或 `GPIO`，**如果不回到 `Hardware Configuration` 的 `GPIO` 面板将对应 `MPx` 设为对应功能，该功能无法正常工作**。
- **区分数字音频通道与物理数据线数量**：`SDATA_IN0–3` 和 `SDATA_OUT0–3` 虽然各有 4 根物理数据线，但每根 `I2S` 线承载左右两个声道，因此在原理图里对应 **8 路数字输入 / 8 路数字输出**。

#### 口述笔误 / 画面差异说明
1. **`Mixers/Splitters` 误读为「混响」**：视频约 `05:35 – 05:45` 处，UP 主指向 `Mixers/Splitters` 时口述称「混响」，但紧接着正确解读了其下两类子目录为「混合（`Mixers`）」和「分开（`Splitters`）」。实际该目录为**混音器/分路器（分配器）**；真正的混响效果（`Reverb`）位于 `ADI Algorithms` 下。
2. **控制端菱形引脚颜色表述**：UP 主口述将 `SW vol 1` 与 `ADC In1`（`AUX_ADC_0`）的控制端称为「黄色端口」，实际软件画面中呈现为**橙红色/橘黄色菱形**（与 `Input1` 的蓝色输出端、`Output1` 的绿色输入端明显区分，二者在逻辑上对应相连）。

---

### 七、评论区补充信息

本集评论区共摘录以下有技术价值的问答与补充：

1. **官方 Wiki 网址访问 403 问题**
   - 观众「全球阿斯」提问：官方资源网址是否需要代理，打开提示 `403 forbidden`？
   - UP 主「废土科学实验室」回复：**不需要**（若偶遇 403 可尝试更换网络或浏览器再访问）。
2. **分频后高低音相位调节**
   - 观众「风中的猫1979」提问：`SigmaStudio` 里是否提供分频后高低音相位的调节设置？
   - UP 主回复：**有**。
3. **仿真 / 示波器出波形的前提**
   - 观众「数字猛犸」提问：使用示波器等功能仿真时，是否必须提前连接 Sigma DSP 硬件（否则调不出波形）？
   - UP 主回复：**要连硬件**。
4. **`ADAU1701` 与 `ADAU1452` 对 FFT 频谱分析的支持差异（与官方 Wiki 印证）**
   - 观众「无言猫猫头」提问：在软件中 `ADAU1701` 能否通过 FFT（快速傅里叶变换）做频谱分析？
   - UP 主回复：DSP 芯片理论上可做 FFT 编程，但 `SigmaStudio` 里没有可简单拖拽调用的此类模块（针对 `ADAU1701` 而言）。
   - 观众「icanfly1st」补充：以 **`ADAU1452`** 为例，拖入 `Hardware Configuration` 后会多出 `Schematic` 和 `Block Schematic` 两个标签页，**`FFT` 和 `IFFT` 位于 `Block Schematic` 页的 `Frequency Domain` 下**。
   - *交叉核对*：这与本视频 `02:00` 画面展示的 ADI 官方 Wiki 完全吻合——`Frequency Domain (FFT, IFFT, Windows)` 仅标注支持 **`ADAU145x`、`ADAU146x`、`ADSP-2158x` 和 `ADSP-SC58x`**，不支持 `ADAU1701`。


---

<a id="03_109_去除直流和噪声"></a>

## ADI Sigma Studio 去除直流和噪声 — 视频总结

> **原视频**：[ADI Sigma Studio去除直流和噪声—DIY音频功放(109)](https://www.bilibili.com/video/BV1wh4y1V7yE/)
> **UP 主**：废土科学实验室（小梦老师） | **发布时间**：2023-06-11 | **时长**：15:52（952 秒）
> **系列**：DIY 音频功放（109） / Sigma DSP 专题（3）
> **视频简介**：介绍Sigma Studio中real time display显示模块，DC-Blocking直流阶段，RMS（限幅器/压缩器），通过实际操作演示其用法，通过切换开关，展示其效果。（*注：简介中「直流阶段」为「直流截断」之笔误。*）
> **标签**：`音频` `DIY` `是老师，也是UP主` `Sigma DSP` `Sigma Studio` `电子制作` `功放` `噪声` `直流` `分频器` `是老师，也是UP主！`

---

### 一、核心摘要

本视频是「废土科学实验室」**ADI Sigma DSP 专题**的第 3 期教程，基于 `ADAU1701`（`48 kHz`）工程，讲解并实操演示 `SigmaStudio` 中的三个实用模块：

1. **实时波形调试（`Real Time Display`）**：位于 `Basic DSP → DSP Functions`，功能类似示波器，用于调试时观察信号波形；默认 `Format` 为 `0.0` 时可能只显示直线，需按数据格式调整（演示中调为 `9.0`）且**必须连接 DSP 硬件**下载运行后才能读出波形。
2. **直流分量滤除（`DC Blocking`）**：位于 `Filters → Miscellaneous`，用于去除音频信号中可能存在的直流电。实测在 `0.01 Hz`（近似直流）下直通接近满幅漂移，经过 `DC Blocking` 后直接归零；而在 `2 Hz` 极低频交流下仍有轻微衰减，符合高通滤波器斜率滚降特性。
3. **动态范围处理（`RMS`）**：位于 `Dynamics Processors → RMS`，通过编辑 `Compression Curve`（输入-输出电平曲线）并配合 `RMS TC`、`Hold`、`Decay`、`Soft Knee` 参数，可灵活实现**限幅（Limiter）、压缩（Compressor）、向下扩展/噪声门（Noise Gate，即抑制底噪）**以及小幅增益提升。
4. **AB 对比搭建技巧**：使用 `T Connection` 分路配合无爆音开关 `Mono Switch Nx1`，将「直通支路」与「处理支路」接入同一个 `Real Time Display`，便于实时切换对比处理前后效果。
5. **官方参考资料**：提供 ADI Wiki 上的 [`SigmaStudio Toolbox`](https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox) 官方文档链接，用于查阅各工具箱模块参数说明。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00 – 00:44` | 开场与本期目录 | 介绍期数（DIY 音频功放 109 / Sigma DSP 3），列出四大内容：显示模块、`DC-Blocking`、`RMS`、软件操作演示 |
| `00:44 – 00:55` | 官方资源网址 | 展示 ADI Wiki `SigmaStudio Toolbox` 文档网址（`https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox`） |
| `00:55 – 01:35` | 显示模块介绍 | 讲解 `Real Time Display` 所在路径与调试用途（类似示波器，正式工程可移除） |
| `01:35 – 02:33` | `DC-Blocking` 介绍 | 讲解 `DC Blocking` 所在路径（`Filters → Miscellaneous` 杂项分类）及其去除直流的功能 |
| `02:33 – 04:15` | `RMS` 模块介绍 | 展示 `Dynamics Processors → RMS` 工具箱树、参数面板及官方英文说明表、默认限幅曲线示意图 |
| `04:15 – 06:00` | 演示 1：波形显示 | 在 `ADAU1701`（`48 kHz`）工程拖入 `Sine Tone`（初始 `500.01 Hz`）和 `Real Time Display`，下载后将 `Format` 由 `0.0` 调为 `9.0` 显示波形 |
| `06:00 – 08:47` | 演示 2：`DC-Blocking` | 接入 `T Connection`、`DC Blocking`、`Mono Switch Nx1`；依次用 `1 Hz`、`5 Hz`、`0.01 Hz`（近似直流）、`2 Hz` 对比直通与去直流效果 |
| `08:47 – 11:36` | 演示 3：`RMS` 曲线编辑 | 拖入 `RMS (no gain)` 并打开 `Compression Curve`；演示拖拽节点、右键菜单各项功能及塑形限幅/小信号衰减曲线 |
| `11:36 – 12:08` | 演示 4：更换信号源 | 将信号源替换为带相位与增益控制的 `Sine Tone with Phase and Gain`，重新连线并下载至硬件 |
| `12:08 – 15:04` | 演示 5：实测 `RMS` 效果 | 在 `1 Hz / 0°` 下分别输入 `-20 dB` 与 `0 dB`，切换开关对比处理前后波形，并演示节点拉高放大、拉低抑制底噪、右上平顶 `-20 dB` 限幅 |
| `15:04 – 15:52` | 总结与结语 | 回顾 `RMS` 限幅/降噪、`DC-Blocking` 去直流与 `Real Time Display` 调试显示，预告下期课程 |

---

### 三、本期环境与核心模块总览

- **软件与芯片平台**：`Analog Devices - SigmaStudio`（工程窗口 `[Design 1]`），目标器件 `(IC 1) ADAU1701`，系统采样率 `48 kHz`（工程底部状态栏显示 `Active: Downloaded`）。
- **官方工具箱参考文档**：`https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox`（画面截图标题为 `SigmaStudio Toolbox`，提示该修订版 `29 Jul 2020 02:28` 由 Joshua Berlin 审核，并注明 `This is an old revision of the document!`）。

#### 模块清单与路径速查

| 模块名称 | TreeToolBox 完整路径 | 演示中实例名 | 核心用途 | 是否保留在最终音频流 |
| :--- | :--- | :--- | :--- | :--- |
| `Real Time Display` | `Basic DSP → DSP Functions → Real Time Display` | `RealTimeDisplay1` | 实时波形显示（类似示波器，仅调试观察） | 否 |
| `DC Blocking` | `Filters → Miscellaneous → DC Blocking` | `DCB1` | 滤除信号中的直流分量（高通阻直） | 是 |
| `RMS (no gain)` | **实操路径**：`Dynamics Processors → RMS → Standard Resolution → Lower Range (-90 to +6 dB) → No Post Gain → Mono → No Ext Detector Input → RMS (no gain)`<br>*（PPT 截图展示的是 `Full Range (-90 to +24 dB)` 分支）* | `Compressor1` | 均方根动态处理（压缩 / 限幅 / 噪声门 / 提升） | 是 |
| `Sine Tone` | `Sources → Oscillators → Sine Tone` | `Tone1` | 基础正弦波测试源（仅频率与 `on / off` 开关） | 调试用 |
| `Sine Tone with Phase and Gain` | `Sources → Oscillators → With Phase → Sine Tone with Phase and Gain` | `Tone1` | 增强正弦波测试源（支持频率、相位 `°`、增益 `dB`） | 调试用 |
| `T Connection` | `Schematic Design → T Connection` | `T1` | 信号分路节点（一分多路，直连导线不可直接分叉） | 辅助连线 |
| `Mono Switch Nx1` | `Muxes/Demuxes → Multiplexers → Switch → Clickless SW Slew → 1 Ch → Mono Switch Nx1` | `Nx1-1` | 单声道无爆音多选一开关（用于 AB 对比切换） | 调试切换用 |

#### 演示工程 AB 对比信号流拓扑

```mermaid
flowchart LR
    subgraph DemoDC["演示 2：DC-Blocking 去直流对比"]
        S1["Sine Tone (Tone1)"] --> T1["T Connection (T1)"]
        T1 -->|"处理支路"| DCB["DC Blocking (DCB1)"]
        DCB --> SW1["Mono Switch Nx1 (Nx1-1)"]
        T1 -->|"直通支路"| SW1
        SW1 --> RTD1["Real Time Display (RealTimeDisplay1)"]
    end
```

```mermaid
flowchart LR
    subgraph DemoRMS["演示 4-5：RMS 动态处理对比"]
        S2["Sine Tone with Phase and Gain (Tone1)"] --> T2["T Connection (T1)"]
        T2 -->|"处理支路"| RMS["RMS no gain (Compressor1)"]
        RMS --> SW2["Mono Switch Nx1 (Nx1-1)"]
        T2 -->|"直通支路"| SW2
        SW2 --> RTD2["Real Time Display (RealTimeDisplay1)"]
    end
```

---

### 四、实时波形显示模块（Real Time Display）

#### 1. 定位与功能
- 位于 `Basic DSP → DSP Functions → Real Time Display`（同目录下还有 `Delay`、`DSP Readback`、`Value Hold`、`Feedback`）。
- 正式音频链路中一般不需要它，但在**开发调试阶段**非常实用，功能类似于简易示波器，可将 DSP 内部节点信号实时绘成波形。

#### 2. `Real Time Plot` 窗口控件说明

通过双击模块上的 `Graph` 按钮打开 `Real Time Plot for RealTimeDisplay1` 窗口，画面可见以下控件：

| 控件 | 演示设置 | 功能说明 |
| :--- | :--- | :--- |
| `Format`（旋钮） | 初始 `0.0` → 调至 `9.0` | 数字显示格式（整数位/小数位）；UP 主说明 DSP 内部存在定点格式（留待后续专题详讲） |
| `Time Span`（旋钮） | `1 sec` | 水平时间窗宽度（横轴跨度，单位毫秒 `ms`） |
| `Start` / `Stop` / `Reset` | 运行中点击 `Start` | 启动、停止、重置波形采集 |
| `Continuous Read` | 勾选 | 连续读取模式（不勾选时非连续） |
| `Multiplier` | `1` | 纵轴显示倍率 |
| `Y-Axis Control` | `Y Max: 16` / `Y Min: -16` | 手动设置纵坐标上下限；底部有 `Link Format` 复选框 |

#### 3. 实操现象与技术补充

> [!NOTE]
> - 初始刚打开窗口时 `Format` 为 `0.0`，画面中仅有一条贴近 `0` 的蓝色直线；将 `Format` 旋钮调至 **`9.0`** 后即可看到清晰的正弦波。
> - 细看 `05:40` 画面：信号源为 `500.01 Hz`，在 `1 sec` 时间窗内却仅显示出约 1 个完整周期。这是由于 `Real Time Display` 并非高速硬件采集卡，而是 PC 通过 USBi 仿真器周期性轮询 `Readback` 寄存器抽样绘制的（采样率远低于 `48 kHz`），高频信号会出现**欠采样混叠**。因此 UP 主在后续演示中特地把信号频率降到 **`0.01 Hz`、`1 Hz`、`2 Hz`、`5 Hz`**，以便在 `1 sec` 窗内直观看到真实波形轮廓与幅值变化（即使 `5 Hz` 画面也已呈现轻微折线）。

---

### 五、直流截断模块（DC Blocking）

#### 1. 路径与作用
- 位于 `Filters → Miscellaneous → DC Blocking`（模块图标与实例名 `DCB1`）。
- 同一级 `Filters` 下还有 `Nth Order`、`Second Order`、`First Order`、`FIR`、`Crossover` 等按阶数或类型划分的滤波器；`Miscellaneous` 意为「杂项」，用来收纳其他不易归类的滤波模块（同目录还包含 `State Variable (Q/F input)`、`Tracking Filter`、`De-Emphasis`、`State Variable`、`State Variable (Q input)`、`Pinking`）。
- 核心作用：**去除音频信号中可能存在的直流分量（DC Offset）**，防止直流偏置进入后级功放和扬声器单元造成发热或偏心。

#### 2. AB 对比实验结果

通过 `T1` 分路、`DCB1` 与直通线分别接入 `Nx1-1` 开关，改变 `Tone1` 频率并切换对比，观察到如下结果：

| 测试频率 (`Tone1`) | 直通支路波形 | 经 `DC Blocking (DCB1)` 支路波形 | 现象解读 |
| :--- | :--- | :--- | :--- |
| `5 Hz`（交流） | 满幅正弦波（`±16` 附近，约 5 个周期/秒） | 几乎无变化 | 交流信号正常通过（因读回率低略显折线） |
| `2 Hz`（极低频交流） | 满幅正弦波（峰值接近 `±16` 上下沿） | 幅值有**轻微衰减** | 进入高通滤波过渡带，开始受到衰减 |
| `0.01 Hz`（近似直流） | 近似水平直线（约 `+9.60` 附近缓慢变化） | 几乎完全压平归 **`0`** | 直流分量被有效截断去除 |

> [!TIP]
> UP 主特别强调：**`DC Blocking` 不是「一刀切」的砖墙滤波器**。它在极低频段存在一定斜率的缓坡滚降（高通特性），因此极接近 `0 Hz` 的准直流（如 `0.01 Hz`）会被彻底滤除，而 `2 Hz` 这类极低频交流也会有轻微衰减。

---

### 六、RMS 动态处理模块（压缩 / 限幅 / 噪声门）

#### 1. 模块定位与官方参数说明

在 `SigmaStudio` 工具箱中，`Dynamics Processors`（动态处理器）包含 `Envelope`、`Peak`、`External Gain Output`、`Combo: RMS + Peak`、`RMS` 等大类，各类压缩器操作逻辑相似。`RMS`（Root Mean Square，均方根）在此处并非单纯的仪表，而是**基于信号 RMS 能量检测的动态范围处理器**，既能压低大信号（限幅/压缩），也能衰减极小信号（降噪/噪声门），还可以向上抬高曲线实现增益放大。

以下参数表依据视频 `02:50`（PPT 官方英文截图）与 `09:20`（实操面板）核对整理：

| 参数 / 按钮 | 演示默认值 | 官方英文说明（原图核对） | 中文含义与要点 |
| :--- | :--- | :--- | :--- |
| `RMS TC (dB/s)` | `121` | `Controls the time constant (TC) in dB/second that is used for calculating the RMS input value. The time constant determines how rapidly the compressor will respond to input signal level changes, e.g., the "Attack" time. Larger values result in faster response times.` | **启动/响应时间常数**（单位 `dB/s`），类似 Attack（启动时间）；决定压缩器对输入电平变化的响应快慢，**数值越大响应越快** |
| `Hold (ms)` | `0` | `Controls the time (in ms) the compressor maintains its current output gain setting after the input level decreases, before the gain starts increasing back to normal.` | **保持时间**（单位 `ms`）；输入电平下降后，维持当前增益不变的时长，随后才开始恢复 |
| `Decay (dB/s)` | `10` | `Controls the rate at which the compressor gain increases back to normal in response to decrease in the input signal level, e.g., the "Release" time. Larger values result in faster recoveries. Cannot be higher than the RMS TC rate.` | **衰减/释放速率**（单位 `dB/s`），类似 Release（释放时间）；决定电平下降后增益恢复正常的快慢，**数值越大恢复越快**，且**不能高于 `RMS TC`** |
| `Soft Knee` | 未按下 | `Soft-knee lets the compressor ease into action, making a less-abrupt change from unprocessed signal to compressed signal. Typically it sounds better. If it is not activated, the default is hard-knee behavior, meaning compression reduces signal level immediately when the threshold is passed.` | **软拐点**切换按钮；开启后在阈值附近平滑过渡，听感更自然；未激活时默认为硬拐点（Hard Knee），超过阈值立即压缩 |
| `Show Graph` | 按钮 | `Opens the Compression Curve editor window.` | 打开 `Compression Curve` 动态曲线编辑窗口 |

#### 2. `Compression Curve` 曲线编辑窗口

- **默认曲线**：拖入 `Lower Range (-90 to +6 dB)` 下的 `RMS (no gain)` 后，初始为一条从 `(-90, -90)` 延伸到 `(+6, +6)` 的 **1:1 线性直通斜线**（此时不放大也不衰减），横轴为输入电平（`-90` ~ `+6 dB`），纵轴刻度显示约 `-113` ~ `+20+ dB`。
- **工具栏**：左上角带放大 / 缩小按钮（`+` / `-`）。
- **右键菜单完整功能项**（实帧核对）：
  - `Undo`（撤销）
  - `Redo`（重做）
  - `Set To Flat`（重置/拉平）
  - `Add Point`（增加节点）
  - `Remove Point`（删除节点）
  - `Set Point Value`（精确设置节点数值）
  - `Point Density ▸`（调整曲线点密度）

#### 3. 典型曲线塑形与对应音频作用

| 曲线形态 | 标准音频术语 | 典型用途 |
| :--- | :--- | :--- |
| 整段位于 `y = x` 对角线 | 线性直通（Bypass / 0 dB 增益） | 原样输出，不做动态改变 |
| 低电平段（如 `-90 ~ -40 dB`）斜率变陡向下拖低 | **噪声门（Noise Gate）/ 向下扩展器（Expander）** | 让底噪等小信号快速衰减至几乎听不见 |
| 中/高电平段斜率 `< 1` 缓缓抬头 | **压缩器（Compressor）** | 收窄动态范围，使响度更均匀 |
| 高于某阈值（如 `-20 dB` 或 `-40 dB`）后彻底拉平 | **限幅器（Limiter）** | 防止大信号过载削波、保护功放与喇叭 |
| 某节点拖至 `y = x` 对角线上方 | **向上增益 / 提升** | 放大对应电平段的信号幅度 |

#### 4. 实测对比演示流程（`11:36 – 15:25`）

UP 主将基础 `Sine Tone` 替换为 `Sources → Oscillators → With Phase → Sine Tone with Phase and Gain`，设为 `1 Hz`、`0°`，以便实时调整输入电平 `dB` 数值：

1. **小信号衰减测试（`-20 dB` 输入）**：在曲线上把 `-90 ~ -20 dB` 区间拖陡向下弯折后，将 `Nx1-1` 切换至经过 `Compressor1` 的上支路，可见波形幅值由直通满幅大幅压小（仅约 `±1.6` 左右）；继续把 `-20 dB` 节点进一步往下拉至 `-60 dB` 附近时，波形几乎压成一条靠近 `0` 的直线。
2. **节点上拉放大测试（`-20 dB` 输入）**：将曲线对应 `-20 dB` 的节点向上拖动抬高时，实时波形幅值明显变大，证明 `RMS` 曲线不仅能衰减还能提供向上增益。
3. **满幅对比（`0 dB` 输入）**：将信号源增益调回 `0 dB`，当曲线上 `(0, 0)` 点落在对角线时，切换 `Nx1-1` 上下两路，输出波形基本一致（均为满幅 `±16` 左右）。
4. **限幅 + 降噪综合曲线（`15:00 – 15:25`）**：将右上角超过 `-20 dB` 的所有节点拉平至 `-20 dB` 水平线（实现 `-20 dB` 硬限幅），同时保留左下角极陡的扩展斜坡（快速抑制极小噪声信号），达成「大信号限幅防爆音 + 小信号降噪」的组合效果。

#### 5. 重要勘误与概念温和补充

> [!WARNING]
> 阅读/复现本集视频时，请特别留意以下几处口述不够严谨或画面易误解的细节：
>
> 1. **压缩曲线纵坐标含义勘误**（约 `09:40 – 10:20`）：UP 主口述解释「对 `-20` 的信号，输出还是 `-20` 是衰减 `-20`，`0` 才是按原大小输出」。**实际纵坐标表示的是绝对输出电平（dB），并非相对衰减量**：
>    - 位于对角线 `(-20, -20)` 处时，输出 = 输入，**增益为 `0 dB`（按原大小输出）**；
>    - 位于 `(-20, 0)` 处时，是将 `-20 dB` 输入**放大 `+20 dB`** 后以 `0 dB` 输出。
> 2. **「换一个带增益的」对象澄清**（约 `11:30 – 12:00`）：UP 主口述提到「换一个带增益的」，实际更换的是左侧**信号源**（从 `Sine Tone` 替换为 `Sine Tone with Phase and Gain`），而 **`RMS` 模块本身未换**，仍使用无后级增益面板（含 `RMS TC`、`Hold`、`Decay`、`Soft Knee`、`Show Graph`）。
> 3. **工具箱分支差异**：PPT 截图（`02:40`）展开的是 `Full Range (-90 to +24 dB)` 分支，实际演示（`09:20`）拖入的是 `Lower Range (-90 to +6 dB)` 分支，两者操作一致，仅动态范围上限不同（`+24 dB` vs `+6 dB`）。
> 4. **术语规范说明**：视频中把低电平快速衰减统称为「去噪」，标准音频工程中通常叫**噪声门 / 向下扩展器（Noise Gate / Expander）**；高电平拉平段叫**限幅器（Limiter）**。
> 5. **视频简介笔误**：原简介中「直流阶段」应为「直流截断」（`DC Blocking`）。

---

### 七、实用技巧、易错点与注意事项

1. **`Real Time Display` 只显示直线怎么办？**
   - 第一，确认已**连接 DSP 硬件**并完成编译下载（状态栏应为 `Active: Downloaded`），纯离线软件仿真无法读出实时波形；
   - 第二，检查 `Real Time Plot` 左上角 `Format` 旋钮是否仍为默认 `0.0`，演示中调至 **`9.0`** 后即可正常显现；同时确认已点击 `Start` 且 `Y Max / Y Min` 量程合理。
2. **正式产品程序记得删除调试模块**：`Real Time Display` 会占用指令/资源与通讯，仅供开发阶段观察波形使用。
3. **信号分叉必须使用 `T Connection`**：在 `SigmaStudio` 中不能直接从普通黄色导线中段再拉出一根线，需拖入 `Schematic Design → T Connection` 实现一分多路对比。
4. **调参数没反应？先查 `Mono Switch Nx1` 档位**：本集 `13:05` 附近演示时就遇到拖动节点波形毫无变化的情况，排查发现是 `Nx1-1` 开关停留在下路直通支路、未切到经过 `Compressor1` 的上支路。
5. **设置 `RMS` 时间常数约束**：官方文档明确要求 `Decay (dB/s)` **不能大于 `RMS TC (dB/s)`**，否则不符合检测释放逻辑。
6. **低频测试便于肉眼观察**：由于 `Real Time Display` 通过 USBi 低速轮询采样，想看清波形形状和压缩前后幅度对比，测试信号建议设在 `1 Hz ~ 5 Hz`（看直流阻断可用 `0.01 Hz`），不要直接看 `500 Hz` 或 `1 kHz` 的混叠波形。
7. **注意 `Soft Knee` 与 `Set Point Value`**：听感上一般开启 `Soft Knee` 更顺滑；精确设定阈值（如 `-20 dB` 限幅）时可右键节点选 `Set Point Value`，比纯鼠标拖拽更精准。

---

### 八、评论区补充信息

本集评论区共摘录 2 条有技术价值的问答：

1. **离线不连硬件能否显示波形？**
   - 读者 `全球阿斯`（3 赞）：「这个视频里面的波形效果 不连硬件能显示出来吗 我没连硬件只用软件 想看下正弦波 但是那个显示波的里面只有一条直线」
   - UP 主 `废土科学实验室` 回复：**「需要硬件」**。
   - *（注：楼下 `不学习的小废物` 追问「硬件有什么低成本的推荐吗？」，当前暂无回复。）*
2. **点击下载报错怎么排查？**
   - 读者 `Kirito丨丿丶乛`（1 赞）：「我点了下载报错呢」
   - UP 主 `废土科学实验室` 回复：**「连接错误。可以先找个最简单的正确无误的程序试一下，若报错就是自己硬件故障了」**。


---

<a id="04_110_EQ均衡器的使用"></a>

## ADI Sigma Studio EQ 均衡器的使用 — 视频总结

> **原视频**：[ADI Sigma Studio EQ 均衡器的使用—DIY音频功放(110)](https://www.bilibili.com/video/BV1rh411N7Em/)
> **UP 主**：废土科学实验室（小梦老师） | **发布时间**：2023-06-18 | **时长**：17:14（1034 秒）
> **系列**：DIY 音频功放（110） / Sigma DSP 专题（4）
> **视频简介**：介绍软件中 EQ 均衡器的使用方法，包括 medium size EQ 和 Parametric EQ 两种 EQ 模块的操作，按钮、选项的功能演示。
> **标签**：`音频` `DIY` `Sigma DSP` `Sigma Studio` `功放` `电子制作` `EQ` `均衡器` `分频器` `硬核科技创造家` `科技妙想创作季  创想力作品征集活动`

---

### 一、核心摘要

本视频是「废土科学实验室」**ADI Sigma DSP 专题**的第 4 期，聚焦 `SigmaStudio` 中两类常用均衡器模块的配置与实时仿真调试：

1. **EQ 模块归类在二阶滤波器下**：在工程 `(IC 1) ADAU1701`（`48 kHz` 采样率）的 `TreeToolBox` 中，`Medium Size Eq`（原理图默认名 `Mid EQ1`）与 `Parametric EQ`（默认名 `Param EQ1`）均位于 `Filters -> Second Order -> Single Precision` 目录下（另也有 `Double Precision` 双精度版本）。
2. **善用离线仿真探针实时看频响**：无需接硬件板卡，在原理图中拖入 `Simulation Stimuli`（`Stimulus1`）和 `Simulation Probe`（`Probe1`）并打开 `Simulated Response` 窗口，即可实时观察参数修改后的幅频/相频曲线。
3. **重点区分 `Add Algorithm` 与 `Grow Algorithm`**：对 `Mid EQ1` 右键操作时，**`Add Algorithm` 增加的是音频通道数**（如单声道改立体声/多声道，增加输入输出引脚），**`Grow Algorithm` 增加的才是同一通道内的 EQ 段数**（如 5 段、6 段均衡器）。
4. **掌握两类交互方式与核心模式**：`Medium Size Eq` 采用推子式操作，点击顶部曲线图标可弹出 `EQ Settings` 切换 `Peaking EQ`（峰值型，可调 `Q`）与 `Shelving EQ`（搁架型，分 `Low Shelf` / `High Shelf`，可调 `Slope`）；`Parametric EQ` 采用可视化拖拽 + 参数表联动窗口，内置 **13 种滤波器类型**（含低通、高通、巴特沃斯、贝塞尔、切比雪夫、一阶、IIR 系数等）。
5. **两种 EQ 本质相同，按习惯选用**：两者底层都是调节二阶/多阶滤波器参数以改变频响曲线，可实现等效结果；`Medium Size Eq` 直观快捷，`Parametric EQ` 在拖拽调形、精细输值与多类型滤波器混合管理上更灵活。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00 – 00:19` | 开场与主题 | 介绍本期为 DIY 音频功放第 110 期（Sigma DSP 第 4 期），讲解 `SigmaStudio` 中 EQ 均衡器的使用 |
| `00:19 – 00:36` | 主要内容目录 | 预告四大板块：EQ 均衡器、`medium size EQ`、`Parametric EQ`、软件操作演示 |
| `00:36 – 00:50` | 官方资源推荐 | 展示 ADI 官方 `SigmaStudio Toolbox` Wiki 文档地址作为软件功能参考帮助 |
| `00:50 – 02:39` | 专题规划与硬件设想 | 强调 EQ 与 `Filters` 是数字功放 DSP 的核心优势；透露正在构思一套音质有保障的纯数字 DSP 功放演示平台 |
| `02:39 – 04:12` | EQ 概念与模块位置 | 解释 EQ（Equalizer）定义；结合 `TreeToolBox` 目录树说明为何归入 `Filters -> Second Order` 及其具体路径 |
| `04:12 – 05:57` | `Medium Size Eq` PPT 概览 | 讲解主面板开关、反相、推子、频率框与 `EQ Settings` 子面板中的 `Peaking EQ`、`Shelving EQ` |
| `05:57 – 06:51` | 演示：拖出两种 EQ 模块 | 在 `ADAU1701`（`48 kHz`）工程下展开目录，分别拖出 `Mid EQ1` 与 `Param EQ1` |
| `06:51 – 08:15` | 演示：基础控件与仿真探针 | 演示开关、180° 反相切换；连接 `Stimulus1` 与 `Probe1`，在 `Simulated Response` 中实时观察 `1000 Hz` / `2500 Hz` 增益及右键调刻度 |
| `08:15 – 11:13` | 演示：扩展通道与多段 EQ | 对比 `Add Algorithm`（加通道：1→3 通道）与 `Grow Algorithm`（加段数：1→5 段→6 段 `500/1000/2000/3000/5000/1500 Hz`）；再演示新增第 2 个通道并扩展至 4 段 |
| `11:13 – 12:46` | 演示：`EQ Settings` 参数调节 | 在 `Mid EQ1` 中切换 `Shelving EQ`（`Low Shelf` / `High Shelf`），演示 `Scale Gain (dB)` 与 `Slope`；切回 `Peaking EQ` 演示 `Gain` 与 `Q`（`1.41`→`3.00`） |
| `12:46 – 15:18` | 演示：`Parametric EQ` 交互与类型 | 将 `Param EQ1` 接入仿真链路，演示 `Add Filter`、拖动圆点/横向手柄、`Boost`/`Q Factor`；展开 13 种 `Type` 并实测 `Butterworth Low Pass` |
| `15:18 – 16:48` | 演示：多段联调与总结 | 切回 `Peaking Filter` 并添加第 3 个滤波器，调整 `Simulated Response` 的 Y 轴（`-50 ~ 50 dB`）对照曲线；总结两类 EQ 异同 |
| `16:48 – 17:14` | 结语 | 视频收尾与关注引导 |

---

### 三、官方资源、基础概念与模块路径

#### 1. 官方参考文档

- **网址**：`https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox`
- **页面标题**：`SigmaStudio Toolbox`（视频截图显示为 `29 Jul 2020 02:28` 由 `Joshua Berlin` 批准的历史修订版，页面提示有较新草稿版本）
- **用途**：查阅 `SigmaStudio` 各算法模块的官方说明与帮助文档。

#### 2. EQ 均衡器定义与专题定位

- **EQ（Equalizer，均衡器）**：通过调整各频段信号的增益或衰减值，达到音色调整的目的。
- **工程视角**：UP 主指出 EQ 与各类 `Filters`（滤波器）是数字 DSP 功放相比传统模拟功放最具特色的优势之一，后续期数会重点展开 `Filters` 相关模块；同时正在构思一套结构简洁、音质有保障的纯数字 DSP 功放硬件平台，方便后续结合 `SigmaStudio` 实操演示。

#### 3. 演示工程环境与 `TreeToolBox` 路径

- **软件与芯片**：`Analog Devices - SigmaStudio`，目标芯片 `(IC 1) ADAU1701`，系统采样率 **`48 kHz`**。
- **模块所在路径**（因 EQ 本质是调节不同频段的增益/衰减，被归类在 `Filters` 大类下的 `Second Order` 二阶滤波器目录中）：

```mermaid
flowchart TD
    Root["(IC 1) ADAU1701"] --> Filters["Filters"]
    Filters --> Nth["Nth Order / Miscellaneous / First Order / FIR / Crossover"]
    Filters --> Sec["Second Order"]
    Sec --> Lookup["Lookup"]
    Sec --> DP["Double Precision (双精度)"]
    Sec --> SP["Single Precision (单精度)"]
    SP --> Ch1["1 Ch"]
    Ch1 --> Gen["General (2nd order)"]
    Ch1 --> Txt["Text-In (unlinked)"]
    Ch1 --> Mid["Medium Size Eq (原理图名: Mid EQ1)"]
    SP --> Ch26["2 Ch ~ 6 Ch"]
    SP --> Multi["Multichannel"]
    Multi --> Param["Parametric EQ (原理图名: Param EQ1)"]
```

> [!NOTE]
> 上述为视频演示中展开的 `Single Precision` 分支路径；同级的 `Double Precision`（双精度）目录下也有对应高精度滤波器可供选择（UP 主口述“双精度、单精度都是可以的”）。

---

### 四、仿真调试环境搭建（离线看频响）

在未连接实际硬件的情况下，可直接利用 `TreeToolBox -> Schematic Design` 下的仿真组件实时查看 EQ 曲线变化：

- **激励源**：`Simulation Stimuli`（拖入原理图后显示为 `Stimulus1`）
- **探测仪**：`Simulation Probe`（拖入原理图后显示为 `Probe1`）

```mermaid
flowchart LR
    S["Stimulus1 (Simulation Stimuli)"] --> EQ["Mid EQ1 / Param EQ1"]
    EQ --> P["Probe1 (Simulation Probe)"]
    P -. "双击/点击打开" .-> W["Simulated Response 频响窗口"]
```

**`Simulated Response` 窗口关键要素**：
- **视图切换标签**：`Magnitude`（幅频，默认）、`Phase`（相频）、`Mag + Phase`（幅频+相频叠加）
- **坐标轴默认范围**：`Y-axis` `Max: 15` / `Min: -15`（单位 `dB`）；`X-axis` `Max: 20000` / `Min: 20`（单位 `Hz`）
- **曲线图例**：`IN1: mag(dB)`
- **其他选项**：`Opacity`（透明度）、`Window On Top`（置顶显示，画面右缘显示为 `Window On To`）
- **实操提示**：修改任意 EQ 参数时曲线**实时刷新**；演示中在 `Param EQ1` 大幅度拉高/衰减时，手动将 `Y-axis` 调整为 `Max: 50` / `Min: -50` 以完整显示波形。UP 主还提到在刻度/图表上点右键可调整刻度范围。

---

### 五、`Medium Size Eq`（`Mid EQ1`）详解与实操

#### 1. 主面板控件与引脚说明

| 位置 / 图标 | 名称 / 功能 | 说明 |
| :--- | :--- | :--- |
| 左上角电源图标 | 使能开关 | 控制该段 EQ 是否开启/起作用 |
| 中上方曲线方框图标 | 模式与设置入口 | 图形随当前滤波器类型变化（默认红色钟形曲线表示峰值型）；**点击弹出 `EQ Settings` 详细设置窗口** |
| 右上角带斜线正弦波图标 | 反相（Invert） | 点击后将输出信号**相位反转 180°** |
| 中间垂直推子滑块 | 增益/衰减调节 | 刻度范围 **`-10` ~ `+10 dB`**，支持鼠标直接拖拽 |
| 底部数值框 | 频率输入框 | 默认 `1000`（单位 `Hz`），可直接键入目标频率（如演示改为 `2500`） |
| 左侧绿色菱形引脚 | 音频输入引脚 | 悬停提示：`pin0: Filter In1` / `Data - Audio` / `Signal - Analog` |
| 右侧蓝色菱形引脚 | 音频输出引脚 | 连接后续模块或 `Probe1` |

#### 2. 多通道与多段 EQ 扩展：`Add Algorithm` vs `Grow Algorithm`

这是本集重点强调的**最易混淆操作**。在 `Mid EQ1` 模块上点击**右键**，可见 `Cell Settings`、`Grow Algorithm`、`Add Algorithm`、`Remove Algorithm`（以及存在多段后新出现的 `Reduce Algorithm`）、`Delete`、`Cut`、`Copy`、`Paste`、`ZoomToSelection`、`Exclude from Export Files`、`Algorithm Version History`、`Disable This Control`。

| 右键菜单项 | 作用对象 | 子菜单内容（画面实录） | 实操现象与用途 |
| :--- | :--- | :--- | :--- |
| **`Add Algorithm`** | **增加音频通道（Channel）** | `IC 1` 下共 12 项：`1 Channel` ~ `6 Channel` 各分 `Double Precision` 与 `Single Precision` | **不会增加 EQ 段数**；而是增加独立音频通道与绿色/蓝色引脚。如原有 1 通道再添加 `2 Channel - Single Precision`，悬停气泡显示 `Alg0: 1 Channel - Single Precision`、`Alg1: 2 Channel - Single Precision`，共计 **3 个输入/输出通道** |
| **`Grow Algorithm`** | **增加 EQ 段数（Band）** | `1: 1 Channel - Single Precision`（可按需重复/选段数） | **同一通道内串联多段 EQ**（横向排开多个推子）。如 1 段再 `Grow` 4 段即可得到 **5 段 EQ**；演示依次设为 `500` / `1000` / `2000` / `3000` / `5000 Hz`，后再 `Grow` 1 段加入 `1500 Hz` 成为 **6 段 EQ** |
| **`Remove Algorithm`** | 移除通道算法 | — | 删除通过 `Add Algorithm` 新增的通道算法 |
| **`Reduce Algorithm`** | 减少 EQ 段数 | —（仅在已扩展多段后出现） | 缩减对应通道内的 EQ 段数 |

> [!TIP]
> **立体声多段均衡器典型搭法**（演示于 `10:44 – 11:12`）：先通过 `Add Algorithm` 添加一个单精度通道（形成上下两排，即双声道），再分别右键对应通道使用 `Grow Algorithm` 扩展各自需要的段数（演示中上排 6 段、下排扩展到 4 段）。

#### 3. `EQ Settings` 子面板详解

点击 `Mid EQ1` 顶部中间的曲线图标按钮，打开 **`EQ Settings`** 浮窗，顶部下拉框支持两种滤波器模式：

##### （1）`Peaking EQ`（峰值/尖峰均衡器，默认）
- **特点**：增强或削弱中心频率附近的频段，且可调节影响范围（带宽/陡峭度），对远离中心频率的频段基本无影响。
- **核心控件与画面实测现象**：
  - 左侧推子（`-10` ~ `+10 dB`）与频率框（PPT 示例为 `500 Hz`，软件演示中为 `1000 Hz`）。
  - **`Gain` 输入框与右侧大旋钮**（旋钮刻度 `0 ~ 14`）：**画面实测注意**——当 `Gain` 设为 `5`、左侧推子位于 `+5 dB` 时，整条 `20 Hz ~ 20 kHz` 频响基线整体抬升至 **`+5 dB`**，叠加推子后 `1000 Hz` 处峰值达到 **`+10 dB`**（即 `Gain` 起到全局基线增益作用）。
  - **`Q`（品质因数）输入框与微调箭头**：默认值 **`1.41`**（旁边标注 `Q' = Q`）。数值越大，峰形越窄越陡峭（演示由 `1.41` 改为 **`3.00`** 后，1000 Hz 峰形明显收窄变尖）。
  - **`Lock Freq.` 复选框**：锁定当前频率。

##### （2）`Shelving EQ`（搁架式均衡器）
- **子类型下拉框**：包含 **`Low Shelf`**（低频搁架）和 **`High Shelf`**（高频搁架）两项。
- **核心控件与画面实测现象**：
  - **`Scale Gain (dB)` 输入框**：实测设为 `0` 且推子 `+5` 时，低频抬升至 `+5 dB`、高频保持 `0 dB`；实测设为 `5` 且推子 `+5` 时，低频达到 **`+10 dB`**、高频整体抬高至 **`+5 dB`**。
  - **`Slope`（斜率）旋钮**：刻度范围 **`0 ~ 2`**。调大时过渡带变陡并在拐点附近出现轻微过冲/隆起；调小时过渡带变得平缓。
  - **`Lock Freq.` 复选框**与底部频率输入框（演示为 `1000 Hz`）。

> [!WARNING]
> **概念勘误（原 PPT 与口述笔误）**：视频 `04:20` 的 PPT 文字写作「`Shelf EQ` 是一种高切或低切滤波器」，UP 主口述也沿用了“低切/高切型 EQ”的说法。**实际技术含义应为「搁架式（Shelf）均衡器」**：`Low Shelf` / `High Shelf` 是对截止频率以下或以上的所有频率进行**定量的提升或衰减（响应呈台阶/搁架状并最终趋于平坦，增益可正可负）**；而真正的高切/低切（High Cut / Low Cut，即低通/高通滤波器）则是按固定斜率持续衰减、不会在某个增益平台上拉平。

---

### 六、`Parametric EQ`（`Param EQ1`）详解与实操

在原理图中拖出 `Parametric EQ` 后，默认仅显示为一个**带蓝色小方块的简洁节点**（`Param EQ1`），左右分别为音频输入、输出引脚。**点击该蓝色方块**即可打开独立的可视化编辑大窗口：`Parametric Equalizer Param EQ1`。

#### 1. 窗口布局与图形区拖拽交互

- **顶部栏**：
  - `Frequency` 显示范围：默认 `Min: 20`、`Max: 24000`（单位 `Hz`，上限恰好对应当前 `48 kHz` 采样率下的奈奎斯特频率 $f_s / 2 = 24000\text{ Hz}$）
  - `Magnitude` 显示范围：默认 `Min: -60`、`Max: 30`（单位 `dB`）
  - 操作按钮：**`Add Filter`**（添加一段滤波器）、**`Remove Filter`**（移除选中滤波器）
- **交互式频响画布（鼠标直接拖拽）**：
  - 每添加一段滤波器，表格新增一行，画布上同步出现一条**对应颜色的横向调节线段与中心圆点**（例如第 1 段默认粉色、第 2 段卡其/灰黄、第 3 段亮黄）。
  - **上下拖动圆点** → 调节 **`Boost`**（增益/衰减 dB）。
  - **左右拖动圆点** → 调节 **`Frequency1`**（中心频率 / 截止频率）。
  - **左右拉长/缩短横向线段两端点** → 调节 **`Q Factor`**（线段越短，`Q` 值越大，曲线越窄越陡峭；越长则越平缓）。
  - 如需精确微调，直接在下方参数表格内双击输入数值即可。

#### 2. 底部参数表格列说明（共 15 列）

| 列名 | 初始默认值（Filter 1） | 在 `Peaking Filter` 下 | 功能说明 |
| :--- | :---: | :---: | :--- |
| `Filter` | `1` | 有效 | 滤波器段序号（随 `Add Filter` 递增） |
| `Frequency1` | `62.5` | 可调（蓝钮） | 中心频率或截止频率（Hz） |
| `Q Factor` | `1.41` | 可调（蓝钮） | 品质因数（决定峰宽/过渡陡峭度） |
| `Ripple` | `0.1` | 灰显 | 通带纹波（用于切比雪夫等对应类型） |
| `Boost` | `5` | 可调（蓝钮） | 提升/衰减量（dB，支持负值如 `-29.75`） |
| `Gain1` | `0` | 灰显 | 增益参数 1（视滤波器类型启用） |
| `Frequency2` | `1000` | 灰显 | 第二频率参数（视滤波器类型启用） |
| `Gain2` | `0` | 灰显 | 增益参数 2（视滤波器类型启用） |
| `Type` | `Peaking Filter` | 下拉可选 | 滤波器类型（完整 13 项见下表） |
| `SubType` | `1st Low, 2nd Low` | 下拉可选 | 子类型配置（视频未展开演示） |
| `Active1` | 勾选 | 勾选（灰显/联动） | 启用开关 1 |
| `Active2` | 勾选 | 勾选（灰显/联动） | 启用开关 2 |
| `View` | 未勾选 | 可勾选 | 显示控制复选框 |
| `Bypass` | 未勾选 | 可勾选 | 单段旁通复选框 |
| `Color` | 粉色方块 | 可选 | 该段在图形区对应的手柄颜色 |

#### 3. `Type` 下拉列表全部 13 种滤波器类型（画面逐字核对）

| 序号 | 下拉项原文 | 类型说明 |
| :---: | :--- | :--- |
| 1 | `Peaking Filter` | 峰值滤波器（默认） |
| 2 | `Tone Low Shelf` | 低频搁架滤波器 |
| 3 | `Tone High Shelf` | 高频搁架滤波器 |
| 4 | `General Low pass` | 通用低通滤波器（*原界面 `pass` 小写*） |
| 5 | `General High Pass` | 通用高通滤波器 |
| 6 | `Butterworth Low Pass` | 巴特沃斯低通滤波器 |
| 7 | `Butterworth High Pass` | 巴特沃斯高通滤波器 |
| 8 | `Bessel Low pass` | 贝塞尔低通滤波器（*原界面 `pass` 小写*） |
| 9 | `Bessel High Pass` | 贝塞尔高通滤波器 |
| 10 | `Chebyshev Low Pass` | 切比雪夫低通滤波器 |
| 11 | `Chebyshev High Pass` | 切比雪夫高通滤波器 |
| 12 | `First order Filter` | 一阶滤波器 |
| 13 | `IIR Coefficient` | 直接输入 IIR 系数 |

#### 4. 实操观察：`Butterworth Low Pass` 的行为变化

在 `14:35 – 15:02` 演示中，将 Filter 2 从 `Peaking Filter` 切换为 `Butterworth Low Pass` 后：
- **灰显锁定字段**：`Q Factor`、`Ripple`、`Boost`、`Gain1`、`Frequency2`、`Gain2` 全部变为灰色不可调；仅 `Frequency1`（截止频率）保持可调。
- **拖拽限制**：画布上该段的圆点**不能再上下拖动**（无法改增益），只能左右移动调整截止频率。
- **易误解点（重要）**：切到 `Butterworth Low Pass` 后，`Q Factor` 文本框中**仍残留切换前的旧数值 `11.7`**，但画面与 UP 主口述均确认其实际按二阶巴特沃斯平直滚降特性处理，内部已将品质因数固定在 **`0.707`**（即 $1/\sqrt{2}$）。

---

### 七、两类 EQ 模块对比与选型参考

| 对比维度 | `Medium Size Eq`（`Mid EQ1`） | `Parametric EQ`（`Param EQ1`） |
| :--- | :--- | :--- |
| **所在目录** | `Filters -> Second Order -> Single Precision -> 1 Ch`（同级亦有 `Double Precision`） | `Filters -> Second Order -> Single Precision -> Multichannel`（同级亦有 `Double Precision`） |
| **原理图外观** | 直接内嵌推子面板，直观醒目 | 紧凑蓝底小方块，点击弹出独立编辑大窗口 |
| **多段扩展方式** | 右键 `Grow Algorithm` 横向增加推子（`Reduce Algorithm` 减少） | 窗口内点击 `Add Filter` / `Remove Filter` |
| **多通道扩展** | 右键 `Add Algorithm`（支持 `1~6 Channel` 单/双精度） | 位于 `Multichannel` 分类下（视频仅演示单路接 `Probe1` 仿真） |
| **支持滤波器类型** | 仅 `Peaking EQ`、`Shelving EQ`（`Low Shelf` / `High Shelf`） | 13 种（含峰值、搁架、通用/巴特沃斯/贝塞尔/切比雪夫低高通、一阶、`IIR Coefficient`） |
| **单段控制功能** | 开关、180° 反相、推子、频率框、`EQ Settings`（`Gain`/`Scale Gain`、`Q`/`Slope`、`Lock Freq.`） | 拖拽调频/增益/Q + 15 列表格微调、`Bypass`、`View`、自定义颜色 |
| **适用场景** | 需要直观推子界面快速微调、且只用峰值/搁架均衡时 | 需要同时叠加多种滤波器（如 EQ + 低通/高通/IIR 系数）、或偏好可视化曲线拖拽时 |

---

### 八、实用技巧、易错点与勘误汇总

#### 实用技巧与易错点
1. **不要用 `Add Algorithm` 去加 EQ 段数**：想做 5 段、8 段均衡器必须用 **`Grow Algorithm`**；`Add Algorithm` 增加的是声道数，会改变模块的输入输出引脚数量。
2. **`Gain` / `Scale Gain (dB)` 会整体抬高全频带基线**：在 `Mid EQ1` 的 `EQ Settings` 中修改 `Gain`（`Peaking EQ`）或 `Scale Gain (dB)`（`Shelving EQ`）时，它会与推子滑块值叠加并平移整条频响基准线，调音时应避免意外抬高整体电平导致削波。
3. **两窗口曲线看似不一致时先核对坐标轴**：`Param EQ1` 默认纵轴 `-60 ~ 30 dB`，而 `Simulated Response` 默认 `-15 ~ 15 dB`（且横轴分别是 `20~24000 Hz` 与 `20~20000 Hz`），对照曲线前需手动统一量程。
4. **切到 `Butterworth Low Pass` 别被灰色残留值误导**：`Q Factor` 灰显框里可能保留先前类型的数值（演示中为 `11.7`），此时该参数不生效，内部已固定按 `0.707` 计算。
5. **交互粗调 + 表格输值精调**：在 `Param EQ1` 中先用鼠标拖动快速成型，再在下方表格双击输入精确的频率、`Boost`、`Q Factor` 数值，效率最高。
6. **跨集衔接提示**：本集直接沿用第 1 集建立的 `(IC 1) ADAU1701` / `48 kHz` 工程环境与 `Simulation Stimuli` / `Simulation Probe` 仿真法；`Parametric EQ` 已内含多种高低通与巴特沃斯/贝塞尔/切比雪夫滤波器，后续学习 `Crossover` 与 `Filters` 分频专题时可直接衔接复用。

#### 画面笔误与原文细节备注
- **PPT / 口述概念笔误**：`04:20` PPT 将 `Shelf EQ` 描述为“高切或低切滤波器”，实际应为“**搁架式（低架/高架）均衡器**”，切勿与高通/低通（Low Cut / High Cut）混淆。
- **命名大小写不统一（原 PPT 与原软件）**：
  - PPT 中写作 `medium size EQ`，而 `SigmaStudio` 软件树中写作 `Medium Size Eq`。
  - `Parametric EQ` 的 `Type` 下拉列表中，`General Low pass` 与 `Bessel Low pass` 的 `pass` 为小写，其余 `Pass` 为大写，均为原软件界面文字如此。

---

### 九、评论区补充信息

- **单片机如何控制 EQ 各频段参数**：
  - 读者 `殷正二八` 提问：「up请问怎么用单片机去控制eq的各个频段的频率」
  - UP 主回复给出两个实现方向：① **提前做好多个滤波器**，通过单片机外部操作进行切换选择；② **用单片机写寄存器**来动态改变 EQ 参数（并笑称这是个比较大的话题）。
- **DSP 开发板计划（背景信息）**：
  - 读者 `AXin实验室` 期待 UP 主推出 DSP 开发板；UP 主回复已在着手设计，因其他事务暂缓进度，设计成熟后会公开电路。
  - *注*：该评论楼中另有一条 `AXin实验室` 回复 `@hukee2001` 的文字：「不能哦，只支持一路，多路的话可以考虑在前面加一个加法器电路，或者找找其他支持多路的ic」；因原提问未被抓取，上下文不明（疑似讨论某款芯片或电路的输入路数），**请勿误解为 `SigmaStudio` EQ 模块的通道限制**。
- **其他待解答提问**：
  - 读者 `右耳丫` 提问：「UP，怎么使用这个软件编写新算法呢？如FXLMS」（暂无回复）。


---

<a id="05_112_一阶二阶滤波器"></a>

## ADI Sigma DSP 实现一阶二阶滤波器——DIY 音频功放（112）

> - **原视频**：[ADI Sigma DSP实现一阶二阶滤波器—DIY音频功放（112）](https://www.bilibili.com/video/BV1m8411S7cg)
> - **UP 主**：废土科学实验室（小梦老师）
> - **发布时间**：2023-07-21
> - **视频时长**：14:06（846 秒）
> - **系列期数**：自己动手 DIY 音频功放系列之（112） / Sigma DSP 合集第 05 讲（`sigma DSP(5)`）
> - **视频简介**：介绍 Sigma Studio 软件一阶二阶滤波器的使用方法。
> - **标签**：`DIY`、`音频`、`sigma studio`、`电子制作`、`滤波器`、`音响`、`功放`、`DSP`、`数字功放`、`开启暑假的100种方式`、`暑假手工大作战`
> - **互动数据**：播放 2356 / 点赞 45 / 投币 22 / 收藏 39 / 分享 7 / 评论 15

---

### 一、核心摘要

1. **开发平台现状与纯数字链路规划**：当前使用 `ADAU1701` / `ADAU1401` 开发板配合 `USBi` 下载器已可完成软件算法验证，但缺少整合的音源与后级功放；UP 主提出了一套以调试便利为导向的全数字音频平台构想（电脑 → USB 界面 → I²S → Sigma DSP → 纯数字放大级 → 音箱），并坦承纯数字放大在 THD 指标上暂时不及传统 AD/DA 模拟链路，但仍计划以平民器件实现并开源原理图。
2. **SigmaStudio 滤波器模块总览**：所有滤波器均位于 `TreeToolBox` → `(IC 1) ADAU1701` → `Filters` 目录下，包含一阶、二阶、N 阶、FIR、分频器（`Crossover`）等分类，本集重点聚焦 `General (1st order)`、`General (2nd order)`、`Text-In (unlinked)` 以及此前已涉及的 `Medium Size Eq`。
3. **无硬件仿真调试流程**：在未连接 DSP 开发板时，可直接利用 `Schematic Design` 中的 `Simulation Stimuli`（激励源）与 `Simulation Probe`（探针）串联滤波器，通过 `Simulated Response` 窗口实时观察幅频（`Magnitude`）、相频（`Phase`）和复合曲线（`Mag + Phase`）。
4. **一阶与二阶滤波器关键差异**：一阶通用型仅提供低通/高通/直通三种形态及截止频率、增益、旁路（`Bypassed`）、反相 `180°` 控制；二阶通用型 `General (2nd order)` 则集成 **11 种模式**（含 `Parametric`、`Shelving`、`General HP/LP/BP/BS`、`Butterworth/Bessel`、`IIR Coefficient` 等），其中 `Butterworth/Bessel` 模式不含 `Q` 值参数，而 `Parametric` 模式可通过 `Q` 值精确调节曲线陡峭程度。
5. **紧凑型入口与前集衔接**：`Text-In (unlinked)` 与 `General (2nd order)` 本质算法一致，但以紧凑的文本框/图标按钮快速输入参数和切换模式；`Medium Size Eq` 封装了 `Peaking EQ`（尖峰均衡）与 `Shelving EQ`（搁架均衡）两种二阶 IIR 滤波器，更具体的用法在合集早期期数中已有专门演示。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00 - 00:40` | 开场与目录 | 介绍本期为 DIY 音频功放第 112 期（Sigma DSP 第 5 讲），列出四大内容：开发硬件平台、一阶滤波器、二阶滤波器、`medium size EQ`。 |
| `00:40 - 00:55` | 官方资源介绍 | 展示 ADI 官方 Wiki 的 `SigmaStudio Toolbox` 文档网址，说明可在此查找帮助信息与范例。 |
| `00:55 - 03:51` | 硬件平台分析 | 展示 `ADAU1701 Mini Evaluation Board` 与第三方 `ADAU1701`/`ADAU1401` 开发板及 `USBi` 下载器的必要性；分析现有开发板整合度不足的问题，提出完整系统三要素及纯数字放大 vs AD/DA 的 THD 权衡。 |
| `03:51 - 06:35` | 平台设计构想 | 勾勒「电脑 → USB 界面 → I²S → Sigma DSP → 数字信号 → 纯数字放大级 → 音箱」全数字调试架构，说明正式版取舍（蓝牙/有线音源、音箱选型）、平民化选材及原理图开源计划。 |
| `06:35 - 07:35` | 滤波器树状目录 | 展开 `Filters` 目录结构，区分 `Second Order`、`First Order`、`FIR`、`Crossover` 等，圈定本期重点讲解模块。 |
| `07:35 - 08:02` | `Medium Size Eq` 回顾 | 对比 `Peaking EQ` 与 `Shelving EQ` 的作用和面板参数，提示前面期数已详细讲过用法。 |
| `08:02 - 10:15` | 一阶滤波器实操 | 切换至 `SigmaStudio` 软件（`48 kHz`），用激励与探针搭建一阶 `General (1st order)` 仿真链路，演示低通/高通/直通、`Freq (Hz)`、`Gain (dB)`、`Bypassed` 旁路及 `180°` 反相与 `Mag + Phase` 视图。 |
| `10:15 - 12:22` | 二阶通用滤波器实操 | 演示 `General (2nd order)` 的 11 种模式下拉菜单，实操 `Parametric`（Gain、中心频率、`Q` 值调节）、`General HP/LP/BP/BS`（低通）与 `Butterworth/Bessel`（贝塞尔低通，无 `Q` 值）。 |
| `12:22 - 13:40` | `Text-In` 与总结预告 | 演示 `Text-In (unlinked)` 紧凑参数面板与模式切换，对比其与通用型的关系；说明 `IIR` 与 `FIR` 后续将单独成期讲解。 |
| `13:40 - 14:06` | 片尾致谢 | 结束语与下期预告（`ADI sigma DSP`）。 |

---

### 三、官方资源与硬件开发平台规划

#### 3.1 ADI 官方参考资源

| 资源名称 | 地址 / 来源 | 说明 |
| :--- | :--- | :--- |
| SigmaStudio Toolbox（ADI Wiki） | `https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox` | 官方模块说明、帮助文档与范例汇总（视频截图显示审核版本为 `29 Jul 2020 02:28`，由 `Joshua Berlin` 审批，页面顶部提示 `This is an old revision of the document!`） |

#### 3.2 硬件平台现状与选型要点

- **官方评估板**：画面展示 ADI 官方 `ADAU1701 Mini Evaluation Board` 功能框图（含 `POWER SUPPLY`、`ANALOG AUDIO INPUT`、`ANALOG AUDIO OUTPUT`、`CLASS-D AMPLIFIER OUTPUT`、`ADAU1701 DSP`、`SELF-BOOT EEPROM`、`XTAL`、`RESET`、`EXT DIG INTF`、`I2C COMMUNICATIONS INTERFACE`、`USER CONTROL INTERFACE CIRCUITRY`）。UP 主指出官方板（含带功放等衍生型号）相对难买或价格较高。
- **第三方常见开发板**：视频照片展示一块红色 PCB 的 `ADAU1701` 开发板（丝印可见 `ADAU1701`、`REV 03.1`，板载主控芯片、三个旋钮、按键、电解电容、多组 3.5 mm 音频座与排针）。UP 主说明网上较容易买到 `ADAU1701`、`ADAU1401` 等芯片的开发板，**足够完成 SigmaStudio 算法学习**。
- **必备下载器**：除开发板本体外，还必须配备 **`USBi` 接口调试/下载器**（类似于单片机开发中的编程器/下载器），购置一套即可复用。
- **现有平台的不足**：单独的 DSP 开发板仅能测试芯片支持的算法，整合度不够，无法直接验证一套完整的音响系统。UP 主希望一套完整的学习验证平台应包含三部分：**音源、DSP 处理、纯数字放大**（不经过额外的 `AD`/`DA` 转换环节）。

> **关于纯数字放大 THD 的客观权衡**：UP 主主动指出，采用 `AD`/`DA` 转换的传统模拟/半数字功放在总谐波失真（THD）上可轻松做到 `0.00x%` 级别，现阶段纯数字放大在 THD 上确实略逊一筹；但本系列在 DSP 处理环节仍希望先在「纯数字链路」方向进行探索和体验。

#### 3.3 自研全数字音频系统构想

```mermaid
flowchart LR
    PC["电脑 (音源与调试端)"] --> USB["USB 界面"]
    USB -->|"I2S 数字信号"| DSP["Sigma DSP (如 ADAU1701 / ADAU1401 开发板部分)"]
    DSP -->|"数字信号"| AMP["纯数字放大级 (无额外 AD/DA)"]
    AMP --> SPK["音箱"]
```

- **定位区分**：上述架构以**方便开发调试**为首要目的；一旦程序与方案定型转向**正式版**，接口形态需要做取舍——例如将「电脑 + USB 界面」替换为蓝牙或有线输入，并根据实际听音需求调整后端音箱系统。
- **选材原则**：坚持选用**平民化、便宜、易采购**的元器件，方便 DIY 爱好者复刻。
- **开源计划**：UP 主表示平台设计与测试完成后，会**先将电路原理图公布**给大家，并配套录制使用教程视频。

---

### 四、SigmaStudio 滤波器模块树总览

视频中软件环境标题为 `Analog Devices - SigmaStudio - [*Design 1]`，全局采样率 `48 kHz`，工程芯片为 `(IC 1) ADAU1701`。左侧 `Resources` 面板可见：`Available: 2000`、`NumInputs: 10`、`NumOutput: 12`、`MaxDataM: 2000`、`MaxParam: 1024`、`MaxProgr: 1024`、`Type: DSPSignal00`（部分列名因宽度限制略有截断，按画面原样记录）。

展开 `TreeToolBox` → `(IC 1) ADAU1701` → `Filters` 后的核心目录层级如下：

```text
Filters
├── Nth Order          （N 阶滤波器）
├── Miscellaneous      （杂项）
├── Second Order       （二阶滤波器）
│   ├── Lookup         （查表型）
│   ├── Double Precision（双精度）
│   └── Single Precision（单精度）
│       ├── 1 Ch
│       │   ├── General (2nd order)   ← 本集重点演示
│       │   ├── Text-In (unlinked)    ← 本集演示
│       │   └── Medium Size Eq        ← 本集简要回顾
│       ├── 2 Ch ~ 6 Ch
│       └── Multichannel
├── First Order        （一阶滤波器）
│   ├── Lookup
│   └── General (1st order)           ← 本集重点演示
├── FIR                （有限冲激响应滤波器，后续单讲）
└── Crossover          （分频器）
```

> UP 主说明：`Single Precision` 与 `Double Precision` 内部子结构相似，按通道数（`1 Ch` ~ `6 Ch` 及 `Multichannel`）划分，演示时以 `Single Precision` → `1 Ch` 为例；不同通道数版本的使用方式完全相同。

---

### 五、一阶滤波器实操（`General (1st order)`）

#### 5.1 无硬件仿真连接方式

未接硬件板卡时，从 `TreeToolBox` → `Schematic Design` 拖出 `Simulation Stimuli`（`Stimulus1`）和 `Simulation Probe`（`Probe1`），与滤波器串联，即可打开 `Simulated Response` 窗口实时仿真曲线。

```mermaid
flowchart LR
    S["Stimulus1 (Simulation Stimuli)"] --> F["Gen 1st Order1 (General 1st order)"]
    F --> P["Probe1 (Simulation Probe)"]
    P --> R["Simulated Response 窗口 (Magnitude / Phase / Mag + Phase)"]
```

- `Simulated Response` 支持三个标签页：`Magnitude`（幅频，默认 Y 轴 `-15 dB` ~ `15 dB`，X 轴 `20 Hz` ~ `20000 Hz`）、`Phase`（相频）、`Mag + Phase`（双轴叠加，右 Y 轴 `degrees` 角度，默认约 `-60°` ~ `60°`），并支持勾选 `Window On Top` 置顶与调节 `Opacity` 透明度。

#### 5.2 模块控件与参数说明

从 `Filters` → `First Order` → `General (1st order)` 拖入画布后，实例名为 `Gen 1st Order1`。

| 控件位置 | 名称 / 悬停提示 | 默认值 / 选项 | 功能说明 |
| :--- | :--- | :--- | :--- |
| 顶部左图标 | `Bypassed`（旁路/直通开关） | 未旁路（启用滤波） | 启用时图标无红斜杠，按滤波器响应处理；点下呈红圈斜杠显示 `Bypassed` 时变为水平直通线（不受滤波影响）。 |
| 顶部中图标 | 滤波器类型切换按钮 | 三种形态循环切换 | 可切换为**低通**、**高通**、**直通（全通水平直线）**三种一阶形态。 |
| 顶部右图标 | 相位反转按钮 | 同相（未翻转） | 切换输出信号 **`Phase shifted 180 DEG`**（反相 180°）。 |
| 中部输入框 | `Freq (Hz)` | `1000` | 一阶滤波器的截止频率点（`Gain = 0 dB` 时对应 **`-3 dB`** 衰减点）。 |
| 底部输入框 | `Gain (dB)` | `0` | 整体通带增益微调（UP 主演示改为 `5 dB`，并表示实际应用中一般较少调节此项）。 |

#### 5.3 演示观察现象

1. **截止频率调整**：将 `Freq (Hz)` 从 `1000` 改为 `100` 后，低通滚降拐点同步左移至 `100 Hz`（`Gain = 0` 时在 `100 Hz` 处约为 `-3 dB`；当 `Gain = 5 dB` 时曲线整体上移约 `5 dB`，在 `100 Hz` 处降至约 `+2 dB`）。
2. **旁路效果**：点击左上角 `Bypassed` 后，尽管 `Gain` 仍显示 `5`，`Magnitude` 曲线仍瞬间拉平到 `0 dB` 直线，表明模块整体被旁路直通。
3. **180° 相位反转**：在 `Magnitude` 单图模式下看不出反相差异；切换到 `Mag + Phase` 后点击反相按钮，橙色相位曲线从当前视图中「消失」，原因是叠加 `180°` 相移后超出了默认相位 Y 轴显示范围（约 `-60°` ~ `+60°`），放大或调整 Y 轴范围即可重新看到曲线。

---

### 六、二阶滤波器实操（`General (2nd order)`）

从 `Filters` → `Second Order` → `Single Precision` → `1 Ch` → `General (2nd order)` 拖入画布，实例名为 `Gen Filter1`。悬停输出端口显示：`pin1: Filter Out` / `Data - Audio` / `Signal - Analog`。

#### 6.1 全部 11 种模式列表

点击模块顶部的滤波器类型图标，弹出 `General Filter Settings` 窗口，顶部下拉菜单包含以下 **11 种模式**：

| 序号 | 模式名称（英文原样） | 中文含义与说明 | 本集演示情况 |
| :---: | :--- | :--- | :--- |
| 1 | `Parametric` | 参量均衡滤波器（含 `Gain`、中心频率、`Q` 值） | **重点实操演示** |
| 2 | `Shelving` | 搁架式滤波器（高架/低架） | 未展开 |
| 3 | `General HP/LP/BP/BS` | 通用高通/低通/带通/带阻（含 `Q Factor`） | 演示 `Low Pass Filter` |
| 4 | `Butterworth/Bessel` | 巴特沃斯 / 贝塞尔滤波器（无 `Q` 值） | 演示 `Bessel Low Pass` |
| 5 | `Tone Control` | 音调控制（高低音调节） | 未展开 |
| 6 | `IIR Coefficient` | 直接输入 IIR 系数 | 仅提及，计划后续单讲 `IIR` / `FIR` |
| 7 | `First Order Filters` | 一阶滤波器子项 | 未展开 |
| 8 | `All Pass` | 全通滤波器（移相用途） | 未展开 |
| 9 | `Peaking` | 尖峰滤波器 | 未展开 |
| 10 | `Notch` | 陷波滤波器（窄带阻） | 未展开 |
| 11 | `Chebyshev` | 切比雪夫滤波器 | 仅口述提及 |

#### 6.2 重点演示模式参数对比

| 演示模式 | 子选项 | 核心参数与界面控件 | 视频实操数值与变化 |
| :--- | :--- | :--- | :--- |
| `Parametric` | — | 竖向 `Gain` 滑块（`-10` ~ `+10`）、`Gain` 数值框、旋转调节旋钮（刻度 `0` ~ `14`）、`Q` 输入框/微调（另附换算灰字 `Q'`）、频率框（默认 `1000`）、`Lock Freq.` 复选框 | `Gain` 拖至约 `+7 dB`、`Q = 0.71`（`1000 Hz`）→ 频率改为 `3000 Hz`、`Q = 0.50`；另实测 `Q = 3` 峰形**更陡峭**，`Q = 0.5` 峰形**更平缓**。 |
| `General HP/LP/BP/BS` | `Low Pass Filter` | `Freq (Hz)`（`3000`）、`Gain (dB)`（`0`）、`Q Factor`（`0.50`） | 需手动设定 `Q Factor`，提供标准二阶低通响应。 |
| `Butterworth/Bessel` | `Bessel Low Pass` | `Freq (Hz)`（`3000`）、`Gain (dB)`（`0`） | **没有 `Q` 值调节项**（响应原型已固定其阻尼/Q 特性），只需设定截止频率与增益。 |

> **小提示**：视频画面 `f_705s.jpg`、`f_722s.jpg` 中，用左侧竖向滑块把增益推至约 `+7 dB` 时，上方的 `Gain` 数值输入框仍显示为 `0`（而曲线峰值确实升至 `+7 dB`），这是该 SigmaStudio 界面控件的显示同步差异（实际调节以滑块/曲线为准）。

---

### 七、紧凑型二阶滤波器与 EQ 模块

#### 7.1 `Text-In (unlinked)`

- **路径**：`Filters` → `Second Order` → `Single Precision` → `1 Ch` → `Text-In (unlinked)`
- **画布实例与悬停提示**：实例名 `Txt Filter1`；悬停提示 `Text-In (unlinked)` / `1 Channel - Single Precision`。
- **界面构成**：直接集成在模块小卡片内部，无须弹出大对话框即可输入文字数值。包含顶部三个小图标（相位切换提示 `In phase`、类型切换如 `Peaking Filter`、旁路按钮）及四组文本框参数：
  - 切换示例 A（`f_762s.jpg`）：`Boost`（`0`）、`Freq`（`1000`）、`Q/Slp`（`1.41`）、`Gain`（`0`）
  - 切换示例 B（`f_793s.jpg`）：`Boost`（`0`）、`Freq`（`1000`）、`Bandwidth`（`1.41`）、`Gain`（`0`）
- **特点与定位**：UP 主总结其为**更简洁、快捷的操作工具**，只要参数一致，滤波数学本质和声学效果与 `General (2nd order)` **完全相同**；实际工程中用通用型（`General (2nd order)`）更为常见，按个人顺手程度任选其一即可。

#### 7.2 `Medium Size Eq` 回顾

- **路径**：`Filters` → `Second Order` → `Single Precision` → `1 Ch` → `Medium Size Eq`
- **悬停说明**（原话）：`Gives access to two General 2nd order IIR filters: Peaking EQ and Shelving EQ`。
- **两种模式对比**（根据 `07:56` PPT 画面整理）：

| EQ 类型 | PPT 界面核心参数 | 作用特征（PPT 摘要） |
| :--- | :--- | :--- |
| **`Peaking EQ`**（尖峰均衡） | `Gain`（默认 `0`）、滑块（`-10` ~ `10`）、频率（`500`；模块缩略图 `1000`）、`Q`（`1.41`，灰字 `Q' = Q`）、`Lock Freq.` | 可以增强或削弱某个频段，且可调整影响范围（`Q` 值）和程度，**不影响该频段以下或以上的所有频率**。 |
| **`Shelving EQ`**（搁架式均衡） | 子类型下拉（图中为 `Low Shelf`）、`Scale Gain (dB)`（`0`）、`Slope` 旋钮（`0` ~ `2`）、频率（`500`）、`Lock Freq.`（勾选） | 增强或削弱某个频段时，**会影响到该频段以下或以上的所有频率**。 |

> **衔接提示**：UP 主表示 `Medium Size Eq` 在本系列更早的期数中已经详细演示过（口述回忆为「第 110 期或 109 期，记不太清」），感兴趣的观众可回看对应前集。

---

### 八、实用技巧、易错点与勘误说明

#### 8.1 实用操作技巧

1. **无板卡离线学习**：初学滤波器时完全不需要接 `ADAU1701` 开发板或 `USBi` 下载器，直接用 `Simulation Stimuli` + `Simulation Probe` 即可在 `Simulated Response` 中直观验证各类滤波曲线。
2. **善用 `Mag + Phase` 排查反相**：幅度曲线对 `180°` 反相无变化，必须在 `Mag + Phase` 或 `Phase` 页观察；若相位线突然消失，优先检查右 Y 轴量程是否过窄（默认约 `±60°`）。
3. **合理选择滤波器精度与通道数**：`Filters` → `Second Order` 下有 `Single Precision` 和 `Double Precision` 之分，以及 `1 Ch` ~ `6 Ch`、`Multichannel` 多通道打包模块，多声道工程可直接选对应通道数模块以简化连线。
4. **`Q` 值记忆口诀**：在二阶 `Parametric` 模式下，**`Q` 值越大，峰/谷越窄越陡峭**（如 `Q = 3`）；**`Q` 值越小，影响频带越宽越平缓**（如 `Q = 0.5`）。

#### 8.2 易错点与画面/口述勘误

1. **PPT 中 `Shelf EQ` 的中文表述偏差**：`07:56` PPT 底部原文写作「`Shelf EQ` 是一种**高切或低切**滤波器」。严格来说，音频工程里「高切/低切」（High Cut / Low Cut）一般指低通/高通滤波器（LPF/HPF，会持续滚降切除高频或低频）；而 `Shelving EQ`（搁架式均衡）更准确的译名是**高架/低架滤波器**，它在转折频率以上或以下趋于恒定的平台增益/衰减（由 `Scale Gain (dB)` 决定），不会无限滚降。
2. **一阶滤波器旁路按钮口述差异**：`09:20` UP 主口述将左上角开关按钮称作「enable 使能，打开的话就是滤波，要不就是不滤波」；画面悬停提示实际为 **`Bypassed`**（呈现红圈斜杠图标时处于**旁路直通**状态，取消后滤波才生效）。
3. **二阶 `Parametric` 频率参数术语**：`11:20` UP 主在 `Parametric` 模式下也主动提醒「这可能叫截止频率不太合适」。确实，对于参量均衡/尖峰/陷波滤波器，该频率点应称为**中心频率（Center Frequency）**，而低通/高通滤波器的 `-3 dB` 点才称为**截止频率（Cutoff Frequency）**。
4. **`Simulated Response` 图例单位标注不一致（软件自身瑕疵）**：`10:10`（`f_610s.jpg`）复合视图中，右 Y 轴刻度单位标为 **`degrees`（角度）**（量程 `-60` ~ `60`），但右下角图例却误写为 **`IN1: phase(rad)`（弧度）**。实际绘图数值按角度（`degrees`）显示。
5. **模块名口述简化**：`12:30` UP 主口述将 `Text-In (unlinked)` 简称作「Text 的」，工程中完整显示名称为 `Text-In (unlinked)`；另外 PPT 标题写作 `medium size EQ`，软件树目录中标准拼写为 `Medium Size Eq`。

---

### 九、评论区补充信息

- **硬件选型与自制扩展板经验（读者 `@突类`）**：
  - 淘宝购置 `ADAU1466` 芯片单价约 `60` 多元，综合贴片难度考虑，直接买 `ADAU1467` 核心板（约 `200` 多元）更省事。
  - 实测链路：**PC 光纤 S/PDIF 输入 → `ADAU1467` 核心板 → 多片 I²S 输入的 D 类功放 IC 后级**，使用体验良好。
  - 后续计划画一块扩展板，引出多路 I²S 进出排针，并额外集成一路 **`PCM1794` → `OPA4134` → `TPA6120`** 耳放电路（电源方案待定）。
- **SigmaStudio 按键延时时序技巧（读者 `@突类`）**：
  - 通过 DSP 开发板上的**一个 GPIO 按键，一键控制另外两个 GPIO 输出延时切换高低电平**，分别接入后级功放 IC 的 **`enable`** 和 **`mute`** 引脚，用于实现开关机控制时序。
- **UP 主回复要点**：
  - 回复 `@新歌数码音频`（关于「这个像做 EQ」）：明确指出 SigmaStudio 除了通用一二阶滤波器外，还提供了**专门的 EQ 控件**。
  - 回复 `@阿维Supra`：再次强调 SigmaStudio **无需编写代码**，只需拖拽模块连线即可使用，非常友好地适合非专业 DIY 爱好者体验数字音频处理。
  - *（注：子评论中 UP 主 `回复 @油泥青年` 为原帖主 `@突类` 交互回复，疑为其曾用昵称。）*


---

<a id="06_113_FIR滤波器设计与频率响应"></a>

## ADI Sigma DSP FIR 滤波器设计和频率响应 — 视频总结

> **原视频**：[ADI Sigma DSP FIR滤波器设计和频率响应—DIY音频功放（113）](https://www.bilibili.com/video/BV1VH4y1Q7JC/)
> **UP 主**：废土科学实验室（小梦老师） | **发布时间**：2023-09-15 | **时长**：11:35（695 秒）
> **系列**：DIY 音频功放（113） / Sigma DSP 专题（6）
> **视频简介**：介绍 SigmaStudio 中 FIR 数字滤波器的用法，以及使用 MATLAB 的工具箱设计 FIR 滤波器系数，并导入到 SigmaStudio 中，并使用探针显示滤波器频率特性。
> **标签**：`设计` `音频` `DIY` `功放` `滤波器` `频率` `DSP` `响应` `科技创新大论坛`

---

### 一、核心摘要

1. **FIR 在 SigmaStudio 中调用极简，难点在系数设计**：在 `ADAU1701` 工程里只需拖入 `Filters → FIR → FIR Filter` 模块并填写系数表，但不能手动乱填系数，需要借助外部滤波器设计工具计算导出。
2. **完整实操 MATLAB `Filter Designer` → `SigmaStudio` 流程**：演示使用 MATLAB 默认内置的 `Filter Designer`（窗函数法 / `Hamming` 汉明窗 / 14 阶低通）生成 **15 个中心对称系数**，再通过导出 ASCII 文件或直接复制粘贴导入 `Table Editor`。
3. **离线仿真验证幅频与相频特性**：用 `Simulation Stimuli` + `Simulation Probe` 查看 `Simulated Response`，直观展示 FIR 滤波器的平坦通带、陡峭滚降及通带内**线性相位**优势。
4. **重要踩坑揭示（采样率必须匹配）**：本集演示在 MATLAB 中设了 `Fs = 1000 Hz`、`Fc = 200 Hz`（归一化截止频率 `0.2`），但 SigmaStudio 工程运行在 **`48 kHz`**，导致仿真实际截止频率变成了 `48000 × 0.2 = 9600 Hz`（约 `9.6 kHz`）——正好解释了评论区观众的核心疑问。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00 – 01:55` | 开场与主题 | 说明本集专门讲解 `FIR`（有限冲激响应）滤波器；强调软件调用简单、核心在外部工具设计系数，以实操为主 |
| `01:55 – 03:30` | ADI 官方 Wiki 资源 | 打开 SigmaStudio Toolbox 的 `FIR Filter` 文档页，查看概述、系数上限、外部工具推荐与 Python 脚本示例 |
| `03:30 – 05:18` | SigmaStudio 中调用 FIR | 在 `ADAU1701`（`48 kHz`）下拖入 `Filters → FIR → FIR Filter`，展示 `Table Editor` 与系数个数输入框（10 → 16 → 15） |
| `05:18 – 07:30` | MATLAB `Filter Designer` 设计 | 选择 `Lowpass` + `FIR Window`（`Hamming`）+ `Specify order: 14` + `Fs=1000`、`Fc=200`，点击 `Design Filter` 并导出/查看系数 |
| `07:30 – 08:38` | 导入系数至 `Table Editor` | 直接复制粘贴 15 个系数到 `FIR1` 的 `Table Editor`，核对首尾对称性 |
| `08:38 – 10:35` | 离线仿真与幅相响应 | 连接 `Simulation Stimuli` 与 `Simulation Probe`，查看 `Magnitude` 与 `Phase` 曲线并讲解陡峭滚降与线性相位 |
| `10:35 – 11:35` | 总结与后续预告 | 提及 `FIR1` 左侧开关（enable/启用与否）、说明无硬件试听演示，预告后续可介绍更轻量的系数设计工具及硬件实测 |

---

### 三、ADI 官方 Wiki 资源速览

UP 主打开了 ADI 官方文档中 FIR 滤波器的页面：

- **官方文档 URL**：`https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox/filters/firfilter`
- **上位目录（Filters）**：列出 `FIR Filters` 家族包括：
  - `FIR Filter`（本集演示，也是 `ADAU1701` 工程树中可见的唯一 FIR 模块）
  - `General FIR Filter`
  - `FIR Filter Pool`
  - `NLMS Adaptive Filter`
  - `Modified Fx LMS`
  - `FxLMS Filter`
- **文档要点**：
  - 使用步骤：拖入模块 → 点击 `Table` → 填入外部工具算出的系数（页面说明 `Max is 800.`，实际受具体芯片内存限制，如 `ADAU1701` 的 `MaxParam` / `MaxData` 资源）。
  - 系数越多（阶数越高），越接近理想滤波器，但占用 DSP 内存与指令越重。
  - 官方提及采用 Parks-McClellan（Remez 交换算法）等 CAD 工具，例如 Momentum Data Systems 的 `QED1000`（`www.mds.com`）。
  - 页面底部附有 Python 脚本动态更新 `FIR1` 系数的示例（`Scripting the FIR Filter from Python`）。

---

### 四、实操流程：MATLAB → SigmaStudio

```mermaid
flowchart LR
    A["MATLAB Filter Designer"] -->|"设计 14 阶低通 FIR (15 个系数)"| B["导出 ASCII 文件 / 直接复制"]
    B -->|"Ctrl+V 粘贴至 Table Editor"| C["SigmaStudio: FIR1 (48 kHz)"]
    D["Simulation Stimuli"] --> C
    C --> E["Simulation Probe"]
    E --> F["Simulated Response (Magnitude / Phase)"]
```

#### 1. SigmaStudio 添加 `FIR Filter`

- **环境**：`ADAU1701`（`DSPSigma100`），工程采样率 **`48 kHz`**（未接硬件，处于 `Design Mode`）。
- **模块路径**：`TreeToolBox` → `(IC 1) ADAU1701` → `Filters` → `FIR` → `FIR Filter`。
- **界面操作**：
  - 模块上方输入框控制**系数个数（抽头数）**：演示从默认 `10` 改为 `16`，再改为 **`15`**（对应 **14 阶** FIR 滤波器，即 `系数个数 = 阶数 + 1`）。
  - 点击 **`Table`** 按钮打开 `Table Editor`（含 `Save table values`、`Load table values`、`Update` 按钮），用来输入/查看系数。
  - 模块左上角为启停开关（口述 `enable` 启用/禁用）。

#### 2. MATLAB `Filter Designer` 设计参数

UP 主使用 MATLAB 自带的 `Filter Designer` 工具箱（评论区确认：安装 MATLAB 时默认包含，无需单独安装）：

| 参数项 | 演示设置值 | 说明 |
| :--- | :--- | :--- |
| `Response Type` | `Lowpass`（低通） | 亦可切换 `Highpass`、`Bandpass`、`Bandstop`、`Differentiator` 等 |
| `Design Method` | `FIR` → `Window`（窗函数法） | 默认演示为 `Direct-Form FIR` |
| `Filter Order` | `Specify order: 14` | **14 阶** → 生成 **`15` 个滤波器系数** |
| `Options` | 勾选 `Scale Passband`，`Window: Hamming` | 汉明窗；下拉亦可见 `Bartlett`、`Blackman`、`Kaiser`、`Rectangular` 等 |
| `Frequency Specifications` | `Units: Hz`、`Fs = 1000`、`Fc = 200` | ⚠️ 演示随意填了 `1000 Hz`，未与 SigmaStudio 的 `48 kHz` 对齐（见下文勘误） |
| `Magnitude Specifications` | （固定提示） | 窗函数法截止频率处衰减固定为 **`6 dB`**（通带增益一半） |

- 点击 **`Design Filter`** 生成幅频响应图（MATLAB 中显示在 `200 Hz` 处为 `-6 dB`）。
- **导出系数两种方式**：
  1. `File` → `Export` → `Coefficient File (ASCII)` 保存为文本文件（注：若后续在 SigmaStudio 用 `Load table values` 需注意格式兼容）。
  2. 直接从 MATLAB 系数列表窗口全选 **`Ctrl+C`** 复制，然后到 SigmaStudio 的 `Table Editor` 中 **`Ctrl+V`** 粘贴。

#### 3. 核对系数对称性并连线仿真

- 将 15 个系数粘贴进 `FIR1` 的 `Table Editor` 后，确认 **`Table` 计数框为 `15`**（切勿少于实际系数个数，以免截断破坏对称性）。
- **线性相位特征核对**：视频中强调 FIR 窗函数设计系数应**中心对称**（如第 `1` 项与第 `15` 项相等、第 `2` 项与第 `14` 项相等；以第 8 项为中心）。
- **离线仿真连线**：
  - `TreeToolBox` → `Schematic Design` → 拖入 `Simulation Stimuli`（激励）接 `FIR1` 输入，`Simulation Probe`（探针）接 `FIR1` 输出。
  - 点击探针打开 **`Simulated Response`** 窗口：
    - **`Magnitude`（幅频）**：`20 Hz ~ 数 kHz` 通带非常平坦（`0 dB`），在 **`~9.6 kHz`** 处达到 `-6 dB` 后快速陡峭滚降。
    - **`Phase`（相频）**：通带内相位随频率平滑变化，呈近似线性的相位特性（视频中以半对数横轴显示为向下弯曲的平滑曲线，Linear-Hz 下为直线）。

---

### 五、关键易错点与勘误说明

1. **【核心踩坑】MATLAB `Fs` 与 SigmaStudio 采样率不一致导致截止频率偏移**
   - 演示中 MATLAB 设了 `Fs = 1000 Hz`、`Fc = 200 Hz`，归一化数字截止频率为 $f_c / f_s = 200 / 1000 = 0.2$。
   - 系数本身是无量纲数字序列，导入运行于 **`Fs = 48000 Hz`** 的 SigmaStudio 工程后，实际截止频率等比放大为：
     $$F_{c,\text{实际}} = 0.2 \times 48000 = 9600\text{ Hz}\ (9.6\text{ kHz})$$
   - **正确做法**：设计音频 FIR 时，MATLAB 中的 `Fs` **必须**填成与 SigmaStudio 一致的采样率（如 `48000` Hz），否则截止频率会成倍偏移。
2. **阶数与系数数量关系**
   - `Filter Order = N`（例如 `14`）对应 `N + 1` 个抽头/系数（`15` 个）。SigmaStudio 模块顶部填写的是**系数个数**，不是阶数。
3. **本集局限与后续建议**
   - 本集未连接硬件板卡，未做实际音频信号输入/输出试听对比；
   - `MATLAB` 体积较大，UP 主预告后续可介绍更轻量便捷的 FIR 系数设计软件；
   - 对音频低频段（如几十到几百 Hz 分频），`48 kHz` 采样率下 14 阶 FIR 过渡带极宽，通常需要**数百阶**才能获得陡峭滚降（同时须注意 `ADAU1701` 指令/RAM 上限与群延时）。

---

### 六、评论区补充信息

- **`MATLAB Fc` 与 `SigmaStudio Fc` 为何不同？**（`beprojack` 提问）
  - UP 主推测可能与采样频率 `Fs` 有关——经核对本集视频画面（`Fs = 1000, Fc = 200` 导入 `48 kHz` 工程后截止点落于约 `9.6 kHz`），**100% 确认正是 `Fs` 不一致所致**。
- **`Filter Designer` 工具如何安装？**（`志峰至极` 提问）
  - UP 主回复：安装 MATLAB 时属于默认自带选项（Signal Processing Toolbox），无需额外操作。
- **关于 `FIR` 系数 vs `Auto EQ`**（`心中砍砍价` 反馈）
  - 观众表示本集理清了 FIR 系数生成来源，同时认为做音箱调试时 `Auto EQ` 用起来更省心。
- **关于硬件平台进度**（`junyuedn` 提问）
  - UP 主回复：自研全数字 DSP 平台初步实验已成功，但飞线凌乱仍需调整，预计 10 月后（即第 115 期及后续）再做视频展示；同时坦诚不擅长 USB 声卡模拟输入/麦克风及 USB 转 `I2S` 底层研发。
- **关于「如何调出好听的 EQ 声音」**（`第五发言者` 提问）
  - UP 主明确表示本系列专注软件操作与电子技术实现，不擅长主观听感调音。


---

<a id="07_115_硬件平台开发进度"></a>

## Sigma Studio 软件的硬件平台开发进度 — 视频总结

> **原视频**：[Sigma Studio软件的硬件平台开发进度—DIY音频功放（115）](https://www.bilibili.com/video/BV1Vh4y1z7rb/)
> **UP 主**：废土科学实验室（小梦老师） | **发布时间**：2023-10-13 | **时长**：10:37（637 秒）
> **系列**：DIY 音频功放（115） / sigma DSP（7）
> **视频简介**：功能性试连接成功，还存在一些需改进的问题。将来测试完毕会先把电路原理图公布给大家，大家先玩起来！相应录一些视频告诉大家使用。开发硬件平台的目的：方便 DIY 玩家使用 ADI 的 sigma studio 软件开发自己的基于 DSP 的音频系统，让不懂编程的爱好者也能使用音频 DSP 算法。下一步工作：设计接口，简化连接；改进 I2C 写入部分，引入单片机；确定板卡连接方式；设计电源。
> **标签**：`DIY` `音频` `软件` `硬件` `功放` `耳放` `经验分享` `放大器` `数字功放` `分享我的专业知识` `万物研究所·第11期`

---

### 一、核心摘要

本集是「废土科学实验室」`sigma DSP` 专题的第 7 期阶段性进度汇报，重点介绍自研 **SigmaStudio 配套全数字硬件平台** 的试连接成果、方案架构及后续改进方向：

1. **功能性试连接已跑通**：两块自制实验板（`ADAU1701` DSP 板 + ST `STA339` 纯数字功放板）已通过杜邦飞线完成联调，并成功直驱**无内置分频器的自制两分频音箱**（高音与惠威 5 寸中低音分别由独立通道驱动）。
2. **明确全数字平台定位与分工**：针对现有 `ADAU1701` 迷你评估板使用上的不便，本平台采用 **PC → USB 数字界面（拟外购）→ `I²S` → `ADAU1701` DSP（自制）→ `I²S` → 数字功放（自制，约 30–40 W）→ 音箱** 链路，力求全程无 AD/DA 转换，方便零编程 DIY 玩家图形化调用 DSP 算法。
3. **直面功放芯片选型的权衡**：当前试用的 `STA339` 本身自带 DSP 功能，与前端 `ADAU1701` 存在一定功能重叠与资源浪费，但因其界面友好度不如 SigmaStudio、且一时未找到更合适的纯数字替代芯片，目前暂作为过渡验证方案。
4. **明确 4 项下一步整改任务**：接口整合与简化连线、引入单片机改进 `I²C` 写入控制、确定板卡连接方式与结构尺寸、整合多板供电电源设计；UP 主计划在 2023 年 10 月（视业余时间而定）推进，完成后将先公开电路原理图并录制配套使用视频。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00 – 01:37` | 开场与背景 | 回顾近期 SigmaStudio 教程使用官方 Mini 板/同类开发板的不便之处，说明该工具图形化免编程、对 DIY 玩家友好，并回应观众对配套硬件平台进度的询问 |
| `01:37 – 01:40` | 主要内容目录 | 列出本期 4 个部分：当前进度、开发目的、平台设计、存在问题 |
| `01:40 – 03:53` | 当前进度 | 展示两块自制实验板与飞线联调现场、以及自制两分频音箱（惠威 5 寸单元、箱内无硬件分频器），确认功能性试连接成功但连线非常杂乱 |
| `03:53 – 05:37` | 开发目的 | 展示 `ADAU1701` 迷你评估板配图，阐明平台目标与三大核心特点（数字音源/`I²S`/无 AD·DA 全数字链路、ADI SigmaDSP、中小功率约 30–40 W 数字放大级） |
| `05:37 – 07:58` | 平台设计 | 讲解五级信号流框图（电脑 → USB 界面 → `ADAU1701` → `STA339` 40W → 自制音箱），分析 `STA339` 自带 DSP 带来的选型纠结，并说明后续开源原理图的计划 |
| `07:58 – 09:55` | 存在问题与实测效果 | 梳理接口、单片机 `I²C` 写入、板卡连接与电源（红笔手写补充）4 项待改进工作；展示基于导入 SPL/阻抗数据由 SigmaStudio 分频工具自动生成的频响仿真曲线 |
| `09:55 – 10:37` | 结语与时间预期 | 说明如 10 月份业余时间充裕预计可完成推进，感谢观看并预告下期继续分享 ADI SigmaDSP |

---

### 三、开发目的与平台定位

UP 主在前期录制 SigmaStudio 教程时一直使用 ADI 官方 `ADAU1701` Mini 评估板或类似的兼容开发板，实际体验中仍有不少不便之处。因此希望专门设计一套更贴合 DIY 爱好者习惯的硬件平台。

- **核心目标**：方便 DIY 玩家（尤其是缺乏编程经验的爱好者）使用 ADI SigmaDSP 及图形化软件 **SigmaStudio**（拖拽图标、连线即可调用复杂音频算法），快速搭建属于自己的音频系统。
- **三大主要特点**（结合 PPT 与口述）：
  1. **全数字信号过程**：采用数字音源与 `I²S` 数字传输，尽量省去多余的 A/D、D/A 转换环节，实现全数字音频链路（UP 主坦言纯数字方案在个别指标上未必胜过纯模拟设备，但希望进行相关试验探索）。
  2. **核心基于 ADI SigmaDSP**：保留对 `SigmaStudio` 软件生态的原生支持。
  3. **内置中小功率数字放大级**：目标输出功率约 **30–40 W**，定位适合卧室、桌面或普通室内环境的轻量级听音功放系统。

> **画面配图说明**：PPT「开发目的」页顶部标有 `ANALOG DEVICES` 与 `ADAU1701 Mini Evaluation Board`，右侧配图为一块红色 PCB 开发板（左下角丝印为 `ADAU1701 REV:03.1`，板载 3 个旋钮电位器、2 个按键、多组 3.5mm 音频接口及排针，属市面上常见的迷你评估板形态；具体厂商丝印图标未在视频中说明，此处不作臆测）。

---

### 四、硬件架构与信号链路设计

#### 1. 系统架构图（含规划改进模块）

```mermaid
flowchart LR
    PC["电脑 (PC / 数字音源)"] -->|"USB"| USBCard["USB 数字界面卡 (拟外购成品)"]
    USBCard -->|"I2S 数字音频"| DSP["SigmaDSP 处理板: ADAU1701 (自制)"]
    DSP -->|"I2S (电子分频后输出)"| AMP["纯数字功放板: STA339 40W (自制)"]
    AMP -->|"2线: 高音通道"| TW["自制音箱: 高音单元 (无硬件分频器)"]
    AMP -->|"2线: 中低音通道"| WF["自制音箱: 惠威 5 寸单元 (无硬件分频器)"]
    MCU["单片机 MCU (规划中)"] -.->|"I2C 写入/配置"| AMP
    PWR["整合供电电源 (规划中)"] -.->|"集中供电"| DSP
    PWR -.->|"供电"| AMP
```

#### 2. 硬件模块与器件清单

| 模块名称 | 获取方式 | 芯片/规格（据视频） | 现状与功能说明 |
| :--- | :--- | :--- | :--- |
| **电脑（PC）** | 既有设备 | 存储数字音源 | 提供无损/数字音频源，同时运行 SigmaStudio 进行调音 |
| **USB 数字界面卡** | **外购成品**（不自研） | 需支持输出标准 `I²S` | 市面成熟方案已较完善；只要能把 PC 音频转为 `I²S` 即可接入 |
| **SigmaDSP 处理板** | **UP 主自制**（绿色 PCB） | `ADAU1701`（*注：PPT 简写为 `AD 1701`，实际完整型号为 `ADAU1701`*） | 核心 DSP 级，负责接收 `I²S`、执行电子分频等 DSP 算法并再次输出 `I²S`；板卡丝印在实拍照片中较模糊，无法完整辨认 |
| **数字功放板** | **UP 主自制**（绿色 PCB） | ST `STA339`（PPT 标 `STA 339 40W`） | 后级纯数字放大（目标 30–40 W），实拍板载 2Pin 电源端子（接红黑线）与 4Pin 喇叭输出端子；*另据 ST 官方资料核实，`STA339`（常见后缀 `BW`/`BWS`）属于 Sound Terminal® 单芯片全数字功放系统，内置 DSP（支持 biquad/双频段 DRC），`I²S` 输入 + `I²C` 控制，立体声典型输出 2×20 W（8 Ω，总计 40 W）* |
| **调试/烧录排线板** | 现场辅助连接 | 实拍右侧可见发光小板（红/绿 LED）与彩虹排线 | 画面未标注具体型号，未做口述说明（疑为配套在线调试/下载板，按视频事实不作定论） |
| **自制测试音箱** | UP 主自制 | 木质两分频箱体，中低音为**惠威（HiVi）5 寸单元**（高音型号未提及） | **箱体内部不带任何有源或无源硬件分频器**，靠 4 根喇叭线直接从功放板分别驱动高音与中低音单元 |

#### 3. 平台设计中的关键权衡：`STA339` 的「纠结」

UP 主在讲解 `STA339` 功放板时，在 PPT 右上方红字写出 `AD D/A` 并将 `STA 339` 反复圈画，道出了当前最大的选型痛点：

- **选择初衷**：想实现全程无 AD/DA 转换的纯数字链路，筛查了许多数字功放芯片后，暂未找到非常满意的纯功放无 DSP 替代方案，最终先选用了 ST 的 `STA339` 实验板。
- **核心矛盾**：`STA339` 自身**已经集成了 DSP 功能**，同样可以编程实现分频等处理；但它的软件配置界面友好度不如 ADI `SigmaStudio` 好上手。将 `ADAU1701` 与 `STA339` 串联后，相当于把 `STA339` 内部的 DSP 能力闲置浪费了。
- **接口取舍提示**：PPT 顶部特别注明——当前版本「**方便调试为目的，如改成正式版，接口上会需要一些取舍！**」

---

### 五、当前联调效果与分频曲线观察

在试连接验证中，UP 主将自制音箱的喇叭参数导入 **SigmaStudio 自带的分频器设计工具**，在几乎未做手动精调（仅口述「好像调了一点点相位」）的情况下自动生成电子分频方案并成功出声。

- **输入数据**：扬声器的 **SPL（声压级频响）数据** 与 **阻抗（`Z`）数据**（*据评论区补充，数据系 UP 主早期制作运放分频器时实测获得，仅微调格式后复用*）。
- **画面曲线特征读取**（`07:58 – 09:55` 右下角仿真图）：
  - **横轴**：对数频率 `20 Hz` – `20000 Hz`（刻度标注 `20`、`100`、`1000`、`10000`）。
  - **纵轴**：幅值 `-20 dB` – `+20 dB`（刻度间隔 `5 dB`）。
  - **分频点标记**：图中绿点位于 **`3 kHz`（`3000 Hz`）、`0 dB`** 处；低通与高通响应曲线组在约 `2.5–3 kHz` 区域交叉滚降（平滑细绿/细橙曲线在 `3 kHz` 附近交叉，带单元响应波动的蓝/橙红色曲线在略低于 `3 kHz` 处交叉）。
  - **合成总频响（蓝色填充区与黑色包络线）**：
    - `500 Hz` 以下随频率降低自然滚降（`100 Hz` 处约 `-11 dB`，`20 Hz` 附近低于 `-20 dB`）；
    - `500 Hz` – `10 kHz` 频段整体贴近 `0 dB` 平坦延伸，约 `1.5–7 kHz` 区间存在约 `±1 dB` 的轻微起伏（UP 主用红笔在此频段上方打勾，并手写标注 `SPL`）；
    - `10 kHz` 以上呈现约 **`+2 dB`** 的平直台阶（视频未解释该处台阶成因，推测与导入频响数据上限范围有关）。

---

### 六、存在问题与下一步工作清单

PPT「存在问题」页列出了 3 条待办，UP 主录制时用红笔补充了第 4 条「**电源**」（视频简介已完整同步此 4 项）：

| 序号 | 待改进项 | 来源 | 当前痛点与具体规划 |
| :---: | :--- | :--- | :--- |
| 1 | **设计接口，简化连接** | PPT 原文 | 现阶段各板间用大量彩虹/杜邦飞线互联，极为杂乱，需要统一并规范接口定义 |
| 2 | **改进 `I²C` 写入部分，引入单片机** | PPT 原文 | 当前试运行阶段配置不便；计划在功放板（`STA339`）侧引入一颗 **MCU 单片机**，专门负责 `I²C` 初始化写入与控制 |
| 3 | **确定板卡连接方式** | PPT 原文 | 明确各板卡之间的物理接插结构、板卡外形尺寸以及各接口摆放位置 |
| 4 | **设计电源（供电整合）** | 录制时手写补充 & 简介 | 当前多块板卡无法长期独立各接一个电源；后续计划把电源整合到**功放板**上，由功放板统一为 `ADAU1701` 等其他板卡取电供电（具体方案尚未完全定型） |

> **开源与发布计划**：UP 主承诺待电路测试与改版完毕后，会**先把电路原理图公开给大家**，让大家先动手玩起来，并配套录制相关使用教学视频；按 `2023-10` 发布时点口述，若 10 月业余时间允许，会争取推进落地。

---

### 七、易错点、笔误与注意事项

1. **PPT 芯片命名简写**：
   - 第 5–7 页将 DSP 芯片写作 **`AD 1701`**，实际 ADI 完整芯片型号为 **`ADAU1701`**。
   - 第 5–7 页将功放芯片写作 **`STA 339`**，实际 ST 常见完整料号带后缀（如 `STA339BW` / `STA339BWS`），标注功率 `40W` 为双声道总功率（典型 2×20 W @ 8 Ω）。
2. **口语读音习惯**：UP 主口述将 `I²S` 念作「I 方 S」，将 `I²C` 念作「I 方 C」，查阅数据手册与接口定义时注意对应标准总线名称。
3. **无硬件分频器直驱提示**：本实验音箱箱体内**没有任何分频电容/电感**，两路功放输出线分别直连高音与中低音单元。DIY 复现此类电子分频系统时，**务必先确保 DSP 分频程序正确下载并生效后再接高音单元播放**，避免全频低频大信号直灌高音导致烧毁（本集未口述该提醒，系电子分频实操常规注意事项）。
4. **跨集关联提示**：本集承接专题第 1 期（`DIY 音频功放 107` / `sigma DSP 1`）中演示的 `ADAU1701` 开发环境、`Crossover` 分频与 `Speaker Response : MLSSA` 频响导入功能，将其落地到「全数字电子分频功放」硬件平台上完成首次闭环验证。

---

### 八、评论区补充信息

本集评论区共 2 组高价值互动：

- **早期电路图获取**（用户 `someone-_-` 提问「来个电路图」）：
  - UP 主回复：**「已私信」**（说明测试阶段已在私信渠道向感兴趣的观众分享过初步原理图，公开版待后续测试完成后发布）。
- **USB 界面选型与扬声器频响测量来源**（用户 `心中砍砍价` 提问「usb 界面用什么方案？自制还是外购带？分频参数是用 usb 界面实测的吗？」）：
  - **USB 界面方案**：UP 主明确**打算从网上外购现成的 USB 数字界面**（市面上已做得比较完善），自己仅专注设计 **DSP 级**和**放大级**。
  - **分频测量数据来源**：本次导入的扬声器参数**并非使用该 USB 界面现测**，而是 UP 主**以前制作基于运放的分频器时测量保存的数据**，此次稍微修改数据格式后直接复用。


---

<a id="08_116_源Source使用"></a>

## Sigma Studio音频软件_源（Source）使用—DIY音频功放（116）

> - **原视频链接**：[Sigma Studio音频软件_源（Source）使用—DIY音频功放（116）](https://www.bilibili.com/video/BV1Tu4y1W7xm)（`BV1Tu4y1W7xm`）
> - **UP 主**：废土科学实验室（主讲：小梦 / 水印：`Wasteland Science Lab` / `WSL`）
> - **发布时间**：2023-10-21
> - **视频时长**：10 分 50 秒（650 秒）
> - **系列期数**：自己动手 DIY 音频功放系列之（116）—— Sigma DSP（8）
> - **视频简介**：介绍软件工具里面的信号源（Source）大类里面有哪些工具，常用工具的演示。
> - **视频标签**：`软件`、`音频`、`DIY`、`音频DSP`、`Sigma DSP`、`耳放`、`功放`、`放大器`、`数字功放`、`一学就会的技能点`、`新手老师进化论`
> - **数据快照**：播放 1,443 ｜ 点赞 38 ｜ 投币 18 ｜ 收藏 11 ｜ 分享 4 ｜ 弹幕 0 ｜ 评论 0

---

### 一、核心摘要

1. **按大类梳理 SigmaStudio 工具库**：针对 SigmaStudio 工具栏模块繁多、无法逐一演示的情况，UP 主采用“先分类总览、再挑常用模块实操演示”的思路，本集聚焦 **Sources（信号源）** 大类，覆盖其全部 9 个子分类。
2. **明确最核心常用子类**：`Oscillators`（振荡器，包含正弦波、方波、三角波、锯齿波、脉冲及 `Beep Sources` 提示音等）是日常测试与发声最常用的子类；`Linear Sweep` / `Logarithmic Sweep` 常用于扬声器扫频测量；`White Noise` 用于噪声源叠加测试。
3. **直观理解引脚颜色与受控源机制**：纯信号源模块左侧无输入端口，右侧蓝色圆点为音频输出；**橙色圆点**代表受控/控制信号引脚——如 `DC Input Entry` 输出橙色控制量接入 `VCO` 左侧橙色受控输入端，从而调节输出频率。
4. **掌握 DSP 定点格式与软件参数设置**：实操展示了 `Chime Frequency` 的时间-频率包络编辑器、`DC Input Entry` 的 **`5.23` 定点数据格式**（口述误为「5.32」，下文已勘误）、`Sine Tone` / `Square wave` 频率与开关、`Linear Sweep` 四项参数，以及使用 `Signal Merger` 合并白噪声与正弦波。
5. **演示边界清晰**：本集为纯软件功能与连线方式演示，未连接硬件板卡进行实际出声测试。

---

### 二、视频时间线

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

### 三、SigmaStudio 演示环境与工程概览

根据视频实操画面（`05:22`），本集演示环境参数如下：

| 项目 | 画面实测信息 |
| :--- | :--- |
| 软件名称 | `Analog Devices - SigmaStudio`（工程默认名 `[*Design 1]`，画面未标示具体小版本号） |
| 目标 DSP 芯片 | `(IC 1) ADAU1701` |
| 系统采样率 | `48 kHz` |
| 当前模式 / 缩放 | `Design Mode` / `100%` |
| 资源面板 (`IC 1`) | `Availabl...`: `2000`；输入数（标签截断 `...Inputs`）: `10`；输出数（标签截断 `...Output...`）: `12`；`MaxDataM...`: `2000`；`MaxPara...`: `1024`；`MaxProg...`: `1024`；`Type`: `DSPSigma100` |
| 硬件连接 | 本集未连接物理硬件板卡与仿真探头，仅在 `Schematic` 画布演示模块与参数 |

#### 模块引脚颜色速查（本集画面实测）

| 圆点颜色 | 含义 | 本集出现的典型模块与端口 |
| :--- | :--- | :--- |
| **蓝色** | 标准音频信号输出 | `Chime1` 右端、`Tone1` 右端、`Square1` 右端、`Sweep1` 右端、`VCO` 右端、`W Noise1` 右端、`Mg1` 右端 |
| **橙色** | 控制 / 直流参数信号 | `DC1` 右端输出；`VCO` 左端受控输入；`Chime1` 左端控制输入（未接线时呈偏橙/棕红色小点） |
| **绿色** | 多路音频混合输入（合并端） | `Signal Merger`（`Mg1`）左侧两个输入端口 |

---

### 四、`Sources`（信号源）九大子类全览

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

### 五、常用信号源实操演示与参数详解

#### 5.1 `Chime Frequency`（时间-频率包络提示音）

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

#### 5.2 `DC Input Entry`（直流控制量输入）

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

#### 5.3 `Sine Tone` 与 `Square wave`（固定频率振荡器）

- **模块路径**：
  - `Sources → Oscillators → Sine Tone`（画布默认名：`Tone1`）
  - `Sources → Oscillators → Square wave`（画布默认名：`Square1`）
- **操作界面与参数**（`07:42`、`08:00` 实测）：
  - **频率输入框**：演示中两模块默认显示 **`500.01`**（Hz），直接输入所需频率即可。
  - **启停复选框**：**`on / off`**，勾选开启输出。
  - **输出端口**：左侧无输入，右侧为蓝色音频输出圆点。
- UP 主说明同目录下的 `Sawtooth wave`、`Triangle wave` 等波形模块用法与此基本一致。

---

#### 5.4 `Sweep (Linear) with on/off...`（线性扫频）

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

#### 5.5 `VCO`（压控振荡器 / 受控信号源）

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

#### 5.6 `White Noise` 与 `Signal Merger` 混音叠加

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

### 六、实用技巧、易错点与勘误说明

#### 6.1 口述/画面笔误与勘误（温和说明）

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

#### 6.2 实用技巧与注意事项

- **快速识别模块类型**：纯信号源（如 `Sine Tone`、`Linear Sweep`、`White Noise`）左侧**没有**输入圆点；若左侧出现**橙色圆点**（如 `VCO`），说明该模块需要接收外部控制量才能工作，可用 `DC Input Entry` 等橙色输出模块驱动。
- **叠加测试信号方法**：如需在正弦波、音乐等信号上叠加白噪声做测试，不要直接把两根输出线强行接在同一引脚上，而应从 `Mixers/Splitters → Mixers → Single Control → No Slew (Standard) → Signal Merger`（或各类 Mixer）进行合并。
- **按需求选线性或对数扫频**：视频提示两者均常用于扬声器等测量场景；人耳听感与倍频程分析通常更关注对数扫频，等频率间隔分析则用线性扫频。
- **本集无硬件试听环节**：UP 主考虑接硬件出声演示意义不大且拉长时长，仅做了界面与参数层面的用法讲解；实际连板听音时请务必注意音量控制，尤其是 `Sine Tone` / `White Noise` / `Sweep` 默认输出幅值较高（满量程附近），直连功放/扬声器或耳机前建议先串接音量控制或衰减模块。

---

### 七、评论区补充信息

本集评论区暂无额外技术补充（`meta.json` 显示 `reply: 0`，`replies` 为空）。


---

<a id="09_117_GPIO调音量实例"></a>

## Sigma Studio音频软件用GPIO调音量实例 — DIY音频功放（117）

> - **原视频**：[Sigma Studio音频软件用GPIO调音量实例—DIY音频功放（117）](https://www.bilibili.com/video/BV1KG411C7FB)（`BV1KG411C7FB`）
> - **UP 主**：废土科学实验室（小梦）
> - **发布时间**：2023-10-28
> - **视频时长**：12:49（769 秒）
> - **系列期数**：自己动手 DIY 音频功放系列（117） / sigma DSP（9）
> - **视频简介**：介绍软件中的工具控件，包括IO类、GPIO类、GPIO Conditioning中的工具用法。通过ADI官方应用笔记当中的实例演示用按键控制音量调节
> - **标签**：软件、音频、DIY、音频DSP、Sigma DSP、功放、耳放、实例、数字功放、一学就会的技能点、新手老师进化论
> - **互动数据**：1580 播放 · 31 点赞 · 20 投币 · 25 收藏 · 11 评论 · 4 分享

---

### 一、核心摘要

1. **控制思路升级**：不同于此前用电位器配合辅助 ADC 采样的音量调节方式，本集演示如何利用 SigmaDSP 内置 GPIO 引脚接**两个实体按键**，实现音量增大、音量减小与双键同时按下静音（并预留掉电状态接口寄存器通道）。
2. **工具箱两大类模块**：系统梳理了 SigmaStudio 中 `IO`（音频 `Input`/`Output` 与 `GPIO` 下的通用输入输出、接口读写、`Auxiliary ADC Input`）以及与 GPIO 配套的 `GPIO Conditioning`（按键、音量控制、旋转编码器、软件去抖等）模块目录。
3. **官方实例来源**：完整拆解 ADI 官方应用笔记 **AN-951**（《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》，作者 Brett Gildersleeve，文档基于 SigmaStudio 3.1 演示）第 8 页的**图 20 信号流**与**图 19 的 33 级音量查找表**。
4. **核心控件 `Push and Hold` 与查找表联动**：重点讲解 `Push and Hold` 的 `Hold (ms)`（长按触发延迟，示例 500 ms）与 `Repeat (ms)`（连发间隔，示例 250 ms）参数，以及与 `Up/Down Control w/ Lookup Table`（`Up/Down/Simultaneous + INTF`）、`Interface Read/Write`、`Single slew ext vol` 的连接方式。
5. **勘误与边界提示**：本集为 SigmaStudio **Design Mode 纯软件搭图**（目标芯片 `(IC 1) ADAU1701`，48 kHz），未连接硬件实测与配置 EEPROM Writeback；文中对 UP 主的 3 处口述小笔误（Down/Up 方向、250 秒/毫秒、双击/同时按下静音）逐一对照官方 AN-951 原文做了修正说明。

---

### 二、视频时间线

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

### 三、SigmaStudio `IO` / `GPIO` 与 `GPIO Conditioning` 模块分类总览

在 SigmaStudio（本集工程：`Design 1`，目标芯片 `(IC 1) ADAU1701`，采样率 `48 kHz`）左侧 `TreeToolBox` 中，与输入输出及硬件控制相关的两大类模块如下（整理自 01:20 幻灯片与 08:20–10:45 软件界面）：

#### 3.1 `IO` 大类

| 模块路径 | 模块名称 | 核心用途与说明 |
| :--- | :--- | :--- |
| `IO → Input` | `Input` | 音频信号输入（如立体声模拟/数字输入通道 `0`、`1`） |
| `IO → Output` | `Output` | 音频信号输出（如 `DAC0`、`DAC1`） |
| `IO → GPIO → Input` | `General Purpose Input` | 通用数字输入，读取外部引脚高低电平（如按键输入） |
| `IO → GPIO → Input` | `Interface Read` | 接口寄存器读取（如 `INTFACE_0`），从接口寄存器读回保存的参数值 |
| `IO → GPIO → Input` | `Auxiliary ADC Input` | 将对应多功能管脚配置为辅助 ADC，读取外部模拟量（如电位器分压）并转为数字量 |
| `IO → GPIO → Output` | `General Purpose Output` | 通用数字输出，控制外部 LED、继电器/功放使能等 |
| `IO → GPIO → Output` | `Interface Write` | 接口寄存器写入（如 `INTFACE_0`），配合外部 EEPROM Writeback 实现掉电记忆 |

#### 3.2 `GPIO Conditioning` 大类（与 GPIO 配合使用）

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

#### 3.3 连线引脚颜色规范

视频 04:10–04:55 及 AN-951 文档中明确了 SigmaStudio 引脚的颜色含义，连线时务必核对：

| 引脚颜色（菱形） | 类型含义 | 本集出现位置 |
| :--- | :--- | :--- |
| **绿色** | 音频信号输入 | `Single slew ext vol` 左侧 2 个音频输入脚、`Output` 模块输入脚 |
| **蓝色** | 音频信号输出 | `Input1` 右侧通道输出脚、`Single slew ext vol` 右侧 2 个音频输出脚 |
| **红色 / 橙色** | 控制信号输入/输出 | `GPI1`/`GPI2` 输出、`pushhold_U1` 输入输出、`UpDownLUT 1` 控制输入输出、`SW vol 1` 左上方控制输入 |
| **黄色** | 接口寄存器（Interface）信号 | `Interface Read1` 输出、`Interface Write1` 输入、`UpDownLUT 1` 左下输入与右下输出 |

---

### 四、AN-951 官方应用笔记实例解析（图 20）

本集案例源自 **Analog Devices 应用笔记 AN-951**（中文版文件名：`AN-951_cn 使用SigmaDSP内置 GPIO引脚进行硬件控制.pdf`，第 8/20 页），对应 **SigmaStudio 3.1** 版本。

#### 4.1 信号流结构图（对应图 20）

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

#### 4.2 模块清单与参数配置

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

#### 4.3 图 19 完整 33 级音量查找表（`RMS Table Editor`，编号 `07177-020`）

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

### 五、`Push and Hold` 模块原理与参数详解

视频 06:20–08:20 展示了 ADI 官方关于 `Push and Hold` 的说明（页面标有 `ADAU1701 Mini Evaluation Board` 字样）：

> 「该块可用于按钮等功能，以调节 GPIO 输入以响应用户按下或按住按钮而产生脉冲。一个典型的应用程序是包括两个按钮的音量控制，一个用于向上，另一个用于向下。」

#### 5.1 参数表

| 参数 | 官方英文说明 | 中文释义 | 本集示例值 |
| :--- | :--- | :--- | :---: |
| **`Hold (ms)`** | *Determines how long the signal is held before the repeat pulses are generated.* | 按住按键保持多长时间后，才开始产生重复（连发）脉冲 | `500` ms |
| **`Repeat (ms)`** | *Sets the interval between repeated pulses. Enter the time in milliseconds in the field.* | 进入连发模式后，相邻两次重复脉冲之间的时间间隔（毫秒） | `250` ms |

#### 5.2 按键响应行为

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

### 六、SigmaStudio 实操搭建步骤（`ADAU1701`，`48 kHz`）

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

### 七、实用技巧、易错点与勘误说明

#### 7.1 实操易错点

- **区分 `Single slew ext vol` 左右引脚**：实操 09:25 时，UP 主扩为双声道后曾短暂误将 `Input1` 的输出接到 `SW vol 1` 右侧蓝点（输出端），随即改回左侧绿点（输入端）。连线时牢记「**绿进蓝出**」。
- **同名 `Up/Down Control w/ Lookup Table` 别选错**：`Up & Down` 子目录下存在两个完全同名的 `Up/Down Control w/ Lookup Table`。本实例必须选择**第 2 个**（悬停提示为 `Up/Down/Simultaneous + INTF`，带第 3 路静音输入和黄色 `INTF` 接口脚）。
- **默认表值全为 `1`**：新建 `UpDownLUT 1` 后内部查找表默认填入 `1`，必须点击 `Table` 手动修改（或通过 `Load table values` 加载）并点击 `Update`，否则按键调节不会改变音量。
- **单键 vs 双键与硬件消抖**：本例 `AN-951` 图 20 直接把 `GPIO_0`/`GPIO_1` 接入 `pushhold_U1`，如实际机械按键抖动明显，可关注 `GPIO Conditioning → Software Debounce` 与外围硬件 RC 消抖。

#### 7.2 口述笔误与原文排版勘误

1. **Up / Down 索引方向口误（约 06:55–07:05）**：UP 主在 PPT 右侧手写示例 `1 → 0`、`2 → 0.1`、`3 → 0.15` 后口述：「我现在在 2（0.1 的音量）上，你按**下**（Down），它就调到 0.15。」**实际应为**：按**下（Down）**返回上一项（索引 `1` → `0`），按**上（Up）**才会跳至下一项（索引 `3` → `0.15`）。（另：AN-951 官方图 19 中 `0.1` 和 `0.15` 实际位于索引 `14` 和 `15`。）
2. **Repeat 间隔单位口误（约 07:45）**：UP 主前面正确说出「间隔 250 毫秒的脉冲……隔 250 发一个」，紧接着口误为「相当于每 **250 秒**就会上升或者是下降一个」。**实际应为每 `250 毫秒`（`0.25 秒`）**。
3. **静音触发方式口误（约 10:22）**：UP 主在拖入 `Muted Output` 版 `Push and Hold` 时口述：「好像是**双击**就可以了……你双击的话可能是就静音了。」**对照 AN-951_cn 第 8 页原文**：实为「**同时按下这两个按钮**可使音频输出静音」，并非双击。
4. **`AN-951_cn` 官方中文译本排版瑕疵（第 8 页左侧第 3 段）**：原画面 PDF 写作「按下该单元的音量增大(按钮，可输出表格中的下一数字。……需要注意的是，音量增大(音量减小(Down)按钮在图19中不可见。」括号不闭合且漏译 `Up`，原意应为「音量增大 (Up) / 音量减小 (Down) 按钮在图 19 中不可见」。
5. **未涵盖范围提醒**：本集仅在 `Design Mode` 下完成原理图搭接，未进行 `Link Compile Download` 下载到硬件板卡，也未演示 `Hardware Configuration` 中把 `MP` 引脚分配为 `GPIO` 及 `EEPROM Writeback` 设置。

---

### 八、评论区补充信息

- **离线仿真疑问**（用户「其次陌伤」）：提问是否有离线仿真教程系列 → UP 主回复：**可以不连接硬件设备**（即本集所示 `Design Mode` 下可完成搭图与检查）。
- **多组输入用按键切换通道**（用户「宇儿他爸比」）：提问多个输入（如 `0/1`、`2/3`、`4/5`）固定输出，能否用按键在 SigmaStudio 里循环切换 → UP 主回复：**可以，应该在 `Mux` 里面实现路径选择，由外部管脚控制**。（跨集提示：后续可配合 `Index Counter` + 外部控制 `Mux` 模块实现。）
- **ADAU145x / 146x 的 MP 引脚紧张经验**（用户「突类」）：分享实际工程痛点——「`145x/146x` 的 `MP` 脚还是不太够用，目前还得凑合把多组 `I2S` 输出共用其中一组的 `LRCK` 和 `BCLK`，挤出两三个 `LRCK` 做 `MP` 用」，获 UP 主点赞支持。
- **入门路径说明**（用户「sudosky」）：咨询是否有从入门到精通系列 → UP 主说明第 117 期前已有分主题合集（偏前期为模拟功放，后期偏数字），但不涉及基础电路/模电知识，需自行补充。


---

<a id="10_118_数字分频器实例"></a>

## Sigma Studio音频软件数字分频器实例—DIY音频功放系列之（118）

> - **原视频链接**：[Sigma Studio音频软件数字分频器实例—DIY音频功放系列之（118）](https://www.bilibili.com/video/BV15g4y1R7xf)
> - **UP 主**：废土科学实验室（主讲：小梦）
> - **发布时间**：2023-11-04
> - **视频时长**：16:47（1007 秒）
> - **系列期数**：合集第 10 集（DIY 音频功放系列第 118 期）
> - **视频分辨率 / 数据**：852×480 ｜ 播放 1727、点赞 35、投币 20、收藏 32、分享 3、评论 10
> - **视频简介**：使用Sigma Studio DSP音频软件设计二分频实例，介绍使用到的模块，包括分频器模块Crossover，还有Para EQ模块的使用。
> - **标签**：`DIY`、`音频`、`音频DSP`、`Sigma DSP`、`功放`、`电子制作`、`耳放`、`数字功放`、`万物研究所`、`万物研究所·第11期`

---

### 一、核心摘要

1. **二分频完整信号链**：基于 `ADAU1701`（48 kHz 采样率）在 SigmaStudio 中搭建立体声二分频框架：`Input1` → 外部电位器控制的软件音量模块 `SW vol` → 分频器 `Crossover`（分出 `Lo`/`Hi`）→ 参量均衡 `Parametric EQ` → 线性增益 `Gain` → 4 路 `DAC0~DAC3` 输出，可在此框架上继续扩展其他音频处理功能。
2. **核心模块一 `Crossover`**：本质是级联双二阶（biquad）滤波器组，支持 2-Way / 3-Way 分频、图形化拖拽分频点，并提供 `Linkwitz-Riley`、`Butterworth`、`Bessel` 三类滤波响应与 `12 / 18 / 24 / 36 / 48 dB/oct`（分别对应 2/3/4/6/8 阶）共 10 种预设选项，同时支持极性反转（`Invert`）与分频点联动（`Link Enable`）。
3. **核心模块二 `Parametric EQ`**：本质是增强型图形化二阶滤波器级联工具，单模块最多可级联 **15** 个二阶滤波器；每个滤波器可独立选择 13 种类型（含 `Peaking Filter`、`Tone Low/High Shelf`、`General/Butterworth/Bessel/Chebyshev` 高低通、`First order Filter` 及自定义 `IIR Coefficient` 系数表），支持拖拽直观调参和数字框精确输入相结合。
4. **实操勘误与关键防坑**：
   - PPT 中标题 `Paramtric EQ` 为拼写笔误，正确名称为 `Parametric EQ`；实操口述中反复念作 "Pink Filter" 的选项实为 `Peaking Filter`（非左侧工具箱里的 `Pinking`）。
   - `Linkwitz-Riley 24` 的转折频率点衰减为 **-6 dB**（非 `Butterworth` 的 -3 dB），视频实操中 UP 主曾按 -3 dB 寻找而产生短暂困惑。
   - **拓扑连线差异**：PPT 参考框图正确地将左右两声道的 `Lo` 汇总进 `Param EQ1`、两声道 `Hi` 汇总进 `Param EQ1_2`；而实操演示时 UP 主将上组（左声道）的 `Lo` 与 `Hi` 同时连入了 `Param EQ1`，实做工程务必按 PPT 方式按频段编组。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| 00:00 - 00:18 | 片头引入 | 介绍本期为 DIY 音频功放系列第 118 期（Sigma DSP 第 10 集），主题为数字分频器实例。 |
| 00:18 - 00:42 | 内容概览 | 列出本期四部分：分频器实例、`Crossover`、`Parametric EQ`、SigmaStudio 实操。 |
| 00:42 - 02:11 | 二分频实例框架 | 从左到右讲解参考框图中的 `Input1`、`ADC In1`、`SW vol 2`、`Crossover1`、`Param EQ`、`Gain`、`DAC0~DAC3`。 |
| 02:11 - 04:36 | `Crossover` 官方文档 | 结合 ADI Wiki `SigmaStudio Toolbox` 原文介绍 2/3 分频、类型、阶数及级联 biquad 原理。 |
| 04:36 - 05:48 | `Crossover` 参数界面 | 以 3-Way 默认界面讲解 `Corner Frequency`、`Gain`、`Filter Type`、`Polarity Invert`、`Link Enable`。 |
| 05:48 - 07:04 | `Parametric EQ` 官方文档 | 结合 `ADAU1701 Mini Evaluation Board` 页面讲解图形化工具与最多级联 15 个二阶滤波器的特性。 |
| 07:04 - 08:30 | `Parametric EQ` 参数界面 | 介绍坐标范围、`Add/Remove Filter`、节点拖拽与精确数值联动，以及 `Type` / `SubType` 等控制列。 |
| 08:30 - 10:01 | 实操（1）：输入输出与音量 | 在 `ADAU1701`（48 kHz）空白工程中拖入 `Input1`、`Output1`、`SW vol 1`、`ADC In1` 并扩展通道。 |
| 10:01 - 11:02 | 实操（2）：添加 `Crossover` | 从 `TreeToolBox` 拖入单精度 2-Way 分频器，展示 `Add Algorithm` 精度切换并扩展为立体声双路。 |
| 11:02 - 11:58 | 实操（3）：添加 `Param EQ` 与连线 | 从左侧 `ToolBox` 拖入 `Parametric EQ`，扩展通道并复制到两路，接入 `DAC0`/`DAC1`。 |
| 11:58 - 13:59 | 实操（4）：`Crossover` 调参对比 | 拖动演示 2-Way 曲线，展开完整 `Filter Type` 列表，对比 `LR 24`、`Butterworth 24`、`Bessel 24`。 |
| 13:59 - 16:27 | 实操（5）：`Param EQ` 调参演示 | `Add Filter` 新增多段，演示 `Peaking Filter` 拖拽、`IIR Coefficient` 系数表及 `Butterworth Low Pass`。 |
| 16:27 - 16:47 | 总结与片尾 | 因一次介绍两个模块时长较长，本期收尾并引导关注废土科学实验室。 |

---

### 三、二分频实例系统架构与模块路径

#### 3.1 PPT 参考实例信号链（00:50 核实）

视频开头展示的 PPT 框图采用 **按频段编组** 的正确立体声二分频拓扑（虽然 `Crossover1` 图标使用的是 3-Way 形式，但仅取用 `Lo` 与 `Hi`，`Mid` 悬空）：

```mermaid
flowchart LR
    IN["Input1 (Ch 0/1 立体声输入)"] --> VOL["SW vol 2 (SW Slew Rate = 12)"]
    ADC["ADC In1 (AUX_ADC_3 电位器)"] --> VOL
    VOL --> XO["Crossover1 (L/R 分出 Lo 与 Hi)"]
    XO -->|"L-Lo 与 R-Lo"| PEQLO["Param EQ1 (低频段 EQ)"]
    XO -->|"L-Hi 与 R-Hi"| PEQHI["Param EQ1_2 (高频段 EQ)"]
    PEQLO --> GLO["Gain1 (Lin = 1)"]
    PEQHI --> GHI["Gain1_2 (Lin = 0.5)"]
    GLO --> DAC0["DAC0 (Output1_2)"]
    GLO --> DAC1["DAC1 (Output1_3)"]
    GHI --> DAC2["DAC2 (Output1_4)"]
    GHI --> DAC3["DAC3 (Output1)"]
```

- **高音支路 `Gain1_2 = 0.5`**：PPT 画面中低音支路线性增益为 `1`，高音支路设为 `0.5`（约 `-6 dB`）。UP 主在视频中未展开原因，仅说明其为增益模块；在实际音箱调试中，该模块常用于衰减灵敏度较高的高音单元，实现高低音电平平衡。
- **外部音量控制**：硬件上通过电位器接入芯片辅助 ADC 引脚（`ADC In1` 下拉列表共 `AUX_ADC_0` ~ `AUX_ADC_3` 四路可选，视频说明 ADI 官方板默认接在 `AUX_ADC_3`），输出控制软件音量模块 `SW vol` 的 `SW Slew Rate` 默认设为 `12`（用于防止调节爆音的平滑斜率参数）。

#### 3.2 实操工程环境与模块路径清单

实操在 `Analog Devices - SigmaStudio` 的 `Design 1` 工程中进行，目标芯片为 **`(IC 1) ADAU1701`**，采样率 **`48 kHz`**，处于 `Design Mode`。

| 模块实例名 | 界面来源与路径 | 关键配置 / 实操操作 | 作用 |
| :--- | :--- | :--- | :--- |
| `Input1` | `TreeToolBox -> IO -> Input -> Input` | 勾选通道 `0`、`1` | 双声道音频输入（默认 0~9 通道可选） |
| `ADC In1` | `TreeToolBox -> IO -> GPIO -> Input -> Auxiliary ADC` | 下拉选择 `AUX_ADC_3`（可选 0~3） | 读取外部电位器电压作为音量控制信号 |
| `SW vol 1` | `TreeToolBox -> Volume Controls -> Adjustable Gain -> Ext Control -> Clickless SW ... -> Single ...` | `SW Slew Rate = 12`；右键 `Grow Algorithm` 增加 1 路输入输出以支持双声道 | 带外部控制的无爆音软件音量调节 |
| `Crossover1` | `TreeToolBox -> Filters -> Crossover -> Single Precision -> 2-Way -> Crossover...` | 右键 `Add Algorithm -> IC 1` 可选 Single / Double Precision；再 `Grow` 出第 2 组声道 | 立体声二分频（每声道分出 `Lo`/`Hi`，共 4 路输出） |
| `Param EQ1` / `Param EQ1_2` | 左侧平铺 `ToolBox -> Filters -> Parametric EQ`（UP 主在 `TreeToolBox` 展开 `Miscellaneous` 未找到，改从左侧 `ToolBox` 拖出） | `Grow` 扩展为双通道，再复制出一个用于另一路 | 最多级联 15 段二阶滤波器的参量均衡器 |
| `Gain1` / `Gain1_2` | PPT 示例中出现（实操未接入） | PPT 中分别设为 `Lin = 1` 与 `Lin = 0.5` | 各频段独立线性增益调节 |
| `Output1` | `TreeToolBox -> IO -> Output -> Output` | 实操仅演示接入 `DAC0`、`DAC1`；完整二分频应接入 `DAC0~DAC3` | 4 路 DAC 模拟音频输出 |

> [!NOTE]
> `TreeToolBox -> Volume Controls` 中 `Clickless SW ...` 与 `Single ...` 在视频窗口宽度下末尾被裁切，具体完整子菜单名称因未完整显示暂不补全。另，`Crossover` 树下可见 `Single Precision`（含 `2-Way`、`3-Way`）与 `Double Precision` 两个分支。

---

### 四、`Crossover`（分频器）模块详解

#### 4.1 官方说明与本质

据视频引用的 ADI Wiki `SigmaStudio Toolbox` 文档（页面截图注记为 `29 Jul 2020 02:28` 审阅版，顶部提示 `This is an old revision of the document!`）：
- 提供 **2-way** 或 **3-way** 分频滤波；
- 支持图形化分频响应曲线设计；
- 可选分频器类型：`Linkwitz-Riley`、`Butterworth`、`Bessel`；
- 官方页面列出可选阶数：`2nd, 3rd, 4th, 6th, and 8th`；
- 底层通过级联双二阶滤波器（cascaded biquad filters）实现，具体设计方法参见 `General 2nd-Order Filters`（`Algorithm Information`）。

正如 UP 主强调：**分频器的本质就是滤波器**（低频走低通、高频走高通、三路则中间加带通），`EQ` 的本质同样是滤波器（对指定频段提升或衰减）。

#### 4.2 阶数与滚降斜率对应关系

UP 主在看官方说明时疑惑：“菜单里没看到 2nd/3rd/4th 阶数，反而看到 12、24 之类数字”。实际上，每增加 1 阶对应衰减斜率增加 `6 dB/oct`（结合评论区 `fm2n` 补充与画面实测）：

| 阶数 | 衰减斜率 | `Crossover` 菜单中的对应选项（13:25 核实共 10 项） |
| :--- | :--- | :--- |
| 2nd（2 阶） | `12 dB/oct` | `Linkwitz-Riley 12`、`Butterworth 12`、`Bessel 12` |
| 3rd（3 阶） | `18 dB/oct` | `Butterworth 18`、`Bessel 18` |
| 4th（4 阶） | `24 dB/oct` | `Linkwitz-Riley 24`、`Butterworth 24`、`Bessel 24` |
| 6th（6 阶） | `36 dB/oct` | `Linkwitz-Riley 36` |
| 8th（8 阶） | `48 dB/oct` | `Linkwitz-Riley 48` |

#### 4.3 图形化界面参数

- **3-Way 默认值（04:45 核实）**：
  - `Low`：`Corner Frequency = 250 Hz`，`Gain = 0`，`Filter Type = Linkwitz-Riley 24`
  - `Mid`：`Low = 250 Hz`、`High = 3000 Hz`，`Gain = 0`，两段均为 `Linkwitz-Riley 24`
  - `High`：`Corner Frequency = 3000 Hz`，`Gain = 0`，`Filter Type = Linkwitz-Riley 24`
  - 曲线颜色：低通蓝色、带通洋红/粉色、高通橙色。
- **2-Way 界面差异（12:15 核实）**：`Mid` 参数区及右侧 `Mid-High` 全部变灰禁用；左侧联动复选框变为 `Low-High`；坐标图左上角提供放大 / 缩小视图按钮，横轴覆盖 `10 Hz ~ 20 kHz`、纵轴 `-30 dB ~ +20 dB`。
- **`Polarity -> Invert`**：极性反转勾选框，用于扬声器装机与分频调试时进行相位对齐。
- **`Link Enable`**：在 3-Way 中为 `Low-Mid` / `Mid-High`，在 2-Way 中为 `Low-High`，勾选后可让相邻频段的分频点联动。
- **拖拽操作**：拖动图上的绿色控制点可直接改变对应频段的分频点，也能在下方数字框内精准输入频率与增益。

#### 4.4 同阶（24 dB/oct）三类响应实操对比

在 2-Way 实操中固定低频转折频率 `Corner Frequency = 245.2 Hz`（13:13 ~ 13:35 核实），切换不同 24 dB/oct 滤波类型后的曲线特征如下：

| 滤波器类型 | 实测衰减至 -30 dB 大约位置 | 过渡带陡峭程度（直观对比） | 核心特点说明 |
| :--- | :--- | :--- | :--- |
| **`Butterworth 24`**（巴特沃斯） | 约 `580 Hz` | **最陡峭** | 通带最平坦，截止点定义在 `-3 dB` |
| **`Linkwitz-Riley 24`**（林克维茨-莱利） | 约 `690 Hz` | **居中** | 默认类型；交叉频率 `245.2 Hz` 处约为 **`-6 dB`** |
| **`Bessel 24`**（贝塞尔） | 约 `820~850 Hz` | **最平缓** | 约 `100 Hz` 即开始明显衰减，过渡最缓 |

> [!WARNING]
> **转折频率衰减点提醒**：UP 主在 12:15~12:35 演示默认的 `Linkwitz-Riley 24` 时曾口述该频率点应对应 `-3 dB`，随后看图产生疑惑（“负三在哪？”）。实际上，`-3 dB` 是 `Butterworth` 滤波器的截止频率定义；**`Linkwitz-Riley` 在交叉频率处的衰减为 `-6 dB`**（由两级同频 Butterworth 级联而成，两路同相相加后恰好为 `0 dB` 平坦响应）。

---

### 五、`Parametric EQ`（参量均衡器）模块详解

> [!NOTE]
> **拼写勘误**：视频 PPT（目录页及 05:50 / 07:10 / 08:00 标题栏）均误写为 `Paramtric EQ`，SigmaStudio 工具箱列表与官方正文正确拼写为 **`Parametric EQ`**。

#### 5.1 官方说明与基本特性

据视频引用的 `ADAU1701 Mini Evaluation Board` 官方说明页（05:50 核实）：
- 在 `General (2nd-Order)` 滤波器基础上扩展了增强型图形化滤波器设计工具；
- 可通过级联多个二阶滤波器实现高阶及复杂频响曲线，**单个模块最多级联 15 个二阶滤波器**（`maximum of 15`）；
- 每个滤波器阶段（stage）均可独立选择类型与参数；
- 底层基于级联双二阶滤波器（cascaded biquad filters）实现。

#### 5.2 图形化界面与参数列说明

弹窗标题为 `Parametric Equalizer Param EQ1`，核心区域如下：
- **顶部视图范围**：
  - `Frequency`：`Min = 20`，`Max`（PPT 旧图 `22000`，48 kHz 实操默认 `24000`）
  - `Magnitude`：`Min = -60`，`Max = 30`
  - 操作按钮：`Add Filter`（新增一段，实操可见默认频率按倍频程递推：`62.5 → 125 → 250 → 500 → 1000 Hz`）、`Remove Filter`（删除）
- **交互方式**：
  - 直接拖动图中的彩色圆点调整中心频率和提升/衰减幅度，拖动两侧横向端点可直观改变带宽（Q 值），直观高效；
  - 也可在底部表格输入精确数字，二者实时同步。
- **底部各参数列功能**（切换不同 `Type` 时，不适用参数会自动变灰禁用）：

| 列名 | 默认值（Filter 1） | 说明 |
| :--- | :--- | :--- |
| `Filter` | `1` | 滤波器段序号（最多可加至 15） |
| `Frequency1` | `62.5` Hz（PPT 图示为 `62`） | 主中心/截止频率 |
| `Q Factor` | `1.41` | 品质因数（影响带宽/峰谷尖锐度） |
| `Ripple` | `0.1` | 通带波纹参数（适用 Chebyshev 等类型） |
| `Boost` | `5` dB | 提升/衰减量（适用于 Peaking / Shelf 等，可正可负） |
| `Gain1` | `0` dB | 通带整体增益（如 `Butterworth Low Pass` 调 `Gain1=5` 时整段曲线上移 5 dB） |
| `Frequency2` / `Gain2` | `1000` Hz / `0` dB | 部分双参数滤波器使用（默认灰显） |
| `Type` | `Peaking Filter` | 滤波器类型下拉菜单（详见 5.3） |
| `SubType` | 灰显 `1st Low, 2nd Low` | 子类型或系数表按钮（选 `IIR Coefficient` 时变为 `IIR Table` 按钮） |
| `Active1` / `Active2` | 勾选 / 勾选 | 启用开关 |
| `View` / `Bypass` | 未勾选 | 单独查看 / 旁通当前段 |
| `Color` | 彩色方块 | 该段控制点及连线的颜色标识 |

#### 5.3 完整 `Type` 滤波器类型列表（15:36 核实，共 13 项）

保留界面原始大小写拼写如下：

1. `Peaking Filter`（峰值滤波器，最常用的参量均衡段）
2. `Tone Low Shelf`（低频搁架）
3. `Tone High Shelf`（高频搁架）
4. `General Low pass`（通用低通）
5. `General High Pass`（通用高通）
6. `Butterworth Low Pass`（巴特沃斯低通）
7. `Butterworth High Pass`（巴特沃斯高通）
8. `Bessel Low pass`（贝塞尔低通）
9. `Bessel High pass`（贝塞尔高通）
10. `Chebyshev Low Pass`（切比雪夫低通）
11. `Chebyshev High Pass`（切比雪夫高通）
12. `First order Filter`（一阶滤波器）
13. `IIR Coefficient`（自定义 IIR 系数：选此项后点击 `SubType` 栏的 **`IIR Table`** 按钮，会弹出包含 **`b0`、`b1`、`b2`、`a1`、`a2`** 输入框——默认 `1.000000000000, 0, 0, 0, 0`——及 **`load`** 导入按钮的窗口）

---

### 六、实用技巧、易错点与勘误汇总

#### 6.1 实操连线与 PPT 框图的重大差异（易错必看）

在 11:42 的鼠标悬停提示中可以看到，2-Way 立体声 `Crossover1` 的输出引脚从上到下依次为：
- 上组（左声道）：`pin0: Lo` / `pin1: Hi`
- 下组（右声道）：`pin2: Lo` / `pin3: Hi`（悬停框显示 `pin1: Low Pass Out | Data - Audio | Signal - Analog`）

- **PPT 正确做法（00:50）**：将上组 `Lo` + 下组 `Lo` 共同接入 `Param EQ1`（低音通道组）；将上组 `Hi` + 下组 `Hi` 共同接入 `Param EQ1_2`（高音通道组），随后各接独立 `Gain` 再输出至 `DAC0/DAC1` 与 `DAC2/DAC3`。
- **实操视频差异（11:35 ~ 11:55）**：UP 主在演示时将上组 `Lo` 与 `Hi` 同时接入了 `Param EQ1`，下组 `Lo` 与 `Hi` 同时接入了 `Param EQ1_2`（并口述“这一个声道我们给它一种效果，别同一个声道还不一样”），且仅将 `Param EQ1` 输出连至 `DAC0/DAC1`，未接 `Gain` 和 `DAC2/DAC3`。**读者搭建真实分频工程时请务必遵循 PPT 的按频段编组连线，避免高低音混入同一组 EQ 与 DAC！**

#### 6.2 口述与画面勘误表

| 位置 | 原画面 / UP 主口述 | 实际情况与说明 |
| :--- | :--- | :--- |
| PPT 目录页、05:50 / 07:10 / 08:00 标题 | 写作 `Paramtric EQ` | 正确拼写为 **`Parametric EQ`**（少了一个字母 `e`）。 |
| 实操 14:25 ~ 15:00 口述 | 多次读作 "Pink Filter"（粉色滤波器） | 画面下拉框实际为 **`Peaking Filter`**（峰值滤波器）。左侧 `Filters` 列表中确有一个叫 `Pinking` 的独立模块（用于粉红噪声/斜率处理），二者完全不同，勿混淆。 |
| 实操 12:15 ~ 12:35 口述 | 说 `Corner Frequency` 对应 `-3 dB` 点 | 当时所选类型为 **`Linkwitz-Riley 24`**，其在转折频率处衰减为 **`-6 dB`**；`-3 dB` 是 `Butterworth` 的截止点定义。 |
| 03:40 处 UP 主疑惑 | 官方页写 `2nd, 3rd, 4th, 6th, 8th`，菜单却显示 `12, 18, 24, 36, 48` | 二者一一对应：`N` 阶 = `6N dB/oct`（如 2 阶 = 12 dB/oct、4 阶 = 24 dB/oct）。 |
| 实操 15:30 ~ 16:20 UI 现象 | Filter 1 由 `IIR Coefficient` 切回 `Butterworth Low Pass` 后 `SubType` 栏仍灰显 `IIR Table` | 属 SigmaStudio 弹窗 UI 未清空旧标签文字的显示现象，实际功能按 `Butterworth Low Pass` 运行。 |

#### 6.3 实用调试技巧

- **模块查找**：如果像 UP 主一样在 `TreeToolBox` 的 `Filters` 树下没一眼找到 `Parametric EQ`，可直接切换/展开左侧平铺式的 **`ToolBox -> Filters`** 查找。
- **拖拽 + 精确输入配合**：先在 `Crossover` / `Parametric EQ` 图形界面拖拽圆点快速逼近目标频响，再在下方数字框微调精确值（如频率、Q 值、Boost/Gain），效率最高。
- **复制保持参数一致**：同一频段组或声道需要相同滤波曲线时，先调好一个 `Param EQ` 模块再直接复制，避免两侧参数不一致。
- **结合扬声器参数调试**：本集仅演示数字分频模块的基本操作，并未接入真实喇叭频响数据；实际装机需结合扬声器单元参数与测量结果再定分频点、极性反转与 EQ 补偿（UP 主表示后续再展开）。

---

### 七、评论区补充信息

- **阶数与斜率换算补充（`fm2n`）**：直接列出 `2nd=12db/oct`、`3rd=18db/oct`、`4th=24db/oct` …… 解答了视频 03:40 处 UP 主对阶数命名的疑问。
- **硬件开发板与跨集关联（`lycktil` 提问，UP 主回复）**：
  - 问是否有板子推荐；UP 主回复团队正在计划制作一套方便用 SigmaDSP 调校数字音频系统的硬件平台，**相关方案可回看第 115 期**。
  - UP 主评价市售 ADAU1701 开发板多按 ADI 官方方案制作，适合把玩学习 SigmaStudio，但不太适合直接用于 DIY 完整音频系统。
- **多声道（5.1）扩展提问（`寻欢太郎` 提问，UP 主回复）**：询问能否做 5.1 立体环绕功放，UP 主回复“没有太合适的”；对方追问 ADI 有无支持型号（暂无回复）。
- **趣味交流（`LianChuang连创`）**：留言“对我来中高一个电容，低音直通”，UP 主回应“也挺好用”（代表最简无源一阶高通分频思路，与本集主动数字电子分频形成对比）。


---

<a id="11_119_DSP与ST数字功放硬件平台开发"></a>

## ADI DSP+ST 数字功放硬件平台开发—DIY音频功放系列（119）

> - **原视频**：[ADI DSP+ST 数字功放硬件平台开发—DIY音频功放系列（119）](https://www.bilibili.com/video/BV1DG411U7rW)（BV1DG411U7rW）
> - **UP 主**：废土科学实验室（片中自称小梦老师，署名「小梦」，英文 *Wasteland Science Lab* / WSL）
> - **发布时间**：2023-11-25
> - **时长**：11:43（元数据 703 秒；视频流实测 702.07 秒）
> - **系列期数**：DIY 音频功放系列第 119 期 / `sigma DSP(11)`
> - **数据概况**：1793 播放 / 37 点赞 / 21 投币 / 38 收藏 / 4 分享 / 23 评论 / 0 弹幕
> - **视频简介**：目前硬件系统已经实验成功，电路参数还需要一些调整，完后会将电路图公布给大家，敬请期待！！请大家一键三连给予支持！！
> - **标签**：音频、开发、DIY、硬件、电子制作、ST、音响、功放、数字、万物研究所、万物研究所·第11期
> - **素材说明**：视频分辨率 852×480；本文已结合全部 4 段音频、3 张时间戳拼图及提取的全分辨率关键帧核对内容。

---

### 一、核心摘要

1. **全数字音频实验平台已打通**：UP 主基于自制 `ADAU1701`（SigmaDSP）板与 `STA339`（ST 全数字功放）板，配合外购 USB 数字界面与自制二分频音箱，完成了从电脑音源到扬声器发声的原型验证（当前为单声道版本）。
2. **核心理念是「端到端全数字」**：音频链路在 `STA339` 功率输出端 LC 滤波之前保持数字信号（`I2S` 直通，芯片内部无传统 DAC 模拟级），规划在正式版中将两块 `STA339` 功放板分别塞入左右音箱箱体内，使箱外走线全部数字化、仅箱内留极短模拟喇叭线。
3. **软件端聚焦 SigmaStudio 图形化调音**：视频展示的工程极简，直接通过 `Input1` 的数字输入通道 `2`（绕过片内 ADC）接入 `Auto EQ1` 二分频模块，再由 `DIG0`、`DIG1`（绕过片内 DAC）输出数字双路信号。
4. **后续迭代规划清晰**：待电路阻容参数定型后将公布原理图与硬件清单；硬件外形拟统一板宽/板长并改为直接插接接口，同时扩展为双声道两块功放板架构；有线 USB 数字界面优先，无线方案留待后期。
5. **试音表现与成本优势**：尽管受限于手机近距录制条件，实录仅作参考，UP 主主观评价平台「分辨率高、低音有力」；平台搭好后玩各种音效基本只在软件侧投入，换喇叭仅需重测 T/S 参数并在 SigmaStudio 中重算分频器。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| 00:00 ~ 00:58 | 开场与主题引入 | 播放开场古曲试音片段（00:00~00:10 清晰独奏，随后渐弱作背景）；介绍本期目标——用 ADI SigmaDSP + ST 全数字功放搭建可供自己用 SigmaStudio 调音的硬件平台。 |
| 00:58 ~ 01:36 | 主要内容概览 | 列出四部分提纲：当前进度、硬件结构、数字分频器、试音；说明开头古曲即由本系统搭配自制音箱播放并由手机贴近喇叭录制。 |
| 01:36 ~ 03:41 | 当前进度与实物展示 | 展示桌面上已实验成功的三块板卡及连线（外购 USB 数字界面、自制 ADAU1701 板、自制 STA339 板及外接电源/开关）；讲解板卡尺寸与下一步改版插接及双声道接口规划。 |
| 03:41 ~ 07:26 | 硬件结构与全数字理念 | 解读系统框图（电脑 → USB 数字界面 → `I2S` → `ADAU1701` → `I2S` → `STA339` → 自制音箱，单片机经 `I2C` 控制 `STA339`）；阐述为何先做有线方案、未来双 `STA339` 入箱方案及选用 `STA339` 实现全数字链路的考量。 |
| 07:26 ~ 08:30 | 数字分频器（SigmaStudio） | 展示 SigmaStudio 工程拓扑（`Input1` 勾选通道 `2` → `Auto EQ1` → `Output1[DIG0]` / `Output1_2[DIG1]`）及自动生成的二分频频响图；说明需先测喇叭 T/S 参数并导入，当前工程未做额外人工微调。 |
| 08:30 ~ 11:04 | 试音环节与主观评价 | 总结主观听感（分辨率高、低音有力）及倒相式自制箱体表现；强调后期调音几乎无需硬件投入，讨论喇叭与箱体的高性价比DIY思路。 |
| 11:04 ~ 11:43 | 片尾与试音曲演示 | 切换「感谢观看」页，预告下次课程仍为 `ADI sigma DSP`；完整播放一段粤语吉他弹唱人声实录片段（约 11:05 起至结尾）。 |

---

### 三、硬件架构、当前进度与器件清单

#### 3.1 当前实验平台实物与连接方式

截至本期录制，硬件平台已完成单声道联调验证，桌面原型由 **3 块 PCB** 加外接线缆构成：

1. **USB 数字界面（外购）**：左侧绿色长条板，USB 口接电脑，通过多色排线输出数字音频信号（`I2S`）至 DSP 板。UP 主明确说明该板为自行购买，**不包含在自制系统板卡内**。
2. **SigmaDSP 处理板（自制）**：中间较小绿色板，核心芯片为 **`ADAU1701`**，接收 USB 界面输入的数字音频信号，经排线输出至后级功放板。宽度目测约 3~4 cm（与 USB 界面板宽度相近）。
3. **ST 数字功放板（自制）**：右侧绿色板，核心芯片为 **`STA339`**，宽度比 DSP 板略宽；板上可见蓝色接线端子（接外置电源与开关）、大滤波电解电容、输出端多颗功率电感（LC 滤波器）及绿色 4 位接线端子（通过透明粉红音箱线接自制二分频音箱）。
4. **外接供电与开关**：功放板目前临时飞出两根线——红黑双绞线接直流电源，双红线外接一个船型/按键电源开关。

#### 3.2 系统架构图

##### （1）当前单声道实验验证架构

```mermaid
flowchart LR
    PC["电脑 (音源与 SigmaStudio)"] --> USB["USB 数字界面 (外购)"]
    USB -->|"I2S"| DSP["SigmaDSP ADAU1701 (自制板)"]
    DSP -->|"I2S"| AMP["STA339 40W 数字功放 (自制板)"]
    MCU["单片机"] -->|"I2C 控制"| AMP
    AMP -->|"LC 滤波后模拟信号"| SPK["自制二分频音箱 (倒相式)"]
```

> 注：视频 PPT 原框图右上角特别提示——**「方便调试为目的，如改成正式版，接口上会需要一些取舍！」**。

##### （2）未来正式版双声道「全数字入箱」规划

UP 主在口述和红笔草图中明确了下一步的形态演进——**将两块 `STA339` 功放板分别内置于左右两只音箱箱体中**：

```mermaid
flowchart LR
    PC["电脑"] --> USB["USB 数字界面 (与 DSP 等长直插)"]
    USB -->|"I2S"| DSP["ADAU1701 板 (双数字输出口)"]
    DSP -->|"I2S (箱外全数字线)"| SPK_L
    DSP -->|"I2S (箱外全数字线)"| SPK_R
    subgraph SPK_L["左音箱箱体"]
        AMP_L["STA339 板 #1"] -->|"极短模拟线"| DRV_L["左高低音单元"]
    end
    subgraph SPK_R["右音箱箱体"]
        AMP_R["STA339 板 #2"] -->|"极短模拟线"| DRV_R["右高低音单元"]
    end
```

这种有源数字分频布局的优势在于：
- **`STA339` 之前全部为数字信号**，只有从片外 LC 滤波器出口到箱内喇叭单元这一极短距离为模拟信号；
- 消除了传统外置功放到音箱之间长距离大电流模拟音箱线的损耗与干扰敏感度（任何音箱箱体内部本身也都会有这一小段连接喇叭的导线）。

#### 3.3 核心器件与接口清单

视频中尚未公布完整 BOM（评论区说明阻容参数仍在调整，稍后公布）。根据视频口述与画面，当前核心构成如下：

| 模块 | 型号 / 规格（视频表述） | 来源 | 关键接口 | 备注与核实 |
| :--- | :--- | :--- | :--- | :--- |
| 数字音频界面 | USB 数字界面（具体方案型号未提及） | 外购 | USB 输入、`I2S` 输出 | 后期计划在网上选定合适款式后统一自制板接口尺寸 |
| DSP 处理器 | `ADAU1701`（PPT 简写作 `AD 1701`） | 自制板 | `I2S` 输入、`I2S` 输出 | 宽度约 3~4 cm；目前接单路功放，后续计划引出双路接口 |
| 数字功放芯片 | `STA339`（PPT 标 `40W`） | 自制板 | `I2S` 音频输入、`I2C` 控制 | 详见下方核实：ST Sound Terminal 系列全数字功放 |
| 控制单元 | 单片机（具体型号未展示） | 框图规划 | `I2C` 连至 `STA339` | 视频未展开其固件细节，实物图中亦未单独标出 |
| 扬声器系统 | 自制二分频倒相式音箱（后部带大倒相管） | 自制 | 接线端子接入功放 LC 输出 | 口述估算单元成本约 80~100 元/只，箱体材料成本约 100 元以内 |

#### 3.4 关键设计考量

1. **为何暂用有线 USB 数字界面（而非蓝牙等无线方案）**：
   - 使用 SigmaStudio 调音时本身就需要连接电脑，且电脑端高品质音源丰富；
   - 当前首要目标是先跑通平台、把音效玩起来，无线连接留待后期再评估。
2. **为何选择「比较无奈」的 `STA339` 追求全数字**：
   - UP 主期望从音源到功放输出端全链路数字化，**连芯片内部也不要有 ADC/DAC 模拟转换环节**；
   - 其指出某些标称“数字功放”的芯片虽然板子上没有外置 AD/DA，但内部仍暗含模数/数模模块；而 `STA339` 作为全数字功放，从 `I2S` 输入到 PWM 功率输出都在数字域完成。
3. **ST `STA339` 官方规格补充核实**（辅助理解，非视频原话）：
   - ST（意法半导体）的 `STA339BW` / `STA339BWS` 属 Sound Terminal® 系列 2.1 声道数字音频系统，集成数字处理引擎（8 段 biquad EQ、DRC、分频、音量等）与 `FFX™` 数字 PWM 功率输出级；
   - 立体声模式下典型输出 $2 \times 20\text{ W}$（$8\,\Omega$、$18\text{ V}$），并联 BTL（PBTL）单声道模式下可达 $1 \times 40\text{ W}$，与视频 PPT 标注的 `40W` 相吻合；
   - 内部确实无传统独立 DAC 模拟级，直接输出 PWM 经片外 LC 低通滤波器还原为驱动扬声器的模拟波形，印证了 UP 主对架构的判断。
4. **硬件改版迭代计划**：
   - 选定最终外购 USB 数字界面后，修改 `ADAU1701` DSP 板的 PCB 长度与排针接口位置，使两块板长度对齐、可直接插接叠放，大幅缩小体积；
   - DSP 板上增加第二组输出接口，分别驱动左、右两只音箱内的 `STA339` 板。

---

### 四、SigmaStudio 数字分频器工程

#### 4.1 原理图拓扑

视频展示了本平台在 SigmaStudio 中搭建的极简二分频工程：

```mermaid
flowchart LR
    IN["Input1 (仅勾选通道 2)"] --> EQ["Auto EQ1 (自动均衡与二分频)"]
    EQ --> OUT0["Output1 (下拉选 DIG0)"]
    EQ --> OUT1["Output1_2 (下拉选 DIG1)"]
```

#### 4.2 I/O 通道映射解析（验证全数字直通）

从全分辨率截图中可以清晰读出以下关键设置，正好印证了「绕过片内 ADC/DAC」的全数字设计：

| SigmaStudio 模块 | 画面配置 | 硬件物理含义（ADAU1701 规范补充说明） |
| :--- | :--- | :--- |
| `Input1` | 通道列表 `0`~`9`，**仅勾选 `2`**（引脚变蓝），其余未勾选 | 通道 `0`、`1` 对应片内模拟 ADC0/ADC1；通道 `2` 及以上对应外部串行数字音频输入（`SDATA_IN0` 等 `I2S`/TDM 输入）。仅勾选 `2` 表示取用外部单声道数字信号。 |
| `Auto EQ1` | 蓝色方块图标，1 个绿点输入、2 个蓝点输出 | SigmaStudio 的自动均衡/扬声器分频模块（视频未展示其内部参数弹窗及菜单路径）。 |
| `Output1` | 下拉框选为 **`DIG0`** | 数字串行输出第 0 通道（`SDATA_OUT0` 左声道），绕过片内 DAC。 |
| `Output1_2` | 下拉框选为 **`DIG1`** | 数字串行输出第 1 通道（`SDATA_OUT0` 右声道），绕过片内 DAC。 |

#### 4.3 自动生成的二分频频响曲线读图

PPT 右下角附有一张 `Auto EQ1` 生成的幅频响应图（横轴对数频率 20 Hz ~ 20 kHz，纵轴增益 -20 dB ~ +20 dB，图中未附曲线图例）。对该全分辨率截图的关键频点目测与像素测算如下：

| 频率 | 合成总响应近似幅度 | 曲线形态观察 |
| :--- | :--- | :--- |
| 20 Hz | 约 -20 dB 或更低 | 极低频端衰减 |
| 100 Hz | 约 -11 dB | 低频段呈现上升滚降趋势 |
| 200 Hz | 约 -6 dB | 继续向 0 dB 基准爬升 |
| 500 Hz | 约 0 dB | 进入通带平坦区 |
| 1 kHz | 约 0 dB | 通带平稳，略有微小起伏 |
| ~2.95 kHz ~ 3 kHz | 约 0 ~ +0.5 dB（绿点标记处） | 低频侧蓝/绿两条衰减曲线与高频侧红/棕两条上升曲线交汇区域（绿/红两线交叉约在 -5 ~ -6 dB 附近） |
| 10 kHz | 约 +2 dB | 10 kHz 以上显示为约 +2 dB 的平直水平段 |
| 15 kHz | 约 +2 dB | 保持平直延伸 |

> 注：视频画面未显示各颜色曲线图例、分频器阶数/类型（如 LR/Butterworth）以及扬声器 T/S 具体数值，以上仅依据截图如实记录曲线特征。

#### 4.4 软件使用要点

- **前置步骤——测 T/S 参数**：虽然 `Auto EQ1` 能自动生成二分频方案、不需要繁琐手调，但 UP 主在画面和口述中都重点圈出 **`T/S`**，强调前期仍需先测量所用喇叭单元的 T/S 参数并导入该模块；
- **当前状态**：本集试音直接使用了 `Auto EQ1` 自动生成的默认结果，**未做任何人工微调**；
- **扩展空间**：SigmaStudio 内置模块非常丰富，还支持下载第三方模块；平台一旦就绪，后续玩家可自由添加 EQ、DRC、响度、延时等各种算法。

---

### 五、试音演示与主观听感

#### 5.1 试音片段说明

- **片段一（00:00~00:10 独奏，后渐弱）**：古曲乐器演奏片段，据 UP 主介绍即为本系统搭配自制音箱实际播放。
- **片段二（11:05~11:43）**：片尾粤语吉他弹唱人声实录片段。
- **录制条件限制**：UP 主坦承这两段声音均是「**用手机怼着喇叭直接录的**」，录制效果不好，视频中几乎听不出真实系统素质，仅作演示参考。

#### 5.2 主观评价与成本分析

PPT 试音页给出的三点总结：
1. **分辨率高**：数字链路带来的解析力表现令 UP 主满意；
2. **低音有力**：配合自制倒相式箱体（后置大口径倒相管），在小卧室里无需开很大音量即可获得充沛低音；
3. **后期效果，几乎不需要投入**：硬件平台搭建完成后，后续尝试各类音效基本都在软件端完成，除非想更换喇叭或重做箱体。

**UP 主口述的 DIY 成本参考**：
- 喇叭单元：其当前所用单元估算仅约 **80 ~ 100 元/只**；认为买 **200 元左右**的单元对一般玩家耳朵已足够受用；
- 箱体制作：自制类似箱体成本估算一般**不超过 100 元**；若新换喇叭的推荐箱体容积与旧箱体相近，甚至可直接替换复用旧箱体，进一步省钱。

---

### 六、画面笔误、口误勘误与核实

| 位置 / 时间点 | 原画面或口述 | 勘误 / 核实说明 |
| :--- | :--- | :--- |
| 03:41~07:26 硬件结构图 | 方框中写作 `Sigma DSP AD 1701` | 笔误/简写，ADI 芯片完整官方型号应为 **`ADAU1701`**（UP 主在 01:51 口述实物时也正确读出 `ADAU1701`）。 |
| 04:17 附近（part_01 01:17） | 口述「只要你能输出 I 方 C、然后 I 方 S 啊给这个 Sigma DSP」 | 轻微口误，UP 主已当场纠正为 **`I2S`**。音频数据通路为 `I2S`，控制 `STA339` 寄存器的通道才是 `I2C`。 |
| 08:30~11:04 试音页 PPT | 左上角贴有 Analog Devices Logo 与文字 **`ADAU1701 Mini Evaluation Board`** | 画面借用了官方评估板标题/标识作为配图，**并非下方实物**；下方照片实际展示的是 UP 主外购的 USB 数字界面与自制的 `ADAU1701`、`STA339` 板卡。 |
| 06:20~07:05（STA339 架构） | 口述「这个 339 应该是没有（AD/DA）的，只要厂家没有骗咱们的话」 | **核实正确**：ST `STA339BW/BWS` 采用全数字 FFX™ PWM 调制直驱 H 桥功率级，片内无传统 DAC 模拟转换级，仅在片外经 LC 滤波还原为模拟音频信号。 |
| 00:00~00:58 封面右上角 | 写有 `自己动手DIY音频功放系列之（119）` 与 `sigma DSP(11)` | 视频封面与标题一致，本期确为该 DIY 功放系列第 119 期、SigmaDSP 合集第 11 集。 |

---

### 七、实用技巧、易错点与注意事项

1. **换喇叭前务必重视 T/S 参数**：即使借助 SigmaStudio `Auto EQ` 一键生成分频，前提依然是测准扬声器单元的 T/S 参数；若更换单元，需同步确认箱体容积是否匹配。
2. **双声道「两块 STA339 入箱」的扩展考量**（延伸工程提示，非视频原话）：
   - 若仅用**1 块 `ADAU1701`** 同时为左、右两只音箱输出**二分频共 4 路**数字音频信号（左低/左高 + 右低/右高），需注意在 SigmaStudio 寄存器配置中开启对应的多功能 MP 引脚（如 `SDATA_OUT0` + `SDATA_OUT1` 输出 `DIG0`~`DIG3`，或使用 TDM），不能只接 `DIG0`/`DIG1` 一组立体声。
   - 箱外走 `I2S` 数字线虽然避免了模拟音箱线损耗，但 `I2S` 属高速 CMOS 数字信号（含 `MCLK`/`BCLK`/`LRCLK`/`SDATA`），长距离飞线时需留意**信号完整性、串扰及 EMC 辐射**（例如缩短线长、加串联阻尼电阻或采用差分传输/光纤/同轴等方式）。
   - `ADAU1701` 片内**不含异步采样率转换器（ASRC）**，外部 USB 数字界面的 `I2S` 时钟（`BCLK`/`LRCLK`/`MCLK`）必须与 `ADAU1701` 严格同步，否则容易出现爆音或无声。
3. **SigmaStudio 数字 I/O 配置易错点**（延伸工程提示）：
   - 同一芯片原理图中通常只能放置一个 `Input` 模块，且**勾选启用的输入通道必须连线到后续模块**，否则编译报错。
   - 数字输出 `DIG0` 与 `DIG1` 分别对应立体声帧的左、右槽位，接线时需确认后级 `STA339` 对左右声道槽位的映射与高低音分配一致，避免接反烧毁高音单元（**调试二分频时建议初期给高音单元临时串接保护电容**）。
4. **调试版与正式版取舍**：实验原型优先保留排针/杜邦线等测试接口方便抓取信号；转为正式成品时，应根据目标机箱与 USB 数字界面尺寸统一连接器并精简多余测试点。

---

### 八、评论区补充信息

以下仅摘录本集评论区有技术参考价值或涉及后续资源的互动（已过滤引流广告）：

- **BOM 清单与电路图发布节奏**（读者 `Jackylmg` 提问是否有全套硬件清单）：
  - UP 主回复：「**会有的，现在一些阻容参数可能还会变化，再稍等几天哈**」。
- **能否用于 DSP 电吉他效果器开发**（读者 `音乐狂人影子` 提问）：
  - UP 主坦诚表示自己不会吉他效果器开发，建议自行查阅 `SigmaStudio` 软件是否支持相关功能。
- **关于数字分频与相位衔接的讨论**（读者 `风中的猫1979`）：
  - 传统电声爱好者表达了对转向数字领域的期待，指出传统音箱的一大痛点是**分频后的相位衔接**极难完美解决，并认为「数字化之后，除了最末端喇叭环节，应该不存在相位问题了」。
  - *（整理者温和补充：数字域确实消除了模拟无源分频电容/电感的容差与喇叭阻抗耦合难题，但常用 IIR 数字分频滤波器本身仍会产生相位旋转；若需实现严格线性相位，通常需结合 FIR 滤波器或延时对齐，并结合实测声学频响/相位曲线共同校准。）*
- **其他互动**：多位观众（如 `lycktil`、`风中的猫1979`）表达希望 UP 主直接提供成品板或成套硬件套件以便跟着课程实操，UP 主致谢并欢迎大家提供方向建议；另对读者「终于看到全数字的了」回复称其实类似全数字方案还有很多。


---

<a id="12_121_开源DSP与数字功放硬件平台"></a>

## 开源 DSP+数字功放硬件平台——DIY音频功放系列之（121） / sigma DSP（12）

> - **原视频链接**：[开源 DSP+数字功放硬件平台—DIY音频功放系列之（121）](https://www.bilibili.com/video/BV1ow411t7KF)（`BV1ow411t7KF`）
> - **UP 主**：废土科学实验室（主讲：小梦 / Wasteland Science Lab）
> - **发布时间**：2023-12-16
> - **视频时长**：06:44（404 秒）
> - **系列期数**：合集第 12 集 ｜ PPT 标号 `sigma DSP(12)` ｜ DIY 音频功放系列之（121）
> - **视频数据**：播放 2,341 · 点赞 60 · 投币 28 · 收藏 64 · 评论 25
> - **视频简介**：平台硬件资料正在整理，发到哪里会通知大家。这期就是做个演示。后面利用这个平台，我们会带领大家一起DIY自己的数字音频功放系统。
> - **标签**：`DIY`、`音频`、`硬件`、`功放`、`制作过程`、`电子制作`、`开源`、`数字`、`DSP`、`一学就会的技能点`、`新手老师进化论`

---

### 一、核心摘要

1. **三板分立式开源验证平台完工**：展示了一套已完成实测发声的「USB 数字界面 + ADI `ADAU1701` 数字 DSP 板（丝印 `AD01_v2.0`）+ ST `STA339` 数字功放板」全数字音频链路，全程走数字进、数字出（I2S），避开多余的模拟转换环节。
2. **叠装结构兼顾体积与调试便利性**：自制 `AD01_v2.0` DSP 核心板通过隔离柱与排针直接叠装在成品「意大利 USB 数字界面」之上，整机尺寸紧凑；板载 USBi 编程口、自启动拨动开关（`SW2`）、按键/电位器/LED 及两路模拟 I/O 扩展焊盘，方便后续功能实验。
3. **电子两分频拓扑的声道扩展逻辑**：虽然单颗 `STA339` 本身可构成双声道数字功放，但用于有源电子两分频时，**单侧音箱**（1 高音 + 1 中低音）即占用 1 块 `STA339` 板的两个输出通道，因此构建左右立体声两分频系统需配备 **2 块** `STA339` 功放板。
4. **SigmaStudio 基础工程与关键寄存器曝光**：演示工程（`hivi_crossover.dspproj`，48 kHz）采用 `I2C 0x68`（`ADAU1701`）+ `I2C 0xA0`（`E2Prom`）拓扑；画面短暂切过的 `Register Control` 页完整呈现了 `Serial Input` 接收 I2S、`Serial Output 1` 开启 `Master Mode` 输出时钟、以及 `MP0`/`MP4`/`MP5`/`MP6`/`MP10` 的数字音频引脚复用配置。
5. **后续计划与资料开源**：本集定位为硬件演示预热，UP 主计划先核查修正原理图中易引起误导的细节，再通过网盘等方式放出开源资料，后续分期带大家逐项配置并搭建完整数字音频功放系统。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| --- | --- | --- |
| `00:00–00:20` | 片头与封面 | 展示封面 `ADI DSP+ST 数字功放硬件平台开发`，说明本集展示已制作完成的硬件平台。 |
| `00:20–01:55` | 平台整体架构与连接（`实验成功`） | 对照两张实拍图讲解三块板卡构成：自制 `AD01_v2.0`（`ADAU1701`）、ST `STA339` 功放板、叠装于 DSP 板背面的成品「意大利 USB 数字界面」；说明 USB/编程口连接与单双声道所需功放板数量。 |
| `01:55–03:34` | `AD01_v2.0` DSP 板细节特写 | 逐一指出 USBi 程序下载口、自启动拨动开关（`SW2`）、双声道数字输出排针（`M LR B SD` / `SDO`）、预留模拟音量电位器（`MP8`）、按键（`SW4` 等）、LED 指示灯及未焊接的两路模拟输入/输出区域。 |
| `03:34–04:02` | 试听音箱配置说明 | 暂借「感谢观看」PPT 页手绘草图，介绍手机录音试听所用的自制木质箱体惠威两分频音箱（高音 `TN25`、5 寸中低音 `S5N`）。 |
| `04:02–04:22` | 实拍试听曲 1（女声抒情） | 播放人声抒情片段（实拍音箱面板），演示两分频系统的人声表现。 |
| `04:22–04:44` | 试听曲 2（电子低频节奏） | 播放含呼吸声与强电子低频脉冲的试听曲（此段画面全黑，仅保留音频）。 |
| `04:44–05:03` | 实拍试听曲 3（男声抒情弹唱） | 画面恢复音箱实拍，播放第三段试听曲目。 |
| `05:03–05:14` | SigmaStudio 硬件配置（`Config`） | 展示工程 `E:\Audio\hivi_crossover.dspproj` 的 USBi + `ADAU1701` + `E2Prom` 连接状态及右侧 `Resources` 信息（48 kHz）。 |
| `05:15–05:19` | `Register Control` 页闪现 | 短暂切入 `IC 1 - 170x\140x Register Control` 页面（未口播展开），画面完整记录串行口与 GPIO 复用寄存器配置。 |
| `05:20–06:09` | SigmaStudio 原理图与频谱演示 | 讲解 `Input1` → `Auto EQ1`（口述「分频器」）→ 双路 `7X RTA` 实时频谱表 → `DIG0`/`DIG1` 信号流；`05:34–05:57` 配合 foobar2000 播放音乐展示高低频分离效果。 |
| `06:09–06:44` | 总结、开源计划与片尾 | 说明后续会分期细讲设置与功能，电路图核查修改后发布至网盘等处供大家下载制作。 |

---

### 三、系统整体架构与硬件设计

#### 3.1 完整全数字音频信号链

本平台核心思路是**全数字传输**：音频数据从电脑 USB 出发，经数字界面转为 I2S 送入 DSP 完成电子分频与音效处理，再以 I2S 直接喂给集成数字输入功放芯片 `STA339` 驱动喇叭单元，中间无需经过 DAC/ADC 转换。

```mermaid
flowchart LR
    PC["PC 音源与调音 (foobar2000 + SigmaStudio)"] -->|"USB 音频"| USBIF["成品 USB 数字界面 (意大利界面方案)"]
    PC -->|"USBi 编程器 (I2C)"| DSP["AD01_v2.0 DSP 板 (ADAU1701 + E2Prom)"]
    USBIF -->|"5V 供电 + I2S 输入 (MP0/MP4/MP5)"| DSP
    DSP -->|"I2S 主模式输出 (MP6/MP10 等)"| AMP1["STA339 数字功放板 (本集演示: 单侧音箱)"]
    DSP -.->|"扩展立体声时接第 2 块"| AMP2["STA339 数字功放板 (另一侧音箱)"]
    AMP1 -->|"DIG0 通道 (中低音)"| WOOFER["惠威 5 寸中低音 (S5N)"]
    AMP1 -->|"DIG1 通道 (高音)"| TWEETER["惠威高音 (TN25)"]
```

#### 3.2 为什么立体声两分频需要两块 `STA339` 功放板？

- 视频实拍中，**1 块 `AD01_v2.0` DSP 板仅连接了 1 块 `STA339` 功放板**，驱动的是**单声道（单只）两分频音箱**。
- `STA339` 的两个主放大输出通道在此架构下被分别分配给同一只音箱的**中低音（`DIG0`）**与**高音（`DIG1`）**。
- UP 主因此明确指出：如果要组建完整的**左右两声道立体声**电子两分频系统，后级需要准备 **2 块 `STA339` 功放板**（左侧高/低音一块，右侧高/低音一块），并利用 DSP 板预留的两路数字输出排针分别连接。

#### 3.3 硬件架构与器件清单

| 模块名称 | 型号 / 板卡丝印 | 来源与形态 | 核心作用 | 关键备注 |
| --- | --- | --- | --- | --- |
| USB 数字界面板 | 「意大利 USB 数字界面」（Amanero 类方案） | 外购成品板 | 将 PC 的 USB 音频转为 I2S 数字信号，并为上层 DSP 板引出 5V 电源 | 画面仅见底部 USB-B 方口与叠装排针，视频未明确展示其主控芯片具体型号 |
| 数字 DSP 核心板 | `AD01_v2.0`（主控 `ADAU1701`） | UP 主自绘原理图与 PCB | 接收 I2S 音频、执行 SigmaDSP 分频/EQ 算法、主模式输出 I2S 至功放 | LQFP-48 封装 `U3`；配套 SOIC-8 封装 `E2Prom` 脱机存储程序（视频未显具体料号） |
| 数字功放板 | ST `STA339`（丝印口述简称 `339`） | 视频演示板卡 | 接收 DSP 输出的 I2S 信号并直接做数字 PWM 功率放大驱动喇叭 | 蓝色 2-pin 直流供电，绿色 4-pin 喇叭输出，板载 4 颗功率电感；*补充注记*：据 ST 官方手册，`STA339BW`/`STA339BWS` 含 4 个独立半桥，立体声 BTL 模式下典型输出 `2 × 20 W @ 8 Ω（18 V）` |
| 调音/烧录工具 | ADI SigmaStudio + USBi（I2C） | 上位机软件 + 下载器 | 在线编译下载 DSP 工程、读写寄存器、烧录 `E2Prom` | 本集未展示 USBi 实物，评论区有观众询问是否为自制，UP 主暂未回复 |
| 演示音箱单元 | 惠威 HiVi `TN25`（高音）+ `S5N`（5 寸中低音） | UP 主自制木质裸板箱体 | 作为电子两分频实测负载与手机录音演示终端 | UP 主口述高音型号「好像是 TN25，记不太清了」，手绘草图写作 `TN25` 与 `S5N` |

---

### 四、`AD01_v2.0`（ADAU1701）数字 DSP 板详解

从 `01:55–03:34` 的放大特写（丝印清晰标注 **`AD01_v2.0`**）及红圈标注中，可以识别出板载各功能区域与设计考量：

#### 4.1 板载接口、开关与预留区梳理

| 位置 / 丝印 | 物理形态与焊接状态 | 功能说明 |
| --- | --- | --- |
| `U3` | 已焊（LQFP-48） | ADI `ADAU1701` 主 DSP 芯片 |
| `U3` 下方 SOIC-8 | 已焊（8 脚贴片） | `E2Prom` 存储器，用于脱机保存 SigmaStudio 程序（`IC 2`，地址 `0xA0`） |
| `X1`（配套 `C15`/`C16`） | 已焊（贴片晶振） | DSP 系统时钟晶振 |
| `5V` / `G`（右上角） | 已焊排针，接紫灰双线 | 供电输入端，由叠装在下层的 USB 数字界面板引入 5V 电源 |
| `RESET` 旁双排插针 | 已焊排针（近白色轻触按键 `SW3`） | SigmaStudio USBi 程序下载/在线调试口，旁边配置复位按键 `SW3` 与指示灯 `LED1`（`R1`） |
| `SW2`（左侧丝印 `G`） | 已焊（2 档拨动开关） | UP 主说明用于配合将写好的程序下载并脱机运行，免去每次连接电脑开软件的麻烦；*注*：在 `ADAU1701` 硬件设计中，该类开关通常用于切换 `SELFBOOT` 自启动（接 `G`/GND 或拉高）与/或 `E2Prom` 写保护状态 |
| `M LR B SD` 与 `SDO`（左下角） | 部分已焊并插黑杜邦头 | 两路数字音频（左右声道扩展）输出接口；实拍调试版使用排针排母方便插拔，UP 主说明成品版拟改用**带卡扣接插件**防脱 |
| `MP8`（底部中间） | 未焊（3 脚电位器封装） | 预留模拟量音量控制电位器接口（接 `ADAU1701` 辅助 ADC 引脚） |
| `SW4` 区域（右上角） | 未焊（轻触按键封装） | 预留两路功能按键，供 SigmaStudio 编程实现静音/切音源/切音效等控制 |
| 被遮挡侧 LED 区 | 板载 `LED1` 及预留指示灯组 | 预留 GPIO LED 指示灯输出，用于状态指示编程 |
| 顶部/左侧大片空焊区 | 未焊（含 `L2`、`C46`/`C47`/`C49`、`C50`/`C51`、`R22`/`R24` 等） | 预留**两路模拟音频输入与输出**外围电路；因 UP 主当前采用纯数字进出，故未贴装此部分阻容 |

#### 4.2 叠装机械结构

- `AD01_v2.0` 与下层成品 USB 数字界面板之间通过四角**白色尼龙隔离柱**支撑固定，信号经板间排针直插互联，USB-B 方口从下层侧边露出，整体体积接近一个常规 USB 界面大小。
- 实拍中 `AD01_v2.0` 与 `STA339` 分体摆放时，两者之间使用多芯扁平排线（白头接插件）连接：`STA339` 端丝印清晰可见 **`W LR B SD`**（对应 Word Select/`LRCLK`、`BCLK`、`SDATA` 等数字音频信号线）。

---

### 五、`STA339` 数字功放板与两分频试听演示

#### 5.1 `STA339` 功放板实拍特征

由于本集重点介绍 DSP 板，UP 主未对 `STA339` 功放板做原理图级展开；从 `00:20–01:55` 实拍图可见以下物理特征：
- 左侧白头多芯输入排线旁丝印为 **`W LR B SD`**（数字音频 I2S 输入）。
- 下侧蓝色 **2-pin 螺钉接线端子**接红黑直流电源线。
- 右侧绿色 **4-pin 螺钉接线端子**引出两条透明红黑音箱线，分别接往自制两分频音箱的高音与中低音单元。
- 板上分布 **4 颗功率电感**（对应 2 组全桥 BTL 输出滤波器）、1 颗大体积绿色直插电解滤波电容、多颗贴片/电解电容与灰色方块电容，以及 3 颗轻触按键、1 个拨动开关和右下角 1 个 5-pin 黑色排母（视频未口播其具体用途）。

#### 5.2 试听平台与三段录音记录

试听音频由 UP 主直接用手机对着自制木质裸板箱体（面板横置安装惠威 `TN25` 高音与 `S5N` 5 寸中低音单元）录制而成，旨在验证整套硬件已正常工作。

| 试听序号 | 时间段 | 画面状态 | 音频特征与曲目线索 |
| --- | --- | --- | --- |
| 第 1 段 | `04:02–04:22` | 音箱面板实拍 | 抒情女声演唱（歌词含「愿我有情亦无情，爱到最后要分离…」）；对照后文 foobar2000 播放列表第 2 行可见《不染（香蜜沉沉烬如霜电视剧主题…）》（5:26）。 |
| 第 2 段 | `04:22–04:44` | **全黑画面**（仅音频） | 呼吸声采样配合电子心跳低频脉冲节奏；对照 foobar2000 播放列表第 3 行可见 `Kraftwerk - 3-D The Catalogue / Elektro Kardiogramm`（4:37），听感高度吻合。 |
| 第 3 段 | `04:44–05:03` | 音箱面板实拍恢复 | 男声吉他抒情弹唱（歌词含「蝴蝶多愉快，飞进秋风中双双对对」）；画面未高亮对应曲目名称，此处不臆测具体歌名与歌手。 |

> **foobar2000 窗口可见播放列表信息（`05:33` 截取）**：窗口标题为 `孙露 - 用情 [HQCDII] 限量版 [foobar2000]`；可见列表项包含 `不染(香蜜沉沉烬如霜电视剧主题...`（5:26）、`Kraftwerk - 3-D The Catalogue | Elektro Kardiogramm`（4:37）、`蔡琴.-.[試音.蔡琴].專輯.(APE)`（50:08）、`蔡琴 - 試音 蔡琴 | 01 | 渡口`（3:47）。

---

### 六、SigmaStudio 工程配置与演示

#### 6.1 工程基本信息与 `Hardware Configuration`

- **工程文件路径**：`E:\Audio\hivi_crossover.dspproj`
- **系统采样率**：`48 kHz`
- **连接状态**：右下角显示 `100%` ｜ `Active: Downloaded`（程序已下载并处于活动状态）
- **底部子页签**：`Config` ｜ `IC 1 - 170x\140x Register Control` ｜ `IC 2 - WinE2PromLoader`
- **硬件拓扑连接**：
  - `USB`（`USB Interface`，绿色高亮表示已连接）：
    - 端口 1：`I2C 0x68 (104)` → **`ADAU1701`（`IC 1`）**
    - 端口 2：`I2C 0xA0 (160)` → **`E2Prom`（`IC 2`）**
- **右侧 `Resources` 面板（`IC 1`）显示值**：
  - `AvailableDataMem`: `2000`
  - `HWInputs`: `0`
  - `HWOutputs`: `10`
  - `MaxDataMemory`: `2000`
  - `MaxParameterMem`: `1024`
  - `MaxProgramMem`: `1024`
  - `Type`: `DSPSigma100`

#### 6.2 `IC 1 - 170x\140x Register Control` 关键配置（`05:15–05:19`）

虽然 UP 主在视频中明确说「这次就不详说了，以后出视频每一步详细说」，但鼠标切换页签时短暂完整露出了寄存器配置界面。这对于复现「I2S 输入 → `ADAU1701` → I2S 输出至数字功放」非常关键，特完整记录如下：

| 配置区块 | 参数 / 引脚 | 画面实际取值 | 技术含义 |
| --- | --- | --- | --- |
| `Audio ADCs` / `DACs` / `Reference` | 电源与静音 | 均未勾选 `Power Down` / `Mute` | 维持默认上电状态 |
| `DSP Core` | `Program Length` | `1x (1024 Instructions)` | 48 kHz 采样率标准 1024 条指令周期 |
| `DSP Core` | `RAM Modulo` | `8` | 对应寄存器 `RAM` = `b 1000` |
| `Serial Input` | 数据格式 | `I2S` | 标准 I2S，接收来自 USB 数字界面的音频 |
| `Serial Input` | `LRCLK polarity` / `BCLK data change` | 均选中上方单选钮 | 标准 `LRCLK` 左低右高、`BCLK` 下降沿变数据 |
| `Serial Output 1 (channels 0-7)` | `Master Mode` | **已勾选** | `ADAU1701` 作为串行输出时钟主机驱动 `STA339` |
| `Serial Output 1` | `Frame Sync Type` | `LRCLK` | 帧同步信号类型 |
| `Serial Output 1` | `MSB Position` | `delay by 1` | 延后 1 个 BCLK（标准 I2S 格式） |
| `Serial Output 1` | `Word length` | `24 bits` | 24 位字长输出 |
| `Serial Output 1` | `Frame Sync Freq.` / `BCLK Frequency` | 显示被下拉框截断为 `internal clock/…` | 使用内部时钟分频生成输出时钟 |
| `GPIO`（`Debounce 20ms`，未勾 `Forced By SPI`） | `MP0` | `Input Sdata_in0` | 串行音频数据输入（来自 USB 界面） |
| `GPIO` | `MP1`–`MP3` | `Input GPIO Debounce` | 默认带消抖输入 |
| `GPIO` | `MP4` | `Input Lrclk_in` | 串行帧时钟输入（来自 USB 界面） |
| `GPIO` | `MP5` | `Input Bclk_in` | 串行位时钟输入（来自 USB 界面） |
| `GPIO` | `MP6` | `Output Sdata_out0` | 串行音频数据输出（送往 `STA339`） |
| `GPIO` | `MP7`–`MP9` | `Input GPIO Debounce` | 默认带消抖输入 |
| `GPIO` | `MP10` | `In Lrclk_out`（画面原文） | 输出帧时钟给功放（见第 7 节说明） |
| `GPIO` | `MP11` | *滚出视窗未显示* | 依芯片定义通常需配套设为 `BCLK_OUT`，此处以实际不可见如实标注 |

界面右下角实时寄存器值表（可见部分）：

| Register | Address（十进制 / 十六进制） | 画面显示二进制值 |
| --- | --- | --- |
| `Core` | `2076`（`0x081C`） | `b 00000000011100` |
| `GpioAll` | `2056`（`0x0808`） | `b 000000000000` |
| `RAM` | `2077`（`0x081D`） | `b 1000` |
| `SerialOut1` | `2078`（`0x081E`） | `b 00101010000000` |
| `SerialInput` | `2079`（`0x081F`） | `b 00000` |

*(注：`Core = 0x001C` 与 `SerialOut1 = 0x0A80`、`RAM = 8`、`SerialInput = 0` 均与上方图形化选项一一对应。)*

#### 6.3 `Schematic` 演示信号流与动态频谱验证

```mermaid
flowchart LR
    IN["Input1 (仅勾选通道 2: 数字输入)"] --> AEQ["Auto EQ1 (口述称: 分频器)"]
    AEQ -->|"上路: 中低音"| RTA1["7X RTA1 (On, 7段频谱表)"]
    AEQ -->|"下路: 高音"| RTA2["7X RTA1_2 (On, 7段频谱表)"]
    RTA1 --> OUT0["Output1 (DIG0)"]
    RTA2 --> OUT1["Output1_2 (DIG1)"]
```

- **通道选择**：`Input1` 模块仅勾选了第 **`2`** 路引脚（对应 `ADAU1701` 数字音频输入通道 `SDATA_IN0`，而非模拟 `0`/`1`）。
- **实时频谱观测（`05:40–05:57` 播放《不染》片段）**：
  - 两个 `7X RTA` 频谱仪量程均为 `-45 dB` 至 `3 dB`，分 7 档：`<100`、`250`、`500`、`1k`、`2.5k`、`5k`、`>10kHz`。
  - **上方 `7X RTA1`（→ `DIG0` 中低音）**：能量主要集中在 `<100`、`250`、`500`、`1k`、`2.5k` 频段（峰值位于 `250 Hz` 附近约 `-24 dB`），`5k` 明显衰减，`>10kHz` 基本无显示。
  - **下方 `7X RTA1_2`（→ `DIG1` 高音）**：`<100`、`250`、`500` 基本无显示，能量集中在 `2.5k`、`5k`、`>10kHz` 频段（`5k` 约 `-34 dB`）。
  - *说明*：视频未点开 `Auto EQ1` 设置窗，故具体分频点频率、滤波器阶数与斜率及 EQ 曲线未展示；从双路频谱柱交叉位置看，过渡带大致位于 `2.5 kHz` 附近。

---

### 七、实用技巧、易错点与勘误说明

1. **口述与模块名差异（`分频器` vs `Auto EQ1`）**：
   - UP 主在 `05:25` 口述中间处理块为「一个分频器」，但画面实际模块名为 **`Auto EQ1`**。
   - **技术说明**：在 SigmaStudio 中，`ADI Algorithms -> Automatic Speaker EQ` 下的 `Two-Way Speaker PEQ`（显示为 `Auto EQ1`）是单输入、高/低频双输出的扬声器自动均衡与两分频一体化模块；它本身并非实时麦克风自动校准块，而是用于导入离线频响测量文件来生成分频与 PEQ 参数。普通入门场景也可改用 `Filters -> Crossover` 搭配 `General 2nd Order` EQ 手动搭建。
2. **视频口误勘误（`卡扣的开关`）**：
   - 约 `02:37` 处，UP 主讲解数字输出口时说「到时候成品的话应该是用这种卡扣的开关，那我这儿就是调试方便嘛，我都是放的排针排母」。结合上下文与 PCB 焊盘形态，**实际应指「带卡扣/防呆锁扣的接插件（连接器）」**，而非开关器件。
3. **SigmaStudio 下拉文本显示习惯（`MP10`）**：
   - `Register Control` 页中 `MP10` 显示为 `In Lrclk_out`（原文如此）。这是因为 SigmaStudio 早期固件界面下拉项命名自带 `In` 前缀；当 `Serial Output 1` 勾选了 `Master Mode` 后，`MP10` 实际功能是**输出** `LRCLK` 给后端 `STA339` 功放。
4. **全数字功放调试时序提醒**：
   - 由于 `AD01_v2.0` 的 `Serial Output 1` 设为 `Master Mode` 而 `Serial Input` 为从模式接收 USB 界面时钟，**若后续实操自行连线，务必注意不要遗漏 `MP0`/`MP4`/`MP5`（输入）与 `MP6`/`MP10`/(`MP11`)（输出）的引脚方向配置**，以及确认 `AD01_v2.0` 的 `M/LR/B/SD` 与 `STA339` 的 `W/LR/B/SD` 线序一一对应（避免插反或错位）。
5. **剪辑与画面小瑕疵提示**：
   - `03:34–04:02` 过渡段直接借用了「感谢观看」片尾页作为手绘草图白板，并非视频提前结束。
   - `04:22–04:44` 第二段试听曲期间画面为全黑，仅音频正常播放。
   - 开源资料尚未在本期发布完毕，UP 主提到电路图上「有一些我知道是怎么回事，但怕误导大家的地方」需要修正后再行放出，复刻时应以UP主后续公布的最终修正版图纸为准。

---

### 八、评论区补充信息

- **DSP 能否绕过集成数字功放芯片，直接输出控制信号驱动 MOS 管？**（用户 `maodanhh` 提问，2 赞）
  - **UP 主回复**：「理论上是可以的，但实现上有难度。长远计划上，我也有这个打算搞一搞，但是先把当前这个搞好再说下一步。」
- **系列缺集跳转线索（第 120 期）**（用户 `someone-_-` 询问为何看不到第 120 期）
  - **UP 主回复**了上一期链接：[误差前馈乙类放大器—DIY音频功放（120）](https://b23.tv/SOygjDS)。
- **硬件原创度确认**（用户 `背后的力量` 提问）
  - UP 主确认 `ADAU1701` 板子（`AD01_v2.0`）的**原理图和 PCB 均为自己设计制作**；评论中另一用户 `蓝天之上云辉` 追问「usbi 是自己画的吗」，该追问在本期评论快照中暂无回复。
- **开源资料获取方式**
  - 评论区多名观众（`醉了的世界`、`gddghys`、`蓝天之上云辉`）留言求学习资料，UP 主均回复「已发私信 / 发给你链接了」。


---

<a id="13_123_开源项目简易数字二分频"></a>

## DSP+数字功放开源项目简易数字二分频—DIY音频功放（123）

> - **原视频**：[DSP+数字功放开源项目简易数字二分频—DIY音频功放（123）](https://www.bilibili.com/video/BV1jb4y1F78S)（`BV1jb4y1F78S`）
> - **UP 主**：废土科学实验室（主讲：小梦 / Wasteland Science Lab）
> - **发布时间**：2023-12-31
> - **时长**：11 分 29 秒（689 秒）
> - **系列期数**：自己动手 DIY 音频功放系列之（123）—— `sigma DSP(13)`
> - **视频数据**：播放 2,243 ｜ 点赞 64 ｜ 投币 51 ｜ 收藏 84 ｜ 分享 6 ｜ 评论 15
> - **视频简介**：利用我们开发的数字功放带大家做一个简易数字二分频小项目，包含输入输出，音量控制、分频器、均衡器EQ等，及简单设置。关于硬件端口、硬件资源、IIS等配置，我们下次集中讲下。需要开源项目电路图和物料清单的，请点赞关注一键三连后，私信我发送“电路图”三个字。
> - **标签**：`DIY`、`音频`、`音响`、`数字`、`电子制作`、`功放`、`开源`、`电路图`、`DSP`、`极客DIY`

---

### 一、核心摘要

1. **开源硬件与全数字架构**：本集基于 UP 主团队前一期（第 122 期，`BV1wu4y1T79B`）开源的 **ADAU1701 DSP + ST 数字功放**双板系统，演示一套**输入与输出均为 I²S 数字信号**的简易数字二分频方案，全程不经过模拟 ADC0/ADC1 与模拟 DAC0~DAC3。
2. **SigmaStudio 完整软件链路**：在 `Design 1`（目标芯片 `(IC 1) ADAU1701`，采样率 `48 kHz`）中从零搭建了包含 **I²S 数字输入（Ch 2）→ 外部电位器控音量（`Single slew ext vol` + `AUX_ADC_3`）→ 双精度二分频（`2-Way Crossover`）→ 双通道参数均衡（`Parametric EQ`）→ 数字输出（`DIG0` / `DIG1`）** 的单声道二分频拓扑。
3. **分频器核心设置**：演示了 `Crossover Filter` 的默认参数（`Low = 250 Hz`、`High = 3000 Hz`、`Linkwitz-Riley 24`）及修改流程，将高低通分频点统一改为 `2200 Hz`、滤波器类型改为 `Butterworth 18`，并直观展示斜率不匹配时合频曲线的隆起现象；同时指出左侧 `Speaker Response : MLSSA` 可导入实测喇叭频响辅助设计。
4. **参数均衡器（EQ）操作要点**：使用 `Multichannel Parametric EQ` 并通过右键 `Grow Algorithm` 扩展为 2 路通道，演示了 `Add Filter` 多段叠加、拖拽圆点调频点/增益、拖动端点改变 `Q Factor`（尖锐度）以及切换 `Type`（共 13 种滤波器类型，如 `Butterworth Low Pass` 与 `Peaking Filter`）。
5. **本集边界与下期衔接**：本集仅涵盖 SigmaStudio 的 `Schematic`（算法流程图）搭建与参数演示，未点击编译下载（始终处于 `Design Mode`）；`Hardware Configuration` 中的硬件端口、芯片资源、I²S 时钟与数据引脚配置将在下一期集中讲解。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00–00:35` | 开场与期数介绍 | 说明本集为第 123 期（sigma DSP 第 13 集），预告利用自研开源板搭建简易数字二分频，并向观众致以新年祝福。 |
| `00:35–01:12` | 开源硬件与资料获取 | 展示 DSP 板与数字功放板的实物分体/堆叠照片，给出前序视频第 122 期（`BV1wu4y1T79B`）链接及一键三连私信「电路图」获取资料的方式。 |
| `01:12–02:04` | 系统框图与全数字理念 | 展示预置的 PPT 分频工程示意图，介绍输入、主音量、分频、高低音均衡、输出五大模块，用红笔标出 `I²S` 全数字输入输出特色。 |
| `02:04–02:37` | 切换 SigmaStudio 与范围界定 | 打开 `Design 1` 空工程（`ADAU1701`、`48 kHz`），说明本集只讲 `Schematic` 软件编程，硬件端口与 I²S 配置下期集中讲。 |
| `02:37–03:00` | 添加输入与输出模块 | 从 `IO` 目录拖入 `Input1`、`Output1`，复制粘贴生成 `Output1_2`。 |
| `03:00–03:18` | 添加外部控制主音量 | 从 `Volume Controls` 拖入 `Single slew ext vol`（界面名 `SW vol 1`）。 |
| `03:18–03:36` | 添加辅助 ADC 输入 | 从 `IO → GPIO → Input` 拖入 `Auxiliary ADC Input`（`ADC In1`），用于接入音量电位器。 |
| `03:36–04:12` | 添加二分频模块 | 从 `Filters → Crossover → Double Precision → 2-Way` 拖入 `Crossover1`，说明当前硬件仅演示单声道。 |
| `04:12–04:36` | 添加参数均衡模块 | 从 `Filters → Second Order → Single Precision → Multichannel` 拖入 `Parametric EQ`（`Param EQ1`）。 |
| `04:36–05:10` | 配置输入与初步连线 | 取消 `Input1` 模拟通道 `0`/`1`，仅勾选数字通道 `2`，依次连至 `SW vol 1` 和 `Crossover1`。 |
| `05:10–05:35` | 扩展 EQ 通道并连接分频 | 右键 `Param EQ1` 执行 `Grow Algorithm` 扩至 2 路，将 `Crossover1` 的 `Lo`、`Hi` 接入其输入端。 |
| `05:35–05:56` | 配置数字输出端口 | 将 `Output1`、`Output1_2` 从默认模拟 `DAC0`/`DAC1` 分别改为数字输出 `DIG0`、`DIG1`。 |
| `05:56–06:12` | 配置辅助 ADC 并连线 | 将 `ADC In1` 改为 `AUX_ADC_3`，橙色控制线接入 `SW vol 1` 控制引脚，完成拓扑连线。 |
| `06:12–07:54` | 配置分频器参数 | 打开 `Crossover1`，将默认 `250 / 3000 Hz` 与 `Linkwitz-Riley 24` 调整为 `2200 Hz` 与 `Butterworth 18`，说明增益、反相、拖拽与 `Low-High` 联动。 |
| `07:54–08:29` | 提示 MLSSA 频响导入 | 指出 `TreeToolBox` 顶部的 `Speaker Response : MLSSA`，说明可导入扬声器实测数据辅助分频设计。 |
| `08:29–09:42` | 添加并调节多段 EQ | 打开 `Param EQ1`，由默认 1 个粉色滤波器通过 `Add Filter` 增至 6 个，演示拖拽抬升中高频曲线。 |
| `09:42–10:12` | 调节 Q 值 / 带宽 | 拖动滤波器左右控制端点缩小带宽，演示响应峰变尖锐，提示数值输入更精确。 |
| `10:12–10:38` | 切换滤波器类型 | 展开 `Type` 下拉菜单展示 13 种选项，演示将 Filter 1 切换为 `Butterworth Low Pass` 后的低通滚降，再改回 `Peaking Filter`。 |
| `10:38–11:29` | 总结与下期预告 | 回顾全套流程，预告下期讲解 `Hardware Configuration` 硬件端口设置，并强调硬件一次配好后可长期复用。 |

---

### 三、硬件平台与开源项目信息

- **开源硬件来源**：视频 `00:45` PPT 引用了上一期项目视频：
  - 标题：【DSP+数字功放项目开源电路图和物料清单—DIY音频功放（122）】
  - 链接：`https://www.bilibili.com/video/BV1wu4y1T79B/?share_source=copy_web&vd_source=7d3175bd74ed507f4ace7d51649110ea`
- **资料获取方式**：点赞关注（一键三连）后，在 B 站私信 UP 主发送「**电路图**」三个字，UP 主私信发送电路图与物料清单（BOM）链接。
- **硬件结构（基于视频画面与评论区）**：
  - 上/下两块绿色 PCB（可通过排线分体连接，也可借助铜柱/尼龙柱上下堆叠并用杜邦线互连）。
  - **DSP 核心**：`ADAU1701`（SigmaStudio 工程中显示 `(IC 1) ADAU1701`，内核 `DSPSigma100`；板卡丝印在 `852×480` 画面中无法清晰辨认）。
  - **数字功放板**：带 2 位蓝色电源接线柱与 4 位绿色扬声器输出接线柱（接两对喇叭线，分别驱动低音与高音单元）。本集视频未给出功放芯片具体型号，但 UP 主在评论区回复提到输出方案“暂时用了 ST（意法半导体）的”。
  - **物理音量调节**：硬件预留电位器连接到 `ADAU1701` 的 `AUX_ADC_3` 引脚。
  - **核心设计特色**：音频链路全程采用 **I²S 数字传输**（输入为 I²S 数字音频，输出为 I²S 送往数字功放），避开板载模拟 ADC/DAC。

---

### 四、二分频系统架构（PPT 示意图 vs 实操工程）

```mermaid
flowchart LR
    ADC["ADC In1 (AUX_ADC_3)\n硬件音量电位器"] -->|"橙色控制线"| VOL["SW vol 1\n(Single slew ext vol)\nSlew Rate = 12"]
    IN["Input1\n仅勾选 Ch 2 (I²S数字输入)\n取消 Ch 0/1 模拟输入"] -->|"音频线"| VOL
    VOL --> XOVER["Crossover1\n(Double Precision 2-Way)\nfc = 2200 Hz, Butterworth 18"]
    XOVER -->|"Lo (低音)"| EQ1["Param EQ1 — 通道1\n(Multichannel Parametric EQ)\nGrow Algorithm 扩展为2路"]
    XOVER -->|"Hi (高音)"| EQ2["Param EQ1 — 通道2\n(注：与通道1共享同一组EQ参数!)"]
    EQ1 --> OUT0["Output1 (DIG0)\nI²S 低音数字输出"]
    EQ2 --> OUT1["Output1_2 (DIG1)\nI²S 高音数字输出"]
```

> **PPT 预置示意图（`01:25`）与视频实操工程（`10:45`）的 3 处关键差异**：
>
> | 对比项 | PPT 预置示意图（`01:25` / `01:45`） | 视频实操工程（`10:45`） |
> | :--- | :--- | :--- |
> | 分频模块类型 | 含 `Lo` / `Mid` / `Hi` 三端口（`3-Way` 外观，仅接 `Lo` 和 `Hi`） | `Double Precision → 2-Way`（仅 `Lo` / `Hi` 两端口） |
> | 均衡器配置 | **两个独立模块**：`Param EQ1`（标注「低音均衡」，2 路）与 `Param EQ1_2`（标注「高音均衡」，2 路） | **单个模块**：`Param EQ1` 扩展为 2 路，低音与高音**共用同一套 EQ 设置** |
> | 数字输出通道 | 4 路输出：`DIG0` / `DIG1`（低音）+ `DIG2` / `DIG3`（高音） | 2 路输出：`DIG0`（低音）+ `DIG1`（高音），单声道二分频演示 |

---

### 五、SigmaStudio 工程搭建与模块路径清单

#### 5.1 工程基础环境（`02:05`）

- **工程名**：`Design 1`（`Analog Devices - SigmaStudio - [*Design 1]`）
- **目标芯片**：`(IC 1) ADAU1701`
- **系统采样率**：`fs = 48 kHz`
- **右侧 `Resources` 资源面板显示**：`Type = DSPSigma100`，`MaxDataMem = 2000`，`MaxParameter = 1024`，`MaxProgramMem = 1024`，`MWOutputs = 10`（空工程时 `MWInputs = 10`，拖入 `Input1` 后未编译状态下显示 `0`，本集未执行编译下载，因此无实际指令/RAM 占用统计）。

#### 5.2 所用模块完整 `TreeToolBox` 路径与配置

| 模块实例名 | TreeToolBox 完整路径 | 本集设置 / 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `Input1` | `(IC 1) ADAU1701 → IO → Input → Input` | 取消勾选 `0`、`1`；仅勾选 `2` | 通道 `0`/`1` 为模拟 ADC 输入；`2`~`9` 为数字输入。当前硬件演示单声道故只选 1 路。 |
| `Output1` | `(IC 1) ADAU1701 → IO → Output → Output` | 下拉由 `DAC0` 改为 `DIG0` | 接低音通道。完整可选列表：`DAC0`~`DAC3`、`DIG0`~`DIG7`。 |
| `Output1_2` | 复制粘贴 `Output1` | 下拉由 `DAC1` 改为 `DIG1` | 接高音通道（I²S 数字输出）。 |
| `SW vol 1` | `(IC 1) ADAU1701 → Volume Controls → Adjustable Gain → Ext Control → Clickless SW Slew → Single slew ext vol` | `SW Slew Rate = 12`（默认） | 外部控制无爆音软件平滑音量调节器；左侧上方引脚接收外部控制量。 |
| `ADC In1` | `(IC 1) ADAU1701 → IO → GPIO → Input → Auxiliary ADC Input` | 下拉由 `AUX_ADC_0` 改为 `AUX_ADC_3` | 读取硬件电位器分压。可选：`AUX_ADC_0`~`AUX_ADC_3`。同级还有 `General Purpose Input` 与 `Interface Read`。 |
| `Crossover1` | `(IC 1) ADAU1701 → Filters → Crossover → Double Precision → 2-Way → Crossover` | 见第六节 | 双精度二分频器（同级另有 `Single Precision` 和 `3-Way`）。 |
| `Param EQ1` | `(IC 1) ADAU1701 → Filters → Second Order → Single Precision → Multichannel → Parametric EQ` | 右键 `Grow Algorithm` 扩为 2 路 | 参数均衡器；视频中单精度/双精度均可，默认 1 通道，扩展后各通道共享同一组滤波器系数。 |

> **右键 `Param EQ1` 菜单项（`05:16` 画面记录）**：`Cell Settings`、`Grow Algorithm`（增加通道）、`Remove Algorithm`、`Delete`、`Cut`、`Copy`、`Paste`、`ZoomToSelection`、`Exclude from Export Files`、`Algorithm Version History`、`Disable This Control`。

---

### 六、关键模块参数详解

#### 6.1 分频器：`Crossover Filter - Crossover1`

虽然拖入的是 `2-Way` 模块，弹窗界面仍按 `Low`、`Mid`（灰色禁用）、`High` 三段显示。

| 参数项 | 打开时默认值（`06:40`） | 实操演示最终值（`07:45`） | 备注 |
| :--- | :--- | :--- | :--- |
| `Low` Corner Frequency | `250` Hz | **`2200` Hz** | 仅演示数值，未对应实际喇叭参数 |
| `Mid`（灰显禁用） | Low `250` / High `3000` Hz, Gain `0`, `Linkwitz-Riley 24` | 不可编辑 | 仅 `3-Way` 模块启用 |
| `High` Corner Frequency | `3000` Hz | **`2200` Hz** | 与低通分频点对齐 |
| `Gain`（Low / High） | `0` / `0` | `0` / `0` | 可单独调节高低音增益匹配灵敏度 |
| `Filter Type`（Low / High） | `Linkwitz-Riley 24` / `Linkwitz-Riley 24` | **`Butterworth 18` / `Butterworth 18`** | 先仅改 Low 为 BW18 时分频点合成曲线微隆起，高低通均改 BW18 后恢复 0 dB 平坦 |
| `Polarity`（`Invert`） | Low / High 均未勾选 | 均未勾选 | 用于反相调试（如分频相位抵消补偿） |
| `Link Enable` | `Low-High` / `Mid-High` 均未勾选 | 均未勾选 | 勾选 `Low-High` 可让高低通频点联动调整 |

- **`Filter Type` 下拉菜单全部 10 个选项（`07:16` 画面核实）**：
  - 林克威茨-莱利：`Linkwitz-Riley 12`、`Linkwitz-Riley 24`、`Linkwitz-Riley 36`、`Linkwitz-Riley 48`
  - 巴特沃斯：`Butterworth 12`、`Butterworth 18`、`Butterworth 24`
  - 贝塞尔：`Bessel 12`、`Bessel 18`、`Bessel 24`
- **曲线交点直观现象对比（技术补充）**：
  - `Linkwitz-Riley 24`（`07:05`）：高低通在 `2200 Hz` 交于约 **`-6 dB`**，同相叠加合成曲线平坦（`0 dB`）。
  - `Butterworth 18`（`07:45`）：高低通在 `2200 Hz` 交于约 **`-3 dB`**，能量（功率）合成曲线平坦（`0 dB`）。
- **高级入口 `Speaker Response : MLSSA`（`08:00`）**：位于 `TreeToolBox` 顶部 `Schematic Design` 下方，用于导入实测扬声器频响数据（MLSSA 格式）辅助分频点与曲线拟合设计，UP 主表示后续课程会详讲。

#### 6.2 参数均衡器：`Parametric Equalizer Param EQ1`

- **窗口顶部默认坐标与操作按钮**：
  - `Frequency`：`Min = 20`、`Max = 24000`（Hz）
  - `Magnitude`：`Min = -60`、`Max = 30`（dB）
  - 按钮：`Add Filter`（添加频段）、`Remove Filter`（移除频段）
- **参数表格 15 列**：
  `Filter`、`Frequency1`、`Q Factor`、`Ripple`、`Boost`、`Gain1`、`Frequency2`、`Gain2`、`Type`、`SubType`、`Active1`、`Active2`、`View`、`Bypass`、`Color`
- **初始默认滤波器（Filter 1，粉色，`08:34`）**：
  - `Frequency1 = 62.5`、`Q Factor = 1.41`、`Ripple = 0.1`、`Boost = 5`、`Gain1 = 0`、`Frequency2 = 1000`、`Gain2 = 0`
  - `Type = Peaking Filter`、`SubType = 1st Low, 2nd Low`
  - `Active1` 已勾选；`Active2`、`View`、`Bypass` 未勾选
- **操作演示要点**：
  1. **多段叠加**：点击 `Add Filter` 扩充至 6 个滤波器（粉 / 橄榄绿 / 黄 / 蓝 / 橙 / 浅绿），可直接在图上拖拽圆点调整中心频率与提升/衰减量；理论数量不限，实际受 `ADAU1701` 指令与参数 RAM 资源约束。
  2. **带宽 / Q 值调整**：拖动滤波器水平线两侧的小圆圈端点即可改变带宽——带宽越窄、`Q Factor` 越大、峰越尖锐（画面记录：`08:34` 默认 `Q = 1.41` → `10:20` 增大至 `5.85` → `10:30` 回调至 `3.6`）。精确调试推荐直接键入数字。
  3. **滤波器类型切换**：`Type` 下拉菜单共含 **13 个选项**（严格按 `10:18`/`10:20` 画面原文记录大小写）：
     - `Peaking Filter`
     - `Tone Low Shelf` / `Tone High Shelf`
     - `General Low pass` / `General High Pass`
     - `Butterworth Low Pass` / `Butterworth High Pass`
     - `Bessel Low pass` / `Bessel High Pass`
     - `Chebyshev Low Pass` / `Chebyshev High Pass`
     - `First order Filter`
     - `IIR Coefficient`

---

### 七、实用技巧、易错点与勘误说明

#### 7.1 实用技巧与实战易错点

> [!WARNING]
> **单模块扩展 vs 双独立 EQ 模块**：视频实操将高低音同时接入一个扩展为 2 路的 `Param EQ1`，UP 主也明确指出两路**共享同一套滤波器参数**。在实际制作二分频音箱时，高音与低音单元的频响缺陷和补偿目标完全不同，务必像本集 PPT 示意图（`01:25`）那样**拆分为两个独立的 `Parametric EQ` 模块**分别调节。

> [!TIP]
> **单声道 vs 立体声扩展**：本集演示板为单声道二分频（输入选 `Ch 2`，输出 `DIG0` 低音、`DIG1` 高音）。若构建完整立体声二分频系统，需要再增加一路数字输入通道、复制一套分频器（或扩展为双通道处理），并分配 4 路数字输出（如 `DIG0`~`DIG3`）。

- **别忘了 `Hardware Configuration` 与编译下载**：本集工程未切换至 `Hardware Configuration` 页面，也未点击 `Link Compile Download`（保持在 `Design Mode`）。直接按本集搭完流程图是**无法出声的**，必须结合下一期完成 I²S 端口、时钟与寄存器配置后下载运行。好消息是硬件配置只需一次做好即可长期作为工程模板复用。
- **注意区分 `IO` 与 `GPIO`**：`Input` / `Output` 音频口位于 `IO → Input` / `IO → Output`；而用于电位器读数的 `Auxiliary ADC Input` 位于 `IO → GPIO → Input`。
- **防爆音技巧**：外部电位器控音量推荐用 `Clickless SW Slew` 下的 `Single slew ext vol`（默认 `SW Slew Rate = 12`），避免拧动电位器时产生咔哒声。
- **分频器与 EQ 互补**：若使用 `Butterworth 18` 或 `Linkwitz-Riley 24` 分频时出现单位敏感度差异或反相谷值，可灵活利用 `Crossover1` 自带的 `Gain` 与 `Polarity (Invert)` 进行联合优化，而非一味堆叠 EQ。

#### 7.2 口述笔误与温和勘误

1. **`Peaking Filter` 误读为 “pink”（`10:30`）**：UP 主将 Filter 1 从 `Butterworth Low Pass` 切回峰值滤波器时口述“我还是改回来吧，pink”，实际画面选中的是 **`Peaking Filter`**（峰值滤波器）。
2. **`GPIO` 口误及时更正（`02:39`）**：寻找音频输入输出模块时口述先说“在 GPIO 里面”，随即自行纠正为 `IO` 里面。
3. **均衡演示频段描述偏差（`09:20`）**：UP 主口述“100 到 150 这样把它提起来”，实际画面中拖拽 6 个滤波器抬升的是约 `150 Hz` 至 `8~10 kHz` 的整个中高频段（约 `+10~+12 dB`）。
4. **`I²S` 读法**：UP 主口述为“I 方 S”，PPT 红笔手写标注为 `I²S`（Inter-IC Sound），即视频简介里写作的 `IIS`。
5. **滤波类型切换前短暂口误（`10:15`）**：口述“改变这个分频器的——不是，这个滤波器的类型”，已自行更正。

---

### 八、评论区补充信息

1. **数字功放芯片选型线索（重要跨集补充）**：
   - 用户 `@TOTLAB_GhostDing`（3 赞）提到计划做基于 DLA1 标准的主动扬声器，询问 TI 的 `TAS` 系列内置 DSP 软件怎么调。
   - 楼中楼中 `@虹彩的黑` 表示也在做相关内容，希望结合 TI 功放与 ADI DSP（看重 ADI 的 DSP 参数优势），但纠结数字输出方式该交给 TAS 还是其他方案。
   - UP 主 `废土科学实验室` 回复：*“输出方式上，我目前也没有好的方案，暂时用了 ST 的[笑哭]”*（证实本开源项目配套的数字功放芯片来自 ST 意法半导体，而非 TI TAS 系列）。
2. **HiFi 级数字功放讨论**：
   - 用户 `@-Ayumi7-`（1 赞）询问有无 I²S 接口的 HiFi 级数字功放，UP 主谦虚回复“自己听着玩”。该用户随后补充提到 `Purifi` 品牌的数字功放失真度可达 `0.000x%`，不过是模拟输入。
3. **资料领取反馈**：用户 `@bili_61261955489` 与 `@下雨天留客留我不留` 评论「电路图」，UP 主均回复已私信发送链接。


---

<a id="14_124_开源项目DSP硬件资源配置"></a>

## 数字功放开源项目 DSP 硬件资源配置 — DIY 音频功放（124）

> - **原视频**：[数字功放开源项目DSP硬件资源配置—DIY音频功放（124）](https://www.bilibili.com/video/BV1xN4y1q7Vc)
> - **UP 主**：废土科学实验室（小梦老师 / WSL - Wasteland Science Lab）
> - **发布时间**：2024-01-07
> - **视频时长**：14 分 47 秒（887 秒）
> - **系列期数**：DIY 音频功放（124）｜SigmaDSP（14）
> - **视频简介**：介绍 ADI SigmaDSP 芯片 ADAU1701 音频项目相关的硬件资源。详细讲解利用本开源项目硬件系统在 SigmaStudio 中创建音频项目、配置端口，配置模拟音频输入/输出、I2S 数字音频输入/输出，并对芯片的 GPIO 管脚 MP0~MP11 进行配置。
> - **标签**：`DIY`、`音频`、`电子制作`、`数字`、`电路图`、`开源`、`功放`、`DSP`、`极客DIY`
> - **演示课件**：`124-硬件资源配置.pptx`（共 7 页）｜关联期数：第 122 期开源电路图与物料清单（BV1wu4y1T79B）
> - **互动参考**：播放 1848｜点赞 44｜投币 21｜收藏 43｜分享 8｜评论 9（数据采集自 `meta.json`）

---

### 一、核心摘要

1. **ADAU1701 音频与控制硬件资源总览**：芯片内置 **2 路音频 ADC**（1 路立体声模拟输入，SNR 100 dB，THD+N −83 dB）、**4 路音频 DAC**（2 路立体声模拟输出，SNR 104 dB，THD+N −90 dB）、**4 路辅助 ADC**（复用 `MP2`/`MP3`/`MP8`/`MP9`，用于电位器等模拟控制）以及最多支持 **输入 8 通道 + 输出 8 通道**的串行数字音频端口（I2S / Left-Justified / Right-Justified / TDM）。
2. **MP0~MP11 复用排布规律**：四线 I2S 包含 `MCLK`、`LRCLK`、`BCLK`、`SDATA`，同一组输入或输出的 4 根数据线共用 1 组时钟线。12 个多功能引脚按功能连续排布：`MP0~MP3` 为输入数据线 `SDATA_IN0~3`，`MP4/MP5` 为输入时钟 `LRCLK`/`BCLK`，`MP6~MP9` 为输出数据线 `SDATA_OUT0~3`，`MP10/MP11` 为输出时钟 `LRCLK`/`BCLK`。
3. **开源硬件项目的引脚分配与互斥**：本开源项目的音量电位器连接在 **`MP8`（Pin 27）**，须配置为辅助 ADC 的 **`ADC3`**，因此 `MP8` 不能再用作 `SDATA_OUT2`；实际项目仅需启用 `MP0/MP1`（2 路 I2S 输入数据）、`MP4/MP5`（输入时钟）、`MP6/MP7`（2 路 I2S 输出数据）、`MP10/MP11`（输出时钟）和 `MP8`（`ADC3`）。
4. **SigmaStudio 工程搭建与关键配置**：新建工程后将 `USBi`（默认 `I2C 0x68 (104)` 接 `ADAU1701`、`I2C 0xA0 (160)` 接脱机存储用 `E2Prom`）连线完毕；在 `IC 1 - 170x\140x Register Control` 中模拟端口与 `Serial Input` 保持默认即可，**`Serial Output 1` 必须勾选 `Master Mode`** 以向后端数字功放板输出时钟，且时钟分频系数须按实际系统频率与功放芯片寄存器同步计算设置。
5. **Schematic 原理图 IO 映射**：`Input` 模块共 10 个端口——`0/1` 为模拟 ADC，`2~9` 为 4 路 I2S 数字输入（每路 L/R 两通道）；`Output` 模块通过下拉菜单选择 `DAC0~3`（模拟输出）或 `DIG0~7`（数字输出，`DIG0/1` 对应 `SDATA_OUT0` 的 L/R）。原大纲中的「程序下载」因篇幅原因留待下一期单独讲解。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| 00:00 – 00:52 | 开场与主题引入 | 说明本期针对开源项目使用的 `ADAU1701` 统一讲解硬件资源配置，配好后针对同一套硬件通常无需反复修改 |
| 00:52 – 01:10 | 主要内容概览 | 列出四部分大纲：硬件资源、配置界面、实操、程序下载（末尾顺延至下期） |
| 01:10 – 02:34 | 模拟音频资源 | 介绍 ADAU1701 的 2 路音频 ADC（1 路立体声输入）与 4 路音频 DAC（2 路立体声输出）及 SNR、THD+N 指标 |
| 02:34 – 03:18 | 辅助 ADC 资源 | 说明 4 路辅助 ADC 对应 `MP2`/`MP3`/`MP8`/`MP9`，本板音量电位器接在 `MP8`（`ADC3`） |
| 03:18 – 05:34 | I2S 与 MP 引脚复用 | 详解四线 I2S（`MCLK`/`LRCLK`/`BCLK`/`SDATA`）、单组时钟驱动 4 根数据线（8 通道）的原理，以及 `MP0~MP11` 顺序分配 |
| 05:34 – 06:38 | 配置界面预览 | 通过 PPT 提前浏览 SigmaStudio 中 `Audio ADCs`、`Audio DACs`、`Serial Input`、`Serial Output 1` 及 `MP0~MP11` 配置表 |
| 06:38 – 08:50 | 新建工程与器件连线 | 在 SigmaStudio 新建工程，拖入 `ADAU1701`、`E2Prom` 并连接至 `USBi`（`0x68` / `0xA0`），讲解 `E2Prom` 脱机启动作用与标签页切换 |
| 08:50 – 09:38 | 模拟端口与串行输入 | 进入 `IC 1 - 170x\140x Register Control`，说明模拟端口与 `Serial Input`（默认 `I2S` 及默认极性）无需修改 |
| 09:38 – 10:00 | 开源硬件双板展示 | 切换 PPT 展示第 122 期开源 DSP 板与数字功放板实物及排线连接关系 |
| 10:00 – 10:39 | 串行输出主模式配置 | 讲解 `Serial Output 1` 勾选 `Master Mode`，强调 `Frame Sync Freq.`、`BCLK Frequency`、`Word length` 须与功放芯片寄存器匹配 |
| 10:39 – 11:25 | GPIO 菜单与互斥说明 | 浏览 `MP0~MP11` 下拉选项，将 `MP8` 设为 `ADC3`，强调不能同时再作为 `SDATA_OUT2` |
| 11:25 – 13:05 | MP 引脚复用实操 | 依次配置 `MP0/1`、`MP4/5`、`MP6/7`、`MP10/11`，再次提醒演示中的分频系数并非最终项目值 |
| 13:05 – 14:25 | Schematic IO 映射实操 | 演示 `Input` 模块（`0~1` 模拟，`2~9` 数字）和 `Output` 模块（`DAC0~3` 模拟，`DIG0~7` 数字）的通道对应关系 |
| 14:25 – 14:47 | 总结与下期预告 | 说明因讲解较细、时长已接近 15 分钟，「程序下载」留至下期视频单独讲解 |

---

### 三、ADAU1701 硬件资源与引脚复用总览

#### 3.1 芯片核心模拟与数字资源

根据视频 PPT 摘录的 ADAU1701 数据手册关键指标：

| 资源类别 | 数量 / 通道数 | 关键参数 / 对应引脚 | 用途说明 |
| :--- | :--- | :--- | :--- |
| **音频 ADC（模拟输入）** | 2 个通道（1 路立体声 L/R） | `SNR = 100 dB`，`THD + N = −83 dB`；引脚 `ADC0`（Pin 2）、`ADC1`（Pin 4） | 接收外部模拟音频信号（Pin 3 为 `ADC_RES` 参考电阻脚） |
| **音频 DAC（模拟输出）** | 4 个通道（2 路立体声 L/R） | `SNR = 104 dB`，`THD + N = −90 dB`；引脚 `VOUT0~VOUT3`（Pin 46~43） | 直接输出模拟音频信号 |
| **辅助 ADC（Auxiliary ADC）** | 4 路复用模拟控制输入 | 复用引脚 `MP2`（Pin 29）、`MP3`（Pin 28）、`MP8`（Pin 27）、`MP9`（Pin 26） | 接电位器等直流控制电压（如音量旋钮、分频调节），非音频信号通道 |
| **串行数字输入端口（Serial Input）** | 4 根数据线 × 2 = **8 通道** | `MP0~MP3`（`SDATA_IN0~3`）+ `MP4`（`INPUT_LRCLK`）+ `MP5`（`INPUT_BCLK`） | 支持 I2S、Left-Justified、Right-Justified、TDM 模式 |
| **串行数字输出端口（Serial Output 1）** | 4 根数据线 × 2 = **8 通道** | `MP6~MP9`（`SDATA_OUT0~3`）+ `MP10`（`OUTPUT_LRCLK`）+ `MP11`（`OUTPUT_BCLK`） | 支持 I2S、Left-Justified、Right-Justified、TDM 模式 |
| **通用 GPIO** | 最多 12 个（与上述复用） | `MP0~MP11` | 未用于 I2S 或辅助 ADC 的引脚可用作数字输入/输出控制 |

> **补充说明（辅助 ADC 通道编号对照）**：视频中明确说明并演示了本板电位器所接的 **`MP8`（Pin 27）对应 `ADC3`**；其余 3 路辅助 ADC 引脚的编号（依据 ADI ADAU1701 官方数据手册）为 `MP9 = ADC0`、`MP2 = ADC1`、`MP3 = ADC2`。

#### 3.2 四线 I2S 与时钟共享机制

视频强调四线 I2S 信号包括 **`MCLK`**（主时钟，芯片引脚为 `MCLKI` / Pin 32）、**`LRCLK`**（左右声道帧时钟）、**`BCLK`**（位时钟）和 **`SDATA`**（串行音频数据）。

- 每条 `SDATA` 数据线携带 **L / R 两个音频通道**。
- **输入组（4 线 / 8 通道）**只需**一组**输入时钟（`MP4` = `INPUT_LRCLK`，`MP5` = `INPUT_BCLK`），配合最多 4 条数据线（`MP0~MP3` = `SDATA_IN0~3`）。
- **输出组（4 线 / 8 通道）**只需**一组**输出时钟（`MP10` = `OUTPUT_LRCLK`，`MP11` = `OUTPUT_BCLK`），配合最多 4 条数据线（`MP6~MP9` = `SDATA_OUT0~3`）。

画面底部截取的 ADAU1701 数据手册引脚定义原文：

- `MP4`（`D_IO`）：`Multipurpose GPIO or Serial Input Port LRCLK (INPUT_LRCLK). See the Multipurpose Pins section for more details.`
- `MP5`（`D_IO`）：`Multipurpose GPIO or Serial Input Port BCLK (INPUT_BCLK). See the Multipurpose Pins section for more details.`

#### 3.3 MP0~MP11 复用规律与物理引脚速查

| MP 引脚 | 封装脚号（LQFP-48） | 串行端口复用功能 | 辅助 ADC 复用 | 所属功能组 |
| :--- | :---: | :--- | :---: | :--- |
| `MP0` | Pin 11 | `SDATA_IN0`（输入通道 0/1） | — | 串行输入数据 |
| `MP1` | Pin 10 | `SDATA_IN1`（输入通道 2/3） | — | 串行输入数据 |
| `MP2` | Pin 29 | `SDATA_IN2`（输入通道 4/5） | `ADC1`（手册补充） | 串行输入数据 / Aux ADC |
| `MP3` | Pin 28 | `SDATA_IN3`（输入通道 6/7） | `ADC2`（手册补充） | 串行输入数据 / Aux ADC |
| `MP4` | Pin 8 | `INPUT_LRCLK`（输入帧时钟） | — | 串行输入时钟 |
| `MP5` | Pin 9 | `INPUT_BCLK`（输入位时钟） | — | 串行输入时钟 |
| `MP6` | Pin 15 | `SDATA_OUT0`（输出通道 0/1） | — | 串行输出数据 |
| `MP7` | Pin 14 | `SDATA_OUT1`（输出通道 2/3） | — | 串行输出数据 |
| `MP8` | Pin 27 | `SDATA_OUT2`（输出通道 4/5） | **`ADC3`（本板使用）** | 串行输出数据 / Aux ADC |
| `MP9` | Pin 26 | `SDATA_OUT3`（输出通道 6/7） | `ADC0`（手册补充） | 串行输出数据 / Aux ADC |
| `MP10` | Pin 16 | `OUTPUT_LRCLK`（输出帧时钟） | — | 串行输出时钟 |
| `MP11` | Pin 19 | `OUTPUT_BCLK`（输出位时钟） | — | 串行输出时钟 |

<details>
<summary>展开查看：PPT 中 ADAU1701（LQFP-48 TOP VIEW）完整 48 引脚分布</summary>

- **左侧（Pin 1–12）**：1 `AGND`、2 `ADC0`、3 `ADC_RES`、4 `ADC1`、5 `/RESET`、6 `SELFBOOT`、7 `ADDR0`、8 `MP4`、9 `MP5`、10 `MP1`、11 `MP0`、12 `DGND`
- **底侧（Pin 13–24）**：13 `DVDD`、14 `MP7`、15 `MP6`、16 `MP10`、17 `VDRIVE`、18 `IOVDD`、19 `MP11`、20 `ADDR1/CDATA/WB`、21 `CLATCH/WP`、22 `SDA/COUT`、23 `SCL/CCLK`、24 `DVDD`
- **右侧（Pin 25–36）**：25 `DGND`、26 `MP9`、27 `MP8`、28 `MP3`、29 `MP2`、30 `RSVD`、31 `OSCO`、32 `MCLKI`、33 `PGND`、34 `PVDD`、35 `PLL_LF`、36 `AVDD`
- **顶侧（Pin 37–48）**：37 `AGND`、38 `PLL_MODE0`、39 `PLL_MODE1`、40 `CM`、41 `FILTD`、42 `AGND`、43 `VOUT3`、44 `VOUT2`、45 `VOUT1`、46 `VOUT0`、47 `FILTA`、48 `AVDD`

</details>

---

### 四、开源项目硬件架构与跨集关联

视频在 09:40 展示了第 122 期开源项目的双板实物连接（原视频关联：[【DSP+数字功放项目开源电路图和物料清单—DIY音频功放（122）】](https://www.bilibili.com/video/BV1wu4y1T79B/?share_source=copy_web&vd_source=7d3175bd74ed507f4ace7d51649110ea)），上下两块 PCB 板通过排线互联：

```mermaid
flowchart LR
    PC["PC (SigmaStudio)"] -->|"USBi 调试器 (I2C)"| DSP["DSP 处理板 (ADAU1701)"]
    DSP <-->|"I2C (0xA0)"| EEPROM["板载 E2Prom (脱机保存程序)"]
    POT["音量电位器"] -->|"模拟控制电压"| MP8["ADAU1701 MP8 (Pin 27 / ADC3)"]
    EXT_I2S["外部数字音频输入"] -->|"SDATA_IN0/1 + LRCLK/BCLK"| DSP
    EXT_ANA["模拟音频输入"] -->|"ADC0 / ADC1"| DSP
    DSP -->|"排线: I2S 数据 (SDATA_OUT0/1) + 主时钟 (LRCLK/BCLK)"| AMP["数字功放板 (Slave 接收)"]
    DSP -->|"VOUT0~3 (可选)"| ANA_OUT["模拟音频输出"]
```

- **脱机存储**：直接下载到 `ADAU1701` RAM 中的程序断电即丢失；板载 `E2Prom` 用于存储编译后的固件，断开电脑后由芯片自启动加载。
- **主从时钟关系**：本项目中 DSP 板作为 **I2S 输出主设备（Master Mode）**，通过排线将 I2S 数据和时钟信号送往下方的数字功放板。因此除配置 DSP 外，还须确保后端数字功放芯片寄存器中的采样率/分频/位宽参数与 DSP 端设置严格一致。

---

### 五、SigmaStudio 工程创建与硬件配置实操

#### 5.1 Hardware Configuration：器件添加与 I2C 连接

在 `Hardware Configuration -> Config` 标签页下：

1. 确认顶部工具栏采样率：`fs = 48 kHz`（默认）。
2. 从左侧 `TreeToolBox -> Processors (ICs / DSPs)` 拖入 **`ADAU1701`**（成为 `IC 1`）和 **`E2Prom`**（成为 `IC 2`）。
3. 将 `USB Interface`（`USBi`）的两个蓝点分别连接至 `IC 1` 和 `IC 2` 的绿点，使用默认 I2C 地址即可：
   - **`ADAU1701`（`IC 1`）**：`I2C 0x68 (104)`
   - **`E2Prom`（`IC 2`）**：`I2C 0xA0 (160)`

> **状态提示**：若电脑未接入 `USBi` 硬件调试器，`USB` 模块顶栏会显示为**红色**，编译后右下角状态栏显示 `Comms Fa...`（通信失败，属正常离线状态）。

右侧 `Resources` 资源面板显示两个器件的容量（离线初始态）：

| 器件 | Type | MaxDataMemory | MaxParameterMem | MaxProgramMem | HWInputs | HWOutputs |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `IC 1`（`ADAU1701`） | `DSPSigma100` | `2000` | `1024` | `1024` | `10` | `12` |
| `IC 2`（`E2Prom`） | `E2Prom` | —（`Was design for Sig...`） | `32` | `32768` | — | — |

#### 5.2 IC 1 寄存器控制界面各模块设置

切换到底部标签页 **`IC 1 - 170x\140x Register Control`**（`IC 2` 对应标签页为 **`IC 2 - WinE2PromLoader`**）：

1. **模拟输入/输出与电源基准（均保持默认，无需修改）**：
   - `Audio ADCs`：`Mute` 未按下，`Power Down` 未勾选。
   - `Audio DACs`：`Mute` 未按下，`Power Down 0` ~ `Power Down 3` 均未勾选。
   - `Reference`：`Power Down Core`、`Power Down Buffer` 均未勾选。
   - `DSP Core`：`Program Length = 1x (1024 Instructions)`、`RAM Modulo = 8`。
   - `Control ADC`：`Enable` 已勾选、`Forced by SPI` 未勾选、`Input Filter = 4-bit Hyste...`（4-bit Hysteresis）、`Adc0~Adc3` 初始显示 `b 00000000`。
   - `Interface Register`：`Force By SPI` 未勾选、`Reg0~Reg7` 均为 `x 00000000`。

2. **`Serial Input`（串行输入，保持默认）**：
   - 协议下拉选项：`I2S`（**默认选中**）、`Left-Justified`（部分被鼠标高亮遮挡）、`TDM`、`Right-Justified 24-bit`、`Right-Justified 20-bit`、`Right-Justified 18-bit`、`Right-Justified 16-bit`。
   - `LRCLK polarity`：默认选中第 1 项。
   - `BCLK data change`：默认选中第 1 项。

3. **`Serial Output 1 (channels 0-7)`（串行输出，需按实际系统核对）**：

| 参数项 | 默认状态（未勾 Master） | 视频演示最终界面值 | 下拉可见可选项 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `Master Mode` | 未勾选 | **✅ 已勾选** | 勾选 / 不勾选 | **必改项**：使 ADAU1701 向数字功放板输出时钟 |
| `LRCLK polarity` | 第 1 项 | 第 1 项（默认） | 2 种极性图示 | 与后端功放接收端匹配 |
| `BCLK polarity` | 第 1 项 | 第 1 项（默认） | 2 种边沿图示 | 与后端功放接收端匹配 |
| `Frame Sync Type` | `LRCLK` | `LRCLK` | —（视频未展开） | 常规 I2S 使用 `LRCLK` |
| `Frame Sync Freq.` | 置灰不可调 | `internal clock/1024`（框内截断显示为 `internal clock/1`） | `internal clock/1024`、`internal clock/512`、`internal clock/256` | 勾选 Master Mode 后可调；须按实际采样率/主时钟核对 |
| `MSB Position` | `delay by 1` | `delay by 1` | —（视频未展开） | 标准 I2S 为延迟 1 个 BCLK |
| `Word length` | `24 bits` | `24 bits` | —（视频未展开） | 按功放芯片支持位宽选择 |
| `BCLK Frequency` | 置灰不可调 | `internal clock/8`（演示临时选值） | `internal clock/16`、`internal clock/8`、`internal clock/4`、`internal clock/2` | **UP 明确提示**：演示值不正确，须自行计算并与功放芯片一致 |
| `TDM Enable` | 未勾选 | 未勾选 | 勾选 / 不勾选 | 界面右侧边缘截断显示 `TDM En` |

#### 5.3 GPIO 区域（MP0~MP11）最终配置表

`GPIO` 面板顶部默认：`Forced By SPI` 未勾选、`Debounce 20ms`；所有引脚默认 `Value = Low`、`Direction = Input GPIO Debounce`、`Inv` 未勾选。

视频实操完成后的 12 个引脚完整配置如下：

| 引脚 | `Direction` 配置值 | `Inv` 状态 | 在本开源项目中的作用 |
| :--- | :--- | :---: | :--- |
| **`MP0`** | `Input Sdata_in0` | 未勾 | 第 1 路 I2S 数字音频输入数据（`SDATA_IN0`，L/R） |
| **`MP1`** | `Input Sdata_in1` | 未勾 | 第 2 路 I2S 数字音频输入数据（`SDATA_IN1`，L/R） |
| `MP2` | `Input GPIO Debounce` | 未勾 | 保持默认（未启用，也可留作扩展 `SDATA_IN2` 或辅助 `ADC1`） |
| `MP3` | `Input GPIO Debounce` | 未勾 | 保持默认（未启用，也可留作扩展 `SDATA_IN3` 或辅助 `ADC2`） |
| **`MP4`** | `Input Lrclk_in` | 未勾 | 串行输入端口帧时钟（`INPUT_LRCLK`） |
| **`MP5`** | `Input Bclk_in` | 未勾 | 串行输入端口位时钟（`INPUT_BCLK`） |
| **`MP6`** | `Output Sdata_out0` | 未勾 | 第 1 路 I2S 数字音频输出数据（`SDATA_OUT0`，L/R） |
| **`MP7`** | `Output Sdata_out1` | 未勾 | 第 2 路 I2S 数字音频输出数据（`SDATA_OUT1`，L/R） |
| **`MP8`** | **`ADC3`** | **灰勾（自动锁定）** | **本板音量电位器模拟控制输入**（占用后不可再作 `SDATA_OUT2`） |
| `MP9` | `Input GPIO Debounce` | 未勾 | 保持默认（未启用，也可留作扩展 `SDATA_OUT3` 或辅助 `ADC0`） |
| **`MP10`** | **`In Lrclk_out`**\* | 未勾 | 串行输出端口帧时钟（`OUTPUT_LRCLK`，Master 模式下向外输出） |
| **`MP11`** | **`In Bclk_out`**\* | 未勾 | 串行输出端口位时钟（`OUTPUT_BCLK`，Master 模式下向外输出） |

> \* **界面命名说明（非操作失误）**：在 ADI SigmaStudio 的 `170x\140x Register Control` 界面中，`MP10` 和 `MP11` 的串行输出时钟复用选项原文确实写作 **`In Lrclk_out`** 和 **`In Bclk_out`**（并非 UP 主选错）。这是因为在硬件上这两个引脚用于 Serial Output Port 的时钟收发：从模式下为输入，勾选 `Master Mode` 后即为输出。

<details>
<summary>展开查看：画面中记录的部分引脚下拉菜单原始选项</summary>

- **`MP0` 下拉菜单**（`10:58` 附近）：`Input GPIO Debounce`、`Input GPIO No Debounce`、`Output GPIO`、`Output GPIO Open Collector`、`Input Sdata_in0`、`Reserved0`、`Reserved1`、`NA`
- **`MP8` 下拉菜单**（`11:20` 附近）：`Input GPIO Debounce`、`Input GPIO No Debounce`、`Output GPIO`、`Output GPIO Open Collector`、`Output Sdata_out2`、`NA`、`NA`、`ADC3`
- **`MP10` 下拉菜单**（`12:50` 附近）：`Input GPIO Debounce`、`Input GPIO No Debounce`、`Output GPIO`、`Output GPIO Open Collector`、`In Lrclk_out`、`Reserved0`、`NA`、`NA`

</details>

#### 5.4 配置完成后的寄存器对照表

以下数值直接核对自视频 `14:00` 附近（及 `09:20`、`10:00` 对比帧）`IC 1 - 170x\140x Register Control` 右下角寄存器表：

| Register | Address（十进制） | 配置完成后画面显示值（二进制） | 变化与含义说明 |
| :--- | :---: | :--- | :--- |
| `Core` | `2076` | `b 00000000011100` | 默认核心控制值（14 位） |
| `GpioAll` | `2056` | `b 000000000000` | 12 位 GPIO 电平状态默认全 0 |
| `RAM` | `2077` | `b 1000` | 对应 `RAM Modulo = 8` |
| `SerialOut1` | `2078` | **`b 00101000000000`** | 未勾 Master 时为全 `0`；勾选 Master 后变为 `b 00100000000000`（bit11=1）；演示改选 `BCLK = internal clock/8` 后变为 `b 00101000000000`（bit9=1） |
| `SerialInput` | `2079` | `b 00000` | 保持默认 I2S 输入配置 |
| `MpCfg0` | `2080` | **`b 010001000000000001000100`** | 24 位（`MP5~MP0` 各 4 位）：`0100` `0100` `0000` `0000` `0100` `0100`（对应 `MP5/4/1/0` 设为串口时钟/数据复用，`MP3/2` 默认） |
| `MpCfg1` | `2081` | **`b 010001000000111101000100`** | 24 位（`MP11~MP6` 各 4 位）：`0100` `0100` `0000` `1111` `0100` `0100`（`MP8=1111` 为 `ADC3`，`MP11/10/7/6` 为串口复用，`MP9` 默认） |
| `AnalogPower...` | `2082` | 默认全 `0` | 左侧名称被表格列宽截断，默认状态 |
| `AnalogInterfa...` | `2084` | 最高位为 `1`，其余为 `0` | 左侧名称被表格列宽截断，默认状态 |
| `AnalogInterfa...` | `2085` | 默认全 `0` | 左侧名称被表格列宽截断，默认状态 |

---

### 六、Schematic 原理图 IO 通道映射

切换至顶部 **`Schematic`** 标签页，从左侧 `TreeToolBox -> (IC 1) ADAU1701 -> IO` 拖出输入/输出模块：

- 输入模块路径：`IO -> Input -> Input`
- 输出模块路径：`IO -> Output -> Output`

#### 6.1 `Input` 输入模块（0~9 共 10 个端口）

| 模块端口号 | 信号类型 | 对应硬件接口 | 备注 |
| :---: | :--- | :--- | :--- |
| `0`、`1` | **模拟音频输入** | `ADC0`、`ADC1`（1 路立体声 L/R） | 界面默认勾选 `0`、`1`；若只用数字输入可取消勾选 |
| `2`、`3` | 数字音频输入（L/R） | **`SDATA_IN0`**（`MP0`） | 演示中取消 `0/1`、仅勾选 `2/3` |
| `4`、`5` | 数字音频输入（L/R） | **`SDATA_IN1`**（`MP1`） | 对应本板第 2 路 I2S 输入 |
| `6`、`7` | 数字音频输入（L/R） | `SDATA_IN2`（`MP2`） | 本板未启用 |
| `8`、`9` | 数字音频输入（L/R） | `SDATA_IN3`（`MP3`） | 本板未启用 |

#### 6.2 `Output` 输出模块（下拉选项共 12 个）

拖入的单个 `Output` 模块默认显示 `DAC0`，点击下拉菜单可选全部 12 路输出：

| 下拉选项 | 信号类型 | 对应硬件接口 | 备注 |
| :--- | :--- | :--- | :--- |
| `DAC0`、`DAC1`、`DAC2`、`DAC3` | **模拟音频输出** | `VOUT0` ~ `VOUT3`（2 路立体声） | 直接接模拟输出电路 |
| **`DIG0`、`DIG1`** | 数字音频输出（L/R） | **`SDATA_OUT0`**（`MP6`） | 演示中添加两个 `Output` 分别设为 `DIG0`、`DIG1` |
| `DIG2`、`DIG3` | 数字音频输出（L/R） | **`SDATA_OUT1`**（`MP7`） | 对应本板第 2 路 I2S 输出 |
| `DIG4`、`DIG5` | 数字音频输出（L/R） | `SDATA_OUT2`（`MP8`） | **本板不可用**（`MP8` 已被 `ADC3` 占用） |
| `DIG6`、`DIG7` | 数字音频输出（L/R） | `SDATA_OUT3`（`MP9`） | 本板未启用 |

> **资源计数验证**：拖入第 1 个 `Output`（`DIG0`）后，右侧 `Resources` 面板中 `IC 1` 的 `HWOutputs` 由 `12` 变为 `11`；再拖入第 2 个 `Output`（`DIG1`）后变为 `10`。

---

### 七、实用技巧、易错点与注意事项

1. **同一硬件配置可固化复用**：针对同一块 DSP 硬件板（如本开源项目），将 `Hardware Configuration` 中的器件连接、`Serial Output` 和 `MP0~MP11` 配置好并存为模板工程后，后续编写各种音效/分频算法时只需在 `Schematic` 中操作，基本无需再改动硬件寄存器页面。
2. **切勿直接照抄演示时的 `BCLK Frequency`**：视频演示中为说明选项位置，将 `BCLK Frequency` 选为了 `internal clock/8`（`Frame Sync Freq.` 维持 `internal clock/1024`），UP 主在片中**两次明确提醒**：演示值并不一定是实际正确值，务必结合采样率、主时钟 `MCLK`、位宽 `Word length` 以及后端数字功放芯片的寄存器手册计算并保持两边一致。
3. **注意 `MP8` 与 `SDATA_OUT2` 的硬件互斥**：一旦某个支持辅助 ADC 的引脚（如本板的 `MP8`）被接上电位器并配置为 `ADC3`，就**绝不能**再同时当作 `SDATA_OUT2`（即 `Schematic` 中的 `DIG4`/`DIG5`）使用。
4. **不要被 `In Lrclk_out` / `In Bclk_out` 字面迷惑**：SigmaStudio 在 `MP10`/`MP11` 下拉框中沿用了 `In` 前缀，它们确系串行输出端口的 `LRCLK`/`BCLK` 复用选项，配合 `Master Mode` 勾选即可向外输出时钟。
5. **离线状态报错属正常现象**：未接 `USBi` 调试器时，`USB` 框变红、状态栏显示 `Comms Fa...`，不影响工程搭建与配置查看。
6. **必须挂接 `E2Prom` 才能脱机保存**：仅把程序下载到 `ADAU1701` 芯片内断电会丢失，必须在硬件与工程中同时加入 `E2Prom`（默认 `0xA0`）并烧录（具体下载流程将在下一期讲解）。
7. **未讲部分提示**：PPT 大纲第 4 项「程序下载」在本期并未实操，UP 主在结尾表示将单独开一期视频详细讲解。

---

### 八、评论区补充信息

经核对 `meta.json` 收录的 5 条主楼评论及作者回复，暂无额外的技术勘误或参数补充，主要为资源与电路图交流：

- **电路图获取**：观众 `someone-_-` 求电路图，UP 主回复「已私信」。
- **仿真开发板电路**：观众 `蓝天之上云辉` 询问是否有可仿真的板子电路，UP 主回复：「发给你的链接是我根据自己需求又重设计的，你也可以去找下官方开发板」。
- 其余评论为致谢与鼓励，UP 主表示系列仍在持续更新中。


---

<a id="15_125_开源项目DSP数字分频器1"></a>

## 数字功放开源项目 DSP 数字分频器（1）— DIY 音频功放（125）

> - **原视频链接**：[数字功放开源项目DSP数字分频器(1)—DIY音频功放（125）](https://www.bilibili.com/video/BV1qe411n7g8)
> - **UP 主**：废土科学实验室（小梦老师）
> - **发布时间**：2024-01-22
> - **时长**：13:05（元数据 785 秒；视频流实测 783.8 秒，852×480 / 15 fps）
> - **系列期数**：ADI SigmaDSP 合集第 15 集 / DIY 音频功放第 125 期（画面副标题：`——sigma DSP(15)`）
> - **视频简介**：使用数字功放开源项目的硬件设备，在 sigma studio 软件中，利用软件提供的工具，能够方便的导入箱体的频响曲线，针对自己选购的扬声器，非常简单快捷的设计数字分频器。
> - **标签**：`DIY`、`音频`、`sigma studio`、`电子制作`、`开源`、`功放`、`数字`、`dsp`、`分频器`、`极客DIY`
> - **数据快照**：播放 1,945 · 点赞 39 · 投币 16 · 收藏 36 · 分享 5 · 评论 4 · 弹幕 0

---

### 一、核心摘要

1. **工具定位**：本集介绍 SigmaStudio 中比普通分频器更强大的扬声器自动均衡与数字分频工具——**`Automatic Speaker EQ`**（位于 `ADAU1701 → ADI Algorithms → Automatic EQ → Two-Way Automatic EQ → Double Precision` 下，单声道输入、双路输出），以**二分频**为例分多期讲解。
2. **完整工程流程**：梳理了自制 DSP 数字分频音箱的四步闭环——**制作空箱体（不装无源分频器）→ 测量高低音单元频响曲线并整理为 MLSSA 格式 → 在 SigmaStudio 中调用模块导入数据 → 设定目标、自动生成滤波器与分频对齐**。
3. **关键硬件前提**：采用 DSP 数字分频时，箱体内**不要安装硬件实体（无源）分频器**；若购买的是成品二分频音箱（内置无源分频器），则无需重复使用本方案进行数字分频。
4. **软件实操核心**：重点演示了 `Auto-EQ Filter Designer` 的 6 个标签页（`Source Response`、`Target Response`、`Design Settings`、`Filters`、`Crossover`、`Crossover Alignment`），展示将 `# Filters` 设为 **15**、`Low Cut` **20 Hz**、`High Cut` **3037 Hz** 后一键自动生成均衡曲线与 Linkwitz-Riley 24 dB/oct 分频的效果，并演示从 `E:\Audio\Audio\111.txt` 导入高音频响曲线。
5. **本集止步节点与下期衔接**：因演示中将目标曲线拖动打乱且视频时长已超 12 分钟，本集完成界面串讲与高音文件导入演示后收尾，以「平直目标曲线」为目标的完整分步实操留待后续剧集继续讲解。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| --- | --- | --- |
| `00:00 – 00:55` | 开场与选题引入 | 介绍本集为 DIY 音频功放第 125 期（`sigma DSP(15)`）；预告将讲解 SigmaStudio 中更强大的 DSP 数字分频工具，以二分频为例分多期发布 |
| `00:55 – 01:25` | 主要内容概览 | 展示四步流程：**制作箱体 → 测量频响曲线 → 导入数据 → 实操**；说明本集聚焦整体流程而非手把手教做箱体或测曲线 |
| `01:25 – 04:30` | 1. 制作箱体 | 拆解四小步（测 T/S 参数、算箱体容积、设计制作密度板箱体、装喇叭引线）；估算成本并强调**不需要实体硬件分频器**、勿与成品分频音箱混用 |
| `04:30 – 05:35` | 2. 测量频响曲线 | 说明需测高低音两组曲线；展示 SigmaStudio 要求的 **MLSSA** 文本格式两段示例数据；提示查阅往期视频提供的官方帮助文档网址 |
| `05:35 – 07:35` | 3. 导入数据（PPT 概览） | 展示 `ADAU1701` 下 `Automatic Speaker EQ` 模块路径、`Auto EQ1` 单入双出图标及 `Auto-EQ Filter Designer` 六个标签页操作顺序 |
| `07:35 – 10:55` | 4. 实操：界面串讲与效果预览 | 在 SigmaStudio 拖出 `Auto EQ1` 并打开设计器，用预载数据快速串讲 6 个标签页（含设定 15 阶 EQ 自动拉平、`Filters` 列表、`Crossover` LR24 分频、`Crossover Alignment`） |
| `10:55 – 12:15` | 4. 实操：从头导入高音频响 | 强调每个标签页下均分 `Woofer` 与 `Tweeter` 两个子页；演示导入高音文件（`ASCII MLSSA Response (*.txt)`，`E:\Audio\Audio\111.txt`）；因目标曲线被拖乱且时长较长决定下期继续 |
| `12:15 – 13:05` | 片尾总结与致谢 | 预告下期「ADI sigma DSP」，提醒关注「废土科学实验室」 |

---

### 三、DSP 数字分频音箱完整制作流程

UP 主在开篇说明，本系列视频不直接教学声学测量或木工制作，而是先把制作一台 DSP 数字分频音箱的**完整端到端流程**理顺：

```mermaid
flowchart LR
    A["1. 制作箱体 (无实体分频器)"] --> B["2. 测量高低音两组频响曲线"]
    B --> C["3. 整理为 MLSSA (.txt) 格式"]
    C --> D["4. SigmaStudio 导入 Automatic Speaker EQ"]
    D --> E["5. 设定目标 / 自动生成 EQ 与分频参数"]
```

#### 3.1 制作箱体四小步

1. **测量扬声器参数**：选定一对二分频扬声器（1 只高音 + 1 只低音为单声道箱体，通常制作一对立体声），测量扬声器的 **T/S 参数**（UP 主建议在 B 站搜索相关测量教程）。
2. **计算箱体体积**：根据实测喇叭参数，利用专业软件或计算表格算出合理箱体容积，也可进行箱体仿真。UP 主提到若观众对此有需求，后续可专门出视频讲解箱体容积计算。
3. **设计制作箱体**：
   - 确定箱体宽、高及高/低音喇叭开孔位置，网上订购板材回来组装。
   - **材质与成本建议**：做音箱一般采用**密度板**即可，制作一对小音箱单只成本通常可在 **100 元以内**；UP 主提示要区分「做音箱」与「做家具」——实木更多体现家具价值，与声学 DIY 目的不完全一致。
4. **安装与接线**：将高音、低音两个单元装入箱体，安装接线柱并分别将两路喇叭线直接引出。

#### 3.2 与成品无源分频音箱的关键区别

> [!IMPORTANT]
> PPT 明确标注：**「由于使用 DSP 数字分频器，不需要安装硬件实体分频器」**。
>
> - **自制 DSP 分频箱体**：空箱体 + 高/低音喇叭直出引线 → 接入开源数字功放硬件两路独立通道 → 由 `ADAU1701` 内部 DSP 完成分频与 EQ 均衡。
> - **成品二分频音箱**：内部通常已焊有电感/电容/电阻组成的无源分频网络，**不需要再叠加 DSP 数字分频器**，否则会造成重复分频与相位/幅频混乱。

（画面右侧同时展示了自研/开源数字功放板实物图与竖长型木质二分频箱体示例图。）

---

### 四、频响曲线测量与 MLSSA 数据格式

制作好箱体后，需分别测量**低音单元（Woofer）**与**高音单元（Tweeter）**两组频响曲线。SigmaStudio 要求导入的数据格式与其他声学软件不同，采用 **MLSSA** 文本格式（保存为 `.txt` 文件）。UP 主提醒可查阅之前几期视频中给出过的 **SigmaStudio 官方帮助文档网址**（本集视频画面与简介中未贴出该网址）。

#### 4.1 视频 PPT 展示的两段示例数据（高清帧逐字核对）

在视频 `04:40 – 05:20`（如 `04:50` 帧）中，画面并排贴出了两段绿色底示例文本（UP 主并在右侧手写标注 `MLSSA`）：

| 左图示例（低音单元量级，约 75.6~76 dB） | 右图示例（高音单元量级，约 42.4~43 dB） |
| --- | --- |
| `"Hz"  "Mag (dB)"` | `"Hz"  "Mag (dB)"` |
| `20.12, 75.6, -44.9` | `20.12, 43, -18.9` |
| `20.3, 75.6, -45.2` | `20.3, 42.9, -19.1` |
| `20.49, 75.6, -45.6` | `20.49, 42.9, -19.4` |
| `20.68, 75.7, -45.9` | `20.68, 42.9, -19.6` |
| `20.87, 75.7, -46.2` | `20.87, 42.8, -19.9` |
| `21.07, 75.7, -46.5` | `21.07, 42.8, -20.1` |
| `21.26, 75.8, -46.8` | `21.26, 42.8, -20.4` |
| `21.46, 75.8, -47.1` | `21.46, 42.7, -20.7` |
| `21.66, 75.8, -47.4` | `21.66, 42.7, -20.9` |
| `21.86, 75.9, -47.7` | `21.86, 42.7, -21.2` |
| `22.06, 75.9, -48` | `22.06, 42.6, -21.5` |
| `22.26, 75.9, -48.3` | `22.26, 42.6, -21.8` |
| `22.47, 76, -48.7` | `22.47, 42.5, -22.1` |
| `22.68, 76, -49` | `22.68, 42.5, -22.4` |
| `22.89, 76, -49.3`（底部略有裁切） | `22.89, 42.5, -22.7` |
| — | `23.1, 42.4, -23` |

> [!NOTE]
> **画面数据格式观察**：两段示例数据的表头均仅写作 `"Hz"  "Mag (dB)"`（未写出第三列列名），但下方数据实际为**逗号分隔的三列数值**——第 1 列为频率（Hz），第 2 列为幅度（dB），第 3 列呈连续负角度变化（按 MLSSA 常见格式应为相位 Phase，具体字段要求请以 ADI SigmaStudio 官方帮助文档为准）。这也是评论区多位用户从 REW 导出后导入失败的高发踩坑点（详见第七、八节）。

---

### 五、SigmaStudio 自动 EQ 与二分频模块（Automatic Speaker EQ）

#### 5.1 工程环境与硬件资源参数

从实操画面（`Analog Devices - SigmaStudio - [*Design 1]`，采样率 **`48 kHz`**，右下角 `100%` / `Design Mode`）左侧 `TreeToolBox` 与右侧 `Resources` 面板读取：

- **目标 DSP**：`(IC 1) ADAU1701`
- **`Resources`（IC 1，未编译前显示上限）**：
  - `Type`：`DSPSigma100`
  - `AvailableData` / `MaxDataMem`：`2000`
  - `MaxParameter`：`1024`
  - `MaxProgramM`：`1024`
  - `HWInputs`：`10`
  - `HWOutputs`：`12`
- 注：`TreeToolBox → Schematic Design` 项下也可见 `Speaker Response : MLSSA` 工具项（本集未展开讲解）。

#### 5.2 模块路径与端口说明

前期建工程步骤本集省略（UP 主提示回顾前面视频）。直接从 `Schematic` 原理图视图左侧 `TreeToolBox` 逐级展开：

```text
(IC 1) ADAU1701
└── ADI Algorithms
    ├── Surround & 3D Audio
    ├── Pitch Modification
    ├── Dynamic Bass
    ├── Effects
    ├── Loudness
    ├── SubHarmonic Synth
    ├── Automatic EQ
    │   ├── Single Band Automatic EQ
    │   ├── Two-Way Automatic EQ         ← 本集以二分频为例
    │   │   └── Double Precision
    │   │       └── Automatic Speaker EQ ← 拖入原理图生成 Auto EQ1
    │   └── Three-Way Automatic EQ       ← 三分频可选此项
    └── Beam Forming
```

- 同级根目录还可见 `Advanced DSP`、`Basic DSP`、`Counters` 等分类。
- 拖入原理图后模块名为 **`Auto EQ1`**：**左侧 1 个绿色输入引脚**（单声道音频输入），**右侧 2 个蓝色输出引脚**（分频后的低音、高音两路输出，分别送往两路功放驱动低音与高音喇叭）。
- 点击 `Auto EQ1` **中间的蓝色方块**，弹出配置窗口 **`Auto-EQ Filter Designer: Auto EQ1`**。

#### 5.3 Auto-EQ Filter Designer 界面全景与操作流

窗口顶部菜单栏为 `File` | `Design` | `Help`，下方共 **6 个顺序标签页**：

```mermaid
flowchart TD
    T1["1. Source Response (导入高低音 MLSSA 数据)"] --> T2["2. Target Response (设定目标频响曲线)"]
    T2 --> T3["3. Design Settings (设定 # Filters / 频段并自动设计)"]
    T3 --> T4["4. Filters (查看或微调生成的参数化 EQ)"]
    T4 --> T5["5. Crossover (配置分频点与 LR 滤波器类型)"]
    T5 --> T6["6. Crossover Alignment (延时与增益相位对齐)"]
```

| 序号 | 标签页名称 | 是否含 `Woofer` / `Tweeter` 子页 | 核心功能 |
| --- | --- | --- | --- |
| 1 | `Source Response` | 是 | 分别导入低音、高音的脉冲响应或频率响应 `.txt` 文件 |
| 2 | `Target Response` | 是 | 设定均衡后的理想目标曲线（如 0 dB 平直）与权重，下方预览合成目标响应 |
| 3 | `Design Settings` | 是 | 设定自动生成的滤波器数量、起止频率，一键初始化并自动计算 EQ |
| 4 | `Filters` | 是 | 以图形与参数表形式查看、增删、微调或旁路每个 EQ 滤波器 |
| 5 | `Crossover` | 否（统一视图，含 `Low`/`Mid`/`High`） | 启用低/高通（两分频不启 `Mid`），设定分频点与滤波器类型 |
| 6 | `Crossover Alignment` | 是 | 调节单元 `Delay` 与 `Gain` 或点击 `Auto Align` 实现幅相与时间对齐 |

---

### 六、实操演示详解：各标签页界面与参数记录

视频实操分为两段：①先用界面中已有低音数据的状态**快速串讲 6 个标签页功能**（`08:20 – 10:55`）；②再回到第 1 步 `Source Response`，**示范导入高音单元数据**（`10:55 – 12:15`）。

#### 6.1 `Source Response`（源响应导入）

- 子标签：**`Woofer`**（低音）、**`Tweeter`**（高音）。
- 两种输入模式（单选按钮）：
  1. **`Impulse Response`**（脉冲响应，**软件默认选中**）：
     - `Filename:` 文件选择框（右侧 `...` 浏览按钮）
     - `dB Scale` 复选框（默认未勾）
     - `Window (ms)` 窗口旋钮：`Start:`（默认显示 `5`）、`Length:`（默认显示 `5ms`）
     - `Apply Windowing` 复选框（默认勾选）
     - 坐标轴：横轴 `Milliseconds`（`-0.001` ~ `40+`），纵轴 `-0.5` ~ `0.5`
  2. **`Frequency Response`**（频率响应，**UP 主指出一般测量得到的是频率响应，应切换至此项**）：
     - `Filename:` 文件选择框（右侧 `...` 浏览按钮）
     - `Offset Gain (dB):` 默认 `0.0`
     - `Smoothing (1/octaves):` 带蓝色图标与数值框（画面显示 `6`）
     - 坐标轴：横轴对数频率 `20` ~ `20000` Hz，纵轴 `-20` ~ `20` dB

#### 6.2 `Target Response`（目标响应设定）

- 子标签：`Woofer` / `Tweeter`。
- 上图左上角提供 4 个工具图标（箭头选择、直线段、画笔、橡皮/重置样式图标）；右上角有 `Target From Filters...` 按钮与 `Match Source Response` 复选框。
- 左侧两个垂直推子：`Source Gain`、`Target Gain`。
- 上图坐标：左纵轴 `Target dB`（`-20` ~ `20`），右纵轴 `Weight`（权重，`0` ~ `2`；默认权重阴影高度在 `1`，目标线平直在 `0 dB`）。
- 下图：`Combined Target Response:`（合成目标响应，`-20` ~ `20 dB`）。
- **UP 主态度**：对于「是否应该把频响曲线拉平、听感究竟好不好」，UP 主表示不做争论；教程以「拉平到 0 dB 直线」为例演示方法，若不喜欢平直曲线，该工具自由度很高，用户可在图上自由拖动定制。
- **演示插曲**：串讲时 UP 主随手拖动控制点，导致后续 `Combined Target Response` 变成折线状（约 200 Hz 处凸起至约 +14 dB，80 Hz / 500 Hz 处跌至约 -4~-5 dB）。

#### 6.3 `Design Settings`（自动设计参数）

- 子标签：`Woofer` / `Tweeter`。
- 左侧控件（`Current Design:`）：
  - `Show Advanced Settings...` 按钮（UP 主表示初用可先不管高级参数）
  - **`# Filters:`** 默认 `5`；UP 主强调数字 DSP 的优势在于不像模拟分频器受制于 2 阶/4 阶器件成本，设 15 个甚至 20 个滤波器都没问题。**实操画面设为 `15`**
  - **`Low Cut:`** **`20`**（Hz）
  - **`High Cut:`** **`3037`**（Hz）
  - 按钮：`Initialize Filters`（初始化滤波器）、`Design Filters`（自动计算生成滤波器）
  - 复选框：`Include Crossover In Equalized Curve`（未勾选）
- 右下角按钮：`Design All`。
- 图例（4 条曲线）：
  - 蓝线：`Source`（原始导入频响，例图中 20 Hz 处低于 -20 dB，1~2 kHz 附近接近 0 dB，6 kHz 附近有一约 +5 dB 峰）
  - 绿线：`Target`（目标频响，20 Hz~3037 Hz 内为 0 dB 水平线）
  - 紫线：`Filter`（点击 `Design Filters` 后自动生成的一组滤波器合成响应；20 Hz 处提升高达 **+20 dB**）
  - 红线：`Equalized`（均衡后曲线；在 20 Hz~3037 Hz 范围内基本紧贴 0 dB 绿线，6 kHz 峰因超出 `High Cut` 3037 Hz 而保留原状）

#### 6.4 `Filters`（生成滤波器列表与微调）

- 子标签：`Woofer` / `Tweeter`。
- 顶部范围控制：`Frequency Min 20 / Max 20000`、`Magnitude Min -20 / Max 20`；按钮 `Add Filter`、`Remove Filter`。
- 底部显示选项复选框：`Show Crossover Effect`、`Overlay Source`、`Overlay Electro-Acoustic Response`、`Overlay Target`；右下角按钮 `Export Result`。
- 实操自动生成的 `Woofer` 15 个滤波器列表（画面滚窗仅可见前 5 行完整记录及第 6 行截断部分，已裁剪放大 3× 核对）：

| Filter | Frequency1 | Q Factor | Boost | Gain | Type | View | Bypass | Color |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `197.7` | `0.47` | `15` | `0` | `Tone Low Shelf` | 未勾 | 未勾 | 品红 |
| 2 | `20` | `0.61` | `5.65`（注*） | `0` | `Peaking Filter` | 未勾 | 未勾 | 橄榄绿 |
| 3 | `158.3` | `0.96` | `-1.02` | `0` | `Peaking Filter` | 未勾 | 未勾 | 黄 |
| 4 | `494.3` | `2.07` | `1.55` | `0` | `Peaking Filter` | 未勾 | 未勾 | 蓝 |
| 5 | `3037` | `2.4` | `1.89`（注*） | `0` | `Peaking Filter` | 未勾 | 未勾 | 橙/粉 |
| 6 | （截断） | （截断） | （截断） | `0` | `Peaking Filter` | 未勾 | 未勾 | 浅绿 |

> *注：受原视频 `852×480` 分辨率限制，第 2 行 `Boost` 末位极似 `5`（也可能为 `3`），第 5 行 `Boost` 末位极似 `9`（也可能为 `8`）；第 6 行仅上半像素可见，不作猜测。*

#### 6.5 `Crossover`（分频点与滤波器类型）与 `Crossover Alignment`（对齐）

这两个页面 UP 主在本集中仅做快速扫览展示，尚未展开参数调节方法：

- **`Crossover` 画面参数**：
  - `Enable`：勾选 `Low`、`High`（中间 `Mid` 灰显未勾）
  - `Corner Frequency`：`Low` = **`3037`**（Hz）；`Mid`（灰显 `Low` `100` / `High` `10000`）；`High` = **`20`**（Hz，灰显）
  - `Gain`：均显示 `0`（灰显）
  - `Filter Type`：`Low` = **`Linkwitz-Riley 24`**、`High` = **`Linkwitz-Riley 24`**（中间两个空下拉框灰显）
  - 底部状态栏：`Finished`（图中可见橙色高音曲线、蓝色响应曲线与黑线总曲线）
- **`Crossover Alignment` 画面布局**：
  - 子标签：`Woofer` / `Tweeter`
  - 左侧 `Alignment`：`Delay` 旋钮（`0`）、`Gain` 旋钮（`0`）、`Auto Align` 按钮
  - 右上两图：单路幅频（dB vs Hz）与相位（Radians vs Hz，0 ~ -5.5）
  - 下图：合成结果，含 `Magnitude` / `Phase` 两个切换标签（20 ~ 20000 Hz，`-20` ~ `20 dB`）

#### 6.6 从头导入高音单元数据实操（`11:00 – 12:15`）

1. 切换回 `Source Response`，UP 主强调每一步都要兼顾 `Woofer` 和 `Tweeter` 两个子页。
2. 在 `Tweeter` 子页下选中 **`Frequency Response`**（默认是 `Impulse Response`，需手动切至下面），点击右侧 `...` 按钮弹出文件对话框：
   - 对话框路径：`计算机 > Data (E:) > Audio > Audio`
   - 目录内可见文件：`ADAU1701开发板`（文件夹）、`111.txt`（2023/5/23 22:17）、`1111.txt`（2023/5/23 22:17）
   - 文件类型筛选器：**`ASCII MLSSA Response (*.txt)`**
   - 过程细节：`11:40` 左右对话框曾先选中 `1111.txt`；随后在 `Speaker Frequency Response` 对话框中选中 **`111.txt`** 打开。
3. 成功加载后（`12:00`），`Frequency Response → Filename:` 文本框显示 **`E:\Audio\Audio\111.txt`**，下方绘制出高音单元频响曲线（1 kHz 以下陡降、1.8 kHz 附近约 +5 dB 峰、4 kHz 附近约 -1 dB 谷、10 kHz~20 kHz 平坦在约 +2.5 dB 处）。
4. 切换回 `Target Response` 时发现此前拖拽弄乱了曲线，本期就此收尾，后续步骤留到下期讲解。

---

### 七、实用技巧、易错点与勘误说明

#### 7.1 视频口述笔误与画面细节核实

- **口述笔误（`11:58` 附近）**：UP 主操作高音导入时口误说「然后点这个高音，然后**脉冲响应**」；但核对高清帧（`11:52`、`12:00`）可知，其实际勾选与载入的仍然是下方的 **`Frequency Response`（频率响应）**，并成功载入了 `E:\Audio\Audio\111.txt`。
- **MLSSA 示例表头与数据列不一致**：PPT `04:50` 示例图表面表头仅写了 `"Hz"  "Mag (dB)"`，而下方数据实际为**逗号分隔的三列**（频率、幅度、相位趋势负值）。按官方帮助文档格式核对列数与分隔符是导入成功的关键。
- **滤波器数量口述与画面数值**：UP 主口述举例「比如 20 个滤波器」，但实操画面输入并运行的是 **`# Filters: 15`**。
- **关于 `Impulse Response` 默认选中**：打开 `Source Response` 时软件默认激活的是 `Impulse Response` 而非 `Frequency Response`，新手很容易忘记切换单选框直接点上面的 `...` 导致导入格式不匹配或无曲线显示。
- **关于 `1111.txt` 与 `111.txt`**：文件打开时曾选中 `1111.txt`，但最终在 `Tweeter` 栏加载生效的是 `E:\Audio\Audio\111.txt`（可能是 UP 主命名区分高/低音文件的习惯，视频未明说二者对应关系）。

#### 7.2 工程实践提醒（整理者补充，非视频原话）

> [!WARNING]
> **谨慎在低音单元物理下限以下大幅 Boost**：本集 `Design Settings` 演示将 `Low Cut` 设为 **`20 Hz`**，软件在 20 Hz 处自动给出了 **`+20 dB`** 的紫线提升（且 `Filters` 第 1 行 `Tone Low Shelf` 在 197.7 Hz 处 `Boost = 15` dB、第 2 行 20 Hz 处又叠加 `+5.65` dB）。实际做音箱时，若在小型低音喇叭的谐振频率（Fs）与箱体下限（F3）以下强行大幅提升低频，极易导致功放削波、单元过冲打底失真甚至烧毁音圈。建议实操中合理设定 `Low Cut` 频率、调整目标曲线下滚或预留充足增益余量（Gain Headroom）。

> [!TIP]
> **ADAU1701 资源留意**：本集工程默认 `MaxParameter = 1024`、`MaxProgramM = 1024`。高低音两路各开 15~20 个双精度 EQ 滤波器时（`Double Precision` 占用更高指令/参数槽位），实际工程还要加入分频器、延时、限幅、音量控制等模块，最终编译后应关注 `Resources` 面板或输出日志是否超限。

---

### 八、评论区补充信息

- **关于视频分期**：UP 主（`废土科学实验室`）置顶/留言说明：「二分频为例，分期播放」。
- **关于 REW 导出 MLSSA 格式导入失败（高频踩坑问答）**：
  - 用户 `摇滚陈` 提问：「请教一下，我在 rew 导出的 MLSSA 用不起呢，UP 是怎么搞的」
  - UP 主 `废土科学实验室` 回复：「有几期视频给出了官方的帮助文档网址，里面有关于数据格式，我记得他的格式需要稍微改动一点点的，好像是表头不一样」
  - 用户 `Zayn-Lee` 追问：「hi 请问下后面你导入成功了吗，我用 REW 测的导不进去，按帮助文件改了表头也是不行」（采集时暂无后续回复）。
  - *整理备注*：结合本集 `04:50` 高清帧示例可见，文件内部需注意表头引号形式、逗号分隔符及三列数据（频率、幅值、相位）是否符合 SigmaStudio `ASCII MLSSA Response (*.txt)` 解析规范（后续剧集若提及具体修改步骤可跨集对照补充）。


---

<a id="16_126_开源项目DSP数字分频器2"></a>

## 数字功放开源项目 DSP 数字分频器(2) — DIY 音频功放（126）

> - **原视频**：[数字功放开源项目DSP数字分频器(2)—DIY音频功放（126）](https://www.bilibili.com/video/BV1Hp421U79a)（`BV1Hp421U79a`）
> - **UP 主**：废土科学实验室（小梦老师）
> - **发布时间**：2024-03-16
> - **视频时长**：08:55（`meta.json` 记录 `535` 秒；视频流实测 `534.6` 秒）
> - **系列期数**：自己动手 DIY 音频功放系列之（126） / `sigma DSP(16)`（合集第 16 集）
> - **前序关联**：[数字功放开源项目DSP数字分频器(1)—DIY音频功放（125）](https://www.bilibili.com/video/BV1qe411n7g8/)（原视频 PPT 附带完整分享链接：`https://www.bilibili.com/video/BV1qe411n7g8/?share_source=copy_web&vd_source=7d3175bd74ed507f4ace7d51649110ea`）
> - **视频简介**：使用数字功放开源项目的硬件设备，在 sigma studio 软件中，利用软件提供的工具，能够方便的导入箱体的频响曲线，针对自己选购的扬声器，非常简单快捷的设计数字分频器。
> - **标签**：`DIY` `音频` `制作` `教程` `数字` `电子制作` `音响` `功放` `开源项目` `做一种很新的手工` `一起做手工吧14.0·整活手工大赏`

---

### 一、核心摘要

1. **承接第 125 期实操落地**：本集跳过前期硬件制作与原理介绍，全程在 **Analog Devices SigmaStudio**（目标芯片 `ADAU1701`，采样率 `48 kHz`）中使用 **`Automatic Speaker EQ`（`Auto EQ1`）** 模块，完整演示两分频数字分频器的软件实操流程。
2. **数据导入与目标曲线设定**：在 `Source Response` 中选择 `Frequency Response` 模式，分别导入 `ASCII MLSSA Response (*.txt)` 格式的低音（`1111.txt`）与高音（`111.txt`）频响曲线；在 `Target Response` 中将有效优化频带分别限定在约 `691 ~ 2445 Hz`（Woofer）与 `2354 ~ 11150 Hz`（Tweeter），目标响应设为 `0 dB` 平直直线。
3. **自动 EQ 滤波器拟合**：在 `Design Settings` 中将高低音的 `# Filters` 由默认 `5` 调整为 `15` 并执行 `Design Filters`，软件自动生成对应参数均衡（`Peaking Filter`）组，使目标频带内的均衡后曲线（`Equalized`）贴合 `0 dB` 目标线；并在 `Filters` 页演示参数表与节点拖拽微调方法。
4. **分频器微调与相位对齐**：在 `Crossover` 页使用双通道 `Linkwitz-Riley 24` 分频滤波器（初始低音 `2445 Hz`、高音 `2354 Hz`），演示手动输入微调（将高音 `Corner Frequency` 改为 `2407.8 Hz`）以提升精度；在 `Crossover Alignment` 页对比幅频/相频曲线，测试手动 `Delay = 2`（推导单位为采样点 Samples）后建议沿用 `Auto Align` 自动对齐状态。
5. **数字分频优势与未展示环节说明**：数字分频器全程在软件内调节，无需像模拟分频器那样更换阻容/电感器件即可反复试听优化；但需注意本集仅演示 `Auto EQ1` 内部参数设计，**未连接输入/输出模块，也未演示工程编译下载与实际听感实测**。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| `00:00 - 00:40` | 开场与内容总览 | 问候与更新说明；展示本集四步主要内容（制作箱体 / 测量频响曲线 / 导入数据 / 实操） |
| `00:40 - 01:22` | 模块路径与上期回顾 | 展示 `(IC 1) ADAU1701` 下 `Automatic Speaker EQ` 树形路径与上期（第 125 期）B 站链接 |
| `01:22 - 02:17` | `Source Response` 导入频响数据 | 打开 `Auto-EQ Filter Designer: Auto EQ1`，切换到 `Frequency Response`，分别导入低音 `1111.txt` 与高音 `111.txt` |
| `02:17 - 03:58` | `Target Response` 设定目标与频段 | 讲解目标曲线含义；拖拽左右边界设定 Woofer（约 `691 ~ 2445 Hz`）与 Tweeter（约 `2354 ~ 11150 Hz`）起作用区域，观察 `Combined Target Response` |
| `03:58 - 05:00` | `Design Settings` 低音自动设计 | 低音先按默认 `5` 个滤波器执行 `Design Filters`（期间查看 `Filter Initialization` 与 5 行 `Filters` 列表）；随后改为 `15` 个滤波器重新设计 |
| `05:00 - 05:42` | `Design Settings` 高音自动设计 | 切换 `Tweeter` 标签页，将 `# Filters` 设为 `15` 并执行 `Design Filters`（计算时短暂出现 `(未响应)`） |
| `05:42 - 06:12` | `Filters` 滤波器列表与交互 | 展示生成的 15 阶滤波器列表（画面停留在 Woofer 第 10~15 行），回顾中间点调频率/增益、两侧点调影响范围的拖拽方式 |
| `06:12 - 07:15` | `Crossover` 分频交叉点微调 | 展示两路 `Linkwitz-Riley 24` 分频曲线（低 `2445 Hz` / 高 `2354 Hz`），演示手动输入微调高音截止频率至 `2407.8 Hz` |
| `07:15 - 08:40` | `Crossover Alignment` 与总结 | 查看总合成幅频（`Magnitude`）与相频（`Phase`）曲线；测试手动设置 Woofer `Delay = 2` 并恢复为自动对齐（`Delay = 0, Gain = 0`）；强调数字分频免硬件成本优势 |
| `08:40 - 08:55` | 片尾致谢 | 感谢观看，预告下次课程仍为 `ADI sigma DSP` |

---

### 三、工程环境与模块定位

本集演示使用的是尚未连线、尚未编译的 `SigmaStudio` 空白工程（`*Design 1`），画面可见的核心环境信息如下：

| 项目 | 画面实测值 | 备注 |
| :--- | :--- | :--- |
| 软件名称 | `Analog Devices - SigmaStudio` | UP 主口述与简介写作 `sigma studio`，官方名称为 `SigmaStudio` |
| 工程名称与模式 | `*Design 1` / `Design Mode`（`100%`） | 模块处于未连线、未编译状态 |
| 目标 DSP 芯片 | `(IC 1) ADAU1701` | `Resources` 面板显示 `Type: DSPSigma100` |
| 系统采样率 | `fs: 48 kHz` | 见顶部工具栏（弹窗打开前画面） |
| `IC 1` 初始资源容量 | `MaxDataMemory: 2000` / `MaxParameter: 1024` / `MaxProgramMem: 1024` | `HWInputs: 10`、`HWOutputs: 12`、`AvailableDataMem: 2000`（未编译，非模块实际占用） |
| 模块实例名与弹窗标题 | `Auto EQ1` / `Auto-EQ Filter Designer: Auto EQ1` | 左侧 1 个绿色音频输入引脚，右侧 2 个蓝色输出引脚（高/低两路） |

#### 模块在 `TreeToolBox` 中的完整路径

```text
(IC 1) ADAU1701
└── ADI Algorithms
    └── Automatic EQ
        ├── Single Band Automatic EQ
        ├── Two-Way Automatic EQ
        │   └── Double Precision
        │       └── Automatic Speaker EQ   ← 本集使用
        └── Three-Way Automatic EQ
```

> **注**：`TreeToolBox` 上方的 `Schematic Design` 分类中另可见 `Speaker Response : MLSSA` 条目。本集使用的 `Two-Way Automatic EQ -> Double Precision -> Automatic Speaker EQ` 为**单声道两分频**模块（1 路全频输入拆分为低音、高音 2 路输出）。

---

### 四、`Auto-EQ Filter Designer` 实操全流程

```mermaid
flowchart LR
    A["1. Source Response<br/>导入 MLSSA (.txt) 频响曲线"] --> B["2. Target Response<br/>设定起作用频段与目标线"]
    B --> C["3. Design Settings<br/>设定 # Filters 并自动拟合"]
    C --> D["4. Filters<br/>查看参数表与节点微调"]
    D --> E["5. Crossover<br/>设定 Linkwitz-Riley 24 交叉点"]
    E --> F["6. Crossover Alignment<br/>相位/延时/增益对齐检查"]
    F -.-> G["待后续工程补全：<br/>接入 I/O、编译下载与实测听感"]
```

#### 4.1 第一步：`Source Response`（导入实测频响曲线）

1. 双击画布上的 `Auto EQ1`，进入 `Auto-EQ Filter Designer: Auto EQ1`，默认位于 `Source Response` 标签页（含 `Woofer` 和 `Tweeter` 两个子标签）。
2. 数据源提供两种模式：`Impulse Response`（默认选中，附带未勾选的 `dB Scale`、默认 `Apply Windowing` 及 `Window (ms): Start = 0, Length = 10ms`）和 **`Frequency Response`**。
3. 本集改选 **`Frequency Response`**，点击 `Filename` 右侧 `...` 按钮，在文件类型 **`ASCII MLSSA Response (*.txt)`** 过滤下分别载入数据：

| 通道标签 | 导入文件路径 | 参数设置 | 画面可见曲线特征 |
| :--- | :--- | :--- | :--- |
| `Woofer`（低音） | `C:\Users\qq\Desktop\hivi\1111.txt` | `Offset Gain (dB): 0.0`；`Smoothing (1/octaves): 6`（灰显） | `20 Hz` 处约 `-20 dB`，随频率缓升至 `1 ~ 2 kHz` 附近约 `0 dB`；约 `5.5 ~ 6 kHz` 处有约 `+5 dB` 盆分裂峰；约 `10 kHz` 以上平直延拓于 `-5 dB` |
| `Tweeter`（高音） | `C:\Users\qq\Desktop\hivi\111.txt` | `Offset Gain (dB): 0.0`；`Smoothing (1/octaves): 6`（灰显） | `800 Hz` 以下低于 `-20 dB`；约 `2 kHz` 处有约 `+5 dB` 凸起；`3 ~ 7 kHz` 在 `±1.5 dB` 附近波动；约 `10 kHz` 以上平直延拓于 `+3 dB` |

> **素材目录参考**：弹出 `Speaker Frequency Response` 对话框（`C:\Users\qq\Desktop\hivi\`）时可见其余文件：`TN25-5ms-80_2.TXT`（`2022/3/22`）、疑似 `S5N-5-8098_2.TXT`（中间字符被鼠标指针部分遮挡，`2022/3/22`）以及 `新建文本文档.txt`（`2023/5/9`）；实际导入的是修改时间为 `2023/5/23 22:17` 的 `1111.txt` 与 `111.txt`（视频未说明二者是否由前两个文件转换而来）。

#### 4.2 第二步：`Target Response`（设定目标曲线与有效优化频带）

- **界面控件**：
  - 顶部四个工具按钮：选择指针（箭头）、线段/直线工具、画笔工具（铅笔）、权重工具（红色 `W` 图标）。
  - 左侧两个竖直滑块：`Source Gain`、`Target Gain`。
  - 右上角：`Target From Filters...` 按钮、`Match Source Response` 复选框（本集未勾选）。
  - 图表区：上方主图左轴为 `Target dB`（`-20 ~ 20`）、右轴为 `Weight`（`0 ~ 2`）；绿色水平线为默认 `0 dB` 目标曲线（UP 主说明可拖动或添加节点自定义隆起/凹陷形状，本集保持平直 `0 dB`）；灰色阴影区为非作用频带，白色窗口为滤波器起作用频带；下方子图为 `Combined Target Response:`。
- **本集设定的有效优化频带**（由拖拽左右上方圆点得出，精确值见后续 `Design Settings` 界面）：
  - **`Woofer`**：`Low Cut = 691 Hz`、`High Cut = 2445 Hz`（UP 主口述约「六七百到两千四多」）。
  - **`Tweeter`**：`Low Cut = 2354 Hz`、`High Cut = 11150 Hz`（UP 主口述约「23 到 11K」）。
  - 两频段在 **`2354 ~ 2445 Hz`** 之间保留了少量重叠带，作为两分频交接区（`Combined Target Response` 图中可见两个绿色频带略微交叠）。

#### 4.3 第三步：`Design Settings`（自动生成均衡滤波器）

界面包含 `Show Advanced Settings..`、`# Filters`、`Low Cut`、`High Cut`、`Initialize Filters`、`Design Filters`、`Include Crossover In Equalized Curve`（未勾选）以及右下角 `Design All`。图中四条曲线含义如下：
- **蓝线 (`Source`)**：导入的原始单元频响曲线
- **绿线 (`Target`)**：设定的目标曲线与优化频带边界
- **紫线 (`Filter`)**：自动设计出的 EQ 滤波器总幅频响应
- **红线 (`Equalized`)**：原始频响叠加 EQ 后的均衡曲线

本集操作过程与关键对比：

| 通道 | 轮次 | `# Filters` | `Low Cut` / `High Cut` | 结果观察 |
| :--- | :---: | :---: | :---: | :--- |
| `Woofer` | 第 1 轮 | `5`（默认） | `691` / `2445` Hz | 点 `Design Filters` 后，`691 ~ 2445 Hz` 内红线已较平直贴合 `0 dB` 目标线；期间误点/查看了 `Initialize Filters`（弹出默认含 `90 Hz / Q=0.71 / Boost=0 / Gain=0 / Peaking Filter` 的 `Filter Initialization` 窗口） |
| `Woofer` | 第 2 轮 | `15` | `691` / `2445` Hz | 认为 5 个滤波器太少，改为 `15` 个重新点击 `Design Filters`；视觉上紫线/红线与 5 个滤波器版本差异很小 |
| `Tweeter` | 单轮 | `15` | `2354` / `11150` Hz | 直接将 `# Filters` 由 `5` 改为 `15` 并点击 `Design Filters`；**窗口标题栏短暂显示 `(未响应)`**，完成后 `2354 ~ 11150 Hz` 内红线基本贴合 `0 dB`（紫线在约 `2354 Hz` 处衰减约 `-3.8 dB`，在约 `10 kHz` 附近衰减约 `-3 dB`） |

#### 4.4 第四步：`Filters`（查看参数表与手动微调）

- **图表交互**：每段滤波器用带颜色的圆点与水平线段表示；UP 主说明**中间点**用于调节频率与增益（抬升/衰减），**两侧点**用于调节带宽（Q 值 / 影响范围）。
- **底部控制项**：左侧复选框含 `Show Crossover Effect`、`Overlay Source`、`Overlay Electro-Acoustic Response`、`Overlay Target`；右侧含 `Export Result` 按钮。
- **参数表列头**：`Filter` | `Frequency1` | `Q Factor` | `Boost` | `Gain` | `Type` | `View` | `Bypass` | `Color`（上方另有 `Add Filter` / `Remove Filter` 与坐标轴 `Frequency Min/Max`、`Magnitude Min/Max`）。

**画面实测 Woofer 滤波器参数对比**：

1. **5 个滤波器版本（`04:30` 左右完整可见第 1~5 行）**：

| Filter | Frequency1 (Hz) | Q Factor | Boost (dB) | Gain (dB) | Type |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 1（品红） | `691` | `1.78` | `1.71` | `0` | `Peaking Filter` |
| 2（橄榄） | `2287.9` | `4.41` | `2.69` | `0` | `Peaking Filter` |
| 3（黄） | `1482.6` | `2.03` | `-0.81` | `0` | `Peaking Filter` |
| 4（蓝） | `947.7` | `3.95` | `0.68` | `0` | `Peaking Filter` |
| 5（橙） | `1167.5` | `4.62` | `-0.45` | `0` | `Peaking Filter` |

2. **15 个滤波器版本底部（`05:45 ~ 06:05` 画面停留在 Woofer 第 10~15 行，第 10 行顶部被裁切，以下仅记录完整可见的第 11~15 行）**：

| Filter | Frequency1 (Hz) | Q Factor | Boost (dB) | Gain (dB) | Type |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 11（棕） | `1946.9` | `1.81` | `0` | `0` | `Peaking Filter` |
| 12（绿） | `2293` | `2.18` | `0.01` | `0` | `Peaking Filter` |
| 13（黄） | `1966.3` | `1.86` | `0.09` | `0` | `Peaking Filter` |
| 14（橙红） | `1970.5` | `1.92` | `-0.01` | `0` | `Peaking Filter` |
| 15（紫） | `1965.4` | `1.86` | `0` | `0` | `Peaking Filter` |

> **观察结论**：第 11~15 行 `Boost` 仅在 `-0.01 ~ +0.09 dB` 之间（多为 `0 dB`），实际几乎不起均衡作用，这与上一节 5 个与 15 个滤波器曲线肉眼几乎一致的结果相互印证。

#### 4.5 第五步：`Crossover`（两分频点与斜率设置）

两分频模式下仅启用 `Low` 与 `High`，`Mid` 未勾选（置灰，默认 `Low = 100` / `High = 10000` / `Gain = 0`）：

| 参数 | `Low`（低通） | `High`（高通） |
| :--- | :---: | :---: |
| `Enable` | 已勾选 | 已勾选 |
| `Corner Frequency`（初始） | `2445` Hz | `2354` Hz |
| `Corner Frequency`（演示修改后） | `2445` Hz | **`2407.8` Hz** |
| `Gain` | `0` | `0` |
| `Filter Type` | `Linkwitz-Riley 24` | `Linkwitz-Riley 24` |

> **口述与画面差异说明**：UP 主口述举例「可以手动输入一下 `2445`（以对齐低音分频点）」，说明手动输入比拖拽交点圆点更精确；实际画面中演示修改后的高音 `Corner Frequency` 停留在 **`2407.8` Hz**，随后未继续统一到 `2445` Hz。

#### 4.6 第六步：`Crossover Alignment`（相位、延时与增益对齐）

- **界面结构**：
  - 左上 `Alignment`：`Woofer` / `Tweeter` 切换标签、`Delay` 旋钮及输入框、`Gain` 旋钮及输入框、`Auto Align` 按钮。
  - 上方右侧两幅单路响应图：幅频（`dB` vs `Hz`）与相频（`Radians` vs `Hz`）。
  - 下方总合成图：`Magnitude`（红线总合成幅频）与 `Phase`（红线 `Woofer`、蓝线 `Tweeter` 相位对比，`Frequency: 20~20000 Hz`，`Range: -5~5 Radians`）。
- **演示测试**：
  1. 初始状态下 `Woofer` 处于 `Delay = 0`、`Gain = 0`；右上单路相频图在 `20 kHz` 处约为 `-5.6 Radians`；下方 `Magnitude` 在约 `700 Hz ~ 10 kHz` 内较为平直（约 `±1.5 dB` 以内起伏）。
  2. 手动将 `Woofer` 的 `Delay` 输入为 `2`：右上单路相频图在 `20 kHz` 处变为约 **`-11` Radians**（滞后约 `5.2 ~ 5.4 rad`），下方 `Phase` 对比图中红线整体下移（在 `~1 ~ 2 kHz` 交接区与蓝线交错形态变化）。
  3. 恢复为自动对齐结果（`Delay = 0, Gain = 0`），UP 主结论为「直接用自动的就可以」，如实听感觉不理想再结合声学位置手动微调。

> **关于 `Delay` 单位与口述的严谨说明**：界面未直接标注 `Delay` 数值单位；按当前 `fs = 48 kHz` 计算，`2` 个采样点在 `20 kHz` 处产生的额外相位滞后为 $2\pi \times 20000 \times (2 / 48000) \approx 5.24\text{ rad}$，与画面从 `-5.6` 变为约 `-11 rad`（差值约 `5.4 rad`）高度吻合，因此此处单位应为**采样点（Samples）**而非毫秒（ms）。另外，UP 主口述「让哪个 delay 延迟还是提高」，实际 `Delay` 只能做非负延迟补偿（让较近/较快的单元滞后），无法对单路做「负延迟提前」。

---

### 五、实用技巧、易错点与注意事项

1. **滤波器数量并非越多越好（`ADAU1701` 资源考量）**：
   - 本集把每路 `# Filters` 从 `5` 拉到 `15`（两路合计 30 节双二阶滤波器），不仅导致计算高音时窗口出现 `(未响应)`，而且从第 11~15 行参数可见其 `Boost` 仅 `0 ~ ±0.09 dB`，几乎无实际贡献。
   - 对 `ADAU1701`（`MaxParameter: 1024`, `MaxProgramMem: 1024`）这类入门级 DSP 芯片，建议先用 `5 ~ 8` 个滤波器观察 `Equalized` 曲线是否已足够平直，既节省 MIPS 与参数内存，也能避免无效的窄带尖峰。
2. **注意优化频带以外的响应走势**：
   - 最终总合成 `Magnitude` 在 `20 ~ 700 Hz` 处明显低频滚降（`100 Hz` 约 `-10 dB`、`20 Hz` 约 `-20 dB`），在 `10 ~ 20 kHz` 微微上扬至约 `+3 dB`。这与本集仅在 `691 ~ 2445 Hz` 与 `2354 ~ 11150 Hz` 设定目标带以及原始 txt 数据在 `10 kHz` 以上平直延拓有关。**实际箱体调音时**，应依据真实喇叭单元的可用下潜与高频范围（尤其是低音下限通常远低于 `691 Hz`！）合理设置 `Low Cut` 与 `High Cut`，不要盲目套用演示参数。
3. **高低音交叉点尽量精准匹配**：
   - 建议在 `Crossover` 页直接**手动输入**相同的 `Corner Frequency`（而非仅靠鼠标拖拽圆点），避免高低音分频点错开（如本集演示停留的 `2445 Hz` 与 `2407.8 Hz`）引入额外的衔接起伏。
4. **区分 `Source Response` 文件格式与导入模式**：
   - 默认单选框在 `Impulse Response`，导入文本频响曲线前务必先切到 `Frequency Response`，并确认文件符合 `ASCII MLSSA Response (*.txt)` 格式。
5. **警惕「仅完成内部设计」误区**：
   - 本集未演示后续工程完整链路：需在 `Schematic` 中将全频音频输入接到 `Auto EQ1` 左侧绿色引脚，将右侧两个蓝色输出引脚分别连至低音、高音 DAC/功放通道，执行编译下载（Link Compile Download）并配合测量麦克风复测合成频响与相位，确认无误后再定版。
6. **视频中存在的小笔误 / 命名规范提醒**：
   - 标题、PPT 及简介中的 `sigma studio` / `sigma DSP` 官方标准拼写为 **`SigmaStudio`** / **`SigmaDSP`**。
   - 音频口述中提到的「23 到 11K」实际为界面中的 **`2354 Hz` ~ `11150 Hz`**。

---

### 六、评论区补充信息

| 读者 | 提问 / 反馈 | UP 主回复与技术要点 |
| :--- | :--- | :--- |
| `Zayn-Lee`（1 赞） | 询问「这个输入端咋是只有一个点，输入不用分别对应高低音通道吗？」 | **UP 主回复**：「可以这样想一下，歌手张嘴输出的声音是一个声音，我们是人为的操作把它硬是分解成高音、中音、低音的。」<br>*（补充：`Automatic Speaker EQ` 单个模块对应**单声道**全频输入→高/低两路输出；若做立体声两分频，需为左、右声道各放一个模块分别处理。）* |
| `斯萨-凡`（1 赞） | 询问「运放做的低通滤波器，低音炮还是能隐约听到人声，咋回事呀？」 | **UP 主回复**：先确认截止频率设置；低通滤波器无法将带外信号完全归零属正常现象。若电路设计无误，想增强衰减只能通过**降低截止频率**或**增加滤波器阶数**两种方法。 |
| `空军大师ZC`（2 赞 / 1 赞） | 反馈跟着视频做出了车载 DSP 功放，并补充配置为「`ADAU1456` 6通道80W+2通道300W D类功放」。 | **注记**：ADI 主流 SigmaDSP 芯片型号中并无常见型号 `ADAU1456`，疑似评论者笔误（可能为 `ADAU1452`、`ADAU1466` 或 `ADAU1467` 等）。 |
| `思緒--`（2 赞） | 反馈去年看本系列视频完成毕业设计并致谢。 | UP 主鼓励交流。 |
| `梦想大修士`（1 赞） | 提议建群一起打板/开模做成品。 | UP 主表示暂没时间照顾群留言，未建群，有问题直接在评论区交流。 |


---

<a id="17_129_DSP内置GPIO硬件控制"></a>

## 使用DSP内置GPIO进行硬件控制—DIY音频功放（129）

> - **原视频链接**：[使用DSP内置GPIO进行硬件控制—DIY音频功放（129）](https://www.bilibili.com/video/BV1h1sFezEg7)（BV1h1sFezEg7）
> - **UP 主**：废土科学实验室（主讲：小梦老师）
> - **发布时间**：2024-08-24
> - **视频时长**：13:16（796 秒）
> - **系列期数**：自己动手 DIY 音频功放系列之（129）—— Sigma DSP（17）
> - **视频数据**：播放 1,890 / 点赞 44 / 投币 19 / 收藏 48 / 评论 34（截至抓取时）
> - **视频简介**：介绍不使用单片机，仅使用 Sigma DSP 内置 GPIO + 控件进行硬件控制。ADI 应用笔记：AN-951《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》。SigmaDSP 系列多款器件均内置通用输入/输出（GPIO）引脚，这些引脚可与外部硬件元件（如：LED、按钮或旋转编码器）连接。
> - **标签**：制作、DIY、音频、教程、硬件、功放、电子制作、音响、DSP、科技猎手2024第2季、赛博星人挑战赛

---

### 一、核心摘要

1. **免单片机实现功放硬件控制**：对于常规的音量调节、静音、EQ/滤波器切换、多路选择、LED 指示等非复杂逻辑需求，无需外接 MCU，仅依靠 SigmaDSP 内置的 GPIO 引脚配合 SigmaStudio 图形化控件即可完成。
2. **两大核心控件分类**：SigmaStudio 中主要使用 `IO → GPIO`（通用输入/输出、辅助 ADC 输入、`Interface Read/Write` 状态读写）和 `GPIO Conditioning`（按键消抖与逻辑、音量控制、旋转编码器等调理模块）两大类控件。
3. **官方权威参考文档 AN-951**：本集重点推荐 ADI 官方应用笔记 **AN-951**（《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》），涵盖瞬时按钮、单极开关、旋转编码器、电位器、LED 等硬件接口接法及 8 个经典软件示例。
4. **实操简化方案（`Rotary Volume`）**：以 ADAU1701 为例，AN-951 中的旧式旋转编码器音量控制需要 `RotEnc` + `UpDownLUT` + `SW vol` 三个模块串联；而在新版 SigmaStudio 中可直接使用集成的 `Rotary Volume` 单模块，内置查找表与 `SW Slew Rate` 平滑速率设置，连线更简洁。
5. **关键工程注意事项**：实操中 `Table Editor` 数值代表**线性增益倍数**而非直接的刻度或 dB 数（演示值 `9.0 / 9.5 / 10` 仅作操作展示）；且 `Interface Read/Write` 若要实现**断电记忆**，必须配合 ADAU1701 的外部 Self-Boot EEPROM 与 Writeback（WB）硬件机制。

---

### 二、视频时间线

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

### 三、背景与选型思路：何时无需单片机

本集源于 UP 主对评论区读者提问的反思：此前有读者询问“如何用单片机控制 SigmaStudio 中的 EQ 调节”，UP 主给出方案后担心造成误导——读者可能误以为**必须**加一块 MCU 才能脱离 PC 调试软件去控制功放。

- **无需单片机的场景（纯 DSP 内置 GPIO + 控件）**：
  - 旋钮/编码器/按键调节音量、静音
  - 模拟电位器（通过辅助 ADC）控制音量、高低音或振荡器/多路复用器
  - 按键切换预设 EQ / 滤波器组或多路输入/输出通道
  - 驱动外部 LED 做状态指示或闪烁
- **需要单片机的场景**：
  - 控制逻辑非常复杂（如多级菜单、OLED/LCD 屏幕显示、红外遥控解码、与蓝牙/Wi-Fi 协议栈深度联动、复杂上位机通信等）

---

### 四、SigmaStudio 内置 GPIO 控件体系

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

#### `IO → GPIO` 核心控件说明

| 分类 | 控件名称 | 作用说明 | 典型外设 |
| :--- | :--- | :--- | :--- |
| Input | `General Purpose Input` | 将芯片 `MPx` 数字输入电平送入算法流 | 机械按键、单极开关、旋转编码器 A/B 相 |
| Input | `Interface Read` | 从芯片内部 `Interface Register`（如 `INTFACE_0`）读出已保存的控制状态/档位索引 | 配合 `Rotary Volume` / `UpDownLUT` 使用 |
| Input | `Auxiliary ADC Input` | 读取芯片复用引脚的辅助 ADC 模拟电压（UP 主口述简称“AD”） | 线性/模拟电位器 |
| Output | `General Purpose Output` | 将算法流逻辑电平输出至 `MPx` 引脚 | 状态指示 LED 等外部电路 |
| Output | `Interface Write` | 将当前档位索引/控制值写入 `Interface Register`（如 `INTFACE_0`） | 配合 `Interface Read` 与自启动回写使用 |

> **关于 `Interface Read/Write` 掉电记忆的补充说明**：UP 主口述时将其简化表述为“把音量数值存在芯片里，下次开机再读出来”。在工程实现上，`Interface Register` 本身属于芯片内部的易失寄存器；在 ADAU1701 上若要实现**断电不丢失、下次上电自动恢复**，需要配合外部 **Self-Boot EEPROM** 以及 **Writeback（回写）硬件机制**（利用第 20 脚 `ADDR1/CDATA/WB` 在掉电检测触发时将 `Interface Register` 内容回写到 EEPROM，上电自启动后再加载）。若仅连线这两个模块而无 EEPROM 回写硬件，则只在通电运行期间维持寄存器值。

---

### 五、ADAU1701 内置 GPIO 引脚与寄存器配置

本集课件及实操演示均以 **ADAU1701**（`Type: DSPSigma100`，48 引脚 LQFP 封装，顶部视图）为例，其内置 **12 个多功能通用引脚（`MP0` ~ `MP11`）**。

#### ADAU1701 的 `MP0` ~ `MP11` 引脚分布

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

#### `Hardware Configuration → IC 1 - 170x\140x Register Control` 配置要点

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

### 六、ADI 官方应用笔记 AN-951 导读与示例对比

#### 6.1 AN-951 基本信息与完整目录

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

#### 6.2 AN-951 经典示例：旋转编码器音量控制（三模块架构）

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

#### 6.3 经典示例 vs 新版 `Rotary Volume` 实操对比

| 对比维度 | AN-951 旧示例 | 本集实操方案 |
| :--- | :--- | :--- |
| 核心模块数量 | 3 个（`RotEnc 1` + `UpDownLUT 1` + `SW vol 1`） | **1 个**（`Rotary Volume` / `RotVol1`） |
| 控件路径 | 编码器、查表计数、外部音量分开拖入 | `GPIO Conditioning → Volume Control → Rotary → Rotary Volume` |
| 查找表 (`Table`) | 位于 `UpDownLUT 1` 中（默认 `33` 项） | 直接内置于 `Rotary Volume` 中（默认 `33` 项） |
| 平滑速率 (`SW Slew Rate`) | 位于 `SW vol 1` 中（`12`） | 直接内置于 `Rotary Volume` 中（`12`） |
| 演示音频声道 | 1 路输入（通道 `1`）→ 2 路输出（`DAC0`、`DAC1`） | 1 路输入（通道 `0`）→ 1 路输出（`DAC0`） |

---

### 七、SigmaStudio 实操：`Rotary Volume` 音量控制搭建

#### 7.1 搭建步骤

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

#### 7.2 工程资源面板参考（`Resources` - `IC 1`）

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

### 八、实用技巧、易错点与勘误说明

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

### 九、评论区补充信息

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


---

<a id="18_130_单片机控制SigmaStudio程序"></a>

## 使用单片机控制 SigmaStudio 程序（DIY 音频功放系列第 130 期）

> - **原视频**：[使用单片机控制Sigma Studio程序—DIY音频功放系列之（130）](https://www.bilibili.com/video/BV1EZw6eVEsp)（BV1EZw6eVEsp）
> - **UP 主**：废土科学实验室（小梦老师）
> - **发布时间**：2025-01-19
> - **时长**：08:05（485 秒）
> - **系列期数**：DIY 音频功放系列之（130） / ADI SigmaDSP 系列第 18 期（合集收官篇）
> - **视频简介**：回复网友问题，当 Sigma DSP 内置 GPIO 不能满足设计需求，需要用到单片机控制设备交互逻辑时的一些思路。
> - **标签**：科技猎手、单片机、DIY、音频、功放、电子制作、DSP、数字功放、2024科技年度盘点
> - **互动数据**：播放 1563 · 点赞 33 · 投币 17 · 收藏 24 · 转发 8 · 评论 20 · 弹幕 0（截至素材抓取时）

---

### 一、核心摘要

1. **承接上期并明确边界**：本集为系列收官篇，用于回复网友在[第 129 期](https://www.bilibili.com/video/BV1h1sFezEg7/)（使用 DSP 内置 GPIO 进行硬件控制）下的提问。当交互逻辑复杂、SigmaDSP 内置 GPIO 不足以满足需求时，才需要引入外部单片机（MCU）；**本集仅讲解整体实现思路，不涉及具体 MCU 驱动代码与 I2C 底层时序编程**，建议有一定嵌入式开发经验的工程师实施。
2. **核心替换思路——I2C 直连替代 USBi**：调试阶段是 `PC → USBi → ADAU1701`；脱机运行阶段直接去掉 PC 与 USBi，改由外部单片机作为 I2C 主机，通过 I2C 总线向 ADAU1701（默认地址 `0x68`，8 位写地址）写入相同格式的参数与指令。
3. **借助 SigmaStudio `Capture` 窗口抓取指令**：在 SigmaStudio 顶部工具栏打开 `Capture Window`，实时操作界面中的音量滑块、静音按钮或 EQ 滑块，即可捕获 USBi 与 ADAU1701 之间的写操作记录（`Mode`、`Cell Name`、`Parameter Name`、`Address`、`Value`、`Data`、`Bytes`）。
4. **区分 `Block Write` 与 `Safeload Write`**：普通单参数调节（如 `Single 1` 音量、`Mute1` 静音）产生单条 4 字节 `Block Write`；而滤波器/均衡器（如 `Mid EQ1`）一次需要更新一组 5 个系数，SigmaStudio 会自动采用 **`Safeload Write`**（安全加载写）以避免参数更新不同步引发爆音或滤波器发散，开发时需查阅芯片数据手册了解其硬件机制。
5. **通过 `Sequence` 面板导出 `.h` 头文件**：展开 `Capture` 窗口右侧的 `<<` 按钮打开 `Sequence` 面板，将所需指令拖入 `Mode 0`，点击 `Export Sequence Data...` 即可另存为 `C source files (*.h)`，在单片机工程中通过 `#include` 引入使用。

---

### 二、视频时间线

| 时间段 | 章节 | 主要内容 |
| :--- | :--- | :--- |
| 00:00 – 00:26 | 开场与期数说明 | 介绍本期为 DIY 音频功放系列第 130 期、SigmaDSP 系列第 18 集，主题为用单片机控制 SigmaStudio 程序 |
| 00:26 – 02:04 | 本次主要内容与适用人群 | 说明缘起于回复网友对第 129 期的留言；强调本集仅提供思路和解决办法，不涉及具体 I2C 通信与端口编程；建议非嵌入式领域爱好者慎入 |
| 02:04 – 03:13 | 问题描述 | 展示 2 进 2 出示例工程，明确目标：脱离电脑后，用功放硬件按键/旋钮实现对音量、EQ、静音等模块的实时控制 |
| 03:13 – 04:08 | 回顾 AN-951 应用笔记 | 展示 ADI 应用笔记 `AN-951` 封面、目录及旋转编码器示例，回顾第 129 期免 MCU 的 GPIO 控制方案，引出逻辑复杂时的 MCU 方案 |
| 04:08 – 05:10 | I2C 通信替换思路 | 在 `Hardware Configuration` 示意图上演示：移除 PC 和 USBi 仿真器，改由单片机通过 I2C 总线直接控制 `ADAU1701` |
| 05:10 – 06:42 | SigmaStudio `Capture` 抓包 | 切换到 SigmaStudio 实操，打开 `Capture Window`，先后拖动 `Single 1_2`、`Single 1` 滑块及点击 `Mute1`，演示捕获到的 4 字节 `Block Write` 数据 |
| 06:42 – 07:13 | EQ 调节与 `Safeload Write` | 拖动 `Mid EQ1` 滑块，捕获 5 条绿色 `Safeload Write` 指令；提示查阅 SigmaDSP 数据手册了解 `Safeload Write` |
| 07:13 – 07:45 | 导出 `.h` 头文件 | 展开 `Capture` 右侧 `<<` 面板，将记录拖入 `Mode 0`，点击 `Export Sequence Data...` 另存为 `*.h` 文件供工程 `#include` 调用 |
| 07:45 – 08:05 | 收官致谢 | 结束本期内容并致谢观众关注废土科学实验室 |

---

### 三、问题背景：示例工程与 AN-951 回顾

#### 3.1 示例工程信号流（`Design 1.dspproj`，48 kHz）

UP 主在 SigmaStudio 中搭建了一个简洁的 2 输入、2 输出 ADAU1701 工程作为演示对象（实际工程可以更复杂）：

```mermaid
flowchart LR
    IN["Input1 (通道 0 / 1)"]
    V1["Single 1 (左声道音量)"]
    V2["Single 1_2 (右声道音量)"]
    EQ["Mid EQ1 (1000 Hz 中频均衡)"]
    M1["Mute1 (左声道静音)"]
    M2["Mute2 (右声道静音)"]
    O1["Output1 (DAC0)"]
    O2["Output2 (DAC1)"]

    IN -->|"Ch 0"| V1 --> EQ
    IN -->|"Ch 1"| V2 --> EQ
    EQ --> M1 --> O1
    EQ --> M2 --> O2
```

- **核心诉求**：把程序下载进 DSP 后，在电脑上拖动滑块、点击静音按钮即可实时改变效果；但成品功放不可能每次都连着电脑调音，需要**通过机身硬件按钮/交互元件实现同样效果**。

#### 3.2 内置 GPIO 方案回顾（ADI 应用笔记 AN-951）

在上一期（第 129 期，[BV1h1sFezEg7](https://www.bilibili.com/video/BV1h1sFezEg7/)）中，UP 主基于 ADI 官方应用笔记 **`AN-951`《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》** 演示了免单片机方案：

- **文档核心说明**（视频 03:20 画面）：SigmaDSP 系列多款器件均内置通用输入/输出（GPIO）引脚，可与外部 LED、按钮或旋转编码器连接；在 SigmaStudio 内即可分配 GPIO 引脚，使其控制音频信号处理程序或受程序控制。
- **AN-951 目录概览**（视频 03:40 画面）：
  - **硬件接口（第 3 页）**：瞬时按钮输入、单极开关输入、旋转编码器输入、电位器输入、LED 输出。
  - **在 SigmaStudio 项目中使用 GPIO（第 4 页）**：在 SigmaStudio 寄存器窗口中设置 GPIO 引脚。
  - **软件中 GPIO 的示例（第 8~14 页）**：按钮音量控制（音量增大/减小/静音，p.8）、旋转编码器音量控制（p.10）、按钮控制的多路输出选择器（p.11）、按钮控制的滤波器（p.12）、辅助 ADC 音量控制（p.13）、辅助 ADC 电压控制振荡器（p.13）、辅助 ADC 转换多路复用器（p.14）、闪烁 LED（p.14）。
- **画面展示的示例模块**：`GPIO_0 (GPI1)` / `GPIO_1 (GPI2)`（Purpose Input）→ `RotEnc 1`（`20`）+ `Interface Read1 (INTFACE_0)` → `UpDownLUT 1`（`Up/Down Control w/ Lookup Table`，`33`）+ `Interface Write1 (INTFACE_0)` → `Input1` → `SW vol 1`（`Single slew ext vol`，`SW Slew Rate 12`）→ `Output1 (DAC0)` / `Output2 (DAC1)`。

#### 3.3 何时从内置 GPIO 切换到外部单片机？

| 对比维度 | SigmaDSP 内置 GPIO 方案（第 129 期） | 外部单片机（MCU）I2C 控制方案（第 130 期） |
| :--- | :--- | :--- |
| 适用场景 | 简单的音量加减、静音、电位器调节、少量模式切换 | 多菜单屏幕显示、红外/遥控、蓝牙/Wi-Fi 联动、复杂按键状态机与多参数预设 |
| 开发难度 | 低（纯图形化连线，无需写代码） | 较高（需熟悉 MCU 开发、I2C 时序、定点数格式与 Safeload 机制） |
| 硬件成本 | 最低（复用 DSP 引脚） | 增加一颗 MCU（如 STM32、ESP32 等）及外围电路 |
| 推荐人群 | 音频 DIY 爱好者、常规功放制作 | 有嵌入式开发经验的电子工程师 |

---

### 四、核心思路：用单片机 I2C 通信替代 USBi

视频 04:00 ~ 05:10 以 SigmaStudio `Hardware Configuration` 界面为例，直观说明了架构替换关系：

```mermaid
flowchart LR
    subgraph Debug["调试阶段（PC + USBi）"]
        PC["PC（SigmaStudio）"] -->|"USB"| USBI["USBi（USB Interface）"]
        USBI -->|"I2C 0x68 (104)"| DSP1["ADAU1701（IC 1）"]
        USBI -->|"I2C 0xA0 (160)"| EEP1["E2Prom（IC 2）"]
    end

    subgraph Release["脱机成品阶段（外部 MCU）"]
        MCU["外部单片机（MCU）"] -->|"I2C 主机写操作"| DSP2["ADAU1701（IC 1，默认 0x68）"]
        DSP2 -.->|"自启动读取（或由 MCU 引导）"| EEP2["E2Prom（IC 2，默认 0xA0）"]
    end
```

- **画面硬件配置核对**（`Hardware Configuration` 标签页）：
  - 工程文件：`C:\Users\qq\Desktop\Design 1.dspproj`
  - 采样率：`48 kHz`
  - `USBi`（`USB Interface`）挂载两个设备：
    - **`ADAU1701`（IC 1）**：`I2C 0x68 (104)`（8 位 I2C 写地址；对应 7 位从机地址为 `0x34`）
    - **`E2Prom`（IC 2）**：`I2C 0xA0 (160)`（8 位 I2C 写地址；对应 7 位从机地址为 `0x50`）
  - 底部子标签：`Config` | `IC 1 - 170x\140x Register Control` | `IC 2 - WinE2PromLoader`
- **关键原理**：电脑端拖动滑块时，SigmaStudio 只是将计算好的参数值通过 USBi 转成 I2C 写指令发给 `ADAU1701`。成品中只要**去掉 PC 与 USBi，由单片机在相同的 I2C 总线上向 `ADAU1701` 发送相同地址、相同字节的数据**，即可获得完全一致的实时控制效果。

---

### 五、SigmaStudio 抓包与导出操作详解

#### 5.1 开启 `Capture` 窗口

- 在 SigmaStudio 顶部工具栏（`Help` 菜单正下方左侧区域）点击 **`Capture Window`** 图标，底部即弹出 `Capture` 捕获面板（包含 `Output`、`IC 1: Params`、`IC 2: Params` 等标签页）。
- **列字段说明**：
  - `Mode`：写入模式（`Block Write` / `Safeload Write`）
  - `Time`：操作发生时间戳（精确到毫秒）
  - `Cell Name`：原理图模块名（如 `Single 1`、`Single 1_2`、`Mute1`、`Mid EQ1`）
  - `Parameter Name`：内部算法参数名
  - `Address`：参数在 DSP 参数 RAM（Parameter RAM）中的寄存器/内存地址
  - `Value`：浮点十进制数值（如线性增益、滤波器系数）
  - `Data`：转换后的 4 字节十六进制传输数据（ADAU1701 为 5.23 定点格式，高位补 0 对齐至 32 位）
  - `Bytes`：数据字节数（本例均为 `4`）

> [!IMPORTANT]
> **演示画面勘误提醒（Address 显示 `0x0000` 问题）**：
> 本视频演示时，虽然 `Hardware Configuration` 里 `USB` 状态条显示绿色，但软件右下角始终处于 **`Design Mode`**，UP 主**未执行 `Link Compile Download`（编译并下载）**。因此在整个抓包演示过程中，`Capture` 窗口里的 `Address` 列全部显示为 `0x0000`（`Sequence` 面板中为 `0`）。实际开发时**必须先点击 `Link Compile Download` 完成编译下载、让板子正常运行**，捕获窗口才会显示每个参数真实有效的 RAM 地址！这恰好也是评论区读者遇到的问题（见第八节）。

#### 5.2 `Block Write` 抓包实测（音量与静音）

以下数据严格抄录自视频 05:42（`Single 1_2`）、06:08（`Mute1` 静音）与 06:35（`Single 1`、`Mute1` 恢复）：

| Mode | Time | Cell Name | Parameter Name | Address（未编译） | Value | Data（4 Bytes） | Bytes | 含义核验（5.23 定点数） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Block Write` | `18:01:17 - 446ms` | `Single 1_2` | `Gain1940AlgNS2` | `0x0000` | `0.79432...` | `0x00, 0x65, 0xAC, 0x8C` | `4` | 约 `-2 dB` 线性增益 |
| `Block Write` | `18:01:17 - 549ms` | `Single 1_2` | `Gain1940AlgNS2` | `0x0000` | `0.63095...` | `0x00, 0x50, 0xC3, 0x36` | `4` | 约 `-4 dB` 线性增益 |
| `Block Write` | `18:01:17 - 597ms` | `Single 1_2` | `Gain1940AlgNS2` | `0x0000` | `0.50118...` | `0x00, 0x40, 0x26, 0xE7` | `4` | 约 `-6 dB` 线性增益 |
| `Block Write` | `18:01:17 - 693ms` | `Single 1_2` | `Gain1940AlgNS2` | `0x0000` | `0.39810...` | `0x00, 0x32, 0xF5, 0x2D` | `4` | 约 `-8 dB` 线性增益 |
| `Block Write` | `18:02:08 - 221ms` | `Single 1` | `Gain1940AlgNS1` | `0x0000` | `0.63095...` | `0x00, 0x50, 0xC3, 0x36` | `4` | 约 `-4 dB` 线性增益 |
| `Block Write` | `18:02:08 - 230ms` | `Single 1` | `Gain1940AlgNS1` | `0x0000` | `0.79432...` | `0x00, 0x65, 0xAC, 0x8C` | `4` | 约 `-2 dB` 线性增益 |
| `Block Write` | `18:02:08 - 253ms` | `Single 1` | `Gain1940AlgNS1` | `0x0000` | `1` | `0x00, 0x80, 0x00, 0x00` | `4` | `0 dB`（全开） |
| `Block Write` | `18:02:09 - 790ms` | `Mute1` | `MuteNoSlewAlg...` | `0x0000` | `0` | `0x00, 0x00, 0x00, 0x00` | `4` | 静音（勾选） |
| `Block Write` | `18:02:10 - 685ms` | `Mute1` | `MuteNoSlewAlg...` | `0x0000` | `1` | `0x00, 0x80, 0x00, 0x00` | `4` | 取消静音（放行） |

#### 5.3 `Safeload Write` 抓包实测（`Mid EQ1`）

拖动 `Mid EQ1` 滑块后，一次写入 5 条绿色 **`Safeload Write`** 记录（视频 07:12 画面 `f_432s` / `f_440s`）：

| Mode | Time | Cell Name | Parameter Name | Address（未编译） | Value | Data（4 Bytes） | Bytes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Safeload Write` | `18:02:28 - 787ms` | `Mid EQ1` | `EQ1940DualS1...` | `0x0000` | `1.00510...` | `0x00, 0x80, 0xA7, 0x66` | `4` |
| `Safeload Write` | `18:02:28 - 788ms` | `Mid EQ1` | `EQ1940DualS1...` | `0x0000` | `-1.8998...` | `0xFF, 0x0C, 0xD1, 0x02` | `4` |
| `Safeload Write` | `18:02:28 - 788ms` | `Mid EQ1` | `EQ1940DualS1...` | `0x0000` | `0.911157011985779`\* | `0x00, 0x74, 0xA0, 0xCB` | `4` |
| `Safeload Write` | `18:02:28 - 788ms` | `Mid EQ1` | `EQ1940DualS1...` | `0x0000` | `1.89987...` | `0x00, 0xF3, 0x2E, 0xFE` | `4` |
| `Safeload Write` | `18:02:28 - 789ms` | `Mid EQ1` | `EQ1940DualS1...` | `0x0000` | `-0.9162...` | `0xFF, 0x8A, 0xB7, 0xD0` | `4` |

*\* 注：第 3 行 `Value` 完整值来自视频中鼠标悬停弹出的 Tooltip；其余 4 行仅显示截断值。*

- **技术原理补充说明**（非视频口述，依据数据验算与 ADAU1701 手册常规常识）：
  - 这 5 个字节组严格对应一个二阶 IIR（Biquad）滤波器的 5 个 5.23 有符号定点数系数（其中基数 $2^{23} = 8388608 = \text{0x00800000}$，如 `0x0074A0CB / 8388608 = 0.9111570119857788`，与悬停提示完全吻合）。
  - 单纯用普通 `Block Write` 逐个写 5 个滤波器系数时，如果写到一半刚好碰上 DSP 音频采样中断，就会用「新旧混合系数」计算滤波，轻则产生噼啪爆音（Click/Pop），重则导致滤波器极点溢出、自激啸叫。因此 SigmaDSP 在硬件上专门提供 **`Safeload` 寄存器组（数据寄存器 + 地址寄存器 + 控制触发位）**：MCU 先把最多 5 组「地址 + 5 字节/4 字节数据」填入 Safeload 缓冲寄存器，再置位触发标志，DSP 会在**下一音频帧边界的空闲周期一次性原子搬运**进参数 RAM，实现无爆音平滑更新。

#### 5.4 通过 `Sequence` 面板导出 C 头文件（`*.h`）

视频 07:23 ~ 07:44 演示了批量导出方法：

1. 点击 `Capture` 窗口最右侧的 **`<<`** 展开按钮，打开隐藏的 `Sequence` 子窗口（默认分组名为 **`Mode 0`**）。
2. 在左侧 `Capture` 列表中选中需要的记录，直接拖拽到右侧 `Mode 0` 列表中（视频演示时 `Mode 0` 内原有 3 条早先记录 `0xFF,0x0D,0x2C,0x78`、`0x00,0x74,0xA9,0x1C`、`0x00,0xF2,0xD3,0x88`，拖入左侧选中的 2 行 `Mid EQ1` 记录后凑成 5 行）。
3. 点击 `Sequence` 面板工具栏从左数第 4 个图标（带铅笔的软盘图标，悬停提示为 **`Export Sequence Data...`**）。
   - *界面细节勘误*：视频 07:34 鼠标经过左侧第 3 个软盘图标时，SigmaStudio 界面自带提示写作 `Save Sequnce File...`（软件自身拼写少了一个字母 `e`，实际应为 `Save Sequence File...`）。
4. 在弹出的 Windows「另存为」对话框中，默认保存类型为 **`C source files (*.h)`**，输入文件名保存即可。
5. 在单片机 C/C++ 工程中直接 `#include` 该 `.h` 文件，按对应通信格式发送其中的地址与数据即可。

---

### 六、从抓包到单片机落地的工程思路（补充参考）

视频本身只讲到导出 `.h` 文件为止；为方便后续实际开发，下面整理一条常规的 ADAU1701 + MCU 落地路线（供交叉参考，具体寄存器地址与时序请以 ADI `ADAU1701` 官方 Datasheet 为准）：

```mermaid
flowchart TD
    A["1. SigmaStudio 搭建工程并硬件连线"] --> B["2. 点击 Link Compile Download（确保处于 Active 状态）"]
    B --> C["3. 导出工程初始化文件（Export System Files）"]
    B --> D["4. Capture 窗口抓包（获得真实 Address 与 Data）"]
    D --> E["5. 音量 / 静音：普通 Block Write"]
    D --> F["6. EQ / 滤波器：按手册使用 Safeload Write"]
    E --> G["7. MCU 初始化时写入固件，运行时响应按键/旋钮写参数"]
    F --> G
    C --> G
```

- **动态参数 vs. 固定预设**：
  - 如果是**固定预设**（如「人声 / 摇滚 / 低音增强」切换、静音开关、几档固定音量），可以直接导出 `.h` 查表发送。
  - 如果是**连续可调**（如旋钮平滑调音量或手机 APP 任意调 EQ），则需要按 SigmaStudio 的 5.23 定点换算公式（音量：$\text{linear} = 10^{\text{dB}/20}$；EQ：Biquad 双二阶系数计算）在 MCU 端实时计算 4 字节数据并下发。

---

### 七、实用技巧、易错点与勘误汇总

| 类别 | 现象 / 易错点 | 说明与解决建议 |
| :--- | :--- | :--- |
| **抓包地址为 `0x0000`** | 视频及评论区均有遇到 `Address` 全为 `0x0000` | 视频画面右下角处于 `Design Mode`，未执行编译下载。必须先连接好硬件并点击 **`Link Compile Download`** 让 DSP 运行，再拖动控件抓包才能拿到真实参数 RAM 地址 |
| **直接写 EQ 出现爆音** | 对 `Mid EQ1` 等多系数模块使用普通 `Block Write` | 务必遵循 `Capture` 窗口显示的 **`Safeload Write`** 模式，查阅 ADAU1701 数据手册实现 Safeload 原子写入 |
| **软件导出格式与拼写** | 工具栏第 3 个图标提示 `Save Sequnce File...` | 这是 SigmaStudio 自带拼写瑕疵（少 `e`，应为 `Sequence`）；要导出 C 头文件需点第 4 个图标 **`Export Sequence Data...`**，保存类型为 `C source files (*.h)` |
| **Sequence 拖拽误混数据** | 视频 07:32 左右拖拽后右侧含 5 条不同时间点的 `Mid EQ1` 数据 | 拖入新记录前建议先清空 `Mode 0` 或新建 Mode，避免新旧两次 EQ 操作的系数混在一起 |
| **I2C 地址位宽差异** | `Hardware Configuration` 显示 `0x68 (104)` 和 `0xA0 (160)` | 这是包含读写位的 **8 位地址**；若使用 STM32/ESP32 等需填写 **7 位地址** 的 I2C 库，应右移 1 位（`ADAU1701` 为 `0x34`，`E2Prom` 为 `0x50`） |
| **不建议零基础硬啃** | UP 主多次提醒「不推荐非相关领域朋友去搞」 | 若仅需简单的音量、高中低音调节与按键切换，优先参考[第 129 期](https://www.bilibili.com/video/BV1h1sFezEg7/)使用 DSP 内置 GPIO 与 AUX_ADC，省时省力 |

---

### 八、评论区补充信息

1. **抓包地址全为 `0x0000` 的问题（高价值勘误）**
   - **宇儿他爸比**：「请问up老师，视频中几个功能抓取下来的地址全是0x0000，就没法下一步了哇」
   - **废土科学实验室（回复）**：「硬件连接好了吗？要正常让板子跑起来哈」
   - *补充说明*：正如第五节提示，视频自身演示画面也处于未编译下载的 `Design Mode`，因此出现了全 `0x0000`；先执行 `Link Compile Download` 即可解决。
2. **单片机读取 `ADC0/ADC1` 数值不固定的疑问**
   - **阿铴**：「up可以问下怎么通过单片机读芯片的adc0和adc1的adc采集嘛」……追问：「主要是那两个ADC0和ADC1不是采集音频的嘛，辅助ADC0~3才是采集电平的。我试过给固定1KHZ，用SigmaStudio自带的回读模块读取的数据也不是固定值，但是电平是固定值，就很奇怪。」
   - **废土科学实验室（回复）**：「给AD的管脚上一个固定电平，对照测试一下就行」
   - *技术补注*：`ADC0/ADC1` 是交流音频采样通道，输入 1 kHz 正弦波时瞬时采样值一直在正负之间周期变化，因此直接接回读模块读到的不是定值；若要获取稳定音量电平，应先经过 Envelope / RMS 检测模块再回读；若要读取电位器直流电压，则应使用 `AUX_ADC0~3`。
3. **跨集指引：如何外挂高中低与总音量电位器**
   - **小龙龙科技**：「如何外挂高中低总电位器」
   - **废土科学实验室（回复）**：「这个是视频（130）期，你可以看前一个视频（129）讲了一个实现方法，这是链接：【使用DSP内置GPIO进行硬件控制—DIY音频功放（129）】 `https://www.bilibili.com/video/BV1h1sFezEg7/`」
4. **实际应用灵感（ESP32-S3 控制 ADAU1701）**
   - **sprlightning**：「感谢UP，目前正有这个想法，使用esp32s3控制adau1701实现设备自身的eq调节，能边听边调节，会很方便」
5. **待探讨的读者提问（暂无 UP 主回复）**
   - **月亮很圆一合唱过蜉蝣**：「小梦老师，我想通过单片机获取到音频数据，应该怎么做哇，以ADI的D板为例」「可以通过单片机和DSP芯片或者A2B收发器芯片直接收发音频数据吗」
6. **答疑渠道说明**
   - **废土科学实验室**回复网友确认**暂无粉丝群**，有任何问题可直接在视频评论区留言。
