---
project: botsmith
reviewed: 2026-12-23
---

# How to tell it's working

| id | check | healthy | where |
| --- | --- | --- | --- |
| H1 | `curl -sI https://botsmith.dev/` | 200, `content-type: text/html` | anywhere |
| H3 | `gh run list -R byronxlg/botsmith --limit 1` | last Pages run `success` | GitHub |
| H4 | `dig +short botsmith.dev A` | the four GitHub Pages IPs 185.199.108-111.153 | anywhere |
| H5 | `aws sesv2 get-email-identity --email-identity botsmith.dev --region ap-southeast-2` | `VerifiedForSendingStatus: true`, DKIM `SUCCESS` | read-only, Doppler global |
| H6 | `_dmarc.botsmith.dev` TXT | `v=DMARC1; p=none;` | anywhere |
| H7 | `gh run list -R byronxlg/botsmith --workflow pages.yml --limit 1` | the latest run (push, PR or the Monday schedule) `success`; a scheduled failure means a link rotted or the x402 price list drifted from the catalog | GitHub |

## Actions

What the project does for a person, and what reads whether real uses of it would fail. Nothing
is rehearsed: no mail is sent on a timer (management D156).

| Action | What reads it | Red when | Cannot prove |
| --- | --- | --- | --- |
| Mail to `hello@botsmith.dev` forwards (Cloudflare Email Routing, declared in x402-services `infra/botsmith.tf`) | x402-services [`action-check.yml`](https://github.com/byronxlg/x402-services/blob/main/.github/workflows/action-check.yml), hourly: two GETs of the zone's routing settings and rules ([its Actions table](https://github.com/byronxlg/x402-services/blob/main/runbook/health-check.md#actions)) | routing on the zone is not enabled and `ready`, or the rule for the address is missing, disabled or does not forward: an `action-alert` issue in x402-services and one Telegram line; recovery [F9](https://github.com/byronxlg/x402-services/blob/main/runbook/diagnose.md#f9-mail-to-hello-is-not-forwarded) | that a message arrives: the destination address's verification is account-level and dashboard-only |

Healthy is silent. A failed Pages run or a non-200 on H1 is the only thing worth a message.
