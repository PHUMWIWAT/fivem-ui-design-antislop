# antislop for FiveM UI

The antislop rules (v4.1.0, MIT, by Miqdad Badjuber), rewritten for game UI. Rule numbers (R-XX) match antislop so reports stay comparable with web projects. This file is self-contained: the skill works without antislop installed.

antislop is a filter, not a style. It never says "use purple" or "use chamfered corners". It says: every technique needs a purpose you can write down, and the result must be alive, not just clean.

## Core principle

Before any visual technique (glow, blur, gradient, frame, animation), answer: **what does this serve?**
- Names a hierarchy, identity or readability goal: keep it, write the reason.
- Only answer is "it looks cool" or "every server has it": remove or rework it.

The swap test, before calling anything done:

> Remove the server logo and name. Does this UI still feel like this server, or like a template anyone could buy?

If it feels like a template, start over on identity (see Liveliness).

## Craftsmanship standard

| | Principle | In FiveM |
|---|---|---|
| C-1 | Intentionality | every color, frame and animation has a one-line reason |
| C-2 | Functional completeness | every button triggers a real NUI callback handled in Lua, or it is gone |
| C-3 | Content-driven composition | tabs and panels exist because the script has that feature |
| C-4 | Resilience | works with no data, slow data, failed data, every monitor size, keyboard only |
| C-5 | Evidence over claims | online counts, drop rates and rankings come from the server, never invented |

## How web rules translate to game UI

| antislop topic | Web meaning | FiveM meaning |
|---|---|---|
| Mobile (R-03) | phones | monitors: 768p to 4K, 16:10, 21:9, 32:9 (nui-responsive.md) |
| Navigation (R-24) | navbar links | tabs and menu entries open something real |
| Interactive (R-26) | buttons work | every control maps to a `RegisterNUICallback` that does something |
| Keyboard (R-32) | Tab and focus ring | Escape closes and releases focus, menus work with arrows and Enter |
| Theme (R-34) | light and dark | readable over bright day scenes and dark night scenes |
| Stats (R-17) | fake user counts | fake online counts, drop rates, leaderboard data |
| Testimonials (R-18) | fake reviews | fake player names and avatars shown as real players |
| Assets (R-23) | logo, avatars | server logo, mascot, gang crests, item art, vehicle renders |
| Performance (R-40) | Web Vitals | FPS cost, message rate, idle CPU of the NUI page |
| Dark mode (R-21) | theme choice | dark translucent panels are the norm in game (the world is behind them); a light theme is optional, but if shipped it must work |
| CTAs (R-15) | "Get Started" | vague buttons like "OK", "Submit", "Go"; name the action: "Spawn vehicle", "Deposit", "Join event" |

## Slop patterns

### Game UI specific

| Pattern | Telltale |
|---|---|
| Showcase on the HUD | promo tapes, mascots peeking over panels, studio credits inside the game |
| Glow everything | neon outline, glowing text and glowing icon on every panel |
| Fake glass | `backdrop-filter` in NUI: renders a black box or nothing, because CEF cannot see the game (cef-limits.md) |
| Gauge soup | HP shown as a ring, a bar, a number and an icon at once |
| Always animated | pulsing bars, spinning icons, breathing glows while nothing changes |
| Center clutter | HUD parts or alerts parked in the middle of the screen during play |
| Minimap collision | status bars over the GTA minimap at some aspect ratios |
| Identical card wall | every event, item or vehicle card the same; selected, live or locked not set apart |
| Placeholder shipped | `Player Name`, `00`, `FIRSTNAME LASTNAME`, lorem ipsum in the build |
| Rainbow states | a different color for every category with no system |
| Copycat server | a known server or paid script with the logo swapped |
| Dead tabs | tabs and buttons with no handler in `client.lua` |
| Stuck cursor | modal closes but `SetNuiFocus` stays on |
| Hardcoded keys | `[E]` drawn in HTML while the player rebound the key |

### Carried over from web (still common in NUI)

