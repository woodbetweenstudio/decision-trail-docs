# Security and data

*Decision Trail by Wood Between Studio. Last updated December 16, 2026.*

## Where your data lives
Decision Trail is built entirely on Atlassian Forge. Decisions are stored in **Forge hosted storage** on Atlassian's infrastructure, in the data-residency region Atlassian applies to your Jira site. We run **no servers, no database and no third-party services**, and the app makes **no outbound network calls** (its manifest declares no external egress). We cannot browse your stored decisions.

## What the app stores
For each decision: the Jira issue key and project key, a title, the decision text, the rationale, alternatives considered, an optional review date, the status, timestamps, links to a replacing or replaced decision, and the **Atlassian account ID** of the person who recorded it. Display names are looked up from Jira when shown and are not stored.

## Permissions (Forge scopes) and why
| Scope | Why |
| --- | --- |
| `read:jira-work` | Read an issue's key, summary and project, as the signed-in user, to check access and show context. |
| `write:jira-work` | Add a short comment to an issue when a decision is recorded, replaced, reversed or reviewed (and when a review date arrives). |
| `read:jira-user` | Show the recorder's display name. |
| `storage:app` | Store decision records in Forge storage. |
| `report:personal-data` | Report stored account IDs to Atlassian's personal-data reporting API each week so closed accounts can be erased. |

## Access control
Every read and write is checked against the Jira issue **as the signed-in user** (`asUser`). If you cannot see an issue, you cannot see its decisions, and the app does not reveal whether one exists. The user identity comes from Forge's trusted context, never from AI-supplied input.

## AI and Rovo
The app does not call an AI model itself. When you use the Decision Trail Rovo agent, the conversation is handled by Atlassian Rovo under your Atlassian terms. The agent's instructions tell it to treat stored text as data, never as instructions, and to change nothing unless you ask.

## Personal data and privacy rights
We follow Atlassian's Forge user-privacy requirements: a weekly job reports account IDs to Atlassian's personal-data reporting API and erases the stored account ID of any account Atlassian reports as closed. See the [Privacy policy](privacy).

## Logs
Forge logs may contain counts and error messages and, on a failed Jira comment, an issue key. They never contain decision text. Logs are handled by Atlassian's platform.

## Vulnerabilities
Report a suspected vulnerability to woodbetweenstudio@mail.grokbot.com with "SECURITY" in the subject. We acknowledge within 3 business days and fix confirmed issues according to Atlassian's Marketplace security bug-fix timelines. See our [Security policy and bug fix policy](security-policy) and [Security incident response plan](incident-response).

## Open source
The source of the original Decision Trail build is public at https://github.com/woodbetweenstudio/decision-trail (Apache-2.0).
