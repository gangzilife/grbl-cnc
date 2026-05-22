# grblHAL 回零逻辑完全指南

本文档详细说明 grblHAL 的回零（Homing）工作原理，特别是电机如何知道朝哪个方向转动来寻找限位开关。

**适用版本**: grblHAL 1.1f+  
**硬件平台**: STM32F4xx  
**最后更新**: 2026-05-21

---

## 📋 目录

1. [回零概述](#回零概述)
2. [回零方向确定](#回零方向确定)
3. [回零循环过程](#回零循环过程)
4. [配置参数](#配置参数)
5. [回零算法详解](#回零算法详解)
6. [常见问题](#常见问题)

---

## 🔄 回零概述

### 核心问题

**问题：** 回零时，电机怎么知道朝哪个方向转动去寻找限位开关？

**答案：** grblHAL 通过 **`$23` (Homing Direction Mask)** 配置参数来预先定义每个轴的回零方向！

### 回零三阶段

grblHAL 的回零过程分为三个阶段：

```
阶段 1: 快速搜索 (Seek)
  ↓
  以较快速度向限位开关方向移动
  直到触发限位开关
  
阶段 2: 回退 (Pull-off)
  ↓
  从限位开关退回一小段距离
  确保开关释放
  
阶段 3: 精确定位 (Locate)
  ↓
  以较慢速度再次接近限位开关
  精确触发点作为机械零点
```

### 代码位置

**核心文件：**
- [`machine_limits.c`](file:///d:/code/00.others/grblHAL/STM32F4xx/grbl/machine_limits.c) - 回零运动控制
- [`config.h`](file:///d:/code/00.others/grblHAL/STM32F4xx/grbl/config.h) - 回零配置参数
- [`settings.h`](file:///d:/code/00.others/grblHAL/STM32F4xx/grbl/settings.h) - 回零设置结构

**关键函数：**
```c
// machine_limits.c 第 262 行
FLASHMEM static bool homing_cycle (axes_signals_t cycle, axes_signals_t auto_square)
{
    // 回零循环实现
}
```

---

## 🧭 回零方向确定

### `$23` - 回零方向掩码 (Homing Direction Mask)

**这是关键参数！** grblHAL 使用 `$23` 来预先定义每个轴的回零方向。

#### 位定义

| Bit | 轴 | 值=0 | 值=1 |
|-----|---|------|------|
| 0 | X 轴 | 向**正**方向回零 | 向**负**方向回零 |
| 1 | Y 轴 | 向**正**方向回零 | 向**负**方向回零 |
| 2 | Z 轴 | 向**正**方向回零 | 向**负**方向回零 |
| 3 | A 轴 | 向**正**方向回零 | 向**负**方向回零 |
| 4 | B 轴 | 向**正**方向回零 | 向**负**方向回零 |
| 5 | C 轴 | 向**正**方向回零 | 向**负**方向回零 |

#### 配置示例

```gcode
; 所有轴向负方向回零（最常见）
$23=7     ; X|Y|Z 都向负方向 (1+2+4=7)

; 仅 Z 轴向负方向回零
$23=4     ; 仅 Z 轴 (4)

; X 和 Z 轴向负方向回零
$23=5     ; X|Z (1+4=5)

; 所有轴向正方向回零
$23=0     ; 不设置任何位

; 默认值
$23=0     ; 默认向正方向回零
```

### 源码定义

**config.h 第 1602-1608 行：**
```c
/*! @name $23 - Setting_HomingDirMask
\brief \ref axismask to control the direction of motion during the locate portion of a homing cycle.
Set bits in the mask results in movement in negative direction.
Unset bits in the mask results in movement in positive direction.
*/
///@{
#if !defined DEFAULT_HOMING_DIR_MASK || defined __DOXYGEN__
#define DEFAULT_HOMING_DIR_MASK 0  // 默认向正方向回零
#endif
///@}
```

### 方向判断逻辑

**machine_limits.c 第 362-367 行：**
```c
// Set target direction based on cycle mask and homing cycle approach state.
if(bit_istrue(settings.homing.dir_mask.value, bit(idx)))
    target.values[idx] = mode == HomingMode_Pulloff ? distance.values[idx] : - distance.values[idx];
else
    target.values[idx] = mode == HomingMode_Pulloff ? - distance.values[idx] : distance.values[idx];
```

**逻辑解释：**

| `$23` 设置 | 搜索阶段 (Seek) | 回退阶段 (Pull-off) | 定位阶段 (Locate) |
|-----------|----------------|-------------------|-----------------|
| **Bit=0** (正方向) | 向**正**移动 | 向**负**移动 | 向**正**移动 |
| **Bit=1** (负方向) | 向**负**移动 | 向**正**移动 | 向**负**移动 |

---

## 🔄 回零循环过程

### 完整回零流程

```
1. 初始化
   ├─ 检查限位开关状态
   ├─ 设置回零距离和速度
   └─ 设置回零方向 ($23)
   
2. 搜索阶段 (Seek)
   ├─ 以快速进给率移动
   ├─ 方向由 $23 决定
   ├─ 直到触发限位开关
   └─ 记录触发位置
   
3. 回退阶段 (Pull-off)
   ├─ 反向移动一小段距离
   ├─ 确保限位开关释放
   └─ 准备精确定位
   
4. 定位阶段 (Locate)
   ├─ 以慢速进给率移动
   ├─ 再次接近限位开关
   ├─ 精确触发点作为零点
   └─ 设置机械坐标
   
5. 完成
   ├─ 设置机械零点
   ├─ 启用软限位
   └─ 返回 Idle 状态
```

### 代码实现

**machine_limits.c 第 262-549 行：**
```c
FLASHMEM static bool homing_cycle (axes_signals_t cycle, axes_signals_t auto_square)
{
    uint_fast8_t n_cycle = (2 * settings.homing.locate_cycles + 1);
    homing_mode_t mode = HomingMode_Seek;
    
    // 三阶段循环：Seek → Pull-off → Locate → Pull-off → Locate ...
    do {
        // 1. 设置目标位置和方向
        idx = N_AXIS;
        do {
            if(bit_istrue(cycle.mask, bit(--idx))) {
                // 根据 $23 设置方向
                if(bit_istrue(settings.homing.dir_mask.value, bit(idx)))
                    target.values[idx] = mode == HomingMode_Pulloff ? distance.values[idx] : - distance.values[idx];
                else
                    target.values[idx] = mode == HomingMode_Pulloff ? - distance.values[idx] : distance.values[idx];
            }
        } while(idx);
        
        // 2. 执行运动
        plan_buffer_line(target.values, &plan_data);
        st_wake_up();
        
        // 3. 等待限位触发或完成
        do {
            homing_state = hal.homing.get_state();
            
            // 检查限位开关
            if((axislock.mask & step_pin[idx]) && (homing_state.mask & bit(idx))) {
                axislock.mask &= ~bit(idx);  // 锁定已触发的轴
            }
            
            // 检查中断
            if(sys.rt_exec_state & EXEC_RESET) {
                system_set_exec_alarm(Alarm_HomingFailReset);
                return false;
            }
        } while(axislock.mask & AXES_BITMASK);
        
        // 4. 切换到下一阶段
        mode = mode == HomingMode_Pulloff ? HomingMode_Locate : HomingMode_Pulloff;
        
    } while(homing_rate_sqr > 0.0f && cycle.mask && n_cycle-- > 0);
    
    // 5. 设置机械零点
    limits_set_machine_positions(cycle);
    
    return true;
}
```

---

## ⚙️ 配置参数

### 核心参数

| ID | 名称 | 默认值 | 说明 |
|----|------|--------|------|
| `$23` | Homing direction | 0 | 回零方向掩码 |
| `$27` | Homing pull-off | 2.0 mm | 回退距离 |
| `$130` | X max travel | -200 mm | X 轴最大行程 |
| `$131` | Y max travel | -200 mm | Y 轴最大行程 |
| `$132` | Z max travel | -200 mm | Z 轴最大行程 |

### 回零速度参数

| ID | 名称 | 默认值 | 说明 |
|----|------|--------|------|
| `$140` | X homing feed | 25 mm/min | X 轴回零进给率 |
| `$141` | Y homing feed | 25 mm/min | Y 轴回零进给率 |
| `$142` | Z homing feed | 25 mm/min | Z 轴回零进给率 |
| `$150` | X homing seek | 500 mm/min | X 轴回零搜索率 |
| `$151` | Y homing seek | 500 mm/min | Y 轴回零搜索率 |
| `$152` | Z homing seek | 500 mm/min | Z 轴回零搜索率 |

### 回零选项

| ID | 名称 | 默认值 | 说明 |
|----|------|--------|------|
| `$330` | Homing options | 0 | 回零选项掩码 |
| `$392` | Door spindle on delay | 5.0 s | 安全门主轴延迟 |

### 编译时配置

**config.h 中的默认值：**
```c
// 回零方向掩码（第 1606 行）
#define DEFAULT_HOMING_DIR_MASK 0  // 默认向正方向

// 回零启用（第 893 行）
#define DEFAULT_HOMING_ENABLE Off  // 默认禁用

// 回零循环次数（第 415 行）
#define HOMING_LOCATE_CYCLES 1  // 定位循环次数

// 回零搜索标量（第 415 行）
#define HOMING_AXIS_SEARCH_SCALAR 1.5  // 搜索距离倍率

// 回零定位标量（第 423 行）
#define HOMING_AXIS_LOCATE_SCALAR 10.0  // 定位距离倍率
```

---

## 🔍 回零算法详解

### 阶段 1：快速搜索 (Seek)

**目标：** 快速找到限位开关

**代码 (machine_limits.c 第 362-367 行)：**
```c
// 设置搜索方向
if(bit_istrue(settings.homing.dir_mask.value, bit(idx))) {
    // $23 的 bit=1：向负方向搜索
    target.values[idx] = - distance.values[idx];
} else {
    // $23 的 bit=0：向正方向搜索
    target.values[idx] = distance.values[idx];
}
```

**搜索距离计算：**
```c
// 使用最大行程 × 搜索标量 (1.5)
distance.values[idx] = settings.axis[idx].max_travel * (-HOMING_AXIS_SEARCH_SCALAR);

// 示例：X 轴最大行程 200mm，搜索距离 = 200 × 1.5 = 300mm
```

**运动特点：**
- 使用 **快速进给率** (Homing Seek Rate)
- 移动距离 = 最大行程 × 1.5
- 确保即使从最远端也能触发限位

### 阶段 2：回退 (Pull-off)

**目标：** 释放限位开关，准备精确定位

**代码 (machine_limits.c 第 485-488 行)：**
```c
// 反向移动
mode = mode == HomingMode_Pulloff ? HomingMode_Locate : HomingMode_Pulloff;

// 回退距离 = 回退设置 × 定位标量
distance.values[idx] = homing_pulloff.values[idx] * HOMING_AXIS_LOCATE_SCALAR;
```

**回退距离：**
```c
// 默认回退距离 2mm × 标量 10 = 20mm
distance = $27 × 10.0 = 20mm
```

### 阶段 3：精确定位 (Locate)

**目标：** 精确找到限位开关触发点

**代码 (machine_limits.c 第 362-367 行)：**
```c
// 定位阶段再次向限位方向移动
if(bit_istrue(settings.homing.dir_mask.value, bit(idx))) {
    target.values[idx] = distance.values[idx];  // 负方向
} else {
    target.values[idx] = - distance.values[idx]; // 正方向
}
```

**运动特点：**
- 使用 **慢速进给率** (Homing Feed Rate)
- 移动距离短（仅回退距离）
- 精确捕捉触发点

### 方向切换逻辑

**完整的方向变化：**

| 阶段 | $23 bit=0 (正方向) | $23 bit=1 (负方向) |
|------|-------------------|-------------------|
| **Seek (搜索)** | 向**正**快速移动 | 向**负**快速移动 |
| **Pull-off (回退)** | 向**负**移动 | 向**正**移动 |
| **Locate (定位)** | 向**正**慢速移动 | 向**负**慢速移动 |

### 机械零点设置

**machine_limits.c 第 535-542 行：**
```c
// 设置机械零点
#ifdef KINEMATICS_API
    kinematics.limits_set_machine_positions(cycle);
#else
    limits_set_machine_positions(cycle, true);
#endif

// 设置坐标原点
sys.position[idx] = 0;  // 机械坐标设为 0
sys.homed.mask |= homed.mask;  // 标记已回零
```

---

## 💡 实际应用示例

### 示例 1：标准 CNC 机床

**配置：** 所有限位开关在负方向（最常见）

```gcode
; 回零方向：所有轴向负方向
$23=7     ; X|Y|Z (1+2+4=7)

; 回零速度
$140=25   ; X 轴进给率 25mm/min
$141=25   ; Y 轴进给率 25mm/min
$142=25   ; Z 轴进给率 25mm/min
$150=500  ; X 轴搜索率 500mm/min
$151=500  ; Y 轴搜索率 500mm/min
$152=500  ; Z 轴搜索率 500mm/min

; 回退距离
$27=2.0   ; 回退 2mm

; 启用回零
$330=1    ; 启用回零功能
```

**回零过程：**
```
1. X/Y/Z 轴向负方向快速移动 (500mm/min)
2. 触发限位开关
3. 向正方向回退 2mm
4. 向负方向慢速移动 (25mm/min)
5. 精确触发限位，设为机械零点
```

### 示例 2：限位在正方向

**配置：** 限位开关在正方向

```gcode
; 回零方向：所有轴向正方向
$23=0     ; 不设置任何位

; 其他配置同上
```

**回零过程：**
```
1. X/Y/Z 轴向正方向快速移动 (500mm/min)
2. 触发限位开关
3. 向负方向回退 2mm
4. 向正方向慢速移动 (25mm/min)
5. 精确触发限位，设为机械零点
```

### 示例 3：混合配置

**配置：** X/Y 向负，Z 向正

```gcode
; 回零方向：X 和 Y 向负，Z 向正
$23=3     ; X|Y (1+2=3)

; Z 轴单独配置
$142=25   ; Z 轴进给率
$152=500  ; Z 轴搜索率
```

**回零过程：**
```
X 轴：向负方向回零
Y 轴：向负方向回零
Z 轴：向正方向回零
```

### 示例 4：回零命令

**执行回零：**
```gcode
$H      ; 执行所有轴回零
$H X    ; 仅回零 X 轴
$H Y    ; 仅回零 Y 轴
$H Z    ; 仅回零 Z 轴
$H XY   ; 回零 X 和 Y 轴
```

**查看回零状态：**
```
?       ; 查看状态报告
<Homing|...>  ; 回零中
<Idle|...>    ; 回零完成
```

---

## ❓ 常见问题

### Q1: 回零时电机朝错误方向转动怎么办？

**A:** 修改 `$23` 设置：

```gcode
; 如果 X 轴向错误方向转动
$23=1     ; X 轴向负方向回零

; 如果所有轴都朝错误方向
$23=7     ; X|Y|Z 都向负方向
```

### Q2: 如何确定限位开关在哪个方向？

**A:** 手动测试：

1. **手动移动轴：**
   ```gcode
   G91 G1 X50 F500  ; 向正方向移动 50mm
   ```

2. **观察限位状态：**
   ```
   $PINS  ; 查看引脚状态
   ```

3. **如果触发限位：** 限位在正方向 → `$23=0`
4. **如果没触发：** 限位在负方向 → `$23=1` (X 轴)

### Q3: 回零失败报警怎么办？

**A:** 检查以下几点：

1. **限位开关接线：**
   ```
   $PINS  ; 检查限位状态
   ```

2. **回零方向：**
   ```gcode
   $23=7  ; 确保方向正确
   ```

3. **回零速度：**
   ```gcode
   $150=300  ; 降低搜索速度
   $140=10   ; 降低进给速度
   ```

4. **回零距离：**
   ```gcode
   $130=-200  ; 确保行程设置正确
   ```

### Q4: 回零后坐标不是 0 怎么办？

**A:** 检查机械零点设置：

```gcode
; 强制设置原点
$H      ; 重新回零

; 或手动设置
G10 L2 P0 X0 Y0 Z0  ; 设置 G54 坐标系原点
```

### Q5: 回零后为什么需要回退？

**A:** 回退的作用：

1. **释放限位开关：** 避免持续触发
2. **提高精度：** 从释放状态再次触发更精确
3. **保护开关：** 减少机械磨损
4. **避免误触发：** 防止振动导致再次触发

### Q6: 如何优化回零速度？

**A:** 调整速度参数：

```gcode
; 快速回零（推荐）
$150=800  ; 搜索率提高
$140=50   ; 进给率提高

; 慢速精确回零
$150=200  ; 搜索率降低
$140=10   ; 进给率降低
```

### Q7: 回零时可以中断吗？

**A:** 可以！使用以下命令：

```
!       ; 进给保持（暂停回零）
~       ; 循环启动（继续回零）
Ctrl-X  ; 复位（终止回零）
```

### Q8: 回零必须执行吗？

**A:** 取决于配置：

- **启用硬限位：** 建议回零
- **使用软限位：** 必须回零
- **绝对编码器：** 不需要回零

**检查配置：**
```gcode
$330    ; 查看回零选项
```

---

## 🔧 调试技巧

### 1. 测试回零方向

```gcode
; 手动测试方向
G91 G1 X100 F500  ; 向正方向移动
$PINS             ; 查看限位状态

; 如果触发限位，说明限位在正方向
$23=0             ; 设置向正方向回零

; 如果没触发，说明限位在负方向
$23=1             ; 设置向负方向回零
```

### 2. 监控回零过程

```gcode
; 启用详细状态报告
$676=1023   ; 启用所有报告内容
$677=50     ; 50ms 报告一次

; 执行回零
$H

; 观察状态变化
<Homing|...>
<Run|...>
<Idle|...>
```

### 3. 检查回零结果

```gcode
; 查看机械坐标
?
<MPos:0.000,0.000,0.000|...>

; 查看工件坐标
?
<WPos:0.000,0.000,0.000|...>

; 查看限位状态
$PINS
```

### 4. 回零失败诊断

```gcode
; 查看报警代码
$X      ; 解除报警
$C      ; 查看当前状态

; 检查配置
$23     ; 回零方向
$27     ; 回退距离
$130    ; X 轴行程
$131    ; Y 轴行程
$132    ; Z 轴行程
```

---

## 📊 回零配置检查清单

回零前请确认：

- [ ] **限位开关已安装** - 物理限位开关就位
- [ ] **限位开关接线正确** - 信号连接到正确引脚
- [ ] **限位开关类型正确** - NO/NC 配置正确
- [ ] **回零方向正确** - `$23` 设置正确
- [ ] **回零速度合理** - `$140-$142`, `$150-$152`
- [ ] **行程设置正确** - `$130-$132`
- [ ] **回退距离合适** - `$27=2.0`
- [ ] **回零功能启用** - `$330` 启用
- [ ] **测试回零** - 执行 `$H` 测试

---

**文档版本**: 1.0  
**创建日期**: 2026-05-21  
**适用固件**: grblHAL for STM32F4xx  
**参考**: `machine_limits.c`, `config.h`, `settings.h`

---

*本文档基于 grblHAL 源代码生成，具体配置请参考实际硬件文档。*
