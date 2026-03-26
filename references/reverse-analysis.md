# Reverse analysis — Diagnose, prescribe, redesign

A complete workflow for analyzing an existing app page (from screenshot, recording, or code), diagnosing design problems, and generating 2–3 concrete redesign directions.

This is the inverse of the forward derivation chain. Forward: seed → formulas → design system. Reverse: existing page → extract parameters → find gaps → re-derive alternatives.

---

## Phase 1 — Extraction (read the page)

Before judging anything, extract raw facts. No opinions yet.

### 1A. From screenshots or recordings

Extract these 9 data points by sampling the image:

```
EXTRACT                     HOW
────────────────────────    ─────────────────────────────────────────
1. Dominant bg color        Sample the largest solid area → HSL
2. Card/surface colors      Sample 3–5 card backgrounds → HSL each
3. Accent/highlight color   Find the brightest or most different element → HSL
4. Text colors              Sample heading, body, caption → hex each
5. Border-radius values     Estimate from card corners: sharp(2–4), moderate(8–12), round(16–24), pill(50)
6. Spacing feel             Tight(elements touching), moderate(clear gaps), spacious(lots of air)
7. Font weights visible     Thin(100–300), regular(400), medium(500–600), bold(700–900)
8. Typography hierarchy     How many distinct size levels? Are they evenly spaced or dramatic jumps?
9. Scroll rhythm            Map intensity top→bottom: which sections are saturated, which are breathing?
```

### 1B. From code (HTML/CSS/React/SwiftUI)

Extract the same 9 data points programmatically:

```
EXTRACT                     WHERE TO FIND
────────────────────────    ─────────────────────────────────────────
1. Dominant bg color        body/root background, main container bg
2. Card/surface colors      .card, .surface, .container background values
3. Accent/highlight color   :root variables named accent/primary/brand, button backgrounds
4. Text colors              color properties on h1–h6, p, span, label
5. Border-radius values     border-radius on cards, buttons, inputs, avatars
6. Spacing                  padding/margin/gap values on major containers
7. Font weights             font-weight declarations across component hierarchy
8. Typography hierarchy     font-size values: list all unique sizes, sort descending
9. Scroll rhythm            Order of components in the page tree → map bg colors top to bottom
```

### 1C. Build the extraction report

Organize findings into a structured format before proceeding to diagnosis:

```
EXTRACTION REPORT
═══════════════════════════════════════════════

Colors found:
  Dominant bg:    hsl(___,___,___) → hex ______
  Card surfaces:  [list with HSL]
  Accent:         hsl(___,___,___) → hex ______
  Text heading:   ______
  Text body:      ______
  Text caption:   ______

Structural values:
  Border-radius:  [list all distinct values found]
  Spacing range:  min ___px — max ___px
  Font weights:   [list all distinct weights found]
  Font sizes:     [list all distinct sizes, descending]

Scroll rhythm (top → bottom):
  Section 1:  [bg color] — [intensity: high/med/low]
  Section 2:  [bg color] — [intensity: high/med/low]
  ...
```

---

## Phase 2 — Diagnosis (find what's wrong)

Run the extracted data through 10 diagnostic checks. Each check produces one of three results: PASS, WARN, or FAIL.

### Check 1 — Depth stack coherence

Does the page use a monochromatic depth system?

```
PASS: 3+ surface colors share the same hue (±10°), differing only in S and L.
      Adjacent layers differ by 8–15% lightness.
WARN: Colors share a hue but lightness jumps are uneven (some <5%, some >20%).
FAIL: Surface colors come from 3+ unrelated hues with no clear hierarchy.
      Or: only 1–2 colors used, everything looks flat.
```

**If FAIL**: The page has no depth system. The most common cause of a "cheap" feel.

### Check 2 — Contrast breaker presence and role budget

Is there a single high-contrast accent used within its role budget?

```
PASS: Exactly 1 accent color with hue distance ≥ 90° from dominant.
      Role budget respected: ≤1 data container, ≤2 functional, ≤2 decorative.
      Total instances ≤ 5 per screen. Data container area ≤ 15%.
WARN: Accent exists but exceeds role budget (e.g., 6+ instances).
      Or: data container area > 15% (accent becomes second theme).
      Or: hue distance < 90° (accent doesn't pop enough).
FAIL: No accent color at all (everything is same-hue).
      Or: 3+ competing accent colors (visual chaos).
```

**Role budget explained**: The same accent color playing 6 roles (Hero bg, CTA, section marker, tab button, progress bar, date highlight) turns a "flash" into a "second identity." Count the roles: data containers (Hero card), functional elements (buttons, toggles), decorative elements (indicators, badges). Each category has a cap. If the accent is the primary data container (large area), reduce decorative uses to ≤1 to compensate.

