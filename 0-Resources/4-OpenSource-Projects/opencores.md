---
title: OpenCores（开源 gateware IP 核社区）
short: OpenCores
summary: 1999 年至今的开源 gateware IP 核社区：1294 个项目（I2C/Ethernet/CAN/USB 等），39 万注册用户的 IP 共享平台
source: https://opencores.org/
date: 2026-12-19
tags: [open-source, ip-core, community, repository]
---
# OpenCores（开源 gateware IP 核社区）

> 官网自述 "The reference community for Free and Open Source gateware IP cores"。从 **1999 年**运行至今的老牌开源硬件 IP 社区：托管数字 gateware 项目源码，提供项目展示、管理、版本控制与论坛，是找现成 Verilog / VHDL IP 核（外设控制器、总线接口、处理器核等）的首选入口之一。

## 核心要点（摘要）

- **是什么**：开源 IP 核的集中托管平台（不是单个项目），按「项目 / Cores」组织，每个项目自带仓库与版本控制
- **规模**（官网统计页）：1294 个项目、390,449 注册用户，约 50 万月页面浏览、8 万月访客
- **热门 IP**：I2C 控制器、10/100/1000 Mbps 三速以太网 MAC、CAN 控制器、SPI 主从、USB 2.0 Function Core 等
- **运营方**：社区由 Oliscience 团队维护，并提供基于 OpenCores IP 的专业支持

## 详细内容

### 站点入口

| 入口 | 地址 | 用途 |
|------|------|------|
| 项目浏览 | `opencores.org/projects` | 浏览全部 IP 核，按名称/类别检索 |
| 论坛 | `opencores.org/forum` | 提问、讨论、项目交流 |
| 新闻 | `opencores.org/news` | 社区公告与项目动态 |
| 统计 | `opencores.org/numbers` | 项目数、用户数、访问量 |

### 热门项目（官网首页 Most popular）

- **I2C controller core** — 最经典的 I2C 主/从控制器之一
- **10/100/1000 Mbps tri-mode ethernet MAC** — 三速以太网 MAC
- **Ethernet MAC 10/100 Mbps** — 老牌以太网 MAC
- **CAN Protocol Controller** — CAN 总线控制器
- **SPI Verilog Master and Slave Interface** — SPI 主从接口
- **USB 2.0 Function Core** — USB 2.0 设备控制器
- **I2C Master Slave Core** — I2C 主从核
- **Next486 SoC PC** — 486 级 SoC PC 项目

### 近年更新（Last updated projects 节选）

- openCMUL / openCDIV — 流水线复数乘法器 / 有符号与复数除法器，可原位替换 AMD/Xilinx 对应 IP（整数模式）
- openViterbi — 802.11a/g/n（WiFi）Viterbi 译码器
- OpenRV64、Sarv A RISC-V — RISC-V 处理器核
- minsoc — 小型 SoC
- SDRAM Controller with intelligent bank management — 带 bank 管理的 SDRAM 控制器

### 怎么用

1. 在 `opencores.org/projects` 搜关键词（如 `i2c`、`uart`、`ethmac`、`riscv`）
2. 进项目页看简介、维护状态、下载源码（各项目自带 SVN/Git 仓库或压缩包）
3. **先确认许可证**：OpenCores 只是托管平台，每个项目许可（LGPL / BSD / GPL / 自定义等）由作者决定，商用前逐个核对
4. 老项目较多，下载后建议自己过一遍仿真与 lint，再决定是否集成

## 个人备注

- 做 SoC 或 FPGA 项目要外设 IP 时，先来这里搜一圈往往比从头写快；I2C、SPI、CAN、以太网 MAC 是经过大量项目验证的「老熟人」
- 社区历史悠久（OpenRISC 等早期开源处理器核就出自这一生态），但不少项目多年未更新、文档偏简略，要留意维护活跃度与接口是否好接
- 和库里的 XUANTIE-RV、Coral NPU 等现代开源 IP 互为补充：OpenCores 是「大而全的集市」，那些是「单个成熟项目」

_Last updated: 2026-12-19_