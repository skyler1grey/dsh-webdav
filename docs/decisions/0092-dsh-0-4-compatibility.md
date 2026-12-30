# 0092 — 适配 DSH 0.4：把 DSH peer 与客户端工具链切到 0.4

状态：已接受

## 背景

DSH 0.4.0（当前桌面端运行 `0.4.0-rc.1`）继续在加载前按 `@deepseek-ai/dsh-*` peer 依赖校验预发布版本。`1.3.4-dsh030.1` 的两个 host peer 写成 `>=0.1.7-rc.1 <0.4.0-0`，上限排除了 0.4，因此 `dsh-host-webserver` 和 `dsh-settings` 都被判为不兼容，插件显示不可用。

对照 0.4 的内置升级说明和实际包类型，插件用到的宿主与客户端接口没有破坏性变化：

- `ctx.webServer.register({ kind: 'exact', path, handler })` 形状未变；routes 默认要求认证，浏览器半边同源 `fetch` 仍自带会话凭据。
- `ctx.settings.configure({ auto: false }, ctx.fiber)` 形状未变。
- 客户端 `settings.section`、`plugins.bundle.config`、`configForms`、locale 注册与 UI primitives（Button、Input、Checkbox、Tooltip 等）导出未变。
- `package.json` 的 DSH peer 检查优先于 `engines.dsh`；本插件保留现有一致的校验形式，不新增 `engines.dsh`。

## 决策

- 将 `@deepseek-ai/dsh-host-webserver` 与 `@deepseek-ai/dsh-settings` 的 peer 依赖改为 `^0.4.0-rc.1`：接受 0.4.0-rc.1 及之后的 0.4.x，和 `0.4.0-rc.1` 运行时一致；不再声明未在 0.4 工具链上验证的旧版本。
- 开发依赖整体升到 `0.4.0-rc.1`：`dsh-client-locale`、`dsh-client-store`、`dsh-client-ui-plugin-manager`、`dsh-client-ui-primitives`、`dsh-client-ui-renderer`、`dsh-client-ui-settings`、`dsh-client-ui-slots`、`dsh-host-webserver`、`dsh-settings`；`@deepseek-ai/cordis` 用 `~4.3.0`，`@deepseek-ai/schemastery` 用 `~3.21.0`，对齐 0.4 桌面端（Cordis 4.3.0、Schemastery 3.21.0）。`pnpm-lock.yaml` 随之重建，客户端 bundle 用 0.4 类型重新构建。
- 版本号由用户明确发起，独立提升为 `1.3.5-dsh040.1`（沿用 `1.3.4-dsh030.1` 的 `dshNNN` 适配线命名），在个人 fork 的 GitHub Release 附件中发布，不推 npm。
- 否决只做版本豁免：不改代码，换机器或重装后仍会被拒绝；也否决把范围直接放宽到 `<0.5.0-0`：本次没有在 0.3 上重新验证重建后的客户端 bundle，不应继续声明白测范围外的兼容性。
- 否决在未确认到 0.4 运行时真正变化前改同步代码：接口类型检查与 799 项现有测试均通过，先做最小、可验证的兼容性修复。

## 影响

- 插件可在 DSH `0.4.0-rc.1` 通过版本校验并加载，桌面端可继续走 GitHub Release 附件安装/更新。
- 本版本不再声明 DSH 0.3 及更早版本；旧机器需要保留 `1.3.4-dsh030.1`。0.4.0 正式版及后续 0.4.x 在 SemVer 范围内，但仍应在正式版发布后复测；0.5 需要新的适配。
- 同步引擎、路由和卡片逻辑没有改动，所需配置、同步格式与状态文件均不变；变化集中在依赖声明、构建产物和文档。

## 验证

- `pnpm typecheck` 通过；`pnpm test` 为 30 个测试文件通过、2 个跳过（799 项通过、80 项跳过、0 失败）；`pnpm build:all` 成功，`lib/client.js` 由 0.4 类型重新生成。
- 在 DSH `0.4.0-rc.1` 桌面 profile 安装本地打包的 tgz 后，`plugin_manager` 与日志确认 bundle `dsh-webdav-sync` 和插件行 `include:dsh-webdav-sync` 均为 active，无版本不兼容或加载失败；`/plugin/webdav-sync/status` 与 `/plugin/webdav-sync/config` 返回未认证 401，而未匹配路径返回 403，说明精确路由已注册且默认认证仍生效。
