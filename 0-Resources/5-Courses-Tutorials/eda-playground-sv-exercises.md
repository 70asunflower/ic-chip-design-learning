---
title: EDA Playground（SystemVerilog 综合练习 v4.2）
short: EDA Playground
summary: Doulos 整理的 SystemVerilog 综合练习 v4.2：20 道题 + 20 份答案，全是 EDA Playground 在线仿真链接，打开即可跑
source: https://eda-playground.readthedocs.io/en/latest/systemverilog_exercises_v4.2.html
date: 2026-12-19
tags: [systemverilog, practice, simulation, tutorial]
links:
  - https://eda-playground.readthedocs.io/en/latest/
  - http://courses.edaplayground.com/
---
# EDA Playground（SystemVerilog 综合练习 v4.2）

> EDA Playground 官方文档站上的 **Comprehensive SystemVerilog Exercises（version 4.2）**：把 20 道 SystemVerilog 综合练习题和 20 份参考解答全部做成了 `courses.edaplayground.com` 的现成工程链接。点开就是浏览器里的 `design.sv` + `testbench.sv` 双栏编辑器，改完点 Run 就能跑仿真、EPWave 看波形，不用装任何工具。

## 核心要点（摘要）

- **内容**：Exercise 1–20 的题目链接 + 对应的 Solution 1–20 链接（每个链接是一个 EDA Playground 可运行工程）
- **用法**：Edit → Save → Run → 勾选 `Open EPWave after run` 看波形（文档页原文写的四步）
- **平台**：EDA Playground 网页版 HDL 在线仿真平台（`courses.edaplayground.com`），由 **Doulos** 维护；配套波形工具 EPWave
- **定位**：面向已经会 Verilog 语法、要练 SystemVerilog 综合能力（设计 / 验证写法）的练习册，自带答案，适合自学

## 详细内容

### 页面给出什么

| 区块 | 数量 | 说明 |
|------|------|------|
| Links to the course exercises | 20 条 | Exercise 1 … Exercise 20，每条指向一个独立的 EDA Playground 工程 |
| Solutions to the course exercises | 20 条 | 与每题一一对应的参考解答工程 |
| 文档说明 | 3 条链接 | 快捷键（Keyboard short cuts）、编译运行选项（compile and run options）、EDA Playground 完整使用说明 |

### 操作流程

1. 打开文档页，点某道 Exercise 链接（进入 EDA Playground，页面里已有该题的模板与 testbench）
2. 修改 `design.sv`（或按题面要求写代码）→ 点 **Save**
3. 点 **Run** 跑仿真；想看波形就先勾选 **Open EPWave after run**
4. 卡住了点同题号的 Solution 链接对照（建议先自己调通再看答案）

### EDA Playground 文档体系

- 帮助文档目录：FAQ、EDA Playground Help、Logging in、Tutorial、Settings & Buttons、Yosys Circuit Diagrams、Tutorials and Code Examples 等
- EDA Playground 本身还有 YouTube 频道，发布 Verilog / SystemVerilog / UVM / VHDL 教程与功能更新
- 平台定位是「浏览器里仿真 Verilog」，适合临时试语法、做课程作业和分享可复现的小例子

## 个人备注

- 和 HDLBits 的「判对错」不同，这里是**有答案的开放式练习**：编辑器 + 仿真器 + 波形都给你，能自己加 `$display` / 看 EPWave 调试，更接近真实工程流程
- 做题前最好先把 SystemVerilog 语法过一遍（同库的 ChipVerify SystemVerilog Tutorial），否则综合练习会卡在语法上
- 页面是 v4.2 版文档，链接指向的工程若打不开或提示登录，先在 `courses.edaplayground.com` 注册免费账号

_Last updated: 2026-12-19_