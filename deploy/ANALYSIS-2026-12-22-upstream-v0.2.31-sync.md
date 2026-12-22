# 2026-12-22 上游 v0.2.31 同步分析

## 背景与目标

- 同步前 fork `origin/main` 位于 `032a35b77`（`v0.2.19-1` 基线）；仓库存在未合并的 PR #25（`kano/upstream-v0.2.28`，无 CI 记录）。
- 上游最新稳定发布标签为 `v0.2.31`（`eb78a3370`，相对 `v0.2.19` 共 1240 个提交，相对 `v0.2.28` 新增 225 个提交，总计新增 8 个 SQL 迁移文件）。
- 从最新 `origin/main` 新建独立工作树 `/Users/qianmokano/Code/sub2api-v0.2.31` 与分支 `kano/upstream-v0.2.31`，直接合并上游稳定标签 `v0.2.31`，保留 fork 的统一 Passport SSO、旧 OIDC 拒绝、容器升级保护、`kanoupdate.StartBackground` 协调与前端安全依赖基线。

## 合并冲突与适配

1. **合并 `v0.2.31`（12 处冲突）**：
   - `backend/Dockerfile`、`deploy/Dockerfile`：对齐上游 `golang:1.27.5-alpine`（与 `backend/go.mod`、根 `Dockerfile` 及全部 CI 断言一致）。
   - `backend/cmd/server/main.go`：
     - 引入 `shouldSuperviseProcess(BuildType)`：上游 `v0.2.31` 在 Unix 平台默认启用 Supervisor + Worker 进程级蓝绿热重载；受管的 `kano-container` 构建禁止原地二进制替换与服务热重启（全部升级由主机 `kano-updater` 容器替换完成），因此在 `BuildType == "kano-container"` 时固定返回 `false`，保持单 PID 1 进程直接接收 `SIGTERM`、避免在启动迁移尚未完成前提前绑定端口以及避免 300 秒 worker-ready 超时误杀大表迁移；普通 `source` / `release` 构建维持上游默认行为，并在 `backend/cmd/server/wire_gen_test.go` 补充 `TestShouldSuperviseProcess` 单元测试。
     - 保留停机路径在 `shutdownServer` 之前先调用 `stopStartup()`，并合入上游优雅排空关闭流程。
   - `backend/internal/config/config.go`：合入上游自适应请求体内存预算辅助函数。
   - `backend/internal/pkg/httputil/body.go`：同时保留 fork `HasJSONField` 所需 `"encoding/json"` 与上游 `"context"`。
   - `backend/internal/service/content_moderation.go`：保留 `kanoupdate.StartBackground` 对 `cleanupWorker` 的升级期延迟启动，并新增 `stopMu` 同步 `workers.Add(1)` 与 `Stop()`，避免升级期退出时发生死锁或 `WaitGroup` 竞态。
   - `backend/internal/service/update_service.go`：保留 `containerUpdater` 字段与 `Rollback()` 的 `isManagedFork()` 拒绝保护，同时合入上游 `executablePathFn` / `verifyBinaryFn` 测试接缝与 `resolveExecutablePath()`。
   - `backend/internal/service/wire.go`：在 `ProvideScheduledTestRunnerService` 中先调用上游新增的 `svc.SetLeaderLock(lockCache, db)`，再通过 `kanoupdate.StartBackground(svc.Start)` 协调启动。
   - `frontend/package.json`、`frontend/pnpm-lock.yaml`：采用上游 `vue-i18n@^11.4.25` 与 `@intlify/message-compiler@11.4.25`，保留 fork 的 `xlsx`（SheetJS 0.20.3）与全部安全 override；针对生产依赖审计新增的高危漏洞 `parse5@7.3.0`（`GHSA-wp8c-jm64-5g84`），补充 `"parse5@<8.1.1": ">=8.1.1"` 并使用 `pnpm@9.15.9` 更新锁文件。
   - `frontend/src/components/keys/__tests__/UseKeyModal.spec.ts`：保留 fork 远端 Codex 模型目录发现断言（`api_key_model_discovery = true`），适配上游默认 `api-key` 认证模式（`requires_openai_auth = false`）。
   - `frontend/src/views/admin/SettingsView.vue`：同时保留上游仅提交已变更安全开关逻辑（`savedSecuritySwitches`）以及 fork 在 `form.sso_only_enabled` 为真时剔除隐藏本地登录/注册/Passkey 字段的保护（确保剔除逻辑在后执行）。

