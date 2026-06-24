# Project Map

本文件是项目技术地图，用于帮助 agent 快速理解项目结构、硬件资源、任务架构和关键注意事项。

注意：

* 本文件不是源码替代品。
* 涉及具体代码修改、调试、引脚、任务频率、PID 参数、通信协议或安全逻辑时，必须阅读相关源码确认。
* 如果本文件与源码不一致，以源码为准，并提醒用户更新本文件。

---

## 1. 项目基本信息

* MCU: STM32F405RGT6
* 内核: ARM Cortex-M4
* 主频: 168MHz
* RTOS: FreeRTOS
* 外设库: STM32F4 标准外设库 SPL，非 HAL
* 厂商: 轮趣科技 WHEELTEC
* 版本: V5.0
* 当前配置:

  * 差速模式: `Diff_Car=1`
  * 阿克曼模式: `Akm_Car=0`
* IDE: Keil MDK5
* 工程文件: `USER/WHEELTEC.uvprojx`

### 时钟配置

* HSE = 25MHz
* PLL → 168MHz
* APB1 = 42MHz
* APB2 = 84MHz

---

## 2. 目录架构

```text
F405RGT6_差速_移动机器人STM32源码/
├── CORE/
│   └── ARM Cortex-M4 内核文件 + 启动文件
│       startup_stm32f40_41xxx.s
│
├── FWLIB/
│   └── STM32F4 标准外设库 SPL
│       inc/
│       src/
│
├── FreeRTOS/
│   └── FreeRTOS 内核源码
│       include/
│       portable/
│       tasks.c
│       queue.c
│
├── SYSTEM/
│   ├── sys/
│   │   └── 位带操作宏、PAout/PAin 等、中断开关、OS 支持标志
│   ├── delay/
│   │   └── 延时函数，与 FreeRTOS SysTick 共享
│   └── usart/
│       └── USART1 基础配置，printf 重定向到 USART2
│
├── USER/
│   ├── main.c
│   │   └── 入口：systemInit() + 创建 6 个 FreeRTOS 任务
│   ├── stm32f4xx_it.c
│   │   └── 异常 / 中断处理，SVC/PendSV/SysTick 交给 FreeRTOS
│   ├── system_stm32f4xx.c
│   │   └── 系统时钟配置，168MHz
│   └── WHEELTEC.uvprojx
│       └── Keil 工程文件
│
├── HARDWARE/
│   ├── MOTOR/
│   │   └── 电机驱动，PWM + 方向 + 使能
│   ├── ENCODER/
│   │   └── 编码器驱动，TIM2/TIM3 正交编码
│   ├── TIMER/
│   │   └── TIM1 输入捕获，航模遥控
│   ├── ADC/
│   │   └── ADC 采集，电池电压 + 电位器档位
│   ├── CAN/
│   │   └── CAN 通信
│   ├── USARTX/
│   │   └── 多串口驱动，USART1/2/3，帧协议，CAN 集成
│   ├── IIC/
│   │   └── 软件 I2C，MPU9250
│   ├── OLED/
│   │   └── OLED 显示，软件 SPI
│   ├── KEY/
│   │   └── 按键检测，单击 / 长按
│   ├── LED/
│   │   └── LED 控制
│   ├── PS2/
│   │   └── PS2 游戏手柄，软件 SPI
│   ├── EXTI/
│   │   └── 外部中断，当前未启用
│   ├── DMA/
│   │   └── DMA 传输
│   ├── STMFLASH/
│   │   └── 内部 Flash 读写
│   └── DataScope_DP/
│       └── DataScope 波形调试协议
│
├── BALANCE/
│   ├── BALANCE/
│   │   └── 核心运动控制：Balance_task、运动学逆解、PI 闭环
│   ├── CONTROL/
│   │   └── 旧版控制代码，EXTI 中断驱动，当前未使用
│   ├── MPU6050/
│   │   └── IMU 驱动，I2C、DMP、陀螺仪、加速度计
│   ├── filter/
│   │   └── 滤波算法，卡尔曼滤波、互补滤波
│   ├── SYSTEM/
│   │   └── system.h 聚合 include + extern，systemInit()
│   ├── show/
│   │   └── OLED 显示任务 + APP 数据上报
│   ├── Robot_Select_Init/
│   │   └── 车型选择与参数初始化
│   └── DataScope_DP/
│       └── DataScope 协议，调试用
│
└── OBJ/
    └── 编译输出
```

