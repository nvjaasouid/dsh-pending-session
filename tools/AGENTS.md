# tools/AGENTS.md

本目录放随包发布的维护脚本。总纲见仓库根目录的 `AGENTS.md`。

## 现有脚本

| 文件 | 作用 | 用法 |
| --- | --- | --- |
| `clean-orphan-projcache.mjs` | 清理「孤儿投影缓存」：`storages/session_projcache/sessions/<id>.json` 里已没有对应会话目录的记录 | `node tools/clean-orphan-projcache.mjs [--home <DSH_HOME>] [--apply]` |

## 约定

1. **默认只列不删**。破坏性脚本必须 dry-run 先行，加 `--apply` 才真动手（见现有脚本第 10-16 行的注释与实现）。
2. **不碰真实会话目录与 `attachments`**。本脚本只删派生缓存（DSH 文档写明投影缓存是派生读模型，可重建），会话日志与共享附件目录永远不动。
3. **退出码有语义**：`0` = 正常（含「没有孤儿」），`1` = 参数/路径错误。新增脚本保持这个约定，方便被调用方判断。
4. **路径来源只有 `DSH_HOME` 环境变量或 `--home` 参数**，默认 `~/.dsh`；不写死任何本机绝对路径。
5. **脚本用纯 Node ESM**（`#!/usr/bin/env node` + `import`），零依赖，不引入新包。

## 加新脚本时

- 头部注释说明「为什么安全」和「默认行为」，格式对齐现有脚本；
- 破坏性操作一律 dry-run 先行、`--apply` 显式确认；
- 在根目录 `AGENTS.md` 的「常用命令」里补一行用法。
