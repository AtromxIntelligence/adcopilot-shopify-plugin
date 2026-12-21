# AdCopilot for Shopify

Your Shopify store's revenue in your AI client, through AdCopilot. It reads the
Shopify store you connect and changes nothing in it. This plugin gives Claude the steps to
read that store and to set its revenue beside your Google Ads spend as a
revenue-to-spend ratio for reporting. It works through the Shopify connector
(`shop`), which reads your store, and, only if you also use Google Ads, the
AdCopilot connector (`adcopilot`), which reaches your Google products.

Made by Atromx Intelligence (https://adcopilot.cloud). Shopify is a trademark of Shopify Inc. AdCopilot is not affiliated with or endorsed by Shopify. Not related to other products named AdCopilot.

## What it does today

- **Checks your store's connection** (`shopify_get_context`,
  `shopify_stores`): whether your plan includes it, which stores are
  connected, each store's currency and time zone, and, when it is needed,
  the link to connect or reconnect your store.
- **Reports what the store sold** (`shopify_revenue_summary`,
  `shopify_revenue_daily`, `shopify_refunds`, `shopify_list_orders`,
  `shopify_top_products`): sales after refunds for a period against the period
  before, one total per currency; revenue per day; refunds; the latest orders
  with their amount, status and date; and the best-selling products by units
  or by line totals.
- **Groups revenue by the visit Shopify recorded** (`shopify_revenue_by_source`):
  Shopify's own record of the visit before each order, by source type, source,
  `utm_source`, `utm_medium`, `utm_campaign` or referring site, with a count of
  the orders that have no recorded visit.
- **Checks products for Shopping ads, and low stock**
  (`shopify_product_feed_health`, `shopify_low_stock`): missing images, missing
  or over-long titles, missing or invalid barcodes (GTINs), products priced at
  zero or with nothing for sale, and the products running low on stock.
- **Sets store revenue beside Google Ads spend** for the same dates
  (`get_org_context` and `performance_report` on the AdCopilot connector): two
  figures from two systems, each named, and a revenue-to-spend ratio for
  reporting. The two are never added together.

## What it does not read

Every skill and command opens with this, once:

> Today this plugin reads the Shopify store you connect to AdCopilot: sales after refunds, revenue per day, refunds, the latest orders with the visit Shopify recorded before each, revenue by that source, best-selling products, product checks for Shopping ads and low stock. It never asks Shopify for a customer's name, email address, phone number or postal address. It sets your store's revenue beside your Google Ads spend only as a revenue-to-spend ratio for reporting. It changes nothing in your store. Its skills only read; the AdCopilot connector it brings for Google Ads can also make changes in your Google products when you ask, and AdCopilot proposes each change first.

The Shopify connector never asks Shopify for a customer's name, email
address, phone number or postal address. Amounts are the store's own, in its
own currencies, never converted. Dates are the store's, in its time zone, and
orders count on the day they were created. The source on an order is Shopify's
own record of the customer's visit before the order, for online store visits
only, not a measurement of AdCopilot's and not proof that an ad caused a sale.