### Check 3 — Breathing zones

Does the page have achromatic rest areas?

```
PASS: White or near-white sections occupy 15–30% of scrollable area.
      They appear between saturated sections, creating rhythm.
WARN: White exists but < 10% (too little rest) or > 50% (too much, design feels empty).
FAIL: No white/neutral sections at all — saturated color everywhere.
      Or: the page is almost entirely white with colored elements floating randomly.
```

### Check 4 — Typography hierarchy

Is there a clear, consistent type scale?

```
PASS: 4–5 distinct font sizes with clear purpose (hero, heading, body, caption).
      Size jumps are proportional (roughly 1.25–1.5× ratio between levels).
      At most 2 font families. At most 3 font weights.
WARN: 6+ font sizes (too many levels, hard to scan).
      Or: sizes are too close together (14, 15, 16 — no clear distinction).
      Or: 3+ font families (visual noise).
FAIL: Random sizes with no pattern.
      Or: everything is approximately the same size (no hierarchy at all).
      Or: hero element exists but is barely larger than body text.
```

### Check 5 — Border-radius consistency

Are corners consistent within each hierarchy level?

```
PASS: At most 3 distinct radius values, each assigned to a clear level
      (e.g., 16px for cards, 8px for inputs, 50px for pills).
WARN: 4–5 distinct values — some redundancy (8px and 10px both exist).
FAIL: 6+ distinct values, or same-level elements have different radii
      (one card is 8px, the adjacent card is 20px for no reason).
```

### Check 6 — Spacing system

Is spacing systematic or arbitrary?

```
PASS: Spacing values are multiples of a base unit (8px: 8, 16, 24, 32, 48).
      Consistent padding within same-type containers.
WARN: Mostly consistent but with 1–2 outliers (a random 13px gap).
FAIL: Spacing feels random — containers have different padding for no reason.
      Or: everything is crammed together with no breathing room.
      Or: excessive spacing everywhere making the page feel abandoned.
```

### Check 7 — Color temperature consistency

Do text colors, borders, and backgrounds share a temperature family?

```
PASS: Text on white uses tinted near-black (leaning toward the dominant hue).
      Borders and dividers share the same temperature as the palette.
WARN: Pure #000000 text used on white, creating slight temperature clash.
FAIL: Warm-tinted text on cool backgrounds (or vice versa).
      Or: borders/dividers in a completely different hue from the palette.
```

### Check 8 — Visual weight distribution

Does the page follow the inverted triangle (heavy top, light bottom)?

```
PASS: Top 30% has the largest/boldest elements. Intensity decreases downward.
      Scrolling feels like a natural flow from impact → detail → rest.
WARN: Weight is evenly distributed (no clear entry point — eye doesn't know where to start).
FAIL: Bottom-heavy (the most important content is buried below the fold).
      Or: weight clusters in the middle with weak top and bottom.
```

### Check 9 — Scroll rhythm

Does color intensity follow a heartbeat pattern?

```
PASS: Alternating high→medium→rest→high→rest pattern.
      No two adjacent sections at the same intensity.
WARN: Generally rhythmic but with one flat stretch (3+ sections at same intensity).
FAIL: No rhythm — all sections feel the same.
      Or: chaotic — intensity jumps randomly with no pattern.
```

### Check 10 — Harmony between layers

Do color, typography, components, and illustrations feel like they came from the same design system?

```
PASS: Round cards + round fonts + organic illustrations (all warm).
      Or: sharp cards + geometric fonts + clean icons (all cold).
      The mood is consistent across all layers.
WARN: One layer contradicts the rest (e.g., playful round illustrations inside a sharp formal layout).
FAIL: Multiple contradictions — looks like 3 different designers worked on the page
      without talking to each other.
```

### Check 11 — Illustration style consistency

Do ALL visual assets on the page share a single rendering style?

```
PASS: All illustrations/graphics use the same rendering approach:
      all flat vector, OR all line-art, OR all 3D, OR all photographic.
      Line weight, detail density, and color range are consistent.
WARN: Mostly consistent but one outlier (e.g., one icon set differs from the rest).
FAIL: Mixed rendering styles on the same page — e.g., flat silhouette character
      alongside a semi-realistic 3D plate rendering.
      Or: illustration colors introduce hues not in the palette.
```

**Why this is separate from Check 10**: Check 10 catches mood contradictions (round vs sharp). Check 11 catches rendering technique contradictions — two illustrations can both "feel warm" but if one is a flat vector and the other is a 3D render, they break visual coherence. This is the most common illustration mistake: sourcing assets from different libraries/generators without unifying the style.

