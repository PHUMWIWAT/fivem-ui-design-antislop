# FiveM UI Patterns (reference knowledge)

What popular FiveM roleplay server UIs look like, drawn from a set of real community screenshots. The source images are private and not shipped. Server names, logos, mascots and studio credits are deliberately left out: learn the pattern, never copy a server's identity (antislop R-30).

Use this file to know what players already expect. It is not a style to clone.

## What the reference set has in common

| Trait | Seen in | Why it works in game | Slop risk |
|---|---|---|---|
| Dark translucent panels over the live game | almost every screen | the world stays visible, so the player keeps their bearings | blur and glow on every panel at once (R-10, R-13) |
| One brand accent color (purple, cyan, gold, red) | every set | lets one server's UI read as one system | a second and third accent creeping in (R-29) |
| Angled corners, chamfers, hex and shield frames | car HUD, scoreboard, death screen, announce | gives a game-like identity without images | stacking every frame style on one screen |
| Condensed or geometric display font for titles, plain sans for body | all | titles read at a glance, body stays legible | wide-tracked uppercase on everything (R-06) |
| Keycap hints like `[E]`, `PRESS J TO HIDE` | death screen, radio, events | teaches the control right where it is needed | hints for keys that do nothing (R-26) |
| Thai and English mixed in one UI | most sets | the playerbase is bilingual | fonts without Thai glyphs, clipped Thai vowels |

## Screen layout map (16:9)

Players learn where things live. Keep the convention unless the direction says otherwise.

```
┌───────────────────────────────────────────────┐
│ chat / feed            event banner       status│  top: event banner centered,
│                                         (id,voice)│  voice + id top right
│ job / police alerts                    radio list │  right edge: radio list,
│ (stack, left)                         notify stack│  notify stack
│                                                   │
│                 center: modal menus               │  center: inventory, menus,
│                 (inventory, scoreboard, garage)   │  scoreboard, death screen
│                                                   │
│ minimap   status (hp, armor,     prompts  online  │  bottom: status near minimap,
│           hunger, thirst)      [E] action  reward  │  car HUD bottom center,
│                     car HUD (bottom center)  date │  clock/date/voice bottom right
└───────────────────────────────────────────────┘
```

Rules taken from the set:
- The bottom left belongs to the GTA minimap. Status bars sit beside it or above it, never on top of it.
- The center of the screen stays empty during play. Only modals that take NUI focus use it.
- Stacks (notifications, alerts, feeds) grow away from their screen edge and cap their count.

## Components

### Player status HUD
- HP and armor as horizontal bars, hunger, thirst and stamina as small ring or icon gauges with a number.
- Placed next to the minimap, compact, always visible.
- Low values change color or pulse once. A gauge that is always animated stops meaning anything.

### Car HUD
- Bottom center, three parts: speed (large number with leading zeros, unit under it), vehicle state (doors, indicators, seatbelt), gear and RPM.
- Fuel and engine health as short bars inside the frame.
- Appears only in a vehicle and fades out on exit.

### Inventory
- Centered modal: header with title and player id, category tabs (All, Food, Weapon, Accessories, Keys), a slot grid, a search field.
- Hotbar column of numbered slots (01 to 07) at the side.
- Item cell: image, name, count in a corner, rarity or state marker.
- Needs an empty state for categories with no items, and a weight or capacity readout when the server uses weight.

### Notifications
- Right edge stack. Each toast: icon in a ring, title, one to three lines of text, colored edge for type.
- Types seen: info, error, success, warning, plus job types (hospital, police, council) with their own color.
- Truncate long text with an ellipsis and a line clamp. Auto dismiss with a visible duration.

### Announcements
- Centered top banner, wider than a toast, a label (`ANNOUNCE`, `ADMIN`, `SYSTEM`) and the message.
- Admin and system messages use a different color from player-facing ones so the source is clear.

### Event banner and prompts
- Top center card: event name, countdown, keycap actions (`[E] join`, `[X] cancel`).
- Interaction prompt: keycap plus verb, near the bottom center, with a progress bar for timed actions.

### Server menu / quick menu
- Full screen dimmed backdrop, title and subtitle top left, tabs (Activities, Daily login, Settings).
- Event cards with artwork, schedule times, and one clear action button. The active card is highlighted, the rest are dimmed.
- Watch R-14: identical cards are fine only when the content is the same kind; vary the selected or live one.

### Scoreboard / player card
- Compact card: portrait, player name, job, phone, then online counts per agency (police, medic, staff) with icons.
- Total online count as the single large number.

### Radio list
- Top right: channel number and frequency, then a list of members with a voice activity indicator next to the speaker.
- Shows the key to hide it.

### Death screen
- Full screen tint, central icon, `YOU ARE DEAD`, a large respawn countdown, and a row of keycap actions at the bottom (call medic, respawn).

### Gang / organization panel
- Large modal: banner image, crest, rank badge, member count (`8/30`), tabs (Members, Welfare, History), member grid with numbers, side panels for profile and add-member forms.

### Garage
- Grid of vehicle cards with plate and name, a detail pane with a large render, stat bars (speed, braking, acceleration, handling), engine and fuel percentages, and one spawn action.

### Match / gang war result
- Top bar: two sides, scores, timer. Result screen: two team tables (rank, name, K, D, R) with an MVP row, a central winner panel with the final score.

### Live event / match HUD (team war)
- Top center scoreboard strip: team names, scores, round number, big timer. Alive markers as a dot row under each team.
- Team rosters down both screen edges, colored by team, each row showing name and state (alive, dead, ready, unready).
- Kill feed top right: `killer` icon `victim`, tinted per team.
- A mouse toggle hint (`PRESS [L-ALT] TO TOGGLE MOUSE`) when the HUD has clickable parts during play.

