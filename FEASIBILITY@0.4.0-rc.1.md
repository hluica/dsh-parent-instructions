# 适配 DSH 0.4.0-rc.1（版本门槛）

## 2026-12-27 升级适配（v0.1.3）

### 目的与范围

- **问题**：DSH 升级到 `0.4.0-rc.1` 后，本 bundle 因 `engines.dsh: ^0.3.0-rc.1` 不匹配而被 `incompatible-version` 拒绝，无法启用。
- **范围**：版本范围、插件版本与 README；不改运行期代码与依赖。

### 可行性

- 安装的 `@deepseek-ai/dsh` 清单版本为 `0.4.0-rc.1`；《综合更新指南》与《插件更新专门指南》逐节核对后，本插件使用的 `systemPrompt`、`workingDirectory`、`settings` 与 Agent 上下文注册均未被 0.4 改名或移除。
- 本插件未读取 `workspace.path`，未使用 `workspace/session-stop`、timer、LLM 类型声明、PTC 或 Forge 接口。

### 核心进路

- `package.json`：`engines.dsh` 与 `peerDependencies["@deepseek-ai/dsh"]` 改为 `^0.4.0-rc.1`，插件版本提升为 `0.1.3`；`dependencies` 与 `deps.lock.json` 不变。
- README：Harness 版本声明与运行期版本契约更新为 `0.4.0-rc.1` / `^0.4.0-rc.1`。
- 不修改 Host/Client 运行代码。

### 问题与解决办法

- 无源码问题；`npm run verify` 全绿（Host 契约与 lifecycle 测试）；验证前清理了系统自动重建的 `.DS_Store`。`plugin_manager.list_bundles` 显示本 bundle 为 `enabled: true` 且无 `error`。
- **运行期验证（2026-12-27 重启后）**：`plugin_manager.list_plugins` 中 `include:dsh-parent-instructions` 为 `enabled: true`、`fiberPhase: active`、无错误；`list_bundles` 中本 bundle 版本 `0.1.3`、`enabled: true`、`error: null`；用户重启后肉眼检查 UI 无错误、新建会话正常。
