# YallToo Affiliate Network — Implementation Plan

**Status:** Payhip-native affiliate landing page and homepage CTA committed on the feature branch; custom multi-channel commission backend remains unimplemented  
**Target repository:** `jawa-dam/yalltoo`  
**Base branch:** `main`  
**Feature branch:** `feature/yalltoo-affiliate-network`

## Locked business settings

- Commission: **50%**
- Minimum payout: **$25 USD** accumulated payable balance
- Referral attribution: **30 days**
- Product scope: **all eligible YallToo products**
- Attribution policy: last valid affiliate click wins within the 30-day window
- Commission basis: discounted merchandise subtotal, excluding sales tax and shipping
- Refund/chargeback policy: reverse the corresponding commission
- Payout cadence: monthly, target the 15th, administrator-approved
- Recommended payout hold: 30 days after purchase, separate from the referral window

## Repository audit — current findings

The current `main` branch is a primarily static HTML/CSS/JavaScript website. The root contains `index.html`, site styles/scripts, and standalone learning experiences. The root does **not** currently expose a root-level `package.json`, `api/` directory, `vercel.json`, or visible PayPal/Payhip/Upstash integration code.

There is a nested `gei-crew-bot/` Vercel application with its own API, package manifest, and deployment configuration. It is a separate chatbot app and should not be repurposed as the affiliate backend without an explicit architecture decision.

The repository README describes a static, mobile-first application shell. The homepage canonical URL currently points to the GitHub Pages address, while repository metadata lists a Vercel homepage. Confirm the actual production domain and deployment target before adding routes or changing deployment configuration.

**Critical:** Do not assume that the PayPal Commerce, Redis, entitlement, or Payhip integrations mentioned in earlier project history live in this repository. The Payhip seller affiliate feature and webhook support have now been verified in Payhip's official documentation. Configure the actual Payhip seller account before publishing signup links. Locate and verify the active production payment backend and secrets configuration before wiring affiliate commissions into live purchases. Never copy secrets into this repository.

## Recommended architecture

Use this repository for the public affiliate experience and static site integration, while keeping payment verification and commission writes in a dedicated server-side application/API deployed to the verified production backend.

### Components

1. **Public site**
   - `/affiliates`: program overview and signup entry point
   - `/affiliate/dashboard`: authenticated affiliate dashboard
   - `/affiliate/terms`: program rules and disclosures
   - Responsive, accessible styling consistent with YallToo branding

2. **Server-side affiliate service**
   - Affiliate registration, approval, authentication and status
   - Referral click capture and signed/validated attribution
   - Product catalog and channel mapping
   - Verified payment event ingestion
   - Commission ledger and reversal records
   - Reconciliation and payout administration

3. **Durable financial database**
   - Use a transactional database as the source of truth for orders, commission entries, reversals and payouts.
   - Redis/Upstash may accelerate referral lookup or rate limiting but must not be the only financial ledger.
   - Use integer cents or a decimal type; never floating-point arithmetic for money.
   - Enforce unique provider transaction/event identifiers and idempotent processing.

4. **Payment channels**
   - **PayPal Commerce on YallToo:** award commissions only after server-side verification of completed/captured transactions and valid webhook signatures.
   - **Payhip books:** use Payhip's native affiliate tracking for Payhip checkout, configured to the same 50% rate where supported. Reconcile provider-reported transactions into the central ledger. Do not assume a Payhip webhook/API exists until verified. Start with secure report import if no supported automated event feed is available.
   - Avoid double-paying: a Payhip sale must be credited once, even if both a native affiliate report and a later import contain the same order.

5. **Payouts**
   - Start with administrator-approved manual payout recording unless PayPal Payouts access is confirmed.
   - Evaluate PayPal Payouts API eligibility, onboarding, recipient requirements and fees before automation.
   - Store payout batch ID, provider reference, recipient, amount, currency, status and audit actor.
   - Do not expose payout credentials or let affiliates trigger arbitrary transfers.

## Attribution rules

