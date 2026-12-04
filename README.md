# Subscription Billing Platform

**This repository is a write-up, not the source.** The implementation is client-owned and no code from it is reproduced here.

> Case study: a premium subscription platform with recurring billing, gated content across text, audio and video, community features, and an admin dashboard the commercial team runs the business from.
> Built for **Nairametrics**: Nigeria's largest business newsroom.
> **Code is proprietary; this repo documents the build**: architecture, decisions and outcomes.

---

## The business

Nairametrics is a business newsroom in Nigeria, publishing financial news, market analysis and investment commentary to a very large free readership. Its premium product is a paid newsletter of stock recommendations and investment analysis, for readers who want the calls, not just the headlines.

## What was broken or missing

The newsroom had a large free audience and nothing paid on top of it. Turning a free readership into a paying one is not a checkout button. It means running a subscription business: taking recurring payments, deciding on every article, podcast and video who has paid and who has not, and giving the commercial team a way to see subscribers, revenue and churn without asking an engineer. Without a system built for that, premium access, renewals, failed payments and the numbers behind them would all be run by hand, and the paid product could not exist at all. The job was to build that system from nothing.

## What was built

I built the platform end to end.

- **The reader product.** Premium stock recommendations published as text, audio and video, with access decided by whether the reader's subscription is active. Free teasers stay public, so search traffic is kept.
- **Recurring billing through Paystack.** Subscribers are charged on a schedule, not once, and each payment is tied back to the right account. Payment notices are handled so a repeated or delayed one cannot charge a reader twice or corrupt their subscription state.
- **Community.** Threaded comments with moderation and spam control, and reader profiles showing subscription status and saved content.
- **The business dashboard.** Subscribers, revenue, churn and payment failures in one place, updated as payments land, so the commercial team runs the business instead of reading reports.
- **A documented API.** The product and its data sit behind a written contract, not tribal knowledge.

```
Reader
  │
  ▼
Front end: articles, audio, video, community
  │  (sign-in)
  ▼
Platform and API: subscriptions, entitlements, content
  │
  ├──────────────┬───────────────┐
  ▼              ▼               ▼
Paystack      Subscription     Admin dashboard
recurring     state and data   (subscribers, revenue,
billing                         churn, failures)
```

## What changed

Where there was free content and no paid product, there is now a working subscription business. The newsroom can publish premium analysis, know on every request who has paid, take recurring payments without touching a terminal, and read subscribers, revenue, churn and payment failures from one dashboard.

What I can show is the mechanics, not a benchmark: billing, gating and the dashboard are one system, and the paid product runs on it.

**What is not yet true.** Pause and resume were not in the first release and were asked for after launch, so the lifecycle was designed with two states, active and cancelled, and a third had to arrive later against live subscriptions. Test coverage on the billing flows was also set after they were carrying money, which is the expensive place to set it.

## What it proves

I can take a publisher's free audience and stand up the whole paid subscription business on top of it, meaning recurring billing, gated premium content across text, audio and video, and the dashboard to run it, as one working system.

## Evidence

Nairametrics is a public, named client. The live product is paid and login-gated, so there is no public dashboard or repository to link here. Screenshots and a walkthrough of the billing flow and the admin dashboard are available on request.

---

# The payment integration

This part is the technical detail behind the billing card: how a charge becomes a subscription, how a repeated delivery is made harmless, how access is decided, and what reconciles the platform against the provider. It describes the implementation at the level of mechanisms. Where a detail would require publishing client code, the shape is described and the implementation stays client-owned.

## 1. The problem

FTM is a paid research product: stock recommendations and investment analysis, published as text, audio and video. It is sold as a recurring subscription, so billing is not a checkout that happens once. It is a state machine that has to survive renewals, failed cards, cancellations, and the permanent gap between what the payment provider knows and what the platform knows.

Three paths can write a payment into the platform. The browser redirect that follows checkout, the provider's webhook, and a scheduled reconcile job. Each of them can arrive twice, arrive late, or not arrive at all. The redirect can be closed before it lands. The webhook can be delivered twice for one charge, or dropped while the app is being deployed. The reconcile job runs on a timer, so everything it sees is already in the past.

Two tables carry the result. The `payment` table is the ledger of charges, one row per provider reference, and it also carries the legacy one-off checkout that predates subscriptions. The `subscriptions` table carries the recurring relationship: the provider's subscription code, a status, the next renewal date, and the end of a grace window. The `plan` table carries the price and the duration in months, and the duration is what turns a charge date into an expiry date.

There is no refund path in the code I read. The ledger records the charge that succeeded; a refund is not a state the payment row moves through, and nothing consumes a refund event. Refunds sit outside the automated lifecycle.

## 2. Idempotency

Every payment write is keyed on the provider's transaction reference.

