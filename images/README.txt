Optional still photographs (media tier 2).

Reference them from a story node or shot with imageUrl, e.g. imageUrl: '/images/arrival.jpg'.
If a video is missing or fails, the image is shown with subtle camera breathing, sway,
a slow push-in, flicker, fog and dust. If the image is missing too, the procedural
canvas scene is used instead.

Parallax plates: add visualEffects.layers = [{ imageUrl: '/images/arrival-fg.png', depth: 0.8 }]
(transparent PNGs work best; depth 0 = background, 1 = nearest).
