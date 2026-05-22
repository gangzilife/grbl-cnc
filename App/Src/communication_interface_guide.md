# grblHAL 通信接口完全指南

本文档详细说明 grblHAL 的通信接口架构，包括 UART、USB、Bluetooth 等接口的实现原理和扩展方法。

**适用版本**: grblHAL 1.1f+  
**硬件平台**: STM32F4xx  
**最后更新**: 2026-05-21

---

## 📋 目录

1. [通信架构概述](#通信架构概述)
2. [流接口定义](#流接口定义)
3. [UART 实现详解](#uart 实现详解)
4. [USB 串口实现](#usb 串口实现)
5. [Bluetooth 实现](#bluetooth 实现)
6. [流切换机制](#流切换机制)
7. [添加新接口](#添加新接口)
8. [代码示例](#代码示例)

---

## 🏗️ 通信架构概述

### 核心设计理念

grblHAL 采用 **统一的流接口抽象层** 来管理所有通信接口：

```
┌─────────────────────────────────────────────────────────┐
│                   应用层 (G 代码解析)                     │
│                    protocol.c / gcode.c                  │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ hal.stream.read / write
                     ▼
┌─────────────────────────────────────────────────────────┐
│                  流管理层 (stream.c)                      │
│            stream_connect / stream_select                │
└────────────────────┬────────────────────────────────────┘
                     │
         ┌───────────┼───────────┬───────────┐
         │           │           │           │
         ▼           ▼           ▼           ▼
    ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
    │  UART  │  │  USB   │  │  BT    │  │ Telnet │
    │ serial.c│  │usb_..c │  │ hc_05.c│  │telnet.c│
    └────────┘  └────────┘  └────────┘  └────────┘
         │           │           │           │
         ▼           ▼           ▼           ▼
    ┌─────────────────────────────────────────────────┐
    │              硬件抽象层 (HAL)                      │
    │         STM32 HAL / USB Device / SPI             │
    └─────────────────────────────────────────────────┘
```

### 关键特性

1. **统一接口** - 所有通信接口使用相同的 `io_stream_t` 结构
2. **热插拔** - 支持运行时切换活动流
3. **多流支持** - 可同时注册多个流，动态切换
4. **实时命令** - 所有流都支持实时命令处理
5. **缓冲管理** - 每个流都有独立的 RX/TX 缓冲区

### 核心文件

| 文件 | 作用 | 说明 |
|------|------|------|
| [`stream.h`](file:///d:/code/00.others/grblHAL/STM32F4xx/grbl/stream.h) | 流接口定义 | 定义 `io_stream_t` 结构和流类型 |
| [`stream.c`](file:///d:/code/00.others/grblHAL/STM32F4xx/grbl/stream.c) | 流管理 | 流注册、连接、切换逻辑 |
| [`serial.c`](file:///d:/code/00.others/grblHAL/STM32F4xx/Src/serial.c) | UART 实现 | STM32 UART 驱动 |
| [`usb_serial.c`](file:///d:/code/00.others/grblHAL/STM32F4xx/Src/usb_serial.c) | USB 实现 | USB CDC 串口驱动 |
| [`hc_05.c`](file:///d:/code/00.others/grblHAL/STM32F4xx/bluetooth/hc_05.c) | Bluetooth 实现 | HC-05 蓝牙驱动 |

---

## 📐 流接口定义

### `io_stream_t` 结构体

**stream.h 第 200-280 行：**
```c
typedef struct io_stream {
    // 流类型和状态
    stream_type_t type;                           // 流类型 (Serial/USB/BT 等)
    uint8_t instance;                             // 实例编号 (UART1/UART2 等)
    io_stream_state_t state;                      // 状态标志
    io_stream_flags_t flags;                      // 能力标志
    
    // 核心 I/O 函数
    stream_read_ptr read;                         // 读取一个字符
    stream_write_ptr write;                       // 写入字符串
    stream_write_char_ptr write_char;             // 写入一个字符
    stream_write_n_ptr write_n;                   // 写入 N 个字符
    
    // 缓冲区管理
    stream_get_rx_buffer_free_ptr get_rx_buffer_free;  // 获取 RX 空闲空间
    stream_get_tx_buffer_count_ptr get_tx_buffer_count; // 获取 TX 数据量
    stream_reset_read_buffer_ptr reset_read_buffer;     // 清空 RX 缓冲区
    stream_reset_write_buffer_ptr reset_write_buffer;   // 清空 TX 缓冲区
    
    // 实时命令处理
    stream_enqueue_rt_command_ptr enqueue_rt_command;   // 入队实时命令
    stream_set_enqueue_rt_handler_ptr set_enqueue_rt_handler; // 设置处理器
    
    // 流控制
    stream_suspend_read_ptr suspend_read;           // 暂停读取
    stream_disable_rx_ptr disable_rx;               // 禁用 RX
    stream_cancel_read_buffer_ptr cancel_read_buffer; // 取消读取
    
    // 连接状态
    stream_is_connected_ptr is_connected;           // 检查连接状态
    
    // 配置函数
    stream_set_baud_rate_ptr set_baud_rate;         // 设置波特率
    stream_set_format_ptr set_format;               // 设置串口格式
    
    // 回调函数
    stream_write_all_ptr write_all;                 // 写入所有数据
    stream_on_linestate_changed_ptr on_linestate_changed; // 线路状态变化
    
    // 报告相关
    struct {
        status_report_tracking_t flags;             // 报告标志
        // ... 其他报告字段
    } report;
} io_stream_t;
```

### 流类型枚举

**stream.h 第 78-88 行：**
```c
typedef enum {
    StreamType_Serial = 0,      // UART 串口
    StreamType_MPG,             // 手动脉冲发生器
    StreamType_Bluetooth,       // 蓝牙
    StreamType_Telnet,          // Telnet 网络
    StreamType_WebSocket,       // WebSocket
    StreamType_File,            // 文件流
    StreamType_Redirected,      // 重定向流
    StreamType_Null             // 空流
} stream_type_t;
```

### 流属性结构

**stream.h 第 389-412 行：**
```c
typedef struct {
    stream_type_t type;                 // 流类型
    uint8_t instance;                   // 实例编号
    io_stream_flags_t flags;            // 标志位
    stream_claim_ptr claim;             // 申请流函数
    stream_release_ptr release;         // 释放流函数
    stream_get_status_ptr get_status;   // 获取状态函数
} io_stream_properties_t;

typedef struct {
    io_stream_flags_t flags;
    struct {
        uint8_t claimable    :1,        // 可被申请
                 claimed     :1,        // 已被申请
                 can_set_baud:1,        // 可设置波特率
                 has_write   :1,        // 有写能力
                 has_read    :1;        // 有读能力
    };
} io_stream_flags_t;
```

---

## 🔌 UART 实现详解

### 当前配置

**board map 文件中的定义（以 blackpill_alt2_map.h 为例）：**
```c
// 当前使用的串口配置
#define SERIAL_PORT         1       // 使用 USART1 (GPIOA: TX=9, RX=10)
#define BAUD_RATE           115200  // 默认波特率
#define RX_BUFFER_SIZE      1024    // RX 缓冲区大小
#define TX_BUFFER_SIZE      512     // TX 缓冲区大小
```

### 多串口支持

**serial.c 第 33-67 行：**
```c
// 支持多个串口，每个串口有独立的缓冲区
#ifdef SERIAL_PORT
    static stream_rx_buffer_t rxbuf = {0};
    static stream_tx_buffer_t txbuf = {0};
    static const io_stream_t *serialInit(uint32_t baud_rate);
#endif

#ifdef SERIAL1_PORT
    static stream_rx_buffer_t rxbuf1 = {0};
    static stream_tx_buffer_t txbuf1 = {0};
    static const io_stream_t *serial1Init(uint32_t baud_rate);
#endif

#ifdef SERIAL2_PORT
    static stream_rx_buffer_t rxbuf2 = {0};
    static stream_tx_buffer_t txbuf2 = {0};
    static const io_stream_t *serial2Init(uint32_t baud_rate);
#endif
```

### UART 初始化流程

**serial.c 第 150-250 行（简化版）：**
```c
static const io_stream_t *serialInit (uint32_t baud_rate)
{
    // 1. 配置 GPIO 引脚
    GPIO_InitTypeDef GPIO_InitStruct = {0};
    __HAL_RCC_GPIOA_CLK_ENABLE();
    __HAL_RCC_USART2_CLK_ENABLE();
    
    // PA2 - USART2_TX, PA3 - USART2_RX
    GPIO_InitStruct.Pin = GPIO_PIN_2|GPIO_PIN_3;
    GPIO_InitStruct.Mode = GPIO_MODE_AF_PP;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_VERY_HIGH;
    GPIO_InitStruct.Alternate = GPIO_AF7_USART2;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
    
    // 2. 配置 USART
    huart2.Instance = USART2;
    huart2.Init.BaudRate = baud_rate;
    huart2.Init.WordLength = UART_WORDLENGTH_8B;
    huart2.Init.StopBits = UART_STOPBITS_1;
    huart2.Init.Parity = UART_PARITY_NONE;
    huart2.Init.Mode = UART_MODE_TX_RX;
    HAL_UART_Init(&huart2);
    
    // 3. 启用中断
    HAL_NVIC_SetPriority(USART2_IRQn, 2, 0);
    HAL_NVIC_EnableIRQ(USART2_IRQn);
    
    // 4. 返回流接口结构
    static const io_stream_t stream = {
        .type = StreamType_Serial,
        .instance = 0,
        .read = serialGetC,
        .write = serialWriteS,
        .write_char = serialPutC,
        .write_n = serialWrite,
        .enqueue_rt_command = serialEnqueueRtCommand,
        .get_rx_buffer_free = serialRxFree,
        .reset_read_buffer = serialRxFlush,
        .set_baud_rate = serialSetBaudRate,
        .set_format = serialSetFormat
    };
    
    return &stream;
}
```

### UART 中断处理

**serial.c 第 300-400 行：**
```c
// USART2 中断处理函数
void USART2_IRQHandler (void)
{
    uint32_t isr = USART2->SR;
    
    // 接收中断
    if(isr & USART_SR_RXNE) {
        uint8_t c = USART2->DR;
        
        // 写入 RX 缓冲区
        if(rxbuf.head != rxbuf.tail) {
            rxbuf.data[rxbuf.head] = c;
            rxbuf.head = BUFNEXT(rxbuf.head, rxbuf);
        }
    }
    
    // 发送中断
    if(isr & USART_SR_TXE) {
        if(txbuf.head == txbuf.tail) {
            // 缓冲区空，禁用 TXE 中断
            USART2->CR1 &= ~USART_CR1_TXEIE;
        } else {
            // 从缓冲区读取并发送
            USART2->DR = txbuf.data[txbuf.head];
            txbuf.head = BUFNEXT(txbuf.head, txbuf);
        }
    }
}

// 写入一个字符（非阻塞）
int32_t serialPutC (uint8_t c)
{
    uint16_t next = BUFNEXT(txbuf.tail, txbuf);
    
    // 等待缓冲区有空闲
    while(next == txbuf.head) {
        if(stream_tx_blocking())
            return 0;
    }
    
    // 写入缓冲区
    txbuf.data[txbuf.tail] = c;
    txbuf.tail = next;
    
    // 启用 TXE 中断
    USART2->CR1 |= USART_CR1_TXEIE;
    
    return 1;
}

// 读取一个字符（非阻塞）
int32_t serialGetC (void)
{
    if(rxbuf.head == rxbuf.tail)
        return SERIAL_NO_DATA;  // 无数据
    
    uint8_t c = rxbuf.data[rxbuf.tail];
    rxbuf.tail = BUFNEXT(rxbuf.tail, rxbuf);
    
    return c;
}
```

### 实时命令处理

**serial.c 第 450-500 行：**
```c
static enqueue_realtime_command_ptr enqueue_realtime_command = protocol_enqueue_realtime_command;

// 设置实时命令处理器
static void serialSetRtHandler (enqueue_realtime_command_ptr handler)
{
    enqueue_realtime_command = handler;
}

// 入队实时命令
static bool serialEnqueueRtCommand (uint8_t c)
{
    return enqueue_realtime_command(c);
}
```

---

## 💻 USB 串口实现

### USB CDC 架构

**usb_serial.c 第 28-80 行：**
```c
// USB CDC 流实现
static stream_rx_buffer_t rxbuf = {0};
static stream_block_tx_buffer2_t txbuf = {0};
static enqueue_realtime_command_ptr enqueue_realtime_command = protocol_enqueue_realtime_command;

// USB 连接状态
volatile usb_linestate_t usb_linestate = {0};

// USB 初始化
const io_stream_t *usbInit (void)
{
    // 1. 初始化 USB 设备
    MX_USB_DEVICE_Init();
    
    // 2. 初始化 TX 缓冲区
    txbuf.s = txbuf.data;
    txbuf.max_length = BLOCK_TX_BUFFER_SIZE;
    
    // 3. 返回流接口
    static const io_stream_t stream = {
        .type = StreamType_Serial,
        .state.is_usb = On,
        .state.linestate_event = On,
        .is_connected = is_connected,
        .read = usbGetC,
        .write = usbWriteS,
        .write_char = usbPutC,
        .write_n = usbWrite,
        .enqueue_rt_command = usbEnqueueRtCommand,
        .get_rx_buffer_free = usbRxFree,
        .reset_read_buffer = usbRxFlush,
        .suspend_read = usbSuspendInput,
        .set_enqueue_rt_handler = usbSetRtHandler
    };
    
    return &stream;
}
```

### USB 数据接收

**usb_serial.c 第 100-150 行：**
```c
// USB CDC 接收回调（从 usbd_cdc_if.c 调用）
void usbBufferInput (uint8_t *data, uint32_t length)
{
    for(uint32_t i = 0; i < length; i++) {
        uint8_t c = data[i];
        
        // 写入 RX 缓冲区
        if(rxbuf.head != rxbuf.tail) {
            rxbuf.data[rxbuf.head] = c;
            rxbuf.head = BUFNEXT(rxbuf.head, rxbuf);
        }
    }
    
    // 触发实时处理
    protocol_execute_realtime();
}

// USB 读取字符
int32_t usbGetC (void)
{
    if(rxbuf.head == rxbuf.tail)
        return SERIAL_NO_DATA;
    
    uint8_t c = rxbuf.data[rxbuf.tail];
    rxbuf.tail = BUFNEXT(rxbuf.tail, rxbuf);
    
    return c;
}
```

### USB 数据发送

**usb_serial.c 第 150-200 行：**
```c
// USB 写入字符串
int32_t usbWrite (const char *s, uint16_t length)
{
    if(!is_connected())
        return 0;
    
    // 使用 CDC 发送
    CDC_Transmit_FS((uint8_t *)s, length);
    
    return length;
}

// USB 写入一个字符
int32_t usbPutC (uint8_t c)
{
    if(!is_connected())
        return 0;
    
    // 单字符发送
    CDC_Transmit_FS(&c, 1);
    
    return 1;
}

// 检查 USB 连接
static bool is_connected (void)
{
    return usb_linestate.pin.dtr;  // DTR 信号表示连接
}
```

---

## 📶 Bluetooth 实现

### HC-05 蓝牙驱动

**hc_05.c 第 30-100 行：**
```c
// HC-05 蓝牙流实现
static stream_rx_buffer_t rxbuf = {0};
static stream_tx_buffer_t txbuf = {0};
static bool connected = false;

// 蓝牙流接口
static const io_stream_t bt_stream = {
    .type = StreamType_Bluetooth,
    .instance = 0,
    .is_connected = is_connected,
    .read = btGetC,
    .write = btWrite,
    .write_char = btPutC,
    .enqueue_rt_command = btEnqueueRtCommand,
    .get_rx_buffer_free = btRxFree,
    .reset_read_buffer = btRxFlush
};

// 连接状态回调
static void on_connect (uint8_t port, bool state)
{
    if((connected = state)) {
        // 蓝牙已连接，切换到蓝牙流
        select_stream(NULL);
    } else if(hal.stream.type == StreamType_Bluetooth) {
        // 蓝牙断开，断开流
        stream_disconnect(&bt_stream);
    }
}
```

### 蓝牙命令模式

**hc_05.c 第 100-180 行：**
```c
// 发送 AT 命令配置蓝牙
static bool send_command (char *command)
{
    int16_t c;
    struct {
        uint_fast8_t idx;
        char buffer[50];
    } response;
    
    // 清空 RX 缓冲区
    bt_stream.reset_read_buffer();
    
    // 发送命令
    bt_stream.write(command);
    
    // 等待响应
    timeout = hal.get_elapsed_ticks() + 1000;
    while(hal.get_elapsed_ticks() <= timeout) {
        if((c = bt_stream.read()) != SERIAL_NO_DATA) {
            if(c == ASCII_LF)
                continue;
            if(c == ASCII_CR || response.idx >= sizeof(response.buffer))
                break;
            response.buffer[response.idx++] = c;
        }
    }
    
    return !strcmp(response.buffer, "OK");
}

// 配置蓝牙参数
bool bt_configure (void)
{
    // 设置蓝牙名称
    send_command("AT+NAME=grblHAL\r\n");
    
    // 设置波特率
    send_command("AT+BAUD4\r\n");  // 9600
    
    // 设置 PIN 码
    send_command("AT+PIN=1234\r\n");
    
    return true;
}
```

---

## 🔄 流切换机制

### 流注册

**driver.c 第 2880-2890 行：**
```c
// 启动时注册所有可用的流
void serialRegisterStreams (void)
{
    static io_stream_properties_t serial_streams[] = {
    #ifdef SERIAL_PORT
        {
            .type = StreamType_Serial,
            .instance = 0,
            .flags.claimable = On,
            .flags.can_set_baud = On,
            .claim = serialInit
        },
    #endif
    #ifdef SERIAL1_PORT
        {
            .type = StreamType_Serial,
            .instance = 1,
            .flags.claimable = On,
            .flags.can_set_baud = On,
            .claim = serial1Init
        },
    #endif
    };
    
    static io_stream_details_t details = {
        .n_streams = sizeof(serial_streams) / sizeof(io_stream_properties_t),
        .streams = serial_streams
    };
    
    stream_register_streams(&details);
}
```

### 流连接

**driver.c 第 2889 行：**
```c
// 启动时连接默认流
#if USB_SERIAL_CDC
    // 使用 USB 串口
    stream_connect(usbInit());
#else
    // 使用 UART 串口
    if(!stream_connect_instance(SERIAL_STREAM, BAUD_RATE))
        while(true);  // 无法启动，无通信接口
#endif
```

### 流选择逻辑

**stream.c 第 300-420 行：**
```c
FLASHMEM bool stream_select (const io_stream_t *stream, bool add)
{
    bool send_init_message = false;
    
    // 1. 检查流是否可用
    if(stream == NULL)
        return false;
    
    // 2. 添加到连接列表
    if(add) {
        if(connection_is_up(stream))
            return true;  // 已连接
    } else if(!connection_is_up(stream))
        return true;  // 未连接，无需断开
    
    // 3. 根据流类型处理
    switch(stream->type) {
        case StreamType_Serial:
            if(active_stream && active_stream->type != StreamType_Serial) {
                hal.stream.write = stream->write;
                report_message("SERIAL STREAM ACTIVE", Message_Plain);
            }
            break;
            
        case StreamType_Telnet:
            report_message("TELNET STREAM ACTIVE", Message_Plain);
            send_init_message = add && sys.driver_started;
            break;
            
        case StreamType_WebSocket:
            report_message("WEBSOCKET STREAM ACTIVE", Message_Plain);
            send_init_message = add && sys.driver_started;
            break;
            
        case StreamType_Bluetooth:
            report_message("BLUETOOTH STREAM ACTIVE", Message_Plain);
            send_init_message = add && sys.driver_started;
            break;
    }
    
    // 4. 复制流接口到 HAL
    memcpy(&hal.stream, stream, offsetof(io_stream_t, report));
    
    // 5. 设置默认处理器
    hal.stream.write_all = stream_write_all;
    hal.stream.set_enqueue_rt_handler(protocol_enqueue_realtime_command);
    
    // 6. 启用 RX
    if(hal.stream.disable_rx)
        hal.stream.disable_rx(false);
    
    // 7. 通知流变化
    if(grbl.on_stream_changed)
        grbl.on_stream_changed(hal.stream.type);
    
    active_stream = stream;
    
    // 8. 发送初始化消息
    if(send_init_message)
        grbl.report.init_message(stream->write);
    
    return true;
}
```

### 流切换示例

```c
// 切换到 USB 流
const io_stream_t *usb = usbInit();
stream_connect(usb);  // 设置为主流

// 切换到 UART1 流
const io_stream_t *uart1 = stream_open_instance(1, 115200, NULL, "UART1");
stream_connect(uart1);

// 断开当前流
stream_disconnect(hal.stream);

// 枚举所有可用流
stream_enumerate_streams(callback, data);
```

---

## ➕ 添加新接口

### 步骤 1：创建流驱动文件

**创建 `my_interface.c`：**
```c
#include "driver.h"
#include "grbl/hal.h"
#include "grbl/protocol.h"

// 缓冲区
static stream_rx_buffer_t rxbuf = {0};
static stream_tx_buffer_t txbuf = {0};
static enqueue_realtime_command_ptr enqueue_rt_command;

// 连接状态
static bool is_connected (void)
{
    return true;  // 根据实际情况实现
}

// 读取字符
static int32_t myGetC (void)
{
    if(rxbuf.head == rxbuf.tail)
        return SERIAL_NO_DATA;
    
    uint8_t c = rxbuf.data[rxbuf.tail];
    rxbuf.tail = BUFNEXT(rxbuf.tail, rxbuf);
    
    return c;
}

// 写入字符
static int32_t myPutC (uint8_t c)
{
    // TODO: 实现硬件发送
    return 1;
}

// 写入字符串
static int32_t myWrite (const char *s, uint16_t length)
{
    for(uint16_t i = 0; i < length; i++)
        myPutC(s[i]);
    
    return length;
}

// 获取 RX 空闲空间
static uint16_t myRxFree (void)
{
    return sizeof(rxbuf.data) - BUFCOUNT(rxbuf.head, rxbuf.tail, rxbuf);
}

// 清空 RX 缓冲区
static void myRxFlush (void)
{
    rxbuf.head = rxbuf.tail = 0;
}

// 入队实时命令
static bool myEnqueueRtCommand (uint8_t c)
{
    return enqueue_rt_command(c);
}

// 设置实时命令处理器
static void mySetRtHandler (enqueue_realtime_command_ptr handler)
{
    enqueue_rt_command = handler;
}

// 初始化函数
const io_stream_t *myInterfaceInit (uint32_t baud_rate)
{
    // 1. 初始化硬件
    // TODO: 硬件初始化代码
    
    // 2. 返回流接口
    static const io_stream_t stream = {
        .type = StreamType_Serial,  // 或其他类型
        .instance = 0,
        .is_connected = is_connected,
        .read = myGetC,
        .write = myWrite,
        .write_char = myPutC,
        .write_n = myWrite,
        .enqueue_rt_command = myEnqueueRtCommand,
        .get_rx_buffer_free = myRxFree,
        .reset_read_buffer = myRxFlush,
        .set_enqueue_rt_handler = mySetRtHandler,
        .set_baud_rate = NULL,  // 如果支持波特率设置则实现
        .set_format = NULL      // 如果支持格式设置则实现
    };
    
    return &stream;
}
```

### 步骤 2：注册流

**在 driver.h 中定义：**
```c
// 启用新接口
#define MY_INTERFACE_ENABLE     1

// 声明初始化函数
extern const io_stream_t *myInterfaceInit (uint32_t baud_rate);
```

**在 driver.c 中注册：**
```c
void serialRegisterStreams (void)
{
    static io_stream_properties_t serial_streams[] = {
    #ifdef MY_INTERFACE_ENABLE
        {
            .type = StreamType_Serial,
            .instance = 0,
            .flags.claimable = On,
            .flags.can_set_baud = Off,
            .claim = myInterfaceInit
        },
    #endif
    // ... 其他流
    };
    
    static io_stream_details_t details = {
        .n_streams = sizeof(serial_streams) / sizeof(io_stream_properties_t),
        .streams = serial_streams
    };
    
    stream_register_streams(&details);
}
```

### 步骤 3：连接流

**在 driver.c 启动代码中：**
```c
#if MY_INTERFACE_ENABLE
    stream_connect(myInterfaceInit(115200));
#endif
```

### 步骤 4：实现硬件中断

```c
// 硬件中断处理函数
void MY_INTERFACE_IRQHandler (void)
{
    // 接收中断
    if(RECEIVE_INTERRUPT) {
        uint8_t c = READ_DATA_REGISTER();
        
        if(rxbuf.head != rxbuf.tail) {
            rxbuf.data[rxbuf.head] = c;
            rxbuf.head = BUFNEXT(rxbuf.head, rxbuf);
        }
    }
    
    // 发送中断
    if(TRANSMIT_INTERRUPT) {
        if(txbuf.head == txbuf.tail) {
            DISABLE_TX_INTERRUPT();
        } else {
            WRITE_DATA_REGISTER(txbuf.data[txbuf.head]);
            txbuf.head = BUFNEXT(txbuf.head, txbuf);
        }
    }
}
```

---

## 💡 代码示例

### 示例 1：添加第二个 UART

**board map 文件：**
```c
#define SERIAL_PORT         1       // USART1 (GPIOA: TX=9, RX=10) - instance = 0
#define SERIAL1_PORT        2       // USART2 (GPIOA: TX=2, RX=3) - instance = 1
#define BAUD_RATE           115200
```

**实例编号规则：**
- `SERIAL_PORT`  → `instance = 0` (第一个 UART)
- `SERIAL1_PORT` → `instance = 1` (第二个 UART)
- `SERIAL2_PORT` → `instance = 2` (第三个 UART)
- **USB CDC** → **没有 instance** (不是 UART，是 USB 设备)

**使用示例：**
```c
// 连接主串口 (instance = 0, 即 SERIAL_PORT)
stream_connect_instance(0, 115200);

// 连接第二串口 (instance = 1, 即 SERIAL1_PORT)
const io_stream_t *uart1 = stream_open_instance(1, 9600, NULL, "UART1");

// USB CDC 使用不同的初始化方式
const io_stream_t *usb = usbInit();  // 不需要 instance
stream_connect(usb);
```

### 示例 2：动态切换流

```c
// 检查 USB 连接
if(hal.stream.is_connected && hal.stream.is_connected()) {
    // USB 已连接，使用 USB
    report_message("Using USB", Message_Plain);
} else {
    // USB 未连接，切换到 UART
    const io_stream_t *uart = stream_open_instance(0, 115200, NULL, "UART");
    stream_connect(uart);
    report_message("Using UART", Message_Plain);
}
```

### 示例 3：添加 WiFi 接口

**创建 `wifi_stream.c`：**
```c
#include "driver.h"
#include "grbl/hal.h"

// ESP8266/ESP32 WiFi 模块接口
static stream_rx_buffer_t rxbuf = {0};
static stream_tx_buffer_t txbuf = {0};

const io_stream_t *wifiInit (uint32_t baud_rate)
{
    // 初始化 SPI/UART 与 WiFi 模块通信
    // TODO: 实现 WiFi 初始化
    
    static const io_stream_t stream = {
        .type = StreamType_Telnet,
        .instance = 0,
        .is_connected = wifi_is_connected,
        .read = wifiGetC,
        .write = wifiWrite,
        .write_char = wifiPutC,
        .enqueue_rt_command = wifiEnqueueRtCommand,
        .get_rx_buffer_free = wifiRxFree,
        .reset_read_buffer = wifiRxFlush
    };
    
    return &stream;
}
```

### 示例 4：流状态查询

```c
// 查询当前流信息
void query_stream_info (void)
{
    const io_stream_t *stream = &hal.stream;
    
    printf("Stream Type: %d\n", stream->type);
    printf("Instance: %d\n", stream->instance);
    printf("RX Free: %d\n", stream->get_rx_buffer_free());
    printf("Connected: %d\n", stream->is_connected ? stream->is_connected() : 0);
    
    // 枚举所有流
    stream_enumerate_streams([](io_stream_properties_t const *props, void *data) {
        printf("Available: Type=%d, Instance=%d\n", props->type, props->instance);
        return false;
    }, NULL);
}
```

### 示例 5：流缓冲区监控

```c
// 监控流缓冲区使用率
void monitor_stream_buffer (void)
{
    static uint32_t last_check = 0;
    
    if(hal.get_elapsed_ticks() - last_check >= 1000) {
        last_check = hal.get_elapsed_ticks();
        
        uint16_t rx_free = hal.stream.get_rx_buffer_free();
        uint16_t rx_used = RX_BUFFER_SIZE - rx_free;
        
        if(rx_used > RX_BUFFER_SIZE * 0.8) {
            // RX 缓冲区使用率超过 80%，警告
            report_message("RX buffer near overflow!", Message_Warning);
        }
    }
}

// 在实时处理中调用
void protocol_execute_realtime (void)
{
    monitor_stream_buffer();
    // ... 其他处理
}
```

---

## 🔧 调试技巧

### 1. 检查流状态

```c
// 查看当前流类型
printf("Current stream type: %d\n", hal.stream.type);

// 查看连接状态
if(hal.stream.is_connected)
    printf("Connected: %d\n", hal.stream.is_connected());

// 查看缓冲区状态
printf("RX Free: %d\n", hal.stream.get_rx_buffer_free());
```

### 2. 测试流切换

```c
// 测试切换到不同的流
const io_stream_t *streams[] = {
    stream_open_instance(0, 115200, NULL, "UART0"),
    stream_open_instance(1, 115200, NULL, "UART1"),
    usbInit()
};

for(int i = 0; i < 3; i++) {
    stream_connect(streams[i]);
    hal.stream.write("Testing stream ");
    hal.stream.write_char('0' + i);
    hal.stream.write_char('\n');
    delay_ms(1000);
}
```

### 3. 监控实时命令

```c
// 自定义实时命令处理器
static bool custom_rt_handler (uint8_t c)
{
    printf("RT Command: 0x%02X\n", c);
    return protocol_enqueue_realtime_command(c);
}

// 安装自定义处理器
hal.stream.set_enqueue_rt_handler(custom_rt_handler);
```

### 4. 流性能测试

```c
// 测试流吞吐量
void stream_performance_test (void)
{
    uint32_t start = hal.get_elapsed_ticks();
    uint32_t count = 0;
    
    for(int i = 0; i < 10000; i++) {
        hal.stream.write_char('A');
        count++;
    }
    
    uint32_t elapsed = hal.get_elapsed_ticks() - start;
    printf("Sent %d bytes in %d ms (%d bytes/s)\n", 
           count, elapsed, count * 1000 / elapsed);
}
```

---

## 📊 流配置检查清单

添加新流时请确认：

- [ ] **实现所有必需函数** - read, write, write_char 等
- [ ] **实现缓冲区管理** - RX/TX 缓冲区
- [ ] **实现实时命令处理** - enqueue_rt_command
- [ ] **注册流** - stream_register_streams
- [ ] **连接流** - stream_connect
- [ ] **测试基本通信** - 发送/接收字符
- [ ] **测试实时命令** - 急停、进给保持等
- [ ] **测试流切换** - 动态切换功能
- [ ] **测试连接状态** - is_connected 函数
- [ ] **压力测试** - 高负载下的稳定性

---

## 🎯 关键要点总结

### 架构优势

1. **统一接口** - 所有流使用相同的 `io_stream_t` 结构
2. **模块化** - 每个流独立实现，互不干扰
3. **可扩展** - 轻松添加新接口类型
4. **热插拔** - 支持运行时切换流
5. **实时性** - 所有流都支持实时命令

### 核心函数

| 函数 | 作用 | 位置 |
|------|------|------|
| `stream_connect()` | 连接流 | stream.c |
| `stream_disconnect()` | 断开流 | stream.c |
| `stream_select()` | 选择活动流 | stream.c |
| `stream_open_instance()` | 打开实例 | stream.c |
| `stream_register_streams()` | 注册流 | stream.c |

### 扩展流程

```
1. 创建流驱动文件
   ↓
2. 实现 io_stream_t 结构
   ↓
3. 实现必需函数 (read/write/...)
   ↓
4. 注册流 (stream_register_streams)
   ↓
5. 连接流 (stream_connect)
   ↓
6. 测试验证
```

---

**文档版本**: 1.0  
**创建日期**: 2026-05-21  
**适用固件**: grblHAL for STM32F4xx  
**参考**: `stream.h`, `stream.c`, `serial.c`, `usb_serial.c`, `hc_05.c`

---

*本文档基于 grblHAL 源代码生成，具体实现请参考实际硬件文档。*
