---
name: loveloyalty
description: Manage a Shopify store's Love Loyalty program through the loveloyalty MCP server - loyalty points and earn rules, rewards and discount codes, VIP tiers, paid memberships, referrals, customer balances, storefront loyalty texts and translations, the wallet pass, integrations and loyalty analytics. Use when the merchant asks about their loyalty program or about a customer's points, rewards, tier or membership, and the store runs Love Loyalty. Examples - "why did this order earn no points", "give this customer 200 points", "add a Gold tier", "translate the rewards widget to French", "how did the program do last month". Not for other loyalty apps, and not for Shopify work that does not involve the loyalty program.
---

# Love Loyalty

Love Loyalty is a loyalty app for Shopify stores. The `loveloyalty` MCP server reads and changes the
program of the one store the merchant connected. Its instructions and tool descriptions say how the
tools work, when to ask the merchant and how to send changes. This skill adds which action fits
which job and the order of work.

## Pick the guide

A plain look at what is set up needs no guide: call `get_program_config` with the `sections` you
need, and `get_integrations` through `run_read_action` for the integrations. For everything else
read the one guide that fits before you call a tool; a request that spans two jobs reads both. The
paths are relative to this file.

- **Set up or change the program** (earn rules, rewards, VIP tiers and benefits, paid memberships,
  referral, customer segments, Love Links, bonus campaigns, integrations, switching a part on or
  off): [references/program-setup.md](references/program-setup.md)
- **Help one customer** (look them up, explain the points of an order, correct a balance, give or
  remove a reward, change a tier or membership, opt in, export customers):
  [references/customer-care.md](references/customer-care.md)
- **See figures** (revenue, points, members, tiers, memberships, referrals, a monthly or yearly
  report): [references/reporting.md](references/reporting.md)
- **Change what customers read and see** (storefront texts, a second language, translated names,
  colours and custom CSS, the loyalty page, the wallet pass):
  [references/storefront-texts.md](references/storefront-texts.md)
- **Know how something works or where it is in the admin:**
  [references/help.md](references/help.md)

## Rules for every job

1. The guides name the actions, so skip `find_actions`. Read `get_action` (its input is `action`)
   before the first use of an action that writes; an action that only reads runs directly with the
   inputs the guide gives. `get_program_config` always needs `sections`, for example
   `["earnRules", "redeemRules"]`; several fit in one call.
2. Name the store to the merchant before the first change of a session; `get_plan_and_usage`
   returns its name and domain.
3. Everything that `run_destructive_action` runs (a delete, a cancellation, a disconnect, switching
   a part of the program on or off) needs a clear yes from the merchant first, also when they named
   the item: tell them the consequence and wait.
4. Never ask for an API key or a token. Integrations are connected by the merchant in the admin.
