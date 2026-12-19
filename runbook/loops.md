---
project: botsmith
reviewed: 2026-12-20
loops: []
kill_switch: "none needed: no model runs on a schedule here"
---

# Agent loops

No loop runs in this project: nothing here starts a model on a timer. The Monday `pages.yml` run
only checks links and prices. Agents act on the repo from outside, as the management operator or
in a session a person starts, and this page says how far each may go.
[escalation.md](escalation.md) turns the levels into what Byron is told, asked or handed.

## Calibration

This project's pairing, read before any shared-state or irreversible action (management
`docs/standard.md` "Calibration"). Only departures from the default have a row.

Default pairing: G0 at O0-O1, G1 at O1-O2, G2 at O3-O4, G3 at O4-O5, or O6 when a person could
not catch the mistake in time. An action with no row below takes the default. A request from
Byron that names the action is the yes for that action only.

| Action | Grade | Default | Here | Direction | Enforced by | Why | Granted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Open a PR here and merge it once the `check` job is green; every push to `main` publishes the site (`pages.yml`). Not for an offer, a price or its terms, or what the page says and how it looks (rows and note below) | G2 | O3-O4 | O2 | looser | `pages.yml` `check` job on the PR (local links, external links, price list against the live catalog, front-door check); `main` is not protected, so "only when green" is instruction only | reverting the commit is the undo; a static page, no stored data | Byron, 2026-10-08, "you can merge freely" |
| Restore the site: put the Pages settings back with `gh api -X PUT`, or re-run the x402-services deploy to recreate the DNS, DKIM and mail-routing records ([diagnose.md](diagnose.md#the-site-is-down-or-stale)) | G3 | O4-O5 | O2 | looser | the Pages settings are read back with H1 and H3; the deploy is x402-services's only apply path (its own [Calibration](https://github.com/byronxlg/x402-services/blob/main/runbook/loops.md#calibration)) | the runbook rows are the pre-approval; records are Terraform, so a rerun puts them back unchanged | Byron, 2026-08-31, "do whatever it takes to get them back up and running" (management D12) |
| Change an offer, a price or its terms ([deploy.md](deploy.md#changing-an-offer)) | G3 | O4-O5 | O6 unless Byron named the change | tighter | instruction only | the offer is Byron's alone | floor; the runbook already says propose, do not merge |
| Create, rotate, revoke or delete a credential (the SES sender uses Doppler admin keys) | G3 | O4-O5 | O6 | tighter | instruction only: a session's shell reaches the Doppler admin keys | irreversible; may be in use elsewhere | house rule; floor |
| Spend: a paid plan or any billed service | G3 | O4-O5 | O6 | tighter | no card or billing login in reach | Byron's money | floor |

Held at the default, not loosened: changing what the page says or how it looks (hero, copy,
layout), adding or removing a route or suite from the price list, and re-recording the launch
video. Visitors see it at once and no words of Byron's are recorded for doing it unasked, so it is
asked first.
