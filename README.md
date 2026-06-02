# Performance Review Skill for Claude Code

A Claude Code skill that guides you through writing structured performance evaluations — section by section, dictation-friendly, and fast.

---

## Why I built this

Writing performance reviews takes forever. In most organizations, managers spend hours staring at a blank document, trying to remember what happened six months ago, second-guessing the tone, and rewriting the same paragraph three times. Multiply that by the number of direct reports, and it becomes a real time sink.

I built this skill to fix that. The idea is simple: you talk, Claude organizes. You dump your raw thoughts — via dictation, half-sentences, jumping between ideas — and the skill turns them into a polished, structured evaluation. It checks whether you've missed anything important, drafts each section in your voice, and iterates with you until it's right.

It follows the **Small Improvements** methodology, which structures feedback around three core questions:

1. **What went well?** — Recognizing performance and behaviors worth acknowledging
2. **What can improve?** — Concrete, honest feedback on what would take the person to the next level
3. **What will the manager do?** — Commitments from the manager's side, not just expectations of the report

There is also an optional **values** section for organizations that track cultural alignment as part of their review process.

The result is a clean markdown file, ready to share, that actually sounds like something a thoughtful manager wrote — because it is.

---

## What it does

- Guides you through each section with structured prompts
- Accepts raw dictation input — no need to clean up before dumping
- Silently checks for gaps after each section and flags anything missing
- Drafts each section in your voice (second person for direct reports, first person for self-evaluations)
- Supports both **self-evaluation** and **direct report** modes — pronouns and framing adapt automatically
- Assembles the final markdown file and saves it to your Desktop

---

## Prerequisites

- [Claude Code](https://claude.ai/code) installed and running

---

## Installation

1. Clone this repo:
   ```bash
   git clone https://github.com/Marmicz/performance-review-skill.git
   ```

2. Copy the skill into your Claude Code skills directory:
   ```bash
   cp -r performance-review-skill/perf-review ~/.claude/skills/
   ```

3. Restart Claude Code. The skill is now active.

---

## How to trigger it

Say any of the following in Claude Code:

- `perf review for [name]`
- `performance review`
- `small improvements for [name]`
- `evaluation for [name]`

Claude will walk you through the rest.

---

## Output format

The skill produces a markdown file saved to your Desktop with this structure:

```
# [YYYY_QX] — [Evaluation Name] — [Full Name]

## How would you rate your / your team member's performance?
## Why did you rate them with this rating?
## What can they do to reach and maintain the top level of the scale?
## What can the manager do to help?
## How would you rate them in terms of living your values? (optional)
## Values discussion (optional)
```

---

## License

MIT
