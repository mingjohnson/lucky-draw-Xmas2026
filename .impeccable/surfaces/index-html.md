---
version: 2
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface brief — index.html (Lucky Draw tool)

Scope: full visual reskin of the single-file lucky draw web tool for the company "C&M X'mas 2026 GAMETENDO" bingo party. Mode: operate. Audience: event host running the draw live on a ballroom big screen; the room watches the stage. Job: load images, run the draw ritual, follow state at a glance. Constraints: all current functionality (upload, URLs, samples, draw/reset/clear, sound, spacebar), browser persistence (IndexedDB + localStorage mirror, save pill), single self-contained HTML file, no build step.

## Direction contract

THESIS: The party's own brand kit, played as a retro 8-bit Christmas game — the tool is a game cartridge booted on the big screen, and the draw ritual is its boss fight. Supersedes the earlier neutral-SaaS direction (recorded in PRODUCT.md); the user supplied the party brand assets (LED banner, logo & icon set, bingo sheet) and approved the X'mas mockup.

OWN-WORLD: Night-purple game world (#360b76/#401487/#2a0a5e) with pixel stars and snow ground; cream panels (#fbf4e6) with 3–4px wood-brown pixel borders (#8a4a2b); hard offset block shadows (6px 6px 0, zero blur), square corners everywhere; gold (#f2b33d) reserved for the draw ritual; candy-stripe header divider from the LED banner; two Google pixel fonts (Press Start 2P display, Silkscreen body); the party's pixel-art assets as all iconography.

STORY: The host sees the whole board (pool, stage, history) in one viewport, hits one big gold cartridge button, and the room watches the quest-box stage pulse, then reveal the winner under a CALL #n ribbon with party-palette confetti.

FIRST VIEWPORT: Header (pixel logo, X'MAS 2026 GAMETENDO wordmark, POOL/DRAWN/Saved pills, sound toggle) above three zones: pool + inputs left, quest-box stage center with the gold DRAW! hero, drawn history right. All controls visible without scroll at 1440x900; stage leads the single-column stack on mobile.

FORM: Brand-pinned reskin (no roll — the supplied party assets pin the world). Mockup approved by user: .impeccable/mocks/xmas/ ("Approve — apply this to the live site now"). Energy: game-show lively, on-brand.

FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"
