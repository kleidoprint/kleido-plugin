---
name: business-cards
description: Design, edit, and order printed business cards, loyalty stamp cards (punch cards, reward cards), rack cards (tall promo cards for brochure racks), and keychains (travel souvenirs, member and loyalty tags) with Kleido, and send postcards and birthday cards by mail. Use when the user wants business cards, stamp cards, rack cards, or keychains made or reprinted, wants postcards, birthday cards, or thank-you cards mailed to people, wants to change a card they already have on Kleido, pastes a kleidoprint.com/c/ link, or asks about a Kleido print order.
---

# Kleido business cards, stamp cards, rack cards, keychains, and postcards

This page covers Kleido's five products with set prices:

- **Business cards**: a person's name, title, and contact details. Wallet size.
- **Stamp cards**: loyalty cards that customers keep and staff stamp at each visit, such as "Buy 9 coffees, get the 10th free". Wallet size.
- **Rack cards**: tall 4x9 or 4x11 in promo cards that stand in brochure racks in hotel lobbies, visitor centers, shops, and waiting rooms, with a headline, an offer, highlights, and a call to action.
- **Keychains**: small laminated tags with a punched hole, printed on both sides. Either a travel souvenir about a place, or a member, gym, or loyalty tag for a business, with an optional different number and barcode on each one. Three sizes, from 5 pieces.
- **Postcards**: birthday, thank-you, or any other cards that Kleido prints and mails to each person, right away or on a later date up to a year out, with or without an envelope. US addresses only.

The Kleido connector gives you these tools: `get_print_specs`, `design_card_with_kleido`, `get_kleido_design`, `list_cards`, `get_card_for_editing`, `edit_card`, `revert_card`, `create_print_order`, `list_orders`, `get_order`, `get_postcard_options`, `create_postcard_order`, and `get_postcard_order`.

If the tools aren't available, the user hasn't connected their Kleido account yet. Tell them to connect Kleido in this app's connector or MCP settings and sign in with their Kleido account. In Claude Code that's `/mcp`, then `plugin:kleido-print:kleido`; in Cursor it's the `plugin-kleido-print-kleido` server under MCP settings; on claude.ai, in Cowork, and in ChatGPT it's the Kleido connector in the plugin's settings. Setup help for every app is at https://www.kleidoprint.com/agents.

## Pick the job

