---
name: review-changes
description: Review changes made by the assistant since the last commit for duplication, suitable extraction, and code smells, optionally staging changes and implementing improvements.
---

# Review changes

Review the assistant's changes since the last Git commit. Inspect Git status and the staged and unstaged diffs, and use conversation history and file context to distinguish the assistant's changes from the user's. Preserve existing staged and unstaged work.

By default, stage the assistant's changes before reviewing. If the invocation includes `--no-stage` or asks to skip staging, leave the index untouched. If it includes `--stage`, stage the assistant's changes. Treat these flags as instructions in the skill invocation, not as a shell command. Do not stage unrelated user changes. For mixed files, stage only identifiable relevant hunks. If ownership cannot be established, leave uncertain changes unstaged and report them.

Critically assess the relevant diff for duplicated logic, opportunities to extract functions or move cohesive code to an appropriate existing or new file, and other code smells. Consider correctness, behavior, maintainability, and whether an abstraction earns its complexity. Inspect surrounding code where needed. Report concrete findings with file references, examples and practical consequences, prioritizing substantive issues. If nothing warrants improvement, say so. State any uncertainty or unreviewed changes.

If the invocation includes `--auto`, implement improvements that are clear and can be made with reasonable confidence while preserving intended behavior and scope. Treat the flag as an instruction, not a shell command. Do not force a change when none is warranted. For ambiguous findings, explain the uncertainty and possible approaches, and ask the user when a decision is needed. Leave automatic corrections unstaged, regardless of the initial staging option. Run appropriate checks and report the changes, unresolved findings, and any checks that could not run. Without `--auto`, report your findings and do not modify code unless the user requests fixes.
