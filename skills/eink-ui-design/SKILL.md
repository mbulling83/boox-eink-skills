---
name: eink-ui-design
description: Use when designing or tuning the UI of an Android app for an e-ink display (Onyx Boox or similar), or when text/lines look too faint, controls are hard to hit with a stylus, or the screen flickers/ghosts. Covers legibility (contrast, line/dot weights), typography scaling, touch-target sizing, refresh/ghosting behaviour, and avoiding animation.
---

# E-Ink UI Design

## Overview

E-ink has **lower apparent contrast, no sub-pixel rendering, coarse stylus targeting, and slow refresh with ghosting**. UI that looks right on an LCD mockup reads faint and feels imprecise on device. These are concrete, on-hardware-tested adjustments — an emulator will not reveal any of them.

## Legibility — thicken and darken

Light grays and thin hairlines vanish on e-ink. Real fixes from a shipping Boox app:

| Element | LCD default | E-ink value |
|---|---|---|
| Guideline lines | `LTGRAY`, 1.5dp | `GRAY`, 2.5dp |
| Dot grid | `LTGRAY`, 3dp | `DKGRAY`, 6dp |

Rule of thumb: **thicken decorative affordances ~1.3–1.5× and darken them.** Prefer pure black-on-white for content; avoid gray text and gradients/shadows.

## Typography — scale up ~1.3–1.4×

Tablets are held at arm's length (further than a phone) and Material defaults read too small. Scale the whole type ramp:

| Style | Default | E-ink |
|---|---|---|
| displayLarge | 50sp | 62sp |
| headlineLarge | 28sp | 35sp |
| bodyLarge | 22sp | 27sp |
| bodySmall | 18sp | 22sp |

## Touch targets — oversize for the stylus

Stylus input is coarser than finger-on-LCD (no sub-pixel targeting). Drag handles / grab bars want **≥48dp on the long axis** (e.g. a 48dp × 4dp grab bar). Looks oversized in a mockup; feels correct on device. Generous spacing and large buttons matter more than on LCD.

## Refresh & ghosting — minimise full-screen repaints

Every screen-wide repaint flashes and may leave ghost residue. So:
- Prefer **localised redraws** over blunt full invalidations.
- Force a **full refresh on page/screen transitions** to clear ghost residue (via the Onyx device SDK refresh-mode APIs when you need control).
- In Compose, batch UI updates; frequent small invalidations trigger many partial panel updates. Keep any ink `SurfaceView` isolated from the Compose redraw path.

## Avoid animation

No fades, spinners, smooth scrolling, or continuous motion — each frame is a panel refresh and reads as flicker. Prefer **instant state changes and paging** over animated transitions and scrolling. Ship a single light theme; dark mode ghosts badly on e-ink.

## Patterns that work

- **Stylus-resizable split panes** (draggable divider, size persisted via `rememberSaveable`) — screen real-estate matters more when scrolling is expensive.
- **Lightweight inline Markdown** (regex-based, non-nested) instead of a full rendering engine for displaying note/bullet text.

## Common mistakes

| Mistake | Fix |
|---|---|
| Gray text / thin lines | Black-on-white; thicken 1.3–1.5×, darken to GRAY/DKGRAY |
| Phone-sized type | Scale ramp ~1.3–1.4× (arm's-length viewing) |
| 24dp touch targets | ≥48dp long axis for stylus |
| Spinners / smooth scroll / fades | Instant changes, paging; no animation |
| Ghost residue after transitions | Full refresh on page/screen change |

**REQUIRED BACKGROUND:** `building-boox-eink-apps` for project context.
