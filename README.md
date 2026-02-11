# Ask a Co-Worker

A Claude Code skill that lets Claude query other LLMs (ChatGPT, Gemini) for a fresh perspective when stuck or looping.

## Why?

When you're deep in a problem, sometimes all you need is a different perspective. This skill gives Claude Code the ability to "ask a co-worker" — querying GPT-4o, Gemini, or other models for a second opinion on debugging, architecture decisions, or approach validation.

It can be invoked:
- **Automatically** — Claude detects it's looping and proactively asks for help
- **Manually** — you trigger it with `/ask-coworker`

## Prerequisites

- [Python 3.10+](https://python.org)
- API keys for one or both:
  - [OpenAI API key](https://platform.openai.com/api-keys)
  - [Google Gemini API key](https://aistudio.google.com/app/apikey)

## Installation

### 1. Install the `llm` CLI tool

```bash
pip install llm
pip install llm-gemini   # for Gemini support
```

### 2. Configure API keys

```bash
llm keys set openai      # paste your OpenAI key
llm keys set gemini      # paste your Gemini key
```

Keys are stored locally at `~/.config/io.datasette.llm/keys.json` (Linux/Mac) or `%APPDATA%\io.datasette.llm\keys.json` (Windows). They are never committed to this repo.

### 3. Install the skill into your project

**Option A: Symlink (recommended — stays updated)**
```bash
# From your project root
mkdir -p .claude/skills
# Linux/Mac
ln -s /path/to/ask-coworker .claude/skills/ask-coworker
# Windows (run as admin, or enable Developer Mode)
mklink /D .claude\skills\ask-coworker C:\path\to\ask-coworker
```

**Option B: Copy**
```bash
cp -r /path/to/ask-coworker .claude/skills/ask-coworker
```

### 4. Verify

```bash
llm -m gpt-4o-mini "Say hello"
llm -m gemini-2.0-flash "Say hello"
```

## Usage

### Automatic
Claude will proactively ask a co-worker when it detects it's stuck (3+ failed attempts, circular debugging, opaque errors).

### Manual
Tell Claude: `/ask-coworker` or "ask your co-worker about this"

### Examples
- "Ask GPT-4o why this query might deadlock"
- "Get Gemini's take on this architecture"
- `/ask-coworker what's a better approach for caching here?`

## Supported Models

| Provider | Model | Use Case |
|----------|-------|----------|
| OpenAI | gpt-4o | General coding, debugging |
| OpenAI | gpt-4.1 | Complex reasoning |
| OpenAI | gpt-4o-mini | Quick questions |
| Google | gemini-2.0-flash | Fast responses |
| Google | gemini-2.5-pro | Deep analysis |

Additional models can be added via [llm plugins](https://llm.datasette.io/en/stable/plugins/directory.html).

## Customization

### Add more providers

```bash
llm install llm-claude-3     # Anthropic (for non-Claude-Code contexts)
llm install llm-ollama        # Local models via Ollama
llm install llm-gpt4all       # Local models via GPT4All
```

### Update the LLM path in SKILL.md

If your `llm` executable is on PATH, simplify the commands in SKILL.md:
```bash
LLM_CMD="llm"
```

## License

MIT
