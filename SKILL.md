---
name: can-i-vibecode-this
description: Use the connected Gmail plugin to discover paid software subscriptions from receipts and renewal emails, then identify which are sensible to recreate as small personal tools, replace with free or open-source software, or keep paying for. Use when the user asks to scan Gmail for subscriptions, find what they can vibecode, clone for personal use, self-host, replace, stop paying for, or turn into a focused local app; when reviewing recurring software charges; or when they want to build a narrow replacement for a paid app.
---

# Can I Vibecode This?

Turn a subscription list into an evidence-backed **build / replace / keep** decision, then help build the smallest replacement that performs the user's actual job.

## Choose the mode

- **Audit**: Discover recurring software charges and rank candidates.
- **Evaluate one app**: Determine whether a named paid app is worth recreating.
- **Build**: Implement the selected personal replacement.

If the request is ambiguous, begin with the Gmail audit. Do not cancel, downgrade, email, or modify any subscription unless the user explicitly asks.

## 1. Establish the real job

For each app, identify:

- what the user actually uses it for;
- which features are essential, occasional, or unused;
- frequency of use and switching pain;
- required platforms, integrations, collaboration, and data portability;
- price and billing cadence, distinguishing confirmed facts from estimates.

Do not confuse recreating the user's narrow workflow with cloning the whole commercial product.

## 2. Discover subscriptions through Gmail

Use the installed Gmail plugin as the default discovery source. Read [references/gmail-discovery.md](references/gmail-discovery.md) and follow its search ladder, pagination, extraction, and coverage rules.

- Verify that Gmail is connected before searching. If it is unavailable, ask the user to reconnect the Gmail plugin; do not imply that the mailbox was scanned.
- Keep discovery read-only. Use Gmail search and read tools only; never send, draft, archive, trash, label, mark read/unread, or otherwise mutate email.
- Search All Mail, excluding Spam and Trash, rather than only Inbox or unread mail.
- Default to the last 12 months. State the exact search window and whether all matching pages were reviewed. Treat a lone annual charge as possibly recurring unless the message explicitly confirms an active recurring plan or renewal.
- Read only shortlisted receipt or billing messages whose snippets are insufficient.
- Treat Gmail as evidence of billing, not evidence of current usage.

## 3. Build an evidence-based inventory

Supplement Gmail only with sources the user provides or authorizes, such as statements, app-store subscription screens, or an existing list.

- Treat a charge as recurring only when recurrence is confirmed by multiple charges, a receipt/subscription record, or the user.
- Deduplicate reminder, receipt, and renewal messages for the same billing event.
- Avoid exposing account numbers, addresses, or unrelated transaction details.
- Label missing price, usage, renewal, and cancellation facts as unknown.
- Preserve sender, subject, and date references so the user can verify each entry.

Normalize every confirmed subscription to monthly and annual cost when possible.

## 4. Research before recommending

For promising candidates, check current product features, export paths, API limits, free tiers, open-source alternatives, and licenses. Browse current primary sources because these details change.

Read [references/decision-rubric.md](references/decision-rubric.md) before ranking candidates or scoping a build.

Prefer an existing trustworthy free/open-source tool when it already solves the job with less lifetime burden than custom software. Do not recommend building merely because building is technically possible.

## 5. Deliver the verdict

Lead with the strongest candidates. Use a compact table with:

| App | Cost/year | Actual job | Verdict | Confidence | Main reason |
|---|---:|---|---|---|---|

Use exactly these verdicts:

- **Build** — a narrow personal replacement has favorable economics and manageable risk.
- **Replace** — an existing free/open-source option is the better answer.
- **Keep** — reliability, risk, network effects, or maintenance justify paying.
- **Investigate** — evidence is insufficient.

Then provide:

1. total confirmed annual spend;
2. realistically avoidable annual spend;
3. the best first candidate;
4. the smallest useful replacement scope;
5. likely build time, recurring costs, maintenance burden, and break-even point;
6. Gmail search scope, coverage, and important exclusions;
7. the unknowns that could change the recommendation.

Keep estimates honest. Never present gross subscription savings as net savings without accounting for hosting, APIs, developer accounts, hardware, maintenance, and the user's time.

## 6. Scope a replacement

Freeze a small outcome before coding:

- one-sentence job-to-be-done;
- must-have workflow and explicit non-goals;
- input, output, and data ownership;
- platform and local versus hosted architecture;
- migration/export path;
- success test;
- cost ceiling;
- rollback path that preserves the paid app until the replacement is proven.

Favor local-first and boring technology when it satisfies the job. Add cloud services, accounts, sync, or AI only when the workflow requires them.

## 7. Build and prove it

When the user asks to proceed:

1. Inspect the target workspace and existing constraints.
2. Implement the thinnest end-to-end version.
3. Test with representative user data or safe fixtures.
4. Verify the promised workflow visibly.
5. Document exact run and data-export paths.
6. Compare the working result against the success test and cost ceiling.

Do not advise cancellation until the replacement has run successfully through the user's real workflow and the user's data is exportable.

## Guardrails

Default to **Keep** or expert review for password managers, backups, identity, security monitoring, medical, legal, tax, payroll, banking, payments, and other high-consequence systems. A toy prototype is not a safe production replacement.

Account for:

- team collaboration and network effects;
- mobile background behavior and App Store constraints;
- proprietary data, DRM, or unavailable APIs;
- uptime, support, compliance, and security;
- dependency and model/API pricing drift;
- long-term maintenance and data recovery.

Do not copy proprietary code, private APIs, branding, copyrighted assets, or patented behavior. Recreate the user's workflow from lawful inputs and documented interfaces.
