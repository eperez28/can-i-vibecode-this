# Gmail subscription discovery

Use the connected Gmail plugin read-only. Prefer `search_emails`; use `batch_read_email` for shortlisted bodies and `read_email_thread` only when conversation context affects the billing evidence.

## 1. Establish scope

Default to the most recent 12 months and search `in:anywhere -in:spam -in:trash`. Tell the user the account only if the connector safely exposes it and doing so helps disambiguate mailboxes.

Use small pages of about 20 messages. Follow `next_page_token` until the relevant query is exhausted or a clearly stated sampling limit is reached. Do not call a sampled search comprehensive.

## 2. Run a query ladder

Start broad, inspect results, then refine. Gmail search syntax varies across senders, so use several focused queries rather than one fragile mega-query.

Suggested shapes:

1. `in:anywhere newer_than:1y -in:spam -in:trash {subject:receipt subject:invoice subject:renewal subject:subscription}`
2. `in:anywhere newer_than:1y -in:spam -in:trash {"payment confirmation" "billing confirmation" "your plan renews" "upcoming renewal"}`
3. `in:anywhere newer_than:1y -in:spam -in:trash {from:apple.com from:google.com} {subject:receipt subject:subscription subject:renewal}`
4. Vendor-specific searches derived from promising senders or product names found above.

Refine noisy searches with sender, subject, date, or category exclusions. Do not assume promotional mail proves a purchase.

## 3. Shortlist and read

Group candidates by normalized vendor or product rather than treating every message as a separate subscription. Use message metadata and snippets first. Read bodies only when needed to extract:

- product or plan;
- amount and currency;
- billing period;
- transaction or renewal date;
- renewal versus cancellation status;
- account tier when relevant.

Ignore unrelated line items and redact full payment identifiers, addresses, tax IDs, and account numbers from the answer.

## 4. Reconcile billing events

Deduplicate emails that refer to the same event using vendor, product, amount, currency, date, invoice/order ID, and billing period.

Classify evidence:

- **Confirmed recurring**: repeated paid events, an active renewal notice, or an explicit recurring plan receipt.
- **Possibly recurring**: one credible paid event with subscription language but no second event or active-status proof.
- **One-off**: a purchase without recurrence evidence.
- **Ended**: cancellation, expiration, refund, or failed-renewal evidence with no later successful renewal.

If later evidence conflicts with earlier evidence, use the latest reliable status and cite both.

## 5. Calculate conservatively

Normalize confirmed charges to monthly and annual equivalents. Preserve currency; do not silently combine currencies. Treat taxes, usage-based overages, discounts, and price changes explicitly.

Do not infer actual usage from read state or receipt frequency. Ask the user what they use after producing the billing inventory, focusing first on the highest-cost plausible software candidates.

## 6. Report coverage

State:

- mailbox/account scope when known;
- date range;
- queries or query categories used;
- whether pagination was exhaustive or sampled;
- messages shortlisted and bodies read;
- exclusions such as Spam, Trash, non-email billing, and ambiguous charges.

Say “subscriptions evidenced in Gmail,” not “all subscriptions,” unless another complete billing source confirms completeness.

## Mutation boundary

During discovery, do not use Gmail tools that send, draft, forward, archive, trash, label, mark read/unread, or otherwise alter mailbox state. If the user later asks for an email action, handle it as a separate explicit Gmail task.
