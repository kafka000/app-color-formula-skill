# Full design system derivation

From one seed color and one mood profile, derive **everything**: typography, component styling, layout composition, motion language, and illustration direction — including text-to-image prompts for generating brand-matched visual assets.

The core idea: every design decision maps to a point on a set of **parameter scales**. The mood profile determines where each scale lands. No decision is arbitrary.

---

## The parameter scales

Six continuous scales from 0 to 10 govern the entire design system. Each mood profile sets these scales to specific values.

```
Scale            0 (min)              10 (max)
───────────────  ──────────────────   ──────────────────
WEIGHT           Ultra-thin (200)     Black (900)
ROUNDNESS        Sharp (2px)          Pill (50px)
DENSITY          Sparse (40px gap)    Packed (8px gap)
MOTION           Still (0ms)          Elastic (800ms)
ORNAMENT         Bare (text only)     Rich (illustration)
TEMPERATURE      Clinical/geometric   Organic/handmade
```

### Mood → Scale mapping

| Scale       | Sport | Fintech | Social | Zen  | Luxury | Playful |
|-------------|-------|---------|--------|------|--------|---------|
| WEIGHT      | 8     | 5       | 6      | 3    | 3      | 7       |
| ROUNDNESS   | 8     | 5       | 7      | 3    | 6      | 10      |
| DENSITY     | 5     | 4       | 6      | 2    | 3      | 7       |
| MOTION      | 7     | 3       | 6      | 2    | 4      | 9       |
| ORNAMENT    | 6     | 2       | 7      | 1    | 4      | 9       |
| TEMPERATURE | 4     | 2       | 8      | 6    | 3      | 7       |

Read each column as a "personality fingerprint." Sport is heavy, round, animated. Zen is thin, sharp-ish, still. These numbers drive every formula below.

---

## 1. Typography system

### Font pairing formula

The mood profile determines font character. The rule: **display font carries the mood, body font stays neutral.**

```
WEIGHT ≥ 7  → Display: geometric sans-serif with heavy weights available
              (Clash Display, Satoshi, General Sans, Plus Jakarta Sans)
WEIGHT 4–6  → Display: humanist sans-serif with medium weights
              (DM Sans, Nunito Sans, Outfit, Sora)
WEIGHT ≤ 3  → Display: thin/light sans or refined serif
              (Cormorant, Libre Caslon, Instrument Serif, Bonny)

TEMPERATURE ≥ 7 → Body: rounded/humanist sans (Nunito, Varela Round, Quicksand)
TEMPERATURE 4–6 → Body: neutral sans (DM Sans, Outfit, Manrope)
TEMPERATURE ≤ 3 → Body: geometric/mono-linear sans (Geist, Archivo, Space Grotesk)
```

**Exception**: if TEMPERATURE ≥ 8 AND ORNAMENT ≥ 7 (Social/Playful), the display font can be a handwritten or rounded display face (Pangolin, Baloo 2, Fredoka).

### Font weight derivation

Map the WEIGHT scale to actual CSS weights:

```
Hero number:    WEIGHT × 100 (clamped 500–900)
Section head:   max(WEIGHT × 90, 500)
Card title:     max(WEIGHT × 70, 400)
Body:           400 (always)
Caption:        400 (always)
```

Example — Sport (WEIGHT=8): Hero=800, Section=720→700, Card=560→600, Body=400.
Example — Zen (WEIGHT=3): Hero=500, Section=500, Card=400, Body=400.

### Letter-spacing derivation

```
WEIGHT ≥ 7  → Hero: -0.03em, Section: -0.02em, Body: 0
WEIGHT 4–6  → Hero: -0.01em, Section: 0, Body: 0
WEIGHT ≤ 3  → Hero: 0.02em, Section: 0.01em, Body: 0.005em
```

Heavy fonts tighten tracking (dense, powerful). Light fonts open tracking (airy, refined).

### Line height derivation

```
DENSITY ≥ 6  → Body line-height: 1.5, Card: 1.3
DENSITY 3–5  → Body line-height: 1.65, Card: 1.4
DENSITY ≤ 2  → Body line-height: 1.8, Card: 1.5
```

Sparse layouts need more line height so text doesn't look like it's floating in void.

---

## 2. Component styling system

### Border-radius formula

The ROUNDNESS scale maps directly to radius values:

```
radius_card   = ROUNDNESS × 2.4          → Sport(8): 19px, Zen(3): 7px
radius_button = ROUNDNESS ≥ 6 ? 50px : ROUNDNESS × 3   → pill or moderate
radius_input  = ROUNDNESS × 1.5          → Sport(8): 12px, Zen(3): 5px
radius_avatar = always 50% (circle)
radius_badge  = ROUNDNESS × 2            → Sport(8): 16px, Zen(3): 6px
```

