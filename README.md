# GALXY TWEAKS Discord Bot v2

Includes the GALXY shop, Stripe checkout, automatic license delivery, stock tracking, and a private support-ticket system using your two supplied images.

## Commands
- `/setup_shop` — posts the shop panel using `assets/shop_banner.jpeg`.
- `/setup_ticket` — posts the ticket panel using `assets/ticket_banner.jpeg`.
- `/stock` — displays stock.
- `/my_orders` — privately displays purchased licenses.
- `/restock` — add inventory (Manage Server).
- `/shop_refresh` — post a refreshed shop panel (Manage Server).
- `/ticket_add @member` — add a member to the current ticket (support staff).
- `/ticket_remove @member` — remove a member from the current ticket (support staff).
- `/close` — close the current ticket (ticket creator or staff).
- The ticket panel button creates a private channel; each user can have one open ticket at a time. The close button deletes the channel after 10 seconds.

## Setup
1. Create a Discord application and bot at https://discord.com/developers/applications.
2. Invite it with `bot` and `applications.commands` scopes. Grant View Channels, Send Messages, Embed Links, Attach Files, Read Message History, and Manage Channels.
3. Copy `.env.example` to `.env`; add your bot token and Stripe credentials.
4. Set `SUPPORT_ROLE_ID` to your staff role ID. Optionally set `TICKET_CATEGORY_ID` to the category where ticket channels should be created.
5. Install: `pip install -r requirements.txt`
6. Run: `python bot.py`
7. In Discord, run `/setup_shop` and `/setup_ticket` in the channels where you want the panels.

## Stripe
Configure a public HTTPS webhook at `https://YOUR_DOMAIN/stripe/webhook` for:
- `checkout.session.completed`
- `checkout.session.expired`

Use Stripe test mode first. Set the three product prices in `.env`; sample values are placeholders. Stripe webhook access requires the bot to run on a host reachable from the internet.

## Notes
- Each plan begins with 5,000 units; inventory is persistent in SQLite.
- A stock unit is reserved when checkout starts and restored when the Stripe checkout expires.
- License keys are generated after Stripe confirms payment. This starter does not validate keys inside a separate tweaks application; that requires an app-side license-validation service.
- Do not share your Discord token or Stripe secret key.
