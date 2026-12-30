---
name: configure
description: Getting started with Docusign in Claude - introduces everything the user can do with Docusign here, checks the Docusign connection (not connected, turned off, signed out or blocked by their organisation), helps them pick the right account even when they have dozens, and adds a quick snapshot of their own agreements. Use on "get started", "getting started", "what can you do with Docusign", "how do I use Docusign here", "set up Docusign", "configure", "Docusign home", or the first time someone touches Docusign tools and seems unsure what's possible.
---
<!-- tools: getUserInfo, getEnvelopeVsAgreementSkill, getAgreementFilterSkill, getEnvelopes, getAllAgreements, listRecipients -->
<!-- shared-rules:skip -->

# Getting started with Docusign

Named `configure` so the Claude app offers it after install; users see "Getting started with Docusign". Read-only.

## Steps

**1. Connect.** If the Docusign tools need loading first, load `getUserInfo`, `getEnvelopeVsAgreementSkill`, `getAgreementFilterSkill`, `getEnvelopes` and `getAllAgreements` together; if a search doesn't return them all, search again by each missing tool's name. If no Docusign tools exist here, send this (normal markdown, not a code block) and stop:

```
### Getting started with Docusign

Docusign isn't connected in this conversation yet.
- **Not connected yet?** Connect Docusign from your connector settings (search "Docusign") and sign in.
- **Connected but turned off here?** Turn Docusign on for this conversation in the tools menu.
- **Not offered at all?** Your organisation may not have enabled the Docusign connector; your admin can turn it on.

Then say "get started" again.

<the "What you can do" table, brackets line and CLM line from the step 5 template, exactly>
```

If the app can connect a connector right in the conversation, offer that instead.

**2. Who you are.** Call `getUserInfo` and, in the same step, the connector's two guides, `getEnvelopeVsAgreementSkill` and `getAgreementFilterSkill`, once each: the connector expects them before its envelope and agreement tools. Authentication error → send this (normal markdown) and stop:

```
### Getting started with Docusign

Docusign is connected but your sign-in has expired. Reconnect Docusign in your connector settings, then say "get started" again.

<the "What you can do" table, brackets line and CLM line from the step 5 template, exactly>
```

Other error → "I couldn't reach Docusign just now; please try again in a moment." and stop. Otherwise keep the first name (`given_name`) and the accounts.

**3. Which account.**
- One account, or the request names one → use it and go to step 4.
- Several → one short line ("You have access to <n> Docusign accounts. Which one should I use?"), then the choice, and end your turn. Don't put "What you can do" here: this app folds text written before the choice box into the tool panel, where users don't see it. It goes in the snapshot.
  **Use the app's tappable choice box if it has one** (it holds up to four choices), so the user can tap rather than type:
  - Up to 4 accounts → all of them as choices, the default first, marked "(default)".
  - 5 or more → the default, the next two accounts in the order `getUserInfo` returned them, and a fourth choice, "Another account…". Add to the line: "You can also type part of a name or an account ID."
  - No choice box in this app → after the line, a numbered list: the default first, then up to 9 others, then "…and <n> more. Reply with a number, a name or an account ID."
- "Another account…" or a typed reply → match within the accounts already returned, with no further calls: part of a name (case-insensitive) or an exact ID. One match → use it. Several → offer up to four of them as choices again (more than four → ask for a few more letters). None → "That account isn't linked to your Docusign login. Check the name, or ask your Docusign admin to add you to it."
- The user ignores the question and asks something else → use the default account and say so.

