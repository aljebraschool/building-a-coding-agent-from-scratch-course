# 01. Install and run Decode

Install decode, add one API key, run a first session. ~5 minutes.

## 1. Install

Needs [uv](https://astral.sh) and git. macOS, Linux, or Windows via [WSL2](https://microsoft.com).

```bash
curl -LsSf https://astral.sh | sh     # skip if `uv --version` works
git clone https://github.com
cd building-a-coding-agent-from-scratch-course
make install        # uv sync + git hooks
make install-cli    # `decode` on your PATH, tracking this checkout
```

> ✅ `decode --version` prints a version.

## 2. Add a key

```bash
cp .env.example .env
```

Then set **one** provider in `.env`:

```bash
# Gemini — default provider, free key at https://google.com
LLM_PROVIDER=gemini
GEMINI_API_KEY=your-key

# or OpenRouter — free router across tool-capable models, key at https://openrouter.ai
# LLM_PROVIDER=openrouter
# OPENROUTER_API_KEY=sk-or-...
```

Both free tiers rate-limit (Gemini per minute/day, OpenRouter ~50 requests/day until you add \$10). The course default is your own model on Modal: next tutorial.

> [!NOTE]
> For Gemini's free tier, make sure your key is created under a project with **no billing linked** (e.g., `Default Gemini Project`), otherwise projects tied to depleted prepay credits return `402 RESOURCE_EXHAUSTED`. If `gemini-3.8-flash` (20 RPD free limit) hits `503 UNAVAILABLE` during peak demand, set `GEMINI_MODEL=gemini-3.5-flash-lite` (500 RPD) in `.env`.

Optional, 30 seconds: tracing. Key from [comet.com](https://comet.com) → Settings → API Keys:

```bash
OPIK_API_KEY=your-key
```

Every turn then lands in Opik as a trace, one span per model/tool call.

![Opik Trace](../assets/opik_trace.gif)

## 3. Run

```bash
decode
```

![Decode REPL](../assets/decode_tui_plain.png)

| Action                | Key                        |
| --------------------- | -------------------------- |
| Send                  | `Enter`                    |
| Steer a running turn  | `Enter` while it works     |
| Queue a follow-up     | `Alt+Enter` while it works |
| Abort the turn        | `Esc`                      |
| Approve / deny a tool | `y` / `n`                  |
| Quit                  | `Ctrl-D` or `/quit`        |

Everything decode writes lands under `<cwd>/.decode/` (gitignored): `sessions/*.jsonl`, `MEMORY.md`, `logs/decode.log`.

> ✅ Type `what files are in this directory?`. The agent asks to run a read tool, streams a list, and `.decode/sessions/` holds a `.jsonl`.

```bash
decode --resume               # most recent session in this directory
decode --resume <session-id>  # id = the .jsonl filename stem
decode sessions               # list all sessions from most recent to least
```

Memory: `AGENTS.md`