| Pattern | Telltale |
|---|---|
| Default AI palette | purple-to-blue gradient, neon on black, as the default rather than the brand |
| Trend stacking | glass plus mesh gradient plus glow plus grid plus noise on one screen |
| Pill everything | every button, input, card and badge fully rounded |
| Floating shadows | large soft shadow on every panel |
| Accent everywhere | the accent on icons, borders, text, backgrounds and glows at once |
| Generic icons | sparkle, lightning, diamond, robot as decoration; one thin-stroke library for everything |
| Decorative left stripe | thin colored bar on the left of every card or row |
| Capsule badges | "NEW", "HOT", "BETA" pills with no real status behind them |
| Wide-tracked caps | every label in spaced uppercase |
| Em dash | `—` in any UI text |
| Buzzwords | "Ultimate", "Next generation", "Seamless", "Powerful" in menu copy |

One pattern alone can be fine with a written reason. Several together, unexplained, is slop.

## Rules

### Hard gate (absolute, a FAIL blocks delivery)

| Rule | FiveM requirement |
|---|---|
| R-02 Copy | no em dash in UI text; use comma, period, colon or parentheses |
| R-03 Responsive | no clipping, overflow or overlap at any supported monitor size; click targets at least 44px at 1080p |
| R-17 Numbers | no number without a real source; if the server does not send it, do not show it |
| R-18 People | no invented player names, portraits or reviews shown as real |
| R-23 Assets | logo, mascot, crests, item art: real asset or a clear placeholder (`[LOGO]`, initials, empty frame) |
| R-24 Navigation | every tab and menu entry leads to a real view |
| R-25 Contrast | text 4.5:1 (3:1 for large) over the brightest scene the panel can sit on |
| R-26 Controls | every control has a handler on both sides (JS `fetch` and Lua callback) or is removed; placeholders need a TODO and a visible "Coming soon" |
| R-27 States | every data view has empty, loading and error states |
| R-28 Help text | no generic help or FAQ panels; only real questions from real players |
| R-32 Keyboard | Escape closes every modal and releases focus; keyboard reaches every action; visible focus ring on modals |
| R-33 No patch scripts | features written in source, never added by scripts that string-replace CSS or JS |
| R-34 Themes | if a light or alternate theme ships, every component works in it |
| R-35 Verify | run it (in game or a browser harness with mock data), click every control, list the results; if not run in game, say so |
| R-36 Claims | no invented performance claims ("0.00 ms", "optimized") unless measured |
| R-37 Direction | built from the server's direction, or labeled *draft without direction* with dials 1 / 1 / 1 |
| R-38 Real content | content is real or an honest placeholder, never realistic fakes |
| R-39 Semantics | `<button>` for actions, accessible names on icon buttons, `alt` on images, labels on fields, hover, active and disabled states, `cursor: pointer`, reduced motion respected |
| R-40 Performance | images have dimensions, NUI messages only on change, fast values throttled, no idle animation on HUD, no FPS number reported unless measured |

### Purpose gate (allowed, with a written reason and a dose cap)

| Rule | Technique | Cap in FiveM |
|---|---|---|
| R-01 | gradients, colored glow backgrounds | brand or hierarchy reason; never a full-screen gradient over the game |
| R-04 | icons | must match meaning; no decorative sparkle or lightning |
| R-06 | display type, wide-tracked caps | chosen for the server's character; Thai support if needed |
| R-07 | background pattern, grid, scan lines | only if it is the server's motif; never behind body text |
| R-08 | arrows on buttons | only for "next" or "go to"; not on every button |
| R-09 | badges | only for real status (rank, rarity, locked, live) |
| R-10 | glass look | `backdrop-filter` does not work in NUI; a frosted look comes from a semi-opaque fill, or a game blur from Lua (`TriggerScreenblurFadeIn`) behind full-screen modals only |
| R-12 | shadow | elevation only: modal above world, dropdown above modal |
| R-13 | glow | one or two focus elements per screen (selected slot, live event) |
| R-14 | card grids | the selected, live or locked card must differ from the rest |
| R-19 | animation | purpose from the motion table in design-thinking.md; matches the MOTION dial |
| R-22 | illustrations, mascots | only the server's real art; no generic 3D characters |

### Quality locks (consistency)

| Rule | FiveM requirement |
|---|---|
| R-05 Layout | structure follows the feature, not a template; respect screen zones (ui-patterns.md) |
| R-11 Radius | one radius system; radius differs on purpose (panel vs chip vs slot) |
| R-15 Actions | buttons name the action: "Spawn vehicle", "Craft x10", "Transfer" |
| R-16 Copy | no buzzwords; plain, specific labels |
| R-20 Identity | specific palette, chosen type, one shape motif |
| R-21 Theme | dark translucent panels are justified by the game behind them; write that reason |
| R-29 Palette | neutrals plus one accent plus semantic colors; extra colors only as data (team, rank, rarity) |
| R-30 No clones | do not copy another server's or script's look, even from the reference set |
| R-31 Reasons | one-line reason for every major decision (keystone rule) |