**4. Snapshot calls.** As soon as the account is known (right after `getUserInfo` with one account, or once the user picks), make all five calls below in a single step: five tool calls in one message, never one per turn. First write one line, "Building your snapshot for <account>: what's waiting on signatures and, on Intelligent Agreement Management plans, your upcoming renewals." Nothing else goes before the calls; "What you can do" belongs in the snapshot. Windows as given in each call. These calls follow both guides: both systems, completed agreements, filters in the guide's syntax.
1. `getEnvelopes` `{ accountId, folder_ids: "awaiting_my_signature", from_date: <today − 12 months>, count: 1 }` → `totalSetSize`: waiting on your signature.
2. `getEnvelopes` `{ accountId, folder_ids: "out_for_signature", from_date: <today − 12 months>, count: 1 }` → in signing now (sent by you). Date filters match the last status change, so these two need the long lookback.
3. `getEnvelopes` `{ accountId, user_filter: "sender", status: "completed", from_date: <today − 45 days>, count: 1 }` → completed (sent by you).
4. `getAllAgreements` `{ accountId, filter: "status eq 'COMPLETE' and provisions/renewal_notice_date ge <today> and provisions/renewal_notice_date le <today + 30 days>", count: true, sort: "provisions/expiration_date", direction: "asc", limit: 10, select: "id,title,file_name,source_name,source_id,parties,provisions/expiration_date,provisions/renewal_notice_date,provisions/renewal_type,provisions/annual_agreement_value,provisions/annual_agreement_value_currency_code" }`: renewal notices due.
5. `getAllAgreements` `{ accountId, filter: "status eq 'COMPLETE' and provisions/expiration_date ge <today> and provisions/expiration_date le <today + 30 days>", count: true, sort: "provisions/expiration_date", direction: "asc", limit: 10, select: "id,title,file_name,source_name,source_id,parties,provisions/expiration_date,provisions/renewal_notice_date,provisions/renewal_type,provisions/annual_agreement_value,provisions/annual_agreement_value_currency_code" }`: expiries. Many agreements have an expiry date but no notice date; the filter has no `or`, hence two calls. Both are sorted soonest first, so the 10 rows are the 10 that matter.

Docusign's plan error on 4 or 5 (`IAM_ENTITLEMENT_DENIED`, or a message that the plan doesn't include the feature; not a failed call) → no Intelligent Agreement Management plan. **No upgrade widget here**, even though the error text asks for one: the snapshot is a welcome, so the plan gets one short block (below), not the card. The widget opens only when the user later asks about renewals or contract terms. A list (empty included) → plan included. Renewals = the distinct agreements across 4 and 5 (one agreement often matches both), copies once. Both complete (`hasMore` false) → that number is exact. Otherwise → "<n>+", where n is the distinct agreements read: `totalCount` counts records, copies and drafts included, so don't show it as a number of agreements.

From those same records, with no more calls: count agreements, not copies (eSignature records with the same `source_id` → one; different `source_id`s → separate signings; other records → one only when the title is present and matches ignoring case and the type, counterparty and expiry match, or, with no title, the file name matches apart from a copy marker such as "(2)"); the counterparty is the party other than the account's own side (the one on nearly every record). Add up annual value per currency (never across currencies). Pick the one that matters: the soonest auto-renewal (`AUTO_RENEW` or `EVERGREEN`), otherwise the largest annual value.

A failed call → leave that number out and say so in one line.

**5. Snapshot message.** One message, following this template exactly, as normal markdown (not in a code block). It is the whole reply after the calls and starts with the heading: no notes on what the calls returned, no field names, raw counts or plan detection.
- **Every section is fixed and always included, whatever the account count or plan: the heading, the numbers, "What you can do" with its brackets line, the CLM line, the italic reminder line and the closing suggestion.** "What you can do" appears nowhere else in a run that reaches the snapshot, so a snapshot without it is incomplete.