### Check 12 — Section transitions

Are transitions between background zones handled smoothly?

```
PASS: When adjacent sections differ by ≥30% lightness, a gradient
      transition strip (40-80px) bridges them.
      Or: all section boundaries have ≤15% lightness difference (no transition needed).
WARN: One transition is too abrupt (hard edge between very different zones).
FAIL: Multiple hard edges between high-contrast zones (e.g., deep purple
      directly touching pure white with no transition).
```

### Diagnosis summary format

After running all 12 checks, compile results:

```
DIAGNOSIS SUMMARY
═══════════════════════════════════════════════

                        Result    Severity
1. Depth stack          [P/W/F]   [if F: critical]
2. Contrast breaker     [P/W/F]   [if F: high]
3. Breathing zones      [P/W/F]   [if F: high]
4. Typography           [P/W/F]   [if F: medium]
5. Border-radius        [P/W/F]   [if F: low]
6. Spacing system       [P/W/F]   [if F: medium]
7. Color temperature    [P/W/F]   [if F: medium]
8. Visual weight        [P/W/F]   [if F: high]
9. Scroll rhythm        [P/W/F]   [if F: high]
10. Layer harmony       [P/W/F]   [if F: critical]
11. Illustration style  [P/W/F]   [if F: high]
12. Section transitions [P/W/F]   [if F: medium]

Overall health:  ___/12 passes
Critical issues: [list FAIL items with severity ≥ high]
```

---

## Phase 3 — Prescription (what to fix and why)

For each FAIL or WARN, generate a specific prescription. The prescription format:

```
PROBLEM:      [What the check found]
WHY IT HURTS: [What the user perceives — "feels cheap", "hard to scan", etc.]
FIX:          [Specific action with concrete values]
FORMULA USED: [Which formula from the skill derives the correct value]
```

### Prescription templates by check

**Check 1 FAIL — No depth stack:**
```
PROBLEM:      Surface colors have no systematic relationship.
WHY IT HURTS: The page feels flat — like everything is on the same plane.
              Users can't tell what's a container vs. what's content.
FIX:          Pick the dominant color as seed. Derive D1–D5 using the depth stack formula.
              Replace all surface colors with the nearest depth stop.
FORMULA:      SKILL.md Step 2 — Derive the depth stack
```

**Check 2 FAIL — No contrast breaker:**
```
PROBLEM:      Every element lives in the same hue family. Nothing "pops."
WHY IT HURTS: The eye has nowhere to go — everything registers at the same priority.
              Key actions (CTA, important data) don't stand out.
FIX:          Calculate the contrast breaker from the seed (complementary, split-comp, etc.).
              Apply it to exactly 1–2 focal elements. Keep area under 8%.
FORMULA:      SKILL.md Step 3 — Derive the contrast breaker
```

**Check 2 FAIL — Too many accents:**
```
PROBLEM:      3+ accent colors compete for attention.
WHY IT HURTS: The page feels "noisy" — the eye bounces between competing focal points.
              Nothing feels important because everything screams.
FIX:          Pick the ONE accent closest to the formula's recommended hue distance.
              Demote all others to depth stack colors or remove them.
              If the mood is Playful, allow up to 3 accents but enforce area limits (5–8% each).
FORMULA:      SKILL.md Step 3 — contrast breaker area rules
```

**Check 3 FAIL — No breathing zones:**
```
PROBLEM:      Saturated color covers the entire page with no rest areas.
WHY IT HURTS: Visual fatigue after 1–2 screens. Users feel "overwhelmed" without
              knowing why. Retention drops because scrolling feels exhausting.
FIX:          Insert white (#FFF or near-white) sections between every 2 saturated sections.
              Target 15–25% of scrollable area as white.
              Settings pages, lists, and text-heavy content should always be on white.
FORMULA:      SKILL.md anti-monotony Layer 2 — Achromatic breathing zones
```

**Check 4 FAIL — No type hierarchy:**
```
PROBLEM:      Font sizes are random or too similar.
WHY IT HURTS: Users can't scan the page — they don't know what's a heading vs. a label.
              Information architecture collapses when everything looks equally important.
FIX:          Establish 4–5 size levels with 1.3× ratio between each.
              Assign weights from the WEIGHT scale formula.
              Limit to 2 font families maximum.
FORMULA:      full-design-system.md Section 1 — Typography system
```