## Liveliness

Removing slop leaves a void. Liveliness has to be added.

### Dials

| Dial | 1 | 2 | 3 |
|---|---|---|---|
| **ENERGY** | quiet utility (police MDT, bank) | branded and confident (inventory, garage) | loud and celebratory (match result, gacha, event launch) |
| **RHYTHM** | uniform grid and lists | consistent with a highlighted item or hero area | mixed layouts, asymmetric panels |
| **MOTION** | state changes only | open, close and value transitions | choreographed reveals (result screens, loot opening) |

The ambient HUD is always MOTION 1, whatever the server's dials. Dials can differ per screen inside one server: a bank at 1 / 1 / 1 and a gacha at 3 / 2 / 3 can share one identity.

### Levers

- **One focal point** per screen: the one thing (design-thinking.md).
- **Hierarchical contrast**: size, weight and color differ on purpose.
- **Structural space**: gaps group related data; not leftover space.
- **One accent**: on the one thing, the active state and the primary action.
- **Identity motif**: one shape (chamfer, hex, soft card) repeated on anchor elements.

### Design Read

Declare before building:

> Reading this as: `<surface>` `<component>` for `<server type>`, `<style family>`, accent `<color>`, dial ENERGY / RHYTHM / MOTION.

- Direction exists (brand color, existing UI, `DESIGN.md`): infer the dials.
- Direction is ambiguous: ask one decisive question, for example *"Closer to the angular esports look or the soft app look?"*
- No direction and no way to ask: label *draft without direction*, dials 1 / 1 / 1.

If the server's direction asks for a slop pattern (for example glow on everything), do not silently follow or override it: name the element, name the rule, ask the owner to keep or drop it, and record the answer in one line.

## Delivery gate

Report each line PASS or FAIL with evidence. Any FAIL blocks delivery. For a small edit, report only the rules the edit touches, plus every hard gate rule it could break, and one line naming the untouched blocks.

### Block 1: Hard gate
- [ ] R-02 no em dash in UI text
- [ ] R-03 holds at 1366x768, 1920x1080, 2560x1440, 3440x1440; minimap clear
- [ ] R-17, R-18, R-36, R-38 no invented numbers, names, rates or claims shown as real
- [ ] R-23 assets real or clearly placeholder
- [ ] R-24, R-26 every tab and button wired to a Lua callback or removed
- [ ] R-25 contrast checked over a bright day scene
- [ ] R-27 empty, loading and error states for every data view
- [ ] R-32 Escape closes and releases focus; keyboard reaches every action
- [ ] R-33 no patch scripts
- [ ] R-34 every shipped theme works
- [ ] R-35 run and clicked through, results listed; in-game run stated or its absence stated
- [ ] R-37 direction used, or draft label with dials 1 / 1 / 1
- [ ] R-39 semantics, names, states, cursor, reduced motion
- [ ] R-40 change-only messages, throttled fast values, no idle HUD animation, no unmeasured FPS claims

### Block 2: Purpose gate
- [ ] R-01, R-10, R-12, R-13 gradient, blur, shadow, glow each have a reason and stay within the cap
- [ ] R-04 icons match meaning
- [ ] R-06 type chosen for character, Thai supported where needed
- [ ] R-07, R-08, R-09 patterns, arrows, badges have a reason
- [ ] R-14 selected, live or locked cards stand apart
- [ ] R-19 every animation has a purpose and matches the MOTION dial
- [ ] R-22 only real server art

### Block 3: Liveliness
- [ ] Design Read declared with surface, family, accent and dials
- [ ] Output matches the dials
- [ ] One focal point per screen
- [ ] Structural spacing
- [ ] One accent, used deliberately
- [ ] One identity motif repeated

### Block 4: Craft and quality locks
- [ ] C-1 to C-5 hold
- [ ] R-05 layout follows the feature and the screen zones
- [ ] R-11 one radius system
- [ ] R-15, R-16 specific action labels, no buzzwords
- [ ] R-20 passes the swap test
- [ ] R-21 theme reason written
- [ ] R-29 palette within the system
- [ ] R-30 not a clone of another server or script
- [ ] R-31 one-line reason for every major decision
