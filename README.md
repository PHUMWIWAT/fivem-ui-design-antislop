# fivem-ui-design

An agent skill that teaches AI coding agents to design FiveM NUI the way a game UI designer would: readable mid car chase, built around one server's identity, and light on frames.

Without it, an agent asked for "a FiveM inventory" tends to return a web dashboard dropped on top of GTA: glass blur that renders as a black box in game, native drag and drop that never fires, neon glow on every panel, `Player Name` and `00` shipped as data, and a layout that clips at 1366x768 and drifts on ultrawide. This skill gives the agent the knowledge to avoid all of that before it writes a line.

## Reference screens

Built with the skill's own rules: angular style family, one violet accent, `rem` scaling, no `backdrop-filter`. The data is sample data and is tagged as such; item art and the portrait are honest placeholders. The backdrop stands in for the game, which a real resource leaves transparent.

**Car HUD** (ambient HUD, bottom center). Speed is the one thing; fuel turns amber only below its threshold.

![Car HUD reference](examples/img/carhud.png)

**Inventory** (modal). Hotbar, category tabs, weight, visible empty slots, a detail pane with one primary action named after what it does.

![Inventory reference](examples/img/inventory.png)

**Player card** (overlay). Name first, online count as the single accent number.

![Player card reference](examples/img/player-card.png)

Source: [`examples/`](examples). Open any `.html` in a browser at 1920x1080 or resize it to see the scaling.

## Install

```bash
npx skills add PHUMWIWAT/fivem-ui-design-antislop
```

The skill loads by itself when a task touches FiveM UI. You can also call it by name in your agent.

## What you can ask for

```
Design a car HUD for my server. Brand color is #7C5CFF, angular style.
Build an inventory with a hotbar, categories and weight, QBCore.
Review my notification resource for slop and CEF problems.
Make the bank UI work on 1366x768 and 3440x1440.
```

## How the agent works with it

1. **Classifies the surface.** Ambient HUD, transient alert, overlay menu or full modal. The surface decides focus, reading time, motion and where it may sit on screen.
2. **Asks for direction.** Server logo, brand color, style family, framework. It will not invent a logo, a mascot or player data.
3. **Declares a Design Read.** One line naming the surface, style, accent color and three dials (energy, rhythm, motion), so you can correct the direction before any code exists.
4. **Designs top down.** One focal value per screen, one accent, one repeated shape motif, then everything else.
5. **Checks against CEF and screen sizes.** No CSS that FiveM's Chromium cannot run, `rem` scaling that holds from 768p to 32:9, safe zone and minimap respected.
6. **Runs a delivery gate.** A PASS or FAIL report with evidence for every rule, including whether it was tested in game.

## What is inside

| File | Teaches |
|---|---|
| [`SKILL.md`](skills/fivem-ui-design/SKILL.md) | the four UI surfaces, the workflow, the non-negotiables |
| [`design-thinking.md`](skills/fivem-ui-design/references/design-thinking.md) | designing for a player who is driving or fighting: glanceability, hierarchy, color, Thai and Latin type, motion, input, forgotten states |
| [`ui-patterns.md`](skills/fivem-ui-design/references/ui-patterns.md) | what players already expect from 29 kinds of roleplay UI, where each one lives on screen, and the two common style families |
| [`nui-responsive.md`](skills/fivem-ui-design/references/nui-responsive.md) | scaling by the shorter side, edge anchoring, safe zone, minimap box, modal caps, performance |
| [`cef-limits.md`](skills/fivem-ui-design/references/cef-limits.md) | what FiveM's embedded Chromium cannot do and what to use instead |
| [`antislop-fivem.md`](skills/fivem-ui-design/references/antislop-fivem.md) | the antislop rules rewritten for game UI, game-specific slop patterns, the delivery gate |

## CEF traps it prevents

FiveM renders NUI in an old embedded Chromium (103 baseline) that cannot see the game behind the page.

| Looks fine in Chrome | In game | The skill uses |
|---|---|---|
| `backdrop-filter: blur()` | black box or no blur | semi-opaque fill, or game blur from Lua |
| `draggable` + `drop` | only `dragstart` fires | pointer events |
| MP4 video | does not play | WebM |
| `:has()`, container queries, CSS nesting, `color-mix()` | ignored | fallbacks that work on Chromium 103 |

## Scope

- **Covers:** visual and interaction design for NUI pages, layout and CSS, the NUI message and callback contract, review of existing UI.
- **Does not cover:** gameplay logic, server-side framework code, or native GTA scaleform UI.

## Credits

The anti-slop rules in `antislop-fivem.md` are adapted from [antislop](https://github.com/miqdadbadjuber/anti-slop) v4.1.0 by Miqdad Badjuber, MIT License. Rule numbers (R-XX) are kept so reports line up with antislop on web projects.

## License

[MIT](LICENSE)
