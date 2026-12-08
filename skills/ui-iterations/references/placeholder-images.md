# Placeholder images

The page must work as one self-contained file: hotlinked images break offline and in sandboxed previews such as Claude artifacts, and stock photos would pull attention away from the design anyway. These "photos" are layered CSS gradients blurred through a pseudo-element. Hard-edged gradient circles become soft blobs once blurred, which reads as an out-of-focus photo and makes it obvious the picture is a placeholder.

## Base class

```css
.ph { position: relative; overflow: hidden; isolation: isolate; background: #777; }
.ph::before {
  content: ""; position: absolute; inset: -18%;      /* bleed hides soft edges */
  background: var(--img);
  filter: blur(var(--b, 10px)) saturate(1.1);
  z-index: -1;
}
```

Set the amount per use with `--b`: about 5px on a 44px thumbnail, 10 to 12px on a tile, 16px on a wide cover, 1 to 2px when the image should read as a normal preview.

Give the element a size (`width`/`height` or `aspect-ratio`) and a radius. Children (badges, veils) sit above the blur because of `isolation: isolate` and `z-index: -1`.

## Recipes

The first gradient in the list paints on top. Shape a portrait as head, then hair behind it, then shoulders, then the background. Shape a product as the object, then its contact shadow, then the backdrop.

```css
/* Portrait: avatars, profiles, testimonials */
.img-portrait { --img:
  radial-gradient(circle at 50% 42%, #e8b997 0 13%, transparent 14%),
  radial-gradient(circle at 50% 33%, #3a2418 0 17%, transparent 18%),
  radial-gradient(32% 30% at 50% 96%, #3f5c7a 0 97%, transparent 100%),
  radial-gradient(circle at 18% 16%, #fff3d6 0, transparent 34%),
  linear-gradient(180deg, #d9dfe6, #b7c2ce); }

/* Product on a plain backdrop: a mug */
.img-mug { --img:
  radial-gradient(20% 27% at 46% 55%, #2f7d78 0 96%, transparent 100%),
  radial-gradient(9% 12% at 64% 53%, transparent 0 48%, #2f7d78 52% 94%, transparent 100%),
  radial-gradient(40% 10% at 48% 82%, rgba(0,0,0,.22), transparent 70%),
  linear-gradient(180deg, #efe9e1, #dcd2c4); }

/* Product on a plain backdrop: a sneaker */
.img-shoe { --img:
  radial-gradient(14% 13% at 38% 50%, #f6f6f4 0 95%, transparent 100%),
  radial-gradient(34% 13% at 52% 60%, #f6f6f4 0 96%, transparent 100%),
  radial-gradient(36% 6% at 52% 70%, #ff7a3d 0 96%, transparent 100%),
  radial-gradient(50% 12% at 52% 82%, rgba(0,0,0,.22), transparent 70%),
  linear-gradient(160deg, #c9d6e3, #97aabf); }

/* Potted plant: home, decor, wellness */
.img-plant { --img:
  radial-gradient(14% 12% at 40% 32%, #4f9a4a 0 95%, transparent 100%),
  radial-gradient(14% 12% at 61% 28%, #62b15a 0 95%, transparent 100%),
  radial-gradient(13% 11% at 51% 44%, #3d873b 0 95%, transparent 100%),
  radial-gradient(19% 20% at 50% 72%, #cfc6b8 0 95%, transparent 100%),
  linear-gradient(180deg, #f4efe6, #e3d8c7); }

/* Landscape at dusk: travel, wallpapers, user uploads */
.img-land { --img:
  radial-gradient(circle at 70% 36%, #fff0b8 0 7%, transparent 8%),
  radial-gradient(60% 40% at 25% 78%, #3d3466 0 96%, transparent 100%),
  radial-gradient(70% 45% at 80% 85%, #2c2750 0 96%, transparent 100%),
  linear-gradient(180deg, #ffbf85 0%, #ff8a8f 42%, #8a5d9e 70%, #3b3266 100%); }
```

To make a new one, pick the scene's two or three dominant colors, draw the main subject as one or two hard-stop radial gradients, add a light source as a soft radial, and finish with a linear background. Books and boxes: a narrow ellipse gradient on a plain backdrop. Food: two or three warm ellipses on a darker table color.

## Overlays

```css
/* Center icon over a hidden image */
.veil { position: absolute; inset: 0; display: grid; place-items: center;
        color: #fff; background: rgba(10,10,14,.18); }

/* Corner badge on a tile */
.badge { position: absolute; top: 6px; right: 6px; width: 20px; height: 20px;
         border-radius: 50%; background: var(--red); color: #fff;
         display: grid; place-items: center; }

/* Text over a collage */
.pill { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%);
        padding: 7px 12px; border-radius: 999px; background: rgba(12,12,16,.62);
        color: #fff; backdrop-filter: blur(8px); white-space: nowrap; }
```

Overlay colors are literal white and translucent black on purpose: they sit on a picture, not on a themed surface, so they stay the same in both themes.
