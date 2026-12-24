# Report on the loyalty program

Guide for the `loveloyalty` MCP server: which analytics dataset answers which question, and how to
build a report. Reports only read; nothing here changes the store. The description of
`get_analytics` has the rules for ranges, rows and granularity and says what the figures count.

## Before the figures

`get_program_config` with `sections`
`["settings", "vipTierOptions", "membershipOptions", "referral"]` shows which parts of the program
are on (`isPointsProgramEnabled`, and `isEnabled` of each part), so that you report only on those.
`get_plan_and_usage` gives the name of the store for the title. Send both together with the first
analytics calls.

## Datasets by question

- Headline figures of the period: `overview` (its number of paid members and their share of all
  customers are as of today, not of the range)
- Revenue, orders and order value of customers after their first redemption: `revenue_orders_aov`;
  of all returning customers: `returning_customer_revenue`; lifetime value of customers with and
  without a redemption: `customer_ltv`
- How many members: `member_counts` (active and net new loyalty members per period, not a total)
- Points earned, redeemed, expired: `points_earned_redeemed_expired`
- What the rewards cost the store: `loyalty_discount_value`
- Which rules and rewards are used: `earn_and_redeem_by_rule`
- VIP tiers: `vip_active_members`, `vip_new_members`, `vip_revenue`, `vip_orders`, `vip_aov`,
  `vip_ltv`, `vip_points_earned`, `vip_points_redeemed`, `vip_earn_by_rule`, `vip_redeem_by_rule`
- Paid memberships: `membership_sales`, `membership_active_members`, `membership_new_members`,
  `membership_churn`, `membership_ltv`, `member_generated_revenue`,
  `membership_pos_sales_by_staff`, `membership_pos_sales_by_location`
- Referrals: `referral_funnel`, `referral_revenue`, `referred_customers`

## A monthly report

1. Fix the two ranges: the month (first to last day) and the month before, for comparison.
2. Send in one step: `get_plan_and_usage`, `get_program_config` (the sections above) and `overview`
   for each of the two ranges.
3. Send in one step, over one range from the first day of the month before to the last day of the
   month, with `granularity: "monthly"`, which gives one row per month: `revenue_orders_aov`,
   `points_earned_redeemed_expired`, `member_counts`, `loyalty_discount_value`, and for each part
   that is on: VIP tiers (`vip_active_members`, `vip_revenue`), memberships (`membership_sales`,
   `membership_active_members`, `membership_churn`). In the same step, once per month, the tables
   that have no rows per month: `earn_and_redeem_by_rule`, and `referral_funnel` if referrals are
   on.
4. Use `granularity: "daily"` only when the merchant asks how the month went day by day.
5. Work out the changes against the month before yourself, and give both numbers with every change.
6. Write the report: the store and the range, three to five headline findings, then one short
   section per part, then what could not be read.

For a year, use one range of up to 366 days with `granularity: "monthly"`. For more than a year, call
once per year.

## Presenting figures

- Give the range and the currency with every figure, and say that days are UTC days if the
  merchant's time zone is far from UTC. Do not invent or estimate a missing figure.
- Do not add up revenue figures of different datasets: they can count the same order.
- Add up the rows of a time series yourself only where a sum is meaningful, as for revenue, orders
  and points. A number of members is a state, not something to add up over days.
- `new_members` of `overview` counts new entries in the member list and can differ from
  `net_new_member_count` of `member_counts`, which also counts customers who join again and
  subtracts those who opted out. A monthly report shows both numbers.
- For one customer's figures use `get_customer` and `list_customer_activity`, not analytics.
