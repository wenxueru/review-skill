# Review Skill

[简体中文](README.zh-CN.md)

A Codex skill for reviewing, improving, and verifying uncommitted changes in a Git repository. Use it before handing off work or preparing a commit.

## Install

From a checkout of this repository, copy [`SKILL.md`](SKILL.md) into your Codex skills directory.

```sh
review_skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/review"
mkdir -p "$review_skill_dir"
cp SKILL.md "$review_skill_dir/SKILL.md"
```

For [Simplified Chinese instructions](SKILL.zh-CN.md), use `SKILL.zh-CN.md` as the source in the copy command. Both versions install as `SKILL.md` and use the name `$review`.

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

- **Correctness and structure.** Fix confirmed regressions, simplify code, and remove dead code.
- **Tests and docs.** Merge redundant cases, preserve distinct coverage, and align instructions with the final code.
- **Files and project notes.** Remove confirmed temporary artifacts, check ignore rules, and condense existing project notes.

Four built-in cleanup passes cover reuse, simplicity, efficiency, and abstraction. They can run in parallel, with the main agent resolving overlaps, applying fixes, and verifying the result. [Claude Code `/simplify` reference](https://code.claude.com/docs/en/commands#all-commands)

## License

[MIT](LICENSE)
