---
name: agentic-os
description: Orchestrate multiple AI agents (Claude, Codex, Gemini) into a unified system for ambitious projects. This skill should be used when project scope exceeds 1 day of work, involves multiple systems, or when the user wants to leverage multi-agent swarm execution with planning, validation, and learning loops.
---

# Agentic OS: Orchestrated Multi-Agent System

> "You should be giving them big mandates to dream up and implement big ideas, and giving them all the tools they need to be successful without relying on you."

This skill orchestrates your full agent arsenal into a unified system for tackling ambitious projects autonomously.

## The Philosophy

**Stop thinking in tasks. Start thinking in mandates.**

| Old Way (Leaving 99% on table) | New Way (Full leverage) |
|-------------------------------|------------------------|
| "Fix this bug" | "Build the entire feature" |
| "Write this function" | "Architect and implement the system" |
| "Review my code" | "Design, implement, test, and validate" |
| Micromanage every step | Set objective, provide tools, let them run |

## Your Arsenal

| Tool | Role in Swarm |
|------|---------------|
| **Claude Code (Opus 4.5)** | Primary PLAYER - implementation, execution |
| **Codex CLI (GPT-5.1)** | Strategic planning, alternative approaches |
| **Gemini CLI (Gemini 3)** | Analysis, critique, algorithmic thinking |
| **Amp CLI** | Additional Claude perspective with different tooling |
| **CASS** | Institutional memory - "Have we solved this before?" |
| **Beads** | Task graph - dependencies, prioritization |
| **Diary** | Learning loops - patterns, insights |
| **Agent Mail** | Coordination layer (when running parallel agents) |
| **Council** | Diverse perspectives at decision points |
| **Dialectic** | Adversarial validation before completion |

## The Full Workflow

The 6-phase orchestration. Do all 6 or just 1-4-5 for 80% of the benefit.

### Phase 0: Check Memory (CASS)

Before anything, search institutional memory:

```bash
# Via CASS skill
cass search "similar project keywords"
```

Questions to answer:
- Have we built something like this before?
- What approaches worked? What failed?
- Are there reusable patterns or code?

### Phase 1: Strategic Planning (GPT-5.1)

Use Codex to generate a comprehensive, granular plan. Takes 2-5 minutes.

**Goal:** Transform mandate into executable task graph.

```bash
MANDATE="[Your big mandate here - be ambitious]"

PLANNING_PROMPT="You are a strategic technical planner. Create a COMPREHENSIVE, GRANULAR implementation plan.

## Mandate
$MANDATE

## Planning Requirements
1. Break into discrete, parallelizable work streams
2. Identify dependencies between tasks
3. Specify acceptance criteria for each task
4. Estimate complexity (S/M/L/XL)
5. Identify risks and mitigations
6. Suggest which tasks could run in parallel
7. Define the 'Definition of Done' for the whole mandate

## Output Format
Return a structured plan with:
- Executive summary
- Architecture overview
- Task breakdown (as Beads-compatible format)
- Dependency graph
- Risk register
- Success criteria

Be EXHAUSTIVE. Planning is everything."

codex exec "$PLANNING_PROMPT" > plan.md
cat plan.md
```

**Output:** `plan.md` with full architecture and task breakdown

### Phase 2: Council Review of Plan

Get diverse perspectives on the plan. Takes 1-3 minutes.

**Goal:** Catch gaps, risks, and blind spots before execution.

```bash
COUNCIL_PROMPT="Review this implementation plan.
What's missing? What could go wrong? What would you do differently?

$(cat plan.md)"

# Use Council skill - auto-detects available tools
gemini "$COUNCIL_PROMPT" -o text > /tmp/gemini_review.txt 2>&1 &
codex exec "$COUNCIL_PROMPT" > /tmp/codex_review.txt 2>&1 &
wait

echo "=== Gemini Review ==="
cat /tmp/gemini_review.txt
echo -e "\n=== Codex Review ==="
cat /tmp/codex_review.txt
```

**Decision Point:** Accept plan, or iterate with Council input? 
- If major issues → revise plan, review again
- If minor notes → proceed to Phase 3
- If approved → Phase 3 immediately

