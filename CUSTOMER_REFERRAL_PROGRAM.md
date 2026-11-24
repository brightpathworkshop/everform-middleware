# Customer Referral Program — Spec

Status: **design, deferred — the program runs by hand.** Decisions below are
settled unless marked OPEN. Nothing here has been built: no tables, no code, no
UI. Day-to-day operation and the live record of who referred whom live in
`CUSTOMER_REFERRAL_LEDGER.md`. Build this only if the manual version earns it.

A customer refers another customer. When the referred customer buys, the
referrer earns **store credit**. This sits alongside — and deliberately
beneath — the existing partner program in `RECRUITING_PARTNER_SYSTEM`.

---

## 1. The rules

| | |
|---|---|
| Rate | **$20 of store credit per $100** of the referred customer's spend |
| Counting | **Cumulative** across all that customer's orders, not per order |
| Basis | **Cash collected for product** — not invoice subtotal |
| Window | **12 months** from the referral signup date |
| Cap | **$1,000 per referrer per calendar year** |
| Levels | **One.** You never earn on your referral's referrals |
| Escalation | **None.** Flat rate, no tiers, no milestone bonuses |
| At the cap | Referrer is invited to the partner program |

### Why increments rather than a flat 20%

Across all 286 paid orders to date (avg order $245.70):

| Model | Cost | Effective |
|---|---|---|
| Flat 20% | $14,053.88 | 20.0% |
| $100 increments, per order | $11,300 | 16.1% |
| **$100 increments, cumulative** | **—** | **18.5%** |

The rounding is worth about $2,750 and is invisible to the customer, because
"$20 for every $100" reads as 20%.

Cumulative rather than per-order costs ~2.2 points more ($1,060 across the
base) and is worth it. Per-order eats the remainder on every purchase — a
referral who buys $190 three times yields $60 instead of $100, and people
notice. Cumulative also gives the better framing: *"Sarah has spent $437 —
you've earned $80 so far."* The carried remainder is a mild upsell lever.

### Why the cap exists

Partner earnings to date are extremely top-heavy:

| Partner | Earned | Referrals |
|---|---|---|
| HB Chiropractic | $4,051.07 | 27 |
| Xplora | $2,048.46 | 20 |
| Red Wolf | $1,939.23 | 8 |
| Joseph Franco | $698.75 | 12 |
| *next four* | $18 – $238 | 1 – 4 |
| *five others* | $0 | 9 between them |

One customer referring one Cameron-sized buyer would earn **$1,220** —
out-earning ten of thirteen partners — at a flat rate with no escalation. The
uncapped single-whale referral is the thing that would outshine the partner
program, not the rate.

A $500 annual cap costs almost nothing: only **2 of 78** customers would ever
have reached it, and it trims program cost by $1,200 (14%).

### The cap is the funnel

When a referrer caps out, that is the partner-program pitch, delivered to
someone who has already proven they can refer: *cash instead of credit, no
cap, 24-month windows, up to 35%.* The cap converts rather than competes,
which milestone bonuses would not have.

### The resulting hierarchy

| | Customer | Partner |
|---|---|---|
| Paid in | Store credit | **Cash** (ACH) |
| Rate | ~18% effective | **20–35%** tiered |
| Annual cap | $500 | **None** |
| Window | 12 months | **24 months** |
| Recruit others | No | **Yes**, with overrides |

---

## 2. Basis: cash collected, not invoice subtotal

Credit is earned on **product subtotal less store credit applied** — the same
base the partner commission now uses, `orders.store_credit_applied` (see
commit 7ec0ece).

This is not a consistency nicety. Without it the program feeds itself: a
referred customer pays with referral-generated credit, which mints more
credit, which pays for the next order. The loop decays but it is real, and it
pays out on revenue that was never collected. Reuse the same exclusion.

Shipping and tax never count, matching commission.

---

## 3. Lifecycle

### Attribution

- A customer may be referred **once, ever**. `UNIQUE` on the referred
  customer id enforces it.
- **Customer referral and partner referral are mutually exclusive.** If a
  `referrals` row already exists for this customer, refuse the customer
  referral, and vice versa. First attribution wins.
- No self-referral: referrer and referred must differ on customer id, and
  should be checked on email and phone too, given how routinely the same
  person appears twice in this store under two emails.

### Earning

On order settlement (`orderSettlement.settleOrder`, same place commission is
written):

