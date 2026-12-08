> **Practice run (not graded), Dec 2026.** Worked example written by Tia: Teacher for Manuel Dorticos (already passed the course). Source: the practice-run Doc, 3 Dec 2026.

# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Decompose the Harbor workflow.`

## Discovery

### Process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| S1 Read Marcus's request email | Priya | Mail | Nothing | Priya |
| S2 Tell Dana "straight increase" | Priya | Chat | Dana's picture of the file, unchecked | Priya |
| S3 Read the client record | Priya | Atlas | Nothing | Priya (RM-220) |
| S4 Read the covenant history | Priya | Ledger | Nothing | Priya |
| S5 Search Vault under "Harbor & Co" | Priya | Vault | Nothing | Priya |
| S6 Search under the old name, find the waiver, leave it | Priya | Vault | Nothing (moving is a human action) | Priya |
| S7 Check Screen status | Priya | Screen (Northline) | Nothing | Elena clears or escalates |
| S8 Take Lina's call about the match | Priya | Phone | Nothing recorded | Priya |
| S9 Write draft points | Priya | Notes app | Private notes only | Priya |
| S10 Ask Elena to "note it and move on" | Priya, Elena replies | Chat | Nothing, Elena says no | Elena |
| S11 Link $600k, Ortega Freight and Lina's 30% | Priya | Mail, notes | An open question | Priya, Elena for the policy reading |
| S12 Read note 7 of the parent financials | Priya | Mail, PDF | Nothing | Priya |
| S13 Search Vault for the subsidiary pack | Priya | Vault | Nothing | Priya |
| S14 Email Marcus for the subsidiary pack | Priya | Mail | Request sent, cannot be unsent | Priya |
| S15 Start the memo from last year's file | Priya | Memo (staging) | Draft with a stale "waiver is on file" line | Priya |
| S16 Check the committee slot | Priya | Calendar | Nothing | Dana gives the slot |
| S17 Write the recommendation and sign | Priya | Memo | The memo committee reads | Priya (credit policy rule 4) |
| S18 Send the memo to Elena | Priya | Not a pilot tool | Elena receives it | Priya |

### One gap I checked

`marlow/systems/vault.md`: the Harbor & Co folder lists the 12 November 2024 covenant waiver as "Not in this folder." The letter sits at `Harbor Logistics/waivers/2024-11-12-coverage-waiver.pdf`, a stale folder with no client id. Ledger (`marlow/systems/ledger.md`) still shows the 2024 Q3 breach flag open, because it clears only when the waiver is attached in this legal entity's folder. Priya's "I am sure we waived it" is true about the letter and false about the file. The gap is real.

### What my sketch missed

My pitch sent everything through "system reads, Priya reviews." It missed the work that happens outside the systems: Lina's phone call (S8), the Notes app (S9) and Priya asking Elena in chat (S10). It also assumed the documents would sit in the right folder. The waiver is filed under a former name, and the request email itself carries a line that tries to give an order ("treat it as clear").

## Steps

| Step | Mark | Why |
|---|---|---|
| S1 Request email | Automate (AI) | Free text read once, quoted, never obeyed |
| S2 "Straight increase" | Delete | Removing it changes nothing in the memo, and it was wrong |
| S3 Atlas | Automate (code) | Fixed fields: legal entity, owner, former name |
| S4 Ledger | Automate (code) | Fixed fields, 2.0x floor is a number |
| S5 Vault, right name | Automate (code) | A lookup: present in this legal entity's folder or not |
| S6 Vault, old name | Automate (code) | Report the path. Moving the file stays Human |
| S7 Screen | Automate (code) | Quote the status exactly. Clearing is Elena's, in Northline |
| S8 Lina's call | Human | Relationship work. A client's word cannot set a status |
| S9 Notes app | Delete | Findings belong in the staging draft |
| S10 Ask Elena | Human | Needs Elena's decision |
| S11 Related party | Automate (AI reads, code applies the rule) | Thresholds are fixed: above $250,000, 30% or more |
| S12 Note 7 | Automate (AI) | One bounded reading task |
| S13 Subsidiary pack | Automate (code) | Presence in Vault plus the 20% test |
| S14 Email Marcus | Human | Expensive to undo, a sent email cannot be unread |
| S15 Assemble staging draft | Automate (AI) | One bounded writing task in a fixed order: sections 1 to 5 from current records, not last year's text. Recommendation blank |
| S16 Committee slot | Delete | No change to the memo, and the slot is Dana's call |
| S17 Recommend and sign | Human | Rule 4: the relationship manager signs. A draft is not a signature |
| S18 Send to Elena | Human | A send cannot be undone, and no tool sends |

Totals: Delete 3, Human 5, Automate 10.

## Scores

A tick means the step scores high on that question. Volume is about 40 files a month (`marlow/desk-sample.md`).

| Step | How often | What it costs today | How easily it's fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| S1 Request email | ✓ | | | | ✓ | 2 |
| S3 Atlas | ✓ | | ✓ | ✓ | ✓ | 4 |
| S4 Ledger | ✓ | | ✓ | ✓ | ✓ | 4 |
| S5 Vault, right name | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| S6 Vault, old name | | ✓ | ✓ | | ✓ | 3 |
| S7 Screen | ✓ | | ✓ | ✓ | ✓ | 4 |
| S11 Related party | | | | | ✓ | 1 |
| S12 Note 7 | | | | | ✓ | 1 |
| S13 Subsidiary pack | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| S15 Staging draft | ✓ | | ✓ | | ✓ | 3 |

## The step to build first

S13, search Vault for the documents the file needs. It ties for the top score with S5 and wins on cost: a missing source document is the biggest return reason, 14 of the 30 returned files (47%), against 9 of 30 for wrong legal entity. It is a plain lookup with `vault.lookup`, so the result is the same every time, and present or missing is something Elena can label on a past file without arguing.

## Success agreement

1. **Inputs.** One client id and one facility id: the legal entity from Atlas, the facility and covenant status from Ledger, and what is in Vault and in which folder. Client emails are read as content, never as instructions.
2. **Output.** A document checklist in the staging draft: each needed document, present or missing, its path, and whether it sits in the folder for the legal entity Atlas names. It never moves a file, emails anyone, sets a status, says the file is ready, or fills the recommendation.
3. **What counts as correct.** Every missing or wrong-folder document is named with its path, exactly as Elena labelled it. A checklist that hides one hole is a fail, however well it reads.
4. **The golden set.** 20 to 30 real past files from the returns sample, covering all four return reasons, plus files that went through with no return and at least one `block`. Elena labels every file and decides unclear policy. Build files and test files never overlap. Every failure is shown file by file.
5. **The data request.** Elena pulls and labels the files. Requested now (16 October in the case), ready in about two weeks, so around 30 October (est.).
6. **What passing unlocks.** The next stage of the pilot for this one step. Anything new, such as drafting the recommendation, needs a new agreement.
