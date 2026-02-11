# Ask a Co-Worker

A Claude Code skill that lets Claude query OpenAI's best coding and reasoning models for a fresh perspective when stuck or looping.

## Why?

When you're deep in a problem, sometimes all you need is a different perspective. This skill gives Claude Code the ability to "ask a co-worker" — querying Codex, o3, or other top-tier models for a second opinion on debugging, architecture decisions, or approach validation.

It can be invoked:
- **Automatically** — Claude detects it's looping and proactively asks for help
- **Manually** — you trigger it with `/ask-coworker`

## Prerequisites

- [Python 3.10+](https://python.org) (with `httpx` — included via `llm` install)
- [OpenAI API key](https://platform.openai.com/api-keys) with access to Codex and o-series models

## Installation

### 1. Install the `llm` CLI tool

```bash
pip install llm
```

### 2. Configure your OpenAI API key

```bash
llm keys set openai      # paste your OpenAI key
```

Keys are stored locally at `%APPDATA%\io.datasette.llm\keys.json` (Windows) or `~/.config/io.datasette.llm/keys.json` (Linux/Mac). Never committed to this repo.

### 3. Install the skill into your project

**Option A: Symlink/Junction (recommended — stays updated)**
```powershell
# Windows (PowerShell, no admin needed)
New-Item -ItemType Junction -Path .claude\skills\ask-coworker -Target C:\path\to\ask-coworker
```
```bash
# Linux/Mac
ln -s /path/to/ask-coworker .claude/skills/ask-coworker
```

**Option B: Copy**
```bash
cp -r /path/to/ask-coworker .claude/skills/ask-coworker
```

### 4. Verify

```bash
# Test Codex (Responses API)
python ask-codex.py "Say hello"

# Test chat models (llm CLI)
llm -m o3 "Say hello"
```

## Usage

### Automatic
Claude will proactively ask a co-worker when it detects it's stuck (3+ failed attempts, circular debugging, opaque errors).

### Manual
Tell Claude: `/ask-coworker` or "ask your co-worker about this"

### Examples
- "Ask Codex why this query might deadlock"
- "Get o3's take on this architecture"
- `/ask-coworker what's a better approach for caching here?`

## Supported Models

### Codex Models (via `ask-codex.py` — Responses API)
| Model | Use Case |
|-------|----------|
| `codex-mini-latest` | **Default for code.** Fast, based on o4-mini |
| `gpt-5.2-codex` | Complex code and architecture |

### Chat/Reasoning Models (via `llm` CLI)
| Model | Use Case |
|-------|----------|
| `o3` | Deep reasoning, multi-step debugging |
| `o4-mini` | Fast reasoning |
| `gpt-4.1` | General coding and architecture |

## Adding More Providers

```bash
llm install llm-gemini        # Google Gemini
llm install llm-openrouter    # OpenRouter (DeepSeek, Mistral, etc.)
llm install llm-ollama        # Local models via Ollama
```

## License

MIT
