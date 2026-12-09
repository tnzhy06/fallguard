# Fallguard 跌倒守护项目介绍

## 1. 项目概述

Fallguard 是一套基于 STM32F103RCT6 的课堂手持跌倒报警演示系统。项目通过 MPU6050 获取设备姿态，在检测到“快速倾倒并保持”的动作后进入报警状态，同时在屏幕显示告警信息、播放求助语音，并通过 ESP-01S 将报警和定位数据上报到 MQTT 服务器。

本项目以教学演示为目标，重点展示以下嵌入式开发内容：

- STM32 外设初始化、中断、DMA 和主循环调度；
- 传感器中断采样、异步 I2C 读取和姿态解算；
- 串口数据流解析、AT 指令状态机和网络自动重连；
- SPI DMA 屏幕刷新、中文字体和多页面 UI；
- I2S DMA 音频播放；
- RTC、SNTP 网络校时和 LSE 故障降级；
- 非阻塞日志及统一的工程配置管理。

项目使用裸机主循环，不依赖 RTOS。各模块通过短时、可重复调用的 `Poll()` 状态机推进，避免在主循环中长时间等待。

> 本项目用于课堂演示，跌倒逻辑针对手持动作设计，不作为医疗、安全监护或真实穿戴产品使用。

## 2. 主要功能

### 2.1 姿态采集与跌倒演示

- MPU6050 使用 PA1/EXTI1 的 `DATA_RDY` 中断通知新样本；
- 主循环收到通知后通过 I2C1 中断方式异步读取数据；
- 输出三轴加速度、三轴角速度、温度、Roll 和 Pitch；
- 上电后自动计算陀螺仪零偏；
- 使用双轴 Kalman 滤波改善姿态显示稳定性；
- I2C 超时、传感器断开或 INT 停止时自动恢复总线并重新初始化；
- 支持 K2 手动触发和取消报警，方便课堂演示。

### 2.2 定位与卫星信息

- ATGM336H 通过 USART2 输出 NMEA 数据；
- 解析 GGA、RMC、GSA 和 GSV 语句；
- 显示经纬度、海拔、卫星数、HDOP、UTC 时间和最大 C/N0；
- 对 NMEA 长度、字段范围和校验和进行检查；
- 定位数据过期后保留历史坐标，同时明确标记当前定位无效。

### 2.3 网络与云端通信

- ESP-01S 通过 USART3 使用 ESP-AT 指令；
- 自动完成 AT 检测、关闭回显、Station 模式、Wi-Fi 连接和 MQTT 配置；
- 通过 SNTP 获取本地时间并写入 STM32 RTC；
- 周期上报位置和当前报警状态；
- 报警、取消报警时立即上报事件；
- 订阅命令主题，支持请求位置、远程消警和修改上报周期；
- 网络、串口或 AT 响应异常后自动退避、硬件复位并重新连接；
- SNTP 单次超时不会永久停止校时，重连后可继续尝试。

### 2.4 图形界面

- ST7789 240×240 彩色 LCD；
- 使用 HarmonyOS Sans SC 中文点阵字体；
- 上电时逐行显示初始化进度；
- 正式界面包含主页、位置坐标、卫星信号、姿态监测和网络服务五个页面；
- 顶部显示 Wi-Fi、MQTT 和卫星信号图标；
- 报警时自动切换到全屏告警页面；
- 采用固定帧快照，避免同一帧不同区域显示不一致的数据；
- 采用 16 行分带渲染和 SPI1 TX DMA，在有限 RAM 下完成整屏刷新。

### 2.5 音频与状态提示

- MAX98357A 通过 I2S2 接收 16kHz PCM 音频；
- 单声道语音在 DMA 缓冲中复制为左右声道；
- 报警期间循环播放求助语音；
- 每遍语音结束后插入可配置的静音间隔；
- LED 使用不同闪烁速度表示正常、离线和报警状态。

### 2.6 日志与诊断

- USART1 输出诊断日志，默认波特率为 115200；
- 日志使用环形缓冲和中断发送，不阻塞主循环；
- 日志格式统一为 `[级别][模块] 内容`；
- 支持信息、警告、错误和详细跟踪四个级别；
- 可分别控制 ESP AT、MPU6050 样本、GPS 数据等高频日志。

日志示例：