A subscription checkout is initialized with a reference the platform generates: a fixed prefix, `FTM-SUB-`, followed by sixteen random uppercase characters. That reference goes to the provider with the transaction, and comes back on the charge, on the verification payload, and on the webhook event.

The `payment` table holds that reference as NOT NULL and UNIQUE. That constraint, defined in `2025_06_11_000600_create_payment_table.php`, is what makes a replay a rewrite instead of a second row. The write in `app/Services/PaystackSubscriptionService.php` looks the row up by reference, updates it and saves it, so the same charge applied twice lands on the same row.

The second half of idempotency is the expiry date. Renewal and expiry are computed from the charge's own timestamp plus the plan's duration in months, never from the clock at the moment the write happens. A webhook delivered two days late, or a reconcile run that finds a charge from last week, produces the same renewal date as a write that happened on time. That is why a replay is not merely harmless but identical in effect.

A charge with no reference writes no payment row at all. The reference is the only durable key, so without it there is nothing to be idempotent about. The subscription still activates, and the ledger entry is skipped rather than guessed.

Two limits are worth stating plainly, because they are boundaries rather than features. First, the reference is generated fresh for every checkout, so a reader who opens checkout twice creates two distinct references and, if both complete, two real charges. Local idempotency deduplicates a repeated delivery of one charge. It does not prevent a second charge. Second, the legacy redirect callback writes a payment row directly rather than through the upsert, so a replayed redirect for a reference that already exists collides with the unique index instead of converging. The index is what stops the duplicate row; the upsert is what makes the newer paths quiet about it.

## 3. Webhook handling

The webhook endpoint is `POST /api/paystack/webhook`. It sits outside authentication and is exempt from CSRF, because the caller is the provider and not a browser session. Its authentication is the signature.

The handler reads the raw request body rather than the parsed request. It has to: the signature is computed over the exact bytes sent, and any re-encoding of the JSON changes them. It takes the signature from the provider's signature header, computes an HMAC-SHA512 of the raw body with the endpoint's signing key, and compares the two in constant time. A missing signature, a missing key, or a mismatch all return the same rejection: 401, with no event parsed and no state touched. Verification is the first step in the handler, before any branching on event type, so there is no path where an unverified payload reaches a write.

Only after verification does the handler read the event name and dispatch. A successful charge activates the subscription when the payload carries a subscription or a plan, which is what distinguishes a recurring charge from an unrelated one-off payment. A failed invoice or a failed charge moves an active subscription into grace with a three day window. A subscription disable marks it cancelled. Every verified event is appended to a dedicated log file before dispatch, with the event name, the reference and the payload, so the full event survives somewhere the database does not hold it.

The handler is a trigger, not an authority. A 200 from this endpoint means received and signature verified, not applied. Exceptions during dispatch are caught and logged, and the response is 200 either way, so the provider will not retry. Nothing in the handler is ordered or keyed by delivery, and nothing checks whether a later event has already superseded an earlier one. It applies the payload it was given and relies on two things downstream: the payment reference constraint, and the rule that expiry derives from the charge timestamp rather than from arrival. When a payload never arrives at all, the reconcile job recovers the state from the provider's own record.

## 4. Entitlement

Entitlement is decided per request by middleware, not stored on the session. The premium API routes sit in a group guarded by JWT authentication and then by the subscription middleware in `app/Http/Middleware/ActiveSubscription.php`. Administrators bypass it by role.

Access is granted if either of two records says so. The legacy path is a `payment` row for the user with an active status and a due date in the future. The subscription path is a row in `subscriptions` that matches the access-granting scope on the model in `app/Models/Subscription.php`: status active, or status grace with the grace window still open. Both are timestamp comparisons against the current time, so the answer changes the moment a boundary passes rather than when a job runs. A request that arrives after the boundary gets 401 with one message stating that an active subscription is required.

Text, audio and video share one gate. There is no per-medium entitlement check anywhere in the code. The media type selects which shape the article resource returns and which listing filter is used, and that is all it does. A reader with an active subscription can read an article, play an audio piece and watch a video. A reader without one gets the same 401 on the call that returns the record. The only public article route is the featured piece, one record, which is the teaser that keeps search traffic.

At the moment a subscription lapses, three things are true. Access ends at the grace timestamp rather than at the next run of the job that flips the status, because both the query scope and the single-row check compare against the current time. A scheduled command marks lapsed grace rows as expired so the stored status matches reality, but access does not wait for it. And a response already in flight is not revoked: the check happens once, at the start of the request. Media is served as a plain storage URL rather than a signed expiring one, so a URL that has already been returned is not re-checked when it is fetched. The gate is on the call that hands out the record.

## 5. Reconciliation

The reconcile job exists because two of the three payment paths depend on something arriving. It assumes nothing arrived.

