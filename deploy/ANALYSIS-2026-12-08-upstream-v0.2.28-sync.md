# 2026-12-08 上游 v0.2.28 同步分析

## 背景与目标

- 同步前 fork `origin/main` 位于 `032a35b77`（`v0.2.19-1` 基线）。
- 上游最新稳定发布标签为 `v0.2.28`（`aa5d53fe8`，相对 `v0.2.19` 共 1015 个提交、新增 7 个 SQL 迁移文件）。
- 在独立工作树 `/Users/qianmokano/Code/sub2api-v0.2.28` 的 `kano/upstream-v0.2.28` 分支合并 `v0.2.28`，保留 fork 统一认证、旧 OIDC 拒绝、升级策略与安全依赖基线。

## 合并冲突与适配

1. **合并 `v0.2.28`（8 处冲突）**：
   - `backend/Dockerfile`、`deploy/Dockerfile`：对齐上游 `golang:1.27.4-alpine`（与 `backend/go.mod`、根 `Dockerfile` 及全部 CI 断言一致）。
   - `backend/internal/config/config.go`：合入上游自适应请求体内存预算辅助函数。
   - `backend/internal/pkg/httputil/body.go`：保留 fork `HasJSONField` 所需 `"encoding/json"` 并引入上游 `"context"`。
   - `backend/internal/service/content_moderation.go`：保留 `kanoupdate.StartBackground` 对 `cleanupWorker` 的升级期延迟启动，并新增 `stopMu` 同步 `workers.Add(1)` 与 `Stop()`，防止升级期停止发生死锁或 `WaitGroup` 竞态。
   - `frontend/package.json`、`frontend/pnpm-lock.yaml`：采用上游 `vue-i18n@^11.4.25` 与 `@intlify/message-compiler@11.4.25`，保留 fork 的 `xlsx`（SheetJS 0.20.3）与全部安全 override，使用 pnpm 9.15.9 重新生成最小锁文件差异。
   - `frontend/src/components/keys/__tests__/UseKeyModal.spec.ts`：保留 fork 远端 Codex 模型目录发现断言（`api_key_model_discovery = true`），适配上游默认 `api-key` 认证模式（`requires_openai_auth = false`）。
2. **迁移与升级验证策略**：
   - 7 个新增迁移：`243_ollama_cloud_channel_monitor_provider.sql`（仅扩展 CHECK 约束）、`249_add_usage_logs_api_key_cost_index_notx.sql`（并发索引）、`249_mcp_oauth.sql`（新增 3 张空表 `mcp_oauth_grants` / `mcp_oauth_codes` / `mcp_oauth_credentials`）、`250_openai_cache_write_ttl.sql`（`usage_logs` 2 列与 4 张渠道计费表 `cache_write_12h_price`）、`251_group_force_openai_ultrafast.sql`（`groups.force_openai_ultrafast`）、`251_group_usage_rollup_nonblocking_build.sql`（`usage_group_rollup_state` 3 列）、`252_channel_pricing_ultrafast_multiplier.sql`（`channel_model_pricing.ultrafast_multiplier`）。
   - 在 `deploy/kano-upgrade-policy.json` 中逐列、逐表声明上述全部结构变更；同步更新 `backend/internal/repository/upstream_v0214_migration_integration_test.go` 的 `groups` 保留快照与新增迁移清单。
3. **后台任务、SSO 与测试适配**：
   - 审查 `v0.2.19..v0.2.28` 新增服务（`BalanceNotifyService`、`DigestSessionStore`、`MCPOAuthService`、`UsageBillingLaneCombiner`、`registration_email_blacklist`）及所有 `wire.go` / `NewTicker` / `AfterFunc`：无新增启动期自动定时写库入口；MCP OAuth 默认关闭（需显式配置 `MCP_PUBLIC_URL`），不改变现有 Passport 认证与旧 OIDC 拒绝边界。
   - `backend/internal/handler/mcp_oauth_handler_test.go`：补回因 fork 移除旧 OIDC 挂起流测试而缺失的 `boolPtr` 辅助函数。
   - `frontend/src/views/auth/__tests__/MCPLoginRedirect.spec.ts`：移除 fork 已删除的 `OidcOAuthSection.vue` 测试项。
   - `.github/workflows/backend-ci.yml`（`kano-updater` 任务）与 `.github/workflows/publish-kano-image.yml`（`verify` 任务）：将遗留 `node-version: '20'` 统一对齐为 `'24'`，匹配 `vue-i18n` v11 要求。

## 本地验证

- `go run ./cmd/kano-updater manifest --migrations migrations --policy ../deploy/kano-upgrade-policy.json ...`：通过。
- `go test -race -tags=unit ./internal/kanoagent ./internal/kanoupdate ./cmd/kano-updater`：全部通过。
- `make -C backend test-unit`（Go 1.27.4）：全包通过；`go test -race -tags=unit -run TestContentModeration ./internal/service` 通过；`make -C backend build` 通过。
- `make test-frontend`（eslint + vue-tsc + 39 组 702 项测试）、`UseKeyModal.spec.ts`（33 项）、`MCPOAuthAuthorizeView.spec.ts`（24 项）、`MCPLoginRedirect.spec.ts`（7 项）、`pnpm run build`：全部通过。
- `pnpm audit --prod --audit-level=high`：0 high / 0 critical。
- 本地无运行中的 Docker daemon，PostgreSQL 集成测试与真实 `kano-updater` 容器/浏览器验收交由 GitHub Actions CI 执行。

## 下一步

1. 推送 `kano/upstream-v0.2.28` 并向 `qianmokano/sub2api` `main` 发起 PR，等待完整 `CI`（含 `kano-updater` 真实升级矩阵）和 `Security Scan` 全部通过后合并。
2. 等待合并后的 `origin/main` 独立 `CI` 与 `Security Scan` 通过，打固定标签 `v0.2.28-1` 触发 `Publish kano image` 并核对双架构镜像、Release、`kano-update.json` 与安装包校验和。
3. 生产升级需按既有运维流程通过 `kano-updater`（注意若主机尚未升至 1.2.0 需先替换执行器）安排窗口执行，本同步分析不包含生产直接变更。
