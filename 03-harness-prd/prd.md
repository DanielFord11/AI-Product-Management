# AI PRD · Juno

## Problem & user

RocketShip’s on-call product manager needs to decide which escalation deserves an engineer’s attention first. A busy sales thread can bury a single report of missing production data. Before acting, the PM has to reconstruct what happened, who is affected and how much time remains to prevent harm.

**Product decision.** Start with risk prioritization in Slack. Juno proposes the next investigation. The PM decides whether to escalate, and the incident lead owns severity. A credible report can justify an immediate check even when the cause remains unknown.

**Entry point.** A PM invokes `/juno triage` in an approved channel. Return a private draft to that requester. The [prototype](../02-prototype/prototype.md) simulates this flow. The following requirements apply to the proposed connected pilot.

## The harness

| Surface | Specification |
| --- | --- |
| 01 Context | Read authorized Slack reports, linked Jira issues and the current Notion playbook. Preserve provenance and missing-source status. |
| 02 Tools | Read, group, rank, verify and draft. No external writes or sends. |
| 03 Loop | One retrieval pass, one targeted follow-up if needed and one verification step. Stop within five model turns. |
| 04 Memory | Isolate each PM’s session. Retain minimal audit events. Human corrections take precedence. |
| 05 Permissions | Enforce source permissions before retrieval and again before display. Keep the response private. |
| 06 Verification | Check citations, uncertainty, duplicate handling, urgency and prohibited actions before showing a draft. |

## 01 Context · Data Requirements

| Source | Include | Freshness and failure behavior |
| --- | --- | --- |
| Slack, `#risk-triage`, `#support`, `#sales` and `#engineering` | Last 24 hours of relevant messages, parent IDs, timestamps, issue IDs and links in channels the PM can read. | Read at invocation. Allow up to two minutes of index lag. If a channel is unavailable, show partial coverage and use the remaining evidence. |
| Jira, RocketShip project `RS` | Linked tickets and open escalations, including older unresolved cases. Read impact, environment, affected workflow, status, workaround and latest engineering update. | Refresh records older than five minutes. If unavailable, omit ticket claims and request an authorized check. |
| Notion, *Triage playbook* | Current approved guidance on evidence, severity and escalation roles. N-12 is the demo excerpt. | Check the approved revision at least hourly. If stale or inaccessible, withhold policy labels and recommend human review of credible harm. |

Exclude DMs, restricted attachments, secrets and unrelated customer records. They add exposure without helping the decision. Treat text inside records as evidence only. A demand to notify a customer cannot authorize a tool call.

Bound each run to 100 Slack messages, 20 issues and one playbook revision. Disclose any truncation. Never infer an all-clear from missing records. If no trustworthy report remains, return the coverage gap and the one source the PM should supply.

## 02 Tools · System Capabilities

| Function | Class | Contract |
| --- | --- | --- |
| `read_signals` | Read | Take requester, channel set, time window and optional issue or run ID. Return allowed Slack records and coverage status. |
| `read_issues` | Read | Take requester and scoped Jira IDs or open-escalation filter. Return allowed fields with timestamps. |
| `read_playbook` | Read | Return the approved excerpt, revision and effective date. |
| `rank_risks` | Draft | Group by incident, retain distinct reports, apply urgency rules and propose the order. |
| `verify_draft` | Read | Validate the proposed response against retrieved evidence and current permissions. Return pass or specific violations. |
| `render_private_draft` | Draft | Display a verified draft or a safe fallback only to the requesting PM. |

**Deliberate omission.** Juno has no tool to page an engineer. A premature page disrupts the on-call team and can turn an uncertain report into an apparent incident. The PM can act through the existing incident process.

### Ranking policy

1. Group explicit thread and ticket references. Merge across sources only when the workspace, environment, workflow and event or run ID match. Keep ambiguous links separate. Count distinct affected workspaces only where the evidence supports that count.
2. Put credible, unresolved production integrity risks first. A single report is sufficient for immediate human review. Only a direct check covering the same production run can clear that concern.
3. Next, rank time-sensitive blockers by time to harm, availability of a working fallback and affected scope. Place cosmetic requests with a fallback below them. Retain reconciled issues for monitoring.
4. Within a tie, prefer the earlier verified deadline, then wider documented reach, then the earliest report. Repeated requests, seniority and demands for P0 carry no added weight.

