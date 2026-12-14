# Design Thinking for Game UI

How to reason about a FiveM interface, not just what it looks like. Use this to make decisions; use ui-patterns.md to know what players expect.

## The player's situation

Design for the worst moment, not the screenshot.

| Situation | What it means for the UI |
|---|---|
| Driving at speed | ambient HUD must read in a glance with peripheral vision: big numbers, few of them |
| In a fight | alerts must not cover the center or the minimap; nothing flashes that is not urgent |
| Roleplaying a scene | panels should stay out of the way; the world is the content |
| Managing items or money | full attention: precision, search, undo, clear confirmations |
| Streaming | other viewers see the UI; it is part of the server's brand |
| New to the server | keycap hints and labels in the player's language |

Ask: what is the player doing with their hands and eyes when this appears?

## Glanceability

Ambient and transient UI is read in under a second.

- **One number per gauge.** Speed is a number, not a needle plus a number plus a bar.
- **Shape before text.** Players learn that the left bar is health by position and color, then stop reading the label.
- **Threshold, not decoration.** A gauge changes look only when it crosses a meaningful line (low fuel, low health). Constant motion trains the eye to ignore it.
- **Fixed positions.** Never move an ambient element based on state. Show and hide in place.
- **Tabular numbers** for anything that ticks, so digits do not jump.

## Hierarchy ladder

Every screen has exactly one top rung.

| Rung | Gets | Example (bank) |
|---|---|---|
| 1. The one thing | largest type, the accent color | bank balance |
| 2. Supporting data | normal type, primary text color | cash on hand, owner name |
| 3. Controls | clear affordance, one primary action | deposit / withdraw / transfer, amount, confirm |
| 4. History and secondary | smaller, muted | transaction list |
| 5. Chrome | lowest contrast | frame, title bar, corner ornaments |

Test: blur the screenshot. The one thing should still be the first shape you see.

## Color

- **One accent.** It marks the one thing, the active tab, and the primary action. Nothing else.
- **Semantic colors are separate from the accent**: success, danger, warning, info. Use them only for state (a failed craft, a red balance change), never for decoration.
- **Team, rank and rarity colors** are data. They may add colors, but only where the data is shown (a rank badge, a team roster), not across the whole screen.
- **Panels over the world**: dark base around 70 to 85 percent opacity. Check contrast against the brightest scene the panel can sit over (daylight sky, snow, neon), not against a dark night screenshot.

## Type

- A display face for titles and big numbers, a plain sans for body. Two families at most.
- The display face must carry the identity: angular, condensed or rounded to match the style family.
- If the UI shows Thai, both families need Thai glyphs, or pair a Thai face that matches the Latin one in weight and x-height.
- Uppercase is fine for short labels and titles. Never for sentences or Thai.

## Shape language

Pick one and repeat it. This is the identity motif.

| Motif | Reads as | Good for |
|---|---|---|
| Chamfered corners (cut at 45 degrees) | tactical, esports | combat, events, gang servers |
| Hex and diamond frames | game, collectible | items, crests, ranks |
| Soft rounded cards | app, friendly | economy, social, casual servers |
| Thin outline plus one filled corner | technical, clean | HUDs, police and medic tools |

Use the motif on a few anchor elements (panel corners, the active state, the portrait frame). Not on every element.

## Motion

| Purpose | Motion | Duration |
|---|---|---|
| Open a modal | fade plus small scale or slide from its anchor edge | 150 to 220 ms |
| Close | reverse, faster | 100 to 150 ms |
| New alert | slide in from its edge | 200 ms |
| Value change | number counts or bar eases | 200 to 400 ms |
| Urgent state | one pulse, then hold | under 1 s |

No idle animation on ambient HUD. Respect `prefers-reduced-motion`.

## Input

- Modal screens: mouse first, but every action reachable by keyboard. Escape closes. Enter confirms the primary action. Tab order follows reading order.
- Overlay menus: keyboard first (arrows, Enter, Backspace), because the player is still moving.
- Show the key on screen next to the action (`[E] Join`). The keycap uses the real bound key, sent from Lua, not a hardcoded letter.
- Dangerous actions (sell all, delete vehicle, bet) need a confirm step or hold-to-confirm.

## States that game UI forgets

- Empty inventory, empty garage, no gang, no history.
- Loading while the server callback is pending (disable the button, show progress).
- Error when the callback fails or returns false (keep the input, show why).
- Locked, cooldown and not enough money or materials: show the reason and the missing amount.
- Long names, long Thai text, very large numbers (`1,000,000,000`).

## Self-critique before delivery

Answer in one line each:
1. What is the one thing on this screen?
2. Can a driving player read the HUD part in half a second?
3. What covers the minimap, the crosshair or the center? (should be nothing)
4. Which element uses the accent, and does each one deserve it?
5. What does this look like with no data, slow data and failed data?
6. If the logo were removed, would this still look like this server and not a template?
