# Postcards

Kleido prints 6 x 4 in postcards, stamps them, and mails each one to its recipient. US addresses only, 1 to 100 people per order.

## Steps

1. Call `get_postcard_options`. It returns a picture of the ready-made designs, prices, message limits, and the format for your own front.
2. Show the user the designs and settle the front:
   - **Ready-made**: pass its id as `design`. `headline` replaces the words on it, such as "Happy 40th, Mom!".
   - **Your own**: write one 960x640 px HTML face as `front_html`, following the `artworkSpec`. It's free.
3. Settle how it's sent, as `delivery`:
   - `postcard`: stamped and mailed as it is. Anyone who handles it can read the message.
   - `envelope`: the card goes in an addressed, stamped envelope. Set `envelope_style` to `printed`, or to `casual`, `cursive`, or `quick` for a handwriting style, which costs extra. Only the two addresses are in handwriting. The message is always printed. Call it a handwriting style; don't say a person wrote it by hand.
4. Collect the sender's name and address (`return_address`) and each recipient's. Use only addresses the user gave you or approved. Never guess one.
5. Write the `message`. `{first_name}` becomes each recipient's first name, and a recipient's own `message` replaces the shared one. Sign it from the sender. Emoji and non-Latin letters can't be printed.
6. Confirm the design, message, delivery, sender, recipients, and total in one message, and wait for a clear yes.
7. Call `create_postcard_order`. Look at the images it returns for overflow or mistakes.
8. Give the user `reviewUrl`. They sign in, check every card, and pay there. Nothing is charged or mailed until they do.

To change an order that isn't paid, call `create_postcard_order` again with the correction and give the user the new `reviewUrl`. Tell them to ignore the old link.

For status, call `get_postcard_order` with the `order_id`, or without it to list recent postcard orders. Stamped mail has no tracking, so never promise a delivery date.
