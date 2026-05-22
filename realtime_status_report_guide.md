# grblHAL 实时状态报告完全指南

本文档详细说明 grblHAL 在运行 G 代码时如何通过 UART 或其他接口实时报告坐标和加工信息。

**适用版本**: grblHAL 1.1f+  
**硬件平台**: STM32F4xx  
**最后更新**: 2026-05-21

---

## 📋 目录

1. [实时报告概述](#实时报告概述)
2. [状态报告格式](#状态报告格式)
3. [报告内容详解](#报告内容详解)
4. [配置参数](#配置参数)
5. [报告频率控制](#报告频率控制)
6. [接口类型](#接口类型)
7. [使用示例](#使用示例)
8. [常见问题](#常见问题)

---

## 📡 实时报告概述

### 工作原理

grblHAL 在运行 G 代码时，会通过配置的通信接口（UART、USB 等）**实时**发送机器状态信息。这些信息包括：

- ✅ **机器状态** - Idle、Run、Hold、Home 等
- ✅ **实时坐标** - 机械坐标 (MPos) 或 工件坐标 (WPos)
- ✅ **进给速度** - 当前实际进给率
- ✅ **主轴转速** - 当前实际转速
- ✅ **缓冲区状态** - 规划器缓冲区和串口缓冲区
- ✅ **引脚状态** - 限位、探针、控制信号等
- ✅ **覆盖值** - 进给覆盖、主轴覆盖等
- ✅ **冷却液状态** - Flood/Mist 开关状态

### 报告触发方式

1. **自动报告** - 根据配置的频率自动发送
2. **手动查询** - 发送 `?` 命令立即获取状态
3. **事件触发** - 状态变化时自动报告

### 代码位置

**核心文件：**
- [`report.c`](file:///d:/code/00.others/grblHAL/STM32F4xx/grbl/report.c) - 状态报告生成
- [`protocol.c`](file:///d:/code/00.others/grblHAL/STM32F4xx/grbl/protocol.c) - 报告调度
- [`settings.h`](file:///d:/code/00.others/grblHAL/STM32F4xx/grbl/settings.h) - 报告配置

**关键函数：**
```c
// report.c 第 1187 行
void report_realtime_status (stream_write_ptr stream_write, status_report_tracking_t *report)
{
    // 抓取实时状态快照
    // 生成状态报告字符串
    // 通过串口发送
}
```

---

## 📄 状态报告格式

### 标准格式 (Grbl 兼容)

```
<状态|坐标|缓冲区|其他信息>
```

### 完整示例

```
<Run|MPos:10.500,20.300,5.200|Bf:15,128|FS:500,1200|Pn:XZY>
```

### 格式说明

| 字段 | 前缀 | 说明 | 示例 |
|------|------|------|------|
| **状态** | `<...>` | 机器当前状态 | `<Run>` |
| **坐标** | `MPos:` / `WPos:` | 机械坐标/工件坐标 | `MPos:10.500,20.300,5.200` |
| **缓冲区** | `Bf:` | 规划器缓冲/串口缓冲 | `Bf:15,128` |
| **行号** | `Ln:` | 当前执行的行号 | `Ln:125` |
| **剩余距离** | `DTG:` | 到目标点的距离 | `DTG:5.000,3.000,1.000` |
| **速度** | `FS:` / `F:` | 进给速度/主轴转速 | `FS:500,1200` |
| **引脚状态** | `Pn:` | 触发信号的引脚 | `Pn:XZY` |
| **覆盖** | `Ov:` | 进给/快速/主轴覆盖 | `Ov:100,100,100` |
| **WCO** | `WCO:` | 工件坐标偏移 | `WCO:0.000,0.000,10.500` |
| **WCS** | `WCS:` | 当前工件坐标系 | `WCS:G54` |
| **激活** | `A:` | 主轴/冷却液状态 | `A:SFM` |

---

## 🔍 报告内容详解

### 1. 机器状态 (State)

| 状态 | 说明 | 触发条件 |
|------|------|----------|
| `Idle` | 空闲 | 无任务执行 |
| `Run` | 运行 | 正在执行 G 代码 |
| `Hold:0` | 保持 (减速中) | 按下进给保持 |
| `Hold:1` | 保持 (已停止) | 完全停止 |
| `Homing` | 回零 | 正在执行回零 |
| `Jog` | 点动 | 正在执行点动 |
| `Alarm` | 报警 | 发生报警 |
| `Alarm:1` | 具体报警号 | 带报警代码 |
| `Door:0` | 安全门打开 | 门开关触发 |
| `Door:1` | 安全门关闭中 | 正在关门 |
| `Door:2` | 安全门已关闭 | 关门完成 |
| `Door:3` | 安全门打开中 | 正在开门 |
| `Sleep` | 睡眠 | 低功耗模式 |
| `Check` | 检查模式 | G 代码检查模式 |
| `Tool` | 换刀 | 正在换刀 |

**代码示例 (report.c 第 1206-1257 行)：**
```c
switch (gc_state.tool_change && state == STATE_CYCLE ? STATE_TOOL_CHANGE : state) {
    case STATE_IDLE:
        stream_write("Idle");
        break;
    case STATE_CYCLE:
        stream_write("Run");
        if(sys.probing_state == Probing_Active && settings.status_report.run_substate)
            stream_write(":2"); // 探测中
        break;
    case STATE_HOLD:
        stream_write(appendbuf(2, "Hold:", uitoa((uint32_t)(sys.holding_state - 1))));
        break;
    // ... 其他状态
}
```

### 2. 坐标报告

#### 机械坐标 (MPos)

```
<MPos:100.500,200.300,50.200>
```
- 相对于机器原点的坐标
- 包含所有工件偏移

#### 工件坐标 (WPos) - **默认**

```
<WPos:10.500,20.300,5.200>
```
- 相对于当前工件坐标系原点
- 已应用 G54-G59 偏移
- 已应用 G92 偏移
- 已应用刀具长度补偿

**配置：**
- `$676` bit 0 = 0: 使用 WPos (默认)
- `$676` bit 0 = 1: 使用 MPos

**代码示例 (report.c 第 1269-1281 行)：**
```c
if(!settings.status_report.machine_position) {
    // 应用工件坐标偏移和刀具长度补偿
    for(idx = 0; idx < N_AXIS; idx++) {
        wco[idx] = gc_get_offset(idx, true);
        print_position[idx] -= wco[idx];
    }
}

// 报告坐标
stream_write(settings.status_report.machine_position ? "|MPos:" : "|WPos:");
stream_write(get_axis_values(print_position));
```

### 3. 缓冲区状态 (Bf)

```
|Bf:15,128
```
- **第一个数字**: 规划器可用缓冲区数量
- **第二个数字**: 串口接收缓冲区可用字节数

**说明：**
- 规划器缓冲区：用于存储预计算的运动块
- 串口缓冲区：用于存储待处理的 G 代码行
- 数值越大，表示缓冲区越空闲

**代码示例 (report.c 第 1284-1290 行)：**
```c
if(settings.status_report.buffer_state) {
    stream_write("|Bf:");
    stream_write(uitoa((uint32_t)plan_get_block_buffer_available()));
    stream_write(uitoa(hal.stream.get_rx_buffer_free()));
}
```

### 4. 进给速度和主轴转速 (FS)

```
|FS:500,1200
```
- **500**: 当前实际进给速度 (mm/min)
- **1200**: 当前实际主轴转速 (RPM)

**代码示例 (report.c 第 1314-1322 行)：**
```c
if(settings.status_report.feed_speed) {
    if(spindle_0->cap.variable) {
        stream_write(appendbuf(2, "|FS:", get_rate_value(st_get_realtime_rate())));
        stream_write(appendbuf(2, ",", uitoa(spindle_0_state.on ? lroundf(spindle_0->param->rpm_overridden) : 0)));
    } else
        stream_write(appendbuf(2, "|F:", get_rate_value(st_get_realtime_rate())));
}
```

### 5. 引脚状态 (Pn)

```
|Pn:XZY
```
表示以下引脚被触发：
- `X`: X 轴限位触发
- `Y`: Y 轴限位触发
- `Z`: Z 轴限位触发
- `P`: 探针触发
- `D`: 安全门打开
- `H`: 进给保持
- `S`: 循环启动
- `R`: 复位
- `E`: 急停
- `A`: A 轴限位
- `B`: B 轴限位
- `C`: C 轴限位

**代码示例 (report.c 第 1377-1392 行)：**
```c
if((lim_pin_state.value && !ctrl_pin_state.limits_override) || ctrl_pin_state.value) {
    char *append = &buf[4];
    strcpy(buf, "|Pn:");
    
    if(lim_pin_state.value && !ctrl_pin_state.limits_override)
        append = axis_signals_tostring(append, lim_pin_state);
    
    if(ctrl_pin_state.value)
        append = control_signals_tostring(append, ctrl_pin_state);
    
    *append = '\0';
    stream_write(buf);
}
```

### 6. 覆盖值 (Ov)

```
|Ov:100,100,100
```
- **第一个 100**: 进给倍率 (%)
- **第二个 100**: 快速移动倍率 (%)
- **第三个 100**: 主轴倍率 (%)

**代码示例 (report.c 第 1445-1449 行)：**
```c
if(report->flags.overrides) {
    stream_write(appendbuf(2, "|Ov:", uitoa((uint32_t)sys.override.feed_rate)));
    stream_write(appendbuf(2, ",", uitoa((uint32_t)sys.override.rapid_rate)));
    stream_write(appendbuf(2, ",", uitoa((uint32_t)spindle_0->param->override_pct)));
}
```

### 7. 工件坐标偏移 (WCO)

```
|WCO:0.000,0.000,10.500
```
- 当前应用的工件坐标偏移量
- 包括 G54-G59、G92、刀具长度补偿

**代码示例 (report.c 第 1428-1438 行)：**
```c
if(report->flags.wco) {
    if(settings.status_report.machine_position) {
        for(idx = 0; idx < N_AXIS; idx++)
            wco[idx] = gc_get_offset(idx, true);
    }
    stream_write("|WCO:");
    stream_write(get_axis_values(wco));
}
```

### 8. 激活状态 (A)

```
|A:SFM
```
- `S`: 主轴顺时针 (M3)
- `C`: 主轴逆时针 (M4)
- `F`: 冷却液 Flood (M8)
- `M`: 冷却液 Mist (M7)

**代码示例 (report.c 第 1457-1475 行)：**
```c
if(report->flags.spindle || report->flags.coolant || gc_state.tool_change) {
    coolant_state_t cl_state = hal.coolant.get_state();
    char *append = &buf[3];
    strcpy(buf, "|A:");
    
    if (spindle_0_state.on)
        *append++ = spindle_0_state.ccw ? 'C' : 'S';
    
    if (cl_state.flood)
        *append++ = 'F';
    
    if (cl_state.mist)
        *append++ = 'M';
    
    *append = '\0';
    stream_write(buf);
}
```

---

## ⚙️ 配置参数

### $676 - 状态报告掩码 (Status Report Mask)

**位定义：**

| Bit | 值 | 功能 | 默认 |
|-----|----|------|------|
| 0 | 1 | 使用机械坐标 (MPos) | 0 (使用 WPos) |
| 1 | 2 | 报告缓冲区状态 | 1 |
| 2 | 4 | 报告行号 | 0 |
| 3 | 8 | 报告剩余距离 (DTG) | 0 |
| 4 | 16 | 报告进给/转速 | 1 |
| 5 | 32 | 报告引脚状态 | 1 |
| 6 | 64 | 报告覆盖值 | 1 |
| 7 | 128 | 报告 WCO | 1 |
| 8 | 256 | 报告 WCS | 0 |
| 9 | 512 | 运行子状态 | 1 |
| 10 | 1024 | 报警子状态 | 1 |

**配置示例：**
```gcode
; 完整报告 (所有功能启用)
$676=1023

; 最小报告 (仅坐标)
$676=0

; 默认配置 (常用功能)
$676=255
```

### $677 - 报告间隔 (Report Interval)

**说明：**
- 设置自动报告的时间间隔 (毫秒)
- 0 = 禁用自动报告
- 默认值：50-100ms

**配置示例：**
```gcode
$677=100    ; 每 100ms 报告一次
$677=0      ; 禁用自动报告
```

### 实时命令控制

**启用/禁用特定报告内容：**
```
[2:128]   ; 启用 WCO 报告
[2:64]    ; 禁用 WCO 报告
[2:32]    ; 启用引脚状态报告
[2:16]    ; 禁用引脚状态报告
```

---

## 📊 报告频率控制

### 自动报告频率

grblHAL 根据机器状态动态调整报告频率：

| 状态 | 频率 | 说明 |
|------|------|------|
| **Idle** | 低频率 | 约 1-2 Hz |
| **Run** | 高频率 | 5-20 Hz |
| **Hold** | 低频率 | 约 1 Hz |
| **Jog** | 高频率 | 5-10 Hz |

### 刷新计数器

**WCO (工件坐标偏移) 刷新：**
```c
// report.c 第 1413-1426 行
if(report->flags.wco) {
    report->wco_counter = state & (STATE_HOMING|STATE_CYCLE|STATE_HOLD|STATE_JOG|STATE_SAFETY_DOOR)
                           ? (REPORT_WCO_REFRESH_BUSY_COUNT - 1) // 忙碌时慢刷新
                           : (REPORT_WCO_REFRESH_IDLE_COUNT - 1); // 空闲时快刷新
}
```

**覆盖值刷新：**
```c
// report.c 第 1395-1408 行
if(report->flags.overrides) {
    report->override_counter = state & (STATE_HOMING|STATE_CYCLE|STATE_HOLD|STATE_JOG|STATE_SAFETY_DOOR)
                                ? (REPORT_OVERRIDE_REFRESH_BUSY_COUNT - 1)
                                : (REPORT_OVERRIDE_REFRESH_IDLE_COUNT - 1);
}
```

### 手动查询

**发送 `?` 命令立即获取状态：**
```
?
<Idle|MPos:0.000,0.000,0.000|Bf:16,128|FS:0,0>
```

**代码位置 (protocol.c 第 625 行)：**
```c
if (rt_exec & EXEC_STATUS_REPORT)
    report_realtime_status(hal.stream.write_all, &hal.stream.report);
```

---

## 🔌 接口类型

### 支持的接口

grblHAL 支持多种通信接口：

| 接口 | 类型 | 速度 | 说明 |
|------|------|------|------|
| **UART** | 串口 | 最高 921600bps | 最常用 |
| **USB CDC** | 虚拟串口 | 最高 12Mbps | 速度最快 |
| **Ethernet** | 网络 | 100Mbps | 远程控制 |
| **WiFi** | 无线网络 | 可变 | 无线控制 |
| **Bluetooth** | 蓝牙 | 可变 | 短距离无线 |
| **CAN bus** | 现场总线 | 最高 1Mbps | 工业应用 |

### 接口配置

**UART 配置示例 (my_machine.h)：**
```c
#define SERIAL_PORT 1       // 使用 USART1
#define BAUD_RATE 115200    // 波特率 115200
```

**USB CDC 配置 (my_machine.h)：**
```c
#define USB_SERIAL_CDC 1    // 启用 USB CDC
```

### 数据发送

**代码示例 (report.c 第 206-226 行)：**
```c
FLASHMEM static status_code_t report_status_message (status_code_t status)
{
    if(status == Status_Handled)
        status = Status_OK;

    if(hal.stream.is_connected()) {
        if(status == Status_OK)
            hal.stream.write("ok" ASCII_EOL);
        else
            hal.stream.write(appendbuf(3, "error:", uitoa((uint32_t)status), ASCII_EOL));
    }

    return status;
}
```

---

## 💡 使用示例

### 示例 1：基本状态监控

**发送：**
```
?
```

**接收：**
```
<Run|WPos:10.500,20.300,5.200|FS:500,1200>
```

### 示例 2：完整状态报告

**发送：**
```
?
```

**接收：**
```
<Run|WPos:100.250,50.125,10.000|Bf:12,256|Ln:125|DTG:5.000,3.000,1.000|FS:800,2400|Pn:XYZ|Ov:100,100,100|WCO:0.000,0.000,10.500|A:S>
```

### 示例 3：报警状态

**发送：**
```
?
```

**接收：**
```
<Alarm:1|WPos:0.000,0.000,0.000>
```

### 示例 4：探针触发

**发送：**
```
G38.2 Z-10 F50
```

**接收 (探针触发时)：**
```
<Run:2|WPos:0.000,0.000,-5.250|Pn:P>
[PRB:0.000,0.000,-5.250:1]
```

### 示例 5：进给保持

**发送：**
```
! (进给保持)
```

**接收：**
```
<Hold:0|WPos:50.000,30.000,5.000|FS:0,1200>
<Hold:1|WPos:50.000,30.000,5.000|FS:0,1200>
```

### 示例 6：上位机解析

**Python 解析示例：**
```python
import re

def parse_status_report(report):
    pattern = r'<([^|>]+)(?:\|([^|>]+))?(?:\|([^|>]+))?>'
    match = re.match(pattern, report)
    
    if match:
        state = match.group(1)
        coords = match.group(2)
        extra = match.group(3)
        
        print(f"状态：{state}")
        print(f"坐标：{coords}")
        print(f"其他：{extra}")

# 示例
parse_status_report("<Run|WPos:10.500,20.300,5.200|FS:500,1200>")
```

**输出：**
```
状态：Run
坐标：WPos:10.500,20.300,5.200
其他：FS:500,1200
```

---

## ❓ 常见问题

### Q1: 如何启用自动状态报告？

**A:** 设置报告间隔：
```gcode
$677=100    ; 每 100ms 报告一次
```

### Q2: 如何切换 MPos/WPos？

**A:** 修改 $676 的 bit 0：
```gcode
$676=1      ; 使用 MPos
$676=0      ; 使用 WPos (默认)
```

### Q3: 报告频率太低怎么办？

**A:** 
1. 减小报告间隔：
   ```gcode
   $677=50   ; 50ms 报告一次
   ```
2. 启用更多实时内容：
   ```
   [2:128]   ; 启用 WCO 报告
   ```

### Q4: 报告频率太高影响性能怎么办？

**A:** 
1. 增大报告间隔：
   ```gcode
   $677=200  ; 200ms 报告一次
   ```
2. 禁用不必要的内容：
   ```gcode
   $676=0    ; 仅报告基本坐标
   ```

### Q5: 为什么收不到状态报告？

**A:** 检查以下几点：
1. 确认接口已连接：
   ```gcode
   $I      ; 查看连接状态
   ```
2. 确认报告间隔设置：
   ```gcode
   $677    ; 查看报告间隔
   ```
3. 手动查询测试：
   ```
   ?       ; 发送查询命令
   ```

### Q6: 如何解析状态报告？

**A:** 使用正则表达式或字符串分割：

**JavaScript 示例：**
```javascript
function parseStatus(report) {
    const parts = report.slice(1, -1).split('|');
    const state = parts[0];
    const data = {};
    
    parts.slice(1).forEach(part => {
        const [key, value] = part.split(':');
        data[key] = value;
    });
    
    return { state, data };
}

// 使用
const result = parseStatus("<Run|WPos:10,20,5|FS:500,1200>");
console.log(result);
// { state: "Run", data: { WPos: "10,20,5", FS: "500,1200" } }
```

### Q7: 实时报告会影响加工性能吗？

**A:** 
- **轻微影响**：报告生成需要少量 CPU 时间
- **优化建议**：
  1. 使用适当的报告频率 (50-100ms)
  2. 仅启用必要的报告内容
  3. 使用高速接口 (USB CDC > UART)
  4. 避免过高的波特率导致数据丢失

### Q8: 如何自定义报告格式？

**A:** 修改 `report.c` 中的 `report_realtime_status()` 函数：

```c
// report.c 第 1187 行
void report_realtime_status (stream_write_ptr stream_write, status_report_tracking_t *report)
{
    // 自定义报告内容
    stream_write("<");
    stream_write(state);
    stream_write("|");
    
    // 添加自定义字段
    stream_write("Custom:");
    stream_write(your_data);
    
    stream_write(">");
}
```

---

## 🔧 调试技巧

### 1. 查看完整报告内容

```gcode
$676=1023   ; 启用所有报告内容
$677=50     ; 50ms 报告一次
```

### 2. 监控特定信号

```gcode
; 仅监控引脚状态
$676=32     ; 启用引脚状态报告
```

### 3. 测试不同状态

```gcode
$H          ; 测试回零状态报告
G0 X100     ; 测试运行状态报告
!           ; 测试保持状态报告
~           ; 测试恢复状态报告
```

### 4. 使用终端软件

推荐终端软件：
- **PuTTY** (Windows)
- **Screen** (Linux/Mac)
- **CoolTerm** (跨平台)
- **GrblPlotter** (专用)

---

## 📈 性能优化

### 报告频率建议

| 应用场景 | 推荐频率 | $677 值 |
|---------|---------|--------|
| **高速加工** | 10-20 Hz | 50-100ms |
| **普通加工** | 5-10 Hz | 100-200ms |
| **雕刻/激光** | 10-20 Hz | 50-100ms |
| **3D 打印** | 5-10 Hz | 100-200ms |
| **监控/调试** | 20-50 Hz | 20-50ms |
| **空闲监控** | 1-2 Hz | 500-1000ms |

### 数据量优化

**最小报告 (仅坐标)：**
```gcode
$676=0      ; 仅报告坐标
$677=100    ; 100ms 一次
```

**标准报告 (推荐)：**
```gcode
$676=255    ; 坐标 + 缓冲区 + 速度 + 引脚
$677=100    ; 100ms 一次
```

**完整报告 (调试用)：**
```gcode
$676=1023   ; 所有内容
$677=50     ; 50ms 一次
```

---

**文档版本**: 1.0  
**创建日期**: 2026-05-21  
**适用固件**: grblHAL for STM32F4xx  
**参考**: `report.c`, `protocol.c`, `settings.h`

---

*本文档基于 grblHAL 源代码生成，具体配置请参考实际硬件文档。*
