# Submodule Setup Guide

This guide explains how to add `agent-os-skills` to your project as a git submodule.

## Adding the Submodule

### Option 1: Standard Location (Recommended)

Add the submodule to `.claude/agent-os-skills`:

```bash
cd your-project
git submodule add https://github.com/YOUR_USERNAME/agent-os-skills.git .claude/agent-os-skills
git commit -m "Add agent-os-skills submodule"
```

### Option 2: Direct in Skills Directory

Add directly to `.claude/skills/agent-os`:

```bash
git submodule add https://github.com/YOUR_USERNAME/agent-os-skills.git .claude/skills/agent-os
git commit -m "Add agent-os-skills submodule"
```

## Making Skills Discoverable

Claude discovers skills by scanning `.claude/skills/*/SKILL.md`. Choose one method:

### Method A: Symlinks (Recommended)

Create symlinks from the standard skills location to the submodule:

```bash
cd .claude/skills
ln -s ../agent-os-skills/skills/council council
ln -s ../agent-os-skills/skills/skill-creator skill-creator
```

Add to `.gitignore` if you don't want to track the symlinks:
```
.claude/skills/council
.claude/skills/skill-creator
```

### Method B: CLAUDE.md Reference

Add a note to your project's `CLAUDE.md`:

```markdown
## Agent OS Skills

Additional skills are available at `.claude/agent-os-skills/skills/`:
- council/ - Multi-agent orchestration
- skill-creator/ - Skill development tools

Invoke these skills via their trigger conditions or by reading the SKILL.md files.
```

### Method C: Post-Clone Hook

Create a setup script that runs after cloning:

```bash
#!/bin/bash
# setup-skills.sh
git submodule update --init --recursive

cd .claude/skills
ln -sf ../agent-os-skills/skills/council council
ln -sf ../agent-os-skills/skills/skill-creator skill-creator
```

## Cloning a Project with Submodules

When cloning a project that uses this submodule:

```bash
# Option 1: Clone with submodules
git clone --recurse-submodules https://github.com/user/project.git

# Option 2: Initialize submodules after clone
git clone https://github.com/user/project.git
cd project
git submodule update --init --recursive
```

## Updating the Submodule

To update to the latest version:

```bash
# Update to latest commit
git submodule update --remote .claude/agent-os-skills

# Commit the update
git add .claude/agent-os-skills
git commit -m "Update agent-os-skills to latest"
```

To update to a specific version/tag:

```bash
cd .claude/agent-os-skills
git fetch
git checkout v1.0.0  # or specific commit
cd ../..
git add .claude/agent-os-skills
git commit -m "Update agent-os-skills to v1.0.0"
```

## Removing the Submodule

If you need to remove the submodule:

```bash
# Remove submodule entry from .gitmodules
git submodule deinit -f .claude/agent-os-skills

# Remove from .git/config
git rm -f .claude/agent-os-skills

# Remove the actual directory
rm -rf .git/modules/.claude/agent-os-skills

# Commit the removal
git commit -m "Remove agent-os-skills submodule"
```

## Troubleshooting

### Submodule appears empty after clone

Run:
```bash
git submodule update --init --recursive
```

### Changes in submodule not tracked

Submodule changes are tracked separately. To update the parent repo's reference:
```bash
git add .claude/agent-os-skills
git commit -m "Update submodule reference"
```

### Detached HEAD in submodule

This is normal. Submodules checkout specific commits, not branches. To work on the submodule:
```bash
cd .claude/agent-os-skills
git checkout main
# make changes
git push
cd ../..
git add .claude/agent-os-skills
git commit -m "Update submodule"
```
