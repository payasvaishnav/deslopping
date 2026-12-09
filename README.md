# deslopping

AI-generated work has tells. This skill finds them.

Covers four domains: **visual design**, **writing**, **code**, and **AI imagery** — with specific patterns, concrete replacements, and zero tolerance for "you might consider reducing usage of."

---

## What it catches

**Writing** — the em dash epidemic, banned power words (`leverage`, `seamless`, `delve`, 30+ more), stacked hedges, rhetorical question openers, the inevitable triad, metronomic paragraphs

**Visual design** — purple-to-blue gradients, ambient orbs, decorative monospace, section fades, glassmorphism everywhere, animated counter stats, the "Get Started" CTA, identical testimonial cards

**Code** — `data`/`result`/`item` variable names, `process()`/`handle()` function names, comments that restate the code, TODO comments that will never ship, factory-of-factories for a 20-line script

**AI imagery** — finger count, garbled text, lighting inconsistency, the epic cinematic default, plastic food, the fantasy face, perfect diversity casting

---

## Install

Drop the folder into `~/.claude/skills/` and restart Claude Code.

## Use

```
/deslopping
```

Then paste whatever needs reviewing. The skill loads the relevant reference file for the domain and returns a prioritized diagnosis: what kills credibility, what just looks generic, what's worth fixing last.

---

No summaries. No "it's worth noting." Just what's wrong and what to do about it.
