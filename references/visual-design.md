# Visual Design Slop Reference

Covers: websites, landing pages, app UIs, posters, menu cards, social graphics, decks,
marketing materials, packaging — anything primarily consumed through sight.

Slop in visual design is the accumulation of trends that became defaults. Each item on this
list was once a real design choice; now it's what you get when you don't make a choice.
The goal is not to be anti-trend. It's to identify every element that exists because it was
the path of least resistance, and replace it with something that exists because someone decided it.

---

## Layout and structure

### Cookie-cutter section order
Hero -> Features (3 columns) -> How it works -> Testimonials -> Pricing -> FAQ -> CTA.
Recognizable as a template before reading a single word.

**Fix:** Ask what sequence of understanding the reader actually needs. The answer is specific
to the product and audience. Sometimes proof before pitch. Sometimes a single use case
before any feature list. The template order is never the right answer; it's just an answer.

### Everything centered
Center-aligned layouts feel like PowerPoint slides. Centering every element removes
visual flow — there's no direction of travel, nothing to anchor the eye.

**Fix:** Establish a grid edge. Align most elements to it. Reserve centering for elements
that need ceremony — a single stat, an isolated pull quote, a logo.

### Uniform huge padding
So much whitespace that the content floats in a void. AI-generated layouts optimize for
the screenshot aesthetic, not the reading experience. Real whitespace groups related
elements and separates different ones. Uniform huge margins do neither.

**Fix:** Reduce outer margins. Increase internal spacing between related elements.
Proximity communicates relationship. Distance communicates separation. Use both.

### Section fade-outs
Content that dissolves into transparency at the bottom of a section. It has no information
value and confuses the boundary between sections.

**Eliminate it.** Use a clear edge, a divider, or a background color change. Never a fade.

### Bento grid as decoration
Bento grids that exist to signal "organized" rather than to present related content.
When every cell is the same size and contains one icon and two lines of text, it's
a grid of boxes, not a grid of meaning.

**Fix:** Each cell's size should reflect the weight of its content. If everything is equal
importance, a list serves better than a grid.

---

## Color

### Purple-to-blue gradient as background
This gradient — and its family: teal-to-green, indigo-to-cyan, orange-to-pink — is the
single most recognizable mark of AI-generated design in 2024-2025. It signals "I didn't
make a color decision" more loudly than any other single element.

**Eliminate it.** Pick one color. Know why you picked it. Build a palette from that decision.
If you're using a gradient, it should be between two colors you chose deliberately, with a
reason for the direction and the stops.

### Gradient blobs / ambient orbs
Soft, blurred ellipses in complementary colors sitting in the background of every section.
They are decoration without meaning. When every section has one, they read as filler,
which they are.

**Eliminate them.** If depth is needed, use real texture, photography, or illustration with
actual content. A colored ellipse that exists only to fill space should not exist.

### Three-slot palette applied mechanically
Brand Primary on headings. Neutral on backgrounds. Brand Secondary on accents. Applied
uniformly by rule, never by judgment. No variation, no surprise, no breathing.

**Fix:** Color should create zones, rhythm, and hierarchy — not just comply with a spec.
Introduce a tint, a dark variant, an unexpected accent. Use color to make decisions, not
to execute a template.

### Noise overlay on everything
Semi-transparent grain over every surface to simulate texture and depth. When it's
everywhere, it has zero effect. Noise is only readable relative to something smooth.

**Fix:** Apply texture to specific surfaces where it earns its place. Remove it everywhere
else. If you can't say why a specific element has grain, it doesn't.

---

## Typography

### Monospace used decoratively
Monospace fonts on headings, section numbers, labels, or any display text to signal
"technical" or "modern." A font choice that's a costume is not a design choice.

**Eliminate decorative monospace.** Monospace is for code, terminal output, tabular data,
and anything that needs character-level alignment. If you're using it because it looks
technical, that's the tell.

### Letter-spacing cranked on headings
Wide tracking on display text — especially all-caps labels — has become the universal
signal for "premium." Applied to everything, it signals nothing.

**Fix:** Default or tight tracking at display sizes. Reserve wide tracking for small-size
all-caps labels where it aids legibility at small sizes. Never as an aesthetic default.

### Body text too small to read
13-14px body text, 10-11px captions, light gray on white. Looks clean in a screenshot.
Requires effort to read at a desk. AI optimizes for the preview, not the experience.

**Fix:** Body text: 15-16px minimum. Supporting text: 13px minimum with adequate contrast.
If the design only looks right at a distance, it doesn't look right.

