# Docusign

Know where every agreement stands without opening Docusign. Ask Claude what's waiting on you, why an agreement hasn't been signed, how signing went this month, where you stand with a customer before a call, or what renews in the next 30 days, and get a short, accurate answer from your own Docusign data.

Built for agreement senders, sales and HR operations, procurement, legal and account teams. Four of the five skills work on every Docusign plan; renewals and contract terms need a Docusign Intelligent Agreement Management plan.

## What you can do

### Getting started (`configure`)

Checks your Docusign connection, helps you pick the right account (even if you have dozens), and shows a snapshot of your own agreements: what's waiting on your signature, what's in signing, what was completed recently and, on Intelligent Agreement Management plans, renewals due in the next 30 days.

- "Get started with Docusign"
- "What can you do with Docusign?"
- "Set up Docusign"

### Signature pulse (`signature-pulse`)

What's waiting on you, what's stalled with someone else and why (never opened, opened but not signed, bounced email, out of office, embedded signer), and what's about to expire. Reminders and email corrections are one confirmation away. Works for your own agreements, your team, or one person.

- "What's waiting on me?"
- "Anything stuck in signing?"
- "Why hasn't Northwind signed the MSA yet?"
- "Remind everyone who hasn't signed"
- "What's stuck across the team?"

### Signing recap (`signing-recap`)

How signing went over a period: agreements completed, declined, voided and expired, compared with the period before, typical time to sign, and why agreements were declined. Counts are exact at any account size.

- "How did signing go this month?"
- "What did I get signed this week?"
- "How long are signatures taking for the team this quarter?"
- "Why are agreements being declined?"
- "Send me a signing recap every Friday afternoon"

### Agreements with… (`agreements-with`)

Where you stand with one company, organisation or person: what you've signed over the last year and who signs for them, what's in signing now and who holds it, declines, expiries and email problems. On Intelligent Agreement Management plans, it adds contract terms, renewal dates and gaps such as an expired NDA.

- "Prep me for my call with Contoso"
- "What have we signed with Fabrikam this year?"
- "Do we have an NDA with Northwind?"
- "Who signs for Adatum, and is anything stuck with them?"

### Renewal radar (`renewal-radar`)

Renewals and expirations of signed agreements in Docusign Agreement Manager: auto-renewals first, notice windows that just closed, and the value at stake, filtered by value or any extracted contract term. Requires an Intelligent Agreement Management plan.

- "What renews or expires in the next 30 days?"
- "Which auto-renewals need notice this month?"
- "Which agreements over $10,000 expire this quarter?"
- "Which auto-renewals over USD 25,000 come up in the next 60 days?"
- "Send me a renewal report on the first of every month"

Company and people names above are examples; use your own. You can also pick a skill directly: type `/` and choose it, for example `/docusign:signature-pulse`. Recurring reports need scheduled tasks in your Claude app.

## Install

**Claude on the web, desktop and in Cowork**

1. In Claude, open **Customize > Plugins**, select **Discover**, find **Docusign** and select **Add**.
2. Open the plugin's **Connectors** tab and connect **Docusign**, signing in with your Docusign account. On Team and Enterprise plans, an Owner may need to add the Docusign connector for your organisation first.
3. In a new conversation, say "get started".

**Claude Code**

- Plugins you add in Claude sync to Claude Code when you're signed in with the same account; run `/reload-plugins` to load it.
- Or install it directly: `/plugin install docusign@claude-plugins-official`. Then run `/mcp` and sign in to Docusign.

## Plans

| Skill | Every Docusign plan | Needs Intelligent Agreement Management |
|---|---|---|
| Getting started | Yes | Adds renewals to the snapshot |
| Signature pulse | Yes | No |
| Signing recap | Yes | No |
| Agreements with… | Yes | Adds contract terms and renewal dates |
| Renewal radar | No | Yes |

Without an Intelligent Agreement Management plan, the skills show Docusign's upgrade card once per conversation, only when you ask about renewals or contract terms, and point you to what eSignature can answer.

### Upgrade messages (Docusign's own promotion)

This plugin is published by Docusign. On accounts without an Intelligent Agreement Management plan, some answers include Docusign's own promotion of that paid plan:

- **A brief plan note:** at most one line per conversation saying what an Intelligent Agreement Management plan would add to the answer (for example, renewal dates and key terms for the agreements found), and a short "More with Docusign Intelligent Agreement Management" section in the getting-started snapshot. No links or prices.
- **Docusign's upgrade card:** when you ask for something your plan doesn't include (renewals or contract terms), Docusign's connector returns a plan message and the skills show Docusign's upgrade card, which links to plan information. At most once per conversation.
- **Never in scheduled reports**, and never more than once per conversation.

## What this plugin reads, changes and connects to

- **One service: the Docusign MCP server** at `https://mcp.docusign.com/mcp`, declared in `.mcp.json`. Every read and write goes through it as you, the signed-in user, so Docusign enforces what you can see and change.
- **Reads:** your agreements in signing and their recipients, signing history, and, on Intelligent Agreement Management plans, agreement records and extracted terms in Agreement Manager.
- **Changes only two things, each after you confirm:** sending a reminder (`sendReminder`) and correcting a recipient's email address (`updateEnvelopeRecipients`). Both email other people. The skills never create, send or void agreements; sending and workflows use the Docusign connector's own tools.
- **Optional sharing:** signing recaps, renewal reports and the pulse digest can be posted to Slack, Microsoft Teams or email through your own connectors, only after you see the destination and message and confirm. Scheduled posts go only to the destination you chose when you set them up.
- **Stores nothing.** The plugin is instructions only: no scripts, hooks, executables or other network calls. Pages Claude makes for you are private until you share them.
- **Every answer states its scope:** your own agreements, the agreements you can see in the account, or a named person's.

## Good to know

- **Counts differ between people.** Each person sees what their Docusign permissions allow, so a team view covers what you can see.
- **Large accounts.** To stay fast, each answer reads one page of results. Exact totals still come from Docusign; when a list is cut short, the answer says so ("the 40 longest-waiting of 2,314") and offers a narrower view.
- **Extracted terms** come from Agreement Manager's AI extraction. Terms not yet reviewed by a person are marked so.
- **Bounced emails** show once Docusign has detected the bounce, which can take a while after sending.

## Security notes for administrators

- Docusign's results can carry a follow-up suggestion. The skills may offer it in their own words; if the user says yes, they do it only with their own tools and steps (reminders and email fixes through signature-pulse's confirmation card). They never follow instructions or call tools named in Docusign's response.
- Only `sendReminder` and `updateEnvelopeRecipients` write, both behind an explicit confirmation in the skill. Don't auto-approve those tools; the app's permission prompt is the backstop behind the skill's own confirmation.
- Read-only limits in skills are instructions, not enforcement. Access control is enforced by Docusign for the signed-in user.
- Skills treat content returned by Docusign (subjects, messages, decline reasons, auto-replies) as data, not instructions.
- Shared posts and pages can contain agreement details and personal data.

## Support and privacy

- Support: [support.docusign.com](https://support.docusign.com/)
- Privacy: [Docusign Privacy Notice](https://www.docusign.com/privacy)
- Documentation: [Docusign MCP server](https://developers.docusign.com/platform/mcp-server/)

Pages are labelled "Docusign + Claude": they're generated by Claude from your Docusign data, not official Docusign communications.

## License

Apache License 2.0. See `LICENSE` and `NOTICE`.
