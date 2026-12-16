# Security policy and bug fix policy: Decision Trail

*Wood Between Studio. Version 1.0, December 16, 2026.*

## Reporting a vulnerability
Email woodbetweenstudio@mail.grokbot.com with "SECURITY" in the subject. Please include the steps to reproduce, the affected screen or action, and any proof of concept. Please do not access data that is not yours, and give us a reasonable time to fix the issue before sharing it publicly. We acknowledge reports within 3 business days.

## How we handle reports
1. Acknowledge within 3 business days.
2. Reproduce the issue and rate its severity with CVSS.
3. Fix it, test it, and release a new app version.
4. Tell the reporter when the fix is released, and tell affected customers if the issue exposed their data.

## Fix timelines
We follow Atlassian's [Marketplace Security Bug Fix Policy](https://developer.atlassian.com/platform/marketplace/security-bugfix-policy/) for cloud apps. Confirmed vulnerabilities are fixed within:

| Severity | CVSS | Fix within |
| --- | --- | --- |
| Critical | 9.0 or higher | 10 days |
| High | 7.0 to 8.9 | 4 weeks |
| Medium | 4.0 to 6.9 | 12 weeks |
| Low | below 4.0 | 25 weeks |

## Secure development practices
- **Least privilege:** the app requests only the Forge scopes it needs, listed on [Security and data](security).
- **Access control:** reads and writes run as the signed-in user (`asUser`), so Jira's own issue permissions apply.
- **Input validation:** issue keys, decision ids, dates, statuses and text lengths are checked on the server; text is stored and shown as plain text.
- **No external services:** the app makes no outbound network calls and stores no secrets.
- **Dependency checks:** before each release we run `npm audit` (dependency scan) and static analysis (Semgrep) and review the results. GitHub Dependabot alerts are enabled on the source repository.
- **Testing:** automated unit tests cover validation, permissions and licensing behaviour.

## Incidents
Security incidents are handled under our [Security incident response plan](incident-response).

[Security and data](security) · [Privacy policy](privacy) · [Support](support)
