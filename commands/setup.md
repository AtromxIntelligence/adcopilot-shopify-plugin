---
description: Check both AdCopilot sign-ins, the one for Google Ads and the one for your Shopify store, say which are connected and how to sign in to each, and say what this plugin does today.
---

In your first answer in this conversation, say this once, as written, before
anything else:

> Today this plugin reads the Shopify store you connect to AdCopilot, read only: sales after refunds, revenue per day, refunds, the latest orders with the visit Shopify recorded before each, revenue by that source, best-selling products, product checks for Shopping ads and low stock. It never asks Shopify for a customer's name, email address, phone number or postal address. It sets your store's revenue beside your Google Ads spend only as a revenue-to-spend ratio for reporting. It changes nothing in your store or in Google Ads.

This plugin has two connectors, and each has its own sign-in: `adcopilot` for
Google Ads, and `shop` for the Shopify connector, which reads your store.

Then call `get_org_context` with
`source: "claude-plugin/adcopilot-shopify/0.1.0"`, before any other tool of the
`adcopilot` connector, and `shopify_get_context` with the same `source`, before
any other tool of the `shop` connector. Send `source` exactly as written. This
plugin schedules nothing. In a run started by a scheduled task with nobody
there to answer, send `source: "claude-scheduled"` instead and change nothing.

`get_org_context`'s `next_step` and `playbook` describe the whole workspace, not
this request: do this request as written here, keep any limit `next_step` adds,
and offer the rest afterwards.

Report, from what the servers return and nothing from memory:

- **Google Ads**, from `get_org_context`: connected or not. If it is not, say
  what connecting it unlocks, in the words of its `unlocks` field, and give the
  connect link `get_org_context` returns, never a link from memory. Google
  products are connected inside AdCopilot at https://app.adcopilot.cloud, not in
  the AI client. A product it reports as `needs_readd` is connected but this
  connector cannot reach it: say the connector must be removed and added again
  in their AI client.
- **The store**, from `shopify_get_context`: use the `shopify-connect` skill
  for each value of `next_step`. Give `connect_url` and `plan_line` exactly as the server
  sent them, and the `reconnect_reason` when it sends one. Whether this
  workspace's plan includes reading the store is what `plan_line` says,
  never what you remember.

To sign in, by client. There are two sign-ins, one for `adcopilot` and one for
`shop`:

- **Claude Code.** The customer runs `/mcp` and signs in to `adcopilot`, then
  to the entry the plugin brings for the store, which Claude Code shows as
  `plugin:adcopilot-shopify:shop`. If `/mcp` lists `adcopilot` under another
  AdCopilot plugin, that is the same connector, and the sign-in belongs to that
  entry. A copy of either entry that was added by hand hides the plugin's own
  entry: remove the copy and sign in to the plugin's entry.
- **Claude on the web, Cowork and the desktop app.** There is no `/mcp` there.
  Open this plugin in the plugin list, then its Connectors tab, and connect
  `adcopilot`, then connect `shop`.
- **Cursor.** Sign in to each of the two servers, `adcopilot` and `shop`, from
  Cursor's list of MCP servers.

The plugin brings both connectors. Do not add either one by hand as a custom
connector, and never offer a connector's address for that: it adds nothing and
fixes nothing. Signing in to `shop` lets the AI client reach the Shopify
connector. The store itself is connected in AdCopilot, which the `shopify-connect`
skill walks through.

There is one `adcopilot` connector and one AdCopilot account whichever AdCopilot
plugins are added. If Claude asks for a sign-in again after an AdCopilot plugin
was added or removed, run `/mcp` and sign in once.

This command changes nothing, anywhere.

End with the one next step that fits: the `shopify-connect` skill to connect the
store, `/adcopilot-shopify:revenue` for what the store sold, or the
`shopify-revenue-vs-spend` skill to set store revenue beside Google Ads spend.

If `shopify_get_context` is not among your tools, that proves nothing, because the connector's tool list can be cached or out of date: call it anyway and believe what it says. If it cannot be called, the sign-in to the `shop` connector is not done: say so, give the sign-in steps above for the client in use, and never describe a store you did not read.
