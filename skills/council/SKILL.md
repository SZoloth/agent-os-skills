---
name: council
description: Query multiple AI assistants (Gemini, Codex, Amp) in parallel to get diverse perspectives when stuck, brainstorming, or validating decisions. This skill should be used when the user says "query the council", "ask the council", or needs fresh viewpoints from different AI models.
---

# Council Skill

Query multiple AI assistants (Gemini, Codex, Amp) in parallel to get diverse perspectives, recommendations, and questions when stuck or brainstorming.

## Trigger Conditions

Use this skill when:
- User says "query the council", "ask the council", or "council"
- We're stuck on a problem and need fresh perspectives
- User wants multiple viewpoints on an approach
- Brainstorming and want diverse ideas
- Need to validate or challenge a decision

## How to Query the Council

### Step 1: Prepare the Context

Before querying, assemble:
1. **The core question** - What specifically do we need input on?
2. **Relevant context** - Key constraints, goals, what we've tried
3. **What kind of input we want** - Recommendations? Questions? Alternative approaches?

### Step 2: Check Available Tools

Before querying, verify which CLIs are available:

```bash
# Check which tools are installed
TOOLS=()
command -v gemini &>/dev/null && TOOLS+=("gemini")
command -v codex &>/dev/null && TOOLS+=("codex")
command -v amp &>/dev/null && TOOLS+=("amp")

if [ ${#TOOLS[@]} -eq 0 ]; then
  echo "❌ No council tools available (gemini, codex, amp)"
  exit 1
fi

echo "✓ Available: ${TOOLS[*]}"
```

### Step 3: Execute Parallel Queries with Fallback

Run available CLI tools in parallel. Each query should include the same context but request that AI's unique perspective.

```bash
# Template with error handling and fallback
declare -A RESPONSES

# Run available tools in parallel with timeout
for tool in "${TOOLS[@]}"; do
  (
    case "$tool" in
      gemini)
        timeout 30 gemini "CONTEXT_AND_QUESTION" -o text 2>&1 | head -c 5000
        ;;
      codex)
        timeout 30 codex exec "CONTEXT_AND_QUESTION" 2>&1 | head -c 5000
        ;;
      amp)
        timeout 30 amp -x "CONTEXT_AND_QUESTION" --no-ide 2>&1 | head -c 5000
        ;;
    esac
  ) > "/tmp/council_${tool}_output.txt" 2>&1 &
done
wait

# Collect responses (skip failed ones)
for tool in "${TOOLS[@]}"; do
  if [ -s "/tmp/council_${tool}_output.txt" ]; then
    RESPONSES[$tool]=$(cat "/tmp/council_${tool}_output.txt")
  else
    RESPONSES[$tool]="[No response or timeout]"
  fi
done
```

### Step 4: Query Format

Structure each query like this:

```
You are one member of a "council of AIs" being consulted for a second opinion.

## Context
[Describe the situation, constraints, what we're trying to achieve]

## What We've Considered
[Current thinking, approaches tried or discussed]

## Question for You
[Specific question we need your perspective on]

Please provide:
1. Your unique perspective or recommendation
2. Questions we should be asking that we haven't
3. Potential blind spots or risks in current thinking
4. Alternative approaches worth considering

Be concise but thorough. Focus on actionable insights.
```

### Step 5: Synthesize Responses

After collecting all responses:
1. Identify **common themes** across all three
2. Note **unique insights** each one brought
3. Highlight **contradictions** worth exploring
4. Summarize **actionable recommendations**

## Example Usage

When user says "let's query the council about our auth approach":

```bash
CONTEXT="You are one member of a council of AIs being consulted for a second opinion.

## Context
We're building a SaaS app and deciding on authentication strategy.
Current stack: Next.js 15, PostgreSQL, deployed on Vercel.
Team size: 2 developers, launching in 6 weeks.

## What We've Considered
1. NextAuth.js with credentials + OAuth
2. Clerk (managed auth)
3. Supabase Auth

## Question
Which approach would you recommend and why? What are we not thinking about?"

# Run in parallel
(echo "=== GEMINI ===" && gemini "$CONTEXT" -o text 2>&1) &
(echo "=== CODEX ===" && codex exec "$CONTEXT" 2>&1) &
(echo "=== AMP ===" && amp -x "$CONTEXT" --no-ide 2>&1) &
wait
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "No council tools available" | Install at least one: `brew install gemini` or `pip install google-generativeai` |
| Tool times out | Increase timeout value in script (default: 30s) or reduce query complexity |
| Only 1-2 perspectives available | Still valuable! Council works with any subset of tools |
| Output too long | Script truncates at 5000 chars per tool; increase if needed |
| Failed tool doesn't block execution | Script marks as "[No response or timeout]" and continues |

## Technical Details

- **Tool Availability**: Script auto-detects which CLIs are installed and queries only available tools
- **Timeout Protection**: Each query has 30-second timeout to prevent hangs
- **Parallel Execution**: All queries run simultaneously for speed
- **Response Truncation**: Long responses limited to 5000 chars per tool (adjust in script if needed)
- **macOS Note**: Use built-in `timeout` command (available macOS 10.15+) or `brew install coreutils` for `gtimeout`
- **Cost Awareness**: Each query uses API credits for those services
- **Models/Providers** (as of Dec 2025):
  - Gemini CLI: Google (Gemini 2.5 Pro)
  - Codex CLI: OpenAI (GPT-5.1)
  - Amp CLI: Sourcegraph/Amp Inc. (uses Claude Opus 4.5 by default)

## Output Format

Present synthesized results like:

```
## Council Responses

### Common Themes
- [What multiple AIs agreed on]

### Gemini's Take
[Key points]

### Codex's Take
[Key points]

### Amp's Take
[Key points]

### Synthesis
[Your integrated recommendation based on all input]

### Questions Raised
- [New questions worth considering]
```
