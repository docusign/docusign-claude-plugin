# Signing recap: answer formats

Follow the format that fits. Names below are invented; use the account's real data. Leave out any line whose data wasn't returned.

## In chat (default)

```
**Signing recap · last 45 days** · agreements you sent · Northwind Example – US
**42** completed ↑ 18% · typical time to sign **1.6 days** (from the 20 most recently completed) · **3** declined · **6** voided (4 expired)

**Worth knowing:** completions are up, and most expiries were sent to one customer's legal team.

- **Slowest:** MSA · Northwind (**12.4 days**), Order form · Contoso (**9.0 days**)
- **Declined:** SOW · Fabrikam, asked for changes to payment terms

Want the slowest ones checked against what's still open?

*Agreements you sent only. Ask about your team, or name a person, for a wider view.*
```

Normal markdown, not a code block. The headline lines, one "worth knowing" sentence, then at most three short rows; leave out sections with nothing in them. A small comparison table (this period against last) is fine when the user asks for numbers.

- Everyone: "**Signing recap · last 45 days** · agreements you can see in Northwind Example – US", last line "*Covers what your Docusign permissions let you see.*"
- Specific people: headline "· Priya's and Lee's agreements ·", one line each, "**Priya** · 14 completed ↑ 22% · 2 declined", exact; same last line as everyone.
- Voids: "**6** voided (4 expired, 1 deleted)"; with reasons missing, "**6** voided (reasons not returned for 4)".

## As a page (only when asked)

Render a page (dashboard pattern) titled "Signing recap · <period in words>".

1. **Header band** — "Docusign" as text, "Signing recap", the period, the scope ("Agreements you sent" or "All agreements you can see in <account>"), "as of <time>".
2. **Four tiles** — "Completed" (change vs last period; "<n> self-signed" beneath if any), "Typical time to sign" (or "Too few to tell"), "Declined" (change), "Voided" (change; "<n> of <m> read were expiries" beneath). Highlight whichever tile changed most for the worse beyond 20%; otherwise none.
3. **Comparison chart** — completed, declined and voided, this period against last, two distinct colours with a legend.
4. **Slowest to sign** — the three slowest timed agreements: subject, time to sign.
5. **Declined** — subject, who, when, reason summarised.
6. **Expired** — subject, sent and expired dates; repeated sends of the same subject collapse into one row with the number of attempts.
7. **Footer** — "Docusign + Claude · private until you share it · counts exact; time to sign from <n> completed agreements".

No links into Docusign; no buttons that change anything. After a page, one sentence in chat with the headline.

## Digest (scheduled)

```
Signing recap · <period> · <scope>
Completed: <n> (<+/-n%>) · Typical time to sign: <duration> · Declined: <n> · Voided: <n> (<share> expiries)
Worth knowing: <the headline>
Declined: <subject> — <who>, <reason>
```
