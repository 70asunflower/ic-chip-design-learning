---
title: ASIC-World Verilog Tutorial（经典 Verilog 教程）
short: ASIC-World
summary: 老牌 ASIC-World 的 Verilog 教程：从一天入门到行为级/综合/PLI，示例均用 Icarus Verilog 仿真验证过
source: https://asic-world.com/verilog/veritut.html
date: 2026-12-19
tags: [verilog, tutorial, reference, education]
---
# ASIC-World Verilog Tutorial（经典 Verilog 教程）

> ASIC-World 网站（Deepak Kumar Tala 自 1998 年维护）的 **Verilog Tutorial** 总目录。它把自己定位成「从入门到随时查阅的参考」：既有出名的 *Verilog In One Day* 速成篇，也有一路讲到门级建模、UDP、行为级、时序控制、testbench 写法、存储器与 FSM、参数化模块、综合、PLI、Verilog-2001、断言与编译器指令的完整章节；原文注明**所有示例均用 Icarus Verilog 仿真过**。

## 核心要点（摘要）

- **教程结构**：Introduction → Verilog In One Day → 历史与设计流程 → 第一个程序 → 语法语义 → 门级 / UDP / 运算符 / 行为级 / 时序控制 / 任务函数 / 系统任务 / testbench / 存储器与 FSM / 参数化模块 / 综合 / PLI / Verilog-2001 / 断言 / 编译器指令 / 速查表
- **特点**：文字 + 小段代码 + 仿真结果，每节很短；`Verilog Quick Reference` 可当案头速查
- **时效**：页面标注更新于 2025-01-07，但主体是 Verilog-2001 时代的内容，几乎没有 SystemVerilog
- **规模**：官网称月访问量超过 100 万 hits，是流传二十多年的老牌资料

## 详细内容

### 章节目录（veritut.html 上的入口）

| 模块 | 章节 |
|------|------|
| 入门 | Introduction、Verilog In One Day、History Of Verilog、Design And Tool Flow、My first program in Verilog |
| 语言基础 | Verilog HDL Syntax And Semantics、Verilog Operators、Compiler Directives、What's new in Verilog 2001 |
| 建模方式 | Gate Level Modeling、User Defined Primitives、Verilog Behavioral Modeling、Procedural Timing Control、Task And Functions、System Task and Function、Parameterized Modules、Assertions In Verilog |
| 工程与验证 | Art of Writing TestBenches、Modeling Memories And FSM、Verilog Synthesis Tutorial、Verilog PLI Tutorial |
| 速查 | Verilog Quick Reference |

### 适合怎么读

1. **零基础**：`Verilog In One Day` 先建立全局印象 → `My first program` 动手 → `Syntax And Semantics` 补齐细节
2. **写 RTL 前**：`Behavioral Modeling`、`Procedural Timing Control`、`Modeling Memories And FSM`、`Parameterized Modules`
3. **要写 testbench / 看综合**：`Art of Writing TestBenches`、`Verilog Synthesis Tutorial`
4. **常备**：`Verilog Quick Reference` 当语法速查

### 站点说明

- 作者：Deepak Kumar Tala（版权声明 1998–2025）
- 示例仿真器：Icarus Verilog（免费开源，与 Icarus Verilog + GTKWave 的本地练习流程可直接衔接）
- 页面提示：站点是早期网页风格，导航靠顶部按钮（Tutorial / Examples / Questions / Tools / Books …）

## 个人备注

- 文字教程里体系最完整、篇幅最友好的老牌资料之一，比直接啃语言标准（IEEE 1800）轻松很多
- 内容停留在 Verilog-2001 为主，SystemVerilog 的 `logic` / `always_ff` / `enum` / 类与约束等要去 ChipVerify 的 SystemVerilog 教程补
- 学完语法配套刷题最佳：USTC Verilog OJ 或 HDLBits；示例都基于 Icarus Verilog，本地装一个 iverilog + gtkwave 就能边看边跑

_Last updated: 2026-12-19_