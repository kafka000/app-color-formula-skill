# Creative element invention + Asset generation pipeline

Two capabilities the forward formula currently lacks:

1. **Inventing novel design elements** — going beyond "correct" to "creative"
2. **Decomposing a page into individual asset prompts** and building a multimodal resource pipeline

This file covers both.

---

## Part 1 — Creative element invention

### The problem with "correct but boring"

The parameter scales (WEIGHT, ROUNDNESS, etc.) produce technically correct design systems. But they produce EXPECTED design systems. A Fintech app gets moderate corners, medium weight fonts, calm motion — and looks like every other Fintech app.

Premium apps don't just follow rules — they break ONE rule creatively while respecting all others. That one break becomes the app's signature. The challenge is knowing WHICH rule to break and HOW.

### The signature element method

Every memorable app has exactly one "signature element" — a single design choice so distinctive that users remember the app by it, not by its color or font.

```
App              Signature element                         Which rule it breaks
───────────────  ─────────────────────────────────────     ──────────────────────
Calm             Slow full-screen nature animation         MOTION way higher than Zen mood suggests
Duolingo         Mascot that reacts to your behavior       ORNAMENT at 10 in a learning context
Cash App         Giant dollar amount dominates screen      DENSITY inverted — one element, max size
Revolut          Card that you can physically flip         DIMENSION added (3D in a 2D system)
Strava           Activity map as hero (not a number)       HERO TYPE changed from data to geography
Headspace        Hand-drawn wobbly illustrations           TEMPERATURE maxed despite calm mood
```

Pattern: the signature element takes ONE parameter scale and pushes it to an extreme that contradicts what the mood profile would normally suggest — while keeping all other scales stable.

### How to derive a signature element

Given a mood profile and the app's core action, follow this process:

**Step 1 — Identify the core loop**

What does the user do MOST in this app? Not the most important action — the most FREQUENT one.

```
App type           Core loop
──────────────     ────────────────────────────
Meditation         Start a session → breathe → finish
Fitness tracking   Complete workout → see stats
Note-taking        Open → write → close
Finance            Open → check balance → close
Social             Scroll → react → scroll
Food delivery      Browse → add to cart → checkout
```

**Step 2 — Find the emotional peak**

In the core loop, which moment has the strongest emotional charge?

```
Meditation:    The moment you start breathing (transition from chaos to calm)
Fitness:       The moment you finish (accomplishment)
Note-taking:   The moment you find the right note (relief)
Finance:       The moment you see the balance (reassurance or anxiety)
Social:        The moment someone reacts to YOUR post (validation)
Food delivery: The moment you confirm the order (anticipation)
```

**Step 3 — Match the peak to a sensory channel**

Emotional peaks are expressed through one of 6 sensory channels. Pick the channel that amplifies the emotion:

```
Channel          Best for                          Implementation
───────────────  ──────────────────────────────    ─────────────────────────────
VISUAL SIZE      Accomplishment, impact, wealth     Oversized number, expanding animation
VISUAL MOTION    Calm, flow, transition              Breathing circle, flowing particles
VISUAL TEXTURE   Warmth, organicness, craft          Hand-drawn elements, paper grain
SPATIAL DEPTH    Discovery, immersion, premium       Parallax, card flip, 3D tilt
TEMPORAL RHYTHM  Anticipation, progress, ritual      Countdown, pulse, step-by-step reveal
COMPOSITIONAL    Surprise, delight, playfulness      Off-grid element, broken symmetry, overlap
```

**Step 4 — Generate the signature concept**

Combine: [core loop peak emotion] + [sensory channel] + [mood profile constraint]

Template:
```
"At the moment of [PEAK EMOTION], the user experiences [SENSORY CHANNEL]
through [SPECIFIC ELEMENT], while the rest of the UI stays [MOOD PROFILE]."
```

Examples:

```
Meditation app (Zen mood):
  Peak: starting to breathe (transition to calm)
  Channel: VISUAL MOTION
  → "At the moment breathing begins, a soft circle expands and contracts 
     in sync with the breath guide, while the rest of the UI stays 
     minimal and still."
  Signature: Breathing circle — MOTION pushed from Zen's default 2 to 7,
             but ONLY for this one element.

Finance app (Fintech mood):
  Peak: seeing the balance (reassurance)
  Channel: VISUAL SIZE
  → "At the moment of opening, the balance number counts up from 0 to 
     the real value over 800ms, occupying 40% of the screen, while the 
     rest of the UI stays composed and structured."
  Signature: Counting balance — size and motion amplified for one element.

Food delivery app (Social/Warm mood):
  Peak: confirming order (anticipation)
  Channel: TEMPORAL RHYTHM
  → "At the moment of order confirmation, a playful step-by-step 
     animation shows the food being prepared, with each stage revealed 
     one at a time like unwrapping a gift, while the rest of the UI 
     stays warm and simple."
  Signature: Order journey animation — ORNAMENT spiked at one moment.
```

