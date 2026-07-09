---
name: prompt-perfector
description: >-
  Prompt Perfector — 通过6轮结构化问答将模糊想法转化为生产级AI提示词。
  内置任务拆解方法论、输出格式类型库、示例分析、搜索补全、组装后质量自检。
  当用户指令模糊不清、需求表述含糊、缺少关键信息或多次尝试仍无法准确理解意图时，
  主动发起引导式访谈。
  触发词：帮我优化prompt、完善提示词、让大模型更理解我、/prompt-perfector。
allowed-tools:
  - Read
  - Grep
  - WebSearch
  - WebFetch
  - Write
user-invocable: true
---

# Prompt Perfector

> A guided interview skill that transforms vague ideas into production-ready AI prompts.

## What is this?

`prompt-perfector` is a reusable skill for WorkBuddy and Claude Code that walks users through **6 structured stages** of interview to produce a high-quality, model-friendly prompt covering the six essential elements: **Role, Context, Task, Constraints, Examples, and Reasoning guidance**.

Unlike "one-shot prompt rewriters" that only polish whatever you paste in, this skill proactively fills gaps by asking you the right questions, doing web searches when needed, and analyzing example styles you provide.

## Why I built it

I wanted a tool that doesn't just "optimize a prompt I already wrote" — but actively **helps me figure out what prompt I should be writing in the first place**.

Most prompt optimizers fall into one of two traps:

1. **They assume you already know exactly what you want.** You paste a half-baked idea, and they prettify it. The result is a polished version of your confusion.
2. **They make you fill in a giant form.** Technically better, but feels like paperwork.

`prompt-perfector` sits in the middle: a few minutes of guided conversation, and you walk away with a prompt that an LLM can actually execute against.

## Key features

| Feature | What it does |
|---------|-------------|
| **6-stage guided interview** | Role → Context → Task → Constraints → Examples → Assembly |
| **Active triggers** | Detects when your request is vague, contradictory, or under-specified and proposes a guided interview |
| **Task decomposition methodology** | Built-in 4-axis framework (decomposition / dependencies / intermediate outputs / boundary conditions) for breaking down complex tasks |
| **Output format library** | 7 task types × format / tone / length matched recommendations |
| **Web search fallback** | When you say "I don't know", it searches the web for common practices |
| **Example analysis** | Drop in reference articles/code, it extracts style, structure, and patterns |
| **Assembly quality self-check** | 6-point internal checklist before showing the final prompt |
| **Iterate after assembly** | Make targeted modifications to any element without restarting |

## How to use

### In WorkBuddy or Claude Code

Once installed (see Installation below), just say any of:

```
帮我优化一下这个prompt：[your idea]
完善我的提示词
让大模型更理解我
/prompt-perfector [your idea]
```

The skill will start the guided interview automatically. Each turn asks one focused question. You can answer briefly ("不知道" / "你定" / "随便" is fine — the skill will handle it).

### Standalone use

The two files in this repo are also the skill itself:

- **`SKILL.md`** — the entry point and decision tree. Loaded by WorkBuddy/Claude Code.
- **`reference.md`** — detailed prompt engineering reference (6 elements, anti-patterns, platform templates, task decomposition guide).

## Project ideas this skill handles well

- **Writing reports** — "I need to write a photovoltaic industry analysis for my boss"
- **Designing AI agents** — "Build me a customer service prompt that..."
- **Code review** — "Help me write a prompt that reviews my code for..."
- **Creative writing** — "I want a prompt that writes articles in this style..."
- **Data analysis** — "I need a prompt for analyzing financial statements..."

## Installation

### WorkBuddy

Copy the entire `prompt-perfector/` folder into your WorkBuddy skills directory:

```bash
cp -r prompt-perfector ~/.workbuddy/skills/
```

The skill will be available immediately. WorkBuddy will auto-trigger it when you make a vague request, or you can call it explicitly with `/prompt-perfector`.

### Claude Code

Copy the entire `prompt-perfector/` folder into your Claude skills directory:

```bash
cp -r prompt-perfector ~/.claude/skills/
```

## Repository structure

```
prompt-perfector/
├── README.md         (this file)
├── SKILL.md          (skill entry point — loaded by WorkBuddy/Claude Code)
└── reference.md      (detailed prompt engineering reference)
```

## How it works under the hood

The skill uses a **prompt-driven approach** (no fine-tuning, no model retraining). It encodes prompt-engineering best practices as instructions the assistant follows:

1. **Reads** the user's initial request
2. **Decides** which stages to run (skips stages if the user already provided that info)
3. **Asks** one focused question per turn (avoids overwhelming the user)
4. **Searches** the web when the user says "I don't know" (fills gaps with public knowledge)
5. **Analyzes** example inputs (extracts style, structure, and patterns)
6. **Translates** natural language to LLM-friendly instructions (e.g., "分析这个行业" → "对目标行业进行全面分析，覆盖市场规模、竞争格局...")
7. **Assembles** the final prompt in XML-tagged format (Claude-friendly)
8. **Self-checks** the assembled prompt against 6 quality criteria
9. **Shows** the result and asks for confirmation

## Roadmap

- [ ] Multi-language output (currently defaults to Chinese; English mode being prototyped)
- [ ] Conversation history (resume an in-progress interview)
- [ ] Prompt diff view (compare original vs. perfected)
- [ ] Integration with linshenkx/prompt-optimizer for the final polish step

## Contributing

Issues and PRs welcome. If you have prompt-engineering best practices to add to `reference.md`, please open a PR.

## License

MIT

## Acknowledgments

This skill was built with significant inspiration and methodology from:

- **[linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer)** — A powerful AI prompt optimization tool with a rich template system (system-prompt optimization, user-prompt optimization, evaluation-driven rewriting, and iterative refinement). The template-driven approach, the 4-dimension evaluation framework, and the "iterate-on-existing-prompt" pattern in this skill were all directly inspired by linshenkx's design. The Task Decomposition Methodology in `reference.md` (4 axes: decomposition / dependencies / intermediate outputs / boundary conditions) is a streamlined version of the `user-prompt-planning` template from that project. Thank you @linshenkx for the excellent reference design.

- **[Anthropic's Prompt Engineering Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)** — The 6-element framework (Role/Context/Task/Constraints/Examples/CoT) and the XML-tagged prompt structure follow Anthropic's published guidance.

- **WorkBuddy skill ecosystem** — Built and tested in WorkBuddy with Claude Sonnet 4 as the base model.

## Author

**Francis** — GitHub: [@tiantianzuomeng](https://github.com/tiantianzuomeng)

Built as part of exploring the intersection of prompt engineering and structured interviewing.
