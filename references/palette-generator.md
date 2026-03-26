# Palette generator — Quick reference

A step-by-step checklist and ready-to-use CSS variable template for generating a complete app color system from a single seed color.

---

## Input checklist

Before generating, confirm these three inputs:

1. **Seed color** — one HSL value: `hsl(H, S%, L%)`
2. **Mood profile** — Sport, Fintech, Social, Zen, Luxury, or Playful (see `mood-profiles.md`)
3. **Primary surface** — "dark" (colored background dominant) or "light" (white background dominant)

---

## Derivation steps

### 1. Depth stack

```
D1 = hsl(H, S,       L - 12)     ← deepest, full-screen bg
D2 = hsl(H, S - 5,   L - 4)      ← section bg, header
D3 = hsl(H, S - 10,  L + 8)      ← card surface on color
D4 = hsl(H, S - 15,  L + 18)     ← elevated element
D5 = hsl(H, S - 30,  L + 30)     ← whisper tint

Clamp all values: S ∈ [0, 100], L ∈ [0, 100]
```

### 2. Contrast breaker

Pick based on mood:
```
Sport/Social:  hsl(H + 180, S,      L + 10)   complementary
Fintech:       hsl(H + 150, S - 10, L + 5)    split-complementary
Zen:           hsl(H + 30,  S + 10, L + 10)   analogous accent
Luxury:        hsl(H + 120, S - 20, L + 35)   triadic warm (gold-ish)
Playful:       hsl(H + 180, S - 5,  L - 5)    complementary + 2 extra accents
```

### 3. CTA colors

```
Dark anchor:   hsl(H, 20%, 12%)        ← primary button on saturated bg
Warm push:     hsl(H + 80, 85%, 55%)   ← secondary CTA, urgency
Inverted:      #FFFFFF                  ← primary button on dark bg (Luxury only)
```

### 4. Text colors

On saturated backgrounds (D1/D2):
```
text-heading:  hsla(0, 0%, 100%, 1.0)
text-body:     hsla(0, 0%, 100%, 0.85)
text-label:    hsla(0, 0%, 100%, 0.55)
text-disabled: hsla(0, 0%, 100%, 0.30)
```

On white/light backgrounds:
```
text-heading:  hsl(H, 15%, 15%)
text-body:     hsl(H, 10%, 35%)
text-label:    hsl(H, 5%,  55%)
text-disabled: hsl(H, 0%,  72%)
```

### 5. Semantic states

Derive from the seed hue to maintain temperature consistency:
```
Success: hsl(clamp(H + 120, 120, 160), 60%, 45%)    ← pushed toward green
Warning: hsl(clamp(H + 80,  35,  50),  75%, 55%)    ← pushed toward amber
Error:   hsl(clamp(H - 60,  350, 10),  70%, 55%)    ← pushed toward red
Info:    hsl(H, S - 20%, L + 10%)                    ← muted version of seed
```

These are biased toward canonical green/amber/red but tinted toward the seed hue so they don't feel foreign.

---

## CSS variable template

Copy and fill with derived values:

```css
:root {
  /* ── Seed ── */
  --seed-h: __H__;
  --seed-s: __S__%;
  --seed-l: __L__%;

  /* ── Depth stack ── */
  --color-d1: hsl(var(--seed-h), var(--seed-s), calc(var(--seed-l) - 12%));
  --color-d2: hsl(var(--seed-h), calc(var(--seed-s) - 5%), calc(var(--seed-l) - 4%));
  --color-d3: hsl(var(--seed-h), calc(var(--seed-s) - 10%), calc(var(--seed-l) + 8%));
  --color-d4: hsl(var(--seed-h), calc(var(--seed-s) - 15%), calc(var(--seed-l) + 18%));
  --color-d5: hsl(var(--seed-h), calc(var(--seed-s) - 30%), calc(var(--seed-l) + 30%));

  /* ── Contrast breaker ── */
  --color-breaker: __BREAKER_HSL__;

  /* ── CTA ── */
  --color-cta-primary: __CTA_PRIMARY__;
  --color-cta-secondary: __CTA_SECONDARY__;

  /* ── Text on color ── */
  --text-on-color-heading:  hsla(0, 0%, 100%, 1.0);
  --text-on-color-body:     hsla(0, 0%, 100%, 0.85);
  --text-on-color-label:    hsla(0, 0%, 100%, 0.55);
  --text-on-color-disabled: hsla(0, 0%, 100%, 0.30);

  /* ── Text on white ── */
  --text-on-white-heading:  hsl(var(--seed-h), 15%, 15%);
  --text-on-white-body:     hsl(var(--seed-h), 10%, 35%);
  --text-on-white-label:    hsl(var(--seed-h), 5%, 55%);
  --text-on-white-disabled: hsl(var(--seed-h), 0%, 72%);

  /* ── Semantic ── */
  --color-success: __SUCCESS__;
  --color-warning: __WARNING__;
  --color-error:   __ERROR__;
  --color-info:    __INFO__;

  /* ── Surface ── */
  --color-white: #FFFFFF;
  --color-near-black: hsl(var(--seed-h), 20%, 12%);

  /* ── Dividers ── */
  --divider-on-color: 1px dashed hsla(0, 0%, 100%, 0.15);
  --divider-on-white: 1px dashed hsla(var(--seed-h), 10%, 80%, 0.4);

  /* ── Radius ── */
  --radius-card: 16px;
  --radius-button: 50px;
  --radius-input: 12px;

  /* ── Semi-transparent overlays ── */
  --overlay-card: hsla(var(--seed-h), calc(var(--seed-s) - 10%), calc(var(--seed-l) + 8%), 0.45);
  --overlay-glass: hsla(0, 0%, 100%, 0.08);
}
```