**The consistency rule**: within one app, all card-level containers share ONE radius value, all button-level elements share ONE radius value. Never mix 4 different radii at the same hierarchy level.

### Spacing system

Derive a base spacing unit from DENSITY:

```
base_space = 20 - DENSITY             → Sport(5): 15px, Zen(2): 18px, Playful(7): 13px
```

Then apply multiples:
```
Section gap:    base × 3              → 45px / 54px / 39px
Card padding:   base × 1.2            → 18px / 22px / 16px
Element gap:    base × 0.6            → 9px / 11px / 8px
Screen margin:  base × 1.5            → 23px / 27px / 20px
```

### Border weight

```
WEIGHT ≤ 3  → 0.5px borders, hairline dividers — refined
WEIGHT 4–6  → 1px borders, standard dividers
WEIGHT ≥ 7  → 1.5px borders or borderless (depth via fill only)
```

High-weight (Sport, Playful) apps often drop borders entirely and rely on fill color differences for separation. Low-weight (Zen, Luxury) apps use fine hairline borders as the primary structuring element.

### Shadow system

```
ROUNDNESS ≥ 7 AND WEIGHT ≤ 5  → subtle shadow: 0 2px 8px rgba(seed, 0.08)
TEMPERATURE ≥ 7               → warm shadow: 0 4px 12px rgba(seed, 0.12)
All other cases                → no shadow (depth via color layering from Step 2)
```

Most moods in this formula system avoid shadows. The depth stack replaces them. Only warm/social and luxury moods use subtle shadows for an extra dimension of softness.

---

## 3. Layout composition system

### Grid structure derivation

```
DENSITY ≥ 6  → 2-column card grids, compact lists, minimal whitespace
DENSITY 3–5  → 1.5-column (one large + sidebar, or alternating widths)
DENSITY ≤ 2  → Single-column, full-width cards, generous whitespace
```

### Visual weight distribution

The "inverted triangle" principle: visual weight (size × saturation × boldness) should concentrate at the top of each screen and lighten downward.

```
Top 30%:    Hero element (number, image, illustration) — maximum saturation, largest type
Mid 40%:    Content cards — medium saturation (D3/D4), moderate type
Bottom 30%: Settings, metadata, footer — low saturation (white, D5), small type
```

This maps directly to the scroll rhythm formula from the color system, but extends it to type size, font weight, and element scale.

### Card proportion formula

```
ROUNDNESS ≥ 7 → Cards tend square-ish (aspect ratio 1:1 to 4:3)
ROUNDNESS 4–6 → Cards are moderate rectangles (3:2 to 16:9)
ROUNDNESS ≤ 3 → Cards are wide/horizontal (2:1 or full-width strips)
```

Round moods use compact, tile-like cards. Sharp moods use wide, editorial strips. This is because highly rounded corners need enough surface area to not look like bubbles, while sharp corners work better on elongated shapes.

### Hero section formula

The hero section (top of the main screen) is the single most mood-defining area:

```
Sport:    Oversized number (48px+), centered, with subtle background texture
Fintech:  Large balance number, left-aligned, with a micro-chart beside it
Social:   Avatar/photo dominant, name large, stats secondary
Zen:      Generous whitespace, a single line of text, nothing else
Luxury:   Dark fullscreen, thin serif headline, editorial spacing
Playful:  Illustration/mascot dominant, text overlapping playfully
```

---

## 4. Motion language system

### Duration derivation

```
base_duration = MOTION × 50 + 100      → Sport(7): 450ms, Zen(2): 200ms
```

Apply multipliers:
```
Micro-interaction (button press):  base × 0.3     → 135ms / 60ms
Page transition:                   base × 1.2     → 540ms / 240ms
Loading/progress animation:        base × 2.0     → 900ms / 400ms
Attention-getter (pulse, bounce):  base × 0.8     → 360ms / 160ms
```

### Easing curve derivation

```
MOTION ≥ 7  → Elastic/spring: cubic-bezier(0.34, 1.56, 0.64, 1)
             Overshoots then settles — feels bouncy and alive
MOTION 4–6  → Smooth: cubic-bezier(0.4, 0, 0.2, 1)
             Standard material ease — professional, invisible
MOTION ≤ 3  → Linear-ish: cubic-bezier(0.25, 0.1, 0.25, 1)
             Almost no personality — things just move without drama
```

### Scroll behavior

