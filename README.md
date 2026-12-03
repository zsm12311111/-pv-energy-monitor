<div align="center">

# 光伏储能监测盒 · PV Energy Storage Monitor

**STM32 嵌入式系统 · 从零到通电演示的完整作品**

[![STM32](https://img.shields.io/badge/STM32-F103C8T6-blue)](https://github.com/zsm12311111/-pv-energy-monitor)
[![框架](https://img.shields.io/badge/PlatformIO-Arduino-orange)](https://github.com/zsm12311111/-pv-energy-monitor)
[![语言](https://img.shields.io/badge/C%2FC%2B%2B-Embedded-green)](https://github.com/zsm12311111/-pv-energy-monitor)
[![接口](https://img.shields.io/badge/I2C%2F1--Wire%2FUART-3种-lightgrey)](https://github.com/zsm12311111/-pv-energy-monitor)
[![License](https://img.shields.io/badge/License-MIT-blueviolet)](https://github.com/zsm12311111/-pv-energy-monitor)

</div>

## ✨ 项目亮点

> **两周从零独立完成**：看原理图 → 搭电路 → 写代码 → 通电演示 → 作品化（GitHub + 软著申请中）。

| 能力 | 体现 |
|------|------|
| ⚡ 传感器采集 | INA226（电压/电流）+ DS18B20（温度） |
| 🖥️ 显示交互 | OLED 三页显示，按键切换 |
| 🛡️ 电源管理 | BMS 过充过放保护（电源管理芯片应用） |
| 📡 通信接口 | I2C + 1-Wire + UART + ADC + GPIO + 定时器 |
| 🚀 作品化 | GitHub 仓库 + 软件著作权（申请中） |

## 📖 项目简介

本项目是一个可通电演示的嵌入式实物：以太阳能板为输入，经充电管理模块为 18650 锂电池充电，由 STM32F103C8T6 实时采集**电池电压、充电电流、温度**，通过 OLED 实时显示，支持按键切换页面与串口数据导出，并实现 BMS 过充过放保护。

项目面向**集成电路**方向转专业面试，重点证明：

- **嵌入式开发**：STM32 编程、C 语言、I2C / ADC / GPIO / 定时器；
- **电路与电源管理**：锂电池充放电管理、BMS 过充过放保护（电源管理芯片应用）、电路接口设计与动手能力。

## 🧩 系统架构

![系统框图](系统框图.svg)

## ⚙️ 硬件接线

### STM32 引脚分配

| 模块 | 接口 | STM32 引脚 | 备注 |
|------|------|-----------|------|
| OLED（SSD1306） | I2C SDA / SCL | PB7 / PB6 | 0x3C |
| INA226（电流/电压） | I2C SDA / SCL | PB7 / PB6（共用） | 0x40 |
| INA226 | VIN+ / VIN- | 电池正极 / 负载 | 串入电流回路 |
| DS18B20（温度） | 1-Wire DQ | PB0 | DQ↔VCC 加 4.7kΩ 上拉 |
| 按键 ×2 | GPIO | PA1 / PA2 | 低电平触发 |
| 电池电压采样（备用） | ADC | PA0 | 10k/10k 分压 |
| 串口（CH340） | UART | TX→PA10，RX→PA9 | 115200 |

完整接线图：[STM32 接线图](STM32接线图.svg) · [储能回路接线图](储能回路接线图.svg)

## 🖼️ 实物照片与演示

![screen](images/screen.jpg)
**图 1 · 第一次点亮屏幕显示读数**

![wiring](images/wiring.jpg)
**图 2 · 第一次根据 EDA 原理图连线**

![building](images/building.jpg)
**图 3 · 连接光敏模块和杜邦线**

![parts](images/parts.jpg)
**图 4 · 购买的物料**

📹 **演示视频**：[光敏电阻显示读数演示](images/demo.mp4)

## 🧠 软件设计

### 技术要点

- **I2C 总线**：OLED 与 INA226 共用 I2C1（PB6/PB7），地址 0x3C / 0x40
- **1-Wire 总线**：DS18B20 单总线通信
- **ADC 采集**：12 位 ADC，10k/10k 分压测电压（备选）
- **GPIO + 按键消抖**：低电平触发 + 延时消抖
- **状态机**：3 页面切换显示
- **BMS 逻辑**：电压阈值判断 + LED 指示

### 页面设计

| 页面 | 内容 |
|------|------|
| 第 1 页 | 电压（大字）+ 电流 + 充/放电状态 |
| 第 2 页 | 温度（大字）+ 电量百分比 |
| 第 3 页 | FULL / OK / LOW 状态 + 电量条 |

### BMS 保护逻辑

- 满电：≥ 4.2V → 显示 `FULL`、板载 LED 常亮
- 欠压：≤ 3.0V → 显示 `LOW!`、LED 快闪
- 电量估算：`SoC = (V − 3.0) / (4.2 − 3.0) × 100%`

### 串口数据格式

```
电压(V),电流(mA),温度(℃)
3.92,120,25.3
```

## 🛒 物料清单

| 物料 | 规格 | 用途 |
|------|------|------|
| STM32F103C8T6 开发板 | Blue Pill | 主控 |
| 太阳能板 | 5.5V / 200-400mA | 光伏输入 |
| 充电管理模块 | CN3791 / TP4056 | 充电管理 |
| 18650 锂电池 + 电池座 | 带保护板 | 储能 |
| OLED 显示屏 | 0.96 寸 SSD1306 I2C | 显示 |
| INA226 模块 | 电流/电压检测 | 测电流电压 |
| DS18B20 | 温度传感器 | 测温度 |
| 按键 ×2 | 微动开关 | 翻页 |
| USB 小风扇 | 5V | 放电负载 |
| CH340 USB-TTL | 串口 | 数据导出 |
| 10kΩ 电阻 ×2 | 分压 | ADC 测电压 |

## 🚀 开发环境与烧录

- 框架：PlatformIO + Arduino（STM32duino core）
- 芯片：STM32F103C8T6（ARM Cortex-M3，72MHz）
- 依赖库：Adafruit SSD1306、Adafruit GFX、OneWire、DallasTemperature、Rob Tillaart INA226

烧录方式：

1. ST-Link 拖拽烧录（复制 firmware.bin 到 ST-Link 的 MBED 盘）
2. ST-Link SWD（OpenOCD，老固件需用 HLA 模式）

## 📝 使用说明

1. 上电 OLED 自动点亮，默认显示电压/电流页；
2. PA1（下一页）/ PA2（上一页）切换页面；
3. 太阳能板置于光照下，充电模块指示灯亮，电池开始充电；
4. 接上 USB 小风扇演示放电，屏幕显示放电电流；
5. 串口连接 CH340，实时导出 `电压,电流,温度`。

## 🔧 常见问题

| 问题 | 排查 |
|------|------|
| 屏幕不亮 | 查 OLED 的 VCC / GND / SDA / SCL |
| 电压显示 0 | 查 INA226 的 VIN+ 是否接电池、I2C 是否连通 |
| 温度显示 -- | 查 DS18B20 的 DQ 线 + 4.7kΩ 上拉 |
| 充电灯不亮 | 光照不足（需强光）或 IN+/IN- 接线 |

## 📈 成果与版本

- **V1.0**（2026-11）：OLED 显示 + DS18B20 温度 + INA226 电压电流 + 按键翻页 + BMS 逻辑 + 串口导出
- 📄 软件著作权：申请中

## 👤 作者

- 郑善铭 · GitHub：[@zsm12311111](https://github.com/zsm12311111)

---

<div align="center">

**从零到通电演示，两周独立完成 · 集成电路方向转专业作品**

</div>
