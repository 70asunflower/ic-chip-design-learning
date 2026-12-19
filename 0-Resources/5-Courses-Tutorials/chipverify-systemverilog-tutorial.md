---
title: ChipVerify SystemVerilog Tutorial
short: ChipVerify SV
summary: ChipVerify 的 SystemVerilog 教程：从设计侧 always_ff/enum/struct 到验证侧 class/约束/覆盖率/断言，带小练习
source: https://chipverify.com/systemverilog/systemverilog-tutorial
date: 2026-12-19
tags: [systemverilog, tutorial, verification, education]
links:
  - https://chipverify.com/
  - https://chipverify.com/systemverilog/systemverilog-for-rtl-design
---
# ChipVerify SystemVerilog Tutorial

> ChipVerify（"Learn VLSI, Chip Design and Verification"）的 **SystemVerilog 系列教程** 第 1 节：Introduction & Basics。它把 SystemVerilog 讲成「Verilog 的两个方向的分叉」——**设计侧**的可综合新语法（`always_comb` / `always_ff` / `enum` / `struct` / `interface`）和**验证侧**的面向对象验证能力（class、约束随机、覆盖率、断言），并说明它们分别对应什么硬件或 testbench 能力。

## 核心要点（摘要）

- **一句话定位**：SystemVerilog 是 Verilog 的超集，同时服务 RTL 设计与验证（HVL），是 UVM 的基础语言
- **两类语法要分开记**：设计可综合（`always_ff`、`logic`、`enum/struct/typedef`、`interface/modport`）vs 仅验证用（`class`、`constraint/randomize`、`mailbox/semaphore`、`covergroup`、virtual interface）
- **讲法实用**：每个语法点都问一句「它搭出了什么硬件 / 它让 testbench 能做什么」；用交通灯 FSM 对比 Verilog 与 SystemVerilog 写法，附常见误区和两道练习题（改状态机、写 testbench）
- **所属体系**：ChipVerify 全站 700+ 示例、16 门课程，另有 Verilog、数字设计、UVM、形式验证、SoC 验证等教程，以及浏览器内的 ChipVerify Lab

## 详细内容

### 本节讲了什么（Introduction & Basics，约 8 分钟，Beginner）

| 小节 | 要点 |
|------|------|
| What Is SystemVerilog? | Verilog 的超集；设计侧更安全（`always_comb/ff/latch` 防锁存器误推、enum 自动编码、struct 打包），验证侧补齐 OOP、约束随机、功能覆盖率、断言 |
| Why Wasn't Verilog Enough? | 门数上百万后：`always` 易误推 latch、没有枚举/信号束；验证缺 class/约束/覆盖率 → SV 同时补两侧 |
| Design vs Verification | 一张对照表分清可综合 vs 仅验证的构造；经验法则：能无时钟存状态、动态分配内存、生成随机值的基本都是验证专用 |
| Testbench 是什么 | testbench 不参与综合；例化设计、驱动输入、比对期望输出；bug 在仿真阶段抓到远比流片后 respin 便宜 |
| 交通灯例子 | `typedef enum logic [1:0] {RED, GREEN, YELLOW}` 对比手写 `parameter 2'b00`——自动编码不冲突、波形显示状态名、类型安全、`.name()` 可直接打印 |
| 常见误区 | 手动编号状态、在模块内定义 enum 却在端口列表用、以为 SV 只能做验证 |
| Practice | Challenge 1：给状态机加 `ALL_RED` 状态；Challenge 2：写 testbench 用 `state.name()` 打印状态 |

### 在 ChipVerify 学习路径里的位置

- 官网推荐路径：Digital Design → Verilog → Computer Architecture → Bus Protocols → **SystemVerilog**（设计轨：SystemVerilog for RTL Design → SoC Design → RTL Synthesis → STA → Physical Design；验证轨：Verification → SystemVerilog → UVM → Formal Verification → SoC Verification → Post-Silicon Validation）
- 只想写 RTL 的读者：页面专门指向 `SystemVerilog for RTL Design` 阅读指南
- 页面还链接了 `SystemVerilog Testbench` 入门文章（例化、驱动、观察的完整示例）

### ChipVerify Lab（官网首页）

浏览器内 EDA 平台，无需安装：Icarus Verilog & Verilator 仿真、SystemVerilog & UVM testbench、Yosys + SkyWater 130nm 综合、OpenSTA 时序、OpenROAD 布局布线、DRC/LVS 与 GDSII、SymbiYosys 形式验证、波形/原理图/覆盖率查看等。

## 个人备注

- 适合作为「Verilog 语法之后、UVM 之前」的 SystemVerilog 第一站：文字清楚、例子短，页面还带可折叠答案的小练习
- 对比 ASIC-World：ASIC-World 覆盖 Verilog-2001 更全，ChipVerify 把 SV 的「设计 vs 验证」区分讲得很透，两者互补
- 看完这部分接 EDA Playground 的 SystemVerilog 20 题练手，再考虑啃 UVM

_Last updated: 2026-12-19_