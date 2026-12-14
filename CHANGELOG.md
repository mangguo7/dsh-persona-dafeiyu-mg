# Changelog

本仓库是 `dsh-persona-dafeiyu` 的非官方衍生版（fork）。
基线为原版 **0.8.0**，以下只记录本衍生版相对基线的改动。

## 0.8.1

### 目的

让插件能在 **DSH `0.3.0-rc.1`** 下正常加载与运行。
原版 0.8.0 在 0.3 下会被判 `incompatible-version` 而拒绝加载。

### 修复：兼容性声明（`package.json`）

- **把 `dsh` 版本要求提到顶层 `engines`**。
  原版写在 `dsh.engines.dsh` 子对象里，而 DSH 的兼容性检查只读**顶层** `engines.dsh`；
  读不到就退回遍历 `peerDependencies` 中的 `@deepseek-ai/dsh-*`。
- **放宽 `@deepseek-ai/dsh-system-prompt` 的 peer 范围**：
  `^0.2.0-rc.2` → `^0.2.0-rc.2 || ^0.3.0-rc.1`。
  `^0.2.0-rc.2` 展开为 `>=0.2.0-rc.2 <0.3.0-0`，上界会排除所有 0.3.x 预发布版。
- `dsh.compatibility.dshReleases` 增加 `"0.3.0-rc.1": "compatible"`。

### 修复：HTTP 路由认证（`lib/index.js`）

- 三条回环路由（`status` / `mutate` / `persona`）显式声明 `auth: 'anonymous'`。
  DSH 自 `0.2.2-rc.2` 起 `WebRoute.auth` 默认 `'required'`，未声明的路由会被拒绝，
  界面上表现为状态接口 401/503 而非 404。
  改为匿名后仍受 **loopback + 同源 + JSON content-type** 三重校验，并非无条件开放。

### 改写：会话上下文取值（`lib/index.js`）

- 新增 `sessionOf(context)`：`context?.session ?? context?.agent?.session`。
  `sessionIdOf` / `cwdOf` / `recordProbe` 改经它取值。
- DSH 0.3 的 `AssembleContext` 正式字段为 `session`；当前实现虽同时传了 `agent` 与
  `session`，此改写属防御性适配，确保宿主只传 `session` 时仍可用。

### 元数据

- 包名改为 `@mangguo7/dsh-persona-dafeiyu-mg`，版本 `0.8.1`。
- `repository` / `homepage` / `bugs` 指向本仓库（原地址已不可访问）。
- 移除 `scripts` 段：原版引用的 `test/`、`scripts/` 目录未随 npm 包发布，脚本不存在。

### 未改动

- **业务逻辑零改动**：人设库、三档生效范围、界面渲染、槽位注册、i18n 词条全部保持原样。
- `lib/client.js` 仅改一处：`__ModuleLoader__` 注册的 `id` 随包名改为
  `@mangguo7/dsh-persona-dafeiyu-mg`（加载器以包名作为 boot graph 行 id，两者必须一致）。
- `LICENSE` 原文保留，未做任何修改。

### 已知限制

- `lib/client.js` 是预构建产物，未重新打包。它依赖 DSH 0.3 仍兼容旧客户端槽位契约
  （`settings.section` / `conversation.composer.dock` / `shell.overlay` /
  `conversation.hero.options`）。若未来 DSH 大版本调整槽位或元数据契约，
  需要重新构建客户端 bundle。
- 以 `link:` 方式安装时 pnpm 不解析 peer 依赖（WARN 属正常），
  升级 DSH 后建议重新验证一次。