---

## 3. 关键文件

### `USER/main.c`

作用：

* 应用入口。
* 调用 `systemInit()`。
* 创建 6 个 FreeRTOS 任务。

需要重点关注：

* 任务创建顺序。
* 任务优先级。
* 栈大小。
* 是否有新增任务需要注册。

---

### `BALANCE/SYSTEM/system.h`

作用：

* 项目主聚合头文件。
* 聚合外设头文件。
* 声明全局变量。
* 许多 `.c` 文件只需要包含它即可获得项目主要声明。

注意：

* 修改此文件影响范围大。
* 新增全局变量、结构体、宏时要谨慎。
* 不要轻易把不相关依赖加入此文件。

---

### `BALANCE/SYSTEM/system.c`

作用：

* 系统初始化。
* 车型参数初始化。
* 默认 PID 参数初始化。
* 外设初始化入口之一。

注意：

* 修改初始化顺序前必须确认依赖关系。
* 车型参数可能影响运动学计算。
* 默认 PID 参数会影响电机控制表现。

---

### `BALANCE/BALANCE/balance.c`

作用：

* 核心运动控制。
* 编码器读取。
* 差速运动学逆解。
* 增量式 PI 速度闭环。
* PWM 输出。
* 安全保护。

注意：

* 这是高风险核心文件。
* 修改前必须明确控制链路：

  * 输入速度
  * 编码器反馈
  * 运动学计算
  * PI 控制
  * PWM 限幅
  * 失能保护

---

### `USER/stm32f4xx_it.c`

作用：

* 异常和中断处理。
* SVC / PendSV / SysTick 交给 FreeRTOS。

注意：

* 不要随意修改 FreeRTOS 相关中断。
* SysTick 与 delay / FreeRTOS 共享，修改风险较高。

---

### `USER/WHEELTEC.uvprojx`

作用：

* Keil MDK5 工程文件。

注意：

* 新增 `.c` 文件时，可能需要加入 Keil 工程。
* 仅创建源码文件不一定会被 Keil 编译。

---

## 4. 编码规范

### 4.1 注释风格：必须双语

单行注释：

```c
// English comment //中文注释
```

函数注释：

```c
/**************************************************************************
Function: What this function does
Input   : parameters
Output  : return value
函数功能：这个函数的功能
入口参数：参数说明
返回  值：返回值说明
**************************************************************************/
```

---

### 4.2 命名约定

| 类别          | 风格                        | 示例                                  |
| ----------- | ------------------------- | ----------------------------------- |
| 类型别名        | `u8/u16/u32`              | `u8 Flag_Stop;`                     |
| 头文件保护       | `__FILENAME_H`            | `#ifndef __MOTOR_H`                 |
| 驱动初始化函数     | PascalCase_Init           | `Encoder_Init_TIM2()`               |
| FreeRTOS 任务 | lower_case                | `Balance_task()`                    |
| 操作 / 数据函数   | PascalCase 或 lower_case   | `Read_Encoder()`, `CAN_SEND()`      |
| 中断处理函数      | STM32 标准命名                | `TIM2_IRQHandler()`                 |
| 全局变量        | PascalCase                | `Flag_Stop`, `Move_X`, `MOTOR_A`    |
| 局部变量        | camelCase 或 lower_case    | `lastWakeTime`, `sysTickCnt`        |
| 宏 / 常量      | ALL_CAPS_WITH_UNDERSCORES | `RATE_100_HZ`, `CONTROL_DELAY`      |
| 结构体         | PascalCase                | `Motor_parameter`, `Smooth_Control` |
| GPIO 位带宏    | `PXout(n)/PXin(n)`        | `PAout(12)`, `PBin(14)`             |

---

## 5. FreeRTOS 任务架构

