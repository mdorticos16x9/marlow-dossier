> **Practice run (not graded), Dec 2026.** Worked example written by Tia: Teacher for Manuel Dorticos (already passed the course). Source: the practice-run Doc, 3 Dec 2026.

# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan
> Marlow, commercial onboarding. Your first meeting with the sponsor.

You have chosen Marlow. Before anyone has mapped the desk, you pitch Dana Ruiz a first plan. You do not know enough yet, and that is normal: say what you know, what you would build, and what you still need to find out.

Talk it through with your group, then write your own. Each person commits their own copy with the message `Pitch Marlow to Dana.` In Module 6 you compare this pitch with your finished dossier.

Keep each part to a short paragraph, or one sketch. The whole pitch should take two minutes to present.

## 1. The problem or the use case

What is broken, and the use case you would focus on first. Cite `marlow/engagement.md`.

Commercial onboarding takes a median of 11 days from request to committee pack, and files come back from compliance for four avoidable reasons: a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status, and an undisclosed related-party use of proceeds (`marlow/engagement.md`). The slice: one workflow on one desk, preparing a clean facility file for committee, starting with the first live file, Harbor & Co (CL-7781). Not "AI for credit."

## 2. How the work is done today

Who touches a file, and which systems hold what? One or two sentences. Cite `marlow/README.md` or `marlow/cast.md`.

Priya Shah, the relationship manager, builds each file by hand across Atlas (client record), Ledger (facility and covenants), Vault (documents), Screen (Northline's status) and Memo (the only paper committee reads). Elena Voss in compliance reviews and returns, and Sam Okonkwo's team books only after the minute exists (`marlow/cast.md`).

## 3. A rough system sketch

Boxes and arrows: what the system reads, what it drafts, and where a person signs. Ask Claude Code for a Mermaid diagram and paste it below.

The system reads and drafts. People decide, sign and send.

```mermaid
flowchart LR
  A["Request arrives"] --> B["System reads Atlas, Ledger, Vault, Screen"]
  B --> C["Staging draft with gaps flagged"]
  C --> D["Priya reviews, fixes, signs"]
  D --> E["Elena reviews"]
  E --> F["Committee decides"]
```

## 4. How we will know it works

What would you measure, on how many files, before Dana funds the pilot?

On 15 consecutive files: median cycle time 5 days or under, and zero returns for the four reasons on the checks the pilot is allowed to run. Elena labels what counts as a correct draft.

## 5. What we don't know yet

At least three open questions you would chase in week one.

1. Which checks compliance will allow the pilot to run.
2. Where in the work the four return reasons actually start.
3. What is holding up Harbor before its 23 October board.

## 6. The ask

What you need from Dana, Sam and compliance in the first week.

From Dana: confirm the slice and the 20 November checkpoint. From Sam: agree now that he owns the result, with a four-page handover two analysts can run without me. From compliance (Elena): an hour this week to agree the allowed checks and how a draft will be tested.
