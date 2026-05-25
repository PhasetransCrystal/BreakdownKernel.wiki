# 📖 API 参考 (API Reference)

BreakdownKernel 为所有 DLC 模组提供稳定的核心 API 契约。**所有公开 API 承诺跨小版本兼容**，你可以在 DLC 中放心使用。

> 本文档提供 API 接口速查。具体方法签名和代码示例将在 API 稳定后补充。

---

## API 模块概览

| 模块 | 包路径 | 用途 |
|------|--------|------|
| 能量系统 | `breacore.api.energy` | 相变能量生产/消费/存储接口 |
| 多方块 | `breacore.api.multiblock` | 多方块结构定义与控制器基类 |
| 数据驱动 | `breacore.api.data` | 配方/结构/世界生成的序列化与注册 |
| 世界生成 | `breacore.api.worldgen` | 矿石/结构/群系扩展接口 |
| 数据附件 | `breacore.api.attachment` | 方块/物品/实体的自定义数据附加 |

---

## 数据附件系统

类似于原版的 Data Components，允许你给方块、物品、实体附加自定义数据。

<!-- TODO: AttachmentType 注册与使用示例 -->

---

## API 稳定性承诺

| 级别 | 注解 | 说明 |
|------|------|------|
| **稳定** | `@BreakdownApi.Stable` | 承诺跨小版本兼容，可放心使用 |
| **实验** | `@BreakdownApi.Experimental` | 接口可能变更，谨慎使用 |
| **内部** | `@BreakdownApi.Internal` | 仅限核心模组内部使用，**DLC 禁止依赖** |

> ⚠️ 开发 DLC 时，确保只依赖标记为 `Stable` 或 `Experimental` 的 API，避免使用 `Internal` API。

---

## 相关页面

- [相变能量系统](Phase-Energy) — 能量 API 详解
- [多方块框架](Multiblock) — 多方块 API 详解