### Event timers and side widgets
- Compact cards stacked on the left edge: event name, countdown, `PRESS F5 TO JOIN`, a thin progress bar or segmented step dots (`3/5`).
- Right edge timed warnings (remove car, server restart) with a countdown chip; restart warnings use the danger color.
- Item gain and loss toasts (`+ADD ITEM`, `-REMOVE ITEM`) with item image, name and amount, green or red.
- Objective trackers (`REPAIR BOARD 6/7`) as a row of icons that fill as they complete.
- Auto farming panel near the bottom center: current crop, progress `200/200`, world number, party buff chips, keycap actions.

### Interaction menu (target / context)
- Right side vertical list (`MENU DEFAULT`): title, subtitle, a stack of action rows. One row highlighted, the rest plain. Keyboard or scroll moves the highlight.

### Crafting
- Three columns: recipe list on the left, the selected item large in the center with a circular or framed progress ring, timer and success rate, then materials and requirements on the right with `have / need` counts that turn red when short.
- Quantity stepper (`MIN`, number, `MAX`), cash have vs cash needed, one primary action. Tier tabs across the top.
- While crafting the primary action becomes a stop or cancel action.

### Bank
- Balance card (bank balance, owner name, a hide-balance toggle), cash shown separately in the header.
- Tabs: deposit, withdraw, transfer. Amount field with quick chips (`1,500`, `2,500`, `5,000`, `All`).
- Transaction history list: icon, type, date, signed amount colored green, red or neutral.

### Police / fine and jail
- Charge table (offense, fine, time, quantity stepper, favorite star), a summary panel listing selected charges with remove buttons, totals for fine and jail time, a fine-only toggle, and one action to pick the suspect.

### Leaderboard
- Podium for top three (2nd, 1st, 3rd order, 1st taller), a ranked table beside it, the player's own rank pinned at the bottom (`ME`, `#152`).
- Category tabs (online time, farming, K/A/D) and season or event tabs.
- Medal colors for ranks 1 to 3 are the one place a second and third color is earned.

### Player hub / personal menu
- Opened with a key, full screen or large modal. Profile card (avatar, name, phone, job, online time), server news carousel, activity schedule cards, map or location shortcuts, online reward timeline with milestone rewards (`3 HR`, `5 HR`, `8 HR`, `12 HR`).
- Top nav tabs (home, mailbox, skin change, redeem code, settings) and a clock.

### Gacha / loot box
- Pool list on one side, recent drops on the other, the featured box in the center with its price, quantity presets (`10, 20, 50, 100, 200`), a stepper and a confirm action.
- Show odds if the server shows them. Never invent drop rates (R-17).

### Skin preview
- World blurred behind (game blur from Lua, not CSS), the item large in the center, a carousel of skins along the bottom with a category tag, pagination (`1/2`), and a try-on action. Empty slots shown as empty frames, not hidden.

### Character creator and clothing
- Registration form: first name, last name, birthday (`DD/MM/YYYY`), height, sex as a segmented choice, one confirm action. Labels in English with the Thai term beside them.
- Clothing menu on the right edge: category icon rail (head, top, pants, shoes, body), a grid of rows each with a component name, a `< 0000 >` index stepper and a texture slider, search, outfit name field and save.
- Camera controls as keycaps at the bottom (`X` raise hands, `E` zoom in, `Q` zoom out, mouse rotate), a rotation dial, and a confirm with the total price.

### Airdrop / territory dashboard
- Row of zones (citizen, family, gang A to C, MC club) each with locked or unlocked state, capacity `100/100` and a timer, a countdown banner, one select action and a tip line.

### Pet / farm management
- Slot list with filled slots (name, timer, growth, grade, hunger) and visibly `EMPTY` slots, a limit readout (`2/7`), item usage and item received lists, notify and sound toggles, and a quick slot bar at the bottom.

### Gang / family directory
- Side nav (all, gang/family, activity, story, welfare, chat), a detail header for the selected group (crest, tag, members `0/20`, color hex, status chip, win/loss), and a ranked list with tier badges (bronze, silver, gold) and member counts.

### Rental and betting dialogs
- A small focused dialog over a dimmed parent panel: title, fields (vehicle picker linked to an "owned vehicles" side list, days, price), cancel and confirm.
- Betting adds a player id field, amount, rounds dropdown and a red warning line about the penalty for leaving early. Warnings sit next to the action they warn about.

### Welfare / rewards tiers
- Tier groups by party size (5, 10, 15 people) with radio selection, a reward grid per tier (cash, gacha tickets, vehicles, items with amounts), and one create action.

## Two style families in the set

| Family | Look | Fits |
|---|---|---|
| Angular esports | chamfered corners, hex and diamond frames, condensed caps titles, purple or blue accent, light tech line decoration | combat, events, gang war, HUDs |
| Soft app | rounded dark cards, one teal accent, round icon badges, plain sans text, pill tabs | bank, police tools, leaderboards, hubs, dialogs |

Pick one family per server and keep it across every resource. Mixing both in one server reads as several unrelated scripts.

## What to take, what to avoid

Take:
- Leading zeros and fixed-width numbers for anything that ticks (speed, timers), so digits do not jump.
- Keycap hints next to the action they trigger.
- One accent color, used on the active tab, the focal number and the primary action.

Avoid:
- Lorem ipsum, `Player Name`, `00` and `FIRSTNAME LASTNAME` shipped as final content. In a mockup they must read as placeholders (R-38).
- Showcase decoration (diagonal "SHOWCASE" tapes, mascots peeking over panels) inside the actual game UI.
- Server logos or mascots invented by the agent. Ask for the real asset or use `[LOGO]` (R-23).
- Every panel blurred, glowing and outlined at the same time.
