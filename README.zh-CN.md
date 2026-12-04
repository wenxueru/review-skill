# Review Skill

[English](README.md)

用于审查、改进和验证 Git 仓库未提交改动的 Codex Skill，适合在交接或提交前做一次收尾。

## 安装

在本项目目录下，把 [`SKILL.md`](SKILL.md) 复制到 Codex 的 Skill 目录。

```sh
review_skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/review"
mkdir -p "$review_skill_dir"
cp SKILL.md "$review_skill_dir/SKILL.md"
```

如需使用[简体中文 Skill 指令](SKILL.zh-CN.md)，把复制命令的源文件改为 `SKILL.zh-CN.md`。两版安装后的文件名均为 `SKILL.md`，都用 `$review` 调用。

## 使用

在 Codex 中打开要审查的 Git 仓库，输入以下指令。

```text
$review
```

默认检查已暂存、未暂存和相关的未跟踪改动，应用修正并运行相关检查。暂存、提交和推送由你明确发起。

也可以在提示词里指定审查范围和处理方式。

```text
$review 只审查，重点看 API 兼容性。
```

## 审查内容

- **正确性与结构。** 修复已确认的回归，简化结构并清理死代码。
- **测试与文档。** 合并重复用例，保留覆盖不同场景的测试，让文档和最终代码一致。
- **文件与项目记忆。** 清理确认可丢弃的临时文件，检查 Git 忽略规则，并凝练已有的项目笔记。

内置复用、简洁、效率和抽象层级四项简化审查。各项可以并行，由主 Agent 处理交叉问题、应用修正并验证。 [Claude Code `/simplify` 参考](https://code.claude.com/docs/en/commands#all-commands)

## 许可证

[MIT](LICENSE)
