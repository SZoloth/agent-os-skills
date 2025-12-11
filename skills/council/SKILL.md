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

### Step 2: Execute Parallel Queries

Run all three CLI tools in parallel using Bash. Each query should include the same context but request that AI's unique perspective.

```bash
# Template - run these in parallel
gemini "CONTEXT_AND_QUESTION" -o text 2>&1 &
codex exec "CONTEXT_AND_QUESTION" 2>&1 &
amp -x "CONTEXT_AND_QUESTION" --no-ide 2>&1 &
wait
```

### Step 3: Query Format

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

### Step 4: Synthesize Responses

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

## Notes

- **Amp connectivity**: Amp may have network timeouts or credit issues. If it fails, continue with Gemini + Codex (two perspectives is still valuable)
- **macOS timeout**: The `timeout` command isn't available on macOS by default. Run queries in background with `&` and `wait`, or install coreutils (`brew install coreutils`) for `gtimeout`
- **Tool access**: These CLIs may try to use tools; use `--no-ide` for Amp, Codex exec is already sandboxed
- **Cost awareness**: Each query uses API credits for those services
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