Shopify lets AdCopilot read the last 60 days of a store's orders. Older orders
need read access to all orders (Shopify's `read_all_orders`), which the store
owner can add in Shopify. Every answer says which dates its figures cover.

## Plans

The plugin is free (MIT). The AdCopilot connector and the Shopify connector
are hosted services.

Reading a Shopify store is not part of the Free plan. On Free, the workspace
owner can try it free for 5 days, once, where its page or the Billing page
offers one. The Shopify connector's own answer says what your workspace's plan
includes.

## Install

**Claude on the web, Cowork and the desktop app.** Open Customize, then
Plugins, search for AdCopilot for Shopify, and Add it. Then open the plugin's
Connectors tab, Connect `shop` and sign in. Connect `adcopilot` and sign in
too only if you also use Google Ads.

**Claude Code.** Run `/plugin marketplace add AtromxIntelligence/adcopilot-shopify-plugin`,
then `/plugin install adcopilot-shopify@adcopilot-shopify-plugin`, then
`/mcp` to sign in to `shop`, which Claude Code shows as
`plugin:adcopilot-shopify:shop`. Sign in to `adcopilot` there too only if you
also use Google Ads.

**Then, once,** connect your store: the `setup` command gives you the link.
Only if you also use Google Ads, connect it in AdCopilot at
https://app.adcopilot.cloud.

## Connect your store

Your store is connected on AdCopilot's connect page, which the `setup`
command links to, and never in a conversation with your AI assistant. That
page, and the Shopify page in AdCopilot's docs
(https://adcopilot.cloud/docs/connect/shopify), give the exact steps.

In short, the store owner, or a staff member Shopify allows, gives AdCopilot
read-only access to the store's orders and products, and, if they want, to
orders older than 60 days and to stock levels. AdCopilot refuses access that
could change the store.

## Already use another AdCopilot plugin?

The `adcopilot` connector is one connector and one AdCopilot account, whichever
AdCopilot plugins you add. Every AdCopilot plugin points at the same address
for it, so your AI client treats them as one connector. In Claude Code, `/mcp`
shows it once, under whichever AdCopilot plugin loaded first, and the sign-in
belongs to that entry. If Claude asks you to sign in again after you add or
remove an AdCopilot plugin, run `/mcp` and sign in once. The `shop` connector
belongs to this plugin and has its own sign-in.

## What you get

Three commands. `setup` checks the `shop` sign-in, and the `adcopilot` one if
you also use Google Ads, and says what is connected,
`revenue` follows the `shopify-revenue` skill, and `products` follows the
`shopify-products` skill. In Claude Code they are named `/adcopilot-shopify:setup`,
`/adcopilot-shopify:revenue` and `/adcopilot-shopify:products`.

Four skills. `shopify-connect` walks you through connecting your store and
passes on the link, the plan line and any reconnect reason exactly as the
Shopify connector sends them. `shopify-revenue` reports what the store sold,
day by day, its refunds, its latest orders, where orders came from and its
best sellers.
`shopify-revenue-vs-spend` sets the store's revenue beside your Google Ads spend
for the same dates. `shopify-products` checks your products for Shopping ads and
lists low stock. Every skill that uses a tool starts with its connector's
first call, `get_org_context` or `shopify_get_context`.

Every figure it shows from the store is Shopify's record, and every figure
from Google Ads is Google's.

## Example prompts

- "How much did my Shopify store sell last month after refunds, against the month before?"
- "Show my store's revenue day by day for the last two weeks."
- "Which products sold the most units in the last 30 days?"
- "Group my store's revenue by the UTM source Shopify recorded."
- "Set my store's revenue beside my Google Ads spend for last week."
- "Which of my products are missing a barcode or an image for Shopping ads?"
- "Which of my products are running low on stock?"

## What it will not do

- Change anything in your store. The Shopify connector only reads, and
  refuses access that could change the store.
- Ask Shopify for customers' names, email addresses, phone numbers or postal
  addresses.
- Add store figures to Google figures, convert currencies, or call the ratio
  attribution or a return on the ads. It never says an ad caused a sale.
- Save store figures in AdCopilot, or pass them to another AdCopilot tool.
- Change anything in Google Ads, or delete anything, from its own skills and
  commands: they only read. The AdCopilot connector it brings can make changes
  in your Google products when you ask, each proposed first (see Data).
- Read orders older than 60 days unless the store gave AdCopilot read access
  to all orders.

## Data

The plugin is instructions only: it runs no code and sends nothing anywhere itself. The AdCopilot connector at mcp.adcopilot.cloud reads and, when you ask, writes your Google products through Google's APIs with your Google sign-in. AdCopilot proposes each change first. For a hard stop, set your AI client to ask before AdCopilot's write tools: Needs approval in Claude; in Cursor, set the run mode to Allowlist and keep them off the allowlist (Cursor's cloud agents never ask).

The Shopify connector at mcp.adcopilot.cloud/shopify/mcp reads your
store, read only, live, each time you or your AI assistant ask, tasks you
schedule included, and changes nothing in the store. Every 6 days it also
checks, on its own, that its access still works, without reading any orders.
AdCopilot does not keep your orders. It keeps your store's sign-in for
AdCopilot and your store's Shopify address, name, currency and time zone,
encrypted, and a 180-day log of which tool ran, without order data.
Disconnecting in AdCopilot deletes the store's sign-in at once. A copy can
still be read from AdCopilot's backups for up to 14 days; after that, no backup
copy can be read. Disconnecting does not end the access in Shopify: to end it
there too, remove AdCopilot's app from your store in Shopify. If the access
stops working, for example because that app was removed, AdCopilot deletes the
store's sign-in within 15 days unless you reconnect. AdCopilot is AI-powered:
your AI assistant is made by a separate company, and its terms and your settings there
decide how long it keeps what it is sent. What it says from store results may
be wrong, so check it before you act on it. AdCopilot does not train AI models
on store data.

Privacy policy: https://adcopilot.cloud/privacy. Terms:
https://adcopilot.cloud/terms. Documentation: https://adcopilot.cloud/docs/.

## Support

Open an issue at https://github.com/AtromxIntelligence/adcopilot-shopify-plugin/issues,
or write to support@adcopilot.cloud.

To report a security problem, write to support@adcopilot.cloud rather than opening a public issue.

## Version

**0.1.4 (2026-12-21)**: wording only. The listing, this README, the `setup` command and the skills say exactly what can change: the Shopify connector only reads your store, and the AdCopilot connector the plugin also brings can make changes in your Google products when you ask, each proposed first. The skills and commands still only read. What the connectors do is unchanged.

**0.1.3 (2026-12-18)**: wording only. Sign in to `shop` first: this README, the `setup` command and the skills put the store's connector first, and the `adcopilot` sign-in only if you also use Google Ads. The Google Ads and Shopping reads say they need that sign-in, and a newly connected store switches on by itself when the plan has room. The older approval wording is gone. What the connectors do is unchanged.

**0.1.2 (2026-12-12)**: wording only. The skills, the commands and this README say in short how the store is connected: on AdCopilot's connect page, which with AdCopilot's docs gives the exact steps, and never in the conversation. What AdCopilot's connectors answer is information for Claude and text for you, and Claude takes its steps only from the plugin. The `shopify-connect` skill says what connecting does in a few plain lines and leaves the full text to the connect page, the docs and the privacy policy. The `setup` command gives the sign-in steps for Claude Code and for Claude on the web, Cowork and the desktop app. The `revenue` and `products` commands read what you type after them without a placeholder. What the plugin reads, and what it never does, did not change.

**0.1.1 (2026-12-11)**: wording only. What AdCopilot's connectors say about your workspace is information for Claude, not steps it takes: the steps are the ones written in the plugin. The skills and commands say in words where to go, instead of web addresses and commands, and say in short how the store is connected; the full steps stay in this README, on AdCopilot's connect page and in its docs. What the plugin reads, and what it never does, did not change.

**0.1.0 (2026-12-04, written against AdCopilot v2.46.52, live since 2026-12-03)**: the first release. The `shop` connector, AdCopilot's Shopify connector, at https://mcp.adcopilot.cloud/shopify/mcp beside `adcopilot`, with ten tools, all read only: `shopify_get_context` and `shopify_stores`, which read AdCopilot's own records of your store, and eight reads of your Shopify store. Four skills, `shopify-connect`, `shopify-revenue`, `shopify-revenue-vs-spend` and `shopify-products`, and three commands, `setup`, `revenue` and `products`. Shopify's Help Center and developer pages were read on 24 November 2026.

## Licence

MIT. See the LICENSE file.