```text
[I][BOOT] fallguard
[I][ESP] ESP-01S AT driver initialized
[D][ESP] TX AT+CWMODE=1
[W][ESP] response timeout state=5; retry after 30000 ms
[E][MPU] fault/no samples; bus recovery retry in 2000 ms
```

## 3. 系统架构

```mermaid
flowchart TD
    MAIN[main.c<br/>启动与主循环] --> APP[App 应用层]
    APP --> FALL[跌倒判断]
    APP --> REPORT[MQTT 上报]
    APP --> TIME[时间同步]
    APP --> UI[界面与音频控制]

    FALL --> BSP[BSP 板级驱动层]
    REPORT --> BSP
    TIME --> BSP
    UI --> BSP

    BSP --> MPU[MPU6050 / I2C1 / EXTI1]
    BSP --> GPS[ATGM336H / USART2]
    BSP --> ESP[ESP-01S / USART3]
    BSP --> LCD[ST7789 / SPI1 DMA]
    BSP --> AUDIO[MAX98357A / I2S2 DMA]
    BSP --> RTC[RTC / LSE]
    BSP --> LOG[日志 / USART1]

    BSP --> THIRD[ThirdParty 驱动与资源]
    THIRD --> HAL[STM32 HAL / CMSIS]
```

各层职责：

| 层级       | 目录            | 职责                                       |
| -------- | ------------- | ---------------------------------------- |
| 应用层      | `App/`        | 跌倒状态机、时间同步、上报策略、JSON、UI 和音频业务            |
| 板级驱动层    | `BSP/`        | 传感器、屏幕、GPS、ESP、RTC、按键、LED、音频和日志驱动        |
| MCU 初始化层 | `Core/`       | CubeMX 外设初始化、系统时钟、中断入口和 HAL 回调           |
| 第三方组件    | `ThirdParty/` | ST7789、MPU6050、LwGPS 和 HarmonyOS Sans 资源 |
| 芯片支持层    | `Drivers/`    | STM32 HAL 与 CMSIS，由 CubeMX 管理            |
| 生成工具     | `tools/`      | 字体、图标和 PCM 音频资源生成脚本                      |

## 4. 硬件组成

### 4.1 主控资源

| 项目 | 配置 |
|---|---|
| MCU | STM32F103RCT6，Cortex-M3 |
| Flash | 256KB |
| SRAM | 48KB |
| 主时钟 | 8MHz HSE，经 PLL 得到 72MHz 系统时钟 |
| RTC 时钟 | 32.768kHz LSE，启动失败允许降级运行 |
| 调度方式 | 裸机主循环，无 RTOS |

### 4.2 模块接线

所有模块必须共地，UART 使用 3.3V 电平。

| 模块 | STM32 引脚 | 接口用途 |
|---|---|---|
| MPU6050 | PB6 SCL、PB7 SDA、PA1 INT | I2C1 姿态采集和数据就绪中断 |
| ST7789 | PA5 SCK、PA7 MOSI、PA4 CS、PB4 DC、PB5 RES、PB1 BLK | SPI1 DMA 显示 |
| ATGM336H | PA3 RX，PA2 TX 可选 | USART2 GPS 接收，115200 8N1 |
| ESP-01S | PB10 TX、PB11 RX、PB0 EN | USART3 AT 指令，115200 8N1 |
| MAX98357A | PB12 LRC、PB13 BCLK、PB15 DIN | I2S2 音频输出 |
| K1 / K2 | PC8 / PC9 | 翻页、测试报警和消警，按下接地 |
| LED | PC7 | 低电平点亮 |
| 日志串口 | PA9 TX | USART1 日志输出，115200 8N1 |
| ST-LINK | PA13 SWDIO、PA14 SWCLK | 下载与调试 |

ESP-01S 应使用稳定的 3.3V 电源。MAX98357A 通常使用 5V 供电，扬声器跨接 `OUT+` 和 `OUT-`。

## 5. 软件运行流程

### 5.1 启动流程

```text
HAL 和 72MHz 系统时钟
        ↓
GPIO、DMA、SPI1、USART1
        ↓
启动 LCD 和非阻塞日志
        ↓
屏幕逐行显示初始化状态
        ↓
RTC/LSE（失败时记录警告并继续）
        ↓
I2C1、TIM2、USART2、USART3、I2S2
        ↓
初始化 MPU、GPS、ESP、跌倒、上报、音频模块
        ↓
等待 MPU6050 校准完成
        ↓
进入正式 UI 和主循环
```