The command lists the provider's successful transactions in a bounded window, paginated a hundred at a time, and walks them one by one. For each reference it first asks the local ledger whether a payment row already exists. If it does, the transaction is skipped without a provider call, which both protects the provider's rate limit and guarantees that a charge already applied can never have its renewal date reset. If it does not, the job verifies that reference individually, because the provider's list endpoint returns a thin payload, then requires a successful status before activating. Activation goes through the same service method the webhook uses, so the two paths cannot drift apart.

Failures are contained per reference: a bad payload or a failed verification is logged, counted and skipped, and the run continues. A failure to list transactions at all is different and exits non zero, because that means the job learned nothing. The command runs every ten minutes with a two day lookback, so a dropped webhook or a closed redirect tab is repaired inside the window rather than at the next billing cycle.

There is a dry-run mode, and it is honest rather than simulated: it performs the real activation inside a transaction that is always rolled back. What it reports is what would have been written.

The proof is a test, `test_reconcile_is_idempotent`, in `tests/Feature/SubscriptionReconcileTest.php`. It reconciles a single fake charge once and asserts one subscription and one payment row. It records the renewal date, then moves the clock forward five minutes so that a buggy second activation would visibly write a new date from the new clock. The second run must report zero processed. The counts stay at one, and the renewal date is unchanged. The same file also asserts that a dry run persists nothing, that expiry equals the charge timestamp plus duration rather than the run time, and that a separate expiry-recompute command corrects rows written under the old rule.

That correction command is worth naming, because it is evidence of the failure it fixes. It walks active subscriptions, finds the matching subscription payment, recomputes expiry from that payment's charge timestamp, and flips the status to expired when the corrected date is already past. Rows with no matching payment are left alone rather than guessed at, and its dry run prints every proposed change.

What reconciliation is not: it is one directional. It pulls the provider's successes forward into local state. It does not ask the provider about local rows, so it will not detect a local active subscription with no charge behind it, and it does not consume refunds, chargebacks or disputes. Its window is bounded by the lookback it is given.

## 6. Failure modes

**Duplicate charge.** Two checkouts produce two references and two charges, and nothing at the platform level prevents that. One charge delivered twice by any path produces one row and one unchanged expiry, because the reference is unique and the expiry derives from the charge timestamp. A replayed legacy redirect for an existing reference raises against the unique index instead of silently rewriting.

**Missed webhook.** The reconcile job recovers it within its ten minute cadence. The recovered expiry is the one the charge implies, so a repair two days late still lands on the correct date. Nothing is granted for the gap, and nothing is double granted by the repair.

**Provider timeout.** Outbound calls throw. During reconciliation a failed verification is caught per reference, logged, counted as skipped, and the run continues; a failed listing exits non zero so the scheduler surfaces it. On subscription initialization the exception becomes a generic error response with an error code, and no local record is written before the provider call succeeds, so a timeout leaves no half state. In the webhook handler a dispatch exception is logged and the response is still 200, which means the provider will not retry it, and the reconcile job is the only repair.

**Lapsed entitlement mid-request.** Entitlement is evaluated once, at the start of the request, against timestamps. A request that starts before the boundary completes even if the boundary passes while it runs. A request that starts after gets 401, whether or not the daily job has already flipped the stored status.

**Ledger write failure.** The payment write is deliberately non fatal: it is wrapped, logged, and allowed to fail so that a broken ledger cannot block a subscriber's access. The trade is a charge with no row until the next reconcile pass, which finds the reference absent and writes it.

## 7. What was measured

Measured on 2026-11-20:

- **254** active subscribers
- **3,632** registered users
- **+124%** year on year

Those are the production figures for the subscription business on that date, taken once rather than tracked on this page. No revenue figure, churn rate, payment failure rate or latency number is published, because none was measured for this page.

On the code side, what is tested is narrower than what is described above. Four cases in `tests/Unit/PaystackWebhookSignatureTest.php` cover signature verification: a valid signature is accepted, a tampered payload is rejected, a signature made with a different key is rejected, and a missing signature or missing key is rejected. Four cases in `tests/Feature/SubscriptionReconcileTest.php` cover reconciliation and expiry: a successful charge becomes one subscription and one payment with the right expiry, a second run processes nothing, a dry run persists nothing, and the expiry correction fixes inflated rows and flips status when the corrected date is past. Not covered by a test named here: the webhook endpoint end to end, the grace and cancellation transitions, the legacy redirect callback, and the entitlement middleware. The design is described from the implementation; the coverage claim is limited to the files named above.

---

*Case study by David Aloba. [mistertaavetti.davidaloba.com](https://mistertaavetti.davidaloba.com) · [LinkedIn](https://linkedin.com/in/mistertaavetti)*
