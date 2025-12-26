# Agent OS Skills

A collection of Claude Code skills for multi-agent orchestration and skill development.

## Philosophy

> "Stop thinking in tasks. Start thinking in mandates."

This package implements an "Agentic OS" approach where multiple AI models (Claude, GPT, Gemini) work together as a coordinated system. Instead of micromanaging individual tasks, you give agents big mandates and let them run.

## Included Skills

### Council
Query multiple AI assistants (Gemini, Codex, Amp) in parallel to get diverse perspectives when:
- You're stuck and need fresh viewpoints
- Brainstorming multiple approaches
- Validating or challenging decisions

### Agentic OS
The full orchestration framework for multi-agent workflows:
- Phase 0: Check institutional memory (CASS)
- Phase 1: Strategic planning (GPT-5.1)
- Phase 2: Council review of plan
- Phase 3: Convert to task graph (Beads)
- Phase 4: Agent swarm execution
- Phase 5: Dialectic validation
- Phase 6: Learning loop (Diary)

### Dialectic Review
Adversarial code review using the coach-player pattern. Use a fresh-context external model to validate your implementation against requirements before merging.

### Skill Creator
Infrastructure for building and packaging new skills:
- `init_skill.py` - Generate new skill templates
- `package_skill.py` - Package skills for distribution
- `quick_validate.py` - Validate skill structure

## Installation

Add as a git submodule to your project:

```bash
git submodule add https://github.com/YOUR_USERNAME/agent-os-skills.git .claude/agent-os-skills
git commit -m "Add agent-os-skills submodule"
```

Then create symlinks for Claude to discover the skills:

```bash
cd .claude/skills
ln -s ../agent-os-skills/skills/council council
ln -s ../agent-os-skills/skills/skill-creator skill-creator
```

Or add to your `CLAUDE.md`:
```markdown
## Agent OS Skills
Skills available at `.claude/agent-os-skills/skills/`
```

## Updating

To update to the latest version:

```bash
git submodule update --remote .claude/agent-os-skills
git add .claude/agent-os-skills
git commit -m "Update agent-os-skills"
```

## Quick Start

**See [QUICK_REFERENCE.md](QUICK_REFERENCE.md) for a one-page guide on when to use which skill.**

### Common Usage Patterns

**Stuck on a decision?**
```
"Query the council about whether we should use Redis or Postgres for this"
```

**Building a multi-day feature?**
```
"Use agentic-os to build a real-time notification system"
```

**Before merging critical code?**
```
"Run dialectic review on this implementation"
```

### Create a New Skill
```bash
python .claude/agent-os-skills/skills/skill-creator/scripts/init_skill.py my-skill-name --path .claude/skills
```

Then validate and package:
```bash
python .claude/agent-os-skills/skills/skill-creator/scripts/quick_validate.py .claude/skills/my-skill-name
python .claude/agent-os-skills/skills/skill-creator/scripts/package_skill.py .claude/skills/my-skill-name
```

## Requirements

For full Council functionality, you need CLI access to:
- `gemini` - Google Gemini CLI
- `codex` - OpenAI Codex CLI
- `amp` - Sourcegraph Amp CLI (optional)

The skills work with reduced functionality if only some CLIs are available.

## License

MIT License - see LICENSE file.
