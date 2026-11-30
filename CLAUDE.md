# botsmith

botsmith.dev: a plain front door to the x402 data service at https://x402.botsmith.dev. Static
HTML on GitHub Pages, no build step. Read [README.md](README.md) for the service and [runbook/](runbook/README.md) for
operations. Registered in `byronxlg/management` as tier 3.

- The service is its own repo, `byronxlg/x402-services`. Work on it there; this repo only
  points at it. The page links to the service's own page, never to raw source.
- botsmith is not a public brand or a shelf of products (Byron, 2026-11-30). polymarket-tui,
  tryai and skillfold keep their own sites and are not on this page; `pages.yml` fails if one
  comes back.
- The x402 price list in `index.html` is data: every price sits in a `data-route` /
  `data-price` pair and `pages.yml` fails when one disagrees with the live catalog or when the
  catalog has more routes than the list. A catalog change means a one-line PR here.
- The palette is shared with the launch video in `brag/`; change them together or re-record.
  The video still opens on the old "Small, sharp software." tagline, which the page dropped on
  2026-11-30.
- DNS for the botsmith.dev apex, www and mail, and the SES identity behind
  `hello@botsmith.dev`, live in `byronxlg/x402-services` `infra/botsmith.tf`. Change them
  there, through that repo's GitHub Actions apply, never locally.
- Offer terms and prices are Byron's; changing them is his decision, not the operator's.
- No emojis, no em dashes, concise copy.
