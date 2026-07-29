# Can I Vibecode This?

Find the software subscriptions hiding in your Gmail, then decide which ones are worth building yourself, replacing with a free tool, keeping, or investigating.

The audit is read-only. It searches billing emails, deduplicates receipts and renewal notices, calculates annual costs, and ranks the best opportunities without canceling anything or changing your inbox.

## Use it

Give your AI agent this repository URL and say:

> Install or load the `can-i-vibecode-this` skill from this repository. Use it to scan my connected Gmail for software subscriptions from the last 12 months. Keep Gmail strictly read-only.

Your agent needs a connected Gmail tool that can search and read messages. It should ask you to connect Gmail if none is available.

### Codex

You can install the skill directly:

```bash
git clone https://github.com/eperez28/can-i-vibecode-this.git ~/.codex/skills/can-i-vibecode-this
```

Then start a new task and say:

```text
Use $can-i-vibecode-this to audit my software subscriptions.
```

## What you get

- Confirmed annual software spend
- Realistically avoidable spend
- A ranked **Build / Replace / Keep / Investigate** table
- The best first candidate
- The smallest useful replacement scope
- Build time, maintenance cost, and break-even estimates
- Gmail search coverage and important unknowns

## For AI agents

When a user gives you this repository:

1. Read [`SKILL.md`](SKILL.md) completely.
2. Read both files in [`references/`](references/) before searching or ranking.
3. Verify that a Gmail search/read integration is connected.
4. Use only read operations. Never send, draft, archive, trash, label, mark read/unread, cancel, or modify anything.
5. Run the audit requested by the user. Default to the last 12 months when no window is provided.
6. Report the exact search window, pagination coverage, exclusions, evidence quality, and unknowns.
7. Stop after the audit unless the user explicitly asks to build or change something.

If your agent system supports skills, install this repository as a skill. If it does not, treat `SKILL.md` and its references as authoritative task instructions.

## Privacy

Billing emails can contain personal information. The skill tells agents to report only the evidence needed to verify a subscription and to avoid exposing addresses, payment identifiers, tax IDs, or unrelated transaction details.

## License

MIT