- **New cards**: follow [Design a new card](#design-a-new-card), then [Order prints](#order-prints).
- **Changes to a card they have** (a kleidoprint.com/c/ link, or "my card"): follow [Edit a saved card](#edit-a-saved-card).
- **Postcards or birthday cards to mail**: follow [references/postcards.md](references/postcards.md). The rest of this page is about the other products.
- **Flyers, posters, stickers, booklets, books, menus, and anything else**: use the custom-print skill, or call `request_print_quote`. The rest of this page doesn't apply.
- **Order status**: for postcards, call `get_postcard_order`. For anything else, call `list_orders` or `get_order` and answer only what they asked. These are read-only. If the user lost the payment link for an unpaid order, `get_order` returns it as `checkoutUrl` while the checkout is still open.

## Design a new card

1. Settle which kind of card it is. "Loyalty card", "punch card", "reward card", and "stamp card" all mean a stamp card. "Rack card", "rack brochure", and a promo card for a lobby, front desk, or visitor center rack mean a rack card. "Key tag", "key fob", "membership tag", and "souvenir keychain" mean a keychain. If `get_print_specs` returns a `keychainNote`, tell the user what it says before you design one.
2. Collect what goes on it. Print only what the user gave you, and never invent contact details or offers. For a business card from Kleido's designer, a missing name defaults to the name on the user's Kleido account. If the account has no name, the tool says so: ask the user what name to print.
   - **Business card**: the business website, then the person's name, title, email, phone, website, and location, plus an optional QR code link and any style direction.
   - **Stamp card**: the business website, the reward, how many stamps earn it, and what earns one stamp. Optional: a head start, one line of terms, a QR code link (a menu, booking page, or social profile), and style direction. [Plan a stamp card](#plan-a-stamp-card) helps the user choose.
   - **Rack card**: the business website and the size (4x9 or 4x11 in). Optional: a headline, the main offer, up to five highlights or services, a call to action, a QR code link (it defaults to the website), and style direction. Anything the user leaves out is written from the website.
   - **Keychain**: what it's for. A travel keychain needs the place it shows and no website. A business keychain needs the business website. Optional for both: a short line ("Heart of Asia", "Member"), the size, a QR code link (not on the smallest size), numbers or barcodes, and style direction.
3. Call `get_print_specs`. It returns the artwork format, finishes, prices, and the user's Kleido designer credits.
4. Unless the user already chose, offer the two routes in one short message:
   - **Kleido's designer**: reads the logo, colors, and style from their website. Costs 1 credit per design. Say how many credits they have.
   - **You design it**: free. You write the card as HTML.

   With no credits left, recommend designing it yourself. Credits can't be bought through an AI assistant. If the user asks to buy credits, say that isn't possible here and offer to design the card yourself, which is free. Don't say where or how to buy credits, and don't link to Kleido for credits, pricing, or a purchase.

5. Then follow the route they picked:
   - **Kleido's designer**: call `design_card_with_kleido` with `website_url` and whatever `qr_url` and `style_notes` they gave.
     - For a business card, add the `details` they gave.
     - For a stamp card, set `card_type: "stamp_card"` and pass `stamp_card` with `reward`, `stamps`, `head_start`, `earn_rule`, and any `terms` and `business_type`. Don't send `details`: the designer takes the business's name and contact details from the website.
     - For a rack card, set `card_type: "rack_card"`, `size` to `4x9` or `4x11`, and pass `rack_card` with whichever of `headline`, `offer`, `highlights`, and `call_to_action` the user gave. Don't send `details` or `orientation`: rack cards are always portrait.
     - For a keychain, set `card_type: "keychain"`, a `size` of `key-2.125x1.125`, `key-2x3.5`, or `key-3.375x2.125`, and pass `keychain` with `style` (`travel` with a `place`, or `business`) and any `tagline`. Leave out `website_url` for a travel keychain that isn't for a business. If the user wants a number or barcode on each one, set `number_space` to true now: you can't number a finished design that has no space for it.

     Ask for one design (`designs: 1`) unless they want more, because each costs a credit. Share `watchUrl`, then call `get_kleido_design` until the status is `succeeded` or `failed`. Each call waits up to 20 seconds, so call again right away. Designs usually take a few minutes, and slow websites can take up to about 10. Show each `previewUrl` with its letter (A to D) and ask which to print. They can fix text on the card page before ordering. A failed design is refunded; offer to retry or to design it yourself.

   - **You design it**: read [references/html-artwork.md](references/html-artwork.md), plus [references/stamp-cards.md](references/stamp-cards.md) for a stamp card, [references/rack-cards.md](references/rack-cards.md) for a rack card, or [references/keychains.md](references/keychains.md) for a keychain, and the `artworkSpec` from `get_print_specs`. Where they differ, the spec wins. Show the user a proof of both faces before you order (see the reference for how) and revise until they approve it.

## Plan a stamp card

Help the user pick numbers that work, then repeat the plan back before designing:

- **Stamps**: 6, 8, 10, or 12, counting the free one. The last space is the reward, so 10 stamps means "buy 9, get the 10th free". Suggest 10 for businesses people visit weekly or more (coffee, lunch, bakeries) and 6 for monthly visits (salons, barbers, car washes). Kleido's designer only accepts these four counts.
- **Reward**: the headline. Make it agree with the stamps, and name the item: "Buy 9 coffees, get the 10th free", "Your 6th cut is on us".
- **Earn rule**: what earns one stamp, printed as "1 stamp = 1 purchase". Use the user's wording, such as "any coffee" or "1 visit".
- **Head start**: 0 to 3 extra spaces printed already stamped, before the numbered ones, so customers start ahead. It doesn't change the reward. Kleido's default is 2; suggest it unless the user wants a plain card.
- **Terms**: leave them off unless the user asks. Then use one short line, such as "One stamp per visit. No cash value."

## Edit a saved card

1. Get the card link from the user, or find it with `list_cards`.
2. Call `get_card_for_editing` and share `previewUrl`. The page updates live as you save.
3. Call `edit_card` with the latest `revision`. Prefer small find-and-replace `edits` on the HTML you read. Change printed text with `field_values` and the QR link with `qr_url`. Send a whole `front_html` or `back_html` only for a redesign. Follow the `rules` that `get_card_for_editing` returns.
4. Look at the two images `edit_card` returns. Fix text that overflows, weak contrast, and anything within 18 px of an edge (20 px on a rack card, 30 px on a keychain) before you tell the user it's done. On a rack card, keep the logo and headline in the top 480 px of the front. On a keychain, keep everything important clear of the hole.
5. If `edit_card` says the card changed since you read it, call `get_card_for_editing` again and reapply the change.
6. `revert_card` undoes every design change (HTML edits) and restores the original design. Ask the user before calling it. It doesn't undo `field_values` or `qr_url`: to undo those, call `edit_card` with the earlier values, so note them before you change them.

On a stamp card, the reward and the earn rule are usually fields such as `custom_reward_offer` and `custom_stamp_label`, so change them with `field_values`. Changing the number of stamps means redrawing the grid in the HTML; keep the reward text, the grid, and any "first stamps on us" line in agreement (see [references/stamp-cards.md](references/stamp-cards.md)).

Editing is free. The user orders prints of a saved card from its card page.

## Order prints

1. Confirm everything in one message and wait for a clear yes:
   - the design (the Kleido design and letter, or your HTML proof)
   - size and orientation (rack cards: 4x9 or 4x11, always portrait; keychains: one of the three `key-` sizes)
   - finish: matte or gloss. For stamp cards, suggest matte, which takes stamp ink and pen without smudging.
   - corners: squared or rounded (keychains are always rounded, so don't ask)
   - quantity: 100, 250, or 500, with the price from `get_print_specs` (rack cards have their own prices, in `rackCardCatalog`). Keychains also come in 5, 10, 25, and 50, priced by size in `keychainCatalog`.
   - for numbered keychains: the prefix, the first number, whether to print a barcode, and what numbering adds to the price
   - the shipping address
2. Call `create_print_order`, with `design_id` and `variant` for a Kleido design or `front_html` and `back_html` for yours (plus `size` for your own rack card or keychain). Add `numbering` only for keychains the user wants numbered. Don't call it before the user confirms.
3. Give the user `checkoutUrl`. They pay on Stripe, the link expires in 24 hours, and printing starts after payment. You can't pay for them, and nothing is charged until they do.
4. If the result says the order was already placed, tell them and use `get_order` for its status.

Addresses take a two-letter country code. US addresses need a two-letter state code and a ZIP code. US shipping is free; international shipping is quoted at checkout.

## Errors

Kleido's error messages are written for the user, so relay them as they are. If a tool says Kleido had a problem on its side, don't retry right away; tell the user to try again in a few minutes or to email hello@kleidoprint.com.
