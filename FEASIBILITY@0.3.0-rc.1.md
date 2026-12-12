# 适配 DSH 0.3.0-rc.1（版本门槛）

## 2026-12-12 版本要求对齐

### 目的与范围

- **问题**：升级后本 bundle 被 `incompatible-version` 拒绝
  （`requirements: {"@deepseek-ai/dsh":"^0.2.2-rc.3"}`）。
- **范围**：版本要求、插件版本与文档；不改运行期代码。

### 可行性

- 本插件注入 `systemPrompt` 与 `workingDirectory`，用
  `ctx.workingDirectory.get(session)` 与 `ctx.systemPrompt.context()`；两者在
  0.3 均保留。0.3 只是把 `Current working directory` 上下文行移到
  `dsh-working-directory-context`，本插件作为附加 section（order 250）不受影响。
- `npm run build`（含生命周期用例与 Host 探针）全绿。

### 核心进路

- `engines.dsh: "^0.3.0-rc.1"` + peer 同步；版本提升为 `0.1.2`；README 契约段
  改写。

### 问题与解决办法

- 0.3 起不再在每次组装前校验工作目录；目录消失后本插件拿到的仍是记录路径，
  但它逐文件 `statSync` 并整体 `try/catch`，不会抛错或阻塞请求。
- 验证：构建全绿；重启 Host 后在嵌套仓库会话确认父级指令段落正常。
- **运行期验证（已在本会话完成）**：重新启用后返回 `application: applied`，
  Host 行 `include:dsh-parent-instructions` 为 `fiberPhase: active`，
  `settings.general.item` 的 `parent-root-marker` 条目 active。无需重启。
