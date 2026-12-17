# Kuli for Claude

Kuli is an influencer marketing workspace for brand and agency teams. It analyzes what creators actually publish on TikTok, Instagram and YouTube, not just their profile stats.

This plugin connects Claude to your Kuli account. From a Claude conversation you can find and evaluate creators, organize shortlists, track campaign posts, review creators found by Scouts and prepare outreach emails.

## What's included

- **The Kuli connector** (`https://mcp.kuli.one/mcp`): the Kuli tools, scoped to your Kuli company and permissions, and the interactive Kuli views shown inside Claude on supported clients.
- **The `kuli` skill**: tells Claude which Kuli guide to load (setup, creator discovery, lists, campaigns, outreach, Scouts or brand safety) before it acts.

## Before you start

- An active Kuli account. MCP access must be enabled for your organization; contact Kuli if you don't see it.
- Campaigns, Scouts and Outreach are available only when those features are part of your Kuli plan. Claude only sees the tools your account can use.
- On a Claude Team or Enterprise workspace, an owner may need to allow the Kuli connector first.

## Set up

### From the Claude Directory

1. In Claude, open **Customize → Connectors** (or the Directory), search for **Kuli** and add it.
2. Click **Connect**. A Kuli page opens: sign in with your Kuli account and approve the access. If your account uses two-factor authentication, you are asked to complete it.
3. You're back in Claude, with Kuli connected.

### As a custom connector

If Kuli isn't available in your Directory, add it manually:

1. Open **Customize → Connectors**, then **+ Add → Add custom connector**. For a managed workspace, an owner first adds it in **Organization settings → Connectors → Add → Custom → Web**.
2. Name it **Kuli** and paste `https://mcp.kuli.one/mcp` as the server URL.
3. Choose **Sign in now** with OAuth and **Register automatically** for the OAuth client.
4. Finish adding the connector, click **Connect** and complete the Kuli sign-in.

Claude's own guide: [Get started with custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Use Kuli in a conversation

Open the **+** menu in the message box, choose **Connectors** and make sure **Kuli** is enabled. Then ask in your own words. For example:

- "Find skincare creators in France who would fit my brand."
- "Analyze the latest videos of @creator and tell me if they're brand safe."
- "Add these creators to my Summer launch list."
- "Show my campaigns and the latest posts for the Daily Routine campaign."
- "Show the creators my Scout found this week."
- "Draft an outreach email to the creators in my shortlist."

## Supported workflows

| Area | What you can do |
|---|---|
| Creator discovery | Find creators for a brief, analyze their videos, check brand safety, ask follow-up questions about a creator or a post. |
| Lists | Create creator lists, add or remove creators, rename lists. |
| Campaigns | Browse campaigns, creators and posts, follow daily metrics, review posts, create and update campaigns. |
| Scouts | Browse Scouts and the creators they found, keep, defer or archive candidates, answer a Scout's questions, create and run Scouts. |
| Outreach | Browse outreach campaigns and threads, generate and edit drafts, send emails. |
| Files | Upload files, such as a creator list, for Kuli to use. |

Good to know:

- **Long requests keep running.** Creator research and video analysis can take several minutes. Kuli keeps working if Claude stops waiting, and Claude can check the result later in the same conversation.
- **Kuli asks before guessing.** If a request is ambiguous, Kuli asks a clarifying question; answer it in the conversation.

### What Kuli’s tools can do

Some tools only read your workspace. Depending on your permissions, other tools can take these actions:

- **Send outreach.** Kuli can send emails to creators individually or in batches. You must approve the exact message and recipient for each email before Kuli sends it.
- **Remove or cancel.** Kuli can remove creators from lists, cancel spreadsheet imports and running Kuli requests, and archive or discard outreach conversations. You cannot restore a discarded conversation.
- **Change workspace data.** Kuli can create and update lists, campaigns, outreach campaigns, drafts and Scouts. It can change recipients, outreach language and review decisions, and pause, resume or archive campaigns. Creating or running a Scout starts a creator search.
- **Invite users.** Only authorized Kuli administrators can send workspace invitations and assign a viewer, member or admin role.
- **Change a connected Shopify store.** With your approval, Kuli can create, activate or expire discount codes and gift codes in the store.

Kuli has no payment tools and cannot pay creators.

### Outreach opt-out

Creators can use the **Unsubscribe** link in outreach campaign emails. When Kuli records an unsubscribe or a bounce, it blocks further outreach emails to that address from the same workspace.

## Your data

- Claude only reaches the data of the Kuli company you signed in with, within your user permissions. It cannot access other Kuli customers.
- Requests you send to Kuli and the results it returns are processed under the [Kuli privacy policy](https://kuli.one/privacy-policy/).
- Every action Claude takes in Kuli is recorded with your account and visible to Kuli.

### Creator contact information

Kuli can return creator email addresses in Claude. Kuli collects these addresses from public social media bios, business contact fields, pages linked from profiles and public websites.

When creators or their representatives publish an address for professional inquiries, Kuli relies on legitimate interests under Article 6(1)(f) of the GDPR to collect, store and share it with brands and agencies so they can propose partnerships relevant to the creator’s work.

If you’re a creator, you can object to this use or request removal of your contact details at any time. Use the [creator opt-out form](https://kuli.one/creator-privacy/opt-out/) or email [privacy@kuli.one](mailto:privacy@kuli.one).

## Disconnect

In Claude, open **Customize → Connectors**, select Kuli and disconnect or remove it. To also revoke the access on Kuli's side, contact [Kuli support](https://kuli.one/contact/).

## Troubleshooting

| Problem | What to do |
|---|---|
| Claude says Kuli is disconnected | Open **Customize → Connectors** and click **Connect** on Kuli again. |
| A Kuli tool is missing | Disconnect and reconnect Kuli to refresh its tools. Some tools depend on your Kuli plan and permissions. |
| Sign-in succeeds but Claude still can't connect | Make sure MCP access is enabled for your organization; ask Kuli support if needed. |
| A request is still running | Ask Claude to check the Kuli request again; long analyses finish in the background. |

## Support and policies

- Support: https://kuli.one/contact/
- Privacy policy: https://kuli.one/privacy-policy/
- Terms: https://kuli.one/termsandconditions/
