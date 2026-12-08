> **Practice run (not graded), Dec 2026.** Worked example written by Tia: Teacher for Manuel Dorticos (already passed the course). Source: the practice-run Doc, 3 Dec 2026.

# Practical

> Module 6 · Write a handover pack the owner can run · second clock
> Same seven headings. A case your instructor hands you in the room.

This case is not in the repo. Do not import Marlow's vendor, Marlow's policy line, or Marlow's cast.

Commit this file with the message `Write the unseen practical.`

> Stand-in case: this practice answer is for a made-up case (Larkspur Water), not the instructor's unseen case.

**Practice case (invented).** **Larkspur Water**, a regional water utility. The billing desk issues customer refunds for meter misreads: about 2,400 a month. Last quarter the revenue assurance team reversed 18% of refunds in audit, on a sample of 200 reversed refunds: meter photo missing (80), refund posted to a previous occupant's account (50), refund over $500 without a supervisor approval (40), duplicate refund on the same misread (30). The 50 previous-occupant refunds came from 31 different billing agents. Systems: MeterBase (meter reads and photos), CustomerHub (accounts and occupancy history), Payout (issues the refund: `refund.issue`, which moves money and cannot be pulled back). People: Tom Reyes, billing supervisor on shift, who uses the draft; Grace Lindqvist, billing operations manager; Joel Park, revenue assurance; Mara Chen, VP of customer operations, sponsor. The engagement letter: one embedded engineer, ends Friday 29 January 2027, owner is Grace Lindqvist if two agents can run the runbook unaided. Target: audit reversals under 3% on 100 consecutive refunds.

**Runbook.** For each refund request: read the meter read and photo from MeterBase and the account and occupancy history from CustomerHub, then build a staging refund draft that lists blockers first. Stop and send to Joel Park when the meter photo is missing, the occupancy dates do not match the misread period, the amount is over $500, or a refund already exists for the same misread. Agents never issue a refund from the draft; a person issues it in Payout. When the draft is off, agents work the refund by hand as they do today.

**Owner.** The owner is not the person on shift: **Grace Lindqvist**, billing operations manager, named in the letter on the condition that two agents can run the runbook unaided. Tom Reyes, the supervisor on shift, uses the draft and approves refunds over $500. He is not the owner.

**Evals.** A set of real past refunds labelled by Joel Park, covering all four reversal reasons plus refunds that passed audit. Pass means every blocker Joel labelled appears in the draft, zero misses, reviewed refund by refund. The sponsor's number: reversals under 3% on 100 consecutive refunds. Joel updates the expected blockers when policy changes, not the model.

**Access review.** The irreversible verb stays off the list: no `refund.issue`, and no writes to CustomerHub or MeterBase. Allowed: read the meter read and photo, read the account and occupancy history, write a staging draft. Signers: Joel Park signs the audit rules, Grace Lindqvist signs the off switch, Mara Chen signs the spend.

**Off switch.** Grace Lindqvist turns the draft off the same day, by removing the service account's access, without the model agreeing. That hour, agents return to the manual refund process. Mara Chen is told only if a wrong refund was issued.

**End date.** Friday 29 January 2027, written in the pack. After that the engineer is gone.

**Platform note.** Bigger than the one file: 50 refunds posted to a previous occupant's account came from 31 different agents, so it is a system pattern, not a training issue. The product should absorb an occupancy-date check (match the misread period to the account holder for those dates) for any billing customer. The $500 supervisor line stays in Larkspur's runbook, because it is their policy.
