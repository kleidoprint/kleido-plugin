---
name: custom-print
description: Print flyers, posters, stickers, booklets, zines, softcover and hardcover books, menus, brochures, invitations, calendars, tickets, and banners with Kleido, with a quote before anyone pays. Use when the user wants something printed and shipped that isn't a business card, stamp card, rack card, or keychain, has a PDF to print, asks what a print job would cost, or asks about a print quote.
---

# Custom print jobs with Kleido

You send the specs and a PDF, and get a price for printing plus the shipping cost. Most common jobs are priced right away; the print shop prices the rest and emails the user. The user approves the total and pays. Pickup at the shop in Baldwin Park, CA 91706 is free. You never charge anyone.

The tools are `get_print_specs`, `request_print_quote`, and `get_print_quote`. If they aren't available, the user hasn't connected Kleido yet: setup help for every app is at https://www.kleidoprint.com/agents.

Business cards, stamp cards, rack cards, and keychains have set prices, and Kleido mails postcards to people directly. Use the business-cards skill for those.

## Steps

1. Call `get_print_specs` and read `customPrint`: the products, the limits of each, what can't be printed, and the PDF rules. If it returns `customPrintNote` instead, tell the user what it says and stop.
2. Settle the job with the user: what it is, how many, the finished size, the number of pages for a booklet or book, one or two sides, any wishes for paper or finishing, the date they need it, and how they'll get it. Shipping needs an address and costs extra. If they're near Baldwin Park in the Los Angeles area, offer free pickup and set `delivery` to `pickup`. Ask only for what's missing. If they have no preference on paper, leave it out. Give sizes in inches, and put only extra requests in `notes`: special papers, finishes, or rush dates go to the shop for a price.
3. Get the PDF ready:
   - **The user has one**: check its page size and page count against the job.
   - **You make it**: follow the PDF rules exactly. Show the user every page and get their approval before you send it.
   - **No file yet**: you can still ask for a price from the specs. The user can pay once the file is added.
4. Confirm the specs and the address or pickup in one message and wait for a clear yes.
5. Call `request_print_quote`. Pass the PDF as `file_url` if it has a public link that downloads it directly. If it's a file on this computer, leave `file_url` out, then send the file as the body of a POST request to the `uploadUrl` in the result (up to 20 MB). If you can't do either, the user can add it on `quoteUrl`.
6. Check `status`. If it's `quoted`, tell the user the total and how much of it is shipping. If it's `requested`, the shop will email them the price, usually within one business day. Give them `quoteUrl` either way: they approve and pay on that page.

Only give prices that Kleido returns, and don't promise when it will arrive or ship.

## After the request

Call `get_print_quote` with the `quote_id`, or without it to list recent jobs, and follow `nextStep`. When there's a price, tell the user the total, how much of it is shipping, and the shop's note if there is one.

- **Change the file**: send the new one to `uploadUrl`, then check `status` again. If the shop set the price, it has to confirm it. The file must match the specs, because the shop checks it before printing.
- **Change the specs, the address, or between shipping and pickup**: call `request_print_quote` again with the correction, and tell the user to ignore the old quote.
- **Declined**: tell the user why, and offer specs that fit the limits.
