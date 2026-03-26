# Mood profiles

Six pre-tuned profiles that demonstrate how the same structural formula produces entirely different emotional responses depending on the seed color. Each profile includes the seed, derived stack, contrast breaker, and component-level guidance.

---

## 1. Sport / Energy

**Feeling**: Explosive, motivating, high-octane. The app feels like it's cheering you on.

```
Seed:             hsl(245, 100%, 55%)    → Electric blue-violet
Depth stack:
  D1 (bg):        hsl(245, 100%, 43%)    → #3528FF deep
  D2 (mid):       hsl(245, 95%,  51%)    → #3935FA
  D3 (card):      hsl(245, 90%,  63%)    → #6F62FB
  D4 (elevated):  hsl(245, 85%,  73%)    → #9B92FC
  D5 (whisper):   hsl(245, 70%,  85%)    → #CBC6FD
Contrast breaker: hsl(55,  98%,  53%)    → #FDDE13 (canary yellow, complementary)
CTA primary:      hsl(245, 20%,  12%)    → #1A1A2E (dark anchor)
CTA secondary:    hsl(15,  100%, 62%)    → #FF643A (coral push)
```

**Component notes**:
- Hero numbers (step count, distance) at 48px white, aggressive and proud
- Contrast breaker used for achievement banners or widget showcase areas
- Background texture: concentric circles radiating from logo, 4% opacity
- Tab bar floats with strong pill shape, active tab in near-black
- Cards use generous 20px radius — rounded = friendly = "you can do this"
- Progress bars fill left-to-right with a subtle glow at the leading edge

**Real-world reference**: GO walking app, Nike Run Club, Strava

---

## 2. Fintech / Trust

**Feeling**: Composed, secure, serious about your money. Clean but not cold.

```
Seed:             hsl(220, 75%, 48%)     → Deep confident blue
Depth stack:
  D1 (bg):        hsl(220, 75%,  36%)    → #173B7A
  D2 (mid):       hsl(220, 70%,  44%)    → #2A4F96
  D3 (card):      hsl(220, 65%,  56%)    → #4A6DB5
  D4 (elevated):  hsl(220, 60%,  66%)    → #7490C8
  D5 (whisper):   hsl(220, 45%,  78%)    → #A8B9D8
Contrast breaker: hsl(160, 65%,  48%)    → #2AB57C (mint green, split-complementary)
CTA primary:      hsl(220, 15%,  10%)    → #15171E (dark anchor)
CTA secondary:    hsl(160, 65%,  48%)    → matches breaker (green = "go/confirm")
```

**Component notes**:
- Hero numbers for balance/portfolio value: 40px, weight 600, not 700 — confidence, not shouting
- Contrast breaker reserved for positive changes (+4.2%, success states)
- Red (hsl(0, 70%, 55%)) only for negative changes — never decorative
- Background texture: very subtle grid or fine horizontal lines, 2% opacity
- Cards use 12px radius — more structured, less playful
- Dividers can be solid (not dashed) at 0.5px — formality is appropriate here
- White breathing zones are larger — financial data needs room to land
- Tab bar uses a thin top border highlight instead of a floating pill

**Real-world reference**: Revolut, Robinhood, Wise

---

## 3. Social / Warm

**Feeling**: Inviting, human, emotionally warm. The app feels like a gathering place.

```
Seed:             hsl(15, 85%, 55%)      → Warm coral-orange
Depth stack:
  D1 (bg):        hsl(15,  85%,  43%)    → #C44420
  D2 (mid):       hsl(15,  80%,  51%)    → #D85A30
  D3 (card):      hsl(15,  75%,  63%)    → #E87F5C
  D4 (elevated):  hsl(15,  70%,  73%)    → #F0A588
  D5 (whisper):   hsl(15,  55%,  85%)    → #F5CFC0
Contrast breaker: hsl(195, 80%,  48%)    → #1895C4 (ocean blue, complementary)
CTA primary:      hsl(15,  20%,  15%)    → #2E211C (warm dark anchor)
CTA secondary:    hsl(45,  90%,  55%)    → #EDB820 (golden yellow)
```

