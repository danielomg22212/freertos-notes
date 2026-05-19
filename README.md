# FreeRTOS笔记：核心概念、API用法、查找方法与避坑

本文基于原有 FreeRTOS 笔记重新整理，由danielomg22212编写，目标不是堆资料，而是帮助初学者快速建立下面几种能力：

```text
1. 知道 FreeRTOS 各组件解决什么问题。
2. 知道任务、队列、信号量、互斥量、事件组、定时器该怎么选。
3. 看懂常用 API 的函数原型和参数。
4. 在没有 AI 帮助时，能自己查函数、查配置、查字段、查源码。
5. 避开 STM32 + CubeMX + FreeRTOS 开发中最常见的坑。
```

## 1. FreeRTOS 最核心总纲

FreeRTOS 是一个实时操作系统内核。它主要帮你解决：

```text
多个任务如何并发运行。
任务之间如何通信。
任务之间如何同步。
共享资源如何保护。
定时任务如何执行。
中断和任务如何协作。
系统内存、栈、优先级如何管理。
```

最重要的对象：

| 对象 | 解决什么问题 | 常见 API |
|---|---|---|
| Task 任务 | 把程序拆成多个并发执行的函数 | `xTaskCreate()`、`vTaskDelay()` |
| Queue 队列 | 任务之间传数据 | `xQueueCreate()`、`xQueueSend()`、`xQueueReceive()` |
| Semaphore 信号量 | 同步事件、计数资源 | `xSemaphoreGive()`、`xSemaphoreTake()` |
| Mutex 互斥量 | 保护共享资源 | `xSemaphoreCreateMutex()` |
| Event Group 事件组 | 等待多个事件组合 | `xEventGroupSetBits()`、`xEventGroupWaitBits()` |
| Software Timer 软件定时器 | 延时后执行回调或周期执行回调 | `xTimerCreate()`、`xTimerStart()` |
| Task Notification 任务通知 | 轻量级任务同步/计数/事件 | `xTaskNotifyGive()`、`ulTaskNotifyTake()` |

最关键选择公式：

```text
要并发执行一段逻辑，用 Task。
要传结构化数据，用 Queue。
只通知“发生了某件事”，优先用 Task Notification 或 Binary Semaphore。
要保护共享资源，用 Mutex。
要等待多个条件组合，用 Event Group。
要周期或延时触发轻量回调，用 Software Timer。
中断里通知任务，用 FromISR 版本 API。
```

## 2. FreeRTOS 的运行模型

### 2.1 任务不是进程

在 MCU 上使用 FreeRTOS 时，任务之间通常共享同一个地址空间。

这意味着：

```text
全局变量所有任务都能访问。
多个任务同时访问同一个全局变量会产生竞争。
中断和任务同时访问同一个变量也会产生竞争。
```

所以原笔记里的提醒非常重要：

```text
RTOS 下全局变量要谨慎使用。
共享变量必须考虑互斥、临界区、volatile、队列或事件同步。
```

常见错误：

```c
int flag = 0;

void TaskA(void *arg)
{
    while (1) {
        if (flag) {
            // do something
            flag = 0;
        }
    }
}

void TaskB(void *arg)
{
    flag = 1;
}
```

更好的做法：

```text
任务间传数据：用 Queue。
任务间通知事件：用 Task Notification / Semaphore / Event Group。
共享外设：用 Mutex。
短时间保护变量：用 Critical Section。
```

### 2.2 任务状态

任务常见状态：

```text
Running   正在运行
Ready     就绪，等 CPU
Blocked   阻塞，等待时间、队列、信号量、事件
Suspended 挂起，不参与调度
Deleted   删除
```

常见状态变化：

```text
vTaskDelay()             Running -> Blocked
xQueueReceive(... wait)  Running -> Blocked
xSemaphoreTake(... wait) Running -> Blocked
vTaskSuspend()           任意状态 -> Suspended
vTaskResume()            Suspended -> Ready
```

### 2.3 优先级

FreeRTOS 中：

```text
优先级数值越大，优先级越高。
```

例如：

```c
#define TASK_LOW_PRIO   1
#define TASK_MID_PRIO   3
#define TASK_HIGH_PRIO  5
```

调度原则：

```text
高优先级 Ready 任务会优先运行。
同优先级任务一般按时间片轮转。
低优先级任务只有在高优先级任务阻塞或让出 CPU 时才运行。
```

初学者常见优先级建议：

```text
中断后处理任务：较高优先级。
控制循环任务：中高优先级。
通信解析任务：中等优先级。
日志/显示任务：低优先级。
空闲统计/后台任务：低优先级。
```

## 3. CubeMX 配置重点

### 3.1 CubeMX FreeRTOS 页面

原笔记截图：CubeMX 中 FreeRTOS 的主要配置入口。