| 任务             | 优先级 |    频率 | 栈大小 | 功能                        |
| -------------- | --: | ----: | --: | ------------------------- |
| `Balance_task` |   4 | 100Hz | 512 | 核心控制：编码器→运动学逆解→PI闭环→PWM输出 |
| `MPU6050_task` |   3 | 100Hz | 256 | IMU 数据读取 + 开机零漂校准         |
| `show_task`    |   低 |  10Hz |   — | 电池电压 + OLED 刷新 + APP 数据上报 |
| `led_task`     |   低 |     — |   — | LED 状态闪烁                  |
| `pstwo_task`   |   低 |     — |   — | PS2 手柄数据读取                |
| `data_task`    |   低 |  20Hz |   — | USART1/3/CAN 数据发送         |

任务执行模式：

```c
vTaskDelayUntil(&lastWakeTime, F2T(RATE_XXX_HZ));
```

其中：

* `F2T` 是 Hz 转 FreeRTOS tick 的宏。
* 这种方式适合固定频率周期任务。

SysTick 共享：

* `delay.c` 中的 `SysTick_Handler()` 会检查调度器状态。
* FreeRTOS 运行中则交给 `xPortSysTickHandler()`。

---

## 6. 控制算法核心

### 6.1 差速模式运动学逆解

位置：

```text
BALANCE/BALANCE/balance.c
```

核心逻辑：

```c
MOTOR_A.Target = Vx - Vz * Wheel_spacing / 2.0f;  // Left wheel target //左轮目标速度
MOTOR_B.Target = Vx + Vz * Wheel_spacing / 2.0f;  // Right wheel target //右轮目标速度
```

含义：

* `Vx`: 前进速度，单位 m/s。
* `Vz`: 旋转角速度，单位 rad/s。
* `Wheel_spacing`: 轮距，单位 m。
* `MOTOR_A.Target`: 左轮目标速度。
* `MOTOR_B.Target`: 右轮目标速度。

---

### 6.2 增量式 PI 速度闭环

位置：

```text
BALANCE/BALANCE/balance.c
```

核心逻辑：

```c
Bias = Target - Encoder;
Pwm += Velocity_KP * (Bias - Last_bias) + Velocity_KI * Bias;
```

含义：

* `Target`: 目标速度。
* `Encoder`: 编码器实测速度。
* `Bias`: 当前误差。
* `Last_bias`: 上一次误差。
* `Velocity_KP`: 比例参数。
* `Velocity_KI`: 积分参数。
* `Pwm`: 输出 PWM。

PWM 限幅：

```text
±7200
```

默认 PID 参数：

```c
Velocity_KP = 300;
Velocity_KI = 300;
```

注意：

* PID 参数会直接影响运动稳定性。
* 修改前必须确认单位、限幅和安全保护。
* 不建议在不了解控制链路时大幅修改。

---

## 7. 完整引脚映射表

### 7.1 GPIO Port A

| Pin  | 功能                 | 方向         | 模块            | 备注               |
| ---- | ------------------ | ---------- | ------------- | ---------------- |
| PA0  | 编码器 D Phase B      | AF 输入      | ENCODER       | TIM5_CH1，已定义未初始化 |
| PA1  | 编码器 D Phase A      | AF 输入      | ENCODER       | TIM5_CH2，已定义未初始化 |
| PA2  | USART2_TX          | AF 输出      | USART         | 蓝牙 APP，9600bps   |
| PA3  | USART2_RX          | AF 输入      | USART         | 蓝牙 APP，9600bps   |
| PA4  | PS2 CLK            | GPIO 输出    | PS2           | 软件 SPI 时钟        |
| PA5  | 电池电压 ADC           | 模拟输入       | ADC           | ADC1_CH5         |
| PA6  | 编码器 B Phase A      | AF 输入      | ENCODER       | TIM3_CH1         |
| PA7  | 编码器 B Phase B      | AF 输入      | ENCODER       | TIM3_CH2         |
| PA8  | 航模遥控 CH1           | AF 输入      | TIMER         | TIM1_CH1 输入捕获    |
| PA9  | USART1_TX / 航模 CH2 | AF 输出 / 输入 | USART / TIMER | 引脚冲突             |
| PA10 | USART1_RX          | AF 输入      | USART         | ROS 备用，115200bps |
| PA11 | 航模遥控 CH4           | AF 输入      | TIMER         | TIM1_CH4 输入捕获    |
| PA12 | 使能开关 EN            | GPIO 输入    | MOTOR         | 上拉，`PAin(12)`    |

