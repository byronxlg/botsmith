---
project: botsmith
reviewed: 2026-12-19
---

# Who to tell

Byron, over Telegram, through the management operator. Nobody else.

## Who

| Who | For what | How | How soon |
| --- | --- | --- | --- |
| Byron | An offer or a price change; a credential; a sandbox error from SES (the account changed); a direction that is his | Telegram, through the operator (`management/bin/tg`) | by severity, below |
| Nobody else | - | - | - |

## How loud

Tier 3: nothing here is louder than SEV3 (management `docs/standard.md`).

| What happened | Severity | Who is told |
| --- | --- | --- |
| https://botsmith.dev/ does not answer 200 (H1) | SEV3 | Byron once, then on the daily board |
| The latest `pages.yml` run failed (H7) and the fix is not a link or a catalog price | SEV3 | Byron once, then on the daily board |
| `hello@botsmith.dev` does not send, or replies to it bounce | SEV3 | Byron once, then on the daily board |

## What is not a reason to tell anyone

- A broken external link (`BROKEN <code> <url>`): fix it in a PR
  ([deploy.md](deploy.md#when-an-external-link-breaks)).
- The price list drifted from the catalog (`DRIFT`, `ROUTES`): a one-line PR
  ([deploy.md](deploy.md#when-the-x402-catalog-changes)).
- The site is down or stale and a redeploy, the Pages settings or the x402-services deploy
  restores it ([diagnose.md](diagnose.md#the-site-is-down-or-stale)).
- Everything is fine. Healthy is silent.
