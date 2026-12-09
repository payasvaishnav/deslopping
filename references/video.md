# Video Slop Reference

Covers: AI-generated video (Sora, Runway, Kling, Pika, Hailuo, etc.), AI-assisted video
editing, motion graphics, AI voiceover, and corporate/marketing video more broadly.

Video slop compounds. A single frame of AI imagery has the tells from `ai-imagery.md`.
Video adds temporal inconsistency — things that change between frames that shouldn't — and
brings its own motion defaults, color grading habits, and narrative structure clichés.

---

## AI video: hard tells

These are disqualifying. Regenerate or replace.

### Temporal anatomy inconsistency
The most reliable tell in AI video. Things that should stay constant change between frames:

- Finger count changes from one frame to the next
- Facial structure shifts over the duration of a shot (jaw width, eye spacing, nose shape)
- Ear shape or ear position changes
- Teeth appear or disappear
- A mole or mark moves
- Objects in the background change position or disappear entirely

**Check:** Watch at 0.25x speed. Focus on one specific feature (a finger, the jawline)
and watch it across the whole shot.

### Physics violations
AI video understands physics statistically, not mechanically:

- Hair that moves against gravity or through the subject's shoulders
- Clothing that doesn't respond to movement correctly — fabric that slides rather than folds
- Liquid that pours in defiance of the container's angle
- Rigid objects that flex when they shouldn't
- Shadows that move independently of the light source

### Background instability
- Walls that ripple or breathe
- Furniture that shifts position between frames
- Background people whose faces change or who flicker
- Patterns (tile, wallpaper, fabric) that drift
- Foliage that moves in impossible directions

### Face drift
Over a 3-5 second clip, the subject's face gradually changes — nose elongates, eyes shift
slightly, face becomes a different face. Visible at normal speed if you watch for it.

### Object generation artifacts
- Objects that partially appear or disappear mid-shot
- Hands that merge with or pass through objects they're holding
- Fingers that penetrate surfaces
- Glasses or jewelry that dissolve into skin mid-shot

---

## AI video: motion defaults

These aren't errors — they're what the model defaults to when direction is absent.

### The slow zoom on everything
Every shot either pushes in or pulls out slowly. This was a cinematic technique (the Ken
Burns effect on still photos, the slow push in feature films to build tension). AI applies
it universally because "slow zoom" is what training data says good video looks like.

**What it signals:** That no camera movement decision was made.

**Fix:** Specify the camera movement explicitly:
- `static locked-off shot` — no movement
- `handheld follow from behind` — camera tracks subject from back
- `slow lateral dolly, left to right` — specific direction, specific speed
- `drone top-down, stationary` — specific tool, no movement
If you don't specify, you get the slow zoom.

### Too-smooth camera movement
AI-generated camera movement has no micro-jitter — no handheld imperfection, no subtle
breathing, no weight. It moves like a CGI camera on a perfect track. This is identifiable
even when the motion is otherwise correct.

**Fix:** Add `slight handheld movement`, `natural camera breathing`, or `documentary
handheld style` to prompts. Alternatively, in post-production, add slight noise to
camera position tracks.

### The cinematic color grade
Teal shadows, orange skin, crushed blacks, desaturated midtones. This is "film look"
as understood by training data — the specific color grading style of blockbusters from
2010-2020, applied to everything regardless of context.

**What it signals:** No color decision was made.

**Fix:** Specify the color world: `no color grading, natural color`, `tungsten interior
lighting, no grade`, `flat log-style color, ungraded`, or reference a specific look:
`Kodak Vision3 500T color temperature, slightly warm`.

### 24fps + motion blur everywhere
"Film look" in AI video means 24fps with heavy motion blur on any movement. Applied
universally, regardless of whether the content benefits from it.

**Fix:** Specify frame rate and motion blur explicitly: `30fps, natural motion blur`,
`60fps, clean motion`, or `24fps, minimal motion blur`. Context matters — a documentary
doesn't need a cinematic frame rate.

---

## Motion graphics slop

### Everything slides in from the left or bottom
Text and graphics that enter the frame by sliding in from one edge. Universal in
corporate video templates. Communicates nothing — it's the default animation because
default animations need to come from somewhere.

**Fix:** Animation should communicate something about the content. Text that reveals
word by word creates rhythm and reading pace. Text that pops in signals emphasis. Text
that slides in from the left signals nothing except "this template has transitions."

### The reveal wipe on every text element
A line sweeping across text to "reveal" it. Every lower-third, every title card, every
stat. When every element has the same animation, the animation stops communicating.

**Fix:** Most text should simply appear (cut on), which is the most direct and confident
thing you can do. Reserve animated reveals for the single most important text element.

### Lower thirds from the same pack
Lower thirds (name + title overlays) that look like they came from a Motion Bro pack.
The specific tell: a colored accent shape, a thin line, the name in a medium sans-serif,
the title below in lighter weight. This exact format is on thousands of videos.

**Fix:** Design lower thirds for the specific video. The font, weight, color, and position
should follow from the video's visual language, not from a pack.

### Transitions that try too hard
Spin transitions, glitch transitions, zoom-push transitions, light-leak transitions. Each
one announces itself. When a transition is noticeable, it failed.

