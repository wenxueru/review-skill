# Review Skill

A Codex skill for reviewing, improving, and verifying uncommitted changes in a Git repository. Use it before handing off work or preparing a commit.

[Example](#example) · [Install](#install) · [Usage](#use) · [简体中文](README.zh-CN.md)

![The $review command next to an illustrated code diff with a checkmark](assets/review-hero-editorial.jpg)

## Example

An invoice summary sums the same list of amounts twice. Give Review a focused request.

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

By default, it reviews all uncommitted changes and relevant untracked files, applies fixes, and verifies the result. Local-only files can be untracked with their matching ignore rules staged and their working copies kept. Other staging, commits, and pushes require an explicit request.

Specify a narrower scope or ask for a read-only review in the same prompt.

```text
$review Review only. Focus on API compatibility.
```

## What it checks

- **Correctness and structure.** Check whether the whole change delivers the intended behavior and preserves existing contracts. Verify findings, fix confirmed issues, and refactor around clear responsibilities.
- **Library reuse.** Prefer the standard library and mature dependencies. In a default review, look across the codebase for replacements.
- **Tests and docs.** Merge redundant cases, preserve distinct coverage, and align instructions with the final code.
- **Files and project notes.** Tidy project caches and scratch files, check Git ignore rules, and condense existing project notes.

Independent checks can run in parallel. The main agent combines the findings, applies fixes, and verifies the result. [Workflow diagram](assets/review-workflow.svg)

The workflow draws on Claude Code's parallel cleanup passes and deeper local correctness review. [`/simplify`](https://code.claude.com/docs/en/commands#all-commands) · [`/code-review max`](https://code.claude.com/docs/en/code-review-local#tune-effort-and-arguments)

## License

[Apache License 2.0](LICENSE) · [Copyright notice](NOTICE)