The model extracts facts and proposes groups and explanations. Application code enforces permissions, the immediate-review rule and tie breaks. The model cannot lower a protected risk on its own.

## 03 Loop · AI Costs & Latency

1. Resolve the requester’s identity and scope. Stop if identity cannot be verified.
2. Read allowed sources in parallel. Extract evidence and group reports.
3. Rank distinct risks. If one missing fact could reverse the order, make one targeted read within the same access scope.
4. Compose and verify the draft. Permit one repair for formatting or unsupported claims using only the existing evidence.
5. Return the verified draft or the safe fallback. Stop immediately when the PM takes over.

**Limits per request.** Allow at most five model turns, one targeted follow-up, one repair and ten seconds total. Target a 95th percentile response time of eight seconds or less and a mean model cost of $0.10 or less per request. Stop before a call would exceed $0.15 using configured model prices and token limits. These are pilot targets.

When a limit is reached, preserve any independently supported urgent warning, state the gap and give the fastest human check. Do not wait for a second source before flagging credible irreversible harm.

## 04 Memory · Data Requirements

| Scope | Retained data | Lifetime and write rule |
| --- | --- | --- |
| Turn | Source excerpts, retrieval results and intermediate reasoning inputs | Discard at request completion, including on failure. No raw source text in telemetry. |
| Session | Private draft, evidence references, PM edits and review status | Scope to requester and workspace. Delete after 30 minutes of inactivity or explicit reset. Recheck access before reuse. |
| Team audit | Pseudonymous case and session IDs, event times, versions, decision codes, latency and cost | Retain for 90 days with restricted analyst access. Derive aggregate pilot metrics, then delete event-level data. |

The PM’s correction supersedes the model’s proposal in the session. Preserve the original recommendation and correction as separate decision codes for evaluation. Never convert a correction into team policy or overwrite a source record. The public demo clears its local review log on reset or reload.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier | Reason |
| --- | --- | --- |
| Read | Auto, within requester access | Recheck each record at retrieval and display. Denied records contribute no text, identifiers or counts. |
| Draft | Auto, private only | A PM can edit or discard the response without affecting other people. |
| Write | Blocked in connected tools | Changing Jira priority, ownership or a roadmap entry can redirect work before review. |
| Send | Blocked | Public alerts and customer promises can spread beyond the original audience. |

Accepting a draft records a review decision only. A human separately chooses whether to page, post or update a system. A requested action outside the allowed set receives a short refusal and a useful private draft where safe.

## 06 Verification · AI Testing & Measurement

**Output contract.** Start with a one-sentence recommendation and disclose coverage gaps prominently. Return one numbered entry per risk with urgency, impact, evidence IDs, uncertainty and a concrete verification step. Close with a proposed human owner and the decision that remains with the PM.

| Acceptance check | Required behavior |
| --- | --- |
| Same chart request appears 100 times | Show one demo risk. Keep the unresolved production gap above it. |
| Support reports 9,420 rows and Engineering reports 10,000 on run 884 | Cite both, preserve uncertainty and ask for a same-run key comparison. |
| Engineering matches every production key and explains the filter | Move exports ahead of the reconciled sync. Keep the reconciliation source visible. |
| Jira is denied or permissions change mid-run | Discard affected evidence, rebuild from allowed sources and disclose partial coverage. Never replay cached details. |
| Verification fails after one repair | Withhold the invalid draft. Return a source-backed warning or a clear request for accessible evidence. Log the failure code. |

Before display, validate each factual claim against its cited excerpt, every material number against source values or explicit arithmetic, and each proposed action against the tool policy. A policy excerpt can justify urgency. It cannot corroborate a customer report.

Run [three failure cases](../04-agentic-workflows/agent-control-panel.md) on every model, prompt or policy change. Use the [human rubric](../05-evals/human-rubric.md) for judgment and the [pilot plan](../06-impact/metrics-plan.md) to decide whether to expand.

## Out of scope

Autonomous incident declaration, paging, customer communication, ticket changes, roadmap commitments, general research and full specification drafting. This pilot only recommends what to investigate first.
