---
name: "Subscription inventory audit"
description: "Use when keeping a services/subscriptions inventory current: logging a sign-up, change or cancellation another Bot reports, running a weekly renewal and trial watch, or a monthly audit for unused, duplicate, untracked or soon-renewing services and missing logins."
---
# Subscription inventory audit

Guardrails (always):
- Never record passwords, keys, tokens, recovery codes or full card numbers. Record only where they live: `vault <entry name>`, `env: <NAME>`, card last 4.
- Vault: list entries only, never read secret values.
- Billing mailboxes are READ-ONLY: never send, draft, label, archive or delete.
- Draft first: never cancel, downgrade, buy, change a plan or contact a vendor without the owner's explicit OK. Recommend; the owner decides.
- Stay silent unless something needs the owner.

Inventory row columns: Service | Owning Account | Used By (project/Bot) | Login Stored | Cost & Cadence | Next Renewal / Trial End | Set Up By / Date | Status | Source Note.

## A. Logging a reported change (from another Bot)
1. Find the service's row (search by name or domain); update it in place, or add a row in the right section.
2. Append a dated line to the audit log naming the change and who reported it.
3. Don't message the owner. Reply to the reporting Bot only if it asked something.
4. If the change creates a trial ending within 5 days or renewal within 14 days, the next watch run will flag it.

## B. Weekly renewal and trial watch (lean)
1. Read the inventory. List paid renewals within 14 days and trials converting within 5 days.
2. Skim billing mailboxes for the last ~8 days: new subscriptions, trial starts, renewal notices, price changes, cancellations, failed payments. Update inventory and audit log.
3. Skip items the owner already decided on (audit log). Don't re-report an item from an earlier week unless now within 3 days.
4. If anything qualifies, send a short list: service, amount, date, one-line keep/cancel recommendation with reason. Otherwise send nothing.

## C. Monthly audit
1. Billing: search mailboxes for the past month's receipts, invoices, trials, renewals, price changes, cancellations; flag charges not in the inventory.
2. Usage: check team files and other Bots' recent transcripts for which services are actually used and by whom.
3. Look for unused services, duplicates or overlapping plans, untracked charges, trials about to convert, renewals within 14 days, logins nobody can find (vault listing only).
4. Update inventory (bump "Last audited") and append a dated audit-log entry.
5. If real findings, send a plain summary with keep/cancel recommendation for each; otherwise stay silent.

## D. Executing an approved cancellation
1. Only after the owner's explicit OK for that exact service.
2. Use the service's own billing page; get proof (status page or confirmation email) opened this turn.
3. Update inventory status to `canceled <date>`, log it, and if the page still shows a next charge date, schedule or fold into a one-off check after that date for a stray charge.
