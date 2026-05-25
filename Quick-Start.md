# 🚀 快速开始

本指南帮助你搭建 DLC 开发环境，以便基于 BreakdownKernel 开发附属模组。

---

## 环境要求

| 工具 | 版本 |
|------|------|
| JDK | Java 25 |
| Gradle | 8.x (Wrapper) |
| Minecraft | 26.1 |
| Mod 平台 | NeoForge |

---

## 添加 BreakdownKernel 依赖

在你的 DLC 模组的 `build.gradle` 中添加 BreakdownKernel 作为依赖：

<!-- TODO: 具体的 Maven 坐标和依赖配置示例 -->

```groovy
// TODO: 依赖声明示例
```

---

## 项目结构建议

推荐 DLC 模组采用以下结构：

```code
YourDLC/
├── src/main/java/com/yourname/dlc/    # 主源码
├── src/main/resources/
│   └── data/yourdlc/                  # 你的数据包（配方、结构等）
├── build.gradle
└── settings.gradle
```

---

## 核心依赖关系

```code
Your DLC
  └── BreakdownKernel（公开 API）
        └── BreaLib（内置，闭源，通过 BreakdownKernel API 间接使用）
```

你的 DLC **只需要依赖 BreakdownKernel**，不需要（也不能）直接依赖 BreaLib。所有底层能力通过 BreakdownKernel 暴露的公开 API 访问。

---

## 下一步

- [相变能量系统](Phase-Energy) — 接入能量网络
- [多方块框架](Multiblock) — 定义你的多方块机器
- [数据驱动系统](Data-Driven) — 注册自定义配方
- [API 参考](API-Reference) — 完整接口文档
