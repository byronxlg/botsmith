# botsmith

This repo is https://botsmith.dev/: a plain front door to the x402 data service at
https://x402.botsmith.dev, with its price list and the ways an agent connects to it. Plain HTML, one CSS file, one small JS file, one vendored font, no build step.
Deployed to GitHub Pages by `.github/workflows/pages.yml` on every push to `main`; custom
domain `botsmith.dev` (`CNAME`). The same workflow checks every pull request (local refs,
external links, the x402 price list against the live catalog, and that the page carries only
the data service) and runs weekly.

[![botsmith in 20 seconds](https://botsmith.dev/assets/brag.jpg)](https://botsmith.dev/assets/brag.mp4)

The launch video: an agent calls x402.botsmith.dev, pays USDC on Base, gets the answer.

## On the page

| service | what | where | repo |
| --- | --- | --- | --- |
| x402 data services | pay-per-call market signal for agents (x402, USDC on Base); listed in the x402 Bazaar, browsable on [Agentic Market](https://agentic.market/services/x402-botsmith-dev) | x402.botsmith.dev | `byronxlg/x402-services` (private) |

The service is its own repo with its own secrets, Terraform state, deploy identity, runbook and
management registration. This repo only points at it: its facts (routes, prices) come from the
service, and the price list is checked against the live catalog by the workflow on every change
and weekly. polymarket-tui, tryai and skillfold left this page on 2026-11-30; their own sites and
addresses under botsmith.dev are unchanged and owned by their own repos.

## Shared infrastructure

- DNS for the botsmith.dev apex, `www`, and mail, plus the SES identity behind
  `hello@botsmith.dev`, live in `byronxlg/x402-services` `infra/botsmith.tf` because that zone
  was first managed there. Change them there, through that repo's GitHub Actions apply. New
  services add their own records from their own state.
- Mail: `hello@botsmith.dev` sends through SES. Inbound is Cloudflare Email Routing on the
  zone, forwarding to Byron's Gmail.