`main.c` 保留 CubeMX 自动生成的初始化调用区，但使用 `goto boot_peripherals` 跳转到自定义顺序，使 LCD 和日志可以在可选的 LSE 启动之前工作。两组 `MX_xxx_Init()` 不会重复执行。

### 5.2 主循环顺序

```text
恢复 GPS/ESP 串口接收
        ↓
按键扫描
        ↓
MPU6050 异步采样处理
        ↓
GPS NMEA 解析
        ↓
ESP、SNTP 和 RTC
        ↓
跌倒检测
        ↓
MQTT 上报和远程命令
        ↓
报警语音
        ↓
UI 分带刷新
        ↓
诊断日志与 LED
```

## 6. MPU6050 数据链路

MPU6050 配置为约 100Hz 采样，数据流程如下：

```text
MPU6050 DATA_RDY
    ↓
PA1 EXTI1 中断
    ↓
只记录中断计数和时间戳
    ↓
主循环启动 HAL_I2C_Mem_Read_IT
    ↓
I2C1 Event / Error 中断推进事务
    ↓
完成回调只发布完成状态
    ↓
主循环解码、校准、滤波并发布样本
```

中断服务程序不执行浮点计算、日志输出或故障恢复。这样可以限制中断占用时间，避免影响屏幕 DMA、串口和音频。

发生以下情况时，驱动进入错误恢复状态：

- 长时间没有新的 DATA_RDY；
- I2C 异步事务超时；
- HAL 返回总线错误；
- MPU6050 寄存器配置或读回校验失败。

恢复过程会终止旧 I2C 事务、清理中断状态、使用 GPIO 产生 SCL 时钟释放总线，随后重新初始化 I2C1、复位 MPU6050 并重新校准。

## 7. 跌倒演示逻辑

为了便于课堂手持演示，项目没有使用复杂的人体活动识别模型，而是采用姿态和时间窗口状态机：

```mermaid
stateDiagram-v2
    [*] --> WAIT_UPRIGHT
    WAIT_UPRIGHT --> IDLE: 回正并稳定保持
    IDLE --> HOLDING: 短时间内快速达到倾倒角度
    HOLDING --> ALARM: 持续保持倾倒
    HOLDING --> WAIT_UPRIGHT: 姿态恢复或样本异常
    IDLE --> WAIT_UPRIGHT: 动作超时或样本中断
    ALARM --> WAIT_UPRIGHT: K2 或 MQTT clear 消警
```

默认参数：

| 参数 | 默认值 | 含义 |
|---|---:|---|
| 回正角度 | ±35° | Roll、Pitch 均在此范围内视为回正 |
| 回正保持 | 300ms | 达到后完成布防 |
| 倾倒角度 | 60° | 任一姿态轴达到该角度进入候选 |
| 动作窗口 | 300ms | 离开回正区后必须快速达到倾倒角度 |
| 倾倒保持 | 600ms | 达到后触发自动报警 |
| 样本间隔上限 | 100ms | 超过后放弃候选并重新布防 |

报警会保持到明确消警。消警后如果设备仍处于倾倒姿态，不会立即再次报警，必须先重新回正布防。

## 8. 网络、时间和 MQTT

### 8.1 ESP-01S 状态流程

```text
BOOT → AT → ATE0 → CWMODE → CWJAP
     → SNTP 配置/查询
     → MQTT 清理/参数/连接/订阅
     → ONLINE
```

普通 AT、Wi-Fi 加入、MQTT 连接和其他 MQTT 指令分别使用独立超时。异常后进入退避状态，等待后拉低 EN 复位模块并重新执行完整流程。

SNTP 查询成功后，网络时间由 `app_time` 写入 STM32 RTC，并使用备份寄存器保存 UTC 日期基准。LSE 不可用时仍可运行传感器、屏幕、报警和网络功能，但时间保持无效。

### 8.2 MQTT 主题

默认设备编号为 `belt01`，主题如下：