**Check 5 FAIL — Inconsistent radius:**
```
PROBLEM:      Same-level elements have different border-radius values.
WHY IT HURTS: Subconsciously feels "unfinished" — like components were copied from
              different design systems. Erodes trust in product quality.
FIX:          Derive 3 radius values from the ROUNDNESS scale.
              Apply card radius to ALL cards, button radius to ALL buttons, etc.
FORMULA:      full-design-system.md Section 2 — Border-radius formula
```

**Check 6 FAIL — Random spacing:**
```
PROBLEM:      Padding and gaps use arbitrary values.
WHY IT HURTS: Layout feels "off" — elements are either too close or too far apart
              with no consistent logic. Looks amateur.
FIX:          Calculate base_space from the DENSITY scale (20 - DENSITY).
              Replace all spacing with multiples of base_space (0.6×, 1×, 1.2×, 1.5×, 3×).
FORMULA:      full-design-system.md Section 2 — Spacing system
```

**Check 7 FAIL — Temperature clash:**
```
PROBLEM:      Text, borders, or illustrations clash in color temperature with the palette.
WHY IT HURTS: Feels like elements "don't belong together" — a subtle uncanniness
              that users sense but can't articulate.
FIX:          Tint near-black text toward the seed hue: hsl(H, 15%, 15%).
              Tint borders and dividers toward the seed hue.
              Ensure illustrations use only palette-derived colors.
FORMULA:      SKILL.md Step 5 — Typography-color integration
```

**Check 8 FAIL — Bad visual weight:**
```
PROBLEM:      Most important content isn't at the top, or weight is evenly distributed.
WHY IT HURTS: Users open the app and don't know where to look first.
              The "story" of the page is unreadable.
FIX:          Move the highest-impact element (hero number, primary card) to the top 30%.
              Decrease font size, weight, and saturation as the page scrolls down.
FORMULA:      full-design-system.md Section 3 — Visual weight distribution
```

**Check 9 FAIL — No scroll rhythm:**
```
PROBLEM:      All sections feel the same intensity — no peaks or valleys.
WHY IT HURTS: Scrolling is boring. No "moments" that make users pause.
              The page feels like a spreadsheet, not an experience.
FIX:          Map sections to the rhythm formula: saturated→medium→breathe→PUNCH→rest→fade.
              Ensure the contrast breaker appears after a breathing zone (maximum impact).
FORMULA:      SKILL.md Step 7 — The rhythm formula
```

**Check 10 FAIL — Layer disharmony:**
```
PROBLEM:      Different design layers (color, type, components, illustrations) express
              contradictory moods.
WHY IT HURTS: The app feels "frankensteined" — assembled from parts that don't share DNA.
              Users feel confused about what kind of product this is.
FIX:          Pick ONE mood profile. Re-derive all 6 parameter scales.
              Apply scale values to every layer. Every component must agree on the same mood.
FORMULA:      full-design-system.md — The parameter scales table
```

---

## Phase 4 — Redesign options (3 directions)

Always generate exactly 3 redesign options, ordered from conservative to radical. Each option is a self-contained design brief.

### Option A — "Tune-up" (fix problems, keep identity)

Preserve the existing seed color and overall mood. Only fix the FAIL and WARN items from the diagnosis.

```
Approach:
  - Keep current seed color
  - Keep closest matching mood profile
  - Fix only the diagnosed problems using the prescription formulas
  - Minimal visual disruption — users won't feel "everything changed"

Generate:
  - Corrected color palette (depth stack + breaker if missing)
  - Corrected spacing/radius/type values
  - Side-by-side before/after for each fixed element
  - Effort estimate: LOW
```

This option is best when the existing design is "80% there" — the identity is right but execution has gaps.

### Option B — "Rebalance" (same seed, different mood)

Keep the brand color but shift the mood profile. This changes typography, components, motion, and illustration while preserving color recognition.

```
Approach:
  - Keep current seed color (H stays, may adjust S and L slightly)
  - Switch to a different mood profile that better fits the app's purpose
  - Re-derive ALL parameter scales from the new mood
  - Re-derive typography, components, layout, motion, illustration

Generate:
  - Full new design system from the new mood profile
  - New parameter scale values with comparison to current
  - Key component mockups showing the shift
  - Text-to-image prompts for new illustration style
  - Effort estimate: MEDIUM
```

This option is best when the color is fine but the "feel" is wrong — e.g., a meditation app that accidentally feels like a fintech app.

### Option C — "Reimagine" (new seed, new mood)

Start fresh. Propose a new seed color and mood profile based on the app's purpose, not its current implementation.

```
Approach:
  - Analyze the app's PURPOSE (what users should feel)
  - Select the mood profile that matches that emotion
  - Derive a new seed color that serves the mood
  - Build the complete design system from scratch

Generate:
  - Reasoning for why a different seed + mood is recommended
  - Full new design system (all 8 layers)
  - Complete palette with CSS variables
  - Text-to-image prompts for all visual assets
  - Migration guide: what changes from old → new
  - Effort estimate: HIGH
```