2. **迁移与升级验证策略**：
   - 8 个新增迁移：
     - `243_ollama_cloud_channel_monitor_provider.sql`（仅扩展 CHECK 约束）
     - `249_add_usage_logs_api_key_cost_index_notx.sql`（并发索引）
     - `249_mcp_oauth.sql`（新增 3 张空表 `mcp_oauth_grants` / `mcp_oauth_codes` / `mcp_oauth_credentials`）
     - `250_openai_cache_write_ttl.sql`（`usage_logs` 新增 2 列与 4 张渠道计费表新增 `cache_write_12h_price`）
     - `251_group_force_openai_ultrafast.sql`（`groups.force_openai_ultrafast`）
     - `251_group_usage_rollup_nonblocking_build.sql`（`usage_group_rollup_state` 新增 3 列）
     - `252_channel_pricing_ultrafast_multiplier.sql`（`channel_model_pricing.ultrafast_multiplier`）
     - `253_group_image_price_8k.sql`（`groups.image_price_8k`，可空 `numeric`）
   - 在 `deploy/kano-upgrade-policy.json` 中逐列、逐表声明上述全部结构变更；同步更新 `backend/internal/repository/upstream_v0214_migration_integration_test.go` 的 `groups` 保留快照（排除 `force_openai_ultrafast`、`image_price_8k`）与新增迁移清单。

3. **后台任务、SSO 与工作流适配**：
   - 审查 `v0.2.19..v0.2.31` 全部 `wire.go` provider 与新增服务文件：所有后台启动循环均经过 `kanoupdate.StartBackground` 协调，无绕过升级期暂停的新增启动写库入口。
   - 核对 Passport SSO、旧 OIDC 拒绝、管理员恢复、身份绑定、权限与计费路径：`v0.2.28..v0.2.31` 未改动统一认证及 OIDC 拒绝边界；`SystemHandler` 与 `VersionBadge.vue` 继续维持 `kano-container` 受管模式。
   - `backend/internal/handler/mcp_oauth_handler_test.go`：补回因 fork 移除旧 OIDC 挂起流测试而缺失的 `boolPtr` 辅助函数。
   - `frontend/src/views/auth/__tests__/MCPLoginRedirect.spec.ts`：移除 fork 已删除的 `OidcOAuthSection.vue` 用例。
   - `.github/workflows/backend-ci.yml`（`kano-updater` 任务）与 `.github/workflows/publish-kano-image.yml`（`verify` 任务）：将遗留 `node-version: '20'` 对齐为 `'24'`。

## 本地验证

- Go 1.27.5：
  - `go run ./cmd/kano-updater manifest --version v0.2.31-1 --digest sha256:... --revision ... --migrations migrations --policy ../deploy/kano-upgrade-policy.json`：通过。
  - `go test -race -tags=unit ./internal/kanoagent ./internal/kanoupdate ./cmd/kano-updater ./cmd/server`：全部通过。
  - `go test -race -tags=unit -run TestContentModeration ./internal/service`：通过。
  - `make -C backend test-unit`：全部包通过。
  - `go vet ./...`、`make -C backend build` 与 `CGO_ENABLED=0 go build -tags embed -ldflags="... -X main.BuildType=kano-container" ./cmd/server`：均通过，构建产物已清理。
- 前端（`pnpm@9.15.9`）：
  - `pnpm --dir frontend install --frozen-lockfile`：通过。
  - `pnpm --dir frontend audit --prod --audit-level=high`：0 high / 0 critical（2 low、12 moderate）。
  - `lint:check`（eslint）、`typecheck`（`vue-tsc --noEmit`）：通过。
  - 全部 39 组关键 Vitest 用例 + `UseKeyModal.spec.ts` + `MCPOAuthAuthorizeView.spec.ts` + `MCPLoginRedirect.spec.ts`（42 个测试文件、796 项测试）全部通过。
  - `pnpm --dir frontend run build`（含 `check:i18n` 3 项、`vue-tsc -b`、`vite build`）：通过。
- 部署脚本：
  - `apple-container.sh` 语法与生命周期测试、`docker-compose-security-test.sh`、`docker-compose-gateway-env-test.sh`、`docker-runtime-resources-test.sh`、`docker-compose-simple-mode-env-test.sh`、`test-caddyfile-cache.sh` 全部通过。
- 本地限制：
  - 本机无运行中的 Docker daemon，且系统 Python 未安装 `PyYAML`；PostgreSQL 集成测试（`make -C backend test-integration`）、`test_release_matrix.py`、`govulncheck` 以及真实 `kano-updater` 容器/浏览器升级矩阵需由 GitHub Actions CI 执行验证。

## 下一步

1. 推送 `kano/upstream-v0.2.31` 并向 `qianmokano/sub2api` `main` 发起 PR（并同步核查 GitHub Actions 是否正常触发；此前 PR #25 在 2026-12-08 未产生任何 Actions 运行记录）。
2. 等待完整 `CI`（含 PostgreSQL 集成测试与 `kano-updater` 真实升级矩阵）与 `Security Scan` 全部通过后，再关闭已过时的 PR #25 并合并新 PR。
3. 等待合并后的 `origin/main` 独立 `CI` 与 `Security Scan` 通过，确认准确 merge SHA 后再打固定标签 `v0.2.31-1` 触发 `Publish kano image` 并核对双架构镜像、Release、`kano-update.json` 与安装包校验和。
4. 生产升级需按既有运维流程通过主机 `kano-updater` 安排窗口执行，本同步分析不包含生产直接变更。
