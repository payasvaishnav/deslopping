# Physical Design Slop Reference

Covers: printed menus, posters, flyers, packaging, business cards, signage, brochures,
event materials — anything that gets printed and physically handled.

Physical design has constraints AI doesn't know exist: bleed, margins, safe zones, CMYK
color, paper stock, print resolution. AI-generated print design is built for the screenshot.
It falls apart when it hits paper. Beyond the technical failures, it has its own aesthetic
defaults separate from web design — driven by Canva template culture, Freepik asset packs,
and the visual language of "modern small business."

---

## Technical failures — these make the file unprintable

### Wrong color mode
AI design tools work in RGB. Print requires CMYK. Colors that look vibrant on screen —
especially neons, saturated purples, electric blues — shift significantly when converted.
Deep blacks require a CMYK mix (C:60 M:40 Y:40 K:100), not RGB black.

**Fix before sending to print:** Convert to CMYK in Illustrator or InDesign. Check that
no color is specified as RGB. Proof on a calibrated monitor or request a physical proof.

### No bleed
AI-generated layouts treat the edge of the artboard as the edge of the design. Print
requires 3-5mm bleed — background color and imagery must extend beyond the trim line or
you get white edges when the cutter is off by a fraction.

**Fix:** Extend all background elements to at least 3mm past the trim edge. Keep important
content (text, faces, logos) at least 5mm inside the trim line.

### 72dpi resolution
Screen-optimized images at 72dpi print blurry. Print requires 300dpi at the final output
size. An image that looks sharp at 1200px wide on screen will print at roughly 4 inches at
300dpi — nowhere near a poster.

**Fix:** Source images at minimum 300dpi at the intended print size. For large-format
(posters, banners), 150dpi is acceptable. Never upscale a low-res image to meet the
requirement — the blurriness just becomes larger blurriness.

### Fonts not embedded or outlined
AI-generated designs reference system fonts. If the font isn't embedded or outlined before
export, the printer's machine substitutes a default.

**Fix:** Outline all text before exporting to PDF, or embed fonts. In Illustrator: Type >
Create Outlines. In InDesign: check Embed All Fonts in export settings.

---

## Menus

### The minimalist restaurant template
Cream or off-white background. Thin serif font (Cormorant Garamond, Playfair Display,
or similar). Two columns. Categories in spaced small caps. Each item with a dotted leader
to the price. This exact layout is on thousands of menus. It signals "made in Canva" before
the food is even read.

**What actually differentiates a menu:** A specific decision about what the menu is *for*.
A counter-service menu reads differently from a tasting menu. A food truck menu that's also
a poster has different priorities. The typography, the information density, the hierarchy
should all follow from the specific context, not from "restaurant = elegant serif on cream."

### Every item described the same way
"Pan-seared salmon with a lemon butter sauce, served on a bed of seasonal vegetables."
"House-made tagliatelle with a slow-cooked ragù, finished with aged parmesan and fresh basil."
Every description uses the same formula: protein + preparation + sauce + surface + garnish.
The language flattens every dish into the same register.

**Fix:** Write descriptions from the dish outward. Some dishes need no description — the
name is enough. Some need context (a regional dish unfamiliar to the audience). Some need
a single detail that makes you taste it ("made with our neighbor's eggs"). AI writes
descriptions for every item regardless of whether the description earns its space.

### Category overload
Starters, Soups, Salads, Mains, Pasta, Pizza, Sides, Desserts, Beverages, Non-Alcoholic
Beverages, Coffee, Tea. Twelve categories for 30 items creates as much friction as no
categories. AI organizes everything because organizing things is a task with a clear output.

**Fix:** Combine what belongs together. Merge categories until each one has at least 4
items. If a category has 2 items, those items belong in the adjacent category.

### "Drizzled," "nestled," "accompanied by"
Food writing vocabulary that signals template: drizzled, nestled, accompanied by, finished
with, served alongside, topped with, garnished with, presented with. Every menu uses these.
They mean nothing specific about the food.

**Fix:** Use the actual cooking term or drop the description. "Sauce" not "drizzled with."
"Pickled" not "accompanied by our house-made pickles." If the preparation is worth noting,
name it precisely.

### Allergen icons as decoration
Rows of icons (GF, V, VG, N, DF) next to every item, in sizes too small to read without
leaning in. AI adds these because completeness is the default. They create visual noise and
often aren't accurate because they're applied by template, not by knowledge of the dish.

**Fix:** Allergen information belongs in a clear system — either a legend at the bottom,
a separate page, or a QR code to a full allergen guide. Decorative icon rows that nobody
can read don't serve the purpose.

---

## Posters