**Step 5 — Constraint check**

The signature element must pass these 3 tests:

```
1. ISOLATION: Does it affect only 1 element / 1 moment? 
   If it changes the whole page → it's not a signature, it's a theme change. Reject.

2. CONTRAST: Does it visually stand out from the rest of the UI?
   If you removed it, would the page still function? Yes → it's a bonus, not a crutch. Good.

3. COHERENCE: Despite breaking a scale value, does it still use palette colors?
   The signature element may push MOTION or SIZE to extremes,
   but it must NOT introduce a new color. It stays in the palette.
```

### Signature elements for each mood profile

Pre-seeded ideas organized by mood. These are starting points — customize based on the specific app:

**Sport/Energy mood — signature candidates:**
- Hero stat that pulses on personal record
- Achievement badge with particle explosion animation
- Progress ring that fills with a satisfying elastic snap
- Route map as hero visual (replacing the generic number)

**Fintech/Trust mood — signature candidates:**
- Balance that counts up on page open
- Transaction list with subtle color-coded left borders (green income, neutral expense)
- Card widget that tilts with phone gyroscope
- Monthly graph that draws itself left-to-right on appear

**Social/Warm mood — signature candidates:**
- Avatar ring that glows when user is online
- Message bubble that slightly bounces on receive
- Photo grid with one image breaking the grid alignment
- Reaction animation that's oversized for 500ms then shrinks to normal

**Zen/Minimal mood — signature candidates:**
- Single breathing circle on home screen
- Background color that shifts with time of day (dawn warm → noon neutral → evening cool)
- Text that fades in word-by-word instead of all at once
- A single decorative stroke that moves at glacial speed

**Luxury/Dark mood — signature candidates:**
- Gold shimmer that sweeps across the hero on page load
- Card that reveals content as you scroll (masked reveal)
- Typography that tracks out on hover (letter-spacing animation)
- Subtle texture that shifts with scroll position

**Playful/Youth mood — signature candidates:**
- Mascot character that peeks from screen edge
- Confetti burst on achievement
- Cards that tilt slightly at random angles (controlled chaos)
- Sticker-like decorative elements that feel "placed by hand"

---

## Part 2 — Asset decomposition and prompt pipeline

### The asset map

A single app page is made of multiple visual assets. Before generating anything, decompose the page into an asset map:

```
ASSET TYPE              SIZE/FORMAT         PRIORITY    MOOD DEPENDENCY
────────────────────    ──────────────────  ────────    ─────────────────
Hero illustration       Full-width, 16:9    HIGH        Style from TEMP + ORNAMENT
Card icons              80×80px, square     HIGH        Complexity from ORNAMENT
Background pattern      Tileable, 200×200   MEDIUM      Density from DENSITY scale
Empty state graphic     200×200px, center   MEDIUM      Emotion from mood profile
Onboarding slides       Full-screen, 9:16   HIGH        Narrative from core loop
Decorative elements     Various, SVG        LOW         Shape language from ROUNDNESS
Achievement badges      120×120px, circle   MEDIUM      Energy from MOTION scale
Loading animation       Lottie/SVG, loop    LOW         Speed from MOTION scale
App icon                1024×1024, square    HIGH        Concentrated brand DNA
Splash screen           Full-screen          MEDIUM      Seed color dominant
```

### Prompt generation per asset type

Each asset type has a specific prompt structure optimized for its purpose.

#### Hero illustration

The main visual that sets the tone for the entire app.

```
PROMPT STRUCTURE:
[MOOD STYLE KEYWORDS], [SUBJECT related to app purpose],
[SPECIFIC SCENE that captures the core loop peak emotion],
using ONLY these colors: [D2 hex] as primary fill, [D4 hex] as secondary,
[BREAKER hex] as accent, [#FFFFFF] for highlights, [near-black hex] for outlines.
No other colors. Strict limited palette.
Landscape ratio 16:9, subject positioned [LEFT/RIGHT/CENTER] third,
[AMOUNT] negative space for text overlay on [OPPOSITE SIDE],
bottom edge transitions smoothly to [D1 hex] background.
[NEGATIVE PROMPT]
```

