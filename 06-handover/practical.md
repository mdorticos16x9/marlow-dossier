# Practical

> Module 6 · Write a handover pack the owner can run · second clock
> Same seven headings. A case your instructor hands you in the room.

This case is not in the repo. Do not import Marlow's vendor, Marlow's policy line, or Marlow's cast.

Commit this file with the message `Write the unseen practical.`

> Note: The instructor's unseen in-class Keel practical case is distributed live in class and is not included in the repo or local course files. Below is a complete seven-heading handover written on a stand-in utility case (**Larkspur Water**) to demonstrate the same structure and judgment without importing Marlow's vendor, policy, or cast. Replace with the live in-class case if submitting a live practical.

**Stand-in case summary (Larkspur Water).** Regional water utility billing desk issuing ~2,400 meter-misread customer refunds per month. Revenue assurance reversed 18% in audit (200-file sample: 80 missing meter photo, 50 refunded to previous occupant across 31 different agents, 40 over $500 without supervisor approval, 30 duplicate refunds). Systems: MeterBase (reads/photos), CustomerHub (accounts/occupancy), Payout (`refund.issue`, irreversible). People: Tom Reyes (billing supervisor on shift, daily user), Grace Lindqvist (billing operations manager, named owner), Joel Park (revenue assurance), Mara Chen (VP customer operations, sponsor). Engagement ends Friday 29 January 2027. Target: audit reversals under 3% on 100 consecutive refunds.

## Runbook

For each refund request: read the meter read and photo from MeterBase and the account and occupancy history from CustomerHub, then build a staging refund draft that lists blockers first. Stop and send to Joel Park when the meter photo is missing, the occupancy dates do not match the misread period, the amount is over $500, or a refund already exists for the same misread. Agents never issue a refund from the draft; a person issues it in Payout. When the draft is off, agents work the refund by hand as they do today. The $500 supervisor approval rule stays in Larkspur's runbook because it is company-specific policy.

## Owner

**Grace Lindqvist**, billing operations manager, named in the engagement letter on the condition that two agents can run the runbook unaided. The owner is not the person on shift: Tom Reyes, the billing supervisor on shift, uses the draft and approves refunds over $500, so he is the user, not the owner.

## Evals

A golden set of real past refunds labelled by Joel Park, covering all four reversal reasons plus refunds that passed audit. Pass means every blocker Joel labelled appears in the draft, with zero misses, reviewed refund by refund. The sponsor's target: audit reversals under 3% on 100 consecutive refunds. Joel updates the expected blockers when policy changes, not the model.

## Access review

The irreversible verb stays off the list: no `refund.issue`, and no writes to CustomerHub or MeterBase. Allowed: read meter reads and photos from MeterBase, read account and occupancy history from CustomerHub, and write a staging draft under a dedicated service account. Signers: Joel Park signs the audit rules, Grace Lindqvist signs the off switch, and Mara Chen signs the spend.

## Off switch

Grace Lindqvist turns the draft off the same day by revoking the service account's access, without the model agreeing. That hour, agents return to the manual refund process. Joel Park reviews any policy miss the same day. Mara Chen is told only if a wrong refund was actually issued.

## End date

**Friday 29 January 2027**, written in the pack. After that date the embedded engineer is gone and the desk runs on this pack.

## Platform note

Bigger than one file: 50 refunds posted to a previous occupant's account came from 31 different billing agents, so it is a systemic pattern rather than an individual training issue. The core product should absorb an occupancy-date check (matching the misread period to the account holder for those exact dates) for any billing customer. The $500 supervisor approval threshold stays in Larkspur's runbook because it is local policy.
