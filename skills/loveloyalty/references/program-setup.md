# Set up or change the loyalty program

Guide for the `loveloyalty` MCP server: which actions change the program, and in which order. The
inputs and side effects of each action are in `get_action`; read it before the first use.

## Before any change

1. `get_plan_and_usage`: name the store to the merchant and note `features`. VIP tiers need
   `vip-tiers`, memberships `paid-memberships` (also to switch them off), bonus campaigns
   `bonus-campaigns`, switching customer segments on `segmentation`, opt-in `opt-in`, auto-redeem
   `auto-redeem`. Only the merchant can change the plan, on the Pricing page of the app.
2. `get_program_config` with the `sections` you will touch, for the ids and current values. Where
   an item of the wanted type exists already, change it by `id` rather than adding a second one.

## Set up a points program from nothing

1. Agree with the merchant on: the name of the points, how many points an order earns, the other
   ways to earn (sign-up, birthday, reviews, newsletter, social follows), the rewards and what they
   cost, whether points expire, and who is excluded. Work out the return for them: 1 point per unit
   spent and 100 points for 5 off is 5 percent back.
2. `update_points_settings`: the name of the points, the expiry, the excluded tags, the maximum
   balance.
3. `save_earn_rule` once per rule and `save_redeem_rule` once per reward. A list holds one rule per
   type, except "Visit a link", "Custom earning rule" and "Leave a review". A "Custom earning rule"
   has no points of its own: the points go as text into `pointsPerActionDescription`, and a Shopify
   Flow of the merchant has to award them. For a free product, find the variant ids with
   `search_shop_resources` (`resource: "products"`).
4. `reorder_program_items` if the merchant cares about the order customers see.
5. Last: `set_program_enabled` with `program: "points"`. Customers earn from then on, so confirm it
   separately.
6. Tell the merchant what is left for them: the loyalty widgets are added in Shopify's theme
   editor, which this server cannot do. The storefront guide covers texts and the loyalty page.

## VIP tiers

1. `update_vip_settings`: what moves customers up (points, amount spent or custom) and when
   progress expires.
2. `save_vip_tier`, lowest tier first and one at a time; `level: null` adds a new highest tier. A
   tier has no id: it is named by its level and current name, and levels shift when a tier is
   deleted, so read `vipTiers` again after a delete.
3. `save_benefit` for each benefit, with `holder: { vip_tier_level, vip_tier_name }`. The benefits
   of one tier can go together.
4. `set_program_enabled` with `program: "vip_tiers"`.

Before `delete_vip_tier`, count the customers in that tier and above with `search_customers`
(`vip_tier_level`): they are not moved. Tell the merchant, and offer to move them first with
`set_customer_vip_tier`.

## Paid memberships

1. The membership is sold as a product variant of the store: find it with `search_shop_resources`
   (`resource: "products"`), or ask the merchant to create the product first.
2. `save_membership`, then `save_benefit` with `holder: { membership_id }` for each benefit.
3. `update_membership_settings` for when a cancelled membership ends and how the automatic discount
   combines.
4. `set_program_enabled` with `program: "memberships"`.

Before `delete_membership`, find the members with `search_customers` (`members_only`): they are not
cancelled and keep being charged. Tell the merchant, and cancel them first with
`cancel_customer_membership` if the charges should stop.

## Other parts

- **Referral:** `update_referral_settings` for the two rewards (`refereeReward` for the friend,
  `referrerReward` for the referring customer), then `set_program_enabled` with
  `program: "referrals"`.
- **Customer segments** (own rules per customer tag): switch them on with
  `update_integration_settings` (`integration: "shopify-b2b"`,
  `settings: { isSegmentationEnabled: true }`), then `save_customer_segment`. A new segment has no
  earn rules and no rewards: add them with its `segment_id` before customers get the tag.
- **Love Links** (a shared link that gives points once per customer): `save_love_link`. Its reply
  holds the address to share.
- **Bonus campaigns** (a points multiplier for a period): `save_bonus_campaign`. The two times need
  a time zone: ask for the merchant's, and say both times back to them.
- **Integrations:** `get_integrations` lists what is connected and, with `integration`, the
  settings of one; `update_integration_settings` changes them. Connecting is done by the merchant,
  on the page that `get_integration_connect_link` returns. Own amounts per currency are the
  integration `shopify-markets`; removing a currency is `remove_markets_currency`.
