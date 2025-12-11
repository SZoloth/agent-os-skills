---
name: dialectic-review
description: Adversarial code review using the coach-player pattern. Use a fresh-context external model (Gemini/Codex) as COACH to validate implementation against requirements. This skill should be used when completing significant features (>3 files or >200 lines), before merging complex PRs, or when the user says "dialectic review" or "validate against spec".
---

# Dialectic Review Skill

Structured adversarial code review using the coach-player pattern from Block's "Adversarial Cooperation in Code Synthesis" paper. Use a fresh-context external model as COACH to validate implementation against requirements.

## Trigger Conditions

Use this skill when:
- Completing a significant feature or refactor (>3 files or >200 lines)
- Before merging a complex PR
- User says "dialectic review", "coach review", or "validate against spec"
- You want to catch issues before human review
- Working on security-sensitive, performance-critical, or architectural changes

## The Pattern

```
┌─────────────────────────────────────────────────────────────┐
│  TASK.md (Requirements Contract)                            │
│  - Goal, constraints, file boundaries                       │
│  - Concrete acceptance criteria                             │
│  - How to test/verify                                       │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────┐    implement    ┌─────────────┐
│   PLAYER    │ ───────────────▶│    CODE     │
│ (Claude CC) │                 │   + TESTS   │
└─────────────┘                 └─────────────┘
                                      │
                                      ▼
                            ┌─────────────────┐
                            │  COACH REVIEW   │
                            │ (Gemini/Codex)  │
                            │ Fresh Context   │
                            └─────────────────┘
                                      │
                         ┌────────────┴────────────┐
                         ▼                         ▼
                    APPROVE                    REJECT
                   (proceed)              (specific issues)
                                               │
                                               ▼
                                        PLAYER fixes
                                        (max 2-3 loops)
```

## Step 1: Ensure TASK.md Exists

Before requesting dialectic review, there should be a requirements doc. If none exists, create one:

```markdown
# TASK.md

## Goal
[One sentence: what are we trying to accomplish?]

## Constraints
- [Technical constraints: language, framework, etc.]
- [Business constraints: timeline, compatibility, etc.]
- [Quality constraints: test coverage, performance, etc.]

## File Boundaries
- [Which files should be touched]
- [Which files should NOT be touched]

## Acceptance Criteria
- [ ] [Specific, testable criterion 1]
- [ ] [Specific, testable criterion 2]
- [ ] [Specific, testable criterion 3]

## How to Verify
[Commands to run, what success looks like]
```

## Step 2: Gather Review Context

Collect the materials the COACH needs:

```bash
# Get the diff (staged or recent commits)
git diff --staged > /tmp/review-diff.txt
# OR for recent commits:
git diff HEAD~3..HEAD > /tmp/review-diff.txt

# Get test results
npm test 2>&1 > /tmp/test-output.txt || true
# OR for Python:
pytest 2>&1 > /tmp/test-output.txt || true

# Get the requirements
cat TASK.md > /tmp/task-spec.txt
```

## Step 3: Execute Coach Review

Send to an external model with fresh context. Use Gemini or Codex as COACH:

### Gemini as COACH

```bash
COACH_PROMPT="You are a COACH agent performing adversarial review of code implementation.

## Your Role
- Validate implementation STRICTLY against the requirements
- Be skeptical - the PLAYER may claim success falsely
- Focus on: correctness, completeness, edge cases, security
- DO NOT suggest style improvements unless they affect correctness

## Requirements Spec
$(cat /tmp/task-spec.txt)

## Implementation Diff
$(cat /tmp/review-diff.txt)

## Test Results
$(cat /tmp/test-output.txt)

## Your Task
1. Check each acceptance criterion - PASS or FAIL with evidence
2. List any BLOCKING issues (must fix before approval)
3. List any WARNINGS (should consider but not blocking)
4. Final verdict: APPROVE or REJECT

If REJECT, be specific about what needs to change."

gemini "$COACH_PROMPT" -o text
```

### Codex as COACH

```bash
COACH_PROMPT="[same as above]"
codex exec "$COACH_PROMPT"
```

## Step 4: Process Coach Feedback

If APPROVED:
- Proceed with merge/commit
- Document any warnings for future consideration

If REJECTED:
- Address the specific blocking issues
- Re-run tests
- Request another coach review (max 2-3 loops)
- If stuck after 3 loops, escalate to human review

## When to Use Which Coach

| Situation | Recommended Coach | Rationale |
|-----------|-------------------|-----------|
| Routine feature | Fresh Claude session | Cheap, fast, catches obvious issues |
| Security-sensitive | Codex (GPT-5.1) | Different training, different blind spots |
| Performance-critical | Gemini | Good at algorithmic analysis |
| Architectural changes | Both (parallel) | Maximum coverage |

## Lightweight Alternative: Self-Critique

For smaller changes, skip external coach and use self-critique pattern:

```
Before finalizing this implementation, critique it as if you were a separate reviewer:
1. What could go wrong?
2. What edge cases might we have missed?
3. Does this fully satisfy the requirements in TASK.md?
4. Rate confidence: LOW / MEDIUM / HIGH

If confidence is not HIGH, list what would raise it.
```

This gets ~60% of the benefit with ~1% of the complexity.

## Example: Full Dialectic Review Flow

```bash
# 1. User completes feature
# 2. Claude (PLAYER) confirms tests pass

# 3. Gather context
git diff HEAD~2..HEAD > /tmp/review-diff.txt
cat TASK.md > /tmp/task-spec.txt
npm test 2>&1 > /tmp/test-output.txt

# 4. Coach review via Gemini
COACH_PROMPT="You are a COACH agent...
[full prompt with embedded files]"

echo "=== COACH REVIEW (Gemini) ==="
gemini "$COACH_PROMPT" -o text

# 5. If REJECT, PLAYER addresses issues
# 6. Loop max 2-3 times
# 7. If still failing, escalate to human
```

## Integration with Council Skill

These skills complement each other:

1. **Council** (start of task): "What approach should we take?"
2. **Dialectic** (end of task): "Did we implement it correctly?"

You can also use Council during dialectic if stuck:
- Coach rejects repeatedly
- You're unsure if the spec itself is wrong
- Query council: "Coach says X is wrong, but we think Y. Who's right?"

## Notes

- **Spec is everything**: A vague TASK.md = useless coach review
- **Turn limits prevent thrash**: Max 3 coach loops, then human decides
- **Fresh context is key**: The coach should NOT see the conversation history
- **Trust but verify**: Even after APPROVE, run your own sanity check