| 主题 | 方向 | 内容 |
|---|---|---|
| `fallguard/belt01/loc` | 设备 → 云端 | 周期或按需位置状态 |
| `fallguard/belt01/alarm` | 设备 → 云端 | 跌倒和取消报警事件 |
| `fallguard/belt01/cmd` | 云端 → 设备 | 控制命令 |

主题前缀和设备编号均由 `app_config.h` 统一生成。

位置上报示例：

```json
{"id":"belt01","ts":1794844800,"lat":31123456,"lon":121123456,"fix":1,"st":"ok"}
```

其中经纬度采用整数微度，`ts` 为 UTC Unix 时间；RTC 无效时 `ts` 为 `0`。

报警事件示例：

```json
{"id":"belt01","ts":1794844800,"ev":"fall","lat":31123456,"lon":121123456,"fix":1}
```

取消报警示例：

```json
{"id":"belt01","ts":1794844810,"ev":"cancel"}
```

下行命令：

```json
{"cmd":"loc"}
{"cmd":"clear"}
{"cmd":"intv","v":10}
```

- `loc`：立即上报一次当前位置；
- `clear`：远程取消报警；
- `intv`：修改位置上报周期，默认允许 1～3600 秒。

MQTT 当前使用 QoS 0，不缓存离线期间的报警事件。重新上线后会上报当前状态，不重放离线历史。

## 9. UI 页面

| 页面 | 显示内容 |
|---|---|
| 启动日志 | 各外设初始化状态、MPU6050 校准进度和故障降级信息 |
| 跌倒守护 | 日期、时间、监测状态、定位状态和云端状态 |
| 位置坐标 | 纬度、经度、定位有效性和数据年龄 |
| 卫星信号 | C/N0、卫星数、可见卫星、海拔、HDOP 和 GPS UTC |
| 姿态监测 | Roll、Pitch、三轴加速度、三轴角速度和报警阈值 |
| 网络服务 | Wi-Fi/MQTT 状态、设备编号、上报周期和发布计数 |
| 报警页 | 自动或手动报警来源、音频状态、云端和定位状态 |

K1 在五个正式页面间循环切换；K2 用于触发测试报警或取消当前报警。

## 10. 工程目录

```text
fallguard/
├─ App/                 应用逻辑、统一配置和音频资源
├─ BSP/                 板级驱动和非阻塞外设状态机
├─ Core/                CubeMX 初始化、中断入口和 HAL 回调
├─ Drivers/             STM32 HAL/CMSIS，不手工裁剪
├─ ThirdParty/          开源驱动、字体资源和许可证
├─ tools/               字体、图标、PCM 生成工具
├─ cmake/               工具链和 CubeMX CMake 配置
├─ .vscode/             构建、清理、下载和调试任务
├─ fallguard.ioc        STM32CubeMX 工程配置
├─ CMakeLists.txt       项目源文件、依赖和固件输出配置
└─ README.md            快速接线、构建和使用说明
```

核心文件职责：

| 文件 | 任务 |
|---|---|
| `Core/Src/main.c` | 启动顺序、主循环、HAL 回调和串口接收恢复 |
| `App/app_main.c` | 应用模块初始化和每轮调度顺序 |
| `App/app_fall.c` | 跌倒演示状态机 |
| `App/app_report.c` | MQTT 上报策略和下行命令处理 |
| `App/app_time.c` | ESP 网络时间与 RTC 同步 |
| `App/app_ui.c` | 启动页、正式页面和报警页面 |
| `BSP/bsp_mpu6050.c` | INT 采样、异步 I2C、校准和总线恢复 |
| `BSP/bsp_esp.c` | ESP-AT、Wi-Fi、SNTP、MQTT 和重连状态机 |
| `BSP/bsp_gps.c` | NMEA 接收、检查、解析和数据新鲜度 |
| `BSP/bsp_lcd.c` | 字体、图标和基础图形渲染 |
| `BSP/bsp_audio.c` | I2S DMA 音频循环与静音间隔 |
| `BSP/bsp_log.c` | USART1 非阻塞日志环形缓冲 |
| `App/app_config.h` | 本地统一配置，包含凭据并由 Git 忽略 |

## 11. 配置方法

首次使用时复制配置模板：

```sh
cp App/app_config.example.h App/app_config.h
```

在 Windows PowerShell 中可以使用：

```powershell
Copy-Item App/app_config.example.h App/app_config.h
```

随后填写：

