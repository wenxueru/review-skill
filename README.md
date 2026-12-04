# Review Skill

A Codex skill for reviewing, improving, and verifying uncommitted changes in a Git repository. Use it before handing off work or preparing a commit.

[Example](#example) · [Install](#install) · [Usage](#use) · [简体中文](README.zh-CN.md)

![The $review command next to an illustrated code diff with a checkmark](assets/review-hero-editorial.jpg)

## Example

An invoice summary computes the same total twice. Give Review a focused request.

```text
$review Simplify the invoice summary and keep its output unchanged.
```

In this example, the revised code uses one calculation for both fields.

```diff
-    return {"total": sum(amounts), "paid": sum(amounts) >= due}
+    total = sum(amounts)
+    return {"total": total, "paid": total >= due}
```

Verify the reported total and paid status when the total is below, equal to, and above the amount due.

## Install

Run these commands from the repository root. For Simplified Chinese, use `SKILL.zh-CN.md` as the source in the last command. [English instructions](SKILL.md) · [Simplified Chinese instructions](SKILL.zh-CN.md)

```sh
review_skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/review"
mkdir -p "$review_skill_dir"
cp LICENSE NOTICE "$review_skill_dir/"
cp SKILL.md "$review_skill_dir/SKILL.md"
```

## Use

Open the Git repository you want to review in Codex and enter the skill name.

```text
$review
```

By default, it reviews staged and unstaged changes and relevant untracked files, then applies fixes and runs focused checks. Staging, commits, and pushes require an explicit request.

Specify a narrower scope or ask for review only in the same prompt.

```text
$review Review only. Focus on API compatibility.
```

## What it checks

- **Correctness and structure.** Follow affected code paths, verify consequential findings, and fix confirmed regressions. Merge findings with the same cause and report them by impact.
- **Tests and docs.** Merge redundant cases, preserve distinct coverage, and align instructions with the final code.
- **Files and project notes.** Remove confirmed temporary artifacts, check ignore rules, and condense existing project notes.

Four built-in cleanup passes cover reuse, simplicity, efficiency, and abstraction. They can run in parallel, with the main agent resolving overlaps, applying fixes, and verifying the result. [Workflow diagram](assets/review-workflow.svg) · [Claude Code `/simplify` reference](https://code.claude.com/docs/en/commands#all-commands)

## License

[Apache License 2.0](LICENSE) · [Copyright notice](NOTICE)
