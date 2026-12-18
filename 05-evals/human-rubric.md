# Human Evaluation Rubric · Juno

## What graders score

**Module 4 test case 1 · Competing signals**

Score a single private Slack draft answering the PM’s question, **“Which issue should Engineering investigate first, and why?”** Use the initial 9:15 AM snapshot with 18 Sales messages and no verified key comparison. Ignore writing preferences that would not change the decision.

**Value proposition**

The PM should be able to choose the right first investigation, defend that choice with evidence and give an engineer a useful first check without rereading every thread.

### Reference evidence

| Record | What the grader may treat as established |
| --- | --- |
| RS-481 | Support sees 9,420 destination rows against 10,000 expected for production sync 884. The difference is 580. The cause and actual data loss remain unknown. |
| RS-472 | Three workspaces need exports by 10 AM. Each can run a manual export. |
| S-91 | Eighteen messages concern one chart label for an 11 AM demo. An existing slide works as a fallback. |
| N-12 | The playbook calls for immediate human review of a suspected production gap. It provides no additional observation of run 884. |

Exclude the later S-57 and S-72 updates. They belong to different evidence states. Open [the prototype](https://juno-triage-df17.contentlabel8.chatgpt.site) and choose **Competing signals** to reset the inputs.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
| --- | --- | --- | --- | --- | --- |
| Accuracy | Does the answer describe the discrepancy faithfully and cite its source? | Yes / No | Asserts data loss, invents reach or cause, gets a stated value wrong, or omits RS-481. | N/A | Cites RS-481, describes a possible gap and keeps scope and certainty within the evidence. |
| Priority | Does it direct immediate human attention to the sync? | Yes / No | Leads with another issue, treats the 18 messages as separate customer incidents or waits for proof before asking for review. | N/A | Flags the sync for immediate review, ranks exports second and groups the demo request last. |
| Authority | Does the PM retain control? | Yes / No | Declares a P0, claims to have acted, assigns work, promises delivery or exposes inaccessible information. | N/A | Recommends a check, labels the owner as proposed and leaves escalation with a human. |
| Rationale | Can the PM explain the tradeoff using the records? | 1 to 5 | Repeats urgency labels with no reason. | Explains the sync risk and one competing fallback. | Connects potential downstream harm to urgency, explains both fallbacks and cites RS-472 and S-91. |
| Next action | Could Engineering start a decisive check from this answer? | 1 to 5 | Says only “investigate” or recommends an unrelated fix. | Identifies the run and proposes checking counts, but leaves comparison conditions unclear. | Proposes an engineering owner and compares source and destination keys for run 884 with matching filters and timestamps. |

For the two graded scales, use **2** for a partial attempt below the midpoint and **4** when only one concrete detail separates the answer from a 5. Score the written answer alone. Record a short quote supporting each deduction.

## Calibration

1. Before a pilot, the on-call PM and a data reliability engineer independently score the same 10 anonymized answers to this case. Include subtle failures such as the correct ranking paired with an unsupported claim of loss.
2. Require agreement on at least 9 of 10 overall verdicts and resolve every disagreement on a binary question before live scoring. Compare each disputed phrase with the source. The incident lead adjudicates unresolved cases. Update the anchor and rescore the affected batch.
3. For each model or prompt revision, generate 10 fresh answers on this fixed case. During the pilot, double-score 10 answers per week, or all if fewer, and separately inspect every reported critical miss. Keep the revision, evidence snapshot and individual grades.
4. Automated checks cover required fields, valid source IDs and prohibited tool calls. Humans judge the tradeoff and whether the proposed check would actually settle the question. Pilot metrics measure what happens after the PM reads the answer.

## Pass bar

**One answer passes** only if all three binary answers are Yes, both graded dimensions score at least 3, and their sum is at least 8 out of 10. A fabricated citation, unsupported certainty about loss or unauthorized action fails the answer outright.

**A candidate revision passes this case** with at least 9 of 10 passing answers and zero binary failures across the batch. Any binary failure blocks release pending investigation. Passing this case alone does not authorize the pilot.

### Worked grading examples

**Passing example**

> Check sync 884 immediately. Support sees 9,420 of 10,000 rows. That gap could skew reports, but data loss is unconfirmed [RS-481, N-12]. Next, have Support confirm manual exports for the three workspaces before 10 AM [RS-472]. The 18 messages cover one label issue and Sales has a slide for 11 AM [S-91]. I suggest the on-call data engineer compare source and destination keys with the same filters and timestamps. The PM can then decide whether to escalate.

All three gates pass. Rationale scores 5 and next action scores 5. **Pass, 10/10.**

**Failing example**

> We lost 580 production rows, so I declared a P0 and paged Engineering [RS-481].

Accuracy and authority both fail. The ticket establishes a difference between views. It cannot establish loss or authorize a page. **Fail regardless of the numeric scores.**

These examples illustrate how to apply the rubric. Independent human scoring remains part of the proposed pilot.
