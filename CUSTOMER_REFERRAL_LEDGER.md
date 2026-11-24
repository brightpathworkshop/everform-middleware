# Customer Referral Ledger (manual)

The customer referral program runs by hand. There is no UI, no tables, no code.
**This file is the record of truth.** Nothing else in the system knows a customer
referral happened — not Shopify, not Supabase, not the portal.

Design and reasoning live in `CUSTOMER_REFERRAL_PROGRAM.md`. That spec is deferred,
not cancelled; this file is how the program operates until it is built.

## The rules, short

- **$20 store credit per $100** of qualifying spend by a referred customer.
- Spend is **cumulative per referred customer**, not per order. Four $50 orders earn
  the same as one $200 order.
- Qualifying spend = **product subtotal, cash only**. Shipping and tax never count.
  Anything the referred customer settled with their own store credit never counts.
- **12-month window** from the referred-on date. Spend after it stops counting.
- **$500 per referrer per calendar year.** Past that, no more credit this year —
  invite them to the partner program instead.
- **Issued credit expires 12 months from the day it is granted.** Record the grant
  date in Table B so the expiry is derivable.
- **Single level.** The person they refer referring someone else earns nothing extra.
- Refunds reduce the referred customer's spend, so they can delay the *next* $100
  step. Credit already granted is never clawed back.

## Table A — Referrals

| Referrer | Referred customer | Referred on | Window ends | Notes |
|---|---|---|---|---|
| _(none yet)_ | | | | |

## Table B — Credit granted

`Increments to date` is the count of $100 steps already paid for that referred
customer. It is the number that prevents double-paying, so it must be recorded on
every grant.

| Date | Referrer | Referred customer | Spend recognized | Increments to date | Credit granted | Referrer YTD |
|---|---|---|---|---|---|---|
| _(none yet)_ | | | | | | |

## Recording a referral

The only ongoing manual step. When a customer says someone sent them — at the text,
the invoice, or the pickup — add a row to Table A with today's date and the window
end 12 months out. That is it.

If nobody says anything, there is no referral. There is no code to look up and no
link to attribute, so an unasked referral is simply lost. Asking is the whole
acquisition mechanism here.

## Running a payout round

Ask me to run one. For each row in Table A I will:

1. Pull the referred customer's Shopify orders since the referred-on date and total
   `currentSubtotalPriceSet` — which already nets out refunds and edits.
2. Subtract anything settled with store credit (`orders.store_credit_applied` in
   Supabase, keyed by Shopify order id).
3. Compute `floor(spend / 100)` and subtract `Increments to date` from Table B.
4. Check the referrer's YTD against the $500 cap.
5. **Check the referred customer against the partner program** — see below.

I will hand back a list of who is owed what. You issue the credit in the Shopify
admin on the customer's record and then add the rows to Table B. I cannot issue
store credit; the middleware's Shopify token has no `write_store_credit` scope, and
in manual mode it does not need one.

## Two traps

**Double-paying with the partner program.** 79 customers currently have an active
partner attribution in `referrals`. If one of them is also recorded here, a single
order pays a partner commission *and* customer referral credit. The referred
customer should be attributed to one program or the other, never both. I check this
on every payout round by matching `referrals.shopify_customer_id` — though 12 of the
115 referral rows have no Shopify id and only match on email, so a near-miss there
is worth a second look.

**The cap is a cap, not a deferral.** If someone earns $520 and the cap pays $500,
`Increments to date` still advances by all 5 steps. Record it as 5. Writing 4 quietly
turns the cap into a delay and pays the forfeited $20 out next January.

## The public page

Terms are published at `/pages/refer-a-friend` (Shopify page 163935289594), which is
what customers have been promised. **If a rule above changes, change that page too.**
The page states the rate, the 12-month earning window, the 12-month credit expiry,
the $500 annual cap, and that referrals are only credited when the referred customer
says who sent them.

The page also promises "we'll text you when credit lands on your account." That is a
manual commitment with nothing behind it but this file.

## Still undecided

- **Is $500 the right cap?** On the spec's worked example it forfeits $720 of $1,220
  on a single heavy referrer. $750 would not. The published page says $500, so
  raising it is easy and lowering it is not.
