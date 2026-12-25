# edgetunnel 自主更新说明

本 fork（`MikeMcKayq/edgetunnel`）已改造为可自动检查上游 `cmliu/edgetunnel` 变更并完成更新，  
无需每次手动 Sync Fork。Cloudflare Pages 项目 `kst666` 已启用「push main 自动部署」，  
因此「同步代码 → 提交到 main → 自动部署」形成闭环。

---

## 1. 为什么要改（根因）

| 项              | 改造前                                                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| fork 最后推送      | 2026-07-29（`0b5877f`）                                                                                                        |
| 上游 main        | 2026-12-15（`fc736822`）                                                                                                       |
| 落后             | **74 个提交**（`ahead_by = 0`，无 fork 独有提交）                                                                                       |
| fork 的 Actions | `actions/workflows` 返回 0，定时任务被 GitHub 暂停                                                                                     |
| 旧同步方式          | `aormsby/fork-sync-with-upstream-action` 整仓同步，会把上游 `.github/workflows/` 变更带入 fork；GitHub 因此对 fork 的 scheduled workflow 做暂停处理 |
| 上游新版 sync.yml  | 内容一致时 `git reset --hard upstream/main` + `git push --force-with-lease`，会抹掉 fork 自有文件                                         |

旧 `sync.yml` 里的失败提示正是这一问题的自述：「由于上游仓库的 workflow 文件变更，导致 GitHub 自动暂停了本次自动更新，你需要手动 Sync Fork 一次」。

**改造核心**：同步范围收窄为业务文件白名单，并把 `.github/` 完全排除在同步之外 ——  
上游 workflow 的变更不再进入 fork，定时任务就不会被 GitHub 因 workflow 变更而暂停。

---

## 2. 更新范围

### 会被上游覆盖（白名单，定义于 `.autoupdate/config.yml`）

`_worker.js`、`wrangler.toml`、`README.md`、`CHANGELOG`、`LICENSE`、`.gitignore`、`img.png`

采用**白名单**：上游新增的任何文件都不会自动进入部署，需显式加入清单后才同步。

### 明确排除（永不同步）

- `.github/`：fork 自有的 `auto-update.yml`、`rollback.yml` 与停用的 `sync.yml`
- `.autoupdate/`：更新配置与状态文件

### 受保护的既有配置（更新流程不读取、不修改、不删除）

全部保存在 Cloudflare 侧，与代码仓库解耦，代码同步天然不会触碰：

| 配置          | 当前值                                    |
| ----------- | -------------------------------------- |
| Pages 项目    | `kst666`                               |
| Git 连接      | `MikeMcKayq/edgetunnel`                |
| 生产分支 / 自动部署 | `main` / 已启用                           |
| 构建配置        | 无构建命令、无输出目录、根目录为空、构建注释已启用、构建系统 v3      |
| 环境变量        | `ADMIN`（值仅存于 CF，不入仓库）                  |
| 绑定          | KV 命名空间，变量名 `KV`                       |
| 自定义域        | `myjiedian.de5.net`、`kst666.pages.dev` |
| 数据          | 后台配置、订阅、日志等存于 CF KV 命名空间，更新流程不读写、不清空   |

流程中**不使用** `wrangler deploy`、Cloudflare API 写操作或 `git push --force`。

---

## 3. 触发条件

| 触发方式                  | 条件                                                       | 说明                                   |
| --------------------- | -------------------------------------------------------- | ------------------------------------ |
| `schedule`            | **已停用**（原每天 UTC 00:00 / 北京时间 08:00）                       | 见下方「定时自动化取消说明」                       |
| `workflow_dispatch`   | 手动                                                       | 当前主方式，支持 `dry_run`（只预览不推送）、`force`（无变更也对齐） |
| `repository_dispatch` | `upstream-update` 事件                                     | 保留事件入口，供人工按需调用（非定时驱动）               |
| **实际产生更新的条件**         | 上游 main 在白名单内任一文件的 blob 与 fork main 不同                   | 无差异时不产生提交、不触发部署                      |
| 其他前置条件                | `github.event.repository.fork == true`；`concurrency` 防并发 | 避免误伤上游或重复运行                          |

