# Designing a keychain

Read this with [html-artwork.md](html-artwork.md) when you design a keychain yourself. The installed fonts, the network rules, the 900 KB limit, and the proof before ordering still apply. This file covers what is different: a keychain is a small laminated tag, printed on both sides, with a hole punched in it and its corners cut round.

## The format

- Three sizes, at 240 px per inch (cards use 160):
  - `key-2.125x1.125`, a key tag: 510x270 landscape, 270x510 portrait
  - `key-2x3.5`, a mini card: 480x840 portrait (the default), 840x480 landscape
  - `key-3.375x2.125`, wallet card size: 810x510 landscape, 510x810 portrait
- Send the size to `create_print_order` exactly as written here, with the `key-` prefix. `2x3.5` is a business card.
- The printer extends the root's background into a 1/8 in bleed.
- Keep text, logos, and QR codes at least 30 px from every edge.
- Corners are always rounded at 1/8 in. Leave `corners` out, keep the root element square, and put nothing important in the corners.
- Keychains have their own prices: read `keychainCatalog` from `get_print_specs`, not `catalog`.

## The hole

The hole is punched after printing. Never draw a hole, a ring, or a chain. Keep a circle 90 px across clear around its center; background can run under it, but text, logos, and important artwork can't.

- **Portrait**: at the top center of both faces, 60 px from the top edge.
- **Landscape**: at the middle of the left edge on the front, 60 px in. On the back it is at the middle of the **right** edge, because the tag flips over. Lay out the back with its clear space on the right.

`get_print_specs` lists the exact center for every size.

## What goes where

- **Travel keychain**: the place name is the hero on the front, as large as the space allows, with bold, flat artwork people there would recognize: a landmark, a landscape, a food, a plant. Two to four strong colors. The back is simpler: a pattern, a small motif, or one short line. Be accurate: no invented flags or emblems, and no text in another script unless you're certain of it.
- **Business keychain**: the logo is the hero on the front, with a short message such as "Member" under or beside it. The back has the website, and a phone number if the user gave one.

## Sizes that read on a small tag

- Nothing smaller than 20 px (about 6 pt).
- One focal point per face, few words, and strong contrast.
- QR code: at least 168 px square, dark on light, with a light margin around it. It doesn't fit on `key-2.125x1.125`; leave it off that size.

## Numbers and barcodes

If the user wants a different number on every keychain, such as member tags, pass `numbering` to `create_print_order`. The printer adds the number, and a Code 128 barcode unless `barcode` is false, on a white strip across the bottom 120 px (0.5 in) of the back.

- Keep that strip to background only, and compose the back in the space above it.
- Don't draw the number, a barcode, or a placeholder.
- In the proof, draw a plain white 120 px strip over the bottom of the back and tell the user the numbers print there.

## Check before the proof

- Each root is exactly the size above, and both faces use the same size and orientation.
- Nothing important is inside the 90 px circle around the hole on either face, including the mirrored hole on a landscape back.
- Nothing is within 30 px of an edge.
- With numbering, the bottom 120 px of the back holds only background.
- The usual checks in [html-artwork.md](html-artwork.md) pass.
