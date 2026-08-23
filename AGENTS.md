# AGENTS.md

同光 (Chorus) — 企业智能协同平台。核心是"企业人格 → 部门人格 → 成员人格"三层人格体系与多 Agent 协作；三端协同：移动端 (Chorus Go) / Web 端 (Chorus Hub) / 桌面端 (Chorus Studio)。

## Setup commands

本项目是多栈组合（TypeScript + Go + Rust），各端独立管理依赖。脚手架尚未生成 `package.json` / `Cargo.toml` / `go.mod`；首次进入对应目录时按下列指引初始化：

- `web/`（TypeScript SDK + React/Vue 组件）:
  - Install deps: `pnpm install`（待 `package.json` 创建）
  - Start dev:    `pnpm dev`
  - Build:        `pnpm build`
  - Test:         `pnpm test`
  - Lint:         `pnpm lint`
  - Typecheck:    `pnpm typecheck`
- `desktop/`（Tauri UI + Go 本地后端）:
  - Build (Go):   `cd desktop/cmd && go build ./...`
  - Test (Go):    `cd desktop/cmd && go test ./...`
  - Vet (Go):     `cd desktop/cmd && go vet ./...`
  - Tauri dev:    `cd desktop && pnpm tauri dev`（待 `src-tauri/Cargo.toml` + `package.json` 创建）
  - Tauri build:  `cd desktop && pnpm tauri build`

## Project layout

- `web/` — Web 端 SDK（Chorus Hub）：TypeScript SDK、React/Vue 组件、WebSocket 实时通信
- `desktop/` — 桌面端（Chorus Studio）：Tauri (Rust) UI + Go 本地后端，承载人格培育与本地推理
- `config/` — 共享配置（`chorus.yaml` 当前为空，待填充）
- `README.md` / `SPEC.md` — 产品定位与详细规格
- `.harness/` — Mavis 多 Agent 团队定义（本仓库自带的协作 reins）

## Code style

- TypeScript: strict mode、单引号、100 字符行宽、Prettier + ESLint
- Go: `gofmt` 默认格式、`go vet ./...` 通过；包名小写、文件名 snake_case
- Rust: `cargo fmt` + `cargo clippy` 通过；模块名 snake_case
- 跨语言命名保持英文，注释补充中文业务语义
- 提交前运行对应目录的 lint / format 修复命令

## Testing instructions

- Web (`web/`): Vitest 或 Jest 单测 + Playwright E2E（初始化时选定）
- Desktop Go (`desktop/cmd/...`): `go test ./...`，关键模块单测覆盖率 ≥ 70%
- Desktop Rust (`desktop/src-tauri/...`): `cargo test`
- 新行为必须有对应测试；同名包内参考已有的 `*.test.<ext>` 文件

## PR & commit conventions

- 从默认分支 `master` 派生 feature 分支；禁止直接 push
- Commit message 遵循 conventional commits（`feat:` / `fix:` / `docs:` / `refactor:` / `chore:`）
- 所有 lint / test / typecheck 通过后通过 `gh pr create` 开 PR
- PR 描述必须关联到 `SPEC.md` 中的对应章节（人格系统 / 数据归属 / 三端协同 / 安全）

## Security

- 严禁提交任何密钥、token、私钥 — `.env` 一律进 `.gitignore`
- 人格数据（企业/部门/成员）属于企业资产，离职删除；个人隐私属于个人 — 实现任何持久化层前先看 `SPEC.md §3`
- 审计日志字段（`AuditLog`）写入时不能漏 `UserID` / `CompanyID` / `Action`
- 桌面端本地敏感数据处理遵循 `desktop/README.md` 安全段落