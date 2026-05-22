# grblHAL Flash 地址获取机制详解

本文档详细解释 C 代码如何获取链接脚本中定义的 Flash 存储地址。

## 📌 核心机制：链接脚本符号导出

### 1️⃣ 链接脚本定义（.ld 文件）

在 [STM32F429VGTX_VSEND_FLASH.ld](file://d:\code\00.others\grblHAL\STM32F4xx\STM32F429VGTX_VSEND_FLASH.ld) 中：

```ld
MEMORY
{
  FLASH       (rx)  : ORIGIN = 0x08000000, LENGTH = 1024K - 128K
  EEPROM_EMUL (xrw) : ORIGIN = 0x080E0000, LENGTH = 128K
}

/* 导出两个符号给 C 代码使用 */
_EEPROM_Emul_Start = ORIGIN(EEPROM_EMUL);      // = 0x080E0000
_EEPROM_Emul_Sector = 11;                      // Flash 扇区号
```

**关键点：**
- `_EEPROM_Emul_Start`：EEPROM 仿真区的**起始地址**（0x080E0000）
- `_EEPROM_Emul_Sector`：对应的**Flash 扇区编号**（第 11 扇区）

---

### 2️⃣ C 代码声明（flash.c）

在 [Src/flash.c](file://d:\code\00.others\grblHAL\STM32F4xx\Src\flash.c) 中：

```c
// 第 33-34 行
extern void *_EEPROM_Emul_Start;     // 声明外部符号（链接器提供）
extern uint8_t _EEPROM_Emul_Sector;  // 声明外部符号（链接器提供）
```

**注意：**
- 使用 `extern` 声明，告诉编译器这些符号在**其他地方定义**
- 链接器会在链接阶段将这些符号解析为实际的地址值

---

### 3️⃣ 实际使用方式

#### 方式 A：直接作为指针使用

```c
bool memcpy_from_flash (uint8_t *dest)
{
    // &_EEPROM_Emul_Start 取地址 = 0x080E0000
    memcpy(dest, &_EEPROM_Emul_Start, hal.nvs.size);
    return true;
}
```

**解析：**
- `_EEPROM_Emul_Start` 本身是一个**链接器符号**
- `&_EEPROM_Emul_Start` 获取该符号的**地址值** = `0x080E0000`
- 相当于：`memcpy(dest, (void *)0x080E0000, hal.nvs.size)`

#### 方式 B：用于 Flash 擦除操作

```c
bool memcpy_to_flash (uint8_t *source)
{
    static FLASH_EraseInitTypeDef erase = {
        .Banks = FLASH_BANK_1,
        .Sector = (uint32_t)&_EEPROM_Emul_Sector,  // 扇区号 = 11
        .TypeErase = FLASH_TYPEERASE_SECTORS,
        .NbSectors = 1,
        .VoltageRange = FLASH_VOLTAGE_RANGE_3
    };

    uint32_t address = (uint32_t)&_EEPROM_Emul_Start;  // 地址 = 0x080E0000
    
    // 编程 Flash...
}
```

---

## 🔍 链接器工作原理

### 符号解析过程

```
编译阶段：
┌─────────────────┐
│ flash.c         │
│ extern void *_EEPROM_Emul_Start;  ← 编译器：这个符号在哪？
└─────────────────┘
         ↓
链接阶段：
┌─────────────────┐      ┌──────────────────┐
│ flash.o         │ +    │ STM32F429VGTX_   │
│ (未解析符号)    │      │ VSEND_FLASH.ld   │
└─────────────────┘      └──────────────────┘
         ↓                        ↓
    ┌─────────────────────────────────┐
    │ 链接器查找 .ld 文件中的符号定义   │
    │ _EEPROM_Emul_Start = 0x080E0000 │
    └─────────────────────────────────┘
         ↓
┌─────────────────────────────┐
│ 最终可执行文件              │
│ &_EEPROM_Emul_Start = 0x080E0000 │
└─────────────────────────────┘
```

---

## 📊 STM32F4 的 Flash 扇区映射

以 STM32F429VGTX（1MB Flash）为例：

| 扇区号 | 地址范围 | 大小 | 用途 |
|--------|----------|------|------|
| 0 | 0x08000000 - 0x08003FFF | 16KB | 中断向量表 |
| 1 | 0x08004000 - 0x08007FFF | 16KB | 程序代码 |
| 2 | 0x08008000 - 0x0800BFFF | 16KB | 程序代码 |
| 3 | 0x0800C000 - 0x0800FFFF | 16KB | 程序代码 |
| 4 | 0x08010000 - 0x0801FFFF | 64KB | 程序代码 |
| 5 | 0x08020000 - 0x0803FFFF | 128KB | 程序代码 |
| 6 | 0x08040000 - 0x0805FFFF | 128KB | 程序代码 |
| 7 | 0x08060000 - 0x0807FFFF | 128KB | 程序代码 |
| 8 | 0x08080000 - 0x0809FFFF | 128KB | 程序代码 |
| 9 | 0x080A0000 - 0x080BFFFF | 128KB | 程序代码 |
| 10 | 0x080C0000 - 0x080DFFFF | 128KB | 程序代码 |
| **11** | **0x080E0000 - 0x080FFFFF** | **128KB** | **EEPROM 仿真区** ← |

---

## 💡 为什么要导出扇区号？

STM32F4 的 Flash 操作是以**扇区**为单位的：

```c
// HAL Flash 擦除函数需要扇区号
HAL_FLASHEx_Erase(&erase, &error);

// erase 结构体中的 Sector 字段需要扇区编号
typedef struct {
    uint32_t Sector;        // 扇区号（0-11）
    uint32_t TypeErase;     // 擦除类型
    uint32_t VoltageRange;  // 电压范围
    // ...
} FLASH_EraseInitTypeDef;
```

链接脚本中直接定义扇区号，避免在 C 代码中硬编码：

```ld
_EEPROM_Emul_Sector = 11;  // 直接在链接脚本中定义
```

---

## 🔧 修改存储位置的方法

### 方法 1：修改链接脚本（推荐）

编辑 [STM32F429VGTX_VSEND_FLASH.ld](file://d:\code\00.others\grblHAL\STM32F4xx\STM32F429VGTX_VSEND_FLASH.ld)：

```ld
MEMORY
{
  /* 调整 Flash 分配：程序 896KB，EEPROM 128KB */
  FLASH       (rx)  : ORIGIN = 0x08000000, LENGTH = 1024K - 128K
  EEPROM_EMUL (xrw) : ORIGIN = 0x080E0000, LENGTH = 128K
}

_EEPROM_Emul_Start = ORIGIN(EEPROM_EMUL);
_EEPROM_Emul_Sector = 11;  // 根据地址修改扇区号
```

### 方法 2：使用不同的链接脚本

grblHAL 提供了多种链接脚本配置：

- `STM32F429VGTX_FLASH.ld` - 标准配置
- `STM32F429VGTX_NONVS_FLASH.ld` - 禁用 NVS
- `STM32F429VGTX_BL32K_FLASH.ld` - 保留 32KB Bootloader
- `STM32F429VGTX_VSEND_FLASH.ld` - 当前使用的配置

### 方法 3：启用外部 EEPROM

在 [my_machine.h](file://d:\code\00.others\grblHAL\STM32F4xx\Inc\my_machine.h) 中：

```c
#define EEPROM_ENABLE 1  // 启用外部 I2C EEPROM
```

这样会使用外部 EEPROM，而不占用 Flash 空间。

---

## 📝 完整的地址映射流程

```
1. 链接脚本定义
   STM32F429VGTX_VSEND_FLASH.ld
   ├─ MEMORY { EEPROM_EMUL : ORIGIN = 0x080E0000 }
   ├─ _EEPROM_Emul_Start = 0x080E0000
   └─ _EEPROM_Emul_Sector = 11
   
   ↓
   
2. C 代码声明
   flash.c
   ├─ extern void *_EEPROM_Emul_Start;
   └─ extern uint8_t _EEPROM_Emul_Sector;
   
   ↓
   
3. 链接器解析
   将符号解析为实际地址值
   
   ↓
   
4. 运行时使用
   flash.c
   ├─ memcpy(dest, &_EEPROM_Emul_Start, size);  // 读取 Flash
   └─ HAL_FLASH_Program(address, data);         // 写入 Flash
```

---

## ⚠️ 注意事项

### 1. 地址对齐
Flash 操作需要地址对齐到字边界（4 字节）：

```c
// nvs_buffer.c 第 236 行
uint8_t *start_address = (uint8_t *)((uintptr_t)(mem_address - 1) | 0x03) + 1;
// 对齐到字边界
```

### 2. 扇区大小
不同扇区大小不同，修改地址时要确保不跨越扇区边界：

```
扇区 0-3：16KB
扇区 4：   64KB
扇区 5-11：128KB
```

### 3. 最小存储大小
grblHAL 要求至少 1024 字节的 NVS 空间：

```c
// nvs.h 第 28 行
#ifndef NVS_SIZE
#define NVS_SIZE 2048  // 默认 2KB
#endif
```

---

## 🎯 总结

grblHAL 通过**链接脚本符号导出**机制，将 Flash 地址信息从链接脚本传递到 C 代码：

1. **链接脚本**定义地址和扇区号符号
2. **C 代码**使用 `extern` 声明这些符号
3. **链接器**在链接阶段解析符号为实际地址
4. **运行时**C 代码通过取地址运算符 `&` 获取地址值

这种方式**避免了硬编码**，使得修改存储位置只需更改链接脚本，无需修改 C 代码！

---

## 📚 相关文件

- [STM32F429VGTX_VSEND_FLASH.ld](file://d:\code\00.others\grblHAL\STM32F4xx\STM32F429VGTX_VSEND_FLASH.ld) - 链接脚本
- [Src/flash.c](file://d:\code\00.others\grblHAL\STM32F4xx\Src\flash.c) - Flash 操作实现
- [grbl/nvs.h](file://d:\code\00.others\grblHAL\STM32F4xx\grbl\nvs.h) - NVS 地址定义
- [grbl/nvs_buffer.c](file://d:\code\00.others\grblHAL\STM32F4xx\grbl\nvs_buffer.c) - NVS 缓冲区管理
