---
name: review
description: Review, improve, and verify a repository's uncommitted changes. Use for a cleanup and correctness pass before handing off or committing work.
license: Apache-2.0
---

# Review Skill

## Scope

Read the repository instructions. Default to all uncommitted changes, including staged, unstaged, and relevant untracked files. Honor any specified path or comparison range and preserve unrelated work.

Apply fixes, simplifications, and cleanup by default. In review-only mode, report findings and proposed improvements. Keep the worktree and Git index untouched and run checks that write files in a scratch copy.

When subagents are available, delegate independent correctness checks or simplification passes on reuse, simplicity, efficiency, and architecture. Share the scope and review mode, ask for evidence, and give editing agents disjoint files. The main agent resolves overlaps and finishes the applicable work.

## Review correctness

Review the whole change for correctness. Check that its parts work together to deliver the intended behavior and preserve existing contracts. Trace real entry points and affected callers, with deeper review for risks involving older data, failures, retries, or concurrency.

Use a code trace or focused reproduction to tie each finding to the change. Record the location, trigger, and impact. Where possible, have a second reviewer recheck consequential findings. Merge findings by root cause and rank them by impact. In apply mode, fix confirmed issues in scope. Report material open questions.

## Simplify and refactor

- **Prefer mature libraries.** Start with the standard library and existing dependencies for new code and replacements. Adopt a maintained library when it preserves behavior, supports the project's environments, and reduces maintenance. In the default review, look across the codebase for replacements and report worthwhile candidates beyond the diff. Apply replacements within the edit scope.
- **Simplify the whole diff.** Reuse existing code where contracts match. Cut dead code, redundant state, and needless wrappers. Simplify data flow and eliminate concrete inefficiencies.
- **Refactor for high cohesion and low coupling.** Split, merge, or move modules, classes, and functions around clear responsibilities. Narrow internal interfaces, make dependencies explicit, and move needless globals into their owning scope. Preserve behavior and caller contracts.
- **Avoid speculative defensive code and low-value tests.** Cut redundant guards and validation, and hashes or snapshots without a concrete purpose. Keep checks required by real contracts or invariants. Delete obsolete tests and tests that merely mirror implementation details. Merge duplicates, preserve distinct coverage, and add tests only for concrete regression gaps.

## Clean up the repository

- **Rewrite docs for people.** Organize affected sections around what readers need to know or do. Use short paragraphs, lists, or examples, and retain caveats that affect usage or decisions. Align the docs with the final code.
- **Tidy project caches and scratch space.** Check what takes up space in `.cache/` and similar directories stored inside the worktree, including ignored files. Remove confirmed obsolete scripts, intermediate results, and duplicates. Keep active work and results worth reusing. Group retained scratch files by purpose in the existing layout after checking references. Use project-scoped cleanup commands for tool-managed caches.
- **Clean up files and Git tracking.** Remove disposable drafts and artifacts. Add narrow ignore rules for confirmed local-only files in scope. If tracked, untrack with `git rm --cached` and stage the matching ignore rule with the removal. Keep the working copy and preserve existing staged edits. Flag uncertain ownership or index changes that cannot be made together safely.
- **Condense project memory.** Update existing notes with durable decisions, user preferences, and verified operational details. Remove superseded facts and one-off logs.

## Verify and report

- Recheck the final diff for correctness and review Git status. Run focused checks and widen verification across shared interfaces when needed.
- State the scope and lead with the most consequential findings. Give their locations and distinguish applied fixes from remaining issues. Summarize the checks, any index changes, and material gaps. Stage other changes, commit, or push only when requested.
