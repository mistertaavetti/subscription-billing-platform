# Subscription Billing Platform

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

*Case study by David Aloba. [mistertaavetti.davidaloba.com](https://mistertaavetti.davidaloba.com) · [LinkedIn](https://linkedin.com/in/mistertaavetti)*
