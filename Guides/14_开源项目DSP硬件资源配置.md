# 数字功放开源项目 DSP 硬件资源配置 — DIY 音频功放（124）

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

## 一、核心摘要

1. **ADAU1701 音频与控制硬件资源总览**：芯片内置 **2 路音频 ADC**（1 路立体声模拟输入，SNR 100 dB，THD+N −83 dB）、**4 路音频 DAC**（2 路立体声模拟输出，SNR 104 dB，THD+N −90 dB）、**4 路辅助 ADC**（复用 `MP2`/`MP3`/`MP8`/`MP9`，用于电位器等模拟控制）以及最多支持 **输入 8 通道 + 输出 8 通道**的串行数字音频端口（I2S / Left-Justified / Right-Justified / TDM）。
2. **MP0~MP11 复用排布规律**：四线 I2S 包含 `MCLK`、`LRCLK`、`BCLK`、`SDATA`，同一组输入或输出的 4 根数据线共用 1 组时钟线。12 个多功能引脚按功能连续排布：`MP0~MP3` 为输入数据线 `SDATA_IN0~3`，`MP4/MP5` 为输入时钟 `LRCLK`/`BCLK`，`MP6~MP9` 为输出数据线 `SDATA_OUT0~3`，`MP10/MP11` 为输出时钟 `LRCLK`/`BCLK`。
3. **开源硬件项目的引脚分配与互斥**：本开源项目的音量电位器连接在 **`MP8`（Pin 27）**，须配置为辅助 ADC 的 **`ADC3`**，因此 `MP8` 不能再用作 `SDATA_OUT2`；实际项目仅需启用 `MP0/MP1`（2 路 I2S 输入数据）、`MP4/MP5`（输入时钟）、`MP6/MP7`（2 路 I2S 输出数据）、`MP10/MP11`（输出时钟）和 `MP8`（`ADC3`）。
4. **SigmaStudio 工程搭建与关键配置**：新建工程后将 `USBi`（默认 `I2C 0x68 (104)` 接 `ADAU1701`、`I2C 0xA0 (160)` 接脱机存储用 `E2Prom`）连线完毕；在 `IC 1 - 170x\140x Register Control` 中模拟端口与 `Serial Input` 保持默认即可，**`Serial Output 1` 必须勾选 `Master Mode`** 以向后端数字功放板输出时钟，且时钟分频系数须按实际系统频率与功放芯片寄存器同步计算设置。
5. **Schematic 原理图 IO 映射**：`Input` 模块共 10 个端口——`0/1` 为模拟 ADC，`2~9` 为 4 路 I2S 数字输入（每路 L/R 两通道）；`Output` 模块通过下拉菜单选择 `DAC0~3`（模拟输出）或 `DIG0~7`（数字输出，`DIG0/1` 对应 `SDATA_OUT0` 的 L/R）。原大纲中的「程序下载」因篇幅原因留待下一期单独讲解。

---

## 二、视频时间线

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

## 三、ADAU1701 硬件资源与引脚复用总览

### 3.1 芯片核心模拟与数字资源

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

### 3.2 四线 I2S 与时钟共享机制

视频强调四线 I2S 信号包括 **`MCLK`**（主时钟，芯片引脚为 `MCLKI` / Pin 32）、**`LRCLK`**（左右声道帧时钟）、**`BCLK`**（位时钟）和 **`SDATA`**（串行音频数据）。

- 每条 `SDATA` 数据线携带 **L / R 两个音频通道**。
- **输入组（4 线 / 8 通道）**只需**一组**输入时钟（`MP4` = `INPUT_LRCLK`，`MP5` = `INPUT_BCLK`），配合最多 4 条数据线（`MP0~MP3` = `SDATA_IN0~3`）。
- **输出组（4 线 / 8 通道）**只需**一组**输出时钟（`MP10` = `OUTPUT_LRCLK`，`MP11` = `OUTPUT_BCLK`），配合最多 4 条数据线（`MP6~MP9` = `SDATA_OUT0~3`）。

画面底部截取的 ADAU1701 数据手册引脚定义原文：

- `MP4`（`D_IO`）：`Multipurpose GPIO or Serial Input Port LRCLK (INPUT_LRCLK). See the Multipurpose Pins section for more details.`
- `MP5`（`D_IO`）：`Multipurpose GPIO or Serial Input Port BCLK (INPUT_BCLK). See the Multipurpose Pins section for more details.`

### 3.3 MP0~MP11 复用规律与物理引脚速查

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