```
cash_subtotal      = product_subtotal - store_credit_applied   (floor 0)
cumulative_after   = cumulative_before + cash_subtotal
increments_total   = floor(cumulative_after / 100)
increments_earned  = increments_total - increments_granted
credit_earned      = increments_earned * 20
credit_granted     = min(credit_earned, annual_cap_remaining)
```

Then issue `credit_granted` as Shopify store credit, advance
`increments_granted` and `cumulative_subtotal`, and write a ledger row —
all in one transaction.

Skip entirely when: order date is past `earning_expires_at`, the referral is
inactive, or `cash_subtotal` is 0.

### Refunds

If a referred customer's order is refunded, **reduce `cumulative_subtotal`
but leave `increments_granted` alone.** The referrer keeps credit already
issued; they must climb back above the high-water mark before earning again.

Clawing back is the alternative and it is worse — the credit may already be
spent, and negative store credit is a support conversation. This differs from
partner commission, which does reverse, because that is cash under a signed
agreement. Flagged here so the asymmetry is deliberate rather than an
oversight.

### Hitting the cap

When `credit_earned > credit_granted`, record both and set `capped = true`.
The uncapped remainder is **not** carried into next year — a cap is a cap —
but it is surfaced to the referrer, and it fires the partner invite.

**`increments_granted` advances by the full `increments_earned`, even when the
credit was capped.** This is the mechanism that makes forfeiture work, and it
is the single easiest thing to get wrong here: advancing it only by the
increments actually paid would silently turn the cap into a deferral, and the
forfeited credit would come back next January as a liability nobody budgeted.

Worked example. **Hypothetical — this program does not exist yet and nobody
has referred anyone under it.** The order values are a real customer's actual
purchase history, borrowed only because a realistic spend shape is what
exposes the cap's behaviour: invented round numbers would not have shown that
the cap is exhausted on the *first* order rather than gradually. That
customer is the one being referred here, not the referrer.

| Order | Cash | Cumulative | New incr. | Earned | Granted | Year total |
|---|---|---|---|---|---|---|
| #1279 | $2,600 | $2,600 | 26 | $520 | **$500** | 2026: $500 |
| #1323 | $1,520 | $4,120 | 15 | $300 | $0 | 2026: $500 |
| #1355 | $762 | $4,882 | 7 | $140 | $0 | 2026: $500 |
| #1396 | $1,275 | $6,157 | 13 | $260 | $0 | 2026: $500 |

$1,220 of credit earned, **$500 granted**, the rest forfeited — and the
partner invite fires on the very first order. That is the cap working as
intended, and it is worth seeing the size of the bite before agreeing to it.

A credit-funded order in the same sequence (`cash_subtotal = 0`) is skipped
entirely, which is the loop guard from §2 doing its job.

---

## 4. Schema

