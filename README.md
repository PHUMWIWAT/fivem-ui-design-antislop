# fivem-ui-design

An agent skill for designing and building FiveM NUI interfaces that look designed, not generated: HUDs, car HUDs, inventories, notifications, menus, scoreboards, garages, banks, crafting and more.

It gives the agent:
- what players already expect from popular roleplay server UIs
- how to think about game UI: glanceability, hierarchy, one accent, motion with purpose
- how to scale NUI across monitors, from 768p to 4K and ultrawide
- an anti-slop delivery gate adapted to game UI

## Credits

The anti-slop rules in `references/antislop-fivem.md` are adapted from [antislop](https://github.com/miqdadbadjuber/anti-slop) v4.1.0 by Miqdad Badjuber, MIT License. Rule numbers are kept so reports match antislop.

## Install

```bash
npx skills add PHUMWIWAT/fivem-ui-design-antislop
```

## Layout

```
skills/
  fivem-ui-design/
    SKILL.md
    references/
      design-thinking.md
      ui-patterns.md
      nui-responsive.md
      cef-limits.md
      antislop-fivem.md
docs/
  PLAN.md
```
