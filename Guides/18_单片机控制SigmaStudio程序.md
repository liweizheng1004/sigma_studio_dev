# 使用单片机控制 SigmaStudio 程序（DIY 音频功放系列第 130 期）

> - **原视频**：[使用单片机控制Sigma Studio程序—DIY音频功放系列之（130）](https://www.bilibili.com/video/BV1EZw6eVEsp)（BV1EZw6eVEsp）
> - **UP 主**：废土科学实验室（小梦老师）
> - **发布时间**：2025-01-19
> - **时长**：08:05（485 秒）
> - **系列期数**：DIY 音频功放系列之（130） / ADI SigmaDSP 系列第 18 期（合集收官篇）
> - **视频简介**：回复网友问题，当 Sigma DSP 内置 GPIO 不能满足设计需求，需要用到单片机控制设备交互逻辑时的一些思路。
> - **标签**：科技猎手、单片机、DIY、音频、功放、电子制作、DSP、数字功放、2024科技年度盘点
> - **互动数据**：播放 1563 · 点赞 33 · 投币 17 · 收藏 24 · 转发 8 · 评论 20 · 弹幕 0（截至素材抓取时）

---

## 一、核心摘要

1. **承接上期并明确边界**：本集为系列收官篇，用于回复网友在[第 129 期](https://www.bilibili.com/video/BV1h1sFezEg7/)（使用 DSP 内置 GPIO 进行硬件控制）下的提问。当交互逻辑复杂、SigmaDSP 内置 GPIO 不足以满足需求时，才需要引入外部单片机（MCU）；**本集仅讲解整体实现思路，不涉及具体 MCU 驱动代码与 I2C 底层时序编程**，建议有一定嵌入式开发经验的工程师实施。
2. **核心替换思路——I2C 直连替代 USBi**：调试阶段是 `PC → USBi → ADAU1701`；脱机运行阶段直接去掉 PC 与 USBi，改由外部单片机作为 I2C 主机，通过 I2C 总线向 ADAU1701（默认地址 `0x68`，8 位写地址）写入相同格式的参数与指令。
3. **借助 SigmaStudio `Capture` 窗口抓取指令**：在 SigmaStudio 顶部工具栏打开 `Capture Window`，实时操作界面中的音量滑块、静音按钮或 EQ 滑块，即可捕获 USBi 与 ADAU1701 之间的写操作记录（`Mode`、`Cell Name`、`Parameter Name`、`Address`、`Value`、`Data`、`Bytes`）。
4. **区分 `Block Write` 与 `Safeload Write`**：普通单参数调节（如 `Single 1` 音量、`Mute1` 静音）产生单条 4 字节 `Block Write`；而滤波器/均衡器（如 `Mid EQ1`）一次需要更新一组 5 个系数，SigmaStudio 会自动采用 **`Safeload Write`**（安全加载写）以避免参数更新不同步引发爆音或滤波器发散，开发时需查阅芯片数据手册了解其硬件机制。
5. **通过 `Sequence` 面板导出 `.h` 头文件**：展开 `Capture` 窗口右侧的 `<<` 按钮打开 `Sequence` 面板，将所需指令拖入 `Mode 0`，点击 `Export Sequence Data...` 即可另存为 `C source files (*.h)`，在单片机工程中通过 `#include` 引入使用。

---

## 二、视频时间线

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

## 三、问题背景：示例工程与 AN-951 回顾

### 3.1 示例工程信号流（`Design 1.dspproj`，48 kHz）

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

### 3.2 内置 GPIO 方案回顾（ADI 应用笔记 AN-951）

在上一期（第 129 期，[BV1h1sFezEg7](https://www.bilibili.com/video/BV1h1sFezEg7/)）中，UP 主基于 ADI 官方应用笔记 **`AN-951`《使用 SigmaDSP 内置 GPIO 引脚进行硬件控制》** 演示了免单片机方案：

- **文档核心说明**（视频 03:20 画面）：SigmaDSP 系列多款器件均内置通用输入/输出（GPIO）引脚，可与外部 LED、按钮或旋转编码器连接；在 SigmaStudio 内即可分配 GPIO 引脚，使其控制音频信号处理程序或受程序控制。
- **AN-951 目录概览**（视频 03:40 画面）：
  - **硬件接口（第 3 页）**：瞬时按钮输入、单极开关输入、旋转编码器输入、电位器输入、LED 输出。
  - **在 SigmaStudio 项目中使用 GPIO（第 4 页）**：在 SigmaStudio 寄存器窗口中设置 GPIO 引脚。
  - **软件中 GPIO 的示例（第 8~14 页）**：按钮音量控制（音量增大/减小/静音，p.8）、旋转编码器音量控制（p.10）、按钮控制的多路输出选择器（p.11）、按钮控制的滤波器（p.12）、辅助 ADC 音量控制（p.13）、辅助 ADC 电压控制振荡器（p.13）、辅助 ADC 转换多路复用器（p.14）、闪烁 LED（p.14）。
- **画面展示的示例模块**：`GPIO_0 (GPI1)` / `GPIO_1 (GPI2)`（Purpose Input）→ `RotEnc 1`（`20`）+ `Interface Read1 (INTFACE_0)` → `UpDownLUT 1`（`Up/Down Control w/ Lookup Table`，`33`）+ `Interface Write1 (INTFACE_0)` → `Input1` → `SW vol 1`（`Single slew ext vol`，`SW Slew Rate 12`）→ `Output1 (DAC0)` / `Output2 (DAC1)`。

### 3.3 何时从内置 GPIO 切换到外部单片机？

| 对比维度 | SigmaDSP 内置 GPIO 方案（第 129 期） | 外部单片机（MCU）I2C 控制方案（第 130 期） |
| :--- | :--- | :--- |
| 适用场景 | 简单的音量加减、静音、电位器调节、少量模式切换 | 多菜单屏幕显示、红外/遥控、蓝牙/Wi-Fi 联动、复杂按键状态机与多参数预设 |
| 开发难度 | 低（纯图形化连线，无需写代码） | 较高（需熟悉 MCU 开发、I2C 时序、定点数格式与 Safeload 机制） |
| 硬件成本 | 最低（复用 DSP 引脚） | 增加一颗 MCU（如 STM32、ESP32 等）及外围电路 |
| 推荐人群 | 音频 DIY 爱好者、常规功放制作 | 有嵌入式开发经验的电子工程师 |

---

## 四、核心思路：用单片机 I2C 通信替代 USBi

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

## 五、SigmaStudio 抓包与导出操作详解

### 5.1 开启 `Capture` 窗口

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

### 5.2 `Block Write` 抓包实测（音量与静音）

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

### 5.3 `Safeload Write` 抓包实测（`Mid EQ1`）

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

### 5.4 通过 `Sequence` 面板导出 C 头文件（`*.h`）

视频 07:23 ~ 07:44 演示了批量导出方法：

1. 点击 `Capture` 窗口最右侧的 **`<<`** 展开按钮，打开隐藏的 `Sequence` 子窗口（默认分组名为 **`Mode 0`**）。
2. 在左侧 `Capture` 列表中选中需要的记录，直接拖拽到右侧 `Mode 0` 列表中（视频演示时 `Mode 0` 内原有 3 条早先记录 `0xFF,0x0D,0x2C,0x78`、`0x00,0x74,0xA9,0x1C`、`0x00,0xF2,0xD3,0x88`，拖入左侧选中的 2 行 `Mid EQ1` 记录后凑成 5 行）。
3. 点击 `Sequence` 面板工具栏从左数第 4 个图标（带铅笔的软盘图标，悬停提示为 **`Export Sequence Data...`**）。
   - *界面细节勘误*：视频 07:34 鼠标经过左侧第 3 个软盘图标时，SigmaStudio 界面自带提示写作 `Save Sequnce File...`（软件自身拼写少了一个字母 `e`，实际应为 `Save Sequence File...`）。
4. 在弹出的 Windows「另存为」对话框中，默认保存类型为 **`C source files (*.h)`**，输入文件名保存即可。
5. 在单片机 C/C++ 工程中直接 `#include` 该 `.h` 文件，按对应通信格式发送其中的地址与数据即可。

---

## 六、从抓包到单片机落地的工程思路（补充参考）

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

## 七、实用技巧、易错点与勘误汇总

| 类别 | 现象 / 易错点 | 说明与解决建议 |
| :--- | :--- | :--- |
| **抓包地址为 `0x0000`** | 视频及评论区均有遇到 `Address` 全为 `0x0000` | 视频画面右下角处于 `Design Mode`，未执行编译下载。必须先连接好硬件并点击 **`Link Compile Download`** 让 DSP 运行，再拖动控件抓包才能拿到真实参数 RAM 地址 |
| **直接写 EQ 出现爆音** | 对 `Mid EQ1` 等多系数模块使用普通 `Block Write` | 务必遵循 `Capture` 窗口显示的 **`Safeload Write`** 模式，查阅 ADAU1701 数据手册实现 Safeload 原子写入 |
| **软件导出格式与拼写** | 工具栏第 3 个图标提示 `Save Sequnce File...` | 这是 SigmaStudio 自带拼写瑕疵（少 `e`，应为 `Sequence`）；要导出 C 头文件需点第 4 个图标 **`Export Sequence Data...`**，保存类型为 `C source files (*.h)` |
| **Sequence 拖拽误混数据** | 视频 07:32 左右拖拽后右侧含 5 条不同时间点的 `Mid EQ1` 数据 | 拖入新记录前建议先清空 `Mode 0` 或新建 Mode，避免新旧两次 EQ 操作的系数混在一起 |
| **I2C 地址位宽差异** | `Hardware Configuration` 显示 `0x68 (104)` 和 `0xA0 (160)` | 这是包含读写位的 **8 位地址**；若使用 STM32/ESP32 等需填写 **7 位地址** 的 I2C 库，应右移 1 位（`ADAU1701` 为 `0x34`，`E2Prom` 为 `0x50`） |
| **不建议零基础硬啃** | UP 主多次提醒「不推荐非相关领域朋友去搞」 | 若仅需简单的音量、高中低音调节与按键切换，优先参考[第 129 期](https://www.bilibili.com/video/BV1h1sFezEg7/)使用 DSP 内置 GPIO 与 AUX_ADC，省时省力 |

---

## 八、评论区补充信息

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
