# BreakdownKernel · 相变晶核心模组

欢迎来到 **BreakdownKernel** 的 Wiki 文档！本文档面向**希望基于 BreakdownKernel 开发 DLC 模组的第三方开发者**。

BreakdownKernel 是 [PhasetransCrystal](https://github.com/PhasetransCrystal) 模组生态的**核心基石模组**，也是整个生态中**唯一的必装模组**。

> 💡 **仅安装 BreakdownKernel 即可获得完整的基础游戏体验**。DLC 模组在此基础上按需扩展，完全可选。

---

## 🧬 BreakdownKernel 提供什么

作为 DLC 开发者，你可以在 BreakdownKernel 提供的基础设施之上构建自己的模组。核心提供：

- ⚡ **相变能量系统（Phase Energy API）** — 统一的能量单位与传输框架，所有 DLC 的机器共用同一能量网络
- 🏗️ **多方块结构框架** — 数据驱动的多方块机器构建系统，DLC 可通过 JSON 定义自己的多方块结构
- 📦 **配方系统** — DLC 可注册自定义配方类型
- 🌍 **世界生成规则** — 矿石生成、结构放置、生物群系扩展接口
- 🧱 **基础内容** — 矿石、材料、基础机器（粉碎/熔炼/相变反应器）、工具/装备

---

## 🧩 DLC 模块化架构

相变晶采用 **一核心 + 多附属（DLC 模式）** 的模块化设计：

| 角色 | 模组名称 | 描述 | 状态 |
|------|----------|------|------|
| **核心基础库** | **BreaLib** | 内置于 BreakdownKernel，提供底层工具类和抽象。闭源（ARR 许可证），通过 BreakdownKernel 的公开 API 间接使用。 | 🟢 稳定版 |
| **核心模组** | **BreakdownKernel** | 相变晶生态基石。你正在阅读它的 Wiki。 | 🟢 稳定版 |
| **科技 DLC** | BreakdownTech: Induction | 高级电力产线、自动化装配线、多方块反应堆、跨维度物流 | 🟡 规划中 |
| **魔法 DLC** | BreakdownMagic: Alchemy | 晶化仪式、法阵绘图、元素共鸣、咒术构造体 | 🟡 规划中 |
| **维度 DLC** | BreakdownWorld: Void | "虚空晶界"维度，新群系、矿石、结构、BOSS | 🟡 规划中 |
| **整合包** | BreakdownPack: Epoch | 官方整合包，任务线、进度树、定制配方 | 🟡 规划中 |
| **兼容** | BreakdownCompat | 与 JEI/TOP/JourneyMap 等第三方模组的可选桥接 | 🟡 规划中 |

> 💡 你的 DLC 可以出现在这个表格中！所有 DLC 共享同一个 API 和能量单位（**相变能**），无缝协同。

---

## ⚙️ 技术栈

| 领域 | 选型 |
|------|------|
| Mod 平台 | NeoForge |
| Minecraft 版本 | **26.1** |
| Java 版本 | **Java 25** |
| 构建工具 | Gradle 9.x (统一使用 [GradleTemplate](https://github.com/PhasetransCrystal/GradleTemplate/tree/modDevGradle/26.1)) |
| 核心 API 设计 | 模块化服务注册、事件总线、数据附件系统 |
| 渲染 | 顶点缓冲自定义渲染器 + 着色器管线（最低兼容 OpenGL 3.3） |
| 数据驱动 | JSON + Data Pack |
| 性能 | 异步世界生成、机器网络增量更新、内存池管理 |

---

## 📦 自成体系

BreakdownKernel **不依赖任何第三方大型模组**（如 Create、Mekanism、GregTech）。所有科技、魔法、物流、能量存储均由相变晶自行实现。你的 DLC 也只需要依赖 BreakdownKernel。

---

## 📄 许可证

- **BreaLib（核心基础库）**：ARR（闭源，内置于 BreakdownKernel，通过公开 API 访问）
- **BreakdownKernel 代码**：[LGPLv3](https://www.gnu.org/licenses/lgpl-3.0.html)
- **资产**（纹理/模型/音效/语言文件）：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## 📚 Wiki 导航

- [快速开始](Quick-Start) — 搭建 DLC 开发环境
- [相变能量系统](Phase-Energy) — 能量 API 设计与使用
- [多方块框架](Multiblock) — 定义你自己的多方块机器
- [数据驱动系统](Data-Driven) — JSON 配方、结构、世界生成配置
- [世界生成](World-Gen) — 添加矿石、结构、群系
- [API 参考](API-Reference) — 完整接口速查

---

<p align="center">
  <sub>© 2026 PhasetransCrystal · Minecraft 26.1 · Java 25 · NeoForge</sub>
</p>