```
MOTION ≥ 6  → Parallax header (background scrolls at 0.6x content speed)
              Sticky elements with smooth reveal/hide
              Pull-to-refresh with custom animation
MOTION 3–5  → Simple sticky headers, standard system transitions
MOTION ≤ 2  → No parallax, no sticky, minimal transition, instant state changes
```

### Feedback intensity

```
MOTION ≥ 7  → Haptic + visual: button scales to 0.95, ripple effect, bounce on tap
MOTION 4–6  → Visual only: button opacity change, subtle scale to 0.98
MOTION ≤ 3  → State change only: background color swap, no scale, no ripple
```

---

## 5. Illustration and visual asset system

This is where the formula bridges into visual content creation — including text-to-image generation for custom assets.

### Illustration style derivation

```
TEMPERATURE ≥ 7 AND ORNAMENT ≥ 6
  → Hand-drawn, organic, rounded shapes, visible brush strokes
    Characters have soft features, oversized heads
    Colors are warm, slightly desaturated from the seed palette
    Texture: paper grain, watercolor bleeding edges

TEMPERATURE ≤ 3 AND ORNAMENT ≤ 4
  → Geometric, clean, mathematical
    Abstract shapes (circles, lines, grids), no characters
    Colors are exact matches from the depth stack
    Texture: none, perfectly clean edges

TEMPERATURE 4–6 AND ORNAMENT 4–6
  → Flat illustration, moderate detail
    Simple characters or objects, clean outlines
    Colors match depth stack + contrast breaker
    Texture: subtle grain or none
```

### Illustration color rule

Illustrations must use ONLY colors from the derived palette:

```
Primary fills:       D2, D3, D4 from the depth stack
Accent fills:        Contrast breaker color, CTA warm accent
Outline/line color:  Near-black or D1
Background:          D5 or transparent (never introduce new hues)
Skin/character:      Derive from hsl(H + 30, S - 40%, L + 20%) — shifted toward warm but still in-family
```

This constraint is what makes illustrations feel "part of the app" rather than "clipart pasted on."

### Icon style derivation

```
WEIGHT ≥ 7  → Filled icons, rounded stroke ends, 2-3px stroke
WEIGHT 4–6  → Outlined icons, rounded stroke ends, 1.5-2px stroke
WEIGHT ≤ 3  → Thin line icons, squared stroke ends, 1-1.5px stroke

ROUNDNESS ≥ 7 → Icon corners are rounded, shapes are soft
ROUNDNESS ≤ 4 → Icon corners are sharp, shapes are geometric
```

---

## 6. Text-to-image prompt generation

When no existing illustration assets are available, generate them using text-to-image models. The prompt must encode the mood's visual DNA precisely.

### Prompt architecture

Every text-to-image prompt for brand-matched assets follows this structure:

```
[STYLE] + [SUBJECT] + [COLOR CONSTRAINT] + [COMPOSITION] + [NEGATIVE]
```

### Style keywords by mood

```
Sport/Energy:
  STYLE = "bold flat vector illustration, dynamic composition, 
           energetic, geometric shapes, clean edges, 
           modern app illustration style"

Fintech/Trust:
  STYLE = "minimal isometric illustration, clean geometric shapes,
           professional, corporate flat design, precise lines, 
           no gradients, data visualization aesthetic"

Social/Warm:
  STYLE = "soft hand-drawn illustration, rounded organic shapes,
           friendly characters, warm tones, visible brush texture,
           cozy inviting style, children's book quality"

Zen/Minimal:
  STYLE = "ultra-minimal line art, single continuous stroke,
           vast negative space, Japanese ink painting influence,
           serene, sparse, meditative, wabi-sabi aesthetic"

Luxury/Dark:
  STYLE = "editorial fashion illustration, high contrast,
           gold leaf accents, art deco influence, dark background,
           refined minimal detail, matte finish, museum quality"

Playful/Youth:
  STYLE = "colorful kawaii illustration, bubbly rounded shapes,
           confetti and stickers aesthetic, bold outlines,
           Memphis design influence, maximalist, joyful chaos"
```

### Color constraint encoding

Always include explicit hex colors in the prompt so the generated image matches the palette:

```
COLOR CONSTRAINT = "using ONLY these colors: [D1 hex] as main fill, 
                    [D3 hex] as secondary, [contrast breaker hex] as accent, 
                    [#FFFFFF] for highlights, [near-black hex] for outlines.
                    No other colors. Strict limited palette."
```

### Composition keywords by usage

Different assets need different compositions:

