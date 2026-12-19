---
project: botsmith
tier: 3
owner: byron
lifecycle: production
reviewed: 2026-12-20
---

# botsmith runbook

botsmith.dev is a static front door to the x402 data service: its price list, how an agent
connects to x402, and the launch video. If it stops, nothing else stops: x402.botsmith.dev
keeps running. Tier 3 - no data, rebuilt from the repo in one push.

## Where it runs

GitHub Pages, deployed by `.github/workflows/pages.yml` on every push to `main`. DNS (apex
A/AAAA to GitHub, `www`) and the SES sender identity for `hello@botsmith.dev` are managed in
`byronxlg/x402-services` `infra/botsmith.tf`. Inbound mail for the domain is Cloudflare Email
Routing on the botsmith.dev zone.

## Objectives

| id | symptom | target | check |
| --- | --- | --- | --- |
| H1 | https://botsmith.dev/ serves the front door | 200 within 7 days of a break | `bin/fleet health` URL probe |

## Files

| File | |
| --- | --- |
| [change.md](change.md) | How to make a change |
| [deploy.md](deploy.md) | How to release it |
| [health-check.md](health-check.md) | How to tell it's working |
| [diagnose.md](diagnose.md) | How to find what's wrong |
| [escalation.md](escalation.md) | Who to tell |
| [loops.md](loops.md) | How far an agent may go here |

Reference: [dependencies.md](dependencies.md) (what it needs), [incidents/](incidents/) (what
went wrong before).
