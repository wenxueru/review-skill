# Review Skill

用于审查、改进和验证 Git 仓库未提交改动的 Codex Skill，适合在交接或提交前做一次收尾。

[示例](#示例) · [安装](#安装) · [使用](#使用) · [English](README.md)

![$review 命令与带有验证标记的代码差异](assets/review-hero-editorial.jpg)

## 示例

发票汇总对同一份金额列表求和两次。可以让 Review 聚焦这个改动。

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

默认检查全部未提交改动和相关的未跟踪文件，应用修正并验证结果。确认只应留在本地的文件可以取消跟踪，同步暂存对应的忽略规则，并保留本地副本。其他改动的暂存，以及提交和推送，由你明确发起。

可以在提示词里缩小审查范围，或要求只读审查。

```text
$review 只审查，重点看 API 兼容性。
```

## 审查内容

- **正确性与结构。** 判断整组改动能否实现预期行为并遵守现有契约。核实发现，修复确认的问题，按职责重构代码。
- **成熟库复用。** 优先用标准库和成熟依赖。默认审查时在全库查找可替换的手写实现。
- **测试与文档。** 合并重复用例，保留覆盖不同场景的测试，让文档和最终代码一致。
- **文件与项目记忆。** 整理项目缓存和临时文件，检查 Git 忽略规则，凝练已有的项目笔记。

独立检查可以并行，由主 Agent 汇总发现、应用修正并验证。 [审查流程图](assets/review-workflow.svg)

工作流借鉴 Claude Code 的并行简化和深入正确性审查。 [`/simplify`](https://code.claude.com/docs/en/commands#all-commands) · [`/code-review max`](https://code.claude.com/docs/en/code-review-local#tune-effort-and-arguments)

## 许可证

[Apache License 2.0](LICENSE) · [版权署名](NOTICE)
