# Review Skill

用于审查、改进和验证 Git 仓库未提交改动的 Codex Skill，适合在交接或提交前做一次收尾。

[示例](#示例) · [安装](#安装) · [使用](#使用) · [English](README.md)

![$review 命令与带有验证标记的代码差异](assets/review-hero-editorial.jpg)

## 示例

发票汇总重复计算了合计金额。可以让 Review 聚焦这个改动。

```text
$review 简化发票汇总，保持现有输出。
```

示例改动只计算一次合计金额，两个字段共用。

```diff
-    return {"total": sum(amounts), "paid": sum(amounts) >= due}
+    total = sum(amounts)
+    return {"total": total, "paid": total >= due}
```

验证合计低于、等于和高于应付金额时，汇总金额和付款状态都符合预期。

## 安装

在仓库根目录运行以下命令。安装中文版时，把最后一条命令的源文件改为 `SKILL.zh-CN.md`。 [英文指令](SKILL.md) · [简体中文指令](SKILL.zh-CN.md)

```sh
review_skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/review"
mkdir -p "$review_skill_dir"
cp LICENSE NOTICE "$review_skill_dir/"
cp SKILL.md "$review_skill_dir/SKILL.md"
```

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

- **正确性与结构。** 追踪受影响的代码路径，复核重要发现，修复已确认的回归。按根因合并问题，再按影响汇报。
- **测试与文档。** 合并重复用例，保留覆盖不同场景的测试，让文档和最终代码一致。
- **文件与项目记忆。** 清理确认可丢弃的临时文件，检查 Git 忽略规则，并凝练已有的项目笔记。

内置复用、简洁、效率和抽象层级四项简化审查。各项可以并行，由主 Agent 处理交叉问题、应用修正并验证。 [审查流程图](assets/review-workflow.svg) · [Claude Code `/simplify` 参考](https://code.claude.com/docs/en/commands#all-commands)

## 许可证

[Apache License 2.0](LICENSE) · [版权署名](NOTICE)
