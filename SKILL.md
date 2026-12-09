---
name: deslopping
description: >
  Detect and eliminate AI "slop" — the telltale patterns that make AI-generated work look
  obviously machine-made instead of human-crafted. Use this skill whenever the user wants to
  review, critique, polish, or humanize any artifact: a UI design, landing page, poster, menu
  card, code file, marketing copy, blog post, or generated image. Also trigger when the user
  says things like "make this look less AI", "this feels generic", "clean up the slop",
  "humanize this", "make this feel real / handmade / authentic", "why does this look fake",
  or "polish this up". Trigger even when "slop" or "AI" isn't mentioned — if the user shares
  something and says it looks off, cliché, soulless, or corporate, that's the same request.
---

# Slop Removal Guide

## What slop is

Slop is the residue of optimization without understanding. AI produces work that scores well
on "does this look like the thing" while having zero actual intention behind any choice. Every
element exists because it statistically co-occurs with similar outputs in training data, not
because someone decided it belonged there.

The result is work that feels correct from a distance and hollow up close. No specific detail.
No tension. No personality. No decision that couldn't have been made by a random number
generator with good priors.

This skill is not about being fair to AI. It's about making work that doesn't embarrass the
person behind it.

## How to use this skill

1. Identify the domain(s): visual design, code, writing/copy, AI imagery.
2. Load the relevant reference file(s) below.
3. Diagnose ruthlessly. Don't soften findings. Don't say "you might consider." Say what's
   wrong and what to do instead.
4. For each issue: name the pattern, quote or describe the specific instance, say exactly why
   it reads as AI-generated, give a concrete replacement.
5. Apply fixes if asked. Otherwise hand the diagnosis back and let the person fix it.

Be harsh. The person is asking because they know something is wrong. Validation doesn't
help them. Accurate diagnosis does.

## Reference files — load the relevant one(s)

| Domain | File | Load when |
|---|---|---|
| UI / web / app design | `references/visual-design.md` | Digital screens |
| Print: posters, menus, packaging, flyers | `references/physical-design.md` | Anything that gets printed or physically handled |
| Code (any language) | `references/code.md` | Source code |
| Prose, copy, blog posts, emails, scripts | `references/writing.md` | Written text |
| Diagnosing AI-generated images | `references/ai-imagery.md` | Reviewing existing generated images for errors/tells |
| Prompting to avoid AI image defaults | `references/image-prompting.md` | Writing prompts for Midjourney, DALL-E, Flux, etc. |
| Video: AI video, motion graphics, voiceover | `references/video.md` | Any video work |

If the work spans multiple domains, load all relevant files.

## Core principles

**Specificity is the only antidote.** Generic is what AI produces. Specific is what humans
produce. Every fix is a push toward specificity: a real number, a real name, a real constraint,
a real opinion.

**Every element must earn its place.** AI fills space. Humans make choices. If you cannot
articulate why something is there, it shouldn't be there.

**Imperfection is not a bug.** Human work has constraints, biases, idiosyncrasies. Work that
is optimized for universal appeal achieves universal indifference.

**Restraint is not minimalism.** Doing less because you have nothing to say is not the same as
choosing less because it's the right choice. AI minimalism is empty; intentional restraint is
precise.

**Never hedge a ban.** When a pattern is on the elimination list, eliminate it. Don't say
"reduce usage" or "try to avoid." Cut it.

## Diagnosis report format

```
## Slop Diagnosis: [artifact name]

### Kill immediately (AI tells that destroy credibility)
- [Pattern]: "[exact quote or description]" — why it's a tell — Rewrite: [specific replacement]

### Strip out (generic patterns with no information value)
- ...

### Tighten (fixable with a specific replacement)
- ...

### What actually works
- [The things to keep. Be honest — if nothing works, say so.]

### Single highest-leverage fix
- [The one change that makes the biggest difference. Do this first.]
```

Don't pad the report. Don't list 20 things when 5 matter. Don't soften the language. The goal
is an actionable list, not a comprehensive audit that paralyzes the person reading it.
