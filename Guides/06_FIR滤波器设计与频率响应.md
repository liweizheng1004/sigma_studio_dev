# ADI Sigma DSP FIR 滤波器设计和频率响应 — 视频总结

> **原视频**：[ADI Sigma DSP FIR滤波器设计和频率响应—DIY音频功放（113）](https://www.bilibili.com/video/BV1VH4y1Q7JC/)
> **UP 主**：废土科学实验室（小梦老师） | **发布时间**：2023-09-15 | **时长**：11:35（695 秒）
> **系列**：DIY 音频功放（113） / Sigma DSP 专题（6）
> **视频简介**：介绍 SigmaStudio 中 FIR 数字滤波器的用法，以及使用 MATLAB 的工具箱设计 FIR 滤波器系数，并导入到 SigmaStudio 中，并使用探针显示滤波器频率特性。
> **标签**：`设计` `音频` `DIY` `功放` `滤波器` `频率` `DSP` `响应` `科技创新大论坛`

---

## 一、核心摘要

1. **FIR 在 SigmaStudio 中调用极简，难点在系数设计**：在 `ADAU1701` 工程里只需拖入 `Filters → FIR → FIR Filter` 模块并填写系数表，但不能手动乱填系数，需要借助外部滤波器设计工具计算导出。
2. **完整实操 MATLAB `Filter Designer` → `SigmaStudio` 流程**：演示使用 MATLAB 默认内置的 `Filter Designer`（窗函数法 / `Hamming` 汉明窗 / 14 阶低通）生成 **15 个中心对称系数**，再通过导出 ASCII 文件或直接复制粘贴导入 `Table Editor`。
3. **离线仿真验证幅频与相频特性**：用 `Simulation Stimuli` + `Simulation Probe` 查看 `Simulated Response`，直观展示 FIR 滤波器的平坦通带、陡峭滚降及通带内**线性相位**优势。
4. **重要踩坑揭示（采样率必须匹配）**：本集演示在 MATLAB 中设了 `Fs = 1000 Hz`、`Fc = 200 Hz`（归一化截止频率 `0.2`），但 SigmaStudio 工程运行在 **`48 kHz`**，导致仿真实际截止频率变成了 `48000 × 0.2 = 9600 Hz`（约 `9.6 kHz`）——正好解释了评论区观众的核心疑问。

---

## 二、视频时间线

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

## 三、ADI 官方 Wiki 资源速览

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

## 四、实操流程：MATLAB → SigmaStudio

```mermaid
flowchart LR
    A["MATLAB Filter Designer"] -->|"设计 14 阶低通 FIR (15 个系数)"| B["导出 ASCII 文件 / 直接复制"]
    B -->|"Ctrl+V 粘贴至 Table Editor"| C["SigmaStudio: FIR1 (48 kHz)"]
    D["Simulation Stimuli"] --> C
    C --> E["Simulation Probe"]
    E --> F["Simulated Response (Magnitude / Phase)"]
```

### 1. SigmaStudio 添加 `FIR Filter`

- **环境**：`ADAU1701`（`DSPSigma100`），工程采样率 **`48 kHz`**（未接硬件，处于 `Design Mode`）。
- **模块路径**：`TreeToolBox` → `(IC 1) ADAU1701` → `Filters` → `FIR` → `FIR Filter`。
- **界面操作**：
  - 模块上方输入框控制**系数个数（抽头数）**：演示从默认 `10` 改为 `16`，再改为 **`15`**（对应 **14 阶** FIR 滤波器，即 `系数个数 = 阶数 + 1`）。
  - 点击 **`Table`** 按钮打开 `Table Editor`（含 `Save table values`、`Load table values`、`Update` 按钮），用来输入/查看系数。
  - 模块左上角为启停开关（口述 `enable` 启用/禁用）。

### 2. MATLAB `Filter Designer` 设计参数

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

### 3. 核对系数对称性并连线仿真

- 将 15 个系数粘贴进 `FIR1` 的 `Table Editor` 后，确认 **`Table` 计数框为 `15`**（切勿少于实际系数个数，以免截断破坏对称性）。
- **线性相位特征核对**：视频中强调 FIR 窗函数设计系数应**中心对称**（如第 `1` 项与第 `15` 项相等、第 `2` 项与第 `14` 项相等；以第 8 项为中心）。
- **离线仿真连线**：
  - `TreeToolBox` → `Schematic Design` → 拖入 `Simulation Stimuli`（激励）接 `FIR1` 输入，`Simulation Probe`（探针）接 `FIR1` 输出。
  - 点击探针打开 **`Simulated Response`** 窗口：
    - **`Magnitude`（幅频）**：`20 Hz ~ 数 kHz` 通带非常平坦（`0 dB`），在 **`~9.6 kHz`** 处达到 `-6 dB` 后快速陡峭滚降。
    - **`Phase`（相频）**：通带内相位随频率平滑变化，呈近似线性的相位特性（视频中以半对数横轴显示为向下弯曲的平滑曲线，Linear-Hz 下为直线）。

---

## 五、关键易错点与勘误说明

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

## 六、评论区补充信息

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