#### Card icons (set of N)

Small icons that appear inside cards or list items. MUST be stylistically consistent across the set.

```
PROMPT STRUCTURE:
A set of [N] icons in consistent [MOOD STYLE] style,
each depicting: [ITEM 1], [ITEM 2], [ITEM 3], ...,
arranged in a grid on transparent background,
each icon [SIZE]px with [PADDING]px spacing,
using ONLY these colors: [D3 hex] as fill, [near-black hex] as outline.
Line weight [WEIGHT from icon formula]px, [ROUND/SHARP] corners.
All icons same complexity level, same stroke weight, same padding.
[NEGATIVE PROMPT]
```

IMPORTANT: Generate icons as a BATCH in one prompt — never one-by-one. One-by-one will produce stylistic drift between icons.

#### Background pattern

Subtle, tileable pattern used at low opacity behind content.

```
PROMPT STRUCTURE:
Seamless tileable pattern, abstract [GEOMETRIC/ORGANIC based on TEMPERATURE],
very low contrast, subtle decorative texture,
using ONLY [D2 hex] on [D1 hex] background,
maximum 5% visual density — the pattern should be barely visible.
200×200px tile, perfectly seamless edges.
[NEGATIVE PROMPT including "no high contrast, no detailed elements"]
```

#### Empty state illustrations

Shown when a list or page has no content yet. Must convey an emotion.

```
EMOTION MAP:
  No data yet     → Calm invitation ("start your journey")
  Search no result → Gentle sympathy ("nothing here, try different words")
  Error state     → Reassurance ("we'll fix this, hang on")
  First time user → Excitement ("welcome, here's what you can do")

PROMPT STRUCTURE:
[MOOD STYLE], [SINGLE OBJECT OR CHARACTER expressing MAPPED EMOTION],
simple and friendly, centered composition,
using ONLY: [D3 hex] as primary, [BREAKER hex] as small accent detail,
transparent background, must read clearly at 200×200px.
[NEGATIVE PROMPT]
```

#### Decorative elements

Small visual flourishes — lines, dots, shapes — used to add texture.

```
DERIVE FROM ROUNDNESS + TEMPERATURE:
  ROUNDNESS ≥ 7, TEMP ≥ 7  → blobs, squiggles, organic doodles
  ROUNDNESS ≥ 7, TEMP ≤ 3  → circles, dots, smooth curves
  ROUNDNESS ≤ 3, TEMP ≥ 7  → hand-drawn straight strokes, crosses, stars
  ROUNDNESS ≤ 3, TEMP ≤ 3  → grids, triangles, precise geometric forms

PROMPT STRUCTURE:
Set of 8-10 small decorative elements in [DERIVED STYLE],
each element isolated on transparent background,
using ONLY [D3 hex] and [D5 hex],
suitable for scattering at 3-5% opacity across app backgrounds.
Simple shapes, no detail, no text.
[NEGATIVE PROMPT]
```

#### Onboarding illustrations (set of 3–5)

A narrative sequence. Each slide shares style but shows a different step.

```
PROMPT STRUCTURE:
[MOOD STYLE], illustration [N] of [TOTAL] in an onboarding sequence:
Slide 1: [CORE PROBLEM the app solves — show the pain point]
Slide 2: [DISCOVERING the app — the "aha" moment]
Slide 3: [USING the app — the core loop in action]
Slide 4: [RESULT — the user's life improved]

Each slide: portrait 9:16, subject in upper 55%,
lower 45% empty for headline and button,
background solid [D1 hex],
using ONLY: [D2 hex], [D4 hex], [BREAKER hex], [#FFFFFF], [near-black hex].
Consistent character/object style across all slides.
[NEGATIVE PROMPT]
```

IMPORTANT: For narrative consistency, generate all slides in ONE prompt or include "part N of N series, same art style as previous" in sequential prompts.

---

## Part 3 — The multimodal resource pipeline

Generated images are NOT production assets. They are **reference concepts**. The pipeline from concept to usable resource:

### Pipeline architecture