This option is best when the current design is fundamentally misaligned with the product's purpose — solving symptoms won't help; the foundation needs replacing.

### Output format for each option

Each option should be presented with:

```
OPTION [A/B/C] — "[Name]"
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Summary:    [1 sentence: what changes and what stays]
Mood:       [profile name] → WEIGHT=_, ROUNDNESS=_, DENSITY=_, MOTION=_, ORNAMENT=_, TEMP=_
Seed:       hsl(H, S%, L%) → #hex
Effort:     LOW / MEDIUM / HIGH

Palette:
  D1: #___  D2: #___  D3: #___  D4: #___  D5: #___
  Breaker: #___  CTA: #___

Typography:
  Display: [font name], weight [N]
  Body: [font name], weight 400
  Sizes: hero [N]px → heading [N]px → body [N]px → caption [N]px

Components:
  Radius: card [N]px, button [N]px, input [N]px
  Spacing base: [N]px
  Border: [N]px / none
  Shadow: [description] / none

Key changes from current:
  1. [specific change with before→after values]
  2. [specific change with before→after values]
  3. ...

[If Option B or C] Text-to-image style prompt:
  "[complete STYLE block for generating matching illustrations]"
```

---

## The complete workflow — step by step

When given a screenshot, recording, or code to analyze:

```
STEP    ACTION                                          OUTPUT
────    ─────────────────────────────────────────       ─────────────────────────────
1       Extract: sample colors, measure radius,          Extraction report
        list font sizes, map scroll sections

2       Diagnose: run 10 checks against extracted        Diagnosis summary with
        data, score each P/W/F                           PASS/WARN/FAIL per check

3       Identify seed: pick the dominant bg color        Seed HSL + nearest mood
        as seed, match to nearest mood profile           profile identification

4       Reverse-map scales: estimate current             Current scale values
        WEIGHT/ROUNDNESS/DENSITY/MOTION/ORNAMENT/        (even if inconsistent)
        TEMPERATURE from extracted values

5       Prescribe: for each FAIL/WARN, write             Problem → Fix → Formula
        specific prescription with concrete values        for each issue

6       Generate Option A: fix diagnosed problems        Tune-up brief
        using prescriptions, keep seed + mood

7       Generate Option B: keep seed, propose a          Rebalance brief
        better-fitting mood profile, re-derive all

8       Generate Option C: propose new seed + mood       Reimagine brief
        based on app purpose, build from scratch

9       Present all 3 options with visual comparison     Side-by-side summary
```

### Adapting to input type

**Screenshot only (no code)**: Extraction is visual — estimate values from pixel inspection. Radius and spacing will be approximate. Note uncertainty in the report. Diagnosis is still fully applicable.

**Code only (no screenshot)**: Extraction is precise — read exact values from CSS/styles. But harder to judge scroll rhythm and visual weight without seeing the rendered result. Recommend rendering the code first if possible.

**Screenshot + code**: Best case. Use code for precise values, screenshots for visual judgment (rhythm, weight, harmony). Cross-reference for accuracy.

**Screen recording / video**: Extract multiple frames to capture scroll behavior and transitions. Can also diagnose motion (MOTION scale) which is invisible in static screenshots. Best input for Check 9 (scroll rhythm).

---

## Diagnosis severity guide

When multiple issues are found, prioritize fixes in this order:

```
CRITICAL (fix these first — they define the overall feel):
  - Check 10: Layer harmony
  - Check 1: Depth stack
  These affect the "DNA" of the design. If these are wrong, fixing details is pointless.

HIGH (fix next — they affect scannability and rhythm):
  - Check 2: Contrast breaker
  - Check 3: Breathing zones
  - Check 8: Visual weight
  - Check 9: Scroll rhythm
  These affect whether users can navigate and stay on the page.

MEDIUM (fix after — they affect polish and professionalism):
  - Check 4: Typography hierarchy
  - Check 6: Spacing system
  - Check 7: Color temperature
  These affect whether the app feels "finished" vs. "draft."

LOW (fix last — they affect detail craft):
  - Check 5: Border-radius consistency
  Small inconsistencies that most users won't consciously notice,
  but designers and detail-oriented users will feel.
```

Option A (Tune-up) should fix all CRITICAL and HIGH issues. MEDIUM and LOW are nice-to-have.
Option B (Rebalance) inherently fixes everything because it re-derives from a clean mood profile.
Option C (Reimagine) replaces everything.
