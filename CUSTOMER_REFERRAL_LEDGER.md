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
- **$1,000 per referrer per calendar year.** Past that, no more credit this year —
  invite them to the partner program instead.
- **Issued credit does not expire.** It sits on the account until it is spent.
  California treats expiration dates on gift certificates as generally unlawful
  (Civil Code §1749.5) and the federal CARD Act sets a five-year floor. There are
  narrow carve-outs for promotional credit given away rather than sold, but we are
  not relying on them.
- **Single level.** The person they refer referring someone else earns nothing extra.
- Refunds reduce the referred customer's spend, so they can delay the *next* $100
  step. Credit already granted is never clawed back.

## Table A — Referrals

| Referrer | Referred customer | Referred on | Window ends | Notes |
|---|---|---|---|---|
| Aleyna Doche | Ainoah Feller-Braga | 2026-11-27 | 2027-11-27 | Named at signup ("Friend"). Aleyna has her own active partner attribution, which applies to **her** orders, not Ainoah's, so there is no double-pay here. |

Kelly Morris named **Shannon Plunk** at signup on the same day, but Shannon is an
active partner (code `SP`, flat 35%). That is a partner referral, so Kelly was
attributed to Shannon's partner account instead and **no store credit is owed**. See
the trap below.

## Table B — Credit granted

`Increments to date` is the count of $100 steps already paid for that referred
customer. It is the number that prevents double-paying, so it must be recorded on
every grant.

| Date | Referrer | Referred customer | Spend recognized | Increments to date | Credit granted | Referrer YTD |
|---|---|---|---|---|---|---|
| 2026-11-30 | Aleyna Doche | Ainoah Feller-Braga | $115.50 | 1 | $20.00 | $20.00 |

Issued by Brandon in the Shopify admin. Spend recognized is order #1433's product
subtotal, all cash: no store credit applied and no refunds. The next $20 to Aleyna
needs Ainoah's cumulative spend to pass $200, not another $100 on top of a reset.

## Recording a referral

A referral reaches us two ways, and both end in a row in Table A with the date and
the window end 12 months out.

1. **The referred customer names their referrer when they sign up** at
   membership.everformlife.com. The signup form has a field for it, so this is the
   path that catches referrals without anyone having to remember. Check that field
   on new signups and copy what it says into Table A.
2. **The referrer tells us** they sent someone, and we tag that customer to them.

Nothing else records it. A referral that arrives by neither path is lost, so the
signup field is worth watching: it is the only one that works while nobody is
thinking about the program.

## Running a payout round

Ask me to run one. For each row in Table A I will:

1. Pull the referred customer's Shopify orders since the referred-on date and total
   `currentSubtotalPriceSet` — which already nets out refunds and edits.
2. Subtract anything settled with store credit (`orders.store_credit_applied` in
   Supabase, keyed by Shopify order id).
3. Compute `floor(spend / 100)` and subtract `Increments to date` from Table B.
4. Check the referrer's YTD against the $1,000 cap.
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

**Check whether the REFERRER is a partner, not just the referred customer.** This is
a different check from the one above and it is the one that actually fired first. A
named referrer who is in `partners` is making a partner referral: attribute the
customer to that partner in `referrals` and let commission flow, and pay no store
credit. Paying both is the double-dip, and at flat 35% the partner commission is
worth far more than $20 per $100 anyway, so getting it wrong shortchanges them.

Matching on name is unreliable because the signup field is free text. Known traps in
the data today: "Dr Mike", "Dr. Mike", "Dr Mike VanDershelden" and "Michael
VanDerschelden" are all **HB Chiropractic** (code `RW26`, flat 35%, *perpetual*
attribution). "Redwolf", "Red Wolf" and bare "Matt" are **Red Wolf**
(matt@redwolfcrossfit.com). "Tim Phil" and "Tim Philibosian" are **Xplora** (`XP26`).
Cross-reference `partners` by email, not by the name as typed.

**The cap is a cap, not a deferral.** If someone earns $1,020 and the cap pays
$1,000, `Increments to date` still advances by all 51 steps. Record 51. Writing 50
quietly turns the cap into a delay and pays the forfeited $20 out next January.

## The public page

Terms are published at `/pages/refer-a-friend` (Shopify page 163935289594), live
since **2026-11-24**, linked from both the main menu and the footer. That date is the
program start: nothing before it earns credit. It is also what customers have been
promised, so **if a rule above changes, change that page too.**
The page states the rate, the 12-month earning window, that credit never expires,
the $1,000 annual cap, both ways a referral gets recorded, and that we can only
credit referrals we know about.

Because credit never expires, **Table B is also the liability register.** Granted
minus spent is money owed in product with no end date, and nothing else tracks it.

The page deliberately promises **no notification**. It says credit is added to the
account as it is earned, nothing more, so there is no per-order message to send.

## The cap, sized against real data

Measured against the 78 customers who would have qualified historically, a $1,000
cap binds **one** of them. Cameron at $1,220 of modelled earnings forfeits $220.
Shannon Brady at $980 is no longer capped at all.

So the cap is a backstop against a runaway referrer, not a cost-control lever: it
gives up roughly $980 of the $1,200 a $500 cap would have saved. That is the trade
accepted deliberately, to keep the program from feeling stingy.

It also means the partner-program handoff is now rare, so don't rely on the cap to
recruit partners. Invite good referrers before they hit it. The page says $1,000,
so raising it later is easy and lowering it is not.