**定时自动化取消说明（2026-12-25）**：原 WorkBuddy 每日 09:00 自动化已删除，  
`auto-update.yml` 的 `schedule` 与 `config.yml` 的 `triggers.schedule` 也已停用。  
原因是 Pages 项目 `kst666` 处于平台封禁状态，自动运行只会反复调用被封的 Deploy Hook  
并触发回滚。更新改为**人工触发**；需要恢复定时时，把 `cron: "0 0 * * *"` 加回 `on:` 即可。

---

## 4. 更新流程

1. 检出 fork `main`，`git fetch` 上游 `main`，记录 `before = 当前 main SHA`（回滚锚点）。
2. 逐文件比对白名单内 blob：无差异 → 结束（不提交、不部署）。
3. 有差异 → 用 `git checkout upstream/main -- <白名单文件>` 应用变更；随后恢复 `.github/`、`.autoupdate/` 为 fork 版本。
4. **推送前校验**：`_worker.js` 非空且 `node --check` 语法通过（复制为 `.mjs` 以适配 ESM）、`wrangler.toml` 含 `name` 与 `main`。
5. 写入 `.autoupdate/state.json`，其中 `last_known_good = before`。
6. 提交并 push 到 `main` → CF Pages 自动构建部署。冲突时 `pull --rebase` 重试一次，不使用 force push。  
   若配置了 `CF_DEPLOY_HOOK`，随后 `POST` Deploy Hook 兜底触发一次构建（仅构建，不改配置）。
7. **部署后校验**（最长 10 分钟，每 20 秒轮询）：
   - 读 GitHub commit status，若 Cloudflare Pages 明确报 `failure`/`error` → 立即失败；
   - `https://myjiedian.de5.net/` 返回 200 且 `/admin` 返回 200 或 302 → 成功。

---

## 5. 失败处理与回滚策略

| 阶段                        | 处理                                                                                                           |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 上游拉取 / 差异比对 / 推送前校验失败     | **不改动仓库**，仅告警；线上保持原部署                                                                                        |
| `dry_run`                 | 只预览 diff，不推送、不部署                                                                                             |
| 推送被拒绝                     | `git pull --rebase` 重试一次；仍失败则告警并保留现状，不 force push                                                            |
| 部署后健康校验失败 / 超时 / CF 报部署失败 | 触发 `rollback` job：**自动**把白名单文件恢复到 `last_known_good` 并 push，CF Pages 自动重新部署，再做 5 分钟健康校验                       |
| 回滚后仍未恢复                   | 在 Actions 摘要中报错，提示检查 CF Pages 部署日志与自定义域状态                                                                    |
| 人工回滚                      | Actions → `Rollback (Restore Last Known Good)` → `workflow_dispatch`，可留空 `target_sha`（读 `state.json`）或指定 SHA |
| 最坏情况兜底                    | 分支 `backup/pre-autoupdate` 指向改造前的生产版本 `0b5877f`，可手动恢复                                                        |

**数据安全性**：回滚只覆盖白名单中的代码/文档文件，不触碰 `.github/`、`.autoupdate/`、  
Cloudflare 环境变量、KV 绑定、KV 数据与自定义域；不使用 force push，历史完整可追溯。

---

## 6. 必要的一次性配置与验证要点

> GitHub 对 fork 仓库的 Actions 有默认限制，且实测发现 CF Pages 的 Git 自动部署  
> 当前未响应 push（新提交无 commit status、无 check run）。以下三项需要确认一次，  
> 否则 `schedule`、push 或自动部署不会生效（外部 WorkBuddy 定时驱动不受前两项限制）。

1. `https://github.com/MikeMcKayq/edgetunnel/settings/actions`
   - Actions permissions → **Allow all actions and reusable workflows**（已确认）
   - Workflow permissions → 当前为「读取存储库内容和软件包权限」（只读），  
     需改为 **读写权限**，否则 `GITHUB_TOKEN` 无法 push main，工作流必然失败。
2. 确认 `Auto Update (Upstream Sync)` 工作流未被停用  
   （已确认 4 个工作流均为 `active`）。
