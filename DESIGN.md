---
name: Bingo Image Lucky Draw — X'MAS 2026 GAMETENDO
description: A single-file lucky draw tool for the company "C&M X'mas 2026 GAMETENDO" bingo party, projected on a ballroom big screen — a retro 8-bit Christmas game world built from the party's own brand assets.
colors:
  night: "#360b76"
  night-2: "#401487"
  night-deep: "#2a0a5e"
  cream: "#fbf4e6"
  cream-2: "#f3e9d2"
  brown: "#8a4a2b"
  brown-dark: "#5e2f16"
  red: "#c8262e"
  red-dark: "#9e1a21"
  green: "#1f5c34"
  gold: "#f2b33d"
  gold-soft: "#fff8e1"
  gold-dark: "#c8850f"
  gold-hi: "#ffd86b"
  gold-lite: "#ffc95c"
  ink: "#3a2410"
  ink-2: "#7a5a3a"
  lavender: "#d9c8f5"
  save-green: "#7ee2a8"
typography:
  display:
    fontFamily: "'Press Start 2P', monospace"
    fontSize: "16px"
    lineHeight: 1.7
  headline:
    fontFamily: "'Press Start 2P', monospace"
    fontSize: "13px"
    lineHeight: 1.5
  title:
    fontFamily: "'Press Start 2P', monospace"
    fontSize: "10px"
  body:
    fontFamily: "'Silkscreen', monospace"
    fontSize: "11px"
    lineHeight: 1.5
  label:
    fontFamily: "'Press Start 2P', monospace"
    fontSize: "8px"
rounded:
  none: "0"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  2xl: "24px"
components:
  button-draw-hero:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.brown-dark}"
    rounded: "0"
    padding: "14px 16px"
    width: "100%"
    typography: "13px Press Start 2P"
  button-primary:
    backgroundColor: "{colors.red}"
    textColor: "#ffffff"
    rounded: "0"
    padding: "9px 14px"
  button-secondary:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink-2}"
    rounded: "0"
    padding: "9px 14px"
  stat-pill:
    backgroundColor: "{colors.night-deep}"
    textColor: "#ffffff"
    rounded: "0"
    padding: "6px 12px"
    typography: "9px Press Start 2P"
  card:
    backgroundColor: "{colors.cream}"
    rounded: "0"
    padding: "14px 16px"
---

# Design System: Bingo Image Lucky Draw — X'MAS 2026 GAMETENDO

## Overview

**Creative North Star: "The Christmas Cartridge"**

This tool runs the lucky-draw segment of the company "C&M X'mas 2026 GAMETENDO" bingo party, projected on a ballroom big screen. The party's own brand kit — pixel-art logo, quest box, gold coin, wreath, and a purple-night LED banner — pins the world: a retro 8-bit Christmas game. The tool is not a neutral SaaS board wearing a santa hat; it is a game cartridge booted up on the big screen. Every surface speaks the language of 1990s consoles — hard pixel borders, offset block shadows, checkerboard stage, candy-stripe divider — while the layout underneath stays a disciplined three-zone operator board, because a host still has to run the draw live without thinking.

The night-purple shell is the game world; cream cards with wood-brown pixel borders are the UI panels; gold is reserved for the draw ritual itself (the DRAW! cartridge button, the CALL ribbon, the winner frame). Motion is chiptune-style: steps() easing, blocky presses that physically sink 2–3px, a scale pulse on shuffle, confetti in the party palette on a win — and every animated device collapses to a plain fade under `prefers-reduced-motion`.

**Key Characteristics:**
- Night-purple world with cream panels, wood-brown 3–4px pixel borders, gold ritual accents.
- Two Google pixel fonts only: Press Start 2P for display/labels, Silkscreen for body — sizes run 7–16px by design (see The Pixel Type Rule).
- Hard offset shadows (`6px 6px 0` / `4px 4px 0`, zero blur) as the only elevation; pressed buttons translate into their shadow.
- Pixel-art brand assets (embedded data URIs) as all iconography; no emoji, no stroke-SVG icon set.
- Motifs from the party banner: candy-stripe header divider, pixel stars and snow ground behind the board, checkerboard stage.
- Square corners everywhere (`border-radius: 0`) — rounding is off-world.

## Colors

