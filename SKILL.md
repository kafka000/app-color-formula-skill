---
name: app-color-formula
description: Generate complete mobile app design systems — color, typography, components, layout, motion, illustration, creative signature elements, and per-asset text-to-image prompts with multimodal resource pipeline — from a single seed color and mood profile. Also diagnose existing pages from screenshots/recordings/code and generate multi-option redesign proposals. Use whenever the user wants to design an app, build a color palette, create UI mockups, invent creative UI elements, generate brand-matched illustration assets, find production resources via multimodal AI, or asks about app design theory. Also trigger when given a screenshot or code for design feedback or redesign. Covers forward derivation (seed → design system → creative elements → asset prompts → multimodal resource pipeline) and reverse analysis (existing page → diagnosis → 3 redesign options).
---

# App Color Formula

A systematic method for generating premium-feeling mobile app color systems from a single seed color. This is not about picking specific colors — it's about the **structural relationships** between colors that make any palette feel intentional, layered, and high-quality.

The formulas below are distilled from analysis of high-aesthetic apps (fitness, fintech, social, productivity) that share a common trait: they feel expensive despite using simple color math.

## The core principle

A premium app palette is not a collection of colors. It is **one color, expressed at multiple depths, disrupted by one calculated contrast**. Everything else — cards, typography, icons, states — is derived, not chosen.

---

## Step 1 — Choose a seed color

The seed is the brand's primary hue. Express it in HSL for all downstream math.

```
Seed = hsl(H, S%, L%)
```

Guidelines for a strong seed:
- Saturation between 70–100% reads as confident and modern. Below 50% reads muted/editorial.
- Lightness between 45–60% gives enough room to derive both darker and lighter variants.
- Any hue works. The formula is hue-agnostic. A saturated orange seed and a saturated teal seed both produce premium results if the structural ratios are maintained.

---

## Step 2 — Derive the depth stack (monochromatic layers)

From the seed, generate **5 depth stops**. These create the layered card system that gives a flat screen the illusion of physical depth.

```
D1 (deepest BG)    = hsl(H, S,      L - 12%)      ← full-screen background
D2 (mid layer)     = hsl(H, S - 5%,  L - 4%)       ← section or header region
D3 (card surface)  = hsl(H, S - 10%, L + 8%)       ← primary card background
D4 (elevated card) = hsl(H, S - 15%, L + 18%)      ← raised card or input field
D5 (whisper)       = hsl(H, S - 30%, L + 30%)      ← subtle tints, disabled states
```

**The critical ratio**: each layer should differ from its neighbor by roughly 8–15% lightness. Less than 5% and the layers merge; more than 20% and the jumps feel jarring rather than smooth.

For apps with a white content region (settings, lists, forms), the stack becomes:
```
D1 → D2 → D3 → #FFFFFF (or near-white)
```
The white acts as a "breathing floor" — the eye rests there, which makes the colored regions feel richer by contrast.

---

## Why a monochromatic stack doesn't feel monotonous — the 5 anti-monotony mechanisms

The depth stack (D1→D5) is inherently one-color-at-different-brightnesses. Used alone it produces a "purple wall" — layered but lifeless. The remaining steps each inject a specific type of variation at a specific visual scale. Together they create richness without chaos.

Understanding these 5 layers is essential. They are the reason the formula produces premium results, and the reason skipping any single one makes the palette feel flat.

### Layer 1 — Lightness variation within the hue (the depth stack itself)

Scale: **entire screen, 55–65% of area**

This is the foundation. D1 through D5 create perceived physical depth — darker feels farther, lighter feels closer. But it is also the SOURCE of monotony. The depth stack provides unity; the remaining 4 layers provide life. If you only have D1→D5, you have a cohesive but fatiguing experience — the eye craves hue or temperature contrast after about 1.5 screens of the same color family.

### Layer 2 — Achromatic breathing zones (white and near-black)