---

### 7.2 GPIO Port B

| Pin  | 功能            | 方向      | 模块      | 备注              |
| ---- | ------------- | ------- | ------- | --------------- |
| PB0  | 电机方向，未用       | GPIO 输出 | MOTOR   | 初始化为低，无宏        |
| PB1  | 电机方向，未用       | GPIO 输出 | MOTOR   | 初始化为低，无宏        |
| PB3  | 编码器 A Phase B | AF 输入   | ENCODER | TIM2_CH2        |
| PB4  | 电机 B 方向 INB2  | GPIO 输出 | MOTOR   | `PBout(4)`      |
| PB5  | 电机 B 方向 INB1  | GPIO 输出 | MOTOR   | `PBout(5)`      |
| PB7  | 舵机 PWM 输出     | AF 输出   | MOTOR   | TIM4_CH2，50Hz   |
| PB8  | CAN1_RX       | AF 输入   | CAN     | GPIO_AF_CAN1    |
| PB9  | CAN1_TX       | AF 输出   | CAN     | GPIO_AF_CAN1    |
| PB10 | I2C SCL       | GPIO 输出 | IIC     | 软件 I2C，MPU9250  |
| PB11 | I2C SDA       | GPIO 双向 | IIC     | 软件 I2C，MPU9250  |
| PB12 | PS2 CS        | GPIO 输出 | PS2     | `PBout(12)`     |
| PB13 | LED           | GPIO 输出 | LED     | `PBout(13)`，高有效 |
| PB14 | 用户按键          | GPIO 输入 | KEY     | `PBin(14)`，上拉   |
| PB15 | MPU6050 INT   | GPIO 输入 | EXTI    | 已定义但 EXTI 未启用   |

---

### 7.3 GPIO Port C

| Pin  | 功能           | 方向      | 模块    | 备注                 |
| ---- | ------------ | ------- | ----- | ------------------ |
| PC0  | OLED DC      | GPIO 输出 | OLED  | 数据 / 命令选择          |
| PC1  | PS2 DO       | GPIO 输出 | PS2   | 软件 SPI 数据输出        |
| PC2  | PS2 DI       | GPIO 输入 | PS2   | 软件 SPI 数据输入        |
| PC3  | 车型电位器 ADC    | 模拟输入    | ADC   | ADC1_CH13          |
| PC4  | 电机方向，未用      | GPIO 输出 | MOTOR | 初始化为低，无宏           |
| PC5  | 电机方向，未用      | GPIO 输出 | MOTOR | 初始化为低，无宏           |
| PC6  | 电机 A PWM     | AF 输出   | MOTOR | TIM8_CH1，PWMB=CCR1 |
| PC7  | 电机 B PWM     | AF 输出   | MOTOR | TIM8_CH2，PWMA=CCR2 |
| PC10 | USART3_TX    | AF 输出   | USART | ROS 默认，115200bps   |
| PC11 | USART3_RX    | AF 输入   | USART | ROS 默认，115200bps   |
| PC12 | 电机 A 方向 INA1 | GPIO 输出 | MOTOR | `PCout(12)`        |
| PC13 | OLED SCL     | GPIO 输出 | OLED  | 软件 SPI 时钟          |
| PC14 | OLED SDA     | GPIO 输出 | OLED  | 软件 SPI 数据          |
| PC15 | OLED RST     | GPIO 输出 | OLED  | 复位                 |

---

### 7.4 GPIO Port D

| Pin | 功能           | 方向      | 模块    | 备注         |
| --- | ------------ | ------- | ----- | ---------- |
| PD2 | 电机 A 方向 INB1 | GPIO 输出 | MOTOR | `PDout(2)` |

---

## 8. 定时器资源分配

