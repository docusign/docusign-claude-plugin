# Signature pulse: answer formats

Follow the format that fits. Names below are invented; use the account's real data. Leave out any line whose data wasn't returned.

## In chat (default)

```
**Signature pulse** · your agreements · Northwind Example – US
**1** waiting on you · **3** stalled with others · **1** expiring this week

**Needs you**

- **Mutual NDA · Contoso**: signer 1 of 2, with you **6 days**. Lee can't sign until you do.

**Stalled with others**

- **MSA · Northwind**: Ana opened it 6 business days ago, hasn't signed · **expires Fri**
- **SOW · Fabrikam**: sent 9 days ago, **never opened** by Jo
- **Renewal · Tailspin**: the email to Kim **bounced**; the address needs fixing

11 more are moving normally · 5 completed this week

Want me to remind Ana and Jo, and fix Kim's address?

*Your agreements only. Ask about your team, or name a person, for a wider view.*
```

- Normal markdown, not a code block.
- A partial read goes in the headline: "**Signature pulse** · your agreements · Northwind Example – US · the 40 longest-waiting of 2,314 in signing".
- Team pulse: "**Signature pulse** · agreements you can see in Northwind Example – US", rows grouped by sender, last line "*Covers what your Docusign permissions let you see.*"
- One person: "**Signature pulse** · Priya's agreements · Northwind Example – US", same last line as team pulse.
- An agreement sent from another account carries its account: "**Renewal · Tailspin** (Northwind Example – EU)".
- Unknown expiry: leave the expiry out of the row; never guess one.

## As a page (only when asked)

"Signature pulse · <first name>" (or "· team"): header band (greeting, account, window); three tiles (waiting on you; stalled, highlighted above zero; expiring in 7 days); the chat sections with a checkbox per stalled row and copy-ready prompts from the ticked rows ("Remind the selected: …"); footer "Docusign + Claude · private until you share it · <checked> of <total> checked". No links into Docusign; no buttons that change anything.

## Digest (scheduled)

```
Signature pulse · <date> · in signing now
Waiting on you: <n> · Stalled with others: <n> · Expiring in 7 days: <n>
New since last time: <subject> — <holder>, <reason>
Stalled: <subject> — <holder>, <reason> <· expires Fri>
Reply "remind them" and I'll show the reminder card.
```
