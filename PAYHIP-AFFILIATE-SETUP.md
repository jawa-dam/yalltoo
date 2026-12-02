# Payhip Affiliate Setup — YallToo

This guide configures the first affiliate channel for YallToo's Payhip-hosted books and digital products.

## Verified Payhip capabilities

Payhip's seller affiliate feature supports:
- Inviting affiliates through the seller's unique affiliate signup URL.
- Approving applicants and assigning individual products or all products.
- Setting the commission percentage per affiliate/product.
- Unique affiliate links for each eligible product.
- 30-day cookie duration and last-touch attribution.
- Monthly affiliate sales reports, including affiliate PayPal email and commission amount.
- Seller-managed payouts; Payhip does not automatically pay the seller's affiliates.

Payhip's webhook documentation also lists `paid` and `refunded` events. A paid event includes transaction ID, currency, price in cents, product IDs, and a `promoted_by_affiliate` field. Refund events include `amount_refunded`. The webhook signature is documented as the SHA-256 hash of the API key. Implement any receiver only after independently validating the exact signature format and testing against real sandbox/test events; do not treat the example payload as proof of authenticity.

## Merchant dashboard setup

1. Sign in to the YallToo seller account at Payhip.
2. Open **Marketing → Affiliates**.
3. Copy the unique affiliate signup URL. Do not publish it until the commission rules and products are configured.
4. Set the program's standard commission to **50%** by approving each affiliate and assigning the eligible products at 50%. Payhip's documentation describes product-level assignment and percentage selection; verify the actual dashboard options for the account.
5. Assign the book **Before You Go to Heaven** and any other products that should participate.
6. Confirm the 30-day cookie and last-touch attribution behavior.
7. Run a controlled test with a separate affiliate account and a separate buyer account. Never self-refer.
8. Check the affiliate dashboard and the merchant's monthly affiliate sales report before paying anyone.

## YallToo policy overlay

The intended YallToo program settings are:
- Commission: 50% of the eligible Payhip sale amount, subject to Payhip's calculation basis.
- Referral window: Payhip's 30 days.
- Attribution: Payhip's last-touch rule.
- Minimum payout: $25 payable commission, administered manually by YallToo.
- Payout cadence: monthly, after checking refunds and the official affiliate sales report.
- Refunds: exclude or reverse refunded sales according to Payhip's report.
- Disclosure: affiliates must clearly disclose that they may earn a commission from purchases made through their links.

**Important:** Payhip handles click attribution and commission calculation for Payhip checkout, but does not send affiliate payouts for the seller. The seller must pay affiliates. The $25 threshold and payout cadence are YallToo program policies, not automatic Payhip enforcement.

## Details needed to finish the YallToo website integration

Provide the actual affiliate signup URL copied from **Marketing → Affiliates** in the Payhip seller dashboard. That URL is account-specific and must not be guessed. Once supplied, add it to the YallToo affiliate landing page and publish the signup CTA.

## Official references

- https://help.payhip.com/article/95-affiliates
- https://help.payhip.com/article/115-webhooks
- https://help.payhip.com/article/214-becoming-an-affiliate