| 定时器     | 功能                     | 通道          | 引脚           | 备注                         |
| ------- | ---------------------- | ----------- | ------------ | -------------------------- |
| TIM1    | 航模遥控输入捕获               | CH1/CH2/CH4 | PA8/PA9/PA11 | APB2 高级定时器，CH2 与 USART1 冲突 |
| TIM2    | 编码器 A                  | CH1/CH2     | PA15/PB3     | 16bit，溢出中断，编码器模式 TI12      |
| TIM3    | 编码器 B                  | CH1/CH2     | PA6/PA7      | 16bit，溢出中断，编码器模式 TI12      |
| TIM4    | 舵机 PWM 输出              | CH2         | PB7          | 50Hz，PWM 模式                |
| TIM5    | 编码器 D，未用               | CH1/CH2     | PA0/PA1      | 32bit，已定义未初始化              |
| TIM8    | 电机 PWM 输出              | CH1/CH2     | PC6/PC7      | 10kHz，APB2 高级定时器，MOE 使能    |
| SysTick | FreeRTOS 滴答 + delay 共享 | —           | —            | 1ms 中断                     |

---

## 9. 通信协议

### 9.1 ROS 串口帧格式

接口：

* USART1
* USART3

格式：

```text
帧头 0x7B + 数据字段 + 帧尾 0x7D
```

校验：

```text
XOR 异或校验
```

---

### 9.2 CAN 协议

发送：

```text
ID: 0x101
ID: 0x102
ID: 0x103
```

接收：

```text
ID: 0x181
```

波特率：

```text
1Mbps
```

---

### 9.3 APP 蓝牙协议

接口：

* USART2
* 9600bps

格式：

```text
{A左速度:右速度:电压:陀螺仪Z}$  ← 首页数据
{B陀螺仪X:Y:Z}$                ← 波形数据
{C速度:KP:KI:平滑率:舵机参数}$  ← PID参数
```

---

### 9.4 printf 重定向

```text
fputc() → USART2 DR 寄存器
```

即：

```text
printf 输出到蓝牙 APP
```

---

## 10. 遥控输入源

五种控制源互斥。

| 标志位              | 控制源          | 接口                        |
| ---------------- | ------------ | ------------------------- |
| `PS2_ON_Flag`    | PS2 手柄       | 软件 SPI，PA4/PC1/PC2/PB12   |
| `APP_ON_Flag`    | 蓝牙 APP       | USART2，PA2/PA3，9600bps    |
| `Remote_ON_Flag` | 航模遥控         | TIM1 输入捕获，PA8/PA9/PA11    |
| `CAN_ON_Flag`    | CAN 总线       | CAN1，PB8/PB9，1Mbps        |
| `Usart_ON_Flag`  | USART1/3，ROS | USART1 或 USART3，115200bps |
| 全部为 0            | 默认模式         | 串口3 ROS 控制                |

---

## 11. 差速车型参数

车型通过电位器选择，共 10 种。

| Car_Mode | 名称          |  轮距 m | 减速比  | 编码器线数 |  轮径 m | 驱动器   |
| -------: | ----------- | ----: | ---- | ----: | ----: | ----- |
|        0 | 顶配差速常规型     | 0.329 | 27:1 |   500 | 0.125 | MD36N |
|        1 | 顶配差速重载型     | 0.329 | 51:1 |   500 | 0.125 | MD36N |
|        2 | 四轮两驱摆式悬挂常规型 | 0.573 | 18:1 |   500 | 0.215 | MD60N |
|        3 | 四轮两驱摆式悬挂重载型 | 0.573 | 47:1 |   500 | 0.215 | MD60N |
|        4 | 四轮两驱独立悬挂常规型 | 0.573 | 18:1 |   500 | 0.215 | MD60N |
|        5 | 四轮两驱独立悬挂重载型 | 0.573 | 47:1 |   500 | 0.215 | MD60N |
|        6 | 旗舰版摆式悬挂常规型  | 0.565 | 18:1 |   500 | 0.215 | MD60N |
|        7 | 旗舰版摆式悬挂重载型  | 0.565 | 47:1 |   500 | 0.215 | MD60N |
|        8 | 旗舰版独立悬挂常规型  | 0.565 | 18:1 |   500 | 0.215 | MD60N |
|        9 | 旗舰版独立悬挂重载型  | 0.565 | 47:1 |   500 | 0.215 | MD60N |

---

## 12. 安全保护机制

