**English** · [中文](README.zh.md)

# huoren-writer

"Polished writing proves you edited. Imperfect writing proves you thought."

「打磨过的文字证明你改过稿。不完美的文字证明你真的在想。」

![License](https://img.shields.io/badge/license-MIT-black)
![Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)
![Agent Agnostic](https://img.shields.io/badge/agent-agnostic-brightgreen)

**A Claude Code skill that rewrites rough oral transcriptions, voice memos, and messy notes into publishable content — while preserving the feeling that a real human is thinking out loud.** Covers Twitter/X long posts, WeChat articles, and Moments.

```bash
npx skills add quzhi-ai/huoren-writer
```

[Why this skill exists](#why-this-skill-exists) · [What is huoren-feel](#what-is-huoren-feel) · [How it works](#how-it-works) · [Platforms](#platforms) · [Install](#install) · [Architecture](#architecture)

---

## Why this skill exists

AI can polish any rough draft into a clean article. The problem is: clean articles all sound the same. They lose the texture of someone actually thinking — the self-corrections, the half-formed ideas, the moments where the author pauses and changes direction.

This skill solves a specific problem: **how to go from raw oral material to publishable content without losing the human behind it.**

The rule is simple:

> Clean up the noise, but keep the fingerprints of real thinking.

---

## What is huoren-feel

"Huoren-feel" (活人感) is not "writing that sounds casual." It is writing where the reader can feel a real person working through an idea.

**Preserve — evidence of a real person:**

- Thinking traces: "Then I started wondering...", "Going one level deeper..."
- Self-corrections: "Well, maybe not all of it — sixty or seventy percent, probably"
- Hesitation and uncertainty: "I haven't fully figured this out yet"
- Real emotional reactions: "Honestly, that was pretty eye-opening"
- Deliberate imperfection: "She'd say yeah yeah yeah, and next time it's the same thing" is more human than "She agreed verbally but didn't change behavior"

**Clean up — noise is not personality:**

- Same point repeated three times → keep the best version
- Filler word pileups ("so basically", "you know", "like, um")
- Logic breaks — mid-sentence topic jumps that lose the reader
- Long run-ups — three circles before reaching the point, compress the first two

**Never do:**

- No subheadings or bold labels (use "The first kind", "The second kind" as natural text)
- No "First / Second / Finally" structure
- No summary paragraphs
- No softening the author's original judgment ("can't be outsourced" stays — don't change it to "consider handling personally")
- No inspirational closing lines ("Let's embrace change together", "The future is now")
- No adding arguments the author never discussed

---

## How It Works

A five-step rewriting method:

1. **Find the one thing** — oral content often covers multiple topics. Find the core thread, let the rest be one-sentence mentions.
2. **Keep the narrative timeline** — "I saw X → thought about Y → talked to AI → realized Z." Don't reorganize into argument-evidence-conclusion essay structure.
3. **Give key judgments breathing room** — powerful statements get their own paragraph with whitespace above and below.
4. **Open with a scene** — if the original starts with an abstract opinion, push back one step to the concrete moment that triggered the thought.
5. **Close with a golden sentence** — the last line should make the reader pause and think. It's not a summary of the article — it lifts the thinking one level higher.

---

## Platforms

The skill adapts output format based on target platform. Default is Twitter/X long post.

| Platform | Length | Style |
|---|---|---|
| Twitter/X long post | 800–2500 chars | Short paragraphs, no subheadings, key judgments as standalone paragraphs |
| WeChat article | 1500–4000 chars | Slightly longer, subheadings only above 3000 chars |
| WeChat Moments | 200–500 chars | One insight, punched through, more casual |

---

## Style Rules

The skill includes a comprehensive style ruleset (see `skill/huoren-writer/references/style_rules.md`):

- **Banned AI patterns**: "First / Second / Finally", "It's worth noting that", "In summary", "In today's era of..."
- **Banned fake depth**: "underlying logic", "paradigm shift", "disruptive"
- **Banned anxiety selling**: "If you don't X soon, it'll be too late"
- **Banned false modesty**: "Just my humble opinion", "Throwing out an idea"
- **Mood particles**: 2-3 per piece maximum, in the most natural positions only
- **Meta-narrative transitions banned**: "To wrap up", "So my final thought is" — these are AI smell signals
- **Exclamation marks**: max 1 per piece
- **Closing**: philosophical golden sentence that grows naturally from the piece, never pasted-on slogans

---

## Use Cases

### "Rewrite this voice memo for Twitter"

Paste a rough transcription:

> Use `huoren-writer` to rewrite this as a Twitter long post.

### "Polish this for WeChat"

> Use `huoren-writer` to turn this into a WeChat article.

### "Make this a Moments post"

> Use `huoren-writer` to compress this into a WeChat Moments post.

### "Clean up my notes"

Paste messy notes from a conversation or brainstorm:

> Use `huoren-writer` to make this publishable.

---

## Design Principles

### The reader should feel a person, not an article

If the output reads like a well-organized essay, something went wrong. It should read like someone telling a friend about an idea they've been turning over.

### Clean is not the same as polished

Remove noise (repetition, filler words, logic breaks). Keep texture (self-corrections, uncertainty, real reactions).

### The author's judgment stays at full strength

Don't soften, hedge, or balance what the author said. If they said "this can't be outsourced", keep it.

### Imperfection is a feature

"Yeah yeah yeah, next time it's the same" is more authentic than three mood particles per paragraph.

---

## Install

```bash
npx skills add quzhi-ai/huoren-writer
```

Or manually clone this repo and copy the skill directory into your Claude Code skills directory:

```bash
cp -r skill/huoren-writer ~/.claude/skills/
```

Then tell Claude:

> "Use huoren-writer to rewrite this."
> "用活人感帮我改写这段话。"

---

## Architecture

```text
huoren-writer/
├── README.md
├── README.zh.md
├── LICENSE
├── demos/
│   └── donate/
│       ├── wechat-pay.jpg
│       └── alipay.jpg
└── skill/
    └── huoren-writer/
        ├── SKILL.md
        └── references/
            ├── style_rules.md
            └── examples.md
```

### Key files

| File | Purpose |
| --- | --- |
| `skill/huoren-writer/SKILL.md` | The rewriting workflow and rules |
| `skill/huoren-writer/references/style_rules.md` | Complete banned/encouraged expression lists |
| `skill/huoren-writer/references/examples.md` | Before/after examples with calibration notes |

---

## Support the Project

If huoren-writer has been helpful, consider buying the author a coffee:

| WeChat Pay | Alipay |
|:---:|:---:|
| <img src="demos/donate/wechat-pay.jpg" width="200"> | <img src="demos/donate/alipay.jpg" width="200"> |

## Star History

<p align="center">
  <a href="https://star-history.com/#quzhi-ai/huoren-writer&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=quzhi-ai/huoren-writer&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=quzhi-ai/huoren-writer&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=quzhi-ai/huoren-writer&type=Date" width="600" />
    </picture>
  </a>
</p>

---

## License

MIT — see [LICENSE](LICENSE).

---

Write less perfectly. Think more visibly.
