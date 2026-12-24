# Help one customer

Guide for the `loveloyalty` MCP server: which tool or action answers which customer request. The
inputs and side effects of each action are in `get_action`; read it before the first use.

## Find the customer

`search_customers` with part of the name or the email address gives the `customerId`, and
`get_customer` the whole loyalty status, with `isExcluded` and `programTags`. With every change, say
the customer's name and email address to the merchant, so that a change to the wrong person is
noticed.

## "Why did this order earn these points?"

1. `explain_order_points` with the order name as the merchant sees it, for example `#1001`. Its
   description says what each `outcome` means.
2. For a zero or nothing, look for the likely cause in `order` and `today`: the customer is
   excluded, the points program is off, the order carries an excluded tag, the order is not paid or
   fulfilled yet, the order has no customer, or the customer is at the maximum balance.
3. Keep fact and likely cause apart when you answer: only `recorded` is fact about this order.
4. To make up for missing points, use `adjust_customer_points` with a reason such as "Points for
   order 1001".

## Which action

- Add or deduct points by hand: `adjust_customer_points`
- Turn the customer's points into a reward: `redeem_customer_points`
- Give a discount code without spending points: `issue_customer_reward`
- Take a reward back, with or without returning the points: `remove_customer_reward`
- Give store credit: `award_customer_store_credit`
- Give the points of a rule the customer missed: `award_earn_rule_points`
- Count a referral or a Love Link the customer missed: `claim_referral_for_customer`,
  `claim_love_link_for_customer`
- Put a reward on the next Recharge subscription charge: `apply_reward_to_recharge`
- Move the customer to another VIP tier: `set_customer_vip_tier`
- Give a membership without billing, or end one: `grant_customer_membership`,
  `cancel_customer_membership`
- Opt the customer in or out: `set_customer_opt_in`
- Set the birthday or the currency, reset the referral count: `update_customer_profile`
- Exclude the customer, or put them into a customer segment: `set_customer_program_tags`
- Get the link that adds the customer's pass to Google Wallet: `get_customer_wallet_pass_link`

Rule and reward ids come from `get_program_config` (`sections` `earnRules` and `redeemRules`). A
customer in a customer segment has that segment's lists: read them with the `segmentId` of
`get_customer` as `segment_id`.

The customer sees the reason of a point adjustment in their history, so agree on it with the
merchant. Store credit, the benefits of a tier upgrade and a cancelled membership cannot be taken
back: say exactly what will happen and wait for a clear yes. Some refusals are worded for the
customer ("you have already claimed this reward"); put them in your own words for the merchant.

## Export customers

`start_customer_export`, only when the merchant asks for a file, then `get_customer_export` until
`status` is `completed`. It takes some minutes, so wait between reads. You may download the file to
disk for the merchant with a shell command. Do not read it, open it or show any of its contents, and
do not pass the link on: it holds customers' personal data.