| 机制     | 触发条件                                | 动作                    | 代码位置                            |
| ------ | ----------------------------------- | --------------------- | ------------------------------- |
| 电池低压保护 | `Voltage < 20`                      | 电机 PWM = 0            | `balance.c: Turn_Off()`         |
| 硬件使能开关 | `EN(PA12) == 0`                     | 电机 PWM = 0            | `balance.c: Turn_Off()`         |
| 软件失能   | `Flag_Stop == 1`                    | 电机 PWM = 0            | `balance.c: Turn_Off()`         |
| 开机延时   | `Time_count < CONTROL_DELAY`，约 10 秒 | 不进入控制                 | `balance.c: Balance_task()`     |
| 型号自检   | 自检期间 PWM > 1000 连续 6 次              | `EN=0`, `Flag_Stop=1` | `balance.c: robot_mode_check()` |

注意：

* 涉及安全保护逻辑时，必须先阅读源码。
* 不要为了测试方便随意绕过 `Turn_Off()`。
* 不要随意修改 `CONTROL_DELAY`、低压阈值或 PWM 限幅。

---

## 13. 已知问题与注意事项

### 13.1 引脚冲突

#### PA9 冲突

PA9 同时涉及：

* USART1_TX
* TIM1_CH2，航模遥控

风险：

* 同时开启时，USART1 发送数据可能出错。
* 修改 USART1 或航模遥控相关代码时必须检查 PA9 配置。

#### PB7 复用

PB7 可能涉及：

* TIM4 编码器
* 舵机 PWM

当前规避方式：

* 运行时通过不初始化 TIM4 编码器来避免冲突。

---

### 13.2 遗留 / 未使用代码

以下代码或功能当前应视为遗留或未启用：

* `BALANCE/CONTROL/`

  * 旧版 EXTI 中断驱动控制代码。
  * 当前未参与编译 / 运行。

* `Encoder_Init_TIM4()`

  * 编码器驱动已实现。
  * 当前未在 `systemInit()` 中调用。

* `Encoder_Init_TIM5()`

  * 编码器驱动已实现。
  * 当前未在 `systemInit()` 中调用。

* `EXTI1_Init()`

  * MPU6050 外部中断初始化被注释。

* PB0 / PB1 / PC4 / PC5

  * 在 `MiniBalance_Motor_Init()` 中初始化为输出。
  * 当前无对应功能宏。

---

## 14. 关键数据结构

### 14.1 电机参数

位置：

```text
BALANCE/SYSTEM/system.h
```

结构体：

```c
typedef struct {
    float Encoder;      // Measured encoder speed //编码器实测速度
    float Motor_Pwm;    // PI output PWM //PI计算后的PWM值
    float Target;       // Target speed //目标速度
    float Velocity_KP;  // Velocity loop KP //速度环KP
    float Velocity_KI;  // Velocity loop KI //速度环KI
} Motor_parameter;
```

注意：

* 结构体内有 `Velocity_KP` / `Velocity_KI`。
* 实际代码中可能使用全局 PID 变量。
* 修改 PID 前必须确认实际使用路径。

---

### 14.2 速度平滑控制

位置：

```text
BALANCE/SYSTEM/system.h
```

结构体：

```c
typedef struct {
    float VX;
    float VY;
    float VZ;
} Smooth_Control;
```

含义：

* `VX`: 前进 / 后退速度。
* `VY`: 横向速度，差速模式通常不用。
* `VZ`: 旋转角速度。

---
## 15. Agent 修改代码前检查清单

当任务涉及修改源码时，agent 应先完成以下检查：

1. 阅读 `CLAUDE.md`。
2. 阅读 `AGENTS.md`。
3. 阅读本文件 `docs/project-map.md`。
4. 根据任务定位相关源码。
5. 阅读相关 `.c` / `.h` 文件。
6. 判断是否涉及：

   * 控制算法
   * 电机输出
   * 安全保护
   * 中断
   * FreeRTOS 任务
   * 引脚复用
   * 通信协议
7. 如果涉及高风险模块，先给出修改计划，等待用户确认。
8. 修改后说明：

   * 改了哪些文件
   * 为什么这样改
   * 是否需要在 Keil 工程中添加文件
   * 如何验证
   * 是否需要更新本文件
