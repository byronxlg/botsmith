---
project: botsmith
reviewed: 2026-12-20
---

# Who to tell

Byron, over Telegram, through the management operator, and nobody else. Whether he is told
nothing, told after, asked first or handed the thing depends on how bad a mistake in the next
action would be, not on how alarming the symptom looks. The graded rows for this repo are in
[loops.md](loops.md#calibration).

## Who

| Who | For what | How | How soon |
| --- | --- | --- | --- |
| Byron | Steps 2 to 4 of the ladder below. An offer or a price change; a credential; a sandbox error from SES (the account changed); a direction that is his | Telegram, through the operator (`management/bin/tg`) | by step and severity, below |
| Nobody else | - | - | - |

## The ladder

Grade the next action, not the symptom: the worst of undo, reach and stakes decides (G0 to G3).

| Step | The action is | Here that means | What Byron gets |
| --- | --- | --- | --- |
| 1. Act | G0 or G1: nothing outside changes, or it is cheap to undo; or a grant that says unasked | run H1 to H7, read `gh run list` and the failed log ([site down](diagnose.md#the-site-is-down-or-stale)), read the SES identity and DNS, a loopback test mail from SES to `hello@` (it lands in Byron's own inbox, [mail](diagnose.md#hellobotsmithdev-does-not-send)), open a PR | nothing; the run history and the PR are the record |
| 2. Act, then tell | G2, or G3 with a grant in [Calibration](loops.md#calibration) | fix a broken link or mirror a moved catalog price in a PR and merge it once the `check` job is green ([link](deploy.md#when-an-external-link-breaks), [price](deploy.md#when-the-x402-catalog-changes)); put the Pages settings back with `gh api -X PUT` ([site down](diagnose.md#the-site-is-down-or-stale)); re-run the x402-services deploy to recreate DNS, DKIM or the mail rule ([site down](diagnose.md#the-site-is-down-or-stale), [mail](diagnose.md#replies-to-hellobotsmithdev-bounce)) | one line after: what broke, what was done, how to undo it |
| 3. Ask first | G2 or G3 with no grant | a restore step that is not in [diagnose.md](diagnose.md); a change to how the page looks or what it says that Byron did not ask for; re-recording the launch video | one ask, shaped as below; work that does not hang on the answer carries on |
| 4. His alone | the floor | an offer, a price or its terms ([changing an offer](deploy.md#changing-an-offer): propose the diff, do not merge it); any credential; a sandbox error from SES; spending; retiring the site | evidence and the one decision; the operator never does it, reply or no reply |

## What moves an action up a step

- The cause is not known, or the runbook step was tried and did not work.
- The fix is not written in [diagnose.md](diagnose.md).
- The same failure for the third time in 30 days: step 2 at least, even when step 1 fixed it.
- Many small actions adding up: a fourth redeploy or revert in one incident is asked, not done.
- A catalog change that adds or removes a route or suite, rather than moving a price: that is an
  offer, so it is step 4 even though the check says `ROUTES`.

## What an ask says

One decision per message, in this order:

1. The decision, answerable in a word.
2. What happens on yes and on no, and whether each can be undone.
3. How sure the operator is of the cause, and what it has not checked.
4. How it got here: what was seen and what was already tried.
5. One link to check it without trusting the operator (the run, the PR, the page).
6. What happens with no reply. That is always the safe side: nothing at step 3 or 4 is done
   because time ran out.

> NEED botsmith The x402 catalog now has a new suite of 4 routes at 2 cents each, and the price
> list on botsmith.dev fails its weekly check until it shows them. List them? Yes: a PR adds the
> rows and merging it puts them live in about a minute; a revert removes them. No or no reply:
> the weekly check stays red and the site is unchanged. Sure of the cause (the run says
> `ROUTES: catalog has 24, the price list shows 20`); not checked: whether you want the suite
> public yet. Run: https://github.com/byronxlg/botsmith/actions

## How loud, and how often again

Tier 3: nothing here is louder than SEV3 (management `docs/standard.md`). Each row is a check in
[health-check.md](health-check.md); the re-ask cadence is the fleet's (management
`docs/authority.md` "Escalation").

| What happened | Severity | First line | Again |
| --- | --- | --- | --- |
| https://botsmith.dev/ does not answer 200 (H1, [diagnose](diagnose.md#the-site-is-down-or-stale)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |
| The latest `pages.yml` run failed (H7) and the fix is not a link or a catalog price ([diagnose](diagnose.md#the-site-is-down-or-stale)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |
| `hello@botsmith.dev` does not send, or replies to it bounce ([send](diagnose.md#hellobotsmithdev-does-not-send), [bounce](diagnose.md#replies-to-hellobotsmithdev-bounce)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |

## What is not a reason to tell anyone

- Anything at step 1.
- A broken external link (`BROKEN <code> <url>`): fix it in a PR
  ([deploy.md](deploy.md#when-an-external-link-breaks)).
- The price list drifted from the catalog (`DRIFT`, `ROUTES`) where a price moved: a one-line PR
  ([deploy.md](deploy.md#when-the-x402-catalog-changes)).
- The site is down or stale and a redeploy, the Pages settings or the x402-services deploy
  restores it ([diagnose.md](diagnose.md#the-site-is-down-or-stale)).
- Everything is fine. Healthy is silent.

## Is it working

Read at the weekly fleet review, from the Telegram outbox and the `pages.yml` run history:

| Count | Acts when |
| --- | --- |
| Asks sent, and how many got a yes | the same ask answered yes three times: propose the looser row |
| Step 2 actions that had to be undone | one: tighten the row to step 3 |
| Lines sent for a red run or a non-200 that was not an outage | any: fix the check |
| Time from the failure to the first line, against time to harm | longer than the weekly check allows and visitors saw an error: the failure needs its own signal |
