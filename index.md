# Decision Trail for Jira

*By Wood Between Studio.* Keep the reasons behind your work next to the work.

[Documentation](#documentation) · [Privacy policy](privacy) · [End-user terms](terms) · [Security and data](security) · [Security policy](security-policy) · [Support](support)

Teams lose the "why". Someone asks "why did we pick this vendor?" and nobody remembers, so the decision gets argued again or quietly undone. Decision Trail makes recording a decision a thirty-second job on the Jira issue itself, and makes the answer one question away for anyone, human or AI agent.

## Documentation

### Install
1. A Jira site admin installs Decision Trail from the Atlassian Marketplace (Apps > Explore more apps > search "Decision Trail"). Every new site gets a 30-day free trial.
2. Approve the permissions (see [Security and data](security)). There is nothing else to configure.
3. Teams of up to 10 users use it free; larger sites subscribe in Atlassian's billing (Admin Hub > Billing), like any other Marketplace app.

### Record a decision
Open any Jira issue and choose **Decision Trail** from the issue's Apps menu. Click **Record a decision**, fill in the title, what was decided, why, the alternatives you considered and (optionally) a review-by date, and save. A short comment is added to the issue so the decision shows in Jira's own history.

### Find decisions
On a project, open **More > Decision Trail** (project tab bar). You see every decision in the project, with a status filter (active, superseded, reversed), word search, "Show reasons", and a banner for reviews due in the next 30 days. You only ever see decisions on issues you can see in Jira.

### Replace, reverse, review
- **Still holds**: confirm a decision is still right and (optionally) set the next review date.
- **Replace**: record the new decision; the old one is marked superseded and linked to the new one.
- **Reverse**: close a decision with a reason.
- When a review date arrives, the app comments once on the issue so the question comes to the team.

### Rovo agent and MCP tools
With Rovo available on your site, choose the **Decision Trail** agent in Rovo chat and ask, for example:
- "Why did we choose Stripe for payments?"
- "What decisions are due for review?"
- "Record a decision on PAY-12" (the agent reads the details back and waits for your yes before saving)

The same seven tools are available to your own Rovo Studio agents and, through the Rovo MCP server module, to compatible MCP clients. The agent answers from stored records only and says so when there is no record.

### If your trial or subscription ends
Decision Trail becomes **read-only**: everyone can still read their decisions; recording and changing decisions (and the daily review comments) pause until a site admin subscribes. Nothing is deleted.

### Limits
- Decisions are listed by scanning the app's storage: up to 2,000 decisions per site per list.
- Jira Cloud only.

### FAQ
**Does Decision Trail send my data anywhere?** No. It runs on Atlassian's Forge platform and stores decisions in Forge storage. It does not call any outside service. See [Security and data](security).

**Who can see a decision?** Anyone who can see the Jira issue it is attached to.

**Can I export my decisions?** Every decision is also written as a comment on its issue, so you can find it with Jira's own search and export.

**Something is wrong.** See [Support](support).
