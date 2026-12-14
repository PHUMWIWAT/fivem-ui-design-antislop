---
name: fivem-ui-design
description: "Design and build FiveM NUI interfaces (HUD, car HUD, inventory, notifications, menus, scoreboard, garage, bank, crafting, death screen, character creator) that read as designed, not AI generated. Use when a task designs, builds, reviews or restyles any FiveM or GTA V roleplay server UI, NUI page, or ui_page resource. Covers in-game layout conventions, responsive scaling across monitors, and anti-slop rules adapted to game UI."
allowed-tools: Read, Write, Edit, Glob, Grep
---

# FiveM UI Design

Build FiveM NUI that a player can read at a glance in the middle of a car chase, that belongs to one server's identity, and that runs without costing frames.

A FiveM UI is not a website. It sits on top of a moving 3D game, it competes with the world for attention, and most of the time the player is not looking at it. Every rule below follows from that.

## References (read what the task needs)

| File | Read when |
|---|---|
| [references/design-thinking.md](references/design-thinking.md) | always, before designing anything |
| [references/ui-patterns.md](references/ui-patterns.md) | designing any component; it holds what players already expect |
| [references/nui-responsive.md](references/nui-responsive.md) | writing CSS or layout; always before delivery |
| [references/cef-limits.md](references/cef-limits.md) | before using any visual effect, newer CSS, drag and drop, video or audio |
| [references/antislop-fivem.md](references/antislop-fivem.md) | before delivery, and when reviewing an existing UI |

## Anti-slop

This skill carries its own copy of the antislop rules, adapted to game UI, in antislop-fivem.md. Apply them while building, not only at the end:
- Every technique (glow, blur, gradient, frame, animation) needs a one-line reason. No reason, no technique.
- The result must be alive: one focal point, one accent, one shape motif. Clean but generic is a failure too.
- Three steps always run: settle direction before building (R-37), ask before creating any asset (R-23), run the delivery gate before delivering.

If the full antislop skill is also installed, its mode (during or after) and its notice still apply; this skill's gate replaces the web gate for FiveM surfaces.

## Workflow

### 1. Classify the surface

Every FiveM UI is one of four surfaces. The surface decides almost everything else.

| Surface | Examples | Focus | Reading time |
|---|---|---|---|
| **Ambient HUD** | status bars, car HUD, voice, clock, radio list | never | under 0.5 s, peripheral |
| **Transient alert** | notification, announce, item gained, kill feed, prompt `[E]` | never | 1 to 3 s |
| **Overlay panel** | interaction menu, quick menu, event card | sometimes (keyboard only) | 2 to 10 s |
| **Modal screen** | inventory, garage, bank, crafting, hub, character creator | full (`SetNuiFocus(true, true)`) | as long as needed |

State the surface in one line before designing. If a request mixes surfaces (for example a "garage" that also shows fuel on the HUD), split it.

### 2. Get direction

Ask, or read from the project, before choosing any style:
- Server name and logo: use the real asset or `[LOGO]`. Never invent a logo, mascot or crest.
- Brand color, or a screenshot of the server's existing UI.
- Which style family (see ui-patterns.md): angular esports or soft app.
- Framework: standalone, ESX, QBCore or Qbox, and the existing data shape.
- Language of the UI copy (often Thai and English together).

No direction and no way to ask: build it, label it a draft without direction, and use calm defaults (ENERGY 1, RHYTHM 1, MOTION 1).

### 3. Declare a Design Read

One line before generating:

> Reading this as: `<surface>` `<component>` for `<server type>`, `<style family>`, accent `<color>`, dial ENERGY / RHYTHM / MOTION.

Example: *Reading this as: modal inventory for a Thai roleplay server, angular esports, accent violet, dial ENERGY 2 / RHYTHM 1 / MOTION 1.*

### 4. Design with the hierarchy ladder

For each screen, decide in this order (details in design-thinking.md):
1. **The one thing**: the single value or action the player came for. It gets the largest size and the accent.
2. **Supporting data**: what explains or qualifies the one thing.
3. **Controls**: actions, with one primary.
4. **Chrome**: frames, titles, decoration. Last, and the least.

If you cannot name the one thing, the screen does too much. Split it.

### 5. Build

- One `html/index.html`, one stylesheet, one script per resource unless the project already uses a framework.
- Root scaling, anchoring and safe zone exactly as in nui-responsive.md.
- Every data view has empty, loading and error states. Every modal closes with Escape and releases focus.
- Copy, labels and code in English unless the server asks for another language; keep Thai strings in a locale table, not inline.

### 6. Verify and deliver

Run the delivery gate in antislop-fivem.md and report it with the deliverable, item by item with evidence. Test at 1366x768, 1920x1080, 2560x1440 and 3440x1440 at least. If the UI was not run in game, say so.

## Non-negotiables

- Never cover the minimap, the crosshair, or the center of the screen during play.
- Never ship placeholder names, `00`, lorem ipsum or `Player Name` as if they were real data.
- Never copy another server's logo, mascot, name or exact look.
- Never animate an ambient HUD element continuously.
- Never leave the NUI cursor stuck on after a modal closes.
- Never use `backdrop-filter`, native HTML5 drag and drop, MP4 video or CSS newer than Chromium 103 (cef-limits.md).