### Every heading bolded, same weight
No actual hierarchy. Bold heading, Regular body, Medium label — applied uniformly. Nothing
looks more important than anything else because the weight never changes.

**Fix:** Establish a real type scale where H1 and H2 are obviously different without reading
the words. Use size, weight, and spacing together. Not just weight.

### Emphasis applied to 30% of body text
Bolding a phrase in almost every sentence to "help scanners." When a third of the text is
emphasized, none of it is.

**Fix:** Bold the single most critical phrase per section. If everything needs emphasis,
the structure is wrong — fix the structure.

---

## UI patterns

### Glassmorphism on every surface
Frosted-glass panels everywhere. This was a deliberate aesthetic choice when rare; it became
an AI default and now reads as "this was generated."

**Fix:** Solid surfaces for primary content. Glassmorphism only for elements that genuinely
float above and overlap content — a dropdown, a floating card, an overlay. If the element
doesn't float, it doesn't need glass.

### Maximum border-radius on everything
24px+ radius on every card, pill-shaped buttons, every container rounded to the edge of
its content. This was a trend; it is now a template default.

**Fix:** Choose a radius that fits the brand register and apply it consistently. Sharp
corners for precision/authority. Gentle rounding for approachability. Never uniform maximum
radius on every element regardless of what it is.

### Scroll-triggered animations on every element
Everything fades in, slides up, or scales as the user scrolls. When every element
animates, the page feels like it's constantly fighting for attention and nothing lands.

**Fix:** Animate only elements where motion communicates something — a transition of state,
a cause-effect relationship, an entrance that matters. Default to static. If you're animating
more than 10-15% of elements, you're using animation as decoration, not communication.

### Animated counter stats
"10M+ users" counting up on scroll. "99.9% uptime" ticking to its value. This was a
trick once. Now it's a cliché that broadcasts template origin.

**Fix:** Present real statistics statically with graphic weight. If the stat isn't real,
remove it — fake numbers presented with animation are worse than no numbers.

### Identical testimonial cards
3-4 cards, each: circular avatar photo, 5-star rating, 2 sentences of generic praise,
name and company title. When the testimonials look like they came from a form, the reader
doesn't believe them — because this layout is used for invented testimonials constantly.

**Fix:** Fewer, more specific testimonials. Include a named, specific result. Vary the
format. One long quote is more credible than four short ones that all sound the same.

### "Trusted by" logos nobody knows
A row of greyscale logos below the hero. When the reader doesn't recognize any of them,
the section says "I'm following a template" more than "I have credibility."

**Fix:** Only run this section if the logos are recognizable to the actual target audience.
Otherwise: a specific named case study, a quote with a result, or nothing.

### Feature grid: floating icon, label, 2 sentences
3 or 6 cards with emoji/icon, feature name, and two vague sentences describing what it does.
This format is so overused that readers skip it entirely.

**Fix:** Show instead of describing. A small visual, a real example, a specific before/after,
a number. The 2-sentence description of a feature tells the reader less than one real example.

---

## Imagery

### Stock humans
Overly polished, perfectly diverse groups smiling at laptops in modern offices. These
communicate "I needed a person in this section" and nothing else.

**Fix:** Real photos of actual users, the actual team, the product in actual use. If budget
prevents that: illustration, or no people. Stock humans make everything look fake because
readers have seen these exact photos on 400 other sites.

### Product mockup as hero image
A tilted screenshot of the product UI with a soft drop shadow, floating as the hero visual.
Now universal. Invisible.

**Fix:** Show what the user achieves, not the tool. The person buying a fitness app doesn't
want to see the app's UI — they want to see themselves using it.

---

## Copy in visual contexts

### Generic headline
"The all-in-one platform to revolutionize your workflow."
Could be any product. Communicates nothing about who it's for, what problem it solves, or
why this product and not a competitor.

**Fix:** Name the specific person, the specific problem, the specific result.
"For restaurateurs who lose evenings to inventory: 20-minute weekly stocktake."
Specific, complete, credible.

### "Get Started" CTA
The most common button label on the web. Zero psychological pull. Tells the user nothing
about what happens when they click.

**Fix:** The CTA should complete "I want to ___." "Start my free trial." "See my pricing."
"Book a 15-minute demo." "Get Started" is not a call to action; it's a placeholder.

### Adjective-first feature headings
"Powerful analytics." "Seamless integrations." "Blazing-fast performance."
Every product uses these adjectives. They've lost all meaning.

**Fix:** Replace the adjective with the specific thing. "See where users drop off, not just
where they go." "Connect 200+ tools in under 10 minutes." Specifics > adjectives, always.