Scale: **section-level, appears every 1.5–2 screens**

White is not "absence of design." It is an active antidote to saturated color. When the eye swims through a blue-purple ocean and suddenly encounters a solid white settings card, the pupils dilate, attention resets, and the colored regions AROUND the white feel richer by contrast. Near-black (the Profile button, dark CTA) serves the opposite role — it anchors a floating, saturated interface with a gravity center.

```
White breathing zone  = #FFFFFF or hsl(H, 5%, 97%)
Near-black anchor     = hsl(H, 20%, 12%)
Combined area         = 20–25% of screen
```

The GO app's white settings/preferences card is not laziness — it is deliberate visual rest. Remove it, and the purple sections above and below lose their perceived intensity.

**Placement rule**: never stack two saturated sections without a breathing zone between them. The rhythm is always color → breathe → color, never color → color → color.

### Layer 3 — Hue opposition (the contrast breaker)

Scale: **1–2 components per screen, 5–8% of area**

This is the most violent anti-monotony tool. The contrast breaker introduces a hue that sits at maximum distance from the seed on the color wheel (complementary = 180° apart). At small area ratios it reads as a "flash" — an event the eye cannot ignore. At larger ratios (above ~15%) it becomes a second theme and the interface splits into two competing identities.

The formula for when a contrast breaker works vs. when it damages:
```
≤ 8% area  → "flash" — eye-catching, memorable, premium
8–15% area → "accent theme" — acceptable in Playful mood only
> 15% area → "split identity" — the palette feels indecisive
```

The GO app's yellow Widget banner is textbook: one component, one screen location, maximum hue distance (245° → 65°), roughly 8% of the scrollable area.

### Layer 4 — Color temperature shift (CTA warm accent)

Scale: **element-level, icons and text highlights, 3–5% of area**

Separate from the contrast breaker's hue opposition, this layer exploits a different perceptual channel: warm vs. cool temperature. A coral-orange icon (H≈15) on a blue-purple background (H≈245) is noticeable not because of hue distance (though it is large), but because the human eye is exceptionally sensitive to warm-cool boundaries — an evolutionary legacy (firelight against night sky, ripe fruit against green leaves).

The CTA warm accent differs from the contrast breaker in intent:
```
Contrast breaker → creates a "visual event" (look at this area)
CTA warm accent  → creates "visual gravity" (your finger wants to go here)
```

Even at tiny sizes — a 16px icon, a single line of coral text — the temperature shift registers. The GO app's #FF643A coral appears on the "Features" label and the heart icon, never as a large surface.

### Layer 5 — Opacity variation (semi-transparent layering)

Scale: **pixel-level, every card and container**

The subtlest and most often overlooked layer. In the GO app, cards are not flat D3 rectangles — they are D3 at 40–60% opacity over D1, with an 8–12% white border. This means each card's actual rendered color is a BLEND of D3 and whatever sits beneath it. Two adjacent cards at the same D3 opacity will look subtly different if one overlaps a header region (D2) and the other overlaps the main background (D1).

```
Card surface    = hsla(H, S-10%, L+8%, 0.40–0.60)
Card border     = hsla(0, 0%, 100%, 0.08–0.12), 0.5px
```

This creates a "frosted glass" richness — colors are still from the same family but their actual pixel values shift continuously depending on context. The white hair-thin border acts as a light-edge, hinting at physical separation on a flat screen.

**Why this matters**: without opacity variation, a monochromatic stack looks like colored rectangles stacked on colored rectangles — flat and diagrammatic. With opacity variation, the same rectangles gain an atmospheric quality, as if light is passing through translucent surfaces.

### How the 5 layers interact

Each layer operates on a different perceptual dimension:

```
Layer   Dimension changed     Scale          Area%     Fatigue it prevents
─────   ──────────────────    ─────────────  ────────  ────────────────────
1       Lightness             Whole screen   55–65%    None (it IS the base)
2       Saturation → zero     Section        20–25%    Hue fatigue
3       Hue (max distance)    Component      5–8%      Monotony of temperature
4       Temperature (warm)    Element        3–5%      Cool-color numbness
5       Opacity/blend         Pixel          All cards  Flat/diagrammatic feel
```

The total adds up to ~100% because they overlap — Layer 5 modifies how Layer 1 renders, Layer 2 provides the surface on which Layer 4's warm accents are most visible.

**The key insight**: richness comes not from adding more colors, but from varying fewer colors across more perceptual dimensions. Five dimensions of controlled variation beat ten random swatches every time.

---

## Step 3 — Derive the contrast breaker

The contrast breaker is a single accent that **disrupts the monochromatic stack**. It is used sparingly (5–10% of screen area) but with maximum visual impact. It should feel like a flash, not a second theme.

**Formula — pick ONE method:**

| Method | Formula | Best for |
|--------|---------|----------|
| Complementary | hsl(H + 180, S, L + 10%) | Maximum energy, sport/fitness apps |
| Split-complementary | hsl(H + 150, S - 10%, L + 5%) | Slightly softer tension, fintech/social |
| Triadic warm | hsl(H + 120, S, L + 15%) | Playful, youth-oriented apps |
| Analogous accent | hsl(H + 30, S + 10%, L + 10%) | Subtle warmth, premium/luxury feel |

**Example with GO app's blue-purple seed (H=245, S=100%, L=55%):**
- Complementary → hsl(65, 100%, 65%) → bright yellow ≈ #FDDE13 ✓ (this is exactly what GO uses)
- The yellow Widget banner in the GO app is the textbook complementary contrast breaker.

**Usage rule — Role budget system**: The contrast breaker can appear on multiple elements, but each usage type has a cap:

```
Role type       Max instances    Max area    Examples
─────────────   ──────────────   ─────────   ────────────────────────
DATA container  1                10–15%      Hero card, primary stat display
FUNCTIONAL      2                3% each     CTA button, Tab highlight, toggle
DECORATIVE      2                1% each     Section indicator, badge, progress bar
```

Total visible instances per screen ≤ 5. If you find the breaker color on 6+ elements, it has crossed from "accent" to "second theme" — demote the least important uses to a depth stack color or near-black.

When the breaker IS the primary data container (e.g., a full-width calorie Hero card at 15% area), it is no longer a "flash" — it is a "branded data zone." This is acceptable for Sport/Fitness apps where the hero number is the entire point of the page. But in this case, reduce decorative uses to ≤ 1 (not 2) to compensate for the larger data container.

---

## Step 4 — Derive the CTA / action color

Separate from the contrast breaker, the CTA (call-to-action) color demands taps. Two proven strategies:

**Strategy A — Dark anchor**: Use near-black (`hsl(H, 20%, 12%)`) for primary buttons. This works when the background is already saturated — the dark button "grounds" the interface. The GO app uses this for the Profile tab button.