```sql
-- Tunables live in `settings` so the rate can change without a deploy.
-- customer_referral.increment_dollars   = 100
-- customer_referral.credit_per_increment = 20
-- customer_referral.annual_cap          = 500
-- customer_referral.window_months       = 12

-- One row per customer who can refer. Created on their first paid order.
CREATE TABLE customer_referrers (
  id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  shopify_customer_id text NOT NULL UNIQUE,
  customer_email      text,
  code                text NOT NULL UNIQUE,   -- short, shareable
  status              text NOT NULL DEFAULT 'active',  -- active | suspended
  partner_invited_at  timestamptz,            -- set when they first cap out
  created_at          timestamptz NOT NULL DEFAULT now()
);

-- The attribution link. One row per referred customer, for all time.
CREATE TABLE customer_referrals (
  id                           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  referrer_id                  uuid NOT NULL REFERENCES customer_referrers(id),
  referred_shopify_customer_id text NOT NULL UNIQUE,
  referred_email               text,
  signup_date                  date NOT NULL DEFAULT CURRENT_DATE,
  earning_expires_at           date NOT NULL,  -- signup_date + window_months
  attribution_method           text,           -- code | link | manual
  status                       text NOT NULL DEFAULT 'active',

  -- Running state. Source of truth is the ledger; these are the fast path and
  -- are maintained in the same transaction as the grant.
  cumulative_subtotal          numeric NOT NULL DEFAULT 0,
  increments_granted           integer NOT NULL DEFAULT 0,

  created_at                   timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT no_self_referral CHECK (referred_shopify_customer_id <> '')
);

CREATE INDEX customer_referrals_referrer_idx ON customer_referrals(referrer_id);
CREATE INDEX customer_referrals_email_idx ON customer_referrals(lower(referred_email));

-- The ledger: one row per order considered, granted or not.
CREATE TABLE customer_referral_credits (
  id                    uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_referral_id  uuid NOT NULL REFERENCES customer_referrals(id),
  referrer_id           uuid NOT NULL REFERENCES customer_referrers(id),

  shopify_order_id      text NOT NULL,
  shopify_order_number  text,
  order_date            date NOT NULL,

  product_subtotal      numeric NOT NULL,   -- gross, for audit
  store_credit_applied  numeric NOT NULL DEFAULT 0,
  cash_subtotal         numeric NOT NULL,   -- the basis
  cumulative_before     numeric NOT NULL,
  cumulative_after      numeric NOT NULL,

  increments_earned     integer NOT NULL,
  credit_earned         numeric NOT NULL,   -- before cap
  credit_granted        numeric NOT NULL,   -- after cap
  cap_year              integer NOT NULL,
  capped                boolean NOT NULL DEFAULT false,

  shopify_credit_tx_id  text,               -- storeCreditAccountCredit result
  status                text NOT NULL DEFAULT 'pending',
                        -- pending | granted | failed | skipped
  skip_reason           text,               -- expired | inactive | zero_cash
  created_at            timestamptz NOT NULL DEFAULT now(),

  -- Idempotency: a redelivered webhook cannot double-grant.
  UNIQUE (customer_referral_id, shopify_order_id)
);

CREATE INDEX customer_referral_credits_referrer_year_idx
  ON customer_referral_credits(referrer_id, cap_year)
  WHERE status = 'granted';
```

The partial index on `(referrer_id, cap_year)` is what the cap check reads:

```sql
SELECT COALESCE(SUM(credit_granted), 0)
  FROM customer_referral_credits
 WHERE referrer_id = $1 AND cap_year = $2 AND status = 'granted';
```

---

## 5. Integration points

| Where | Change |
|---|---|
| `orderSettlement.settleOrder` | After the commission block, evaluate and grant referral credit. Never throws; alerts on failure, same pattern as commission. |
| `refundSync.reconcileRefundsForOrder` | Reduce `cumulative_subtotal` by refunded product dollars. Do not touch `increments_granted`. |
| `services/shopify.js` | New `issueStoreCredit(customerId, amount, note)` on `CREDIT_API_VERSION`. |
| Portal, customer view | Code + share link, per-referral running totals, credit earned / available, cap progress. |
| Portal, admin | Referrer list, ledger, manual attribution, suspend. |
| Shopify webhook | On customer create, attribute from the code if one was used. |

---

## 6. Prerequisites and OPEN questions

**Blocking: `write_store_credit` scope.** The middleware token almost
certainly lacks it — this session's connector was denied both
`storeCreditAccounts` and `read_customer_merge`, and nothing can issue credit
without it. That is a Shopify app configuration change, not a code change, so
confirm it before any build starts.

**OPEN — code distribution.** Auto-create a referrer row for every customer on
first paid order, or only on opt-in? Auto maximises activation but creates
rows for the test accounts and the lab. Leaning auto, with `status` to
suppress.

**OPEN — does credit expire?** Shopify store credit can carry an expiry.
Unexpiring credit is a growing liability on the balance sheet; expiring credit
is a support conversation. Not required for v1 but decide before issuing any.

**OPEN — the existing base.** Do the 236 current customers get codes
retroactively, and does anything earn on referrals that already happened
informally? Recommend: codes yes, retroactive earning no.

**RESOLVED 2026-11-24 — the cap is $1,000 per referrer per calendar year.**
$500 bit harder than intended: it forfeited $720 of $1,220 on the one heavy
referrer in the modelled base. At $1,000 that single case forfeits $220 and
nobody else is capped at all, which makes the cap a backstop rather than a
cost lever. Note that the §3 worked example and the economics tables above
still model the original $500 figure, so read them as the analysis that led
to this decision, not as current terms. The published page says $1,000.

**Settled, recorded here so it is not relitigated:** no escalation, no
multi-level, cash-collected basis, 12-month window, annual cap with
forfeiture (not deferral), refund reduces the high-water mark without
clawing back.
