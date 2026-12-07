---
title: Coral NPU（Google 开源 RISC-V NPU）
short: Coral NPU
summary: Google 开源的 RISC-V NPU IP：标量+向量(RVV 1.0)+矩阵三核，Apache 2.0，面向毫瓦级 always-on 边缘 AI，含 MLIR/IREE 工具链
source: https://github.com/google-coral/coralnpu
date: 2026-12-07
tags: [risc-v, npu, accelerator, edge-ai, open-source, vector, mlir, verilog]
links:
  - https://developers.google.com/coral/guides/hardware/datasheet
  - https://research.google/blog/coral-npu-a-full-stack-platform-for-edge-ai/
  - https://www.eet-china.com/mp/a532963.html
---
# Coral NPU（Google 开源 RISC-V NPU）

> Google Research 与 Google DeepMind 设计、**2025-10-15 以 Apache 2.0 开源**的机器学习加速器 IP。它不是一颗芯片，而是供 SoC 厂商集成的开放核，目标是智能手表、耳机、AR 眼镜等 always-on 设备的超低功耗推理。

> **数据分级**：下文的 ISA / 流水线 / 存储 / 总线 / 验证方法来自 GitHub README（一手）；功耗 / 算力 / 产业分工为媒体转述（标注「媒体」，待官方 datasheet 核实）。

## 核心要点（摘要）

- **身份**：开源 NPU IP（非芯片产品），Google 自己不做芯片，免授权费与版税
- **ISA**：`RV32IMF_Zve32x`（完整串 `rv32imf_zve32x_zicsr_zifencei_zbb`），32 位地址空间
- **三核架构**：标量核（C 可编程）+ 向量核（RVV v1.0 SIMD）+ 矩阵核（量化外积 MAC）
- **流水线**：4 级，顺序发射 / 乱序退休，4-way scalar + 2-way vector dispatch
- **工具链**：MLIR + IREE 编译器，接 PyTorch / JAX / LiteRT(TFLite)，RTOS 用 Zephyr
- **验证**：仓库自带 Cocotb（RTL/网表仿真）与 UVM testbench 协同仿真

## 详细内容

### 硬件构成（一手）

| 组件 | 规格 |
|------|------|
| 标量核 | C 可编程前端，管理后端数据流，run-to-completion 模型 |
| 向量核 | 兼容 RVV v1.0，128-bit SIMD（256-bit 规划中），32 个向量寄存器 |
| 矩阵核 | 量化外积乘加（MAC）引擎，8-bit 输入累加到 32-bit |
| 调度 | 4 级流水、in-order dispatch / out-of-order retire；4-way scalar、2-way vector |
| 紧耦合存储 | 8 KB ITCM + 32 KB DTCM，单周期 SRAM（比 cache 更省电） |
| 总线 | AXI4，同时作为 manager 与 subordinate，供外部 CPU 配置 |

### 性能与产业（媒体口径，待核实）

- 基础版约 **512 GOPS / 几毫瓦**（22 nm 下约 6 mW 的说法见于媒体）
- 矩阵引擎 256 MAC/cycle，可配置到 **1 TOPS**，目标平均推理功耗 <10 mW
- 安全特性媒体提到 CHERI 硬件隔离（官方博客未抓到，待核实）
- 分工：**Google Research + DeepMind 设计并开源 IP**；**芯原 VeriSilicon 提供设计实现与验证服务**（并非共同设计 IP）；**Synaptics 是首个商业硅伙伴**——2025-10 发布 Astra SL2610（首次量产，1 TOPS），2026-10 的 SR200 系列用第二代 Coral IP（200/300/400 GOPS）
- **与旧 Coral Edge TPU 不同**：后者是固定功能 ASIC + 私有编译器，仓库已归档；Coral NPU 是开放 RISC-V 核 + MLIR 工具链，两边模型互不通用

### 上手路径

- 仓库 Quick Start（Bazel 9.1.0 / Python 3.9–3.13）：`bazel run //tests/cocotb:core_mini_axi_sim_cocotb` 跑测试 → `bazel build //examples:coralnpu_v2_hello_world_add_floats` 建二进制 → Verilator sim 运行
- 有 FPGA 仿真板（CoralNPU Nexus）与 MPACT 模拟器；开发板 Coralboard SL 已出货（99.79 美元）
- 验证方法值得单独看：Cocotb 做 RTL/网表仿真，UVM testbench 做协同仿真

## 个人备注

Coral NPU 的价值在于把「AI 优先架构」开源成可集成 IP：先搭矩阵能力，再融入向量与标量，三种运算在同一 ISA 内紧密耦合。对做验证的人，它同时给出 Cocotb + UVM 两套 testbench，是学习开源 NPU 验证流程的现成样本。引用 512 GOPS / 6 mW 这类数字前，建议回官方 datasheet 核对口径。

_Last updated: 2026-12-07_