- Referral links use an opaque affiliate code, e.g. `/r/{code}`; do not expose personal information in the URL.
- Persist attribution server-side where possible, with a first-party cookie as a browser continuity aid.
- Expire attribution 30 days after the most recent valid affiliate click.
- Last valid affiliate click wins.
- Direct visits do not overwrite a still-valid affiliate attribution.
- Reject self-referrals and suspicious duplicate/fraud patterns.
- Do not trust affiliate IDs, order totals, commission rates or purchase status supplied by the browser.
- Define and document cross-device behavior; do not promise it unless the customer is authenticated and the attribution can be securely linked.

## Commission lifecycle

Suggested statuses:

- `pending`: verified order exists; refund hold is running
- `payable`: hold elapsed and no refund/dispute blocks payment
- `paid`: included in a confirmed payout
- `reversed`: order refunded/charged back; corresponding commission reversed
- `disputed`: manual review required

Commission = 50% × eligible net merchandise subtotal, rounded to cents using a documented rounding rule. Exclude tax and shipping. Define discount, partial-refund, bundle, subscription and coupon treatment in the public terms before launch.

The $25 threshold is based on the affiliate's aggregate **payable** balance across supported channels, not on a single sale. Balances below threshold roll forward.

## Data model

- `affiliates`: identity, status, referral code, payout profile reference, terms acceptance
- `referral_clicks`: affiliate, opaque visitor/session identifier, timestamp, landing page, consent/retention metadata
- `attributions`: visitor/session, affiliate, created/last-click/expiry timestamps, source
- `products`: canonical product ID, name, eligibility, channel, provider product ID
- `orders`: provider, provider order/capture ID, currency, eligible subtotal, tax, shipping, status, event timestamps
- `commission_entries`: affiliate, order, rate snapshot, amount in cents, status, idempotency key
- `commission_reversals`: original entry, refund/dispute reference, amount, reason
- `payouts`: affiliate, amount, provider reference, status, timestamps
- `audit_events`: actor, action, entity, timestamp, redacted metadata

Use append-only financial entries or immutable history; do not silently overwrite balances.

## API surface (proposed)

- `POST /api/affiliate/register`
- `GET /api/affiliate/me`
- `GET /api/affiliate/dashboard`
- `GET /api/affiliate/commissions`
- `GET /api/affiliate/payouts`
- `POST /api/affiliate/referral-click`
- `POST /api/webhooks/paypal`
- `POST /api/admin/payhip/reconcile` (authenticated admin import/reconciliation workflow)
- `GET /api/admin/affiliates`
- `POST /api/admin/affiliates/:id/status`
- `POST /api/admin/payouts`

These are proposed contracts, not claims that endpoints already exist. Final paths must match the verified backend architecture.

## Security and compliance gates

- Verify PayPal webhook signatures using the official verification process.
- Enforce webhook idempotency and replay protection.
- Authenticate all dashboard and admin requests; use role-based access control.
- Rate-limit signup, referral and login endpoints.
- Validate all inputs and use CSRF protection where cookie sessions are used.
- Prevent affiliate self-referrals and affiliate access to other affiliates' data.
- Keep payment, database and signing secrets server-side.
- Maintain audit history for commission adjustments and payouts.
- Publish affiliate terms, refund rules, payout timing, tax responsibilities and clear FTC-compliant endorsement disclosure guidance.
- Review applicable tax reporting and privacy obligations with qualified professionals before launch.

## Delivery phases

