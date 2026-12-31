# ai-tells

An Agent Skill that reviews and rewrites draft pages, screens, marketing copy, docs, essays, memos, emails and chat replies so they stop reading as AI-generated. It carries a 25-item page and UI checklist, a 15-item prose and voice checklist, seven positive craft moves, and a catalog of 134 tells covering color, type, layout, components, motion, imagery, copy, dashboards, portfolio sites, code fingerprints and conversational prose habits (including Claude's first-order ticks and second-order "anti-AI" staccato).

## What it does

Give it a screenshot, a URL's markup, a stylesheet, marketing copy, a memo, a README or a model reply. For UI work, it scores the 25-item checklist, quotes evidence for each fail, and suggests concrete replacements. For text, it scores the 15-item prose checklist and rewrites clustered paragraphs from the underlying facts rather than patching synonyms. It treats one tell as weak evidence and a cluster as strong evidence, and it leaves a pattern alone when your brief or house style asked for it.

## Install

Copy this folder so that `SKILL.md` sits at `<skills-dir>/ai-tells/SKILL.md`.

| Tool | Project install | Personal install |
|---|---|---|
| Claude Code | `.claude/skills/ai-tells/` | `~/.claude/skills/ai-tells/` |
| Codex | `.agents/skills/ai-tells/` | `~/.agents/skills/ai-tells/` |
| Cursor | `.cursor/skills/ai-tells/` | `~/.cursor/skills/ai-tells/` |
| GitHub Copilot | `.github/skills/ai-tells/` | |

```sh
# Claude Code, project-level
git clone https://github.com/benito-os/ai-tells-skill .claude/skills/ai-tells

# Codex
git clone https://github.com/benito-os/ai-tells-skill .agents/skills/ai-tells

# Cursor
git clone https://github.com/benito-os/ai-tells-skill .cursor/skills/ai-tells

# Copilot
git clone https://github.com/benito-os/ai-tells-skill .github/skills/ai-tells
```

Check each tool's documentation if its skills folder has moved. The only requirement is the `ai-tells/` folder containing `SKILL.md` and `references/`.

## Use

Ask in plain words:

- "Check this landing page for AI tells before I publish."
- "Does this hero copy read as AI-written?"
- "Score this dashboard screenshot and tell me what to change."
- "Rewrite this memo so it doesn't sound like Claude."
- "Draft the architecture section without AI tells."

The skill also loads when you say a design "feels generic", "looks like v0 output", or a draft "sounds like AI" and needs to sound better.

## Examples

### Hero section

Input:

> **Streamline Your Workflow, Amplify Your Success.** Transform your business with our intelligent automation platform. Save time, reduce errors, and focus on what matters most. [Get Started →] [Learn More]
> No credit card required • 14-day free trial • Cancel anytime

Output, abridged:

```
Score: 4 / 25 on this section alone (mild). Blockers: #6.

Fails
- #6 Hero is a centered headline, subhead and two buttons. D1 → left-align, show the product
  state the headline promises, keep one button.
- #20 Arrow on the primary CTA plus "Get Started" and "Learn More". A4, I11 → "See a sample
  report" with no arrow.
- #23 Headline is a [Verb] your [noun] formula. I9 → name what it does: "Invoice approvals
  that route themselves to the right manager."
- #24 Triad ("Save time, reduce errors, focus..."), vague warmth ("what matters most"),
  stock adjective ("intelligent"), reassurance strip with middle dots. I4, I5, I7 → one
  measured claim: "Approvals take a median of 4 minutes instead of 2 days."

Keep: nothing to keep at this size; the rest of the page needs its own pass.
```

### Prose coaching

Input:

> That's a sharp observation — caching isn't really a speed trick, it's an invalidation problem. Here's the catch: the TTL layer is quietly doing the heavy lifting, ensuring seamless reads under load. That said, Redis isn't a silver bullet. Everything else is implementation detail.

Output, abridged:

```
Score: 7 / 15 (heavy). Blockers: P1, P2, P7, P15.

Fails
- P1 Opener: "That's a sharp observation —" praises the prompt. M1 → delete and start with the fact.
- P2 Antithesis: "isn't really a speed trick, it's an invalidation problem." I2 → state what takes the work.
- P4 Drumroll: "Here's the catch:" announces an ordinary sentence. I19 → cut the tag.
- P7/P8 Intensifier and cliché: "quietly doing the heavy lifting" plus ", ensuring seamless reads". I17, I18, I22 → name what Redis serves and when rows expire.
- P14/P15 Disclaimer and coda: "isn't a silver bullet", "Everything else is implementation detail." M6, M8 → state the eviction threshold and stop.

Rewrite
Adding Redis takes ten minutes; deciding when to evict stale rows takes a week. Set a short TTL for read-heavy endpoints like pricing tables, and invalidate explicitly on write anywhere a stale number could double-bill a customer.
```

## Contents

- `SKILL.md`: the skill. When to use, procedure, seven positive craft moves, the 25-item page/UI checklist, the 15-item prose/voice checklist, and every tell with its one-line fix.
- `references/tells-catalog.md`: all 134 tells with the tell, the reasoning and the countermove, plus per-tool design and prose fingerprints.
- `references/voice-coaching.md`: 3-way contrastive rewrites (first-order Claude, second-order over-correction, human prose), eight sentence-surgery drills, register guidance by room, and a five-step self-edit pass.
- `CHANGELOG.md`, `LICENSE`.

## Limits

- The per-tool fingerprints come from reading generated code, templates and prose, not from a controlled same-prompt comparison. Treat them as priors.
- Percentages cited from public audits are "common", not precise.
- A clean score means the work does not look templated. It says nothing about whether the page or argument is good.

## License

MIT. See `LICENSE`.