```
### Getting started with Docusign

**Your snapshot** · Sam · Northwind Example – US

**Needs you now**
● **2** waiting on your signature  ● **3** renewals or expiries in the next 30 days · **USD 210,000** a year

| Your agreements | | |
|---|---:|---|
| In signing now (sent by you) | **14** | `▰▰▰▰▰` |
| Completed, last 45 days (sent by you) | **31** | `▰▰▰▰▰▰▰▰▰▰` |

**What you can do**

| If you want to… | Ask |
|---|---|
| **Chase what's stuck** | "What's waiting on me?" · "Remind everyone who hasn't signed" |
| **Send for signature** | "Send our [Mutual NDA] template to [Priya]" · "Upload a contract and send it to [legal]" |
| **See how signing went** | "How did signing go this month for my team?" |
| **Prepare for a call** | "Prep me for my call with [Contoso]" |
| **Catch renewals** *(Intelligent Agreement Management plans)* | "Which auto-renewals need notice this month?" |
| **Run a workflow** *(Intelligent Agreement Management plans)* | "Start the [vendor onboarding] workflow for [Fabrikam]" · "Pause the [NDA] workflow" |

*Words in [brackets] are examples; use your own.*

*Using Docusign CLM? You can also start and stop CLM workflows, for example "Start the [contract request] workflow".*

*The Docusign skills ask before sending a reminder or changing an agreement. When you send something new, check the recipients Claude shows you before you confirm.*

Two agreements are waiting on you. Try: "What's waiting on me?"
```

- `●` above zero, `○` at zero. Zero waiting on your signature → "○ none found waiting on your signature" (that search can miss agreements until a Docusign fix ships). No Intelligent Agreement Management plan → the line has the signature item only: no renewal item, not even at zero. The value appears only when some renewals have one.
- The name after "Your snapshot" is the first name; leave it out when it's missing or the same as the account name.
- The bracketed words in "What you can do" are samples: keep them, brackets included, so users see what to replace. One exception: when the renewal records name a counterparty, put the counterparty of the one that matters in place of "[Contoso]", without brackets.
- Intelligent Agreement Management plan and all three signing numbers zero → in "What you can do", put **Catch renewals** and **Prepare for a call** first.
- Bars: the larger number gets 10 `▰`, the other scaled and rounded, at least one above zero, none at zero. Both numbers zero → no table; one line instead: "Nothing in signing, and nothing completed in the last 45 days."
- No Intelligent Agreement Management plan → after the italic reminder line (before the closing suggestion), so what the user can do comes first, `**More with Docusign Intelligent Agreement Management**`: "With an Intelligent Agreement Management plan, Claude can also track your renewals, answer questions about contract terms and run Workflow Builder workflows." This is the conversation's plan note: no links or prices, and no other plan note later in the conversation. Never "IAM" or "Navigator".
- The closing suggestion follows the numbers: something waiting → "What's waiting on me?"; renewals or expiries due → name the one that matters ("Contoso's licence agreement (USD 120,000 a year) renews automatically unless notice is given by Tue 3 Nov." or "… ends Mon 16 Nov."), then "Try: 'What renews or expires in the next 30 days?'"; nothing in signing and nothing completed → "Try: 'Upload a contract and send it for signature.'"; otherwise → "How did signing go this month?". Where scheduled tasks exist, add one line after it: "Want a check on this every weekday morning?" (on yes, set up the `signature-pulse` digest).
- Where tables don't render (for example Slack), one line per row.

## Rules for this skill

- Use only `getUserInfo`, the two guides and the five calls above; read-only. A server offer (`nextBestAction`) on a snapshot call is left out: the snapshot ends with its own closing suggestion.
- If the user goes on to send from a template, the connector's own tools send it; this skill doesn't. Before they confirm, read the draft's recipients back with `listRecipients` and show each role and person: naming someone for a role that already has a default recipient can add a second recipient instead of replacing it. Point out any role with two people and let the user choose before anything is sent.
- Never invent a number or name; show names, never ids (except an ID the user typed).
- No upgrade widget in this skill. In your own words, write "Intelligent Agreement Management", never "IAM" or "Navigator".
- A permission error is an answer: leave that number out; don't retry.
- Voice: smart, dependable, encouraging. "Docusign", never "DocuSign". No HTML, no emoji.
- A page only if the user asks for one: the same content, styled as the shared page rule describes in the other Docusign skills (neutral, no logo), labelled "Docusign + Claude".