---

## Visual rhythm template

Map screen sections to intensity levels. Use this as a starting scaffold:

```
Section              Bg color      Intensity   Purpose
─────────────────    ──────────    ─────────   ───────────────────
Header / Hero        D1            ██████████  Anchor attention, hero number
Promo card           D3 overlay    ████████░░  Subscription, upsell
Data / Goals         D3 or D4      ██████░░░░  Key metrics, interactive
BREAKER ZONE         Breaker       ████████████ Widget, banner, achievement
Content list         #FFFFFF       ██░░░░░░░░  Settings, forms, text-heavy
Footer / Brand       D2 → D3       ████░░░░░░  Slogan, version, links
```

The rhythm rule: **never stack two sections at the same intensity**. If the data section (medium) is followed by the breaker (high), good — the eye has somewhere to go. If two medium sections are adjacent, merge them or insert a breathing zone between.

---

## Generating a concrete palette — worked example

**Input**: Seed = hsl(160, 70%, 45%), Mood = Fintech, Surface = dark

**Step 1 — Depth stack**:
```
D1: hsl(160, 70%, 33%)  → #19855C
D2: hsl(160, 65%, 41%)  → #249870
D3: hsl(160, 60%, 53%)  → #3DB88C
D4: hsl(160, 55%, 63%)  → #68C9A5
D5: hsl(160, 40%, 75%)  → #A0D9C5
```

**Step 2 — Contrast breaker** (Fintech → split-complementary):
```
hsl(310, 60%, 50%) → #CC33A3 (magenta-pink)
```

**Step 3 — CTA**:
```
Dark anchor: hsl(160, 20%, 12%) → #19211D
Warm push:   hsl(240, 85%, 55%) → #2B20E8 (deep blue-violet)
```

**Step 4 — Text**: apply the standard formulas from above.

**Step 5 — Semantic states**:
```
Success: hsl(160, 60%, 45%)  → muted seed (it's already green-ish!)
Warning: hsl(40,  75%, 55%)  → warm amber
Error:   hsl(350, 70%, 55%)  → clear red
Info:    hsl(160, 50%, 55%)  → lighter seed
```

**Result**: A fintech palette with teal depth, pink contrast flash, and near-black CTAs. The pink breaker would appear on "new feature" badges or critical alerts. The near-black CTA grounds every screen.

---

## Anti-patterns — common mistakes

| Mistake | Why it fails | Fix |
|---------|-------------|-----|
| Using the contrast breaker as a second background | Turns "flash" into "theme" — breaks rhythm | Limit breaker to 1–2 components per screen |
| Pure #000000 text on white cards | Temperature shock against tinted backgrounds | Use hue-tinted near-black: hsl(H, 15%, 15%) |
| Adding drop shadows to cards on saturated bg | Shadows compete with the depth stack | Remove shadows; lightness difference IS the shadow |
| Same border-radius everywhere | Monotonous, loses hierarchy | Vary: 50px pills for buttons, 16px cards, 12px inputs |
| Solid dividers on colored backgrounds | Feels heavy, slices the flow | Use dashed lines at low opacity |
| Linear gradient from D1 to D3 as background | Looks like a PowerPoint slide | Use solid D1 with D3 card overlays for depth |
| Multiple competing hero elements | No anchor — eye bounces | One hero number OR one hero image per screen |
| Breaker color for error states | Confuses decorative and semantic | Keep breaker decorative; red is always error |
| Even distribution of colors (20% each) | No hierarchy, no mood | 55%+ for dominant, 5–10% for accent |
| Changing the seed hue per screen | Breaks brand cohesion | Same seed everywhere; vary only lightness/saturation |
