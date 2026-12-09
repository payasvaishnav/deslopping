# Image Prompting Reference

Covers: writing prompts for Midjourney, DALL-E, Stable Diffusion, Flux, Firefly, and
similar tools to avoid aesthetic defaults and get images that look motivated rather than
algorithmically averaged.

The core problem is not that AI makes bad images. It's that AI makes the *same* image.
Every unspecified variable in a prompt gets filled with the statistically most common
answer — which is always the aesthetic default from `ai-imagery.md`. To avoid defaults,
you have to specify the variables the AI would otherwise decide for you.

---

## The variables AI decides when you don't

For any image, AI is making decisions about all of the following. If you don't specify
them, it picks the most common answer from training data:

| Variable | AI default | What it looks like |
|---|---|---|
| Light direction | Dramatic golden-hour rim light | Cinematic glow from behind/side |
| Light quality | Soft, flattering, diffuse | No harsh shadows, skin looks good |
| Time of day | Golden hour (5-7pm) | Warm, long shadows, everything glowing |
| Background | Soft bokeh blur | Subject isolated, context removed |
| Lens | Medium telephoto, wide aperture | Background blurred, subject compressed |
| Camera angle | Eye level, slightly idealized | Nothing uncomfortable or unusual |
| Composition | Rule of thirds, subject centered-ish | Balanced, pleasant, forgettable |
| Color grading | Cinematic teal/orange | Cooler shadows, warmer skin |
| Expression | Pleasant, neutral-positive | "Looks nice" but not specific |
| Diversity | Perfect representation spread | Assembled, not found |

**Fix:** Specify every one of these deliberately. If you don't have an opinion on some,
make one up. Any specific answer is better than the default.

---

## Rewrite strategies

### Strategy 1: Specify the light source, not the mood

Mood words (`dramatic`, `moody`, `atmospheric`, `cinematic`) are interpreted by the AI
as permission to apply its cinematic default.

**Instead, name the actual light source and its position:**

| Mood word | Replace with |
|---|---|
| "dramatic lighting" | "single bare bulb overhead, hard shadows" |
| "moody" | "overcast flat light, no visible shadows" |
| "warm and cozy" | "tungsten lamp to camera right, cool window light from left" |
| "professional" | "softbox at 45 degrees, fill card opposite" |
| "atmospheric" | "street lighting at night, mixed sodium and LED color temperature" |
| "natural light" | "north-facing window, soft diffuse, 10am winter" |

### Strategy 2: Specify the lens and distance

"Portrait" tells the AI to use a flattering telephoto with bokeh. If that's not what you
want, say what you actually want.

- `85mm f/1.8` → classic portrait compression, background blur
- `35mm f/8` → street photography, sharp context visible
- `24mm close` → slightly distorted, environmental, wide
- `50mm f/2` → closest to human eye, natural rendering
- `macro` → extreme close-up, texture dominant
- `telephoto compressed` → flattened space, distant subject
- `wide angle, low angle` → imposing, environmental

### Strategy 3: Reference a photographer, not a vibe

Vibe words (`editorial`, `cinematic`, `documentary`, `fine art`) are approximated. A
specific photographer's style is encoded in training data with much more precision.

| Vibe | Photographer reference | What you actually get |
|---|---|---|
| "documentary, real" | Martin Parr | Flash, saturated, slightly uncomfortable social observation |
| "quiet, intimate" | Rinko Kawauchi | Pastel, domestic, soft light, small moments |
| "urban, layered" | Saul Leiter | Painterly, through glass, abstracted New York |
| "environmental portrait" | Annie Leibovitz | Subject in their world, wide, specific location |
| "street, candid" | Henri Cartier-Bresson | Black and white, geometry, decisive moment |
| "clinical, forensic" | Taryn Simon | Flat light, deadpan, institutional |
| "nostalgic, warm" | Stephen Shore | Deadpan color, American vernacular, Kodachrome palette |
| "food, real" | Rinze van Brug | Imperfect, natural light, food looks edible |

You can combine: "Rinko Kawauchi meets Martin Parr — quiet domestic scene but slightly
uncomfortable, flash from camera" is a specific instruction, not a vibe.

### Strategy 4: Specify the film stock or camera

Film stocks encode color palette, grain, contrast, and dynamic range. They are more
specific than any mood word.

| Film stock | Character |
|---|---|
| Kodak Portra 400 | Warm, slightly overexposed, creamy skin, low grain |
| Fujifilm Velvia | Saturated, high contrast, greens and blues |
| Kodak Tri-X 400 | High contrast B&W, visible grain, classic photojournalism |
| Ilford HP5 | Softer B&W than Tri-X, slightly lower contrast |
| Kodak Ektar | Saturated color, medium grain, vivid reds |
| Fujifilm Pro 400H | Pastel, airy, slight blue cast, popular for portraits |
| Cinestill 800T | Tungsten-balanced, red halation around lights, night photography |