**Output:** Validated plan ready for execution

### Phase 3: Convert to Beads

Transform the plan into tracked tasks. Takes 10-30 minutes depending on complexity.

**Goal:** Create executable task graph with dependencies and priorities.

```bash
# Parse plan.md and create Beads tasks
# Each task should have:
# - Clear acceptance criteria (from plan)
# - Dependencies marked (from dependency graph)
# - Assigned agent (Claude, Codex, Gemini, or Amp)
# - Priority score (calculated from dependencies)
# - Estimated complexity (S/M/L/XL from plan)

# Manual: Use Beads UI to create tasks from plan.md
# Or programmatic: Parse plan.md and generate task graph JSON
```

**Output:** Beads graph with all tasks, dependencies, and assignments ready for execution

### Phase 4: Agent Swarm Execution

Two execution modes. Choose based on complexity.

#### Option A: Sequential (Simpler, Recommended for First-Time)

One agent at a time. Includes validation checkpoints.

**Flow:**
1. Claude Code picks task from Beads
2. Implements task to acceptance criteria
3. Commits to git
4. Marks complete in Beads
5. Repeat for next highest-priority task
6. After 3-4 major tasks → Dialectic checkpoint (Phase 5 early)

**When to use:** < 10 tasks, < 2 days, single developer

**Validation at checkpoints:**
```bash
# After each major task
git diff main..feature-branch > /tmp/task_changes.diff

REVIEW_PROMPT="Validate this task implementation against acceptance criteria.
Criteria: [paste from Beads task]
Changes: $(cat /tmp/task_changes.diff)
Any issues?"

gemini "$REVIEW_PROMPT" -o text
```

#### Option B: Parallel Swarm (Advanced, With Agent Mail)

Multiple agents working simultaneously on independent tasks.

**Architecture:**
```
┌─────────────────────────────────────────────────────────┐
│                    AGENT MAIL HUB                       │
│         (coordination, file reservations)               │
└─────────────────────────────────────────────────────────┘
     │           │           │           │           │
     ▼           ▼           ▼           ▼           ▼
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│Claude 1 │ │Claude 2 │ │Codex 1  │ │Codex 2  │ │Gemini 1 │
│(feature │ │(feature │ │(API     │ │(tests)  │ │(docs)   │
│   A)    │ │   B)    │ │ layer)  │ │         │ │         │
└─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘
```

**Agent workflow:**
1. Check Agent Mail for task assignments
2. Reserve files it will modify (prevents conflicts)
3. Implement task to acceptance criteria
4. Push changes and post completion to mail
5. Release file reservations
6. Pick up next unassigned task from Beads priority queue
7. Repeat until all tasks complete

**When to use:** > 10 tasks, > 2 days, multiple agents available, low file contention

**Message format for Agent Mail:**
```json
{
  "type": "task_assignment",
  "task_id": "beads_123",
  "assigned_to": "claude_code_01",
  "priority": 5,
  "criteria": "[acceptance criteria from Beads]"
}
```

**When tasks complete:**
```json
{
  "type": "task_complete",
  "task_id": "beads_123",
  "agent": "claude_code_01",
  "branch": "feature/task-123",
  "status": "done",
  "notes": "[any handoff notes]"
}
```

**When releasing file reservations:**
```json
{
  "type": "release_files",
  "agent": "claude_code_01",
  "files": ["src/api/routes.ts", "tests/api.test.ts"],
  "completed": true
}
```

### Phase 5: Dialectic Validation

Run adversarial review before declaring victory. Takes 5-15 minutes.

**Goal:** Catch anything missed. Get strict feedback before merge.

