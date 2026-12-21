# Contributing / 协作说明

感谢参与这个 scRNA-seq 课程演示项目。请在提交变更前阅读以下约定。

## 分支与提交

1. 从最新的 `main` 创建短生命周期主题分支，例如 `docs/improve-notes`、`feature/add-plot` 或 `fix/path-error`。
2. 每个提交只做一件逻辑上的事，使用清晰的 Conventional Commit 信息，例如：
   - `docs: clarify normalization parameters`
   - `fix: correct QC figure output path`
   - `feat: add ribosomal gene percentage`
3. 通过 Pull Request 合并到 `main`。在 PR 描述中说明改了什么、为什么改、如何验证，并用 `Closes #编号` 关联 Issue。
4. 等待 `Repository checks` 工作流通过后再合并。

## 修改分析代码时

- 保持两个脚本按顺序可运行：第一个脚本的输出是第二个脚本的输入。
- 路径从仓库根目录解析，并确保输出目录存在。
- 修改 QC、降维、聚类或 marker 参数时，同时更新 `docs/analysis_notes.md`，并说明调整依据。
- 本仓库当前只做语法与仓库卫生检查，不代表分析已在真实数据上验证。涉及科学结论的修改应另外报告实际运行环境、数据和结果。
- 不凭空声称运行成功，不提交伪造的图表或结果表。

## 不要提交的内容

- `.fastq`、`.bam`、`.sam`、`.cram` 等测序文件；
- `.h5`、`.h5ad`、`.h5seurat`、`.loom`、`.rds`、`.mtx`、`.gz` 等大型数据、容器或压缩文件；
- Cell Ranger 的完整输出目录、中间结果、临时目录；
- 受试者隐私、临床原始记录或任何无权公开的数据。

`.gitignore` 只是防线之一。提交前请检查 `git status` 和 `git diff --cached --stat`；不要用 `git add -f` 绕过规则。若确实需要共享数据，请使用有访问控制的服务器或受控数据仓储，并在文档中写明获取方式。
