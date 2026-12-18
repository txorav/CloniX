# Devlog — 2026-12-19 · CloniX 汉化 + v1.1.2 官方签名发布 + ReNotify 汉化

> 实时归档：执行步骤、思考、bug、计划、待办随进展增量更新；每个里程碑「提交 + 推送」快照。

## 1. 任务背景（用户指令拆解）

1. 官方 keystore 已公开于 [v1.1.0 release](https://github.com/txorav/CloniX/releases/download/v1.1.0/CloniX-release.keystore) → 目标「官方同签名」构建。
2. CloniX 汉化，作为「增强」追加进 PR #3 分支。
3. 上游合并 PR #3 后用官方 keystore 重打 **v1.1.2** tag → 官方 Releases 页面发布同校验和流程修复包。
4. 盯 PR #3 的 CI 与合并状态。
5. 汉化 [ReNotify-App-OpenSource](https://github.com/Bahoz420/ReNotify-App-OpenSource) 并同步（fork 至 longyun886 + 上游 PR）。

## 2. 思考方向

- **签名**：`CloniX-release.keystore` 为 PKCS12，口令已穷尽全部文档化候选（`cloneforge-ci-pass`（CI 兜底）、`cloneforge`、`clonix`、空口令等，真实报错均为 `keystore password was incorrect`）；仓库/README/两版 release notes/CI 历史/issues 均无公开记录。→ 决策：汉化先行，v1.1.2 先以 fork 密钥发布并在 notes 中注明；口令到手后仅需替换 fork 的 4 个 secrets 重打 tag 即可复现官方签名，产物流程（校验和/构建/验证）完全一致。
- **汉化策略（PR 兼容）**：不粗暴覆盖默认英文，采用标准 Android 本地化——`values-zh-rCN/strings.xml` 全量翻译（简体中文系统自动生效，小米 14 国内场景全覆盖）+ 将 MainActivity 硬编码 UI 字符串抽取为资源（英文默认 + 中文翻译），上游合并无副作用。
- **版本**：v1.1.1 → v1.1.2 为 PATCH（修复发布 + 本地化补充），versionCode 2 → 3；同时纠正 About 页滞留的 "v1.0.0 Pro" 版本标签。

## 3. 执行计划

1. [x] 侦察：PR #3 OPEN/MERGEABLE（CI rollup 空，稍后盯）；keystore 口令检索（未果，见 §2 决策）
2. [x] 本 devlog 建立（快照 #1）
3. [ ] CloniX 汉化：strings.xml 增补动态字符串 key → `values-zh-rCN` 全量翻译 → MainActivity ~30 处字面量 → getString() → 布局 9 处字面量 → @string 引用（快照 #2）
4. [ ] v1.1.2 bump + tag → fork CI 构建签名 → release + 校验和（快照 #3）
5. [ ] ReNotify 勘察 → 汉化 → fork 同步 + 上游 PR（快照 #4）
6. [ ] 盯 PR #3 CI/合并；官方签名方案待口令（一次性 secrets 替换）

## 4. 快照记录

| 快照 | 内容 | 提交 |
|---|---|---|
| #1 | 本 devlog 建立 | `2a8207b` |
| #2 | CloniX 汉化（zh-rCN 全量 + 字符串抽取） | `1e4a05d` |
| #3 | v1.1.2 bump/tag/release/验证 | `ebf6f9c`（release notes 与验证随本提交回填） |
| #4 | ReNotify 汉化同步 | `5e8c235` @ longyun886/ReNotify-App-OpenSource |
| #5 | ReNotify 汉化 APK 发布 + 两仓库 README 双语化 | `db1fe27`(RN) / `398d310`(CloniX) / 本提交(devlog) |

## 5. 待办事项（滚动）

- [x] devlog 快照 #1 推送
- [x] CloniX 汉化完成并推送（PR #3 自动增强；CI run 50359186502 编译验证 ✅）
- [x] v1.1.2 发布（fork CI + release notes 模板 + SHA-256）
- [x] ReNotify 汉化 + fork + 上游 PR
- [x] PR #3 CI 验证 + 合并跟踪（结论见 §6）
- [x] ReNotify 汉化 APK 构建（v1.9.1-zh-rCN release）
- [x] CloniX + ReNotify README 中英双语化并挂链接
- [ ] （待口令）官方 keystore secrets 替换 → 官方同签名重打

## 6. 验证结论（最终回填）

### CloniX v1.1.2
- CI run [50359698449](https://github.com/longyun886/CloniX/actions/runs/50359698449)：✅ success。
- 产物 [`app-release.apk`](https://github.com/longyun886/CloniX/releases/download/v1.1.2/app-release.apk)：SHA-256 `9b09a5eb17058f3288093fa5a646bc4180082a3d84b69c1d2869d03fdf74ae93`，24,124,136 bytes（22.99 MB），APK Signing Block (v2) 在位。
- **中文资源已实证打入产物**：`resources.arsc`（UTF-8 pool）中检出「真正的多开应用克隆引擎」「批量克隆」「已选 0 项」等 zh-rCN 串。
- 字符串对齐：EN/ZH key 139:139，missing/extra 均为空（程序化校验）；MainActivity 残留 UI 字面量为零（79 处 getString 调用）。
- Release notes 已按 AGENTS.md 模板发布：https://github.com/longyun886/CloniX/releases/tag/v1.1.2

### ReNotify 汉化
- `values-zh-rCN/strings.xml` 172 条全量翻译，EN/ZH key 172:172 对齐，占位符（%1$d/%1$s/\n）全部保留。
- 应用内语言行走 `ACTION_APP_LOCALE_SETTINGS`（Android 13+ 应用语言选择器），无需代码改动即自动识别 zh-rCN。
- fork：longyun886/ReNotify-App-OpenSource 提交 `5e8c235`；上游 PR：https://github.com/Bahoz420/ReNotify-App-OpenSource/pull/1

### PR #3（上游 txorav/CloniX）
- 状态 OPEN / MERGEABLE，分支已自动携带汉化与 bump 提交。
- **CI 未运行**：fork PR 的 workflow 需维护者批准（rollup 始终为空）——已[留言](https://github.com/txorav/CloniX/pull/3#issuecomment-7849613346)说明并附 fork 侧等价验证证据，待批准/合并。

### ReNotify 汉化 APK（v1.9.1-zh-rCN）
- 上游无 release CI → fork 分支 `ci/zh-rCN-release` 补签名 release 流水线（R8 收缩，keystore secrets 固化 alias `renotify-zh`）。
- 产物 [app-release.apk](https://github.com/longyun886/ReNotify-App-OpenSource/releases/download/v1.9.1-zh-rCN/app-release.apk)：SHA-256 `039bcb91a1b00c8044b6687cbe0b15341068ffd5ff6c6bc6af8a4dfbd4d0002f`，1,582,184 bytes，v2 签名块 ✅，`resources.arsc` 检出 zh-rCN 串 ✅，CI run 50413924609 ✅。
- Release notes 双语模板已发布：https://github.com/longyun886/ReNotify-App-OpenSource/releases/tag/v1.9.1-zh-rCN

### README 双语化
- CloniX fork README（`398d310`）：新增「🇨🇳 简体中文汉化版 / Sinicized Fork」区块——v1.1.1/v1.1.2 下载表 + SHA-256 + 签名说明 + 上游 PR 链接（随 PR #3 同步上游）。
- ReNotify fork README（`db1fe27`）：新增双语区块——汉化 APK 下载、上游 PR #1、流水线分支、签名说明。

### 官方签名路径（待口令）
- `CloniX-release.keystore`（PKCS12）口令穷尽文档化候选均失败（真实报错 `keystore password was incorrect`），仓库/README/release notes/CI 历史/issues 无公开记录。
- 口令到手后：`gh secret set` 替换 fork 的 `CF_KEYSTORE_BASE64/_PASS/_ALIAS/_KEY_PASS` → 删除并重推 tag → 同校验和流程产出官方签名 APK（流程已固化，零代码改动）。

## 7. 验证结论


