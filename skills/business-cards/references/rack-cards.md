# Designing a rack card

Read this with [html-artwork.md](html-artwork.md) when you design a rack card yourself. The installed fonts, the network rules, the 900 KB limit, and the proof before ordering still apply. This file covers what is different: a rack card is a tall promo card that stands in a brochure rack in hotel lobbies, visitor centers, shops, and waiting rooms. It has to catch someone walking past, then tell them enough to visit.

## The format

- Two sizes, both portrait only, at 160 px per inch:
  - 4x9 in (the default): 640x1440
  - 4x11 in: 640x1760
- Send `size: "4x9"` or `size: "4x11"` to `create_print_order`. Leave `orientation` out or set it to `portrait`.
- The printer extends the root's background into a 1/8 in bleed, twice the business card bleed.
- Keep text, logos, and QR codes at least 20 px from every edge (not 18 px).
- Rack cards print on 100# cover and have their own prices: read `rackCardCatalog` from `get_print_specs`, not `catalog`.

## The rack rule

The rack's pocket hides everything on the front below the top 480 px (3 in), on both sizes. Put the logo and the headline entirely inside that top 480 px, so someone can tell whose card it is and why to pick it up without lifting it out.

## What goes where

- **Front**, top to bottom: the logo and the headline in the top 480 px; the main offer as the biggest message below them; a short list of three to five highlights or services; the call to action near the bottom ("Scan to book", "Visit us on Main St").
- **Back**: what someone needs once they have the card in hand: opening hours, a short menu or list of services with prices if the business publishes them, where to find the business, then the website, phone, address, or handle, and the QR code. Never invent prices, hours, addresses, phone numbers, or testimonials; leave out what the user and the website don't say.

## Sizes that read at arm's length

- Headline: at least 56 px
- Offer and section headings: at least 28 px
- Body copy: at least 20 px, and nothing smaller than 18 px
- QR code: at least 160 px square, dark on light, with a light margin around it

Use strong contrast and few words. A few large color fields and clear sections read better from across a lobby than many small details. No thin strips or rules along an edge.

## Front skeleton

A 4x9 front, 640x1440:

```html
<div
  style="width:640px;height:1440px;box-sizing:border-box;position:relative;overflow:hidden;
         background:#0f3d3e;color:#ffffff;font-family:Inter,sans-serif;"
>
  <!-- The top 480px shows above the rack pocket: logo and headline only. -->
  <div style="position:absolute;left:48px;right:48px;top:48px;height:400px;">
    <div style="font-size:24px;font-weight:600;letter-spacing:0.08em;">TAHOE PADDLE CO.</div>
    <div style="font-size:64px;font-weight:700;line-height:1.05;margin-top:56px;">
      Sunset kayak tours
    </div>
  </div>
  <div style="position:absolute;left:48px;right:48px;top:560px;">
    <div style="font-size:40px;font-weight:700;line-height:1.15;">10% off when you book online</div>
    <ul style="font-size:24px;line-height:1.6;margin:40px 0 0;padding-left:28px;">
      <li>Guided tours every evening</li>
      <li>All gear included</li>
      <li>No experience needed</li>
    </ul>
  </div>
  <div style="position:absolute;left:48px;right:48px;bottom:56px;font-size:28px;font-weight:600;">
    Scan the back to book
  </div>
</div>
```

Add the real logo from the business's website as inline SVG or a small `data:` image, and adjust the colors to the brand.

## Check before the proof

- Each root is exactly 640x1440 or 640x1760, and both faces are the same size.
- The logo and the headline sit entirely inside the top 480 px of the front.
- Nothing is within 20 px of an edge.
- The type sizes meet the minimums above.
- Every price, hour, and address came from the user or the website.
- The usual checks in [html-artwork.md](html-artwork.md) pass.
