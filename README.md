# Save Tokens

Reduce token usage in AI coding assistants by cutting verbose output and wasteful actions, while keeping code and technical accuracy exact.

## Problem

AI assistants often produce bloated responses with:

- Filler phrases ("Here's what I did...", "Based on your request...")
- Unnecessary context and repeated summaries
- Lengthy preambles before the actual answer
- In agentic work: re-reading files, dumping whole files, and verbose tool output

This wastes tokens, slows sessions down, and raises API costs at scale.

## Solution

The **save-tokens** skill instructs AI assistants to:

- ✅ Lead with the answer or code, explanation only if needed
- ✅ Remove openers, closers, and restated questions
- ✅ Copy code, paths, and commands exactly, never altered
- ✅ Avoid wasteful agent behavior: grep before reading, diffs instead of full files
- ✅ Switch to full detail for explanations, warnings, and destructive actions
- ✅ Leave requested deliverables (docs, emails, commit messages) untouched

## Installation

### Option 1: CLI (Recommended)

```bash
npx skills add ItzRandom23/save-tokens
```

Detects your installed agents (Claude Code, OpenCode, Codex, Cursor, and more) and installs to the right directories.

### Option 2: Manual, Local Project

```bash
# Claude Code
mkdir -p .claude/skills/save-tokens
curl -o .claude/skills/save-tokens/SKILL.md \
  https://raw.githubusercontent.com/ItzRandom23/save-tokens/main/SKILL.md

# OpenCode
mkdir -p .opencode/skills/save-tokens
curl -o .opencode/skills/save-tokens/SKILL.md \
  https://raw.githubusercontent.com/ItzRandom23/save-tokens/main/SKILL.md
```

### Option 3: Manual, Global Installation

```bash
# Claude Code (macOS/Linux)
mkdir -p ~/.claude/skills/save-tokens
curl -o ~/.claude/skills/save-tokens/SKILL.md \
  https://raw.githubusercontent.com/ItzRandom23/save-tokens/main/SKILL.md

# OpenCode (macOS/Linux)
mkdir -p ~/.config/opencode/skills/save-tokens
curl -o ~/.config/opencode/skills/save-tokens/SKILL.md \
  https://raw.githubusercontent.com/ItzRandom23/save-tokens/main/SKILL.md
```

### Option 4: Claude.ai

Download `SKILL.md`, then upload it under **Settings → Capabilities → Skills**. The menu name and availability depend on your plan and app version.

## Usage

Once installed, the skill applies automatically. You can also trigger it explicitly:

- "be brief" / "short answer" / "no fluff"
- "save tokens"
- "tl;dr"

| You say | Result |
| ------- | ------ |
| "normal mode" or "stop save-tokens" | Turns brevity off for the conversation |
| "explain in detail" | Gives full detail on that topic, then returns to brief mode |

The mode lasts for the current conversation. In a new chat, it re-triggers automatically.

## What It Does Not Touch

Brevity applies to how the assistant talks, not to what you ask it to write. These are written normally:

- Documents, essays, and emails
- READMEs, commit messages, and PR descriptions
- Code comments and docstrings
- Any file you explicitly request

## Realistic Savings Estimate

This skill removes filler text only. Code is never touched.

| Response type                | Output tokens saved (typical) | Notes                                 |
| ---------------------------- | ----------------------------- | ------------------------------------- |
| Short factual answer         | 30–50%                        | Most padding relative to content      |
| Code + brief explanation     | 15–25%                        | Code untouched, only prose trimmed    |
| Long explanation/walkthrough | 5–15%                         | Less padding to begin with            |
| Pure code response           | ~0%                           | Nothing to remove                     |
| Agentic sessions             | Varies                        | Gains come from fewer reads and diffs |

These are rough estimates, not benchmarks. See [TESTING.md](TESTING.md) to measure your own numbers.

**Overhead:** the skill's description is always in context. The full body (roughly 900 words) loads only when the skill triggers.

**Where the biggest savings are:** in agent sessions, most tokens go to file reads and tool output. The agentic rules target that directly.

## Before / After

### Before (without Save Tokens)

```
Hello! Thank you for your question about creating a Python function.
Based on your requirements, I think the best approach would be to
define a function with proper error handling. Here's how you can do it:

def greet(name):
    return f"Hello, {name}!"

This function takes a name parameter and returns a greeting.
I hope this helps! Please let me know if you need any clarification.
```

### After (with Save Tokens)

```
def greet(name):
    return f"Hello, {name}!"
```

Same code, roughly two-thirds fewer tokens. This is a best case. Real sessions vary.

### Agentic example

| Without | With |
| ------- | ---- |
| Reads the whole 800-line file, rewrites it in full, then summarizes every change | `grep -n` for the function, edits the lines, replies: "Renamed 4 occurrences in `api.js`." |

### Safety example (kept detailed on purpose)

```
Q: Delete all merged git branches.

git branch --merged | grep -v '\*\|main' | xargs git branch -d
Deletes local branches only. Run `git branch --merged` first to review the list.
```

Short, but the warning stays.

## Rules

1. **Answer first**: lead with the solution, not the explanation
2. **No padding**: no openers, closers, or restated questions
3. **Copy code verbatim**: never reformat, rename, or summarize code, paths, or commands
4. **Say it once**: no repeating earlier content or recapping
5. **No fixed length**: as short as the task allows, never shorter
6. **Agent efficiency**: search before reading, diff instead of full files, no re-reads
7. **Safety first**: full detail for explanations, warnings, errors, and destructive actions
8. **Deliverables untouched**: requested files and messages are written in full
9. **Same language as the user**

## Limitations

- Does not reduce input tokens (large pasted files, long system prompts) or model reasoning tokens.
- Near-zero savings on pure-code replies.
- Brevity is a trade-off. If an answer feels too terse, say "more detail" and the skill will expand it.
- Behavior depends on the agent and model. Results vary, so test on your own prompts.

## Compatibility

- ✅ Claude Code
- ✅ Claude.ai
- ✅ OpenCode
- ✅ Codex, Cursor, and other agents that support the SKILL.md format

## Repository Structure

```
save-tokens/
├── SKILL.md      # The skill itself (the only file agents need)
├── README.md     # This file
├── TESTING.md    # Test prompts and how to measure savings
├── CHANGELOG.md  # Version history
└── LICENSE       # MIT
```

## Contributing

Issues and PRs are welcome. If the skill made an answer worse, open an issue with the prompt and the output. Those cases are the most useful for improving the rules.

## License

MIT. See [LICENSE](https://github.com/ItzRandom23/save-tokens/blob/main/LICENSE).

## Author

Created by [@ItzRandom23](https://github.com/ItzRandom23)