**Strategy B — Warm push**: Use a warm accent (`hsl(H + 80, 85%, 55%)`) — typically coral, orange, or amber. This creates urgency. The GO app uses coral-orange (#FF643A) for secondary CTAs and the "Features" text.

Choose one as the primary CTA, use the other sparingly as secondary.

---

## Step 5 — Typography-color integration

Text color is not just "white" or "black." It participates in the depth system.

```
On D1/D2 (dark backgrounds):
  Heading     = #FFFFFF at 100% opacity
  Body        = #FFFFFF at 85% opacity
  Label/hint  = #FFFFFF at 55% opacity
  Disabled    = #FFFFFF at 30% opacity

On white/D5 (light backgrounds):
  Heading     = hsl(H, 15%, 15%)      ← desaturated near-black, NOT pure #000
  Body        = hsl(H, 10%, 35%)
  Label/hint  = hsl(H, 5%, 55%)
  Disabled    = hsl(H, 0%, 72%)
```

**Why not pure black?** Text tinted toward the seed hue feels cohesive. Pure #000000 on white next to a saturated colored region creates a visual "temperature shock." A slightly warm or cool near-black (depending on the seed hue) smooths the transition.

### Font size as color tool

Large numbers (36–48px) in white on the saturated background function as **visual anchors** — they grab the eye before any other element. This is the "hero number" pattern used by fitness, fintech, and dashboard apps. The number itself becomes a design element, not just data.

```
Hero number:  36–48px, weight 700, color #FFFFFF, on D1 or D2
Section head: 20–24px, weight 700, color #FFFFFF (on color) or Heading (on white)
Card title:   16–18px, weight 600
Body:         14–16px, weight 400
Caption:      12px, weight 400, Label color
```

---

## Step 6 — Component-level color application

### Cards

The three-layer card system is what creates perceived depth on a flat screen:

```
┌─────────────────────────── Screen (D1) ───────────────────────────┐
│                                                                     │
│   ┌─────────────────── Semi-transparent card ──────────────────┐   │
│   │  Background: D3 at 40–60% opacity                          │   │
│   │  Border: #FFFFFF at 8–12% opacity, 0.5px                   │   │
│   │  Border-radius: 16–20px                                     │   │
│   │                                                              │   │
│   │   ┌──────────── Solid white card ────────────┐              │   │
│   │   │  Background: #FFFFFF                      │              │   │
│   │   │  Border-radius: 12–16px                   │              │   │
│   │   │  Shadow: none (depth comes from color)    │              │   │
│   │   └──────────────────────────────────────────┘              │   │
│   └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

**No box-shadows.** In this system, perceived depth comes from **color difference between layers**, not drop shadows. Shadows look dated and fight the saturated background. The lightness delta between D1 and the card surface IS the shadow.

### Dividers

Use dashed lines instead of solid lines. Formula:
```
border-bottom: 1px dashed hsla(0, 0%, 100%, 0.15);   ← on colored bg
border-bottom: 1px dashed hsla(H, 10%, 80%, 0.4);    ← on white bg
```
Dashed dividers feel lighter and more modern than solid ones. They separate without slicing.

### Tab bar / Navigation

The floating pill-shaped tab bar pattern:
```
Container:  background D3 at 50–70% opacity, border-radius 50px (full pill)
Active tab: background near-black or #FFFFFF, border-radius 50px
Inactive:   icon only, color #FFFFFF at 60%
```
The tab bar should float above content with 16–20px margin from screen edges and 8–12px from the bottom safe area.

### Buttons

```
Primary CTA:     bg near-black, text #FFFFFF, border-radius 50px (pill)
Secondary CTA:   bg #FFFFFF, text near-black, border-radius 50px
Ghost button:    bg transparent, border 1px solid #FFFFFF at 30%, text #FFFFFF
Contrast button: bg contrast-breaker-color, text auto (dark or light), border-radius 50px
```

### Background texture

Subtle, non-competing background elements add richness:
- Concentric circles or radial lines at 3–5% opacity of #FFFFFF
- Oversized brand mark or letterform as watermark at 5–8% opacity
- Gradient mesh from D1 to D2 (not a linear gradient — use radial or mesh for organic feel)

These must stay below the "conscious perception threshold" — visible on close inspection, but never competing with content.

### Pastel Bento cards (multi-hue small cards)

When a page uses a Bento grid of 3+ small data cards, each card MAY use a different pastel hue — even outside the Playful mood profile. This is the one controlled exception to the monochromatic depth stack. The pastel colors are derived from the seed, not chosen freely:

```
Pastel 1 (seed-tinted):  hsl(H,       S - 50%, L + 35%)   ← same hue, desaturated
Pastel 2 (warm shift):   hsl(H + 40,  S - 50%, L + 35%)   ← 40° clockwise
Pastel 3 (cool shift):   hsl(H - 30,  S - 50%, L + 35%)   ← 30° counter-clockwise
```

All three share identical S and L — only H varies. This ensures they feel "same family, different personality" rather than "random colors." The S-50% and L+35% pushes them into pastel territory where hue differences are gentle, not competing.

Rules: pastel Bento cards must be small (≤ 1/3 screen width each). If a card grows to full width, it must use a depth stack color, not a pastel.

### Section transitions

When two adjacent sections have a lightness difference ≥ 30% (e.g., saturated D2 region → white breathing zone), a hard edge looks like a rendering error. Insert a transition gradient strip:

```
Transition height = lightness_difference × 1.5px (clamp 40px–80px)
Gradient:          linear-gradient(to bottom, [upper section D3], [lower section bg])
```

For a typical D2(L=44%) → white(L=100%) transition: ΔL=56, height=56×1.5=84→clamp to 80px, gradient from D3 to white.

If lightness difference < 15%, a hard edge is fine — the jump is gentle enough.

### Fixed element adaptation (Tab Bar, Status Bar)

Fixed-position elements cross multiple background zones as the user scrolls. Rules:

```
Tab Bar:
  - Anchor to the DARKEST background zone in the page (usually D1 or near-black)
  - Add a safety gradient at the top edge: 8px from D1 to transparent
  - This ensures the tab bar never "floats" against a light background
  - The safety gradient creates a subtle shadow-like transition

Status Bar:
  - On iOS: set to light content (white icons) when D1 is the top bg
  - If the page starts with a light section, use dark content
```

If the page has a light bottom (breathing zone) and a dark tab bar, the safety gradient is critical — without it the tab bar looks "pasted on."

### Global constant — Opacity perception floor

All opacity values produced by any formula in this system are subject to a floor:

```
MINIMUM_PERCEPTIBLE_OPACITY = 0.08
```

Any calculated opacity below 0.08 is automatically clamped to 0.08. Values below this threshold are invisible on most consumer screens and waste a design intention. Recommended ranges for common uses:

```
Background tint:       0.10–0.15 (not 0.05–0.06)
Card border on color:  0.08–0.12
Background texture:    0.03–0.05 is intentionally subliminal — this is the ONE exception
                       where below-threshold values are deliberate (texture should be felt, not seen)
```

---

## Step 7 — The rhythm formula

Visual rhythm is the pacing of color intensity as the user scrolls. A premium app is not uniformly saturated — it breathes.

```
SCROLL POSITION    INTENSITY
───────────────    ──────────
Top (Header)       ██████████  Full saturation, hero image/number, D1
                   ████████░░  Subscription/promo card, D3 overlay
Mid (Goals)        ██████░░░░  Data cards, D3/D4
                   ████████████ CONTRAST BREAKER (yellow banner)
                   ██░░░░░░░░  White settings card, breathing room
Bottom (Footer)    ██████░░░░  Gradient card, brand slogan, D2→D3
                   ████░░░░░░  Version info, muted
```

The pattern is: **saturated → medium → breathe → PUNCH → rest → gentle fade**. This creates a visual "heartbeat" that keeps the eye moving without fatigue.

---

## From color to complete design system — the parameter scales

Color is only 1 of 8 layers in a complete app design system. The remaining 7 — typography, component styling, layout, motion, illustration, icons, and generated visual assets — are ALL derivable from the same seed color + mood profile through a set of 6 parameter scales (WEIGHT, ROUNDNESS, DENSITY, MOTION, ORNAMENT, TEMPERATURE).

Read `references/full-design-system.md` for the complete derivation system, which covers:

1. **Typography** — Font pairing formula, weight derivation, letter-spacing, line-height. All mapped from the WEIGHT and TEMPERATURE scales so that a Sport app automatically gets heavy geometric sans-serifs while a Zen app gets thin refined serifs.

2. **Component styling** — Border-radius, spacing unit, border weight, and shadow rules. Derived from ROUNDNESS, DENSITY, and WEIGHT scales. This is why the GO app uses 20px radius pill cards (high ROUNDNESS) while a fintech app uses 8px subtle corners.

3. **Layout composition** — Grid structure, card proportions, hero section patterns, visual weight distribution. Derived from DENSITY and the mood profile.

4. **Motion language** — Duration, easing curves, scroll behavior, and feedback intensity. A Sport app gets elastic 450ms bounces; a Zen app gets near-instant 200ms fades. All from the MOTION scale.

5. **Illustration style** — How to determine whether illustrations should be hand-drawn, geometric, or minimal, what colors they may use (ONLY palette colors), and how detail scales with display size.

6. **Text-to-image prompt generation** — When no existing illustration assets are available, the system provides a structured prompt formula: `[STYLE] + [SUBJECT] + [COLOR CONSTRAINT] + [COMPOSITION] + [NEGATIVE]`. Each mood profile has pre-written style keywords, and every prompt embeds the derived palette's exact hex values as a color constraint. This ensures generated illustrations, patterns, empty-state graphics, and decorative assets match the app's visual DNA without manual color correction.

The derivation order is always: Color → Scales → Typography → Components → Layout → Motion → Illustration → Generated assets. Each step feeds the next. No step requires external creative judgment — two designers given the same seed + mood will converge on substantially the same system.

---

## Creative element invention + Asset generation pipeline

The forward formula produces "correct" design systems. But correct is not memorable. Premium apps have one design choice so distinctive that users remember the app by it — a signature element.

Read `references/creative-pipeline.md` for the complete system, which covers:

### Part 1 — Signature element derivation

A 5-step process that derives a creative, novel UI element from the app's purpose — not from trends or imitation:

1. Identify the core loop (what the user does MOST frequently)
2. Find the emotional peak in that loop (which moment has the strongest charge)
3. Match the peak to a sensory channel (visual size, motion, texture, depth, rhythm, or composition)
4. Generate the signature concept (one specific element that amplifies the peak emotion)
5. Constraint check (isolation, contrast, coherence — it must be a bonus, not a crutch)

Each mood profile has pre-seeded signature candidates (breathing circle for Zen, particle explosion for Sport, card tilt for Luxury, mascot for Playful, etc.).

### Part 2 — Creative layout patterns

Beyond the standard "header → cards → list → tab bar", each mood has 2–3 unconventional layout structures:

- Sport: "Stadium scoreboard" (competing halves), "Race track" (horizontal milestones)
- Fintech: "Bank vault" (protected balance zone), "Ledger page" (dense alternating rows)
- Social: "Scrapbook" (random offsets, overlaps), "Campfire circle" (avatar arc)
- Zen: "Single breath" (one element per screen), "Stone garden" (asymmetric scatter)
- Luxury: "Gallery wall" (full-bleed dark, floating cards), "Reveal curtain" (scroll-triggered)
- Playful: "Sticker board" (tilted cards, decorations), "Toy box" (oversized, chunky, tactile)

The most powerful designs pair one signature element with one creative layout pattern.

### Part 3 — Asset decomposition and text-to-image prompts

A page is not one image — it is 8–10 individual asset types that each need their own generation prompt:

| Asset type | Format | Prompt focus |
|------------|--------|-------------|
| Hero illustration | 16:9, full-width | Scene + mood style + palette hex constraint |
| Card icons (batch) | 80×80px set | Consistent stroke weight + batch generation |
| Background pattern | 200×200 tileable | Low contrast + shape language from ROUNDNESS |
| Empty state graphic | 200×200 centered | Emotional map (invite / sympathy / reassurance) |
| Onboarding slides | 9:16 set of 3–5 | Narrative sequence with consistent character style |
| Decorative elements | SVG, various | Shape vocabulary from ROUNDNESS × TEMPERATURE |
| Achievement badges | 120×120 circle | Energy level from MOTION scale |
| App icon | 1024×1024 | Concentrated brand DNA |

Every prompt embeds the palette's exact hex values as a hard color constraint. This is the critical difference between "AI-generated clip art" and "brand-matched assets."

### Part 4 — Multimodal resource pipeline

Generated images are concept references, NOT production assets. The pipeline:

```
Text-to-image prompts → Generate concept images → Feed to multimodal AI (vision)
→ Get refined search queries + style descriptions → Search stock/libraries/Dribbble
→ Palette compliance check via multimodal AI → Recolor if needed → Assemble
```

The multimodal AI plays two roles: (a) it analyzes concept images to produce precise search queries for finding real production resources, and (b) it checks candidate assets against the palette for color compliance. This closes the loop between "I imagined it" and "I have production-ready files."

---

## Applying the formula — Mood profiles

The same structural formula produces different moods depending on the seed color. Read `references/mood-profiles.md` for 6 pre-tuned profiles (Sport/Energy, Fintech/Trust, Social/Warm, Zen/Minimal, Luxury/Dark, Playful/Youth) with concrete HSL values and component examples.

## Generating a complete palette — Quick reference

For rapid palette generation from any seed, read `references/palette-generator.md` which contains a step-by-step checklist and a ready-to-use CSS variable template.

## Reverse analysis — Diagnosing and redesigning existing pages

When given a screenshot, screen recording, or code of an existing app, use the reverse analysis workflow to diagnose problems and generate redesign options. Read `references/reverse-analysis.md` for the complete system.

The workflow has 4 phases:

**Phase 1 — Extraction**: Sample colors, measure border-radius, list font sizes, map scroll sections. Build a structured extraction report. Works from screenshots (visual estimation), code (exact values), or both.

**Phase 2 — Diagnosis**: Run the extracted data through 12 diagnostic checks, each scoring PASS / WARN / FAIL:

1. Depth stack coherence — do surface colors form a systematic monochromatic gradient?
2. Contrast breaker role budget — is the accent within its role budget (≤1 data, ≤2 functional, ≤2 decorative)?
3. Breathing zones — do white/neutral sections create rest between saturated areas?
4. Typography hierarchy — are font sizes distinct and proportional (1.25–1.5× ratio)?
5. Border-radius consistency — do same-level elements share the same radius?
6. Spacing system — are gaps multiples of a base unit?
7. Color temperature — do text, borders, illustrations share the palette's temperature?
8. Visual weight distribution — does impact concentrate at the top and lighten downward?
9. Scroll rhythm — does intensity alternate (high→medium→rest→punch→rest)?
10. Layer harmony — do color, type, components, and illustrations express the same mood?
11. Illustration style consistency — do ALL visual assets share one rendering technique?
12. Section transitions — are high-contrast zone boundaries bridged with gradient strips?

Checks 1 and 10 are CRITICAL. Checks 2, 3, 8, 9, 11 are HIGH. The rest are MEDIUM or LOW.

**Phase 3 — Prescription**: For each FAIL/WARN, generate a specific fix with concrete values and the formula reference that derives the correct value. Format: Problem → Why it hurts → Fix → Formula used.

**Phase 4 — Redesign options**: Always generate exactly 3 directions:

- **Option A "Tune-up"** — Fix diagnosed problems, keep the existing seed color and mood. Minimal disruption. LOW effort.
- **Option B "Rebalance"** — Keep the seed color but switch to a better-fitting mood profile. Re-derive all parameters. MEDIUM effort.
- **Option C "Reimagine"** — Propose a new seed + mood based on the app's purpose. Build from scratch. HIGH effort. Includes text-to-image prompts for new visual assets.

Each option includes: palette, typography, component values, key before→after changes, and effort level. The user picks a direction; then the forward derivation chain generates the full design system.

This means the reverse analysis feeds directly back into the forward formulas — it's the same system running in both directions.