```
STEP    INPUT                   TOOL                    OUTPUT
────    ─────────────────────   ─────────────────────   ────────────────────────
1       Mood + Asset map        This skill's prompts    Text-to-image prompts per asset
2       Prompts                 Image generation AI     Concept images (rough references)
3       Concept images          Multimodal AI (vision)  Refined search queries + style descriptions
4       Search queries          Asset search / stock    Candidate production resources
5       Candidates              Multimodal AI (vision)  Palette compliance check
6       Checked assets          Manual / AI recolor     Final production-ready assets
7       Final assets            Design tool / code      Assembled into the app
```

### Step-by-step

**Step 1 — Generate prompts**

Use this skill's prompt formulas to create one prompt per asset in the asset map. Each prompt encodes the mood style keywords and palette hex values.

**Step 2 — Generate concept images**

Feed prompts to a text-to-image model (Midjourney, DALL-E, Stable Diffusion, etc.). These outputs are REFERENCES — they establish the visual direction, not the final pixels.

Quality expectations:
- Hero illustration: should capture the right mood and composition
- Icons: will show approximate style but may not be clean enough for production
- Patterns: should establish the right density and shape language
- Characters: will show approximate proportions and personality

**Step 3 — Use multimodal AI to refine**

Feed the generated concept images into a multimodal AI (e.g., Claude with vision) with structured queries:

```
For hero illustration concept:
"This is a concept image for a [MOOD] [APP TYPE] app.
 Describe the visual style in detail: illustration technique, line quality,
 color distribution, level of abstraction, shape language.
 Then generate 5 search queries I could use to find similar-style
 illustrations on stock sites or Dribbble/Behance."

For icon set concept:
"These are concept icons for a [MOOD] [APP TYPE] app.
 Describe: stroke weight, corner style, fill vs outline,
 level of detail, visual consistency score (1-10).
 Suggest 3 icon libraries that match this style."

For pattern concept:
"This is a concept background pattern.
 Describe: element shapes, density, repetition logic, contrast level.
 Generate CSS code that recreates a similar pattern procedurally
 (using CSS gradients, repeating patterns, or SVG)."
```

**Step 4 — Search for production resources**

Use the refined descriptions and search queries from Step 3 to find actual usable assets:

```
Asset type         Where to search
─────────────────  ──────────────────────────────────────
Illustrations      Undraw, Blush, Storyset (free recolorable)
                   Dribbble, Behance (style reference → commission)
Icons              Phosphor, Lucide, Heroicons (match stroke weight)
                   Noun Project (specific objects)
Patterns           heropatterns.com, SVG Backgrounds
                   or generate procedurally with CSS/SVG
Fonts              Google Fonts (filter by style keywords from Step 3)
Lottie animations  LottieFiles (filter by mood keywords)
```

**Step 5 — Palette compliance check**

Feed candidate assets back into multimodal AI:

```
"Here is a candidate [ASSET TYPE] for my app.
 My app palette is: D1=[hex], D2=[hex], D3=[hex], D4=[hex], 
 Breaker=[hex], CTA=[hex].
 
 Does this asset use colors that are within ±15% HSL distance
 of any palette color? 
 If not, which colors need to change and to what hex values?
 Can it be recolored to match, or does the style depend on its current colors?"
```

**Step 6 — Recolor if needed**

For assets that pass the style check but fail the color check:

- SVG assets: directly edit fill/stroke hex values
- PNG/illustration assets: use Figma/Photoshop recolor or AI recolor tools
- Pattern assets: regenerate procedurally with correct hex values
- Icon libraries: most support custom color props

**Step 7 — Assemble**

All assets now share:
- The same palette (enforced by color constraint in prompts + compliance check)
- The same style DNA (enforced by mood profile keywords)
- The same shape language (enforced by ROUNDNESS + TEMPERATURE scales)

They can be assembled into the design with confidence that they will cohere.

---

## Part 4 — Creative layout patterns

Beyond fixing existing layouts, the system should propose NOVEL layout structures derived from the mood + signature element.

### Layout pattern library by mood

Each mood has 2-3 unconventional layout patterns that go beyond the standard "header → cards → list → tab bar":

**Sport/Energy:**
```
PATTERN: "Stadium scoreboard"
  Hero area is split into 2 competing halves (today vs goal, you vs average)
  with a diagonal divider. Numbers are oversized and face each other.
  Creates implicit competition. D1 on one side, D2 on the other.

PATTERN: "Race track"
  Horizontal scroll of milestone cards, current position highlighted
  with contrast breaker. Progress feels like moving FORWARD, not DOWN.
  Cards slightly overlap each other like a deck of cards being fanned.
```