## 四、开源项目硬件架构与跨集关联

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

## 五、SigmaStudio 工程创建与硬件配置实操

### 5.1 Hardware Configuration：器件添加与 I2C 连接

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

### 5.2 IC 1 寄存器控制界面各模块设置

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

### 5.3 GPIO 区域（MP0~MP11）最终配置表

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

### 5.4 配置完成后的寄存器对照表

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

## 六、Schematic 原理图 IO 通道映射

切换至顶部 **`Schematic`** 标签页，从左侧 `TreeToolBox -> (IC 1) ADAU1701 -> IO` 拖出输入/输出模块：

- 输入模块路径：`IO -> Input -> Input`
- 输出模块路径：`IO -> Output -> Output`

### 6.1 `Input` 输入模块（0~9 共 10 个端口）

| 模块端口号 | 信号类型 | 对应硬件接口 | 备注 |
| :---: | :--- | :--- | :--- |
| `0`、`1` | **模拟音频输入** | `ADC0`、`ADC1`（1 路立体声 L/R） | 界面默认勾选 `0`、`1`；若只用数字输入可取消勾选 |
| `2`、`3` | 数字音频输入（L/R） | **`SDATA_IN0`**（`MP0`） | 演示中取消 `0/1`、仅勾选 `2/3` |
| `4`、`5` | 数字音频输入（L/R） | **`SDATA_IN1`**（`MP1`） | 对应本板第 2 路 I2S 输入 |
| `6`、`7` | 数字音频输入（L/R） | `SDATA_IN2`（`MP2`） | 本板未启用 |
| `8`、`9` | 数字音频输入（L/R） | `SDATA_IN3`（`MP3`） | 本板未启用 |

### 6.2 `Output` 输出模块（下拉选项共 12 个）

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

## 七、实用技巧、易错点与注意事项

1. **同一硬件配置可固化复用**：针对同一块 DSP 硬件板（如本开源项目），将 `Hardware Configuration` 中的器件连接、`Serial Output` 和 `MP0~MP11` 配置好并存为模板工程后，后续编写各种音效/分频算法时只需在 `Schematic` 中操作，基本无需再改动硬件寄存器页面。
2. **切勿直接照抄演示时的 `BCLK Frequency`**：视频演示中为说明选项位置，将 `BCLK Frequency` 选为了 `internal clock/8`（`Frame Sync Freq.` 维持 `internal clock/1024`），UP 主在片中**两次明确提醒**：演示值并不一定是实际正确值，务必结合采样率、主时钟 `MCLK`、位宽 `Word length` 以及后端数字功放芯片的寄存器手册计算并保持两边一致。
3. **注意 `MP8` 与 `SDATA_OUT2` 的硬件互斥**：一旦某个支持辅助 ADC 的引脚（如本板的 `MP8`）被接上电位器并配置为 `ADC3`，就**绝不能**再同时当作 `SDATA_OUT2`（即 `Schematic` 中的 `DIG4`/`DIG5`）使用。
4. **不要被 `In Lrclk_out` / `In Bclk_out` 字面迷惑**：SigmaStudio 在 `MP10`/`MP11` 下拉框中沿用了 `In` 前缀，它们确系串行输出端口的 `LRCLK`/`BCLK` 复用选项，配合 `Master Mode` 勾选即可向外输出时钟。
5. **离线状态报错属正常现象**：未接 `USBi` 调试器时，`USB` 框变红、状态栏显示 `Comms Fa...`，不影响工程搭建与配置查看。
6. **必须挂接 `E2Prom` 才能脱机保存**：仅把程序下载到 `ADAU1701` 芯片内断电会丢失，必须在硬件与工程中同时加入 `E2Prom`（默认 `0xA0`）并烧录（具体下载流程将在下一期讲解）。
7. **未讲部分提示**：PPT 大纲第 4 项「程序下载」在本期并未实操，UP 主在结尾表示将单独开一期视频详细讲解。

---

## 八、评论区补充信息

经核对 `meta.json` 收录的 5 条主楼评论及作者回复，暂无额外的技术勘误或参数补充，主要为资源与电路图交流：

- **电路图获取**：观众 `someone-_-` 求电路图，UP 主回复「已私信」。
- **仿真开发板电路**：观众 `蓝天之上云辉` 询问是否有可仿真的板子电路，UP 主回复：「发给你的链接是我根据自己需求又重设计的，你也可以去找下官方开发板」。
- 其余评论为致谢与鼓励，UP 主表示系列仍在持续更新中。