```
Hero illustration (top of screen):
  COMPOSITION = "landscape orientation, subject on left third, 
                 large negative space on right for text overlay, 
                 bottom edge bleeds into background color [D1 hex]"

Card illustration (inside a card):
  COMPOSITION = "small square format, centered subject, 
                 simple silhouette, transparent background,
                 must read clearly at 80x80px"

Empty state illustration:
  COMPOSITION = "centered composition, medium detail, 
                 character or object expressing [emotion],
                 surrounded by generous negative space,
                 transparent background, works at 200x200px"

Onboarding illustration:
  COMPOSITION = "full-width, portrait orientation, 
                 subject centered vertically in upper 60%,
                 lower 40% empty for text and buttons,
                 background solid [D1 hex]"

Background pattern/texture:
  COMPOSITION = "seamless tileable pattern, abstract shapes,
                 very low contrast, subtle, must work as 
                 5-8% opacity overlay on [D1 hex] background"
```

### Negative prompt (always include)

```
NEGATIVE = "no gradients, no realistic photography, no 3D rendering,
            no text or letters in image, no watermarks, 
            no colors outside the specified palette,
            no complex detailed backgrounds"
```

### Complete prompt examples

**Sport mood, hero illustration for a fitness app:**
```
bold flat vector illustration of a person running forward dynamically, 
energetic geometric shapes radiating outward, motion lines, 
using ONLY these colors: #3528FF as main fill, #6F62FB as secondary, 
#FDDE13 as accent highlights, #FFFFFF for highlights, #1A1A2E for outlines. 
No other colors. Strict limited palette.
Landscape orientation, subject on left third, large negative space on right 
for text overlay, bottom edge bleeds into #3528FF background.
No gradients, no realistic photography, no 3D rendering, no text in image.
```

**Zen mood, empty state illustration for a meditation app:**
```
ultra-minimal line art of a single leaf floating on still water, 
single continuous thin stroke, vast negative space, 
Japanese ink painting influence, serene meditative quality,
using ONLY these colors: #427C6E as single stroke color, 
transparent background.
Centered composition, medium detail, surrounded by generous space, 
must work at 200x200px.
No gradients, no complex backgrounds, no text, absolute simplicity.
```

**Social mood, onboarding illustration:**
```
soft hand-drawn illustration of two friends sharing a moment together, 
rounded organic shapes, friendly smiling characters with oversized heads,
warm inviting style, visible soft brush texture,
using ONLY these colors: #C44420 as main, #E87F5C as skin/secondary, 
#1895C4 as accent details, #F5CFC0 for background fills, #2E211C for outlines.
Full-width portrait orientation, characters centered in upper 60%, 
lower 40% empty for text, background solid #C44420.
No gradients, no photography, no 3D, no text in image.
```

### Illustration consistency rules

When generating multiple assets for the same app:

1. **Same prompt prefix**: always reuse the identical STYLE block for all assets in the same app
2. **Same color constraint**: never deviate from the derived palette, even for "one quick asset"
3. **Same character style**: if one illustration has thick outlines, all must have thick outlines
4. **Diminishing detail**: hero illustrations can be complex, card illustrations must be simple, icons must be minimal — detail scales with display size
5. **No style mixing**: never combine hand-drawn and geometric within the same app

### When NOT to generate

Not every asset needs to be generated. Decision tree:

```
Is it a functional icon (settings gear, back arrow)?
  → Use an icon library matching the icon style derivation above. Don't generate.

Is it a brand logo or wordmark?
  → Designing a logo is a different discipline. Don't generate.

Is it a photograph (profile pic, product shot)?
  → Use real photography. AI-generated photos in apps feel uncanny.

Is it a decorative illustration, mascot, pattern, or empty state graphic?
  → YES — generate with the prompt formula above.
```

---

## Putting it all together — the derivation checklist

Given a seed color and mood profile, derive the complete design system in this order:

```
1. COLOR        Seed → depth stack → breaker → CTA → text colors (SKILL.md Steps 1-5)
2. SCALES       Mood → WEIGHT, ROUNDNESS, DENSITY, MOTION, ORNAMENT, TEMPERATURE values
3. TYPOGRAPHY   Scales → font pair, weights, spacing, line height
4. COMPONENTS   Scales → border-radius, spacing unit, border weight, shadow
5. LAYOUT       Scales → grid structure, card proportions, hero section pattern
6. MOTION       Scales → durations, easing curves, scroll behavior, feedback intensity
7. ILLUSTRATION Scales → illustration style, icon style, color constraints
8. PROMPTS      Style + palette → text-to-image prompts for missing assets
```

Each step references only the seed and scales — no step requires external creative judgment. This is what makes the system reproducible: two designers given the same seed + mood will arrive at substantially the same design system.
