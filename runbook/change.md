---
project: botsmith
reviewed: 2026-12-19
merge_rule: merge when CI is green; an offer or price change is Byron's
---

# How to make a change

A change is a PR to `byronxlg/botsmith`. There is no build. The merge deploys the site:
[deploy.md](deploy.md).

## Where to work

A branch or worktree off `main`. The site is `index.html`, `404.html` and `assets/` at the repo
root; `brag/` holds the launch video sources. The x402 service itself is
`byronxlg/x402-services`: work on it there. DNS for botsmith.dev and the SES identity behind
`hello@botsmith.dev` are in that repo's `infra/botsmith.tf` and change through its GitHub
Actions apply, never locally.

## Check before it goes up

```sh
python3 -m http.server   # in the checkout, then open / at 390px and 1366px in a browser
```

There is no local command for what CI runs. The `check` job in `.github/workflows/pages.yml`
runs on the PR: local links and assets, external links, the price list against the live x402
catalog, and the front-door check.

## Getting it in

PR, merge when `check` is green. No emojis, no em dashes, concise copy. Offer terms and prices
are Byron's decision: propose the diff, do not merge it. Who to tell:
[escalation.md](escalation.md).

## Things that are risky to change

- The price list in `index.html` is data. Every price sits in a `data-route` / `data-price`
  pair and `check` fails when one disagrees with the live catalog or the catalog has more
  routes than the list. A catalog change means a one-line PR here
  ([deploy.md](deploy.md#when-the-x402-catalog-changes)).
- The page is only the front door to the data service. polymarket-tui, tryai and skillfold keep
  their own sites; `check` fails if one is named on the page again.
- The palette is shared with the launch video in `brag/`: change them together or re-record.
- An external link check is never silenced for a host; fix the link or drop the reference.
