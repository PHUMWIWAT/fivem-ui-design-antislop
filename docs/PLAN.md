# Project Plan: fivem-ui-design skill

A skill that helps an AI agent design and build FiveM NUI interfaces that feel designed, not generated. antislop rules are built in.

Language: English for every file, copy string and code identifier.

Distribution: `npx skills add <owner>/<repo>`. The CLI finds every `skills/<name>/SKILL.md`.

## Structure

```
skills-fivem-ui-design-antislop/
├── README.md
├── skills/
│   └── fivem-ui-design/
│       ├── SKILL.md                  entry: surfaces, workflow, non-negotiables
│       └── references/
│           ├── design-thinking.md    player situation, glanceability, hierarchy, color, type, motion, input
│           ├── ui-patterns.md        what popular server UIs look like, per component
│           ├── nui-responsive.md     scaling, anchoring, safe zone, minimap, performance
│           └── antislop-fivem.md     antislop mapped to game UI, FiveM delivery gate
├── docs/
│   └── PLAN.md
└── .test/                            reference screenshots (gitignored, not shipped)
```

## Done

- Reference knowledge from 36 screenshots (owner info removed)
- Responsive guide
- Design thinking guide
- antislop mapping and delivery gate
- Install layout for `npx skills add`

## Next

1. `templates/nui-resource/`: minimal working resource (fxmanifest.lua, client.lua, html, css, js) inside the skill folder
2. Per-component deep references if SKILL.md grows past what one file can hold
3. Framework bridges (ESX, QBCore, Qbox) for the template
4. Test install with `npx skills add` from the pushed repo
