---
name: review-code-section
description: Review a user-defined section of code for duplication, suitable extraction, and code smells, optionally implementing improvements.
---

# Review code section

Review the code scope or section defined by the user. If the scope is not clear from the request or context, ask the user to specify it before reviewing.

Critically assess the specified code for duplicated logic, opportunities to extract functions or move cohesive code to an appropriate existing or new file, and other code smells. Consider correctness, behavior, maintainability, and whether an abstraction earns its complexity. Inspect surrounding code where needed. Report concrete findings with file references, examples and practical consequences, prioritizing substantive issues. If nothing warrants improvement, say so. State any uncertainty or unreviewed code within the specified scope.

If the invocation includes `--auto`, implement improvements that are clear and can be made with reasonable confidence while preserving intended behavior. Treat the flag as an instruction, not a shell command. Keep corrections within the specified scope, except for directly necessary related changes. If a fix requires a broader redesign, explain it and ask before expanding the scope. Do not force a change when none is warranted. For ambiguous findings, explain the uncertainty and possible approaches, and ask the user when a decision is needed. Run appropriate checks and report the changes, unresolved findings, and any checks that could not run. Without `--auto`, report your findings and do not modify code unless the user requests fixes.
