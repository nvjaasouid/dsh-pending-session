# AGENTS.md

本文件是给在此仓库工作的 AI 编码代理的说明。修改代码前请先读完本文，尤其是「铁律」一节。

## 项目是什么

`dsh-pending-session` 是 DeepSeek Harness（DSH）的第三方插件：把「输入了内容但还没发送」的会话草稿留在侧边栏，显示为「待执行」条目，点进去继续编辑，发送即转正为普通对话。草稿文本与附件本地持久化，重启不丢。

附带一个危险能力：给**每一条会话行**的「…」菜单加「删除会话」，真删会话日志、投影缓存与工作区记账，**不可恢复**（不是归档）。这条删除路径的安全约束是本仓库最重要的不变式。

## 技术栈与架构

- Node.js >= 22，ESM（`"type": "module"`），零运行时依赖（`.gitignore` 明确 `node_modules/`）。
- peer 依赖：`@deepseek-ai/dsh >= 0.2.0-rc.2`（`package.json` 的 `peerDependencies`）。
- 插件分两半边，改动与生效方式不同：
  - **宿主半边** `index.js`：Cordis 插件，`inject: ['webServer']`，注册删除端点 `POST /api/dsh-pending-session/delete`（`index.js:43`）。改动必须**重启 DSH** 才生效。
  - **浏览器半边** `client.js`：通过 `window.__ModuleLoader__.load` 打包的客户端 bundle，`inject: ['slots', 'sessions', 'workspaces', 'locale']`。只允许 `require` 冻结模块表里的 `react` 与 `@deepseek-ai/dsh-client-ui-primitives`（`client.js:29-34`）。改动拷进 profile 的 `node_modules` 后**热更新**生效。
  - **bundle 行** `cordis.patch.yml`：声明插件在组合树里的插入行。`name` 必须与包名 `dsh-pending-session` 一致，否则 loader 只 warn 不加载（表现为「插件没生效但不报错」）。

浏览器半边的工作方式：不修改 DSH 核心，通过包装 `sessions.list.getSnapshot` 做派生投影（`client.js:1507` 起 `installPatch`），把待执行会话投影成可见的非 blank 行；通过五个插槽注入 UI——输入框上方横幅、行首时钟角标、行菜单删除项、重命名对话框、删除确认对话框。状态持久化在浏览器侧：注册表/名称账本/取证日志在 localStorage，附件字节在 IndexedDB（库名 `dsh-pending-session`）。

## 目录与文件职责

| 路径 | 职责 |
| --- | --- |
| `index.js` | 宿主半边：删除端点 + 数据清理（会话目录、投影缓存、聚合索引、工作区记账） |
| `client.js` | 浏览器半边：UI、草稿镜像、侧边栏投影、删除流程、本地持久化 |
| `cordis.patch.yml` | bundle 行声明 |
| `package.json` | 元数据、导出映射、`dsh.client.inject/external` 声明 |
| `README.md` / `README.en.md` | 用户文档（中 / 英） |
| `FAQ.md` | 常见问题，含排障（journal 读法、删除原因码） |
| `tests/` | 无头模拟测试，见 `tests/AGENTS.md` |
| `tools/` | 维护脚本，见 `tools/AGENTS.md` |
| `docs/` | README 截图，无代码 |

## 常用命令

```sh
npm test          # 跑全部测试：node tests/sim.mjs（内部驱动 tests/host-delete.mjs）
npm run verify    # 同上，语义相同的别名
node tools/clean-orphan-projcache.mjs            # 只列孤儿投影缓存（dry-run）
node tools/clean-orphan-projcache.mjs --apply    # 真的删孤儿投影缓存
```

没有构建步骤：`client.js` 就是最终交付物。无依赖，无需 `npm install`。修改后本地验证手段就是 `npm test`；UI 行为靠 `tests/sim.mjs` 的 vm 沙箱断言覆盖。

## 铁律

违反任何一条都会引入用户可见的破坏或安全漏洞，改代码前逐条对照：

1. **删除端点安全边界不可放松**（`index.js:240-274`、`index.js:344-361`）：
   - 只接受回环来源 + 同源 JSON 请求（`content-type` 必须含 `application/json`，`sec-fetch-site` 只能是 `same-origin`/`none`，`origin` 与 `host` 一致）。
   - 会话 id 必须匹配白名单 `SESSION_ID_PATTERN`（`session-<uuid>` 或裸 `<uuid>`），拒绝 `..`、路径分隔符、任意目录名。
   - 所有路径操作过 `realpath` 校验，绝不跟随逃逸符号链接；`attachments` 目录一个字节都不碰。
   - 正在运行的会话（`agents.get(id).status === 'running'`）拒绝删除。
2. **测试绝不碰真实 DSH_HOME**：`tests/host-delete.mjs` 全部用 `mkdtemp` 临时目录；`tests/sim.mjs` 全桩环境。改动测试时保持这一点。
3. **取证日志 `dsh.pending-session.journal.v1` 绝不写用户内容**：会话名只记 `nameLen`，草稿正文不落日志。任何新增 journal 条目都要过这一关（现有断言在 `tests/sim.mjs` 的 M-c 用例）。
4. **客户端不得 require 基座外的模块**：`tests/sim.mjs` 的 `loadPlugin` 会当场抛错（`tests/sim.mjs:346`）。需要新依赖就就地实现，或写进 `package.json` 的 `dsh.client.external`。
5. **`getSnapshot` 必须返回稳定引用**：侧边栏投影包装与自带快照 store 都依赖这一点，每次新建对象会触发 React 无限渲染（见 `client.js:1473-1494` 与 F1 用例）。
6. **插槽 id 必须带 `dps.` 包名前缀**：通用 id 会被 DSH 新版本或第三方插件顶掉那一格（A3 用例）。
7. **宿主半边改动需重启 DSH 才生效**；只在浏览器半边里改 UI 才谈得上热更新。

## 提交与工作流约定

- 分支：`main`，工作区应保持干净。
- 提交信息：Conventional Commits 前缀，历史提交见 `feat:` / `fix:` / `docs:` / `release:`，说明用中文写。
- 提交前 `npm test` 必须全绿（`tests/sim.mjs` + `tests/host-delete.mjs` 的断言合计）。
- 本仓库没有 CI 配置，测试是本地的唯一闸门。

## 修改指引

- 改「待执行」的登记、排序、投影、重命名 → 只看 `client.js`。
- 改删除的数据清理或安全判定 → 同时看 `client.js` 的 `performDelete` 链和 `index.js` 的 `createDeleteHandler`，两端各有对应测试。
- 新增用户可见文案 → 在 `client.js` 的 `zh` / `en` 词典加键，并同步 `tests/sim.mjs` 的词典断言。
- 改行为语义 → 先补 `tests/sim.mjs` 用例再改代码；删除端点行为补在 `tests/host-delete.mjs`。
