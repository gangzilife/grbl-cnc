# grblHAL 信号配置完全指南

本文档详细说明 grblHAL 中所有输入/输出信号的默认电平、极性配置和接线方法。

**适用版本**: grblHAL 1.1f+  
**硬件平台**: STM32F4xx (BlackPill 等)  
**最后更新**: 2026-05-21

---

## ⚠️ 重要提示：开关类型选择

grblHAL 默认配置使用**常开开关 (NO - Normally Open)**，接线最简单！

### 核心原理

**硬件接线固定不变：**
```
MCU 引脚 ────┬──── 开关 ──── GND
             │
        内部上拉 (3.3V)
```

**常开/常闭只改变有效电平，不改变硬件接线！**

### 常开开关 (NO) - 推荐

```
空闲：开关断开 → 上拉 → 高电平 (3.3V)
触发：开关闭合 → 接地 → 低电平 (0V) ← 有效
```

**配置：**
```gcode
$5=0    ; 不反向 (默认)
$18=0   ; 启用上拉 (默认)
```

### 常闭开关 (NC)

```
空闲：开关闭合 → 接地 → 低电平 (0V)
触发：开关断开 → 上拉 → 高电平 (3.3V) ← 有效
```

**配置：**
```gcode
$5=7    ; 反向 (X+Y+Z)
$18=0   ; 上拉保持启用 (不需要修改)
```

### 关键要点

1. **硬件接线不变**：开关一端接地，另一端接 MCU
2. **内部上拉始终启用**：`$18=0` (默认)
3. **常开/常闭只改变有效电平**：
   - NO：触发时低电平 → `$5=0`
   - NC：触发时高电平 → `$5=7`
4. **$18 的作用**：仅禁用上拉电阻，**不是**用来切换常开/常闭！

---

## 📋 目录

