---
title: fpga4fun（FPGA 实战教程站）
short: fpga4fun
summary: 动手向 FPGA 教程站：从点亮 LED 到 PCI Express，几十个 Verilog 实战项目（VGA/DDS/SDRAM/软核 CPU）
source: https://www.fpga4fun.com/
date: 2026-12-19
tags: [fpga, verilog, tutorial, education, beginner]
---
# fpga4fun（FPGA 实战教程站）

> 老牌 FPGA 动手教程站，口号是 "where FPGAs are fun"——**Learn FPGAs by building things**：从十行 Verilog 点亮 LED 开始，一路做到 RS-232、I2C、SPI、SDRAM、以太网、PCI Express、DDS、数字示波器，甚至一个能塞进 FPGA 角落的软核 CPU。每个专题都按「需要什么硬件 → 原理 → Verilog 代码 → 仿真/实测」展开。

## 核心要点（摘要）

- **定位**：项目驱动（project-based）的 FPGA 入门到进阶教程，不是语法书
- **内容主线**：新手指南 → FPGA 小项目 → 复古游戏/视频 → 外设接口 → 进阶系统（DDS、示波器、CNC、软核）
- **风格**：每个项目给完整可综合 Verilog 与分步讲解，硬件要求写得很具体（几根 IO、多少 MHz 时钟）
- **更新**：站点持续维护到 2024 年（Breakout 游戏、OPL2 复刻等），旧文仍可读

## 详细内容

### 内容地图（官网栏目）

| 栏目 | 代表专题 | 说明 |
|------|----------|------|
| New to FPGAs | What are FPGAs?、FPGA software、HDL tutorials、Your first design | FPGA 内部结构（RAM/引脚/时钟/配置）、设计流程（输入→仿真→管脚→综合→布局布线）、Verilog/VHDL 教程链接 |
| FPGA projects | Music box、LED displays、R/C servos、Text LCD (HD44780)、Quadrature decoder、PWM & 1-bit DAC、Debouncer、Crossing clock domains、Counters | 单引脚蜂鸣、数码管/点阵、舵机 PWM、字符 LCD、正交解码、Σ-Δ DAC、消抖、跨时钟域、二进制/模/Gray/LFSR 计数器与进位链 |
| Retro | VGA、Pong、Breakout、OPL FM music | 用几个引脚生成 VGA 信号；纯硬件乒乓球/打砖块；复刻 Sound Blaster YM3812 合成器 |
| Interfaces | RS-232、JTAG、I2C、EPP、SPI、SD card、PCI、PCI Express、Ethernet 10BASE-T、HDMI、SDRAM | 串口收发、JTAG 边界扫描、I2C 从机、SPI、SD 卡协议、PCI 目标设备、PCIe 事务、10BASE-T 收发 UDP、TMDS 驱动 HDMI、SDRAM 控制器 |
| Advanced | Digital oscilloscope、Graphic LCD、DDS、CNC steppers、Spoc CPU core | 100 MSPS 数字示波器、图形 LCD 视频发生器、直接数字合成（相位累加 + 插值）、多轴步进控制器、微型软核处理器 |
| Electronics & tools | SMD、Crystals & oscillators、ISE quick-start、Quartus quick-start | 贴片焊接、晶振选型、Xilinx ISE / Altera Quartus 首次建工程 |

### 推荐阅读顺序

1. **入门**：`Opto0.html`（10 行 Verilog 点灯）→ `FPGAinfo1/2`（FPGA 是什么、怎么工作）→ `FPGAsoftware1`（软件流程）
2. **打基础**：Debouncer → Counters → Crossing clock domains → PWM & 1-bit DAC
3. **接口练手**：RS-232 / SPI / I2C → SD card / SDRAM → PCIe
4. **综合项目**：VGA + Pong/Breakout、DDS、Digital oscilloscope、Spoc CPU core

### 站点与形式

- 纯静态老式网页，无广告、无付费墙，直接给代码与波形图
- 每个项目开头列出必备硬件（比如 10BASE-T 教程只需要「2 个空闲 IO + 20 MHz 时钟的 FPGA 板」）
- 适合配合一块便宜 FPGA 开发板边看边做

## 个人备注

- 胜在「小步快跑」：每个专题都很短，但把从一个引脚到一个协议的关键 RTL 思路讲清楚，是 basic_verilog 那种「自底向上练手」路线的配套阅读
- 页面风格比较复古、部分截图年代久远，ISE/Quartus 的步骤以现在版本看会略有出入，但 Verilog 代码和原理基本不过时
- 和「一生一芯」的课程路线互补：这个偏 FPGA 外设与项目实战，不涉及处理器流水线微架构

_Last updated: 2026-12-19_