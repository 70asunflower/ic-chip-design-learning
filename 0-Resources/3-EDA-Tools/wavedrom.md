---
title: WaveDrom（在线数字时序图编辑器）
short: WaveDrom
summary: 用 WaveJSON 文本画数字时序图 / 寄存器位域 / 逻辑原理图的开源在线编辑器，可导出 SVG，MIT 许可
source: https://wavedrom.com/editor.html
date: 2026-12-19
tags: [wavedrom, eda, documentation, diagram, open-source]
links:
  - https://wavedrom.com/
  - https://wavedrom.com/tutorial.html
  - https://github.com/wavedrom/wavedrom
---
# WaveDrom（在线数字时序图编辑器）

> 把硬件文档里的波形、寄存器位域、逻辑示意图写成一段 **WaveJSON** 纯文本，由渲染引擎生成确定性 SVG。在线编辑器 `wavedrom.com/editor.html` 左边写 JSON、右边实时出图；开源仓库 MIT 许可，GitHub 3.5k★。

## 核心要点（摘要）

- **三条主线**：Timing 时序图（`signal`）、Registers 寄存器位域（`reg`）、Schematics 逻辑原理图（`assign`，由 logidrom 渲染）
- **时序图写法**：每条波形一个 `wave` 字符串，一个字符对应一拍——`p/n` 时钟、`0/1/x/z` 电平、`=` 延续、`2..9` 彩色数据块
- **文档友好**：纯文本可进 Git 做 diff，导出 SVG 贴进 README / 开题报告 / 专利附图都不糊
- **在线即用**：editor.html 无需安装；生态里有 CLI、编辑器插件与各语言移植，也有 wavedrom.live 的 VCDrom（VCD 波形查看）与 RTL Viz

## 详细内容

### 三种图的入口

| 类型 | 顶层键 | 用途 | 官方教程 |
|------|--------|------|----------|
| 时序图 | `{signal: [...]}` | 周期级接口行为：握手、流水线、总线突发 | `tutorial.html` |
| 寄存器 | `{reg: [...]}` | 寄存器位域 / CSR / DMA 描述符，按 LSB→MSB 声明 | `tutorial-reg.html` |
| 原理图 | `{assign: [...]}` | 组合 / 时序 datapath 示意（logidrom 自动布线） | `tutorial2.html` |

### 时序图常用语法

- **时钟**：`p` / `n` 连续时钟，`P` / `N` 只标出有效沿；`period`、`phase` 可描述 DDR 接口
- **数据**：数字 `2..9` 渲染成不同底色的数据包络，文本按顺序取自 `data` 数组
- **标注**：`['Group', ...]` 嵌套分组、`{}` 空行、`head` / `foot` 周期计数、`node` 节点、`edge`（如 `'a~>b'`）画因果箭头、`|` 表示时间轴断点

```js
{signal: [
  {name: 'clk', wave: 'p.....|...'},
  {name: 'dat', wave: 'x.345x|=.x', data: ['head', 'body', 'tail', 'data']},
  {name: 'req', wave: '0.1..0|1.0'},
  {},
  {name: 'ack', wave: '1.....|01.'}
]}
```

### 寄存器与逻辑原理图

- **reg**：每个字段写 `bits` / `name` / `attr` / `type`；`config: {bits: 32, lanes: 2}` 可把宽寄存器拆成多行显示，位号与 MSB/LSB 边界自动计算；`name: 0` 表示保留位
- **assign**：支持 `& | ^ ~ ~& ~^` 逻辑门、`+ - *` 算术节点、`^1` 归约、`MUX` 选择器、`ff / ffe / ffern` 触发器（含时钟楔形、使能 E、低有效复位气泡）、`{dir: 'in'|'out'}` 端口、`{width: 8}` 多 bit 总线

### 实时视图（wavedrom.live，官网 Ecosystem 入口）

- **VCDrom**：配 WaveQL 查询语言看 `.vcd` / `.lst` 仿真波形，可解码 valid/ready 握手、CPU 流水线、flame chart；有 VSCode 扩展
- **RTL Viz**：用 Verilator（浏览器内 WASM 或本机）把 Verilog / SystemVerilog 转成 logidrom 原理图，RTL 与电路图可互相点击交叉探测

### 项目数据

| 项目 | 详情 |
|------|------|
| 在线编辑器 | https://wavedrom.com/editor.html |
| 开源仓库 | https://github.com/wavedrom/wavedrom（Digital timing diagram rendering engine） |
| 社区 | 3.5k+ star（3545）、426 fork，2014 年建仓 |
| 许可 | MIT |

### 上手方式

1. 打开 `wavedrom.com/editor.html`，清空示例，按上面的 JSON 骨架改 `signal`
2. 右侧菜单导出 SVG / PNG，或复制带参数的编辑器链接分享
3. 要进构建流程：用官方 Ecosystem 里的 CLI / Node 包，或 Python 移植版 `wavedrom`，在 CI 里从 `.json` / `.md` 生成 SVG

## 个人备注

- 写协议说明、设计文档、开题报告、专利附图时，画时序比 PPT / Visio 快得多：改一个字符就改一拍，还能进 Git 版本管理
- 局限：它是「周期级示意」不是真实仿真波形——真实波形调试还是用 wave-mcp / GTKWave；位级细节（亚周期 glitch、精确延迟）需要自己手动对齐 `wave` 字符
- 让大模型按 WaveJSON 语法写初稿，再贴进编辑器微调，效率很高

_Last updated: 2026-12-19_