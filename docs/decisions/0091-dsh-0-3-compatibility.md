# 0091 — 适配 DSH 0.3：放宽 DSH peer 范围并用 0.3 工具链重建

状态：已接受

## 背景

DSH 0.3.0（当前桌面端运行 0.3.0-rc.3）在加载插件前按 `engines.dsh` 或全部 `@deepseek-ai/dsh-*` peer 依赖校验兼容性，预发布版本也参与范围匹配。1.3.3 的 `@deepseek-ai/dsh-host-webserver` 与 `@deepseek-ai/dsh-settings` peer 范围写成 `>=0.1.7-rc.1 <0.3.0-0 || >=0.2.0-0 <0.3.0-0`，上限排除了 0.3，因此启动时被判不兼容并跳过加载（日志 `Host.profile bundle.skipped`）。

核对 0.2.0-rc.1 与 0.3.0-rc.3 的宿主类型声明后，没有发现插件用到的接口被移除或改签名；0.3 的 `WebRoute` 新增可选 `auth`（默认 `required`），浏览器半边同源 `fetch` 自带会话凭据，沿用默认即受保护。客户端包（`dsh-client-ui-*`、`dsh-client-locale`、`dsh-client-store`）和 `cordis` / `schemastery` 则需要紧跟 0.3 版本。

## 决策

- 将两个 DSH host peer 范围放宽为 `>=0.1.7-rc.1 <0.4.0-0`：保留对 0.1.7–0.2.x 的兼容声明，同时接受 0.3.x 含 `0.3.0-rc.*`（DSH 校验调用 `semver.satisfies(runtime, range, { includePrerelease: true })`）。
- 开发依赖升级到 0.3.0-rc.3：`dsh-host-webserver`、`dsh-settings`、`dsh-client-ui-settings`、`dsh-client-ui-plugin-manager`、`dsh-client-ui-primitives`、`dsh-client-ui-renderer`、`dsh-client-ui-slots`、`dsh-client-locale`、`dsh-client-store`，并把 `@deepseek-ai/cordis` 提到 `^4.2.1`、`@deepseek-ai/schemastery` 提到 `^3.20.1`（与 0.3 运行时一致）。客户端 bundle 用 0.3 类型重新构建。
- 版本号独立提升为 `1.3.4-dsh030.1`，作为个人 fork 的适配版；不向上游 npm 发布，在 fork 中停用上游 tag 驱动的发布工作流，改用 GitHub Release 附件 tar.gz 安装。
- 否决只做 `dsh plugin allow-version` 精确版本豁免：不改代码，每次 DSH 升级或重装都会复发，而且只是单机本地状态；同样否决直接改 `compatibility.json`。
- 否决引入 `engines.dsh`：一旦存在就会忽略 peer 依赖校验，现有 peer 范围已足够表达兼容窗口，且保留与旧版校验逻辑一致的形式。

## 影响

- 插件可在 DSH 0.3.0-rc.3 通过兼容性检查并加载；0.1.7 / 0.2.x 仍在允许范围内。
- 上游若发布官方 0.3 适配，本 fork 的版本线（`1.3.4-dsh030.1`）与其独立，需要手工合并上游改动。
- 插件从个人 GitHub Release 的 tar.gz 安装，后续 DSH 内显示的来源是 fork 的 release 地址而不是 npm 包名。