1. **Source-of-truth audit:** verify production domain, Vercel project/root directory, active PayPal backend, Redis usage, database, Payhip account capabilities and product catalog.
2. **Architecture approval:** choose the durable database and confirm the backend deployment location. Do not add a second competing payment backend.
3. **Core affiliate service:** accounts, referral codes, attribution, product mapping, commission ledger and admin controls.
4. **PayPal integration:** verified events, idempotency, refunds and regression tests against existing checkout/entitlements.
5. **Payhip integration:** use Payhip's native seller affiliate program for Payhip-hosted products. Configure 50% per product (or all products), use Payhip's 30-day last-touch attribution, and use its monthly affiliate sales report for manual payout reconciliation. A YallToo-branded affiliate landing page now links to the supplied Payhip affiliate signup URL: `https://payhip.com/auth/register/af6affa00027ddd`. The homepage CTA links to `affiliates.html`. Before public launch, confirm Payhip is configured to assign 50% to each intended product (or all eligible products) after approving affiliates. Do not duplicate Payhip's attribution engine for Payhip checkout.
6. **Dashboards:** public program page, affiliate dashboard and admin command center.
7. **Payouts:** manual approval first; automate only after PayPal Payouts eligibility is verified.
8. **Certification and launch:** financial reconciliation, security tests, accessibility/mobile checks, deployment preview, controlled pilot, then public launch.

## Acceptance tests

- A referral is credited for a valid purchase inside 30 days.
- Attribution expires after 30 days.
- Last valid affiliate click wins; direct visits do not erase a valid referral.
- 50% commission is calculated from eligible net merchandise subtotal.
- Taxes and shipping are excluded.
- Duplicate PayPal webhook deliveries create only one commission.
- Refunds and chargebacks reverse the correct commission, including partial refunds.
- Payhip imported/native-reported sales reconcile once and only once.
- Payable balances aggregate across channels and block payouts below $25.
- Affiliates cannot read or alter another affiliate's records or their own commission ledger.
- Existing checkout, entitlement, fulfillment and site navigation regressions pass.
- No live commissions or payouts are enabled until end-to-end verification is complete.

## Launch rule

The static Payhip-native affiliate landing page may be published once the seller confirms the 50% rate is configured for the intended Payhip products and the approval workflow is ready. This page sends applicants to Payhip; it does not create a Y'all Too-owned affiliate account system. Do not advertise custom Y'all Too/PayPal affiliate tracking, a custom affiliate dashboard, or automated payouts until the separate backend, data store, provider integrations, terms and acceptance tests are implemented and verified.


## Cross-repository payment backend discovery

A separate audit of `jawa-dam/gei-mountain-ocean` found the existing PayPal server-side implementation:

- `api/paypal/create-order.js`
- `api/paypal/capture-order.js`
- `api/paypal/webhook.js`
- `api/_lib/paypal-ledger.js`
- `api/_lib/economy-authority.js`
- Root `vercel.json` and Node package configuration

The PayPal webhook verifies events with PayPal's webhook-signature verification endpoint and validates completed captures against the canonical GEI pack catalog. The current Redis ledger is specifically an entitlement/economy ledger (keys and record shapes are GEI entitlement-oriented), not a general affiliate commission ledger.

**Architecture refinement:** Keep `jawa-dam/yalltoo` as the selected source repository for the public affiliate pages, user experience and affiliate-specific frontend. Do not duplicate the existing PayPal checkout. The affiliate commission service should integrate with the verified existing PayPal backend in `jawa-dam/gei-mountain-ocean` or a backend explicitly selected after deployment review. Extend the existing backend carefully with separate affiliate records and ledger namespaces; do not repurpose entitlement records or modify canonical GEI pack authority to represent book sales.

The existing PayPal webhook and capture paths are good integration points, but commission issuance must be a separate, idempotent side effect after validated capture. It must not block or corrupt existing entitlement fulfillment. Refund/dispute event handling and the exact product/order metadata needed to calculate book and other product commissions still require implementation and tests.

No Payhip integration was located in the audited YallToo root repository or the inspected PayPal backend files. Payhip capability and account settings remain to be verified separately.


## Supplied Payhip affiliate signup URL

The seller supplied `https://payhip.com/auth/register/af6affa00027ddd`. It is wired into `affiliates.html` as the application CTA. The Payhip registration page could not be independently inspected through the browsing tool during this turn, so confirm it while logged out/incognito before launch. The page copy accurately explains Payhip's documented 30-day last-touch attribution and that the seller, not Payhip, handles affiliate payouts.