**Fix:** Cut (the absence of transition) is almost always correct. A dissolve is appropriate
for time passing. Everything else requires a specific reason.

### The stock B-roll problem
Generic B-roll inserted wherever the edit needs coverage:
- Hands typing on a keyboard
- Coffee being poured into a cup
- Two people nodding in a meeting
- A person looking at their phone and smiling
- City timelapse
- Plant in an office

These exist in millions of corporate videos. When viewers see them, they stop paying
attention because they've processed this footage 400 times before.

**Fix:** B-roll should show the specific thing — the actual product being used, the actual
people involved, the actual place. Generic B-roll is a placeholder that never got replaced.

---

## AI voiceover slop

AI text-to-speech has improved significantly, but specific tells remain.

### Wrong syllable stress
AI stresses syllables based on statistical patterns, not on meaning. The result is
sentences where emphasis lands on the wrong word:

"We BELieve in the POWER of innovation" instead of "We believe in the POWER of innovation"
"Our TEAM is dedicated to your SUCCESS" instead of "Our team is dedicated to YOUR success"

**Check:** Read the script aloud yourself, noting where you naturally stress. Compare to
the AI output. Stress differences are audible within 5 seconds.

**Fix:** Most TTS systems accept SSML (Speech Synthesis Markup Language) or punctuation
cues for stress. Use `<emphasis>` tags or ALL CAPS in systems that respect them.

### Unnatural pause placement
AI pauses at punctuation, not at meaning. Commas produce equal pauses regardless of
whether the pause serves the sentence. Long sentences get no breathing room. The result
sounds like someone reading a teleprompter without understanding it.

**Fix:** Rewrite sentences for the spoken register. Shorter sentences. Dashes and line
breaks where you want pauses. Read the script aloud yourself first — if it's hard to
say naturally, it'll be hard to hear naturally.

### Too-consistent volume and pace
Real speech has variation — the voice drops at the end of a point, rises before a question,
speeds up through a list, pauses before something important. AI voiceover maintains
consistent pace and volume throughout, which reads as robotic even when individual
words are rendered correctly.

**Fix:** Break the script into sections. If your TTS allows speed and volume controls,
vary them deliberately. Alternatively: hire a human narrator. For anything that matters,
the voice is a brand element, not a production line item.

### Over-articulated consonants
AI voices frequently over-articulate consonants — Ts, Ds, Ps pop more than natural speech.
It sounds like someone enunciating for a diction exercise, not speaking to another person.

**Check:** Listen through headphones. Focus on hard consonants. If they're popping
noticeably, the voice is over-articulated.

**Fix:** This is usually a model selection issue. Try different voices in the same system.
More "casual" or "conversational" voice presets are usually better than "professional."

---

## Corporate/marketing video structure slop

These patterns appear in AI-assisted and human-made corporate video alike — but AI
generation defaults to them reliably.

### The problem-agitate-solution structure, always
Video 1: "You're struggling with X (show person frustrated). It doesn't have to be this
way. Introducing [Product]." Video 2: same. Video 3: same. When every piece of content
follows this structure, the structure becomes invisible — and so does the content.

**Fix:** Match structure to content and audience. A testimonial has a different structure
from a product explanation. A tutorial has a different structure from a brand film. The
PAS structure works once; after that it's a template.

### The stats montage
Several statistics displayed in sequence, each with an animation, implying importance
through quantity. "10M users. 99.9% uptime. 150 countries. $2B processed." When statistics
are listed without context or relationship, they communicate nothing except that someone
collected them.

**Fix:** One specific, credible statistic with context beats four floating numbers.
"$2B processed — that's 400,000 small business invoices paid on time" is a claim. Four
numbers in a row is a template.

### The aspirational lifestyle montage
Slow motion footage of people looking happy, laughing in fields, running on beaches,
holding coffee cups while staring thoughtfully out windows. This exists because someone
decided the video needed to feel good. It achieves the feeling of "having watched an
advertisement" and nothing more.

**Fix:** Show what the product actually does for a specific person in a specific situation.
The aspiration should come from that specificity, not from generic happiness footage.

### End card with every social icon
Instagram, Facebook, TikTok, YouTube, LinkedIn, Twitter/X, Pinterest — all the icons in
a row, all equally sized, all pointing to handles that may or may not be active. Copied
from a template because "end cards should have social links."

**Fix:** Show only platforms you're actually active on with a reason to follow. One platform
with a specific reason ("daily behind-the-scenes on Instagram") beats six icons that lead
nowhere interesting.

---

## Diagnosis checklist for video

**AI-generated footage:**
1. Watch at 0.25x — does finger count or facial structure change?
2. Do any background elements shift or flicker?
3. Do clothes and hair follow physics?
4. Is camera movement the slow zoom default?
5. Is color grading teal/orange cinematic default?

**AI voiceover:**
1. Read the script aloud. Where do you stress? Does the AI match?
2. Is pace consistent throughout, or does it vary with meaning?
3. Are consonants over-articulated?

**Motion graphics:**
1. Does every element use the same animation?
2. Is there a reveal wipe on every text element?
3. Do transitions announce themselves?

**Structure:**
1. Is the structure problem-agitate-solution again?
2. Are statistics displayed without context?
3. Is B-roll specific to this product/story, or is it generic?