Camera generations also carry aesthetics:
- "iPhone 6 snapshot" → specific digital noise, high-contrast processing
- "1990s disposable camera" → cyan cast, heavy grain, slightly unsharp
- "1970s Polaroid" → high contrast, faded, square format

### Strategy 5: Describe the scenario specifically enough that there's one reading

Vague scenarios get default interpretations. Specific scenarios force a specific image.

| Vague | Specific |
|---|---|
| "woman working at a laptop" | "woman in her 50s reviewing a printed spreadsheet at a small kitchen table at 7am, coffee mug leaving a ring on the paper, north-facing window light, still in pajamas" |
| "startup team" | "three people, two in their late 20s and one in their 40s, in a small office with exposed brick, one standing looking at a whiteboard with handwritten notes, two sitting with laptops, 2pm fluorescent and window mix" |
| "food photography, coffee" | "single espresso in a small white cup on a worn wooden counter, natural side light, slight steam, spilled grains visible next to the cup" |
| "product shot" | "the product on a crumpled piece of kraft paper against a painted white wall, one shadow from direct window light, nothing else in frame" |

### Strategy 6: Specify imperfection deliberately

The AI default is a technically perfect image. Perfect is average. Imperfection is specific.

Imperfection prompts that work:
- `slight motion blur on hands`
- `subject slightly out of focus, background sharp`
- `overexposed highlights`
- `shadows that obscure part of the face`
- `asymmetric composition, subject far left`
- `visible film grain`
- `lens flare from the light source`
- `subject mid-blink`
- `caught between expressions`
- `documentary snapshot, not posed`
- `subject unaware of camera`

### Strategy 7: Negate the defaults explicitly

Midjourney and DALL-E both respond to negative prompts. Use them to cut the defaults:

Midjourney: append `--no bokeh, golden hour, gradient background, smiling, studio lighting`

DALL-E / GPT-4o: "Do not use: bokeh background, golden-hour lighting, cinematic color
grading, symmetrical composition, or the subject smiling directly at camera."

Flux / SD: `negative_prompt: "bokeh, golden hour, studio light, centered composition,
perfect skin, gradient background, stock photo, corporate"`

---

## For specific use cases

### Product images

Default: product centered on white or gradient, studio lit, shadow below.

**Better:** Shoot (or prompt) in context. Where does someone actually use this product?
What does the environment around it look like? Imperfect context is more credible than a
clean studio.

Prompt structure: `[product] on [specific surface with texture/wear], [specific light
source and direction], [specific surrounding context], [camera angle that shows the
product's actual scale], [film stock or camera type]`

Example: `a small glass bottle of hot sauce on a cluttered kitchen counter, single window
from the left, oil stains visible on the tile backsplash, shot from above at 60 degrees,
Kodak Ektar color`

### People / team photos

Default: diverse group smiling at camera, modern office, soft light, everyone arranged neatly.

**Better:** A specific moment. A specific task. A specific location that tells you something.

Prompt structure: `[number] people [specific ages/descriptions], [specific activity — not
"working"], [specific location with detail], [specific time and light], [camera style]`

Example: `two people in their early 30s reviewing a large printed floor plan spread across
a folding table in a half-finished space, construction mess in the background, one pointing
at the plan, overhead fluorescent with a gap in the lights, documentary snapshot style,
35mm`

### Food photography

Default: perfect, saturated, plastic. Steam is too perfect. Everything is too arranged.

**Better:** Specify the imperfections. Real food has odd angles, asymmetric portions,
sauce that's slightly run.

Add to any food prompt: `imperfect plating, natural window light, slight steam dissipating,
crumbs on the surface, eaten from one side, shot from low angle with shallow depth of field`

Avoid: `professional food photography, studio lighting, perfect presentation, saturated colors`

### Architectural / space photography

Default: golden hour exterior, wide angle, perfectly symmetrical, no people.

**Better:** Specify the time (not golden hour), the weather (overcast, grey, rainy), the
viewpoint (ground level, oblique, through something), the presence of people in context.

---

## What to do when a prompt keeps defaulting

If multiple attempts return the same aesthetic:

1. **Add specificity to the scenario** — not to the style. More detail about what's happening
   in the image usually forces a more specific rendering than more style words.

2. **Use a photographer reference** instead of mood words. If "moody urban" keeps giving
   you neon reflections on wet streets, try "Saul Leiter, overcast, 1950s New York."

3. **Negate the defaults explicitly** in the negative prompt.

4. **Change the camera** — specifying a specific film stock or camera type often shifts
   the whole color world and aesthetic in a way mood words can't.

5. **Change the light source** — this is the single variable that changes an image's feel
   the most. If the image looks cinematic, name a specific ordinary light source (desk lamp,
   fluorescent, north window) and the cinematic default breaks.
