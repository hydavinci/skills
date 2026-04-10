---
name: modified-code-review
description: Reviews user-modified code (diffs/PRs), provides best-practice recommendations, analyzes cost-effectiveness of the approach, and outputs a code score. Use when the user asks to review their changes, review modified code, code review, or wants best practices, cost-effectiveness analysis, or code scoring.
---

# Modified Code Review

Review user-modified code, provide best-practice recommendations, analyze the cost-effectiveness of the changes, and output a code score.

## Trigger Scenarios

- User asks to "review my modified code", "review changes", "code review", or "review my CL"
- User requests "best practice recommendations", "cost-effectiveness analysis", or "code scoring"
- User provides a git diff, CL (changelist), PR, or specifies files/change scope

## Workflow

### 1. Determine Change Scope

- If the user hasn't specified: check `git status` / `git diff` / `git cl diff` or the currently open/selected files
- Identify the files and changes under review (additions, modifications, deletions)

### 2. Review Dimensions

Analyze the changes along the following dimensions and provide conclusions and recommendations:

| Dimension | Focus Areas |
|-----------|-------------|
| **Correctness** | Is the logic correct? Are edge cases and exceptions handled? Any obvious bugs? |
| **Readability** | Are naming, structure, and comments clear? Does it follow the Chromium style guide? |
| **Maintainability** | Is it easy to extend? Is there excessive coupling or duplicated code? |
| **Performance** | Any unnecessary computation? Are memory/request patterns reasonable? |
| **Security** | Input validation, sensitive data handling, IPC boundary checks, injection risks, etc. |
| **Memory Safety** | Use-after-free, dangling pointers, raw pointer misuse? Proper use of `base::raw_ref`, `base::SafeRef`, smart pointers where appropriate? |
| **Thread Safety** | Are shared resources properly guarded? Correct use of sequences, `base::Lock`, `SEQUENCE_CHECKER`? |
| **Platform Compatibility** | Does the change work across Windows, Mac, Linux, Android, iOS, Fuchsia, ChromeOS? Are platform-specific `#if` guards correct? |
| **Testing** | Are critical paths tested? Are unit tests / browser tests reasonable? |

### 3. Best Practice Recommendations

- Label each recommendation: **Must Fix** / **Should Fix** / **Optional Improvement**
- If a recommendation conflicts with project conventions (e.g., `.github/instructions/`, `OWNERS`, `PRESUBMIT.py`, `.clang-format`, Chromium style guide, existing patterns), defer to the project convention and explain
- Include a brief rationale and (where applicable) example code snippets

### 4. Cost-Effectiveness Analysis

Evaluate major change proposals for cost-effectiveness:

- **Benefits**: Maintainability, performance, readability, risk reduction, etc.
- **Costs**: Scope of changes, blast radius, regression risk, time estimate
- **Conclusion**: High value (prioritize) / Medium value (optional) / Low value (defer), with a brief explanation

### 5. Code Score

Use a 100-point scale with a grade and one-line summary:

| Score Range | Grade | Meaning |
|-------------|-------|---------|
| 90–100 | A Excellent | Ready to merge, only minor suggestions |
| 75–89 | B Good | Meets standards overall, with some improvements |
| 60–74 | C Acceptable | Functional, but recommended fixes/optimizations by priority |
| 40–59 | D Needs Improvement | Significant issues, recommend fixing before merging |
| 0–39 | E Failing | Critical issues, needs refactoring or rework |

Scoring weights: Correctness is highest priority, followed by Maintainability/Readability, then Performance and Security.

## Output Template

Structure the response as follows:

```markdown
## Modified Code Review Report

### 1. Change Overview
- Files involved and change types
- Summary of key changes (1–3 sentences)

### 2. Review Findings (by Dimension)
- Correctness: …
- Readability: …
- Maintainability: …
- Performance: …
- Security: …
- Memory Safety: …
- Thread Safety: …
- Platform Compatibility: …
- Testing: …

### 3. Best Practice Recommendations
- [Must Fix] …
- [Should Fix] …
- [Optional Improvement] …

### 4. Cost-Effectiveness Analysis
- Proposal/Recommendation 1: Benefits vs. Costs → Conclusion
- (Additional proposals as needed)

### 5. Code Score
- **Score**: XX / 100 (Grade: X)
- **Summary**: …
```

## Notes

- The review is based on the diff/files/context provided by the user; do not speculate about code not shown
- Stay consistent with the project's tech stack and existing style (C++, Mojo IPC, GN build system, Chromium coding style, etc.)
- Provide brief justifications for cost-effectiveness assessments and scores to aid user decision-making