**Component notes**:
- Avatars and profile images take center stage — faces are the content
- Hero element is often an image or illustration, not a number
- Contrast breaker for interactive elements: follow buttons, message indicators
- Background texture: subtle noise grain, 3% opacity — adds organic warmth
- Cards use 16px radius with soft inner shadows (exception: warmth justifies subtle shadow)
- Lots of circular shapes: round avatars, pill buttons, circular progress indicators
- The warm palette means text on dark bg can lean cream (#FFF8F0) instead of pure white

**Real-world reference**: Instagram (early), Bumble, Headspace

---

## 4. Zen / Minimal

**Feeling**: Calm, focused, breathing room everywhere. Less color, more space.

```
Seed:             hsl(165, 35%, 52%)     → Muted sage-teal
Depth stack:
  D1 (bg):        hsl(165, 35%,  40%)    → #427C6E
  D2 (mid):       hsl(165, 30%,  48%)    → #568E80
  D3 (card):      hsl(165, 25%,  60%)    → #7BA99C
  D4 (elevated):  hsl(165, 20%,  70%)    → #9BBFB5
  D5 (whisper):   hsl(165, 10%,  82%)    → #C5D4CF
Contrast breaker: hsl(35,  60%,  60%)    → #CC9F5C (warm sand, analogous accent)
CTA primary:      hsl(165, 25%,  18%)    → #22332E (deep forest)
CTA secondary:    hsl(35,  60%,  60%)    → matches breaker (warm against cool)
```

**Component notes**:
- Saturation is deliberately low everywhere — this IS the mood
- Hero element is whitespace itself — generous padding (32px+) is the design
- Typography does the heavy lifting: a refined serif or thin sans at 15-16px
- Contrast breaker used only for the single most important action per screen
- Background: solid flat colors, NO texture (texture = noise = anti-zen)
- Cards use 8–10px radius — subtle corners, almost rectangular
- Dividers are barely visible: 0.5px at 8% opacity
- The depth stack has smaller gaps (8–10% lightness) for softer transitions
- Breathing zones (white) can occupy 40-50% of the screen — that's intentional

**Real-world reference**: Calm, Bear (notes), Things 3

---

## 5. Luxury / Dark

**Feeling**: Exclusive, premium, nightclub-meets-gallery. High contrast, low volume.

```
Seed:             hsl(270, 45%, 25%)     → Deep aubergine purple
Depth stack:
  D1 (bg):        hsl(270, 45%,  13%)    → #1A0F29 (near-black with purple tint)
  D2 (mid):       hsl(270, 40%,  21%)    → #2B1D3F
  D3 (card):      hsl(270, 35%,  33%)    → #453560
  D4 (elevated):  hsl(270, 30%,  43%)    → #604D7A
  D5 (whisper):   hsl(270, 20%,  55%)    → #877A98
Contrast breaker: hsl(45,  75%,  60%)    → #D4B040 (gold, triadic warm)
CTA primary:      #FFFFFF                → white stands out on dark (inverted anchor)
CTA secondary:    hsl(45,  75%,  60%)    → gold accent
```

**Component notes**:
- The entire depth stack lives in the dark range (L% from 13 to 55)
- White text is the primary color — everything is inverted
- Gold contrast breaker for premium badges, exclusive features, pro tiers
- Background texture: fine diagonal lines or a silk-like subtle pattern at 2%
- Cards use glass-morphism: D3 at 30–40% opacity + 0.5px white border at 10%
- Typography: thin weight (300) for body, medium (500) for headings — never bold
- Imagery (photos, illustrations) should be desaturated or have a dark overlay
- The "hero number" pattern still works but in light gold or white, not primary
- Border-radius: 12–16px — smooth but not bubbly

**Real-world reference**: Spotify (dark), GOAT, Net-a-Porter

---

## 6. Playful / Youth

**Feeling**: Fun, energetic, slightly chaotic in a good way. Multiple accent colors allowed.

```
Seed:             hsl(330, 80%, 55%)     → Hot pink-magenta
Depth stack:
  D1 (bg):        hsl(330, 80%,  43%)    → #C41F6E
  D2 (mid):       hsl(330, 75%,  51%)    → #D73580
  D3 (card):      hsl(330, 70%,  63%)    → #E66AA0
  D4 (elevated):  hsl(330, 65%,  73%)    → #EF94BA
  D5 (whisper):   hsl(330, 50%,  85%)    → #F4C4D6
Contrast breaker: hsl(170, 75%,  50%)    → #20C9A0 (cyan-teal, complementary)
CTA primary:      hsl(60,  85%,  55%)    → #E0DF20 (electric yellow — a SECOND accent)
CTA secondary:    hsl(270, 70%,  55%)    → #8040D4 (purple — a THIRD accent)
```

**EXCEPTION to the formula**: Playful profiles are the one mood where multiple accent colors work. The rule becomes: one DOMINANT hue (pink, 55%+ of area), and up to 3 secondary accents used at 5–8% each. This only works when the overall vibe is explicitly playful — applying multi-accent to Fintech or Zen destroys their mood.

**Component notes**:
- Cards can have different accent color borders per card (cyan for social, yellow for achievements, purple for profile)
- Illustrations, stickers, and mascots are welcome — this is the one mood that benefits from visual "noise"
- Background: geometric shapes, confetti dots, or squiggles at 5–8% opacity
- Border-radius: 20–24px — maximum roundness, maximum friendliness
- Animations are more pronounced: bounces, wiggles, elastic easing
- Hero element can be an illustration or avatar, not just a number
- The breathing zones still exist but can have a tint (D5) instead of pure white

**Real-world reference**: Duolingo, Cash App, Figma

---

## Choosing a profile

The mood should match the **emotional job** of the app, not the industry. A meditation app for teenagers might use Playful, not Zen. A fitness app for executives might use Luxury, not Sport.

Ask: "What should the user FEEL when they open this app?"
- Pumped up → Sport/Energy
- Safe and in control → Fintech/Trust
- Connected to others → Social/Warm
- Calm and focused → Zen/Minimal
- Special and exclusive → Luxury/Dark
- Delighted and curious → Playful/Youth
