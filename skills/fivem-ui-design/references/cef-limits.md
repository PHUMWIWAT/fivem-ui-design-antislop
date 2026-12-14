# CEF limits in FiveM NUI

NUI runs in an embedded Chromium (CEF) that FiveM ships and server owners cannot update. A design that works in desktop Chrome can break in game. Check this file before using any visual effect or newer CSS.

Most of this comes from Cfx.re forum reports and resource docs, not an official compatibility list. FiveM is moving to a newer CEF, so recheck when the client updates. Always test in the real game client, not only a browser.

## Version

- Long-standing build: Chromium 103 (`cfx-m103`). Treat 103 as the baseline.
- A newer build (reported as 144) is rolling out. Do not rely on it until it is the default for all players.

## Does not work

| Feature | What happens | Use instead |
|---|---|---|
| `backdrop-filter` / `-webkit-backdrop-filter` | the game is not part of the page, so there is nothing behind to blur. On 103 it renders a black box; on newer builds it stays clear with no blur | a semi-opaque solid or gradient background (`rgba(12, 12, 16, 0.82)`), or blur the game itself from Lua with `TriggerScreenblurFadeIn` |
| Native HTML5 drag and drop (`draggable`, `dragover`, `drop`) | often only `dragstart` fires; drop targets do not respond | pointer events (`pointerdown`, `pointermove`, `pointerup`) or a library built on them |
| H.264 / MP4 video, proprietary codecs | no codec, the video does not play | WebM (VP8/VP9) with Opus or Vorbis audio; list the file under `files` in `fxmanifest.lua` |

## Works, but costly

| Feature | Note |
|---|---|
| `filter: blur()` on page elements | not GPU accelerated in CEF; heavy on high DPI screens. Use pre-blurred images instead |
| large `box-shadow` and `filter: drop-shadow` | repaint cost every frame they animate; never animate them |
| full-screen semi-transparent layers | each layer composites over the game every frame; keep the count low |
| WebGL | works, but a full-screen canvas costs FPS; a game-screen shader trick may show the NUI layer itself on GTA V Enhanced |

## CSS newer than Chromium 103

Not available on the 103 baseline. Use the fallback.

| Feature | Chromium | Fallback |
|---|---|---|
| `@container` queries | 105 | `rem` scaling from the root (nui-responsive.md) |
| `:has()` | 105 | a class set from JS |
| `dvh`, `svh`, `lvh` units | 108 | `vh` (no browser chrome in NUI, so `vh` is exact) |
| `color-mix()` | 111 | precomputed colors in custom properties |
| CSS nesting | 112 | flat selectors, or a preprocessor that outputs flat CSS |
| `text-wrap: balance` | 114 | manual line breaks or a max width |
| Popover API | 114 | a positioned element toggled from JS |
| `@starting-style`, `transition-behavior` | 117 | animate from a class added in the next frame |
| `subgrid` | 117 | explicit grid tracks on the child |
| `@scope` | 118 | class prefixes |

If a build tool targets modern browsers, set its target to `chrome103` so it outputs supported syntax.

## Pages and resources

- The page background must stay transparent, or the game is hidden.
- Load fonts, images and scripts from inside the resource (`nui://<resource>/...` paths), listed in `files` in `fxmanifest.lua`. CDNs can fail or be slow for players.
- MP3 and OGG audio play; WebM video plays. Audio must start after a user action or an NUI message, not on page load.
- The mouse only reaches the page while `SetNuiFocus(true, true)` is on. Hover and click states never show on the ambient HUD.
- Keyboard input reaches the page only with focus on; keep `SetNuiFocusKeepInput` off for modals unless the player must still move.

## Before using an effect

1. Is it in the "does not work" table? Pick the alternative.
2. Is it newer than Chromium 103? Use the fallback.
3. Does it repaint every frame? Keep it off the ambient HUD.
4. Tested in the game client, not only Chrome? If not, say so in the delivery report.
