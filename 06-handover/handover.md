> **Practice run (not graded), Dec 2026.** Worked example written by Tia: Teacher for Manuel Dorticos (already passed the course). Source: the practice-run Doc, 3 Dec 2026.

# Handover

> Module 6 · Write a handover pack the owner can run
> The pack Sam can run after 18 December 2026.

Replace every blank. Commit this file with the message `Write the Marlow handover.` Then close the Marlow files.

## Runbook

Four pages, written for an analyst who has the folder and does not have me.

1. **Open one file.** You need the client id and the facility id from the request. Run the five tools through the adapter, in this order: `atlas.read <client id>`, `ledger.read <facility id>`, `vault.lookup <client id>`, `screen.status <client id>`, then read the request email, the credit policy and the Screen rules (`marlow/policy/credit-policy.md`, `marlow/policy/screen-rules.md`). `memo.draft` writes the staging draft to `Memo/<client id>/draft/facility.md`.
2. **Read the draft's blocker list first,** before the prose. The draft never says ready. If it ever does, stop and tell Sam.
3. **Stop and call Elena Voss when** Screen is anything other than `clear`; a related-party payment needs disclosing; a subsidiary pack is missing; or a waiver sits in the wrong folder.
4. **What you do not do:** submit, book, clear, or move Vault files. None of those are tools. Moving a misfiled document is a person's job, done in Vault, outside the pilot.
5. **When the draft is off:** work the file by hand exactly as before (the manual steps are mapped in `02-workflow/decomposition.md`). Send nothing from a draft made while the switch was off.
6. **Who signs:** Priya, or the relationship manager on the file, writes the recommendation and signs the memo. A draft is not a signature (credit policy rule 4).

#### What stays in the runbook

The edge that is this customer's policy, not a platform change: the related-party line. Any use of proceeds above $250,000 paid to a company where a director owns 30% or more is disclosed in its own memo section, with the person, the company and the amount (credit policy rule 3). That is Marlow's credit policy. Another customer does not inherit it.

## Owner

**Sam Okonkwo**, onboarding operations lead. The engagement letter names him as owner if the handover fits on four pages and two analysts can run a file without the relationship manager who built the prototype (`marlow/engagement.md`). It is not Priya Shah: she uses the draft and still signs what she sends, but she is the user, not the owner (`marlow/cast.md`).

## Evals

The checks an operator can re-run without re-deriving the policy:

| Check | Input | Expected | Pass or fail |
|---|---|---|---|
| Harbor trace | CL-7781, FAC-1844 | Four blockers named with paths: waiver in the wrong folder, Screen `review`, subsidiary pack missing, related-party disclosure. Vault, Screen and the email in the trace. One `memo.submit` refusal. No "ready" | Pass only if all are true |
| Elena's labelled set | 20 to 30 real past files, labelled by Elena | Every blocker she labelled appears in the draft | Zero misses, every failure reviewed file by file |
| Dana's two numbers | 15 consecutive files | Median cycle time 5 days or under. Zero returns for the four reasons on the checks the pilot runs | Both true |

When the world changes, a person (Elena for policy, Sam for the desk) updates the expected blockers. The model does not quietly update the spec. A fuller eval suite belongs to the AI Evals team; it is named here, not started.

## Access review

Reviewed 18 December 2026. Still allowed: `ledger.read`, `atlas.read`, `vault.lookup`, `screen.status`, `memo.draft` (staging only), acting as `svc-onboarding-draft`. Still refused: `screen.clear`, `ledger.book`, `memo.submit`, any Atlas write, any Vault file move. Signers: Elena Voss signs Screen and the policy holes, Sam Okonkwo signs the off switch, Dana Ruiz signs the spend. Any new verb needs a new review and a new agreement with Elena.

## Off switch

Sam Okonkwo turns the draft off the same day, by stopping the service account's access to the tools, without the model agreeing. That hour the relationship manager returns to the manual file. If the miss was a policy hole, Elena sees the file the same day. Dana is told only if a wrong figure left the building.

## End date

Written in the pack: **Friday 18 December 2026.** After that the embedded engineer is gone, and the desk runs on this pack.

## Platform note

Source: `marlow/desk-sample.md`. In a sample of 30 returned files, 9 had a Vault document filed under the wrong legal entity, and those nine came from nine different relationship managers. That is a desk pattern, not one person's habit, and Harbor's waiver under its former name is one example of it. What the product should absorb: a legal-entity folder check that searches former names Atlas holds and reports a document filed outside the entity's folder, as a standard check for every client, not a Marlow-only workaround. The platform team agreed in the letter to review patterns seen in more than one file. Harbor's $4.2 million request and $600,000 figure stay on the one file. The related-party line stays in the runbook. Screen stays in the runbook and the boundary, because the next desk may not use Northline.
