# tests/AGENTS.md

本目录是无头模拟测试。总纲见仓库根目录的 `AGENTS.md`，先读那份；这里只讲测试本身的约定。

## 怎么跑

```sh
npm test          # 等价于 node tests/sim.mjs
node tests/sim.mjs              # 同上
node tests/host-delete.mjs      # 不单独跑：它只是被 sim.mjs import 的用例模块
```

`sim.mjs` 结尾会 `process.exit(fail === 0 ? 0 : 1)`，所以 CI/脚本可以直接看退出码。

## 两个文件的分工

| 文件 | 测什么 | 桩了什么 |
| --- | --- | --- |
| `sim.mjs` | 浏览器半边 `client.js` 的完整状态机：登记、投影、重命名、转正、归档、删除链、附件回收、HMR/dispose、隐私（journal 不写用户内容） | 用 `vm` 沙箱跑 `client.js` 原文，桩掉 `localStorage`、`indexedDB`、`React`、`primitives`、`sessions`/`workspaces`/`slots`/`locale`、假时钟 |
| `host-delete.mjs` | 宿主半边 `index.js` 的 `createDeleteHandler`：删除、两种 id 拼写、路径安全、同源校验、运行中拒删、悬空引用、原子写 | 假 `DSH_HOME`（`mkdtemp` 临时目录）、假 `webServer`/`workspaceRegistry`/`agents` |

## 铁律

1. **绝不碰真实 `DSH_HOME`**。`host-delete.mjs` 用 `fs.mkdtempSync` 造家目录，`sim.mjs` 全桩环境。任何新用例都只能写在临时目录或桩上。
2. **`sim.mjs` 通过 `vm` 执行 `client.js` 原文**，不是复制品。改 `client.js` 时测试自动跟上，但反过来也要同步：新增导出/钩子（如 `__dpsResetRuntime`、`__dpsDeleteReasonKey`）要在这里的 `loadPlugin` 侧用得到。
3. **测试必须能稳定断言时序**：插件里的防抖落盘、删除前等释放、切走主会话都走 `setTimeout`。`sim.mjs` 用按到期时间排序的**假时钟**（`clock` 对象，`tests/sim.mjs:81`）驱动，不要用真 sleep 去赌时序。
4. **BUILD 版本号从源码抽取**（`tests/sim.mjs:292`），不要手写。升级 `client.js` 的 `BUILD` 常量后无需改断言。
5. **`loadPlugin` 会抛错拦截基座外 require**（`tests/sim.mjs:346`）：插件一旦 `require` 了 `react` / `ui-primitives` 之外的模块，测试立刻炸。这是 F1 约束的执行器，别绕过。

## 断言风格

- 用 `assert(cond, label)` 打勾打叉，标签写「在断言什么」，历史用例里带 `M-c`、`S1`、`P0-②`、`A3` 这类任务编号，是给回归溯源用的。
- 关键用例还会**从源码字符串里做实现级断言**（如 `host-delete.mjs` 的 `indexSource.includes(...)` 检查死代码不复活、原子写），保持这个习惯。

## 加新用例的顺序

改行为前先想：这个变化落在浏览器半边还是宿主半边。

- 浏览器半边 → 在 `sim.mjs` 里：用 `sessions.create` / `shellFor(x).state.set` / `publishList` / 切换 `mainId` 模拟用户动作，用 `registryEntries()` / `patchedRows()` / `slotVerb(id, prop)` / `lastSandbox.fetch` 观察结果。
- 宿主半边 → 在 `host-delete.mjs` 里：用 `makeHome` 造家目录、`makeReq`/`callHandler` 发请求、`makeRegistry` 观察记账变化。

两半边都涉及（删除链）→ 两端各补。跑 `npm test` 全绿再交。
