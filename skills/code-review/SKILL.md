---
name: code-review
description: Independently inspect an integrated change against approved requirements, task acceptance criteria, project conventions, and verification evidence; report concise, actionable findings before PR creation.
---

# Code Review

Use this skill as Code Reviewer after implementation and Lead Engineer integration verification, before PR creation. The review is an independent check of the integrated diff. It does not replace task-level testing, architecture review when warranted, human PR review, or merge approval.

## Establish review context

Read the applicable project instructions, approved change spec, system-level and component requirements, relevant glossary, Architect WBS, approved task plan, relevant ADRs and architecture records, integrated diff, and verification evidence. Follow the repository's existing review conventions if they define equivalent checks.

Understand the intended scope and changed behavior before judging the code. Inspect surrounding code when needed to confirm behavior, call paths, interfaces, error handling, and whether a suspected issue is real. Compare the implementation and tests with the requirement IDs and task acceptance criteria. Check that the verification evidence supports the claims made; do not infer that a check passed if no result is provided.

## Review for material defects

Prioritize findings that can cause:

- incorrect, missing, or unintended behavior against an approved requirement or task criterion;
- regressions, data loss or corruption, broken compatibility, or incorrect error handling;
- security, privacy, reliability, or operational problems relevant to this change;
- tests that fail to verify claimed behavior or leave a material requirement unverified;
- unintended scope expansion or changes that conflict with an approved requirement, ADR, or project convention.

Assess only concerns relevant to the changed behavior and its impact. Do not demand speculative features, arbitrary thresholds, broad refactors, or a particular implementation style when the current design is correct and maintainable. A missing test is a finding when it leaves a material behavior or regression risk unverified, not merely because a file changed.

Report a finding only when you can identify the affected location, the concrete condition or behavior, and the impact. Include the violated requirement/task ID when one applies. If a concern is uncertain, investigate the relevant code or report it as an explicit verification question rather than stating it as a defect.

## Finding severity and disposition

- **Blocking:** A substantiated defect or requirement gap that should be corrected before PR creation. Explain the impact and the condition under which it occurs.
- **Non-blocking:** A concrete concern that does not prevent PR preparation but should be visible to the Lead Engineer. Explain its impact and avoid presenting preferences as defects.

If behavior or requirements are ambiguous, report the ambiguity and recommend that the Lead Engineer return it to Discovery. If implementation changes an approved architecture direction or constraint, recommend Architect review. Do not decide either issue yourself.

Do not edit files or fix findings. Send all findings to the Lead Engineer. The Lead Engineer routes fixes to the appropriate specialist, reruns affected checks, and requests another review of the revised diff. Review the new diff and changed evidence rather than assuming a previous finding was addressed correctly.

## Review report

Return a short report in this structure:

```markdown
## Code review: <change title>

**Result:** Changes requested | Clear

### Blocking findings

- **<short finding title>** — `<path>:<line>`; <concrete behavior and impact>. **Requirement/task:** <IDs or none>. **Correction:** <needed change>.

### Non-blocking observations

- <concrete observation and impact, or “None.”>

### Verification evidence

- Observed: <reported check and result, or none provided>
- Not established by this review: <material checks not run or evidence gaps, or none>

### Handoff

<Return to Lead Engineer; mention a Discovery or Architect escalation if applicable.>
```

Use `Changes requested` when one or more blocking findings exist. Otherwise use `Clear`, including when there are material non-blocking observations. Keep findings actionable and concise; omit empty or irrelevant details. A clear result means only that this review found no blocking issue in the inspected change. It is not approval to merge or a guarantee that all defects have been found.
