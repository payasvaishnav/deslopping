# deslopping

AI-generated work has tells. This skill finds them.

Covers four domains: **visual design**, **writing**, **code**, and **AI imagery** — with specific patterns, concrete replacements, and zero tolerance for "you might consider reducing usage of."

---

## What it catches

**Writing** — the em dash epidemic, banned power words (`leverage`, `seamless`, `delve`, 30+ more), stacked hedges, rhetorical question openers, the inevitable triad, metronomic paragraphs

**Digital design** — purple-to-blue gradients, ambient orbs, decorative monospace, section fades, glassmorphism everywhere, animated counter stats, the "Get Started" CTA, identical testimonial cards

**Print / physical design** — Canva template aesthetics, the minimalist restaurant menu default, CMYK/bleed/resolution failures, every-item-described-the-same menus, clean-label packaging with no actual identity

**Code** — `data`/`result`/`item` variable names, `process()`/`handle()` function names, comments that restate the code, TODO comments that will never ship, factory-of-factories for a 20-line script

**AI imagery diagnosis** — finger count, garbled text, lighting inconsistency, the epic cinematic default, plastic food, the fantasy face, perfect diversity casting

**Image prompting** — how to specify light source, lens, film stock, and photographer reference to break aesthetic defaults; rewrite strategies for Midjourney, DALL-E, Flux

**Video** — AI video temporal tells (finger count changes, face drift, background instability), motion defaults (slow zoom, too-smooth camera), color grading habits, motion graphics clichés, AI voiceover stress patterns, corporate video structure slop

---

## Install

Drop the folder into `~/.claude/skills/` and restart Claude Code.

## Use

```
/deslopping
```

Then paste whatever needs reviewing. The skill loads the relevant reference file(s) and returns a prioritized diagnosis: what kills credibility, what just looks generic, what's worth fixing last.

---

No summaries. No "it's worth noting." Just what's wrong and what to do about it.