**Fintech/Trust:**
```
PATTERN: "Bank vault"
  Balance sits in a visually "protected" area — surrounded by thick padding,
  subtle inner border, slightly darker D1 than the rest of the page.
  Sub-accounts or categories arranged below like safe deposit boxes.

PATTERN: "Ledger page"
  Full-width alternating white/D5 rows for transactions.
  Left-aligned amounts, right-aligned categories.
  No cards — the density of a spreadsheet but with refined typography.
  Feels like opening a leather-bound book.
```

**Social/Warm:**
```
PATTERN: "Scrapbook"
  Cards arranged at slightly random offsets (±4px) and rotations (±1°).
  Photos bleed to card edges. Overlapping elements hint at a physical collage.
  Feels handmade and personal.

PATTERN: "Campfire circle"
  User avatars arranged in a circle or arc. Active conversation in the center.
  Feels like sitting together, not scrolling a timeline.
```

**Zen/Minimal:**
```
PATTERN: "Single breath"
  One. Element. Per. Screen.
  Each screen has exactly one thing to look at — a stat, a quote, a control.
  Navigation is purely gestural (swipe to next "breath").
  Maximum white space. Text is whispered (12-14px, light weight).

PATTERN: "Stone garden"
  Scattered, seemingly random placement of small content cards
  on a vast white canvas. Like rocks in a Japanese rock garden.
  Asymmetric but balanced. No grid — deliberate placement.
```

**Luxury/Dark:**
```
PATTERN: "Gallery wall"
  Full-bleed dark background. Content cards float with generous gaps.
  Each card is a "piece" — photo-heavy, minimal text overlay.
  Scrolling feels like walking through a gallery.

PATTERN: "Reveal curtain"
  Content appears only as you scroll — each section animates in 
  from opacity 0 with a slight upward movement.
  Above the fold is nearly empty: just the brand mark and a hint to scroll.
```

**Playful/Youth:**
```
PATTERN: "Sticker board"
  Content cards are "stickers" that look slightly peeled up (subtle shadow
  on one corner only). Decorative elements scattered between cards.
  Some cards are tilted 2-3°. Feels like a decorated notebook page.

PATTERN: "Toy box"
  Large, chunky cards with oversized icons.
  Bright category colors (using multiple accents from the Playful exception).
  Cards wobble slightly on tap. Everything feels tactile and grabbable.
```

### Combining signature elements with layout patterns

The most powerful design direction pairs ONE signature element with ONE unconventional layout pattern:

```
Meditation app (Zen) + "Single breath" layout + Breathing circle signature
  = Each screen is one element. The breathing screen is just the circle.
    Swiping left shows your streak number. Swiping right shows settings.
    The entire app feels like turning pages of a very calm book.

Fitness app (Sport) + "Stadium scoreboard" layout + Pulsing PR indicator
  = Hero area splits your record vs today's performance. When you beat your 
    PR during a workout, the indicator pulses with an elastic animation.
    The competitive layout makes the pulse feel like a crowd cheering.

Finance app (Fintech) + "Bank vault" layout + Counting balance signature
  = Balance sits in the protected "vault" zone. On open, the number counts 
    up from 0. The vault styling + counting animation together communicate 
    "your money is safe AND growing."
```

---

## Deriving creative elements — the complete decision chain

```
INPUT                                        OUTPUT
────────────────────────────────────         ─────────────────────────────────
1. What does the user DO most?            →  Core loop identification
2. What moment feels strongest?           →  Emotional peak
3. Which sense amplifies that feeling?    →  Sensory channel selection
4. What specific element delivers it?     →  Signature element concept
5. Which layout structure serves it?      →  Layout pattern selection
6. What assets does this layout need?     →  Asset map decomposition
7. What should each asset look like?      →  Per-asset text-to-image prompts
8. Generate concept images                →  Visual references (not final)
9. Feed to multimodal AI for refinement   →  Search queries + style specs
10. Find/commission production assets     →  Real usable resources
11. Palette compliance check              →  Recolor if needed
12. Assemble into design                  →  Finished page
```

This is the full creative pipeline. Steps 1–5 are creative derivation. Steps 6–7 are asset planning. Steps 8–12 are the multimodal resource pipeline. Together they take "the user should feel calm" all the way to a finished, production-ready, creatively distinctive app page.