### Centered everything, three tiers of text
Headline centered at 60pt. Subtitle centered at 24pt. Details centered at 14pt. White on
dark. This is the event poster as generated by any AI design tool or Canva template. No
hierarchy beyond size. No tension. No reason to look at it longer than 2 seconds.

**Fix:** Establish a grid. Decide what someone reads first, second, third — and make that
choice visible. The most important information should take up the most space, not just be
the biggest text.

### Too many fonts to signal "designed"
Three or four different typefaces on one poster to create "visual interest." The result
is a poster that looks like it couldn't decide what it was. AI conflates variety with design.

**Fix:** One typeface family, two weights. If you need a second typeface, it should be
doing something the first can't — a display face for the headline, a text face for the
details. Never more than two.

### Background photo with text directly on it
An image behind text with no treatment — white text floating over a busy photo. Readable
in some spots, invisible in others, depending on where the image falls.

**Fix:** Text needs a surface. Options: a solid band of color, a semi-transparent overlay,
the photo cropped so the text sits in a deliberately plain area, or a duotone treatment
that creates a consistent field. Any of these is a decision. Text directly on a photo is
the absence of one.

### Every element the same visual weight
When headline, date, venue, and ticket info are all approximately the same size, the reader
doesn't know where to start. AI fills the page with information at equal weight because
equal feels "organized."

**Fix:** One thing should be unmistakably the most important. Date and venue are
infrastructure — present but not featured. Ticket info and CTA are action items — they need
their own treatment. The headline/name/event is the product — it earns the most space.

### Generic decorative elements
Thin geometric lines, corner brackets, decorative dividers, abstract shapes. These exist
because a blank area felt unfinished. AI fills space with decoration that has no content.

**Fix:** Empty space is a design decision. If the space feels wrong, the problem is usually
hierarchy or proportion, not missing decoration. Add decoration only when it carries meaning
(a category label, a structural divider, a thematic illustration).

---

## Packaging

### Clean-label default
White background. Product name in a large sans-serif. One or two ingredients listed large.
Minimal everything. This was a differentiating aesthetic in 2015. It is now the default for
every new packaged food brand, supplement, and personal care product. It no longer
communicates "honest" — it communicates "made with a template."

**Fix:** The packaging should communicate something specific about the brand — where it comes
from, what makes it different, who makes it. If the brand has no specific answer, that's the
real problem.

### Bullet claim rows
"Natural • Vegan • Gluten-Free • Non-GMO • Cruelty-Free" in a row across the front panel.
Every brand makes these claims. When everyone says the same things, the claims mean nothing.

**Fix:** Lead with the most specific, most credible claim — the one you can back up with
something concrete. "Cold-pressed in small batches in Nashik" is specific. "Natural" is not.

### Lifestyle photo that looks like every other brand
A flat-lay on a marble surface. A hand holding the product against a white background.
A "golden hour" outdoor shot. AI-generated lifestyle photography looks like a mood board,
not a brand.

**Fix:** Shoot the product in its actual use context — the specific, slightly imperfect
real context, not a sanitized aspirational one.

### Fake artisan signals
Hand-lettered fonts that are clearly digital. "Est. 2024" with a stamp graphic. Kraft
paper texture. Illustrations from stock packs. These are costumes — they signal artisan
without the product or brand having any artisan quality.

**Fix:** If the brand is genuinely artisan, the design earns these elements by being
consistent with everything else about the brand. If it isn't, these elements are dishonest
and readers can usually tell.

---

## Business cards

### Both sides filled to capacity
AI fills every available surface. A business card crammed with logo, name, title, company,
phone, email, website, LinkedIn, Instagram, and a QR code on each side communicates anxiety,
not confidence.

**Fix:** One side: name, role, one contact method. The second side is optional — use it only
if something genuinely earns the space (a visual, a single strong statement, the product
itself).

### QR codes to the homepage
A QR code on a business card that opens the main website. This is redundant — the website
URL is already on the card, and anyone who wants to visit it will type it. The QR code
takes up space without adding a capability.

**Fix:** A QR code justifies itself only when it links to something a typed URL can't reach
— a specific landing page, a demo video, a booking link. Otherwise, remove it.

---

## The print-specific meta-pattern

Print is permanent. When a poster goes up or a menu gets laminated, the mistakes stay.
AI-generated print design has two distinct failure modes: **technical** (the file won't print
correctly) and **conceptual** (the design exists for the screenshot, not for the hand holding it).

Before approving any print design:
1. Is it in CMYK at 300dpi with bleed?
2. If it were on actual paper, what would someone pick up from it?
3. Does any element exist only because the template had space for it?
4. Can the target audience read it at the actual viewing distance?

A poster read from 3 meters needs different type sizing than a business card read from 30cm.
AI doesn't know the viewing distance. The designer has to know it and design for it.
