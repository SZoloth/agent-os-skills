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

Use Codex to generate a comprehensive, granular plan:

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
```

### Phase 2: Council Review of Plan

Before executing, get diverse perspectives on the plan:

```bash
COUNCIL_PROMPT="Review this implementation plan.
What's missing? What could go wrong? What would you do differently?

$(cat plan.md)"

# Run in parallel
gemini "$COUNCIL_PROMPT" -o text &
codex exec "$COUNCIL_PROMPT" &
wait
```

Iterate on the plan until Council approves.

### Phase 3: Convert to Beads

Transform the plan into tracked tasks:

```bash
# Use Beads viewer skill to create tasks
# Each task should have:
# - Clear acceptance criteria
# - Dependencies marked
# - Assigned agent (or pool)
# - Priority score
```

### Phase 4: Agent Swarm Execution

#### Option A: Sequential (Simpler)

One agent at a time, using Council/Dialectic at key points:

```
Claude Code → implements task 1
    ↓
Dialectic review (Gemini as Coach)
    ↓
Claude Code → implements task 2
    ↓
[repeat until done]
```

#### Option B: Parallel Swarm (With Agent Mail)

Multiple agents working simultaneously:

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

Each agent:
1. Checks Agent Mail for assignments
2. Reserves files it will modify
3. Implements its task
4. Posts completion to mail
5. Releases reservations
6. Picks up next task from Beads priority queue

### Phase 5: Dialectic Validation

Before declaring victory, run adversarial review:

```bash
# Gather all changes
git diff main..feature-branch > /tmp/all-changes.diff

# Full dialectic review
COACH_PROMPT="You are validating a completed mandate.

## Original Mandate
$(cat mandate.md)

## Implementation Plan
$(cat plan.md)

## All Changes
$(cat /tmp/all-changes.diff)

## Test Results
$(npm test 2>&1)

Validate STRICTLY against the original mandate and plan.
- What was promised vs delivered?
- What's missing?
- What could break?
- APPROVE or REJECT with specific issues."

gemini "$COACH_PROMPT" -o text
```

### Phase 6: Learning Loop (Diary)

After completion, capture learnings:

```markdown
# Session Diary: [Mandate Name]

## What We Built
[Summary]

## What Worked
- [Pattern that succeeded]
- [Tool combination that was effective]

## What Didn't Work
- [Approach that failed]
- [Why it failed]

## For Next Time
- [Insight to remember]
- [Process improvement]

## CASS Keywords
[Terms to help find this session later]
```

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
