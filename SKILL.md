---
name: ask-coworker
description: Ask a different LLM for a fresh perspective when stuck or looping
argument-hint: "[question or 'help me with...']"
---

# Ask a Co-Worker

Get a fresh perspective from a different AI model when you're stuck, looping, or want to validate an approach. Sometimes all it takes is a different way of looking at the problem.

## When to Use This Skill

### Auto-invoke (Claude should proactively use this when):
- You've attempted the **same approach 3+ times** and it keeps failing
- You're going in circles — reverting changes, re-trying the same fix
- An error message is opaque and your debugging isn't converging
- You need a fundamentally **different architectural perspective**
- You've exhausted your ideas and are about to tell the user "I'm stuck"

### Manual invoke (user triggers with `/ask-coworker`):
- User explicitly wants a second opinion
- User wants to compare approaches across models
- Brainstorming — getting multiple angles on a design decision

## Available Co-Workers

| Model | Alias | Best For | Cost |
|-------|-------|----------|------|
| `gpt-4o` | `4o` | General coding, debugging, architecture | $$ |
| `gpt-4.1` | `4.1` | Complex reasoning, code generation | $$ |
| `gpt-4o-mini` | `4o-mini` | Quick questions, simple lookups | $ |
| `gemini-2.0-flash` | — | Fast responses, broad knowledge | $ |
| `gemini-2.5-pro-preview-05-06` | — | Deep reasoning, complex analysis | $$ |

## How to Ask

### The LLM Command

```bash
LLM_CMD="/c/Users/robert/AppData/Roaming/Python/Python314/Scripts/llm.exe"
```

### Basic query (default: gpt-4o-mini)
```bash
"$LLM_CMD" "Your question here"
```

### Pick a specific model
```bash
"$LLM_CMD" -m gpt-4o "Your question here"
"$LLM_CMD" -m gemini-2.0-flash "Your question here"
```

### With a system prompt for context
```bash
"$LLM_CMD" -m gpt-4o -s "You are a senior backend engineer reviewing Node.js/TypeScript code" "Your question here"
```

## Rules for Asking Good Questions

### DO:
1. **Include the error message** — paste the exact error, not a summary
2. **Include the relevant code snippet** — 10-30 lines of context, not entire files
3. **State what you've tried** — "I tried X and Y, both failed because Z"
4. **Ask a specific question** — "Why might this deadlock?" not "Help"
5. **Include the tech stack** — "Node 20, TypeScript, PostgreSQL 16, Express"

### DON'T:
- Paste entire files (token waste, dilutes the question)
- Ask vague questions ("What's wrong with this code?")
- Use this as a first resort — try solving it yourself first
- Blindly trust the response — validate before applying

## Question Templates

### Debugging a persistent error
```bash
"$LLM_CMD" -m gpt-4o -s "You are a debugging expert. Be concise and specific." "
I'm getting this error repeatedly and can't figure out why:

ERROR: [paste exact error]

Relevant code:
\`\`\`typescript
[10-30 lines of relevant code]
\`\`\`

What I've tried:
- [approach 1 and why it failed]
- [approach 2 and why it failed]

Tech stack: [languages, frameworks, versions]
What am I missing?
"
```

### Architecture/design decision
```bash
"$LLM_CMD" -m gpt-4o -s "You are a software architect. Give pros/cons and a clear recommendation." "
I need to decide between these approaches for [problem]:

Option A: [description]
Option B: [description]

Context: [constraints, scale, team size, timeline]
Which approach and why?
"
```

### Quick sanity check
```bash
"$LLM_CMD" -m 4o-mini "Is this the right way to [thing] in [framework]? [code snippet]"
```

### Alternative approach brainstorm
```bash
"$LLM_CMD" -m gpt-4o -s "Suggest 3 completely different approaches to this problem. Be creative." "
Current approach: [what you're doing]
Problem: [why it's not working]
Constraints: [what must be preserved]
"
```

## Multi-Model Consultation

When a problem is really thorny, ask multiple models and compare:

```bash
# Get two perspectives in parallel
"$LLM_CMD" -m gpt-4o "Why might this PostgreSQL query deadlock? [query]" &
"$LLM_CMD" -m gemini-2.0-flash "Why might this PostgreSQL query deadlock? [query]" &
wait
```

## Interpreting Responses

After receiving a co-worker's response:

1. **Don't blindly apply suggestions** — evaluate them critically
2. **Look for the insight, not the exact code** — the value is the different perspective
3. **If the suggestion doesn't work**, that's fine — it may still have shifted your thinking
4. **Report back to the user** — summarize what the co-worker suggested and your assessment:
   - "I asked GPT-4o about the deadlock. It suggested [X]. I think that's worth trying because [Y]."
   - "Gemini suggested [approach], but I don't think it applies here because [reason]. However, it did make me realize [insight]."

## Checking Available Models

```bash
# List all installed models
"$LLM_CMD" models list

# Check which keys are configured
"$LLM_CMD" keys list
```

## Troubleshooting

| Issue | Fix |
|-------|-----|
| "API key not found" | Run `"$LLM_CMD" keys path` to find keys.json, verify keys exist |
| Gemini quota error | Check billing at https://ai.dev/rate-limit |
| Timeout on long responses | Add `--no-stream` flag |
| Want to review past queries | `"$LLM_CMD" logs list` shows conversation history |
