ONE DOLLAR ARTHUR V5

Upload index.html and campaign.json together to the same GitHub Pages folder. The HTML alone shows the first contribution offline. When hosted, it checks campaign.json every 30 seconds.

The first £1 gift is user-reported, estimated at $1.31 using the GBP/USD reference rate on 2026-11-26. Actual fees, exact USD conversion, refunds and net amount are pending reconciliation.

To update the public ledger: edit campaign.json after confirming a settled campaign payment. Add an entry with date, gross USD amount, fees and refund amounts in USD (null if unknown), and optionally original currency information. Update supporters after deduplicating and update the date. Publish the JSON. Do not put any donor names, account IDs, or secrets into this public file. Existing visitors will see the updated total on the next refresh after hosting/CDN propagation.

For a fully automated process, a private backend with authorized access to payment transactions is required. PayPal.Me and Revolut.me links do not themselves provide transaction confirmations to a static website. PayPal REST webhooks are application-scoped, and Revolut merchant webhooks require eligible business/merchant access. Verify that the provider allows the personal education campaign and its payment events are covered. The backend must verify transaction status, match campaign payments, deduplicate transaction IDs, reconcile fees/refunds, convert currencies and publish only the sanitized JSON ledger. Never place API secrets in HTML or public GitHub repositories.

Payment routes have not been live-tested. Existing pre-launch warnings remain in place.