3. **部署触发兜底**：CF Pages 设置 →「部署挂钩」创建 Deploy Hook，  
   把 URL 存为 fork 的 GitHub Actions Secret `CF_DEPLOY_HOOK`。  
   工作流在推送后会 `POST` 该 Hook 显式触发构建（仅构建，不改任何配置、绑定或数据）；  
   未配置时退回依赖 Git 自动部署。也可在 CF Pages 设置里重新连接 Git 仓库修复原链路。

> 已安装应用 `Cloudflare Workers and Pages`（installation 93207753）权限为「所有仓库 +  
> 读写」，授权本身正常；问题出在平台侧，见下节。

### 当前已知阻断（2026-12-25 实测）

调用新建的 Deploy Hook 时，Cloudflare 返回：

```
HTTP 400 / code 8000119
"Your Pages project has been blocked. Contact abusereply@cloudflare.com."
```

这解释了为什么 push main 不产生 commit status / check run、Deploy Hook 也无法触发构建：  
**Pages 项目 `kst666` 被 Cloudflare 平台侧封禁**，不是 Git 集成或工作流配置问题。

- 现有部署仍可访问（`/` 200、`/admin` 302），线上服务未中断。
- 代码同步链路完整可用；部署环节需 Cloudflare 解除封禁（联系 <abusereply@cloudflare.com> 申诉）。
- 解封后无需改动任何代码或配置：在 Actions 手动 `Run workflow` 即可完成「同步 → 推送 → Hook 触发部署 → 健康校验」。
- 2026-12-25 的首次真实更新实测：同步与推送成功，Hook 因封禁失败，  
  **自动回滚按设计生效**，业务代码已恢复至已知良好版本（Version 2026-07-29 23:57:34）。
- 2026-12-25 后续手动版本更新：仓库代码已同步至上游 `2026-12-15 15:09:14`，  
  **未触发部署**（项目封禁中），线上仍运行旧版本；回滚锚点 `last_known_good = c836791…`。

---

## 7. 验证清单

- [x] Actions → `Auto Update (Upstream Sync)` → `Run workflow`，勾选 `dry_run`：  
  已实测通过（run 51780711725），列出待更新文件且不产生提交。
- [x] 取消 `dry_run` 手动运行一次：已实测（run 51783310210），  
  同步、`node --check` 校验、推送 main 均成功；Deploy Hook 因项目封禁返回 400，  
  自动回滚 job 按设计生效并生成 `rollback(auto-update): …` 提交。
- [ ] **待 Cloudflare 解封后**：重跑 `Auto Update`，确认 Deploy Hook 返回 2xx、  
  CF Pages 出现新部署且状态成功、`_worker.js` 版本变为上游的 `2026-12-15 15:09:14`。
- [x] 访问 `https://myjiedian.de5.net/`（200）与 `/admin`（302）正常；  
  ADMIN 变量、`KV` 绑定、自定义域、生产分支 `main`、自动部署均保持原值。
- [ ] 再次运行 `Auto Update`：解封并成功部署后应输出「更新范围内无变更，跳过」。
- [ ] 回滚演练：Actions → `Rollback`，`target_sha` 填 `0b5877f` 会回到改造前版本；  
  演练后重新运行 `Auto Update` 即可回到最新版。
- [ ] 检查 `backup/pre-autoupdate` 分支存在且指向 `0b5877f`。

---

## 8. 文件清单

| 文件                                  | 作用                                  |
| ----------------------------------- | ----------------------------------- |
| `.github/workflows/auto-update.yml` | 主自主更新工作流（手动 / 事件触发 + 自动回滚 job；schedule 已停用） |
| `.github/workflows/rollback.yml`    | 人工一键回滚                              |
| `.github/workflows/sync.yml`        | 旧同步工作流已停用（占位说明，无 schedule）          |
| `.autoupdate/config.yml`            | 更新范围、触发条件、受保护配置、校验与回滚策略声明           |
| `.autoupdate/state.json`            | `last_known_good` 回滚锚点与最近一次同步状态     |
| `UPDATE.md`                         | 本文档                                 |
| `backup/pre-autoupdate` 分支          | 改造前生产版本的一次性快照                       |
