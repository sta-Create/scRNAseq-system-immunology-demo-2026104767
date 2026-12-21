# GitHub 进阶工作流说明

本文件记录 `scRNAseq-system-immunology-demo-2026104767` 在课程基础教程之上的版本管理与协作实践，便于后续维护和复现。

## 1. 分支策略

| 分支或命名模式 | 用途 | 规则 |
| --- | --- | --- |
| `main` | 稳定成果 | 只通过检查的提交或已审阅的 Pull Request 更新 |
| `docs/...` | 文档与协作规范 | 从 `main` 创建，完成后通过 PR 合并 |
| `ci/...` | 自动化检查 | 从 `main` 创建，验证工作流后通过 PR 合并 |
| `feature/...` | 新分析功能 | 一次只处理一个可审阅的变更 |
| `fix/...` | 问题修复 | 在说明中关联对应 Issue |
| `revision_1`、`revision_2` | 论文返修版本 | 需要返修时再从 `main` 建立长期分支，原稳定版本保持不变 |

本次上机使用过 `docs/github-workflow` 与 `ci/repository-checks` 两个主题分支。分支合并后仍保留，便于在分支列表和 Pull Request 记录中查看协作过程。

## 2. 提交信息规范

采用 Conventional Commits 的常见前缀，说明“改了什么”以及必要的“为什么”：

```text
chore: initialize the course repository
feat: add the Seurat object creation script
feat: add the QC clustering and marker script
docs: add the analysis parameter record
docs: add collaboration guidance and GitHub workflow notes
ci: add repository hygiene and R syntax checks
```

避免只写 `update`、`test`、`111`、`final` 或 `修改`。一个提交只对应一个逻辑变更。

## 3. Issue 与 Pull Request

- `.github/ISSUE_TEMPLATE/analysis-change.md` 用于登记分析变更：先说明动机、拟修改内容和受影响参数，再开始工作。
- `.github/PULL_REQUEST_TEMPLATE.md` 用于说明变更摘要、验证方式和关联 Issue。
- 提交 PR 时使用 `Closes #<issue>` 关联 Issue，合并后 Issue 会自动关闭。
- PR 需要等待 `Repository checks` 的检查结果，再合并到 `main`。
- 涉及分析参数时，脚本、`docs/analysis_notes.md` 与必要的结果说明应在同一个 PR 中同步更新。

## 4. 持续集成（GitHub Actions）

工作流位于 `.github/workflows/repo-checks.yml`，在推送到 `main`、目标为 `main` 的 PR 以及手动触发时运行，权限仅为读取仓库内容。它包含两组检查：

1. **Repository hygiene**
   - 检查 README、`.gitignore`、分析记录和两个 R 脚本是否齐全且非空；
   - 禁止跟踪大文件扩展名以及 `data/raw/`、`results/objects/` 中的实际数据；
   - 要求每个被 Git 跟踪的文件不超过 1 MiB；
   - 用 `git check-ignore` 验证代表性的原始数据、Seurat 对象和临时文件确实会被忽略。
2. **R syntax**
   - 安装 R 后仅解析两个 `.R` 文件，确认 R 语法正确；
   - 不安装 Seurat、不读取矩阵、不运行分析，因此不会生成或提交结果文件。

## 5. 版本与发布

- `CHANGELOG.md` 按版本记录重要变更。
- 稳定里程碑使用附注标签，例如 `git tag -a v1.0.0 -m "..."`。
- 推送标签后创建 GitHub Release，附上可读的发布说明。Release 对应某个提交的代码快照，不会把大型数据或对象打进发布包。

## 6. 一次典型协作流程

```bash
# 1. 同步稳定分支并创建主题分支
git switch main
git pull --ff-only
git switch -c docs/update-notes

# 2. 修改并验证
git diff
git status
git add docs/analysis_notes.md README.md
git commit -m "docs: update analysis parameter record"

# 3. 推送分支并创建 Pull Request
git push -u origin docs/update-notes

# 4. 在 GitHub 上关联 Issue，等待检查通过后合并
# 5. 删除或保留已合并分支，并在需要时创建版本标签
```

## 7. 数据安全边界

Git 只保存适合公开的代码、文档和小型配置。真实矩阵、`.rds` 对象、测序原始文件、临时输出及临床敏感信息不得为了“方便”而强制加入 Git。若曾误提交大文件，应先停止推送，按团队流程清理历史；仅仅新增一次“删除文件”的提交不会从旧历史中移除其内容。
