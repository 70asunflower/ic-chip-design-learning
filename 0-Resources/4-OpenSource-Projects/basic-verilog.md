---
title: basic_verilog（Verilog/SystemVerilog 可综合模块集）
short: basic_verilog
summary: pConst 的 Verilog/SystemVerilog 可综合模块集：FIFO/UART/SPI/CDC 等 68 个常用 RTL 模块，带例化模板与 testbench
source: https://github.com/pConst/basic_verilog
date: 2026-12-19
tags: [verilog, systemverilog, rtl, fpga, open-source]
---
# basic_verilog（Verilog/SystemVerilog 可综合模块集）

> pConst（Konstantin Pavlov）从 2015 年起维护的 **Verilog / SystemVerilog 可综合模块库**，目标是在常见 FPGA 工程与主流厂商之间高复用。根目录 68 个源文件 + 39 个 testbench，每个源文件头部带说明和例化模板；CC BY-SA 4.0。

## 核心要点（摘要）

- **定位**：手写 RTL 的「常用积木库」——FIFO、UART、SPI、CDC、仲裁、编码转换等，代码短小、单文件独立
- **难度标记**：README 用 🟢（基础入门）/ 🔴（进阶或专用）给源文件分级，新手从 🟢 看起
- **配套**：多数模块有 `<module>_tb.sv` 测试平台；部分模块同时提供 Verilog-2001 `.v` 与 SystemVerilog `.sv` 两版
- **许可**：CC BY-SA 4.0——可商用，但必须署名并以相同许可分发（与 MIT/Apache 不同，复用代码时要注意）

## 详细内容

### 模块地图（根目录，按用途）

| 类别 | 代表文件 | 说明 |
|------|----------|------|
| FIFO / 缓冲 | `fifo_single_clock_reg_v1/v2.sv`、`fifo_single_clock_ram.sv`、`lifo.sv`、`preview_fifo.sv`、`read_ahead_buf.sv`、`fifo_combiner.sv`、`fifo_operator.sv` | 单时钟 FIFO（寄存器版 / RAM 版）、LIFO 栈、可预读 FIFO、多 FIFO 汇聚与运算 |
| 通信接口 | `uart_tx.sv`、`uart_rx.sv`、`uart_*_shifter.sv`、`uart_debug_printer.sv`、`spi_master.sv`、`prbs_gen_chk.sv`、`axi4l_logger.sv` | UART 收发 / 片内移位收发、SPI 主机、PRBS 生成与校验、AXI4-Lite 抓包 |
| 跨时钟域 | `cdc_data.sv`、`cdc_strobe.sv`、`delay.sv` | 两级数据同步器、单周期 strobe 跨时钟、静态延迟与时钟域同步 |
| 时钟与脉冲 | `clk_divider.sv`、`edge_detect.sv`、`pulse_gen.sv`、`pulse_stretch.sv`、`delayed_event.sv`、`dynamic_delay.sv`、`sim_clk_gen.sv` | 宽分频器、组合边沿检测、脉冲产生/展宽、可调延迟、仿真时钟 |
| 编码 / 转换 | `bin2gray.sv`、`gray2bin.sv`、`bin2pos.sv`、`pos2bin.sv`、`hex2ascii.sv`、`ascii2hex.sv`、`encdec_8b10b.v`、`leave_one_hot.sv`、`reverse_*.sv`、`pack_unpack_array.v` | 格雷码、独热码、ASCII 互转、8b/10b 编解码、位序/维度反转、数组打包宏 |
| 算术 / 信号处理 | `adder_tree.sv`、`fast_counter.sv`、`barrel_shifter.sv`、`moving_average.sv`、`freq_meter.sv`、`pwm_modulator.sv`、`pdm_modulator.sv` | 加法树、快速计数器、桶形移位器、滑动平均、频率计、PWM/PDM 调制 |
| 控制 / 仲裁 | `priority_enc.sv`、`round_robin_enc.sv`、`round_robin_performance_enc.sv`、`pattern_detect.sv`、`encoder.v` | 优先级编码、轮询（round-robin）仲裁、模式检测 |
| 复位 / 锁存 | `reset_set.sv`、`set_reset.sv`、`*_comb.sv`、`soft_latch.sv` | 无亚稳态 SR 触发器（set / reset 优先各一版，含组合输出版）、软锁存 |
| 存储模板 | `true_single_port_write_first_ram.sv`、`true_dual_port_write_first_2_clock_ram.sv` | 单口 / 真双口 write-first RAM |
| 消抖 | `debounce_v1.v`、`debounce_v2.sv` | 按键/输入消抖 |

另外还有 `udp_packet.sv`、`slicer_2d.sv`、`slicer_3d.sv` 等源文件与 5 个头文件（`clogb2.svh`、`gray_functions.vh`、`slicer_functions.vh` 等）。

### 仓库子目录

- `Advanced Synthesis Cookbook/` — Altera cookbook 里的实用代码
- `KCPSM6_Release9_30Sept14/`、`pacoblaze-2.2/` — Xilinx Picoblaze 8 位软核源码及其 Altera 适配版
- `axi_master_slave_templates/`、`avalon_mm_master_templates/`、`dual_port_single_port_ram_templates/`、`xpm/` — AXI / Avalon-MM / Block RAM / Xilinx XPM 模板
- `scripts/`、`scripts_common/`、`scripts_for_intel_hls/`、`scripts_for_xilinx_hls/` — Tcl / 批处理 / HLS 脚本
- `example_projects/`、`benchmark_projects/` — FPGA 工程样板与 IDE 编译基准
- `XilinxBoardStore_with_Alveo_cards_support/` — Xilinx Alveo 加速卡板卡定义

### 上手方式

- 没有统一安装流程：按需拷贝单个 `.sv`/`.v` 文件到工程，按文件头注释里的**例化模板**接线即可
- 入门（🟢）：`bin2gray.sv`、`gray2bin.sv`、`clk_divider.sv`、`edge_detect.sv`、`delay.sv`、`debounce_v1.v`、`hex2ascii.sv`、`uart_rx.sv`、`uart_tx.sv`
- 进阶（🔴）：`fast_counter.sv`、`soft_latch.sv`、单时钟 FIFO（寄存器/RAM 版）、`read_ahead_buf.sv`、`gray_functions.vh`、各类 RAM 模板
- 跑仿真：从 `main_tb.sv` 模板起步，参考 `*_tb.sv`（如 `fifo_single_clock_reg_v2_tb.sv`、`uart_tx_rx_shifter_tb.sv`）

### 项目数据

| 项目 | 详情 |
|------|------|
| 作者 | Konstantin Pavlov（pConst） |
| 建仓 | 2015-12，最近推送 2026-03 |
| 社区 | ~2.0k star（2041）、424 fork、268 commits |
| 语言 | Verilog / SystemVerilog |
| 许可 | CC BY-SA 4.0 |

## 个人备注

- 适合当「查手册」用：一个模块一个文件、代码短、带例化模板和 testbench，写 RTL 时对照着看 CDC 两级同步、脉冲展宽、轮询仲裁、单时钟 FIFO 这些经典写法很省事
- 面向 FPGA 工程与学习练手，不是经过系统验证的量产 IP；引用前自己过一遍 lint / 仿真
- 与库里的 NEORV32、玄铁互补：那些看完整 SoC 和处理器架构，这个看基础积木怎么实现；也是 5-Courses-Tutorials 里「一生一芯」之类课程的配套练习素材

_Last updated: 2026-12-19_