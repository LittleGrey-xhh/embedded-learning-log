# 嵌入式学习日记

> 一个本科生的嵌入式学习全过程：C 语言 → STM32 裸机 → FreeRTOS → ESP32 → ARM Linux → PCB 设计。
>
> 每天一记，只写**知识点、踩过的坑、待办**，不写流水账。格式规范见 [learning-log-guide.md](learning-log-guide.md)。

---

## 技能索引

| 领域 | 掌握内容 | 落地项目 |
|---|---|---|
| **STM32 裸机** | GPIO / EXTI / TIM（PWM、定时中断）/ I2C / SPI / UART / ADC+DMA | [SCARA 码垛机械臂](https://github.com/LittleGrey-xhh/scara-palletizing-arm)、CO₂ 监测仪 |
| **RTOS** | FreeRTOS 任务划分、队列（覆盖式/不丢失）、二值信号量、中断优先级约束 | LoRa + MQTT 智慧农业网关 |
| **通信协议** | LoRa P2P 私有帧、MQTT 3.1.1、串口命令协议、AT 指令透传、TCP 长度前缀分帧 | 智慧农业双板、ESP32 音视频终端 |
| **运动控制** | 平面二连杆逆运动学（余弦定理）、梯形加减速、回零状态机、舵机脉宽标定 | [SCARA 码垛机械臂](https://github.com/LittleGrey-xhh/scara-palletizing-arm) |
| **上位机 / 工具** | Python + pyserial、示教-复现序列、串口双口同步抓取、Keil 工程批量维护脚本 | `arm_teacher.py`、`serial_monitor.py` |
| **开发环境** | STM32CubeMX / Keil MDK AC5 / arm-none-eabi-gcc / ESP-IDF / CMake 交叉编译 | — |
| **硬件** | 原理图解读、嘉立创 EDA 画板与审板、万用表排障、焊接 | USB-C 受电接口板、5V→12V 升压 |
| **语言** | C（主）、Python、少量 C++ / 汇编 | — |

---

## 项目

| 项目 | 内容 | 状态 |
|---|---|---|
| **[立柱式 SCARA 码垛机械臂](https://github.com/LittleGrey-xhh/scara-palletizing-arm)** | 四轴 + 丝杆升降，STM32F103 逆运动学与运动控制，示教-复现上位机。Z 轴回零重复性 0.0125mm、单次落点误差 5mm | 已开源 |
| **LoRa + MQTT 智慧农业** | 中控板 + 终端板双板，FreeRTOS 三任务双队列，私有 9 字节控制帧，云端小程序下发 | 开源整理中 |
| **ESP32-S3 语音交互终端** | 基于开源小智固件的二次开发，定位并修复 8 处并发 / 内存 / 协议栈缺陷 | 开源整理中 |
| **[GEC6818 ARM Linux 语音助手](https://github.com/LittleGrey-xhh/arm-linux-voice-terminal)** | 板端采集与界面 + PC 端 FunASR 识别，自定义 TCP 协议、断线重连 | 已开源 |
| **[Synares 病毒排查实录](https://github.com/LittleGrey-xhh/synares-incident-report)** | Windows 主机宏病毒感染的一次完整应急响应（已脱敏） | 已开源 |

---

## 学习日记

| 月份 | 内容 |
|---|---|
| [2026-12](学习日记/2026-12.md) · 进行中 | 四层 PCB 底板设计、ADC/霍尔/RFID、光电码盘与减速电机排障 |
| [2026-11](归档/2026-11.md) | 机械臂整机联调：限位、回零、腕转解耦、示教复现 |
| [2026-10](归档/2026-10.md) | STM32 外设、LoRa + MQTT 全链路、机械臂立项 |
| [2026-09](归档/2026-09.md) | FreeRTOS、PCB 设计、ARM Linux 语音终端 |
| [2026-08](归档/2026-08.md) | 文件 IO、动静态库、pthread、网络编程 |
| [2026-07](归档/2026-07.md) | C 语言基础、数据结构、LeetCode |

---

## 最近在学

<!-- RECENT:BEGIN -->
> 自动生成于 2026-12，由 `sync.py` 从当月笔记提取，不要手改。

- **12.18** — 今天把 3D 装配、减速箱规格书和调试记录串起来看，理清了槽型光电码盘参数与相位、测试口径统一，以及闭环样机的串口工程调试模式设计。
- **12.17** — 今天围绕减速电机单向异响和轴系偏摆做了实测排查，理清了逐级隔离、频谱定性以及轴端间隙被杠杆放大影响光电码盘的排查思路。
- **12.16** — 假设给收纳盒贴一张无源 RFID 标签，盒盖打开后还能读到标签 ID，程序怎么知道盖子开了？换成磁铁和霍尔传感器，又能读到什么？
- **12.15** — 今天拿多按键分压电路练了一遍 ADC。最容易忽略的地方是，程序读到的是电压，同一个电压可能有好几种解释。
- **12.14** — 电机停了，程序凭什么认定它到家了？今天用一个电动抽屉想明白了归零时容易混淆的两个判断。
<!-- RECENT:END -->

---

## 关于这个仓库

- 每天的笔记在本地 `笔记/` 里写，用 `sync.sh` 同步上来
- 当月正文在 `学习日记/`，历史月份在 `归档/`
- 笔记只记「以后会忘、需要复述」的结论：原理、机制、数据、判据；排查过程不写

如果你也在学嵌入式，欢迎看 [learning-log-guide.md](learning-log-guide.md) 里的记录格式——四段结构（干了什么 / 知识点 / 踩的坑 / 遗留）坚持下来比写多少更重要。