```bash
# Gather all changes since main
git diff main..feature-branch > /tmp/all-changes.diff

# Collect test results
npm test > /tmp/test-results.txt 2>&1 || true
npm run lint >> /tmp/test-results.txt 2>&1 || true

# Full dialectic review
COACH_PROMPT="You are a strict technical coach validating a completed mandate.

## Original Mandate
$(cat mandate.md)

## Implementation Plan
$(cat plan.md)

## All Changes Made
$(cat /tmp/all-changes.diff | head -c 10000)  # First 10k chars

## Test & Lint Results
$(cat /tmp/test-results.txt)

## Validation Requirements
1. Was EVERY requirement from the mandate implemented?
2. Do the changes match the approved plan?
3. Are there any architectural violations?
4. What could break in production?
5. Missing edge cases or tests?
6. Documentation complete?

Respond with:
- APPROVE (if ready to merge)
- REVISE (with specific issues to fix)
- REJECT (if fundamental problems)"

gemini "$COACH_PROMPT" -o text > /tmp/dialectic_review.txt
cat /tmp/dialectic_review.txt
```

**If APPROVE:** Proceed to Phase 6 (Learning)
**If REVISE:** Fix issues and run Phase 5 again
**If REJECT:** Major rework needed; iterate with agent on failures

### Phase 6: Learning Loop (Diary)

After completion, capture learnings. Takes 10-20 minutes.

**Goal:** Document patterns, decisions, and process improvements for next time.

```markdown
# Session Diary: [Mandate Name]
**Date:** 2025-12-18  
**Duration:** X hours  
**Status:** COMPLETE

## What We Built
[1-2 sentence summary of what was shipped]

## Original Mandate
[Copy the original mandate statement]

## What Worked Well ✓
- [Specific pattern, tool, or process that succeeded]
  - Why: [brief explanation]
  - Reuse for: [future situations]
- [Another success]

## What Didn't Work ✗
- [Approach that failed or took longer than expected]
  - Why: [root cause]
  - Don't repeat for: [future contexts]
- [Another failure]

## Process Insights
- Planning time vs execution time ratio: [what we learned]
- Best tool combination: [which agents worked well together]
- Bottlenecks encountered: [coordination issues, tool timeouts, etc.]

## For Next Time
- [Process improvement to try]
- [Tool or workflow to add]
- [Risk to watch out for]

## CASS Keywords
[Search terms to find this session: mandate-type, tech-stack, problems-solved]

## Metrics
- Total time: X hours
- Phases completed: [0-6]
- Agents involved: [list]
- Lines of code: X
- Tests added: X
- Iterations needed: X
```

**Store in:** `diary/mandate-name-YYYYMMDD.md`

## Trigger Conditions

Use this orchestrated approach when:
- Project scope > 1 day of work
- Multiple features or systems involved
- You want to "set it and forget it"
- The mandate is clear but implementation is complex
- You're willing to trust the agents with autonomy

## Anti-Patterns to Avoid

❌ **Micromanaging**: Checking every 5 minutes, reviewing every line
❌ **Small thinking**: Giving tasks instead of mandates
❌ **Single agent**: Not leveraging the swarm
❌ **No planning**: Jumping straight to implementation
❌ **No memory**: Not checking CASS first
❌ **No validation**: Skipping dialectic review
❌ **No learning**: Not writing diary entries

## Quick Start: Minimum Viable Swarm

If full orchestration feels heavy, start with this:

1. **Plan** (Codex): `codex exec "Create detailed plan for: [mandate]"`
2. **Review** (Council): Query Gemini + Codex on the plan
3. **Execute** (Claude): Implement with Claude Code
4. **Validate** (Dialectic): Gemini reviews against plan
5. **Learn** (Diary): Record what worked

This gets you 80% of the benefit with 20% of the complexity.

## Integration Commands

```bash
# Check memory before starting
cass search "[project keywords]"

# Generate plan
codex exec "Create comprehensive plan for: $MANDATE" > plan.md

# Query council on plan
gemini "Review this plan: $(cat plan.md)" -o text

# After implementation, dialectic review
gemini "Validate implementation against: $(cat plan.md)" -o text

# Record learnings (invoke diary skill)
# /diary
```

## The Mindset Shift

> "If you insist on thinking of these models as toys, or untrustworthy tools that can only be given trivial tasks... you're going to be leaving 99% of your potential productivity on the table."

Trust the swarm. Give big mandates. Let them run.
