---
'@code-sherpas/pharos-tokens': patch
---

`shadow.scroll-edge-top` and `shadow.scroll-edge-bottom` become visible: `0 6px 8px -4px rgb(0 0 0 / 0.16)` and `0 -6px 8px -4px rgb(0 0 0 / 0.16)`, up from `0 4px 8px -4px rgb(0 0 0 / 0.1)` and its mirror, with which a white surface only went from 255 to 247 and the shadow could hardly be seen. The element that casts each one has to be more than 10px tall. Both tokens now come from the Pharos design system artifact, like every other token, instead of being published ahead of it.
