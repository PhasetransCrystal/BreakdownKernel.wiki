# 🌍 世界生成 (World Generation)

BreakdownKernel 的世界生成系统负责矿石放置、结构生成和生物群系扩展。采用**异步生成**策略，对服务器 TPS 影响极小。你的 DLC 可以通过 JSON 配置添加自己的矿石和结构。

---

## 核心概念

- **异步生成**：不阻塞主线程，确保 TPS ≥ 19.5
- **配置方式**：JSON 数据驱动 + Biome Modifier
- **特性**：矿石生成、地表/地下结构、晶化生物群系变种

---

## 异步生成

世界生成在独立线程池中执行，DLC 开发者无需额外配置。系统自动处理线程调度和性能优化。

---

## Biome Modifier

通过 NeoForge 的 Biome Modifier 系统，你可以向已有群系注入自己的特性（如让矿石在特定群系中生成）。

<!-- TODO: Biome Modifier 注册示例 -->

---

## 相关页面

- [数据驱动系统](Data-Driven) — JSON 配置格式详解
- [API 参考](API-Reference) — 世界生成 API