### World (night purples)
- **Night** (#360b76): page background and header base.
- **Night 2** (#401487): gradient partner and checkerboard tint (`rgba(64,20,135,0.35)` on the stage).
- **Night Deep** (#2a0a5e): recessed wells — stat pills, header gradient end (`rgba(42,10,94,0.95)`).

### Panel (cream & wood)
- **Cream** (#fbf4e6): all cards and raised panels.
- **Cream 2** (#f3e9d2): secondary fills — inset tracks, disabled buttons, hover states.
- **Wood Brown** (#8a4a2b): every structural border, 3–4px, solid.
- **Wood Dark** (#5e2f16): headings and strong text on cream.

### Ritual (gold)
- **Gold** (#f2b33d): the DRAW! hero, CALL ribbon, winner frame inset, gold-dark (#c8850f) its shaded edge; **Gold Hi** (#ffd86b) / **Gold Lite** (#ffc95c) are the cartridge highlight steps; **Gold Soft** (#fff8e1) the pale tint behind the winner caption zone.

### Semantic
- **Present Red** (#c8262e) on **Red Dark** (#9e1a21): primary action buttons (Upload, Load Samples), active tab, hover accents.
- **Tree Green** (#1f5c34): drawn-count badge fill.
- **Save Green** (#7ee2a8): the "Saved ✓" pill text on night — a status light, never a surface.

### Text
- **Ink** (#3a2410) and **Ink 2** (#7a5a3a): body and metadata on cream.
- **White** and **Lavender** (#d9c8f5): text on the night stage — measured on the actual dark stage background (#360b76–#401487), white is 10+:1, lavender ~6:1, gold ~5.5:1. (The static detector samples the translucent checker gradient mid-blend and reports false low contrast.)

### Named Rules

**The Gold Rule.** Gold appears only where the ritual lives: the DRAW! button, the CALL ribbon, the winner frame, the draw-number pill, the brand tagline. If a new element wants gold, it must answer: is this part of the draw moment? Otherwise it takes red, green, or a neutral.

**The Border-First Rule.** Structure comes from solid 3–4px wood-brown borders and hard offset shadows — never blur, never hairlines, never glass.

## Typography

**Display / Label Font:** Press Start 2P (Google Fonts, monospace fallback) — the arcade voice, used for the brand, headings, buttons, pills, ribbons, and the winner caption.
**Body Font:** Silkscreen (Google Fonts, monospace fallback) — the readable pixel text for helper copy, inputs, pool/history labels, sub-status lines.

### Hierarchy
- **Display** (Press Start 2P, 16px, 1.7): the winner caption ("Candy Cane"). In a pixel face this renders with the visual weight of a ~32px conventional headline — sized for projection distance.
- **Headline** (Press Start 2P, 13px, 1.5): the brand wordmark "X'MAS 2026 GAMETENDO" and the DRAW! hero label.
- **Stage prompt** (Press Start 2P, 11px, 1.8): "HIT THE QUEST BOX TO DRAW" on the stage.
- **Title** (Press Start 2P, 10px): card headers (IMAGE POOL, DRAW STAGE, DRAWN HISTORY).
- **Body** (Silkscreen, 10–12px): pool/history labels, buttons' companion text, helper copy, toasts.
- **Label** (Press Start 2P, 7–9px): stat pills, badges, CALL ribbon, the "OR QUICK START" divider, button microcopy. Press Start 2P is a display face with a large x-height relative to its em; 7–9px in this face reads like 10–13px of a text face, and the audience-facing copy that must be read at distance is set larger (see The Projection Rule).

### Named Rules

**The Pixel Type Rule.** Only the two pixel faces, only the sizes on the 7/8/9/10/11/12/13/16 ramp. Conventional-size lint (11px floors, Inter-era type scales) does not apply to pixel faces — legibility is judged on captures, and the operator context is a laptop an arm's length away plus a projected stage.

**The Projection Rule.** What the room must read — the drawn image, the winner caption, the CALL number — is large and high-contrast on the night stage. Chrome serves the operator and may be compact. Never shrink the winner caption, never promote chrome to display size.

## Layout

A full-width shell with a sticky header (pixel logo, brand block, stat pills, save pill, sound toggle) above a three-zone board: **~370px pool column | fluid stage | ~370px history rail**, 16–20px gaps, 16–24px page padding. The candy-stripe divider (repeating red/white/green gradient, a pinned motif from the party LED banner) separates header from board. Behind everything, the body pseudo-elements paint pixel stars and a snow ground — pure CSS, pointer-events none.

Everything fits one viewport at 1440×900 — the host never scrolls mid-event. At ≤1240px the history rail drops below a two-column layout; at ≤860px the grid collapses to one column and the stage orders itself first (`order: -1`), so on mobile the draw still leads.

## Elevation & Depth

Elevation is pixel-art physics: hard offset block shadows, zero blur, and buttons that physically sink when pressed.

**Shadow Vocabulary:**
- `6px 6px 0 rgba(0,0,0,0.35)` (`--shadow-px`) — top-level cards and the DRAW! hero.
- `4px 4px 0 rgba(0,0,0,0.3)` (`--shadow-px-sm`) — secondary buttons, pills, small panels.
- `3px 3px 0 rgba(0,0,0,0.4)` — header chips, badges, hovered pool tiles.
- Press feedback: `translate(2px,2px)` (hero: `translate(3px,3px)`) with the shadow shrinking to match — the button sinks into the panel.
- Winner state: `inset 0 0 0 4px gold, inset 0 0 48px rgba(242,179,61,0.35)` — the one licensed glow, an inset "powered-up" aura on the stage frame only, present only while a winner shows.

### Named Rules

**The No-Blur Rule.** Except the winner's inset gold aura, no shadow carries a blur radius. A soft drop shadow is off-world; if depth is needed, offset it harder or add a darker border step.

## Shapes

One radius: **0**. Square corners on every card, button, pill, input, and frame. Dashed 2px brown borders mark invitation zones (drop zone, empty states, history well). Pixel borders are 3–4px solid wood brown; the winner frame swaps its aura inset instead of its border.

## Components

### Buttons
Chunky cartridge controls: Press Start 2P microcopy (8–13px), 3–4px wood border, hard offset shadow, steps() transitions, sink-on-press.
- **DRAW! hero** (signature): full-width gold cartridge, brown-dark text, coin icon, `--shadow-px`; hover brightens to Gold Hi; press sinks 3px; disabled swaps to Cream 2 with Ink 2 text and no shadow — never faded gold.
- **Primary** (Upload Files, Load X'Mas Samples): Present Red fill, white text.
- **Secondary** (Paste URLs, Reset Round): Cream fill, Ink 2 text.
- **Danger-soft** (Clear All): Cream 2 fill, Present Red text.
- **Sound toggle**: night-deep chip with ♪/✕ label.

### Stat pills & chips
Night-deep rectangles with wood borders and Press Start 2P 9px values: POOL (gift icon, white), DRAWN (coin icon, gold), Saved ✓ (wreath icon, Save Green — pulses briefly after each autosave). Count badges on card headers are gold (pool), green (history) squares.

### Cards
Cream panels, 4px wood border, `--shadow-px`. Header row carries a Title label and count badge; body pads 14–16px.

### Inputs
Cream fill, 3px wood border, Silkscreen text; focus swaps the border to Present Red with a `3px 3px 0 rgba(0,0,0,0.25)` offset — no outline, no ring. The drop zone is the dashed variant with a gift icon, "DROP IMAGES HERE".

### Pool tiles & history rows
Pool tiles are square pixel-thumbnail cards (`image-rendering: pixelated`) with a Silkscreen label strip; hover lifts the border to red and reveals a remove button. History rows are thumbnail + label + gold call-order badge; the latest draw gets the gold-soft tint.

### Stage (signature)
The showcase frame is the night world itself: linear-gradient Night → Night 2 under a 24px `repeating-conic-gradient` checkerboard, 4px wood border, minimum 340px. Empty state: the pixel quest box with a hard drop-shadow and "HIT THE QUEST BOX TO DRAW". Shuffling: 0.28s `steps(2)` scale pulse. Winner: the inset gold aura, the image enters on a 0.4s `steps(5)` pixel pop, the red CALL #n ribbon drops in the corner, confetti fires in the party palette (red/green/gold/cream/white), and the 16px pixel caption lands beneath with a pool-arithmetic sub-status ("REMOVED FROM POOL · 11 REMAINING").

### Toasts
Night-deep bars with gold Silkscreen text and a wood border, centered above the bottom edge.

### Motion
Routine transitions run 0.15–0.2s, frequently with `steps(2–3)` easing to keep the chiptune feel. Ritual moments: shuffle pulse 0.28s steps(2) infinite; winner reveal 0.4s `steps(5)`; toast rise 0.25s. Under `prefers-reduced-motion`, the pulse becomes an opacity fade (shuffleFade 0.5s), the reveal a plain fade, and the confetti canvas never fires (guarded in JS).

### Iconography & assets
All imagery is the party's pixel-art brand kit (logo, quest box, coin, gift, wreath, tree, santa, snowman, bell, candy cane, sled, gingerbread house), downscaled to 256px and embedded as data URIs in an `ASSETS` map; `<img class="pix" data-asset="…">` tags carry a 1px transparent placeholder `src` and are hydrated by `hydrateAssets()` on render. `image-rendering: pixelated` everywhere. No emoji in interface chrome; ♪/✕/★/↺ glyphs only where a pixel icon doesn't exist (sound toggle, ribbon star, reset).

## Do's and Don'ts

### Do:
- **Do** reserve gold for the draw ritual (DRAW!, CALL ribbon, winner frame, draw-number pill) — the Gold Rule.
- **Do** build structure from 3–4px solid wood-brown borders and hard offset shadows — zero blur except the winner's inset aura.
- **Do** keep corners at `border-radius: 0` and images at `image-rendering: pixelated`.
- **Do** keep the whole board visible without scroll at 1440×900, and keep the stage first in the mobile stack.
- **Do** provide a `prefers-reduced-motion` fade for every ritual animation, and gate confetti in JS the same way.
- **Do** set audience-facing text for projection distance; judge pixel-font sizes on captures, not on conventional px floors.

### Don't:
- **Don't** introduce blur shadows, glassmorphism, hairline borders, or rounded corners — all off-world.
- **Don't** add a third font family or conventional px sizes; the ramp is 7/8/9/10/11/12/13/16 in the two pixel faces.
- **Don't** use emoji or stroke-SVG icons where a brand pixel asset exists.
- **Don't** recolor chrome gold; red and green are action/semantic, gold is ritual.
- **Don't** break the single-file constraint: everything — fonts aside from Google Fonts CDN, all images as data URIs — ships in one self-contained `index.html` with no build step.
