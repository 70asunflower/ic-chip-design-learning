---
title: HDLBits（Verilog 在线刷题）
short: HDLBits
summary: 经典 Verilog 在线练习：约 180 道小题覆盖语法、组合/时序逻辑、FSM 与验证思路，提交即仿真判对错
source: https://hdlbits.01xz.net/wiki/Main_Page
date: 2026-12-19
tags: [verilog, online-judge, practice, education]
links:
  - https://hdlbits.01xz.net/wiki/Problem_sets
---
# HDLBits（Verilog 在线刷题）

> **HDLBits — Verilog Practice**：一套用于练习数字硬件设计的 Verilog 小题集。页面原话是 "Earlier problems follow a tutorial style, while later problems will increasingly challenge your circuit design skills."——前面像教程，后面越来越考电路设计能力。每题只需设计一个小模块，提交后网站用一组测试向量仿真并与参考解比对，立刻给反馈。

## 核心要点（摘要）

- **形式**：选一道题 → 用 Verilog 写电路模块 → 提交 → 自动仿真判对错；可注册账号跨浏览器记录进度
- **规模**：Wiki 题目清单统计约 180 道题，按主题分组、组内由易到难
- **结构**：`Getting Started` → `Verilog Language` → `Circuits` → `Verification: Reading Simulations` → `Verification: Writing Testbenches`，另有一个 CS450 分区
- **官方建议**：`Verilog Language`（练语法）和 `Circuits`（用 Verilog 造电路）**同时推进**，不要按顺序从头到尾刷；先做 Getting Started 熟悉平台
- **附加**：内置 Icarus Verilog 网页仿真接口，可以跑/分享短小的 Verilog 仿真

## 详细内容

### 题目地图

| 大区 | 小节 | 内容 |
|------|------|------|
| Getting Started | Getting Started、Output Zero | 学会使用平台 |
| Verilog Language | Basics / Vectors / Modules: Hierarchy / Procedures / More Verilog Features | wire、门、向量、位拼接与复制、模块例化、always/if/case、for/generate、条件与归约运算等语法 |
| Circuits — Combinational Logic | Basic Gates / Multiplexers / Arithmetic Circuits / Karnaugh Map to Circuit | 门电路、多路选择器、加减法器、卡诺图化简成电路 |
| Circuits — Sequential Logic | Latches & Flip-Flops / Counters / Shift Registers / More Circuits / Finite State Machines | DFF 与锁存器、计数器、移位寄存器（含 LFSR）、元胞自动机、约 30 道 FSM（Moore/Mealy、one-hot、序列识别、PS/2 解析、串行接收机等） |
| Circuits — Building Larger Circuits | 综合小项目 | 计数器 + 移位寄存器 + 序列检测 FSM 组成完整定时器 |
| Verification: Reading Simulations | Finding bugs in code / Build a circuit from a simulation waveform | 给一段有 bug 的代码去修；看仿真波形反推电路 |
| Verification: Writing Testbenches | Clock / Testbench1 / AND gate / Testbench2 / T flip-flop | 写不可综合的 Verilog testbench |
| CS450 | — | 课程附加题目区 |

### 怎么用

1. 打开 `Main_Page`，从 `Getting Started` 或第一题 `step_one` 开始
2. 在网页里写答案并 Submit，页面直接显示 PASS/FAIL 以及出错时的信号对照
3. 想做进度记录就注册用户名密码；每题页也有讨论区可看别人的思路（建议先自己做）

### 难度与节奏

- **语言区**（Verilog Language）：8–10 题一组，基本是某个语法点的即时练习
- **电路区**（Circuits）：从一位门电路到带数据通路的 FSM（如 `fsm_serialdp` 带校验的串行接收机、`review2015` 组综合定时器），是刷题的主体和精华
- **验证区**：先读仿真波形找 bug / 还原电路，再动手写 testbench——很接近实际验证工作的「看波形」训练

## 个人备注

- 公认的 Verilog 入门必刷：题量适中（约 180 题）、判题即时、没有环境门槛；和 USTC Verilog OJ 配合「中文题起步 → HDLBits 进阶」刚刚好
- 精华在 Sequential 里的 FSM 大组和最后的综合题组，能把这些做完，手写 RTL 的底气基本就有了
- 页面是 MediaWiki 做的老式站点，加载稍慢但内容一直可访问（Main_Page 最近编辑于 2024-10）

_Last updated: 2026-12-19_