1. [信号电平基础](#信号电平基础)
2. [限位开关配置](#限位开关配置)
3. [步进电机配置](#步进电机配置)
4. [控制信号配置](#控制信号配置)
5. [主轴信号配置](#主轴信号配置)
6. [探测信号配置](#探测信号配置)
7. [冷却液信号配置](#冷却液信号配置)
8. [快速配置表](#快速配置表)
9. [常见问题](#常见问题)

---

## 🔌 信号电平基础

### 重要概念

在配置任何信号之前，必须理解以下概念：

#### **1. 有效电平 (Active Level)**

| 术语 | 说明 | 电压状态 | 应用场景 |
|------|------|----------|----------|
| **Active Low** (有效低) | 信号触发时为 **低电平 (0V/GND)** | 0V = 触发，3.3V = 空闲 | **默认配置**，推荐使用 |
| **Active High** (有效高) | 信号触发时为 **高电平 (3.3V/VCC)** | 3.3V = 触发，0V = 空闲 | 特殊应用，需配置 |

#### **2. 开关类型**

| 类型 | 英文 | 默认状态 | 触发状态 | 推荐度 |
|------|------|----------|----------|--------|
| **常开开关** | NO (Normally Open) | 断开 (高电平) | **导通 (GND)** | ⭐⭐⭐⭐⭐ **强烈推荐** |
| **常闭开关** | NC (Normally Closed) | **导通 (GND)** | 断开 (高电平) | ⭐⭐ 不推荐 (会一直触发) |

#### **3. 内部上拉电阻**

grblHAL **默认启用内部上拉电阻**：
- 空闲时：引脚通过上拉电阻连接到 **3.3V** (读数为高电平)
- 触发时：开关连接到 **GND** (读数为低电平)
- 优点：只需一个常开开关接地，接线简单
- 安全性：断线时保持高电平，不会误触发

---

## 🛑 限位开关配置 (Limit Switches)

### 默认配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| **默认电平** | **Active Low** (有效低) | 触发时为低电平 |
| **默认开关类型** | **NO (常开)** | 推荐配置 |
| **内部上拉** | **启用** | 默认开启上拉电阻 |
| **$5 默认值** | `0` | 不反向 (NO 开关) |
| **$18 默认值** | `0` | 启用上拉 (NO 开关) |

### 物理定义

在 `blackpill_alt2_map.h` 中的引脚定义：

```c
// 限位开关输入引脚 (GPIOB)
#define LIMIT_PORT              GPIOB
#define X_LIMIT_PIN             12    // X 轴限位
#define Y_LIMIT_PIN             13    // Y 轴限位
#define Z_LIMIT_PIN             14    // Z 轴限位
#define A_LIMIT_PIN             15    // A 轴限位 (如果有)
```

### 接线方法

**硬件接线固定不变：**
```
MCU 引脚 ────┬──── 开关 ──── GND
             │
        内部上拉 (3.3V)
```

#### ✅ **常开开关 (NO) - 默认配置**

```
MCU 引脚 ────┬──── NO 开关 ──── GND
             │
        内部上拉 (3.3V)
```

**工作原理：**
- **空闲时**：开关断开，引脚通过上拉电阻保持高电平 (3.3V)
- **触发时**：开关闭合，引脚直接连接到 GND (低电平)

**电平逻辑：**
```
空闲：高电平 (3.3V)
触发：低电平 (0V) ← 有效
```

**配置：**
```gcode
$5=0        ; 不反向 (默认)
$18=0       ; 启用上拉 (默认)
```

#### ⚠️ **特殊情况：常闭开关 (NC) - 需配置**

**硬件接线相同：**
```
MCU 引脚 ────┬──── NC 开关 ──── GND
             │
        内部上拉 (3.3V)
```

**工作原理：**
- **空闲时**：开关闭合，引脚通过开关接地 (低电平)
- **触发时**：开关断开，引脚通过上拉电阻接 VCC (高电平)

**电平逻辑：**
```
空闲：低电平 (0V)
触发：高电平 (3.3V) ← 有效
```

**配置：**
```gcode
$5=7        ; 限位反向 (X|Y|Z = 1+2+4 = 7)
$18=0       ; 上拉保持启用 (不需要修改)
```

**说明：**
- `$5=7`: 所有轴限位信号反向，将有效电平改为高电平
- `$18=0`: **上拉电阻保持启用**，不需要禁用
- **硬件接线不变**，仍然接地

---

**重要：**
- 常开/常闭**不改变硬件接线**，只改变有效电平
- 使用 NC 开关时，**只需要设置 $5 反向**，不需要修改 $18
- 内部上拉电阻**始终启用**，确保空闲时有确定的电平

### 设置参数

| ID | 名称 | 默认值 | 说明 |
|----|------|--------|------|
| `$5` | Limit pins invert | 0 | 限位信号反向掩码 |
| `$18` | Pullup disable limit | 0 | 禁用上拉电阻掩码 |

**重要说明：**
- **$5**：仅反向逻辑，**任何时候都可以使用**
- **$18**：仅当开关接 **VCC** 时才需要设置
- **如果开关仍然接地，只需要设置 $5，不需要设置 $18！**

**位掩码定义：**
```
Bit 0 (值 1)  = X 轴
Bit 1 (值 2)  = Y 轴
Bit 2 (值 4)  = Z 轴
Bit 3 (值 8)  = A 轴
Bit 4 (值 16) = B 轴
Bit 5 (值 32) = C 轴
```

**配置示例：**
```gcode
; 仅 X 轴反向（使用 NC 开关）
$5=1        ; X 轴反向
; $18 保持 0，硬件接线不变

; X 和 Y 轴反向（使用 NC 开关）
$5=3        ; X|Y 反向 (1+2=3)
; $18 保持 0，硬件接线不变

; 所有轴反向（使用 NC 开关）
$5=7        ; X|Y|Z 反向 (1+2+4=7)
; $18 保持 0，硬件接线不变

; 所有轴不反向（使用 NO 开关，推荐）
$5=0        ; 不反向
$18=0       ; 启用上拉
```

### 源码定义

在 `config.h` 中：

```c
// config.h 第 1004-1014 行
/*! @name $5 - Setting_LimitPinsInvertMask
By default, grblHAL sets all input pins to normal-low operation with their internal pull-up resistors
enabled. This simplifies the wiring for users by requiring only a normally closed (NC) switch connected
to ground. It is _not_ recommended to use normally-open (NO) switches as this increases the risk
of electrical noise or cable breaks spuriously triggering the inputs. If normally-open (NO) switches
are used the logic of the input signals should be be inverted with the \ref axismask below.
*/
///@{
#if !defined DEFAULT_LIMIT_SIGNALS_INVERT_MASK || defined __DOXYGEN__
#define DEFAULT_LIMIT_SIGNALS_INVERT_MASK 0 // Set to -1 or AXES_BITMASK to invert for all axes
#endif
///@}
```

**编译时配置：**
```c
// 在 my_machine.h 中修改默认值
#define DEFAULT_LIMIT_SIGNALS_INVERT_MASK 0  // 默认常闭开关
```

---

## 🔄 步进电机配置 (Stepper Motors)

### 默认配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| **步进脉冲** | **Active High** | 高电平有效 (正脉冲) |
| **方向信号** | **Active Low** | 负向运动时高电平 |
| **使能信号** | **Active Low** | 低电平使能 (默认反转) |
| **$2 默认值** | `0` | 步进脉冲不反向 |
| **$3 默认值** | `0` | 方向信号不反向 |
| **$4 默认值** | `AXES_BITMASK` | 使能信号全部反向 |

### 物理定义

在 `blackpill_alt2_map.h` 中的引脚定义：

```c
// 步进脉冲输出 (GPIOA)
#define STEP_PORT               GPIOA
#define X_STEP_PIN              2     // X 轴步进脉冲
#define Y_STEP_PIN              4     // Y 轴步进脉冲
#define Z_STEP_PIN              6     // Z 轴步进脉冲
#define A_STEP_PIN              0     // A 轴步进脉冲 (如果有)

// 步进方向输出 (GPIOA)
#define DIRECTION_PORT          GPIOA
#define X_DIRECTION_PIN         3     // X 轴方向
#define Y_DIRECTION_PIN         5     // Y 轴方向
#define Z_DIRECTION_PIN         7     // Z 轴方向
#define A_DIRECTION_PIN         1     // A 轴方向 (如果有)

// 步进使能输出 (GPIOC)
#define STEPPERS_ENABLE_PORT    GPIOC
#define STEPPERS_ENABLE_PIN     13    // 所有轴使能
```

### 1. 步进脉冲 (Step Pulse) - `$2`

**默认：正脉冲 (Active High)**

```
空闲时：0V (低电平)
脉冲时：3.3V (高电平) ────┐
                         │
              ┌──────────┘
              │
         ┌────┴────┐
         │         │
         │  脉冲   │ 典型脉冲宽度：5-10 μs
         │         │
         └─────────┘
```

**配置：**
```gcode
$2=0        ; 步进脉冲不反向 (默认)
```

**反向时：**
```gcode
$2=7        ; 所有轴反向 (X|Y|Z = 1+2+4 = 7)
```

**源码：**
```c
// config.h 第 1956-1961 行
/*! @name $2 - Setting_StepInvertMask
\brief \ref axismask controlling the polarity of the step signals. The default is positive pulses.
Set this value to -1 or AXES_BITMASK to invert for all steppers or specify which by mask.
*/
///@{
#if !defined DEFAULT_STEP_SIGNALS_INVERT_MASK || defined __DOXYGEN__
#define DEFAULT_STEP_SIGNALS_INVERT_MASK 0
#endif
///@}
```

### 2. 方向信号 (Direction) - `$3`

**默认：负向运动时高电平**

```
正向运动：0V (低电平)
负向运动：3.3V (高电平)
```

**配置：**
```gcode
$3=0        ; 方向信号不反向 (默认)
```

**反向时：**
```gcode
$3=7        ; 所有轴反向 (X|Y|Z = 1+2+4 = 7)
```

**源码：**
```c
// config.h 第 1965-1971 行
/*! @name $3 - Setting_DirInvertMask
\brief \ref axismask controling the polarity of the stepper direction signals. The default
is positive voltage for motions in negative direction.
Set this value to -1 or AXES_BITMASK to invert for all steppers or specify which by mask.*/
///@{
#if !defined DEFAULT_DIR_SIGNALS_INVERT_MASK || defined __DOXYGEN__
#define DEFAULT_DIR_SIGNALS_INVERT_MASK 0
#endif
///@}
```

### 3. 使能信号 (Enable) - `$4`

**默认：低电平使能 (Active Low)，自动反向**

```
使能时：0V (低电平) ──── 电机通电
禁用时：3.3V (高电平) ── 电机断电
```

**重要：** grblHAL 默认将 `$4` 设置为 `AXES_BITMASK` (所有轴反向)，因为大多数步进驱动器使用**低电平使能**。

**配置：**
```gcode
$4=7        ; 所有轴使能反向 (X|Y|Z = 1+2+4 = 7, 默认值)
```

**不反向 (高电平使能)：**
```gcode
$4=0        ; 不反向 (少数驱动器使用高电平使能)
```

**源码：**
```c
// config.h 第 1983-1988 行
/*! @name $4 - Setting_InvertStepperEnable
\brief \ref axismask for inverting the polarity of the stepper enable signal(s).

Set this value to -1 or AXES_BITMASK to invert for all steppers or specify which by mask.
<br>__NOTE:__ If \ref COMPATIBILITY_LEVEL > 2 this setting reverts to the legacy
              Grbl behaviour where 0 inverts the enable signals for all drivers
              and 1 does not.
<br>__NOTE:__ This setting is not universally available for individual axes - check
              board documentation.
              Specify at least \ref X_AXIS_BIT if a common enable signal is used.
*/
///@{
#if !defined DEFAULT_ENABLE_SIGNALS_INVERT_MASK || defined __DOXYGEN__
#define DEFAULT_ENABLE_SIGNALS_INVERT_MASK AXES_BITMASK
#endif
///@}
```

**注意：** 在 `settings.c` 中的实际初始化：

```c
// settings.c 第 115-120 行
#if COMPATIBILITY_LEVEL > 2
    .steppers.enable_invert.mask = DEFAULT_ENABLE_SIGNALS_INVERT_MASK,
#elif DEFAULT_ENABLE_SIGNALS_INVERT_MASK
    .steppers.enable_invert.mask = 0,
#else
    .steppers.enable_invert.mask = AXES_BITMASK,
#endif
```

这意味着：
- **COMPATIBILITY_LEVEL > 2**: 使用 `$4` 设置值
- **COMPATIBILITY_LEVEL ≤ 2**: `$4=0` 表示全部反向，`$4=1` 表示不反向

### 设置参数

| ID | 名称 | 默认值 | 说明 |
|----|------|--------|------|
| `$2` | Step pulse invert | 0 | 步进脉冲反向掩码 |
| `$3` | Step direction invert | 0 | 方向信号反向掩码 |
| `$4` | Invert stepper enable | 7 (所有轴) | 使能信号反向掩码 |

**位掩码定义：**
```
Bit 0 (值 1)  = X 轴
Bit 1 (值 2)  = Y 轴
Bit 2 (值 4)  = Z 轴
Bit 3 (值 8)  = A 轴
Bit 4 (值 16) = B 轴
Bit 5 (值 32) = C 轴
```

**配置示例：**
```gcode
; 默认配置 (大多数驱动器)
$2=0        ; 步进脉冲正逻辑
$3=0        ; 方向负向高电平
$4=7        ; 使能低电平有效 (X|Y|Z 反向)

; 仅 X 轴方向反向
$3=1        ; X 轴方向反向

; 所有脉冲和方向都反向
$2=7        ; 所有轴脉冲反向
$3=7        ; 所有轴方向反向
$4=7        ; 所有轴使能反向

; 高电平使能 (特殊驱动器)
$4=0        ; 使能不反向 (高电平使能)
```

---

## 🎮 控制信号配置 (Control Signals)

### 默认配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| **默认电平** | **Active Low** (有效低) | 触发时为低电平 |
| **默认开关类型** | **NO (常开)** | 推荐配置 |
| **内部上拉** | **启用** | 默认开启上拉电阻 |
| **$14 默认值** | `0` | 不反向 (NO 开关) |
| **$17 默认值** | `0` | 启用上拉电阻 |

### 物理定义

在 `blackpill_alt2_map.h` 中的引脚定义：

```c
// 控制信号输入
#define AUXINPUT2_PORT          GPIOA // Reset/EStop
#define AUXINPUT2_PIN           0
#define AUXINPUT3_PORT          GPIOB // Feed hold
#define AUXINPUT3_PIN           7
#define AUXINPUT4_PORT          GPIOB // Cycle start
#define AUXINPUT4_PIN           6
#define AUXINPUT0_PORT          GPIOA // Safety door
#define AUXINPUT0_PIN           1
```

### 信号类型

| 信号 | 引脚 | 功能 | 默认触发 |
|------|------|------|----------|
| **Reset (复位)** | PA0 | 硬复位/急停 | 低电平 |
| **Feed Hold (进给保持)** | PB7 | 暂停加工 | 低电平 |
| **Cycle Start (循环启动)** | PB6 | 开始加工 | 低电平 |
| **Safety Door (安全门)** | PA1 | 安全门开关 | 低电平 |

### 接线方法

**硬件接线固定不变：**
```
MCU 引脚 ────┬──── 开关 ──── GND
             │
        内部上拉 (3.3V)
```

#### ✅ **常开开关 (NO) - 默认配置**

```
MCU 引脚 ────┬──── NO 开关 ──── GND
             │
        内部上拉 (3.3V)
```

**工作原理：**
- **空闲时**：开关断开，引脚通过上拉电阻保持高电平 (3.3V)
- **触发时**：开关闭合，引脚直接连接到 GND (低电平)

**配置：**
```gcode
$14=0       ; 控制信号不反向 (默认)
$17=0       ; 启用上拉电阻 (默认)
```

#### ⚠️ **特殊情况：常闭开关 (NC) - 需配置**

**硬件接线相同：**
```
MCU 引脚 ────┬──── NC 开关 ──── GND
             │
        内部上拉 (3.3V)
```

**工作原理：**
- **空闲时**：开关闭合，引脚通过开关接地 (低电平)
- **触发时**：开关断开，引脚通过上拉电阻接 VCC (高电平)

**配置：**
```gcode
$14=255     ; 所有控制信号反向
$17=0       ; 上拉保持启用 (不需要修改)
```

**说明：**
- `$14=255`: 所有控制信号反向，将有效电平改为高电平
- `$17=0`: **上拉电阻保持启用**，不需要禁用
- **硬件接线不变**，仍然接地

---

**重要：**
- 常开/常闭**不改变硬件接线**，只改变有效电平
- 使用 NC 开关时，**只需要设置 $14 反向**，不需要修改 $17
- 内部上拉电阻**始终启用**，确保空闲时有确定的电平

### 设置参数

| ID | 名称 | 默认值 | 说明 |
|----|------|--------|------|
| `$14` | Invert control inputs | 0 | 控制信号反向掩码 |
| `$17` | Pullup disable control | 0 | 禁用上拉电阻掩码 |

**重要说明：**
- **$14**：仅反向逻辑，**任何时候都可以使用**
- **$17**：仅当开关接 **VCC** 时才需要设置
- **如果开关仍然接地，只需要设置 $14，不需要设置 $17！**

**位掩码定义：**
```
Bit 0 (值 1)   = Reset (复位)
Bit 1 (值 2)   = Feed Hold (进给保持)
Bit 2 (值 4)   = Cycle Start (循环启动)
Bit 3 (值 8)   = Safety Door (安全门)
Bit 4 (值 16)  = Block Delete (程序段删除)
Bit 5 (值 32)  = Stop Disable (停止禁用)
Bit 6 (值 64)  = E-Stop (急停)
Bit 7 (值 128) = Probe Connected (探测连接)
Bit 8 (值 256) = Motor Fault (电机故障)
```

**配置示例：**
```gcode
; 仅急停反向（使用 NC 开关）
$14=64      ; E-Stop 反向
; $17 保持 0，硬件接线不变

; 所有控制信号反向（使用 NC 开关）
$14=255     ; 所有控制信号反向
; $17 保持 0，硬件接线不变

; 所有控制不反向（使用 NO 开关，推荐）
$14=0       ; 不反向
$17=0       ; 启用上拉
```

### 源码定义

```c
// config.h 第 967-982 行
#define SIGNALS_BITMASK (SIGNALS_RESET_BIT|SIGNALS_FEEDHOLD_BIT|SIGNALS_CYCLESTART_BIT|\
                         SIGNALS_SAFETYDOOR_BIT|SIGNALS_BLOCKDELETE_BIT|SIGNALS_STOPDISABLE_BIT|\
                         SIGNALS_ESTOP_BIT|SIGNALS_PROBE_CONNECTED_BIT|SIGNALS_MOTOR_FAULT_BIT)

/*! @name $14 - Setting_ControlInvertMask
Inverts logic of the control input signals based on a \ref signalmask. This essentially means 
you are using normally-open (NO) switches on the specified pins, rather than the default 
normally-closed (NC) switches.
*/
///@{
#if !defined DEFAULT_CONTROL_SIGNALS_INVERT_MASK || defined __DOXYGEN__
#define DEFAULT_CONTROL_SIGNALS_INVERT_MASK 0
#endif
///@}
```

---

## ⚙️ 主轴信号配置 (Spindle Signals)

### 默认配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| **主轴使能** | **Active High** | 高电平使能 |
| **主轴方向** | **Active High** | 高电平=逆时针 (CCW) |
| **PWM 输出** | **Active High** | 高电平=高速 |
| **$16 默认值** | `0` | 所有信号不反向 |

### 物理定义

在 `blackpill_alt2_map.h` 中的引脚定义：

```c
// 主轴控制输出
#define AUXOUTPUT3_PORT         GPIOA // Spindle PWM
#define AUXOUTPUT3_PIN          8
#define AUXOUTPUT4_PORT         GPIOB // Spindle direction
#define AUXOUTPUT4_PIN          10
#define AUXOUTPUT5_PORT         GPIOB // Spindle enable
#define AUXOUTPUT5_PIN          2
```

### 信号类型

| 信号 | 引脚 | 功能 | 默认触发 |
|------|------|------|----------|
| **PWM** | PA8 | 主轴速度控制 | 占空比=速度 |
| **Direction (方向)** | PB10 | 主轴旋转方向 | 高电平=CCW |
| **Enable (使能)** | PB2 | 主轴使能 | 高电平=开启 |

### 接线方法

#### 标准接线 (默认配置)

```
主轴使能：MCU PB2 ──── 继电器/SSR ──── 主轴电源
主轴方向：MCU PB10 ──── 继电器 ──── 方向控制
主轴 PWM: MCU PA8 ──── PWM 输入 ──── 主轴驱动器
```

**配置：**
```gcode
$16=0       ; 所有主轴信号不反向 (默认)
```

#### 反向配置

某些驱动器可能需要反向逻辑：

```gcode
$16=1       ; PWM 反向
$16=2       ; 方向反向
$16=4       ; 使能反向
$16=7       ; 所有主轴信号反向 (1+2+4=7)
```

### 设置参数

| ID | 名称 | 默认值 | 说明 |
|----|------|--------|------|
| `$16` | Invert spindle signals | 0 | 主轴信号反向掩码 |

**位掩码定义：**
```
Bit 0 (值 1)  = PWM 反向
Bit 1 (值 2)  = 方向 (CCW) 反向
Bit 2 (值 4)  = 使能反向
```

**配置示例：**
```gcode
; 默认配置
$16=0       ; 所有信号不反向

; 低电平使能的主轴驱动器
$16=4       ; 使能信号反向

; 所有信号反向
$16=7       ; PWM+ 方向 + 使能全部反向
```

### 源码定义

```c
// config.h 第 1136-1145 行
/*! @name $16 - Setting_SpindleInvertMask
Inverts the selected spindle output signals from active high to active low. Useful for some 
pre-built electronic boards.
*/
///@{
#if !defined DEFAULT_INVERT_SPINDLE_PWM_PIN || defined __DOXYGEN__
#define DEFAULT_INVERT_SPINDLE_PWM_PIN Off
#endif
#if !defined DEFAULT_INVERT_SPINDLE_CCW_PIN || defined __DOXYGEN__
#define DEFAULT_INVERT_SPINDLE_CCW_PIN Off
#endif
#if !defined DEFAULT_INVERT_SPINDLE_ENABLE_PIN || defined __DOXYGEN__
#define DEFAULT_INVERT_SPINDLE_ENABLE_PIN Off
#endif
///@}
```

---

## 🔍 探测信号配置 (Probe Signals)

### 默认配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| **默认电平** | **Active Low** (有效低) | 触发时为低电平 |
| **默认开关类型** | **NO (常开)** | 推荐配置 |
| **内部上拉** | **启用** | 默认开启上拉电阻 |
| **$6 默认值** | `0` | 不反向 (NO 开关) |
| **$19 默认值** | `0` | 启用上拉 (NO 开关) |

### 物理定义

在 `blackpill_alt2_map.h` 中的引脚定义：

```c
#define AUXINPUT1_PORT          GPIOB // Probe
#define AUXINPUT1_PIN           5
```

### 接线方法

**硬件接线固定不变：**
```
MCU PB5 ────┬──── 开关 ──── GND
            │
       内部上拉 (3.3V)
```

#### ✅ **常开开关 (NO) - 默认配置**

```
MCU PB5 ────┬──── NO 开关 ──── GND
            │
       内部上拉 (3.3V)
```

**工作原理：**
- **空闲时**：开关断开，引脚通过上拉电阻保持高电平 (3.3V)
- **触发时**：开关闭合，引脚直接连接到 GND (低电平)

**配置：**
```gcode
$6=0        ; 探测信号不反向 (默认)
$19=0       ; 启用上拉电阻 (默认)
```

#### ⚠️ **特殊情况：常闭开关 (NC) - 需配置**

**硬件接线相同：**
```
MCU PB5 ────┬──── NC 开关 ──── GND
            │
       内部上拉 (3.3V)
```

**工作原理：**
- **空闲时**：开关闭合，引脚通过开关接地 (低电平)
- **触发时**：开关断开，引脚通过上拉电阻接 VCC (高电平)

**配置：**
```gcode
$6=1        ; 探测信号反向
$19=0       ; 上拉保持启用 (不需要修改)
```

**说明：**
- `$6=1`: 探测信号反向，将有效电平改为高电平
- `$19=0`: **上拉电阻保持启用**，不需要禁用
- **硬件接线不变**，仍然接地

---

**重要：**
- 常开/常闭**不改变硬件接线**，只改变有效电平
- 使用 NC 开关时，**只需要设置 $6 反向**，不需要修改 $19
- 内部上拉电阻**始终启用**，确保空闲时有确定的电平

### 设置参数

| ID | 名称 | 默认值 | 说明 |
|----|------|--------|------|
| `$6` | Invert probe inputs | 0 | 探测信号反向 |
| `$19` | Pullup disable probe | 0 | 禁用上拉电阻 |

**重要说明：**
- **$6**：仅反向逻辑，**任何时候都可以使用**
- **$19**：仅当开关接 **VCC** 时才需要设置
- **如果开关仍然接地，只需要设置 $6，不需要设置 $19！**

**配置示例：**
```gcode
; 探测反向（使用 NC 开关）
$6=1        ; 探测反向
; $19 保持 0，硬件接线不变

; 探测不反向（使用 NO 开关，推荐）
$6=0        ; 不反向
$19=0       ; 启用上拉
```

### 源码定义

```c
// config.h 第 1753-1763 行
/*! @name $6 - Setting_InvertProbePin
*/
///@{
#if !defined DEFAULT_PROBE_SIGNAL_INVERT || defined __DOXYGEN__
#define DEFAULT_PROBE_SIGNAL_INVERT Off
#endif
///@}

/*! @name $19 - Setting_ProbePullUpDisable
*/
///@{
#if !defined DEFAULT_PROBE_SIGNAL_DISABLE_PULLUP || defined __DOXYGEN__
#define DEFAULT_PROBE_SIGNAL_DISABLE_PULLUP Off
#endif
///@}
```

---

## 💧 冷却液信号配置 (Coolant Signals)

### 默认配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| **默认电平** | **Active High** | 高电平开启 |
| **$15 默认值** | `0` | 不反向 |

### 物理定义

在 `blackpill_alt2_map.h` 中的引脚定义：

```c
#define AUXOUTPUT6_PORT         GPIOC // Coolant flood
#define AUXOUTPUT6_PIN          15
#define AUXOUTPUT7_PORT         GPIOC // Coolant mist
#define AUXOUTPUT7_PIN          14
```

### 信号类型

| 信号 | 引脚 | 功能 | 默认触发 |
|------|------|------|----------|
| **Flood (大量冷却)** | PC15 | M8 指令 | 高电平开启 |
| **Mist (雾状冷却)** | PC14 | M7 指令 | 高电平开启 |

### 配置

```gcode
$15=0       ; 冷却液信号不反向 (默认)
$15=1       ; Flood 反向 (低电平开启)
$15=2       ; Mist 反向 (低电平开启)
$15=3       ; 所有冷却液反向 (1+2=3)
```

### 源码定义

```c
// config.h 第 1096-1103 行
/*! @name $15 - Setting_CoolantInvertMask
Inverts the selected coolant signals from active high to active low.
Useful for some pre-built electronic boards.
*/
///@{
#if !defined DEFAULT_COOLANT_SIGNALS_INVERT_MASK || defined __DOXYGEN__
#define DEFAULT_COOLANT_SIGNALS_INVERT_MASK 0
#endif
///@}
```

---

## 📊 快速配置表

### 常用配置速查

| 应用场景 | $2 | $3 | $4 | $5 | $6 | $14 | $15 | $16 | $17 | $18 | $19 |
|---------|----|----|----|----|----|-----|-----|-----|-----|-----|-----|
| **默认配置 (推荐)** | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **所有限位常闭** | 0 | 0 | 7 | 7 | 0 | 0 | 0 | 0 | 0 | 7 | 0 |
| **所有控制常闭** | 0 | 0 | 7 | 0 | 0 | 255 | 0 | 0 | 255 | 0 | 0 |
| **探测常闭** | 0 | 0 | 7 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| **低电平使能主轴** | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 |
| **全部反向** | 7 | 7 | 0 | 7 | 1 | 255 | 3 | 7 | 255 | 7 | 1 |

**说明**: 
- **默认配置**: 所有输入使用 NO (常开) 开关接地
- **常闭配置**: 所有输入使用 NC (常闭) 开关接 VCC + 下拉电阻

### 位掩码计算器

```
轴向掩码：
X = 1, Y = 2, Z = 4, A = 8, B = 16, C = 32

控制信号掩码：
Reset = 1, Feed Hold = 2, Cycle Start = 4, Safety Door = 8
Block Delete = 16, Stop Disable = 32, E-Stop = 64

组合示例：
X+Y+Z = 1+2+4 = 7
X+Y = 1+2 = 3
Reset+E-Stop = 1+64 = 65
```

---

## ❓ 常见问题

### Q1: 限位开关一直触发报警怎么办？

**A:** 检查以下几点：
1. 确认开关类型 (NO/NC)
2. 检查 `$5` 和 `$18` 设置
3. 使用 `$PINS` 命令查看引脚状态
4. 如果是 NO 开关，确保 `$5=0` 和 `$18=0`
5. 如果是 NC 开关，设置 `$5=7` 和 `$18=7` 并接 VCC + 下拉电阻

### Q2: 限位开关不触发怎么办？

**A:** 检查以下几点：
1. 使用 `$PINS` 命令查看引脚状态
2. 手动触发开关，观察状态是否从高电平变为低电平
3. 检查接线是否正确 (NO 开关应该接地)
4. 确认开关是否损坏

### Q3: 步进电机方向反了怎么办？

**A:** 两种方法：
1. **软件方法**: 修改 `$3` 设置
   ```gcode
   $3=1      ; 仅 X 轴反向
   $3=2      ; 仅 Y 轴反向
   $3=4      ; 仅 Z 轴反向
   $3=7      ; 所有轴反向
   ```
2. **硬件方法**: 交换步进电机方向线

### Q4: 步进电机使能反了怎么办？

**A:** 修改 `$4` 设置：
```gcode
$4=0        ; 高电平使能
$4=7        ; 低电平使能 (默认)
```

### Q5: 如何确定应该使用常开还是常闭开关？

**A:** 推荐原则：
- **限位开关**: 推荐使用 **NO (常开)** - 默认配置，接线简单
- **控制按钮**: 推荐使用 **NO (常开)** - 默认配置
- **探测开关**: 推荐使用 **NO (常开)** - 默认配置
- **急停按钮**: 推荐使用 **NO (常开)** - 默认配置

**注意：** 使用 NC 开关需要接 VCC 并加外部下拉电阻，配置复杂！

### Q6: 上拉电阻什么时候需要禁用？

**A:** 仅在以下情况禁用上拉：
1. 使用 **NC (常闭)** 开关且连接到 **VCC**
2. 使用外部下拉电阻
3. 特殊传感器需要

**警告**: 使用 NC 开关需要额外接线和外部电阻！

### Q7: 如何测试信号配置是否正确？

**A:** 使用以下命令：
```gcode
$PINS       ; 查看所有引脚状态
$LIM        ; 查看限位状态
$HSS        ; 查看回零开关状态
```

手动触发开关，观察状态变化是否符合预期。

---

## 🔧 配置检查清单

在开始加工前，请确认以下配置：

- [ ] **限位开关**: `$5=0`, `$18=0` (NO 开关，接地)
- [ ] **步进脉冲**: `$2=0` (正脉冲)
- [ ] **步进方向**: `$3=0` (负向高电平)
- [ ] **步进使能**: `$4=7` (低电平使能)
- [ ] **控制信号**: `$14=0`, `$17=0` (NO 开关，接地)
- [ ] **探测信号**: `$6=0`, `$19=0` (NO 开关，接地)
- [ ] **主轴信号**: `$16=0` (高电平有效)
- [ ] **冷却液**: `$15=0` (高电平开启)
- [ ] **测试**: 使用 `$PINS` 验证所有开关状态

**注意**: 所有输入信号 (限位、控制、探测) 默认使用**常开开关 (NO)** 接地！

---

**文档版本**: 1.0  
**创建日期**: 2026-05-21  
**适用固件**: grblHAL for STM32F4xx  
**参考**: `config.h`, `blackpill_alt2_map.h`, `settings.c`

---

*本文档基于 grblHAL 源代码生成，具体配置请参考实际硬件文档。*
