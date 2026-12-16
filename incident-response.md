# Security incident response plan: Decision Trail

*Wood Between Studio. Version 1.0, December 16, 2026.*

This plan describes how Wood Between Studio, a one-person studio, responds to a security incident or a reported vulnerability in the Decision Trail app for Jira Cloud. It follows Atlassian's [App security incident management guidelines](https://developer.atlassian.com/platform/marketplace/app-security-incident-management-guidelines/).

## Scope and what counts as an incident
- Any actual or suspected unauthorized access, use, disclosure, change or destruction of customer or end-user data connected with Decision Trail.
- A security compromise of the app, its source code, or the accounts used to build and publish it (Atlassian developer account, GitHub).
- Any issue caused by the app that materially degrades Atlassian systems.

Decision Trail runs entirely on Atlassian Forge and stores data only in Forge hosted storage. Wood Between Studio runs no servers and receives no customer data, so most incidents would involve the app code, the accounts above, or a vulnerability reported by Atlassian, a customer or a researcher.

## Contacts
- **Security contact:** Wood Between Studio, woodbetweenstudio@mail.grokbot.com (subject "SECURITY"). Monitored on business days, US Central time.
- **Atlassian:** report incidents through an app security incident ticket on the Developer and Marketplace Support portal (https://ecosystem.atlassian.net), and track vulnerabilities in the Atlassian Marketplace Security (AMS) project.

## Steps
1. **Detect and record.** An incident may come from a customer or researcher email, an AMS ticket, a GitHub Dependabot alert, or our own review. Record the date and time, the source, and what was reported.
2. **Assess and triage.** Confirm whether it is real, identify the affected component, and rate severity using CVSS (Critical 9.0+, High 7.0-8.9, Medium 4.0-6.9, Low below 4.0). Decide whether any end-user data could be affected.
3. **Contain.** Stop further exposure as fast as possible: for example rotate or revoke affected credentials, remove a vulnerable release by publishing a fixed version, or ask Atlassian about temporarily delisting the app.
4. **Notify Atlassian.** For a security incident, notify Atlassian promptly and no later than 24 hours after becoming aware, with whatever information is available, and send updates as Atlassian requests. Include the incident type and scope, possible impact on end-user data, containment so far, expected fix time, and the security contact.
5. **Fix.** Fix confirmed vulnerabilities within Atlassian's Marketplace Security Bug Fix Policy timelines for cloud apps: Critical within 10 days, High within 4 weeks, Medium within 12 weeks, Low within 25 weeks of being reported or triaged. Run the automated tests, `npm audit` and a static analysis scan before release.
6. **Notify customers.** Where customers are affected, notify them, normally within 72 hours of identifying the incident, using Atlassian's incident or vulnerability communication templates: what happened, what data was involved, what we did, and what they should do.
7. **Recover and review.** Confirm the fix is deployed and the issue is closed, then write a short post-incident review (cause, timeline, impact, what changes prevent a repeat) and update this plan if needed. Share findings with Atlassian if asked.

## Preparation
- Source code is kept in a private GitHub repository, with GitHub Dependabot alerts enabled.
- Dependencies are checked with `npm audit` and the code with static analysis before each release.
- This plan is reviewed at least once a year and after any incident.

[Security and data](security) · [Security policy and bug fix policy](security-policy) · [Support](support)
