# Agent OS Skills - Quick Reference

One-page guide for when to use which skill.

## Skill Triggers at a Glance

### 🤝 Council
**When:** You need 2+ perspectives on a decision
**Phrases that trigger it:**
- "Query the council about..."
- "Ask the council whether we should..."
- "Get council feedback on..."
- "Stuck on a decision, need fresh viewpoints"

**What happens:** Queries Gemini, Codex, and Amp in parallel. Works with any subset.

**Result:** 3-perspective analysis with common themes, unique insights, and synthesis.

**Example:** "Query the council about whether we should use Postgres or MongoDB for this"

---

### 🏗️ Agentic OS
**When:** Project scope > 1 day, multiple systems involved
**Phrases that trigger it:**
- "Let's run full orchestration on..."
- "Use the agentic-os for..."
- "Full agent swarm on..."
- "Execute the 6-phase workflow"

**What happens:** Phase 0→1→2→3→4→5→6 (memory → plan → council → beads → execute → validate → learn)

**Result:** Completed feature/system with validation and learnings captured.

**Minimum viable version:** Just steps 1-4-5 (plan → execute → validate)

**Example:** "Use agentic-os to build a real-time notification system"

---

### 🤖 Dialectic Review
**When:** Before merging significant changes
**Phrases that trigger it:**
- "Run dialectic review on..."
- "Validate this implementation against..."
- "Coach review this PR..."
- "Adversarial review before merge"

**What happens:** Gemini acts as external coach, validates against original requirements.

**Result:** Approval or specific issues to fix.

**Example:** "Run dialectic review on the auth system before we deploy"

---

### 🛠️ Skill Creator
**When:** Creating new reusable capabilities
**Commands:**
```bash
# Initialize a new skill
python skills/skill-creator/scripts/init_skill.py my-skill-name --path .claude/skills

# Validate skill structure
python skills/skill-creator/scripts/quick_validate.py .claude/skills/my-skill-name

# Package for distribution
python skills/skill-creator/scripts/package_skill.py my-skill-name
```

**Result:** Structured, validated skill ready to use or share.

---

## Decision Tree

```
Do you need multiple perspectives?
├─ YES: Use Council
└─ NO: Go to next question

Is this > 1 day of work with multiple systems?
├─ YES: Use Agentic OS
└─ NO: Go to next question

Are you ready to merge?
├─ YES: Use Dialectic Review
└─ NO: Continue implementing
```

---

## Quick Workflow Templates

### 30-Minute Decision
1. Prep context
2. Query the Council
3. Synthesize responses
4. Decide

### Multi-Day Feature
1. Check CASS for similar work
2. Run Agentic OS (full 6 phases)
3. Document learnings

### Code Before Shipping
1. Implement feature
2. Run Dialectic Review
3. Fix issues
4. Merge

---

## Setup Check

Run this to ensure you're ready:

```bash
# Check which council tools are available
command -v gemini &>/dev/null && echo "✓ Gemini" || echo "✗ Gemini"
command -v codex &>/dev/null && echo "✓ Codex" || echo "✗ Codex"
command -v amp &>/dev/null && echo "✓ Amp" || echo "✗ Amp"

# Check other tools
command -v git &>/dev/null && echo "✓ Git" || echo "✗ Git"
ls -d .claude/skills/council &>/dev/null && echo "✓ Skills installed" || echo "✗ Skills not found"
```

If you only have 1 council tool: Still use Council (works with any combo)
If you have 0 council tools: Install at least Gemini (`pip install google-generativeai`)

---

## Anti-Patterns

❌ Using Council for every decision (overkill for small choices)
❌ Running Agentic OS for small bug fixes (overhead not justified)
❌ Skipping Dialectic Review on critical features (risk of shipped bugs)
❌ Not capturing learnings after completing a mandate (loses institutional knowledge)

---

## More Details

- **Council** → `skills/council/SKILL.md`
- **Agentic OS** → `skills/agentic-os/SKILL.md`
- **Dialectic Review** → `skills/dialectic-review/SKILL.md`
- **Skill Creator** → `skills/skill-creator/SKILL.md`
