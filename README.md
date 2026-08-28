# PLC-MicroFactory-Automation

> 第 22 届全国大学生信息安全与对抗技术竞赛 · 智能安全赛 · 微型工厂模拟产线任务挑战
>
> 基于 Siemens S7-1200 与 TIA Portal 的微型工厂 PLC 顺序控制与设备协同项目。

[![Siemens S7-1200](https://img.shields.io/badge/PLC-Siemens%20S7--1200-009999?style=flat-square)](https://www.siemens.com/)
[![TIA Portal](https://img.shields.io/badge/Engineering-TIA%20Portal%20V16-0078D4?style=flat-square)](https://www.siemens.com/)
[![PLC](https://img.shields.io/badge/Control-PLC-555555?style=flat-square)](#-plc-控制架构)
[![LAD](https://img.shields.io/badge/Language-LAD-F2C811?style=flat-square)](#-tia-portal-调试)
[![Industrial Automation](https://img.shields.io/badge/Domain-Industrial%20Automation-2E8B57?style=flat-square)](#-项目简介)

## 📌 项目简介

团队围绕微型工厂模拟产线完成自动化控制、HMI、数据采集及工业通信等任务。本仓库重点展示本人负责的 PLC 自动化控制部分：使用 Siemens S7-1200、TIA Portal V16 与 LAD，组织复位、供料、输送、检测和仓储入库等阶段的顺序控制，并协调多个执行机构运行。

项目结束后未保留可直接公开的 TIA Portal PLC 工程，因此本仓库依据现有技术文档、个人职责材料和真实项目截图，对控制结构、流程及本人工作进行整理展示，不对原始 PLC 程序进行重建。本仓库是 **Documentation / Engineering Showcase Repository**，不是可下载的 PLC 源码仓库。

## 🖼️ 项目展示

![PLC、HMI 与传感器实训控制平台](images/prototype.png)

项目使用的 PLC、HMI 与传感器实训控制平台。

![TIA Portal V16 中的 S7-1200 LAD 程序与下载界面](images/tia-portal.png)

TIA Portal V16 中的 S7-1200 LAD 程序与下载界面。

![微型工厂三维仿真场景](images/simulation.png)

微型工厂三维仿真场景（截图时为脱机状态）。

## 🏭 系统组成

| 模块 | 说明 |
| --- | --- |
| 控制器 | Siemens S7-1200 |
| 开发环境 | TIA Portal V16 |
| 编程语言 | LAD（梯形图） |
| 传感器 | 光电、限位、到料检测等 |
| 执行机构 | 转台、推料机构、输送带、挡停机构、机械臂动作、真空吸取、仓储机构 |
| HMI / 数据 | 团队系统包含 MCGS / 昆仑通态、OPC UA、Node-RED 等能力 |

## 🧠 PLC 控制架构

控制逻辑由传感器反馈触发工步推进，使用工步变量和定时器组织时序，再通过 LAD 顺序逻辑协调转台、推料、输送、挡停、机械臂、真空和仓储机构。

详见 [控制架构说明](docs/architecture.md)。

## 🔄 自动化控制流程

```mermaid
flowchart LR
    A[初始化] --> B[供料]
    B --> C[输送]
    C --> D[检测]
    D --> E[抓取]
    E --> F[仓储分配]
    F --> G[入库]
    G --> H[复位]
```

上图是面向阅读的阶段概览；带有动作与反馈说明的版本见 [自动化控制流程](docs/control-flow.md)。该流程是基于现有技术文档还原的控制流程，不是原始 TIA Portal 导出的程序图。

## 🔌 传感器与设备协同

光电、限位、到料和仓储占用状态等反馈，用于确认动作完成、推动工步切换和避免流程在未到位时继续执行。I/O 在本仓库只按模块说明，不公开材料中存在冲突的精确 DB 地址。

详见 [I/O 与设备协同](docs/io-coordination.md)。

## 📦 12 货位入库逻辑

控制逻辑按固定顺序检查 12 个仓储位状态，选择首个空闲货位，并调用该货位的预设位置完成入库。以下是控制逻辑说明用的 simplified pseudocode，不是原始 PLC 源程序：

```text
for slot in storage_slots:
    if slot.is_empty:
        move_to(slot.position)
        place_material()
        break
```

## 🖥️ TIA Portal 调试

现有截图和职责材料支持以下展示范围：

- Siemens S7-1200 与 TIA Portal V16；
- LAD 梯形图和可见的 OB1 主循环块；
- 工步变量、定时器和 MOVE / 坐标变量；
- 光电、限位、到料等传感器条件；
- 输送带、挡停机构、机械臂动作和真空吸取等输出控制；
- PLC 程序下载、运行状态检查、工步切换观察和故障排查。

这些内容用于说明个人工作与调试方法，不代表完整工程已经恢复。

## 🌐 团队系统功能

比赛任务还包含 HMI、人机交互、数据采集、数据看板、OPC UA、Node-RED、工业通信与网络安全等团队级系统工作。本仓库只将这些内容作为团队系统背景说明，不将 HMI、OPC UA、Node-RED、仿真、安全或集成工作归为本人个人职责。

## 👨‍💻 我的工作

- 负责 Siemens S7-1200 PLC 程序编写与调试；
- 使用 TIA Portal V16 与 LAD 编写多阶段顺序控制逻辑；
- 完成复位、供料、输送、检测与仓储入库阶段的工步控制；
- 使用工步变量、定时器及光电 / 限位等传感器反馈推进流程；
- 完成输送带、挡停机构及机械臂动作触发等设备协同逻辑；
- 完成 12 个仓储位首空位顺序查找与入库控制；
- 参与 PLC 运行故障排查和控制逻辑调整。

## 🧪 调试与验证

展示材料支持的验证活动包括 TIA Portal 程序调试、程序下载、PLC 控制逻辑检查、传感器状态确认、工步切换观察、执行机构协同检查和故障排查。仿真截图仅说明微型工厂三维场景，截图时为脱机状态；本仓库不宣称已完成 PLC 在线仿真闭环。

## 🏆 项目成果

第 22 届全国大学生信息安全与对抗技术竞赛 · 智能安全赛全国总决赛：

**全国一等奖**

证书与获奖材料：

https://github.com/jirui-tian/Awards-and-Certificates

## 📁 仓库结构

```text
PLC-MicroFactory-Automation/
├── README.md
├── .gitignore
├── docs/
│   ├── architecture.md
│   ├── control-flow.md
│   ├── io-coordination.md
│   └── project-notes.md
├── images/
│   ├── tia-portal.png
│   ├── simulation.png
│   └── prototype.png
└── notes/
    └── fact-boundary.md
```

## 📝 源码与事实边界说明

- 原始 TIA Portal PLC 工程未保留；
- 本仓库不包含可下载 PLC 工程或重建的 Ladder 程序；
- 本仓库不公开存在冲突的精确 DB / I/O 地址；
- 本仓库不包含原始比赛材料附件、团队成员联系方式或内嵌演示视频；
- 图片只作为项目展示证据，不用于补全、重画或伪造程序；
- HMI、OPC UA、Node-RED、仿真、安全与整体集成均按团队级能力描述；
- **No PLC source reconstruction.**

更多边界见 [事实边界](notes/fact-boundary.md) 和 [项目记录](docs/project-notes.md)。
