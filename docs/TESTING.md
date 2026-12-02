# 测试与验证

运行环境：Node.js LTS、pnpm 12.6.0、JDK 25。先在 `sqlive-frontend` 执行 `pnpm install --frozen-lockfile`。后端使用 Gradle wrapper 9.2.1 和 JaCoCo 0.8.14（正式支持 Java 25）；Windows 将 `./gradlew` 换为 `.\gradlew.bat`，确保 `JAVA_HOME` 指向 JDK 25。

## 入口

| 目录 | 命令 | 范围 |
| --- | --- | --- |
| `sqlive-frontend` | `pnpm run lint` | Oxlint 严格检查 + Go 类型规则，以及 Stylelint CSS/Vue 样式检查；warning 阻断 |
| `sqlive-frontend` | `pnpm run format:check` | oxfmt 格式检查（`.oxfmtrc.json`），`pnpm format` 写入 |
| `sqlive-frontend` | `pnpm test` | Vitest 单元/组件测试 |
| `sqlive-frontend` | `pnpm run typecheck` | 应用和 Vue 模板经 native bridge 使用 Go 类型引擎，官方 TS7 原生 tsc 检查 Vite/E2E；build 和 CI 同样执行 |
| `sqlive-frontend` | `pnpm run build` | Go 引擎类型检查后执行 Vite 生产构建 |
| `sqlive-frontend` | `pnpm run test:e2e` | 本机 Chrome + Edge E2E，自动启停前后端 |
| `sqlive-frontend` | `pnpm run test:e2e -- --grep '@smoke'` | SQL 执行、建表、多标签冒烟测试 |
| `sqlive-backend` | `./gradlew test` | JUnit 测试 |

本地使用已安装的 Chrome 和 Edge（`chrome` / `msedge` channel），无需下载 Playwright Chromium。`test:e2e:ui` 和冒烟命令也运行这两个浏览器；只跑一个时使用：

```sh
pnpm exec playwright test --config tests/e2e/playwright.config.ts --project=edge
```

CI 安装 Chromium 和 Edge，运行 `--project=chromium --project=edge`。浏览器 channel 说明见 [Playwright 文档](https://playwright.dev/docs/browsers#google-chrome--microsoft-edge)。

CI 将 Chromium 和 Edge 分成并行任务。每个浏览器使用 2 个 worker，逐条输出测试结果，Playwright 限时 15 分钟；测试步骤与任务分别限时 20、25 分钟。失败截图、trace 和 HTML 报告保存在 `e2e-diagnostics-chromium` 或 `e2e-diagnostics-edge` artifact（保留 7 天）。服务先接收 SIGTERM，5 秒内未退出则强制停止；前端直接调用 Vite，后端 CI 使用 `--no-daemon`，减少启动器子进程。`DEBUG=pw:webserver,pw:test:task` 日志用于区分测试、worker 退出和服务清理阶段。

已有 Bash 环境可从根目录运行 `bash scripts/verify.sh`，顺序执行后端测试、前端格式检查、前端 lint、前端测试、前端构建，失败即停止；`--smoke` 只跑冒烟测试。Windows 可直接用上表命令，无需为验证安装 Bash。

## 测试位置

- 前端：`sqlive-frontend/src/__tests__`；Vitest 配置在 `vite.config.ts`，初始化在 `src/__tests__/setup.ts`。
- E2E：`sqlive-frontend/tests/e2e/specs`；共享编辑器 fixture 在同级 `fixtures`。服务地址、启动和等待统一由 `playwright.config.ts` 管理，本地可复用已运行服务，CI 启动独立进程。
- 后端：`sqlive-backend/src/test/java`；JUnit 配置在 `build.gradle`。
- AI mock 测试验证交互和协议，不证明真实模型回答质量。

## CI 与覆盖率

[CI 配置](../.github/workflows/ci.yml) 在 push 到 `master`/`future`、PR 目标为 `master` 时运行前端格式检查、脚本/样式 lint、类型检查、生产构建、前后端单测和 Chromium + Edge E2E。部署分支另见 `render.yaml`。

- CI 执行格式检查，当前不执行覆盖率门禁；不能把单测通过称为覆盖率检查通过。
- Oxfmt 已全量规范化前端，检查 Tailwind v4 类名排序、导入排序和多语言格式；详细范围与规则例外见 [DEVELOPMENT.md](DEVELOPMENT.md#修改约定)。Stylelint 使用 `postcss-html` 读取 Vue 样式，不将模板中的 Tailwind 类误作 CSS 选择器。
- 前端覆盖率阈值在 `vite.config.ts`，默认 `pnpm test` 不启用 coverage。manifest 已安装与 Vitest 5.0.5 匹配的 `@vitest/coverage-v8`，运行 `pnpm exec vitest run --coverage` 生成报告并执行阈值检查。
- 后端 `test` 在 `CI=true`、`-Djacoco=true` 或 `-Pjacoco=true` 时生成报告。运行 `./gradlew build -Pjacoco=true` 编译、测试、打包并执行覆盖率门禁；当前行/分支阈值均为 98%，仅排除启动类。CI 的 `test` 不执行门禁。

验证记录只写实际命令、结果和未覆盖范围；UI 操作与布局时序按需做真实浏览器验证，不以 mock 单测替代。
