# Responsive NUI in FiveM

FiveM UI runs in an embedded Chromium (CEF) page laid over the game. "Responsive" here does not mean phone layouts. It means one UI that looks right on every monitor a player uses.

## Screens to support

| Class | Examples | Aspect |
|---|---|---|
| Low | 1366x768, 1600x900 | 16:9 |
| Reference | 1920x1080 | 16:9 |
| High | 2560x1440, 3840x2160 | 16:9 |
| 16:10 | 1680x1050, 1920x1200 | 16:10 |
| Ultrawide | 2560x1080, 3440x1440 | 21:9 |
| Super ultrawide | 5120x1440 | 32:9 |
| Windowed | any size | any |

Design at 1920x1080, then check every class above.

## Rule 1: scale by the shorter side

Set the root font size from the viewport and size everything in `rem`. Use the smaller of the two ratios so a wide screen does not blow the UI up.

```css
html {
  font-size: min(calc(100vw / 1920 * 16), calc(100vh / 1080 * 16));
}
```

At 1920x1080, `1rem` is 16px. At 3840x2160 it is 32px. At 3440x1440 the height wins, so the UI is the same size as on 2560x1440 instead of stretching.

Avoid:
- Fixed `px` sizes for layout. They look tiny on 4K and huge on 768p.
- Pure `vw` sizing. On ultrawide everything grows too large.
- `transform: scale()` on a 1920x1080 wrapper. It works, but text and borders blur at odd scales, and hit areas drift.

## Rule 2: anchor to edges, not to coordinates

Position HUD parts against the edge they belong to, with an inset in `rem`.

```css
.radio-list  { position: fixed; top: 2rem;  right: 2rem; }
.car-hud     { position: fixed; bottom: 2rem; left: 50%; translate: -50% 0; }
```

On ultrawide, edge-anchored parts move out with the screen edges, which is where players expect them. Centered modals stay centered.

## Rule 3: respect the safe zone and the minimap

- GTA has a safe zone setting (Settings > Display). Read it with `GetSafeZoneSize()` in Lua and send it to the page, then use it as the edge inset.
- The minimap is drawn by the game, not by your page, and its size depends on aspect ratio and safe zone. Compute its box in Lua (from `GetAspectRatio()`, `GetActiveScreenResolution()` and the safe zone) and send it to the page so status bars sit beside it, not under it.

```lua
SendNUIMessage({ action = 'layout', safeZone = GetSafeZoneSize(), aspect = GetAspectRatio(false) })
```

```js
window.addEventListener('message', (e) => {
  if (e.data.action !== 'layout') return;
  const inset = (1 - e.data.safeZone) / 2;
  document.documentElement.style.setProperty('--safe-x', `${inset * 100}vw`);
  document.documentElement.style.setProperty('--safe-y', `${inset * 100}vh`);
});
```

Resend on resource start and when the player changes resolution.

## Rule 4: cap modal size

Large panels (inventory, garage, menus) get a max size so they stay readable on huge screens and fit on small ones.

```css
.modal {
  width: min(70rem, 92vw);
  max-height: min(48rem, 88vh);
  overflow: auto;
}
```

Inside a modal, let grids reflow with `repeat(auto-fill, minmax(6rem, 1fr))` instead of a fixed column count.

## Rule 5: text holds up at every size

- Body text no smaller than `0.875rem` at 1080p (14px), labels no smaller than `0.75rem`.
- Thai needs more line height than Latin. Use `line-height: 1.5` or more for Thai body text, and pick a font that has Thai glyphs (no fallback mixing within a word).
- Long names and messages: `text-overflow: ellipsis` with `overflow: hidden`, or `-webkit-line-clamp` for multi-line.
- Numbers that change (speed, timers, money): `font-variant-numeric: tabular-nums` so the layout does not jitter.

## Rule 6: the page must not get in the way

```css
html, body { background: transparent; margin: 0; overflow: hidden; }
body { pointer-events: none; user-select: none; }
.modal, .menu { pointer-events: auto; }
```

- The game is visible through the page, so the root background stays transparent.
- HUD elements never catch the mouse. Only open modals do, and only while `SetNuiFocus(true, true)` is active.
- Every modal closes with Escape and releases focus (`SetNuiFocus(false, false)`).

## Rule 7: performance is part of responsive

The page renders every frame on top of the game, so a slow UI costs FPS.

- Send NUI messages only when a value changes, and throttle fast values (speed, RPM) to around 10 updates a second.
- Animate `transform` and `opacity` only. Avoid animating `box-shadow`, `filter` and layout properties.
- Do not use `backdrop-filter`: CEF cannot see the game behind the page, so it renders black or nothing. Use a semi-opaque background (see cef-limits.md).
- Hide elements that are not in use (`display: none`), do not just make them transparent.
- Ship fonts and images inside the resource. Do not depend on a CDN.

## Testing checklist

- [ ] Open the page in a desktop browser with a game screenshot as the background and resize through every class in the table above.
- [ ] Check 1366x768 for overlap and clipping, 3840x2160 for tiny text, 3440x1440 for stretched or lost elements.
- [ ] In game, change the safe zone setting and confirm the HUD moves with it.
- [ ] Confirm nothing covers the minimap at 16:9 and 21:9.
- [ ] Open and close every modal with the keyboard, then check the mouse cursor is released.
- [ ] Watch FPS with the HUD on and off. A visible drop is a bug.
