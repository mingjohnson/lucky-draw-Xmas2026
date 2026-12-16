# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Primary: a corporate event host/MC running a bingo-style image lucky draw at town halls and annual dinners, operating the tool live while it is projected on a big screen to a large audience. Secondary: the audience watching the reveal.

## Product Purpose
Runs a visual lucky draw: the host loads a pool of images (file upload, image URLs, or a built-in sample set), then draws them one at a time with a shuffle-and-reveal ritual. Drawn images leave the pool and collect in a history board. Success means the room can follow the draw at a glance from a distance and the host can run it without instructions.

## Positioning
A zero-install, zero-account, single-file web tool: open the URL and the draw runs entirely in the browser, with the board auto-saved locally. No server, no signup, nothing to set up before the event.

## Operating Context
Live corporate events (town halls, annual dinners); projected on a big screen, often in a darkened ballroom; the host stands away from the laptop. The board must survive an accidental refresh mid-event (browser persistence).

## Capabilities and Constraints
- Confirmed functionality to preserve: image upload (drag/drop + picker), add-by-URL with optional labels, 16-image sample preset, shuffle/reveal draw with sound effects and confetti, reset round (restore drawn items), clear board, remove single pool item, draw history board, sound toggle, spacebar-to-draw.
- Browser auto-save (IndexedDB with localStorage fallback) with header save-status pill must be preserved.
- Single self-contained `index.html`, no build step, static hosting on Vercel.
- Copy may be rewritten; functionality, persistence, and the single-file constraint may not.

## Brand Commitments
Standing preference (confirmed 2026-12-15): the conventional category standard ("the usual"), executed at the craft level of Linear / Notion — crisp neutral SaaS, precise spacing. Chosen over bolder visual worlds in the impeccable direction round; do not re-litigate without new evidence. The draw moment (shuffle + reveal) stays lively but restrained: a clear winner moment with modest motion.

UPDATE 2026-12-15 (later same day, supersedes for this event): the tool is the lucky-draw session of the company's "C&M X'mas 2026 GAMETENDO" bingo party. The party's pixel-art Christmas video-game identity is now the binding brand commitment, with real assets on hand: LED banner (deep purple night sky #401487/#360B76, wood sign, pixel type), A4 bingo sheet (cream #FBF4E6, candy-stripe red/white borders, green #1F5C34 frame, brown grid frames, gold coins), and a pixel icon pack (logo, quest box, coin, Santa, tree, snowman, bell, gift, sled, houses, wreath, candy stick, chimney) at /data/xmas-assets/. A reskin mockup was requested for review before touching the live site.

## Evidence on Hand
Working implementation at index.html (deployed on Vercel). No photography, logo, or brand assets on hand.

## Product Principles
- Big screen first: every critical element legible from across a ballroom.
- The draw is a ritual: the reveal is the product's moment and deserves full stage.
- Zero setup: a host can operate it having never seen it before.
- Feels like a game show, not a corporate form — energy and spectacle, never plain.
- Everything local: no accounts, no server dependency, board survives refresh.
