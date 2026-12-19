---
title: USTC VLab Verilog OJ（中科大 Verilog 在线评测）
short: USTC Verilog OJ
summary: 中科大 VLab 的 Verilog 在线评测题库：70 道题覆盖组合/时序逻辑，浏览器写代码提交，自动仿真判题
source: https://verilogoj.ustc.edu.cn/oj/
date: 2026-12-19
tags: [verilog, online-judge, practice, education, chinese]
links:
  - https://verilogoj.ustc.edu.cn/oj/problempage/1
---
# USTC VLab Verilog OJ（中科大 Verilog 在线评测）

> 中国科学技术大学 VLab（YAVG Group）做的 **Verilog 在线评测系统**：浏览器里写 Verilog 模块，提交后后台自动例化你的模块、跑 testbench 仿真并比对波形判分，即时返回结果。题面是中文，风格与英文的 HDLBits 相近，适合 Verilog 入门阶段边学边练。

## 核心要点（摘要）

- **题库规模**：题目列表共 70 条，15 条/页，每题 10 分；难度分档（列表中可见 Easy）
- **题目组织**：按 ID 顺序由浅入深——`输出1`、`输出0`、`wire`、`非门`、`与门`、`向量`、`位操作`……带 Tag（组合逻辑、时序逻辑等）
- **判题方式**：后台把提交的模块和 testbench 一起仿真，dump VCD 波形后与参考结果比对（题面会给出模板 `module top_module(...)` 与示例波形）
- **访问方式**：SPA 网页应用；按社区教程说明使用统一身份认证登录，校外能否直接注册以站点提示为准

## 详细内容

### 题目列表（题面截图可见）

| 字段 | 含义 |
|------|------|
| ID / 题名 | 按序编号，如 1 输出1、3 wire、4 多个端口的模块、5 非门、6 与门、10 向量、13 位操作 |
| 难度 | 如 Easy |
| 通过 / 提交 | 如「输出1」3818 / 3987，用来估难度与常见坑 |
| Tag | 组合逻辑、时序逻辑等知识点 |
| 总分 | 每题 10 分 |

题目覆盖面从纯组合逻辑（assign、门级、向量、位操作）一路到 `always` 过程块、时序逻辑；例如第 62 题要求「分别用 `assign` 语句和 `always` 块实现一个与门」，直接对比两种建模方式。

### 判题流程（社区题解与教程可见）

1. 题面给出模块模板与端口定义，**不要改模块名和端口名**（后台要靠它例化）
2. 在编辑区补全代码，提交
3. 后台 testbench 例化 `top_module`，用 `$dumpfile` / `$dumpvars` 记录 VCD 波形，仿真结束后比较输出
4. 返回通过 / 未通过（部分题面附示例波形帮助自查）

### 怎么用

- 打开 `verilogoj.ustc.edu.cn/oj/` → 题目列表页 `/oj/problempage/1` → 选一道题在浏览器里写代码提交
- 搭配教程一起做：先看 ASIC-World / fpga4fun 学语法，再来这里按 ID 顺序刷
- 想找英文题或更多变体，可换到同库的 HDLBits；题面/题解社区也有对照资料可查

## 个人备注

- 中文题面 + 自动波形比对，对中文学习者比 HDLBits 门槛更低，前 20 题基本是「Verilog 语法检查表」级别的循序练习
- 题目只有 70 道，量不算大，适合当「入门第一轮手写 RTL」的打卡清单；刷完转 HDLBits 巩固更复杂的组合/时序逻辑与 FSM
- 站点是前端渲染的单页应用，直接抓静态 HTML 只能看到「加载中」，要在浏览器里打开

_Last updated: 2026-12-19_