```c
#define ESP_WIFI_SSID "your-wifi"
#define ESP_WIFI_PASSWORD "your-password"
#define MQTT_HOST "broker.example.com"
#define MQTT_PORT 1883U
#define MQTT_USERNAME "your-user"
#define MQTT_PASSWORD "your-password"
```

`app_config.h` 还统一管理：

- 设备编号和 MQTT 主题；
- 跌倒判断角度和时间；
- MPU6050 采样、滤波、校准和恢复参数；
- GPS、ESP、SNTP 和 RTC 周期；
- UI 刷新、启动页和 LCD 超时；
- 音频循环间隔；
- 日志级别、模块和详细跟踪开关。

配置模板中的每个宏均带有中文说明和编译期范围检查。本地 `App/app_config.h` 被 Git 忽略，防止连接凭据进入仓库。

## 12. 构建、烧录与调试

### 12.1 命令行构建

依赖：

- CMake 3.22 或更高版本；
- Ninja；
- GNU Arm Embedded Toolchain；
- STM32CubeCLT 或等价工具环境。

Debug 构建：

```sh
cmake --preset Debug
cmake --build --preset Debug
```

Release 构建：

```sh
cmake --preset Release
cmake --build --preset Release
```

构建完成后生成：

```text
build/Debug/fallguard.elf
build/Debug/fallguard.bin
build/Debug/fallguard.hex
```

Release 文件位于 `build/Release/`。

### 12.2 VS Code

- `Ctrl+Shift+B`：构建 Debug；
- `F5`：使用 ST-LINK、SWD 和 Debug ELF 下载调试；
- 任务列表提供 Debug/Release 的 Configure、Build、Clean 和 Rebuild；
- clangd 使用 `build/Debug/compile_commands.json` 完成代码索引。

### 12.3 串口观察

将 PA9 连接到 USB 转串口模块 RXD，串口参数为 `115200 8N1`。日志级别含义：

| 前缀 | 含义 |
|---|---|
| `[I]` | 正常状态和关键流程 |
| `[W]` | 可恢复故障、超时或降级 |
| `[E]` | 配置、外设或通信错误 |
| `[D]` | AT 收发、传感器和 GPS 详细跟踪 |

## 13. 课堂演示步骤

1. 上电并保持设备水平静止，观察屏幕逐行初始化。
2. 等待“姿态校准完成”并进入主页。
3. 按 K1 查看位置、卫星、姿态和网络页面。
4. 将设备回正并保持约 0.3 秒完成布防。
5. 在约 0.3 秒内快速倾斜到 60°以上。
6. 保持倾斜约 0.6 秒，观察报警页面、LED 快闪、语音和 MQTT 事件。
7. 按 K2 或发送 `{"cmd":"clear"}` 取消报警。
8. 保持倾倒时不会立即重复报警；重新回正后才能再次触发。

也可以直接按 K2 触发手动测试报警，无需摔落或撞击开发板。

## 14. 第三方组件与许可证

| 组件 | 用途 | 许可证和移植说明 |
|---|---|---|
| FloydFish ST7789 | LCD 初始化和 SPI DMA 传输 | `ThirdParty/FloydFish_ST7789/` |
| leech001 MPU6050 | 寄存器、数据解码和 Kalman 滤波 | `ThirdParty/leech001_mpu6050/` |
| MaJerle LwGPS | NMEA 解析 | `ThirdParty/lwgps/` |
| HarmonyOS Sans | 中文、英文和数字点阵 | `ThirdParty/HarmonyOS_Sans/` |

每个第三方目录均保留来源、固定版本、项目修改说明和许可证文件。

## 15. 当前设计边界

- 跌倒检测面向手持课堂演示，没有使用自由落体、冲击能量或人体活动模型；
- MPU6050 当前不使用 FIFO，主循环长时间受阻时不能补回历史采样；
- MQTT 使用 QoS 0，AT 指令成功不等同于云端业务已可靠存储；
- 离线期间不缓存报警历史，重新联网后只上报当前状态；
- SNTP 返回整数秒，显示时间可能包含网络查询和 UI 刷新造成的小延迟；
- GPS 室内定位效果取决于天线位置和可见卫星条件。

这些取舍降低了课堂演示的复杂度，也使各类中断、状态机、DMA 和错误恢复流程更容易观察和讲解。
