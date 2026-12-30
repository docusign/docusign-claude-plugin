# Renewal radar: answer formats

Follow the format that fits. Names below are invented; use the account's real data. Leave out any line whose data wasn't returned.

## Detail block (1–3 agreements)

```
**Renewal radar · next 30 days** · 1 agreement over USD 10,000 · Northwind Example – US

**Statement of Work #01 · Trey Research**
Ends **Mon 30 Nov** (28 days). It's a fixed term, so if you do nothing it simply ends. The renewal notice date is the same day: to renew or renegotiate, start now.

- **Value:** USD 45,000 total · about USD 25,700 a year
- **Term:** 21 months, effective Sat 1 Mar 2025
- **Parties:** Northwind Example, Inc. and Trey Research
- **Termination:** either party, 30 days' notice for convenience
- **Payment:** due within 30 days
- **Governing law:** California
- [Open in Docusign](<agreementManagerUiLink>)

*Extracted by AI and not yet reviewed: check the dates and value against the document before you rely on them.*

You also have 2 other Docusign accounts. Want me to run the same check there?
```

- The decision comes first: the deciding date and days left, what doing nothing means in plain words, and the notice date and expiry when they differ ("Renews automatically for 1 year on **Tue 29 Dec** unless notice is given by **Sun 29 Nov** (23 days)").
- A year worked out from total and term is "about". Durations in plain words: `P1Y` → 1 year, `P279D` → about 9 months, `P30D` → 30 days.
- Copies: add "(3 copies)" after the title; if they disagree, one line: "The copies differ on <field>: check which is final."
- A flag from the skill (notice period not found) goes on its own line under the decision.

## Lanes (4 or more agreements)

```
**Renewal radar · next 30 days** · Northwind Example – US
**1** auto-renewal · **1** option · **2** ending · **1** without renewal terms · **USD 2,140,000** a year at stake

**Renews automatically unless you give notice**

| Agreement | Act by | A year |
|---|---|---:|
| **Contoso** · Licence agreement | **Tue 3 Nov** · 11 days | USD 120,000 |

**Option to renew: lapses if you do nothing**

| Agreement | Act by | A year |
|---|---|---:|
| **Litware** · Reseller agreement | **Thu 19 Nov** · 27 days | USD 60,000 |

**Ends: renew or let it lapse**

| Agreement | Ends | A year |
|---|---|---:|
| **Tailspin** · Order Form | **Mon 16 Nov** · 24 days | USD 1,500,000 |
| **Adventure Works** · Amendment (2 copies) | **Fri 20 Nov** · 28 days | — |

**Renewal terms not found: check the agreement**

| Agreement | Ends | A year |
|---|---|---:|
| **Fabrikam** · Amendment to MSA | **Thu 12 Nov** · 20 days | USD 460,000 |

**Notice deadlines already passed**
**Wingtip** · Support agreement: notice was due Mon 19 Oct; it renews **Sun 31 Jan** unless notice was already given.
**Proseware** · Subscription: probably renewed Wed 30 Sep; you can still negotiate.
4 fixed-term agreements ended in the last 30 days, the largest **Woodgrove** · Order Form (USD 650,000 a year).

*Terms not yet reviewed: all 5.*

Want 31–60 days next, or the full picture with Contoso first?
```

- Headline counts are agreements per lane, copies counted once. Leave out lanes with no rows and closed-window lines with nothing to say.
- A search with more pages: the headline adds the window's records ("**53** records expire in the window, copies and drafts included; the 20 soonest are below"), the value at stake says "for the agreements shown", and the closing offer is a slice. Auto-renewals are shown in full unless their own search had more.
- Over five rows in a lane: "and 5 more, the largest **Woodgrove** (USD 3,400,000 a year, ends Sat 30 Jan)".

## As a page (only when asked)

"Renewal radar · next 30 days": header band ("Docusign" as text, account, as-of date); tiles for each lane's count and the annual value at stake (auto-renewals highlighted above zero); "Notice deadlines already passed" if any; the lanes as in chat, with a renewal-type chip and days left per row; copy-ready next prompts; footer "Docusign + Claude · private until you share it · terms from Agreement Manager's AI extraction · <shown> agreements". No links into Docusign; no buttons that change anything. After a page, one sentence in chat: the headline.

## Digest (scheduled)

```
Renewal radar · next 30 days · as of <date>
Auto-renewals: <n> · Options: <n> · Ending: <n> · No renewal terms: <n> · Annual value at stake: <per currency>
Auto-renews unless notice by <date>: <counterparty> — <title> · <value>
Notice deadlines passed: <n> (<counterparty> renews <date>)
```