![CubeMX FreeRTOS 配置入口](https://img-blog.csdnimg.cn/img_convert/0b8e1b3ba9984daeb9d8fede57143abf.png)

常见配置项：

| 配置项 | 作用 |
|---|---|
| Tasks and Queues | 创建任务和队列 |
| Timers and Semaphores | 创建软件定时器、信号量 |
| Mutexes | 创建互斥量 |
| Events | 创建事件组 |
| FreeRTOS Heap Usage | 查看堆使用 |
| Config Parameters | 内核参数 |
| Include Parameters | API 功能裁剪 |
| Advanced Settings | 代码生成方式 |

### 3.2 Kernel Setting 常用参数

原笔记截图：Config Parameters 分类入口。

![CubeMX Config Parameters](https://img-blog.csdnimg.cn/img_convert/e18957a0a9f45bbcfef377351b81dd66.png)

原笔记截图：调度内核相关配置。

![CubeMX 调度内核设置](https://img-blog.csdnimg.cn/img_convert/1e95b230ae1576cbbb785bcb8f943886.png)

| 参数 | 含义 | 建议 |
|---|---|---|
| `USE_PREEMPTION` | 是否抢占式调度 | 通常开启 |
| `TICK_RATE_HZ` | 系统 Tick 频率 | 常用 1000Hz 或 100Hz |
| `MAX_PRIORITIES` | 最大优先级数量 | 不要盲目太大 |
| `MINIMAL_STACK_SIZE` | 空闲任务最小栈 | 单位通常是 word，不是 byte |
| `MAX_TASK_NAME_LEN` | 任务名长度 | 16 通常够用 |
| `USE_MUTEXES` | 启用互斥量 | 通常开启 |
| `USE_COUNTING_SEMAPHORES` | 启用计数信号量 | 按需开启 |
| `USE_TASK_NOTIFICATIONS` | 启用任务通知 | 建议开启 |
| `USE_TIMERS` | 启用软件定时器 | 需要软件定时器时开启 |
| `USE_TICKLESS_IDLE` | Tickless 低功耗 | 低功耗项目再考虑 |

### 3.3 Tick 频率怎么选

`configTICK_RATE_HZ` 决定 FreeRTOS 系统节拍。

原笔记截图：Tickless Idle 开启后生成的睡眠前后处理函数。

![Tickless Idle 处理函数](https://img-blog.csdnimg.cn/img_convert/fba8e6adb05713201aa0d45a8e624340.png)

```text
1000Hz -> 1 tick = 1ms
100Hz  -> 1 tick = 10ms
```

注意：

```text
Tick 频率越高，时间分辨率越高，但系统 Tick 中断开销也越大。
普通控制项目常用 1000Hz。
低功耗或低频项目可用 100Hz。
```

写延时时不要手算 tick，优先用：

```c
pdMS_TO_TICKS(100)
```

例如：

```c
vTaskDelay(pdMS_TO_TICKS(100));
```

### 3.4 内存管理 heap_1 到 heap_5

原笔记截图：CubeMX 中的内存管理配置。

![CubeMX FreeRTOS 内存管理设置](https://img-blog.csdnimg.cn/img_convert/77b35da0fe76abb81b14ae3ddd441bbe.png)

FreeRTOS 常见堆管理方案：

| 文件 | 特点 |
|---|---|
| `heap_1.c` | 只申请，不释放，最简单 |
| `heap_2.c` | 可释放，但不能合并相邻空闲块 |
| `heap_3.c` | 封装标准库 `malloc/free` |
| `heap_4.c` | 可释放，可合并空闲块，常用 |
| `heap_5.c` | 支持多个非连续内存区域 |

STM32 初学和多数项目常用：

```text
heap_4.c
```

关注两个内存：

```text
FreeRTOS heap:
  给任务 TCB、任务栈、队列、信号量等动态对象用。

MCU RAM:
  全局变量、静态变量、栈、FreeRTOS heap 都来自 RAM。
```

常见坑：

```text
configTOTAL_HEAP_SIZE 太小，xTaskCreate / xQueueCreate 返回失败。
任务栈太小，运行一会儿 HardFault。
误以为 stack size 一定是字节，实际原生 FreeRTOS xTaskCreate 的栈深度单位是 word。
```

### 3.5 运行统计和 Trace 配置

原笔记截图：运行统计、任务列表和 Trace 相关配置。

![CubeMX 任务运行追踪配置](https://img-blog.csdnimg.cn/img_convert/93ffd56d059465d7c5fa32a83ea1d3eb.png)

常见配置：

| 配置 | 作用 |
|---|---|
| `GENERATE_RUN_TIME_STATS` | 统计各任务运行时间 |
| `USE_TRACE_FACILITY` | 为调试和可视化 Trace 提供支持 |
| `USE_STATS_FORMATTING_FUNCTIONS` | 生成 `vTaskList()`、`vTaskGetRunTimeStats()` |

常用调试函数：

```c
vTaskList(buffer);
vTaskGetRunTimeStats(buffer);
```

注意：

```text
这些功能方便调试，但会增加代码体积和运行开销。
正式发布版本可按需关闭。
```

## 4. CMSIS-RTOS 和原生 FreeRTOS 的关系

STM32CubeMX 常见两套 API：

```text
CMSIS-RTOS API:
  osThreadNew()
  osDelay()
  osMessageQueueNew()
  osSemaphoreNew()
  osMutexNew()

FreeRTOS 原生 API:
  xTaskCreate()
  vTaskDelay()
  xQueueCreate()
  xSemaphoreCreateBinary()
  xSemaphoreCreateMutex()
```

CMSIS 是 ARM 提供的一层封装，底层仍可使用 FreeRTOS。

常见对应关系：

| CMSIS-RTOS | FreeRTOS 原生 | 作用 |
|---|---|---|
| `osThreadNew()` | `xTaskCreate()` / `xTaskCreateStatic()` | 创建任务 |
| `osDelay()` | `vTaskDelay()` | 延时 |
| `osMessageQueueNew()` | `xQueueCreate()` | 创建队列 |
| `osMessageQueuePut()` | `xQueueSend()` | 发送队列 |
| `osMessageQueueGet()` | `xQueueReceive()` | 接收队列 |
| `osSemaphoreNew()` | `xSemaphoreCreateBinary()` / counting | 创建信号量 |
| `osSemaphoreAcquire()` | `xSemaphoreTake()` | 获取信号量 |
| `osSemaphoreRelease()` | `xSemaphoreGive()` | 释放信号量 |
| `osMutexNew()` | `xSemaphoreCreateMutex()` | 创建互斥量 |
| `osMutexAcquire()` | `xSemaphoreTake()` | 获取互斥量 |
| `osMutexRelease()` | `xSemaphoreGive()` | 释放互斥量 |

建议：

```text
CubeMX 自动生成的工程，可以继续使用 CMSIS API。
学习 FreeRTOS 原理和查资料时，一定要熟悉原生 API。
不要在同一个模块里混乱混用两套风格。
```

## 5. 没有 AI 时如何查 FreeRTOS API

### 5.1 查函数原型

最可靠的地方是头文件：

| 功能 | 头文件 |
|---|---|
| 任务 | `task.h` |
| 队列 | `queue.h` |
| 信号量/互斥量 | `semphr.h` |
| 事件组 | `event_groups.h` |
| 软件定时器 | `timers.h` |
| FreeRTOS 配置 | `FreeRTOSConfig.h` |

在工程里搜索：

```bash
grep -R "xTaskCreate" .
grep -R "xQueueSend" .
grep -R "configUSE_TIMERS" .
```

Windows PowerShell：

```powershell
Select-String -Path .\**\*.h -Pattern "xTaskCreate"
Select-String -Path .\**\*.c -Pattern "xQueueSend"
Select-String -Path .\**\*.h -Pattern "configUSE_TIMERS"
```

如果有 `rg`：

```bash
rg "xTaskCreate"
rg "xQueueSend"
rg "configUSE_TIMERS"
```

### 5.2 查一个函数怎么用

查 API 的固定顺序：

```text
1. 找头文件里的函数原型。
2. 看每个参数类型。
3. 找官方注释或示例。
4. 在工程里搜索这个函数的已有调用。
5. 看是否需要在 FreeRTOSConfig.h 中启用宏。
6. 判断这个函数能不能在中断里调用。
```

例如你想用队列发送：

```c
xQueueSend(xQueue, &data, pdMS_TO_TICKS(10));
```

你应该查：

```text
queue.h 里的函数原型。
xQueue 的类型是不是 QueueHandle_t。
data 的大小是否和 xQueueCreate 的 item size 一致。
当前代码是在任务里还是中断里。
如果在中断里，应该用 xQueueSendFromISR。
```

### 5.3 如何判断普通 API 和 FromISR API

规则：

```text
在任务函数中调用普通 API。
在中断服务函数中调用 FromISR API。
```

例子：

| 任务中 | 中断中 |
|---|---|
| `xQueueSend()` | `xQueueSendFromISR()` |
| `xQueueReceive()` | `xQueueReceiveFromISR()` |
| `xSemaphoreGive()` | `xSemaphoreGiveFromISR()` |
| `xSemaphoreTake()` | 一般不在 ISR 中 take |
| `xEventGroupSetBits()` | `xEventGroupSetBitsFromISR()` |
| `xTaskNotifyGive()` | `vTaskNotifyGiveFromISR()` |

中断里常见写法：

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    vTaskNotifyGiveFromISR(buttonTaskHandle, &xHigherPriorityTaskWoken);

    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

核心：

```text
FromISR API 通常会带 xHigherPriorityTaskWoken。
如果唤醒了更高优先级任务，要调用 portYIELD_FROM_ISR。
```

## 6. Task：任务

### 6.1 任务函数标准写法

```c
void MyTask(void *pvParameters)
{
    for (;;) {
        // 任务主体
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}
```

关键点：

```text
任务函数参数必须是 void *。
任务函数通常不能 return。
任务函数内部通常是无限循环。
循环里必须有阻塞、延时或等待，否则会一直占 CPU。
```

错误写法：

```c
void BadTask(void *pvParameters)
{
    while (1) {
        // 没有 delay，没有阻塞，低优先级任务可能永远跑不到
    }
}
```

### 6.2 xTaskCreate

函数原型：

```c
BaseType_t xTaskCreate(
    TaskFunction_t pxTaskCode,
    const char * const pcName,
    const configSTACK_DEPTH_TYPE usStackDepth,
    void * const pvParameters,
    UBaseType_t uxPriority,
    TaskHandle_t * const pxCreatedTask
);
```

典型用法：

```c
TaskHandle_t ledTaskHandle = NULL;

BaseType_t ret = xTaskCreate(
    LedTask,                 // 任务函数
    "LedTask",               // 任务名
    256,                     // 栈深度，原生 FreeRTOS 单位通常是 word
    NULL,                    // 参数
    3,                       // 优先级
    &ledTaskHandle           // 任务句柄
);

if (ret != pdPASS) {
    // 创建失败，通常是 heap 不够
}
```

参数解释：

| 参数 | 含义 |
|---|---|
| `pxTaskCode` | 任务函数入口 |
| `pcName` | 任务名，调试用 |
| `usStackDepth` | 任务栈深度，注意单位 |
| `pvParameters` | 传给任务的参数 |
| `uxPriority` | 优先级，数值越大越高 |
| `pxCreatedTask` | 返回任务句柄 |

### 6.3 osThreadNew

CubeMX CMSIS-RTOS2 常用：

```c
const osThreadAttr_t ledTask_attributes = {
  .name = "ledTask",
  .stack_size = 128 * 4,
  .priority = (osPriority_t) osPriorityNormal,
};

osThreadId_t ledTaskHandle = osThreadNew(LedTask, NULL, &ledTask_attributes);
```

注意：

```text
CMSIS 的 stack_size 通常按字节理解。
原生 xTaskCreate 的 usStackDepth 通常按 StackType_t 个数理解。
```

这是 STM32 初学者非常容易混淆的地方。

### 6.4 vTaskDelay

函数原型：

```c
void vTaskDelay(const TickType_t xTicksToDelay);
```

用法：

```c
vTaskDelay(pdMS_TO_TICKS(500));
```

含义：

```text
当前任务阻塞 500ms 左右。
阻塞期间 CPU 可以运行其他任务。
```

不要用：

```c
HAL_Delay(500);
```

在 FreeRTOS 任务里优先用：

```c
vTaskDelay(pdMS_TO_TICKS(500));
// 或 CMSIS:
osDelay(500);
```

### 6.5 vTaskDelayUntil

适合固定周期任务：

```c
void ControlTask(void *argument)
{
    TickType_t lastWakeTime = xTaskGetTickCount();
    const TickType_t period = pdMS_TO_TICKS(10);

    for (;;) {
        RunControlLoop();
        vTaskDelayUntil(&lastWakeTime, period);
    }
}
```

区别：

```text
vTaskDelay:
  从调用时刻开始延时，周期会受执行时间影响。

vTaskDelayUntil:
  按绝对节拍运行，更适合固定频率控制循环。
```

### 6.6 任务删除、挂起、恢复

删除任务：

```c
vTaskDelete(taskHandle);
vTaskDelete(NULL);  // 删除当前任务
```

挂起任务：

```c
vTaskSuspend(taskHandle);
vTaskSuspend(NULL); // 挂起当前任务
```

恢复任务：

```c
vTaskResume(taskHandle);
```

中断中恢复：

```c
xTaskResumeFromISR(taskHandle);
```

建议：

```text
初学阶段少用挂起/恢复控制业务流程。
多数场景用队列、信号量、事件组、任务通知更清晰。
```

## 7. Queue：队列

### 7.1 队列解决什么问题

队列用于任务之间传数据。

```text
任务 A 生产数据 -> xQueueSend -> Queue -> xQueueReceive -> 任务 B 消费数据
```

队列的特点：

```text
按元素复制数据。
可以阻塞等待。
内部有同步保护。
适合传结构体、命令、采样值、事件消息。
```

### 7.2 xQueueCreate

函数原型：

```c
QueueHandle_t xQueueCreate(
    UBaseType_t uxQueueLength,
    UBaseType_t uxItemSize
);
```

示例：传整数

```c
QueueHandle_t adcQueue = xQueueCreate(10, sizeof(uint16_t));
```

示例：传结构体

```c
typedef struct {
    uint8_t id;
    uint16_t value;
} SensorMsg_t;

QueueHandle_t sensorQueue = xQueueCreate(8, sizeof(SensorMsg_t));
```

参数解释：

| 参数 | 含义 |
|---|---|
| `uxQueueLength` | 队列最多存多少个元素 |
| `uxItemSize` | 每个元素多少字节 |

常见坑：

```text
uxQueueLength 是元素个数，不是字节数。
uxItemSize 是单个元素大小。
xQueueSend 会复制 uxItemSize 个字节到队列里。
```

### 7.3 xQueueSend

函数原型：

```c
BaseType_t xQueueSend(
    QueueHandle_t xQueue,
    const void * pvItemToQueue,
    TickType_t xTicksToWait
);
```

示例：

```c
SensorMsg_t msg = {
    .id = 1,
    .value = 1234,
};

if (xQueueSend(sensorQueue, &msg, pdMS_TO_TICKS(10)) != pdPASS) {
    // 队列满，发送失败
}
```

参数解释：

| 参数 | 含义 |
|---|---|
| `xQueue` | 队列句柄 |
| `pvItemToQueue` | 要发送的数据地址 |
| `xTicksToWait` | 队列满时最多等待多久 |

等待时间：

```text
0:
  不等待，立刻返回。

pdMS_TO_TICKS(10):
  最多等 10ms。

portMAX_DELAY:
  一直等，前提是开启相关配置。
```

### 7.4 xQueueReceive

函数原型：

```c
BaseType_t xQueueReceive(
    QueueHandle_t xQueue,
    void * const pvBuffer,
    TickType_t xTicksToWait
);
```

示例：

```c
SensorMsg_t msg;

if (xQueueReceive(sensorQueue, &msg, portMAX_DELAY) == pdPASS) {
    ProcessSensorMsg(&msg);
}
```

含义：

```text
如果队列有数据，复制一份到 msg。
如果队列为空，根据 xTicksToWait 决定是否阻塞等待。
```

### 7.5 中断中发送队列

```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    uint8_t data = rxByte;

    xQueueSendFromISR(uartRxQueue, &data, &xHigherPriorityTaskWoken);

    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

核心：

```text
ISR 中用 xQueueSendFromISR。
不要在 ISR 中调用会阻塞的普通 API。
```

### 7.6 队列使用套路

```text
1. 定义消息结构体。
2. xQueueCreate 创建队列。
3. 生产者 xQueueSend。
4. 消费者 xQueueReceive。
5. 检查返回值。
6. 中断里用 FromISR 版本。
```

## 8. Semaphore：信号量

### 8.1 二值信号量

二值信号量适合“事件通知”：

```text
中断告诉任务：按键来了。
DMA 回调告诉任务：接收完成。
任务 A 告诉任务 B：某件事发生了。
```

创建：

```c
SemaphoreHandle_t buttonSem = xSemaphoreCreateBinary();
```

任务等待：

```c
void ButtonTask(void *argument)
{
    for (;;) {
        if (xSemaphoreTake(buttonSem, portMAX_DELAY) == pdTRUE) {
            HandleButton();
        }
    }
}
```

中断释放：

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    xSemaphoreGiveFromISR(buttonSem, &xHigherPriorityTaskWoken);

    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

### 8.2 计数信号量

计数信号量适合“多个相同资源”或“累计事件次数”。

创建：

```c
SemaphoreHandle_t countSem = xSemaphoreCreateCounting(10, 0);
```

含义：

```text
最大计数 10。
初始计数 0。
Give 一次计数加 1。
Take 一次计数减 1。
```

### 8.3 信号量和队列的区别

```text
Queue:
  传数据。

Semaphore:
  传事件或资源数量，不传具体数据。
```

如果你需要知道“发生了什么数据”，用队列。

如果你只需要知道“发生了”，用信号量或任务通知。

## 9. Mutex：互斥量

### 9.1 互斥量解决什么问题

互斥量用于保护共享资源：

```text
UART printf
SPI 总线
I2C 总线
共享全局结构体
文件系统
显示屏
```

创建：

```c
SemaphoreHandle_t uartMutex = xSemaphoreCreateMutex();
```

使用：

```c
if (xSemaphoreTake(uartMutex, pdMS_TO_TICKS(50)) == pdTRUE) {
    HAL_UART_Transmit(&huart1, data, len, 100);
    xSemaphoreGive(uartMutex);
}
```

核心原则：

```text
谁拿锁，谁释放。
拿锁后尽快释放。
不要在持有 mutex 时长时间 delay。
不要在 ISR 中使用 mutex。
```

### 9.2 Mutex 和 Binary Semaphore 区别

| 对象 | 主要用途 | 是否有优先级继承 |
|---|---|---|
| Binary Semaphore | 任务同步、事件通知 | 通常没有 |
| Mutex | 资源互斥保护 | 有 |

优先级继承用于缓解优先级翻转。

结论：

```text
保护共享资源，用 Mutex。
任务同步通知，用 Binary Semaphore 或 Task Notification。
```

### 9.3 递归互斥量

递归互斥量允许同一个任务多次获取同一把锁。

创建：

```c
SemaphoreHandle_t recursiveMutex = xSemaphoreCreateRecursiveMutex();
```

获取和释放：

```c
xSemaphoreTakeRecursive(recursiveMutex, portMAX_DELAY);
xSemaphoreGiveRecursive(recursiveMutex);
```

注意：

```text
获取几次，就必须释放几次。
普通场景优先用普通 Mutex。
```

## 10. Event Group：事件组

### 10.1 事件组解决什么问题

事件组适合等待多个条件：

```text
等待 WiFi 已连接 + MQTT 已连接。
等待 传感器1完成 + 传感器2完成。
等待 任意一个按键事件。
```

事件组本质是一个 bit 集合。

```c
#define BIT_KEY1   (1 << 0)
#define BIT_KEY2   (1 << 1)
#define BIT_UART   (1 << 2)
```

### 10.2 创建事件组

```c
EventGroupHandle_t eventGroup = xEventGroupCreate();
```

### 10.3 设置事件位

任务中：

```c
xEventGroupSetBits(eventGroup, BIT_KEY1);
```

中断中：

```c
xEventGroupSetBitsFromISR(eventGroup, BIT_KEY1, &xHigherPriorityTaskWoken);
```

### 10.4 等待事件位

函数原型：

```c
EventBits_t xEventGroupWaitBits(
    EventGroupHandle_t xEventGroup,
    EventBits_t uxBitsToWaitFor,
    BaseType_t xClearOnExit,
    BaseType_t xWaitForAllBits,
    TickType_t xTicksToWait
);
```

等待任意一个事件：

```c
EventBits_t bits = xEventGroupWaitBits(
    eventGroup,
    BIT_KEY1 | BIT_KEY2,
    pdTRUE,
    pdFALSE,
    portMAX_DELAY
);

if (bits & BIT_KEY1) {
    HandleKey1();
}

if (bits & BIT_KEY2) {
    HandleKey2();
}
```

等待所有事件：

```c
xEventGroupWaitBits(
    eventGroup,
    BIT_KEY1 | BIT_KEY2,
    pdTRUE,
    pdTRUE,
    portMAX_DELAY
);
```

参数重点：

| 参数 | 含义 |
|---|---|
| `uxBitsToWaitFor` | 等哪些 bit |
| `xClearOnExit` | 返回时是否清除这些 bit |
| `xWaitForAllBits` | 等全部 bit 还是任意 bit |
| `xTicksToWait` | 最多等待多久 |

### 10.5 事件组常见坑

```text
bit 数量不是完整 32 位都能用，部分高位给内核保留。
xClearOnExit 会影响后续任务是否还能看到同一事件。
多个任务等待同一事件位时，要想清楚是否清除。
```

## 11. Software Timer：软件定时器

### 11.1 软件定时器解决什么问题

软件定时器用于：

```text
延时一段时间后执行回调。
周期性执行轻量回调。
实现超时检测。
```

它不是硬件定时器，回调运行在 FreeRTOS 的 Timer Service Task 中。

### 11.2 xTimerCreate

函数原型：

```c
TimerHandle_t xTimerCreate(
    const char * const pcTimerName,
    const TickType_t xTimerPeriod,
    const UBaseType_t uxAutoReload,
    void * const pvTimerID,
    TimerCallbackFunction_t pxCallbackFunction
);
```

示例：

```c
TimerHandle_t ledTimer = xTimerCreate(
    "LedTimer",
    pdMS_TO_TICKS(500),
    pdTRUE,
    NULL,
    LedTimerCallback
);
```

参数：

| 参数 | 含义 |
|---|---|
| `pcTimerName` | 定时器名，调试用 |
| `xTimerPeriod` | 周期，单位 tick |
| `uxAutoReload` | `pdTRUE` 周期模式，`pdFALSE` 单次模式 |
| `pvTimerID` | 用户 ID |
| `pxCallbackFunction` | 回调函数 |

### 11.3 xTimerStart

```c
xTimerStart(ledTimer, 0);
```

回调：

```c
void LedTimerCallback(TimerHandle_t xTimer)
{
    HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
}
```

### 11.4 定时器回调注意事项

```text
定时器回调不要阻塞。
不要在回调里执行长耗时操作。
不要在回调里调用可能长时间等待的 API。
多个软件定时器共用 Timer Service Task，某个回调卡住会影响其他定时器。
```

如果回调里要做复杂工作：

```text
定时器回调只发通知。
真正工作交给任务执行。
```

## 12. Task Notification：任务通知

### 12.1 为什么它重要

任务通知是 FreeRTOS 非常重要但初学者容易忽略的功能。

它可以在很多场景替代：

```text
二值信号量
计数信号量
轻量事件通知
```

优点：

```text
更快。
更省 RAM。
直接通知某个任务，不需要额外创建队列或信号量对象。
```

### 12.2 最常用：通知一次，任务醒来

任务等待：

```c
void WorkerTask(void *argument)
{
    for (;;) {
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
        DoWork();
    }
}
```

任务中通知：

```c
xTaskNotifyGive(workerTaskHandle);
```

中断中通知：

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    vTaskNotifyGiveFromISR(workerTaskHandle, &xHigherPriorityTaskWoken);

    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

### 12.3 什么时候用任务通知

适合：

```text
一个中断唤醒一个任务。
一个任务唤醒另一个任务。
只需要通知，不需要传复杂数据。
事件接收者明确只有一个任务。
```

不适合：

```text
需要广播给多个任务。
需要传结构体数据。
需要多个生产者复杂排队。
```

## 13. 临界区、调度锁和共享变量

### 13.1 临界区

临界区会关中断，用于保护非常短的关键代码。

```c
taskENTER_CRITICAL();

sharedCounter++;

taskEXIT_CRITICAL();
```

注意：

```text
临界区必须很短。
不要在临界区里调用会阻塞的 API。
不要在临界区里 printf、HAL_Delay、等待外设。
```

### 13.2 调度锁

```c
vTaskSuspendAll();

// 不会发生任务切换，但中断仍然可以发生

xTaskResumeAll();
```

注意：

```text
调度锁不是关中断。
调度锁期间不要调用会阻塞的 API。
必须成对使用。
```

### 13.3 volatile 的作用

中断和任务共享变量时常见：

```c
volatile uint8_t rxDone = 0;
```

`volatile` 只解决“编译器不要优化掉读取”。

它不解决：

```text
互斥访问。
原子性。
多字节变量读写一致性。
任务同步。
```

所以：

```text
volatile 不是锁。
共享资源仍然需要临界区、互斥量、队列或任务通知。
```

## 14. 中断和 FreeRTOS

### 14.1 中断里能做什么

中断里应该：

```text
快速读取/清除硬件状态。
把数据放入队列或缓冲区。
用 FromISR API 通知任务。
尽快退出。
```

中断里不应该：

```text
长时间循环。
printf。
HAL_Delay。
等待信号量。
调用普通 FreeRTOS 阻塞 API。
执行复杂协议解析。
```

### 14.2 中断优先级大坑

在 Cortex-M 上，能调用 FreeRTOS API 的中断优先级必须符合配置限制。

重点配置：

```c
configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY
configMAX_SYSCALL_INTERRUPT_PRIORITY
```

原则：

```text
优先级太高的中断不能调用 FreeRTOS API。
需要调用 FromISR API 的中断，优先级必须不高于 FreeRTOS 允许的最大系统调用中断优先级。
```

STM32 里数值越小，硬件优先级越高，这很容易混淆。

排查方向：

```text
如果 FromISR API 后系统 HardFault 或 assert，
检查 NVIC 优先级和 FreeRTOSConfig.h 的中断优先级配置。
```

## 15. 常用对象选择表

| 场景 | 推荐对象 | 原因 |
|---|---|---|
| 周期执行控制算法 | Task + `vTaskDelayUntil()` | 固定周期 |
| LED 闪烁 | Task 或 Software Timer | 简单周期任务 |
| UART 接收字节交给解析任务 | Queue 或 StreamBuffer | 传数据 |
| DMA 完成通知任务 | Task Notification | 轻量通知 |
| 按键中断通知任务 | Binary Semaphore 或 Task Notification | 事件同步 |
| 多任务共用 UART 打印 | Mutex | 保护共享外设 |
| 等待 WiFi 和 MQTT 都连接 | Event Group | 多事件组合 |
| 周期超时检测 | Software Timer | 定时回调 |
| 多个相同资源计数 | Counting Semaphore | 资源计数 |

更精简的判断：

```text
传数据：Queue。
只通知：Task Notification。
保护资源：Mutex。
等多个条件：Event Group。
周期执行：Task + vTaskDelayUntil 或 Timer。
中断唤醒任务：FromISR API。
```

## 16. CubeMX 任务代码生成方式

CubeMX 创建任务时常见选项：

原笔记截图：CubeMX 任务配置界面，包含任务名、优先级、栈大小、入口函数、代码生成方式等。

![CubeMX 任务配置](<C:\Users\潇思雨\Desktop\图片\QQ截图20231209113250.png>)

```text
Default
As weak
As external
```

### 16.1 Default

CubeMX 生成任务函数定义，通常在 `freertos.c` 中。

原笔记截图：Default 方式生成的任务函数示例。

![CubeMX Default 任务函数](https://img-blog.csdnimg.cn/20200823210848113.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDc5MzQ5MQ==,size_16,color_FFFFFF,t_70)

适合：

```text
快速实验。
简单工程。
```

缺点：

```text
业务代码容易堆在 freertos.c。
多次生成代码时要注意 USER CODE 区域。
```

### 16.2 As weak

CubeMX 生成弱函数，你可以在其他文件中重新实现同名函数。

原笔记截图：As weak 方式生成的弱函数示例。

![CubeMX As weak 任务函数](https://img-blog.csdnimg.cn/2020082321141682.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDc5MzQ5MQ==,size_16,color_FFFFFF,t_70)

特点：

```text
如果你没有实现，默认弱函数仍然存在。
如果你实现了同名强函数，链接时会使用你的实现。
```

### 16.3 As external

CubeMX 只声明外部函数，你必须自己实现。

适合：

```text
工程结构更清晰。
任务函数放到独立模块。
```

注意：

```text
如果没有实现，会链接报错。
```

建议：

```text
正式项目更推荐 As external。
任务逻辑放到 app_xxx.c / app_xxx.h。
freertos.c 尽量只负责创建对象和启动任务。
```

## 17. 调试和排错

### 17.1 任务创建失败

现象：

```text
xTaskCreate 返回 pdFAIL。
osThreadNew 返回 NULL。
```

优先检查：

```text
configTOTAL_HEAP_SIZE 是否太小。
任务栈是否设置太大。
是否创建了太多队列、信号量、定时器。
heap_x.c 是否正确加入工程。
```

### 17.2 运行一会儿 HardFault

常见原因：

```text
任务栈溢出。
数组越界。
中断优先级配置错误。
从 ISR 调用了普通阻塞 API。
野指针或释放后使用。
```

建议开启：

```c
#define configCHECK_FOR_STACK_OVERFLOW 2
#define configUSE_MALLOC_FAILED_HOOK 1
```

实现钩子：

```c
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName)
{
    taskDISABLE_INTERRUPTS();
    for (;;) {
    }
}

void vApplicationMallocFailedHook(void)
{
    taskDISABLE_INTERRUPTS();
    for (;;) {
    }
}
```

### 17.3 任务不运行

检查：

```text
调度器是否启动：vTaskStartScheduler()。
任务是否创建成功。
任务优先级是否太低。
高优先级任务是否死循环不阻塞。
任务是否被挂起。
是否卡在等待队列/信号量/事件。
```

### 17.4 队列收不到数据

检查：

```text
队列句柄是否为 NULL。
xQueueCreate 是否成功。
xQueueSend 返回值是否 pdPASS。
xQueueReceive 等待时间是否合理。
发送和接收的数据类型大小是否一致。
是否在 ISR 中错误使用普通 xQueueSend。
```

### 17.5 信号量等不到

检查：

```text
信号量是否创建成功。
Give 是否真的执行。
ISR 中是否用 GiveFromISR。
是否被其他任务先 Take。
等待时间是否过短。
```

### 17.6 定时器不触发

检查：

```text
configUSE_TIMERS 是否为 1。
xTimerCreate 是否成功。
xTimerStart 是否调用。
Timer Service Task 优先级是否太低。
回调是否被其他定时器回调阻塞。
```

## 18. 最小完整示例：按键中断通知任务点灯

需求：

```text
按键产生外部中断。
中断中不直接处理复杂逻辑。
中断通知任务。
任务被唤醒后切换 LED。
```

全局变量：

```c
TaskHandle_t buttonTaskHandle = NULL;
```

任务：

```c
void ButtonTask(void *argument)
{
    for (;;) {
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
        HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
    }
}
```

创建任务：

```c
xTaskCreate(
    ButtonTask,
    "ButtonTask",
    256,
    NULL,
    3,
    &buttonTaskHandle
);
```

中断回调：

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == KEY_Pin) {
        BaseType_t xHigherPriorityTaskWoken = pdFALSE;

        vTaskNotifyGiveFromISR(buttonTaskHandle, &xHigherPriorityTaskWoken);

        portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    }
}
```

这个例子体现的关键套路：

```text
中断只通知。
任务做业务。
FromISR API 唤醒任务。
portYIELD_FROM_ISR 让高优先级任务及时运行。
```

## 19. 最小完整示例：UART 接收队列

需求：

```text
UART 中断收到字节。
字节放入队列。
解析任务从队列中取字节并处理。
```

队列：

```c
QueueHandle_t uartRxQueue = NULL;
uint8_t rxByte;
```

初始化：

```c
uartRxQueue = xQueueCreate(64, sizeof(uint8_t));
HAL_UART_Receive_IT(&huart1, &rxByte, 1);
```

中断回调：

```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1) {
        BaseType_t xHigherPriorityTaskWoken = pdFALSE;

        xQueueSendFromISR(uartRxQueue, &rxByte, &xHigherPriorityTaskWoken);

        HAL_UART_Receive_IT(&huart1, &rxByte, 1);

        portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    }
}
```

解析任务：

```c
void UartParseTask(void *argument)
{
    uint8_t ch;

    for (;;) {
        if (xQueueReceive(uartRxQueue, &ch, portMAX_DELAY) == pdPASS) {
            ParseByte(ch);
        }
    }
}
```

关键点：

```text
中断只收字节并入队。
协议解析放到任务里。
队列元素大小是 sizeof(uint8_t)。
ISR 中使用 xQueueSendFromISR。
```

## 20. API 速查表

原笔记截图：FreeRTOS 系统内核控制函数。初学阶段这些 API 多数不需要直接使用，理解用途即可。

![FreeRTOS 系统内核控制函数](https://img-blog.csdnimg.cn/20210907114559835.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAU291cGplcnJ5,size_20,color_FFFFFF,t_70,g_se,x_16)

原笔记截图：其他任务 API 函数。实际开发中优先掌握任务创建、延时、优先级、删除、挂起恢复即可。

![FreeRTOS 其他任务 API](https://img-blog.csdnimg.cn/20210907114654219.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAU291cGplcnJ5,size_20,color_FFFFFF,t_70,g_se,x_16)

### 20.1 任务 API

| API | 用途 |
|---|---|
| `xTaskCreate()` | 动态创建任务 |
| `xTaskCreateStatic()` | 静态创建任务 |
| `vTaskDelete()` | 删除任务 |
| `vTaskDelay()` | 相对延时 |
| `vTaskDelayUntil()` | 绝对周期延时 |
| `vTaskSuspend()` | 挂起任务 |
| `vTaskResume()` | 恢复任务 |
| `xTaskGetTickCount()` | 获取系统 tick |
| `uxTaskPriorityGet()` | 获取任务优先级 |
| `vTaskPrioritySet()` | 设置任务优先级 |

### 20.2 队列 API

| API | 用途 |
|---|---|
| `xQueueCreate()` | 创建队列 |
| `xQueueSend()` | 发送到队列尾 |
| `xQueueSendToFront()` | 发送到队列头 |
| `xQueueReceive()` | 接收并移除 |
| `xQueuePeek()` | 查看但不移除 |
| `uxQueueMessagesWaiting()` | 查看已有消息数 |
| `uxQueueSpacesAvailable()` | 查看剩余空间 |
| `xQueueReset()` | 重置队列 |
| `xQueueSendFromISR()` | ISR 中发送 |
| `xQueueReceiveFromISR()` | ISR 中接收 |

### 20.3 信号量和互斥量 API

| API | 用途 |
|---|---|
| `xSemaphoreCreateBinary()` | 创建二值信号量 |
| `xSemaphoreCreateCounting()` | 创建计数信号量 |
| `xSemaphoreCreateMutex()` | 创建互斥量 |
| `xSemaphoreCreateRecursiveMutex()` | 创建递归互斥量 |
| `xSemaphoreTake()` | 获取 |
| `xSemaphoreGive()` | 释放 |
| `xSemaphoreGiveFromISR()` | ISR 中释放 |
| `xSemaphoreTakeRecursive()` | 获取递归互斥量 |
| `xSemaphoreGiveRecursive()` | 释放递归互斥量 |

### 20.4 事件组 API

| API | 用途 |
|---|---|
| `xEventGroupCreate()` | 创建事件组 |
| `xEventGroupSetBits()` | 设置事件位 |
| `xEventGroupClearBits()` | 清除事件位 |
| `xEventGroupWaitBits()` | 等待事件位 |
| `xEventGroupGetBits()` | 获取当前事件位 |
| `xEventGroupSetBitsFromISR()` | ISR 中设置事件位 |

### 20.5 软件定时器 API

| API | 用途 |
|---|---|
| `xTimerCreate()` | 创建定时器 |
| `xTimerStart()` | 启动定时器 |
| `xTimerStop()` | 停止定时器 |
| `xTimerReset()` | 复位定时器 |
| `xTimerChangePeriod()` | 修改周期 |
| `pvTimerGetTimerID()` | 获取定时器 ID |
| `vTimerSetTimerID()` | 设置定时器 ID |

## 21. 最关键的避坑清单

```text
1. 任务循环里必须 delay、阻塞或等待事件。
2. 中断里不要调用普通 FreeRTOS API，要用 FromISR 版本。
3. 中断里不要做复杂逻辑，通知任务处理。
4. xTaskCreate 的栈深度单位和 CMSIS stack_size 单位可能不同。
5. 队列传的是数据拷贝，不是自动共享对象。
6. 保护共享资源用 Mutex，不要用普通全局变量硬扛。
7. 任务同步优先考虑 Task Notification，它轻量高效。
8. Software Timer 回调不能阻塞。
9. configTOTAL_HEAP_SIZE 不够会导致对象创建失败。
10. 栈溢出是 HardFault 的高发原因。
11. HAL_Delay 不适合在 FreeRTOS 任务里作为常规延时。
12. 持有 Mutex 时不要长时间 delay。
13. 临界区必须短，不能把大段业务代码包进去。
14. FromISR API 后必要时调用 portYIELD_FROM_ISR。
15. FreeRTOS 中优先级数值越大，任务优先级越高。
```

## 22. 学习路线

建议按这个顺序掌握：

```text
1. Task：会创建任务，会 delay，会理解优先级。
2. Queue：会在任务之间传结构体。
3. Semaphore / Task Notification：会让中断唤醒任务。
4. Mutex：会保护 UART、I2C、SPI 等共享外设。
5. Event Group：会等待多个事件组合。
6. Software Timer：会做轻量周期回调。
7. Stack / Heap / Hook：会排查创建失败和 HardFault。
8. ISR priority：会处理 FromISR 和中断优先级问题。
9. CubeMX 代码结构：会把业务代码从 freertos.c 中拆出去。
```

最终总纲：

```text
FreeRTOS 开发的本质是：
用 Task 拆并发逻辑，
用 Queue 传数据，
用 Notification/Semaphore 做同步，
用 Mutex 保护共享资源，
用 Event Group 等组合条件，
用 Timer 做轻量定时，
用 FromISR API 连接中断和任务，
用 Stack/Heap/Hook/Trace 排查稳定性问题。
```
