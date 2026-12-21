---
name: "project-overhaul"
description: "Redesign a project structure, workflow, or handoff. Use for an overhaul, a change in ownership or classification, or to record lessons or review the next version of this skill. Compare alternatives with independent agents and stop for approval before changing the target. Skip the full process for simple formatting or grouping."
---

# Project Overhaul

Version **2026.12.21.4** · English edition

Choose the simplest way to achieve the whole outcome, not the best way to comply with the current procedure. Reduce opportunities for mistakes and omissions. Make later changes easier without sacrificing useful features, accuracy, or quality. If a backup misses data, fix coverage first. Then choose the simplest way to restore everything.

**Triage the request.** For a list or a grouping that uses existing rules, give the result directly. Keep uncertain duplicates intact and flag only what needs checking. Skip the overhaul report and debate. This shortcut grants no additional permission to change anything. If the user explicitly requests an overhaul, or the work changes classification, ownership, dependencies, or operating rules, use the full process regardless of size. Separate mixed requests.

**Define success before testing.** For each dimension, name a success condition and a counterexample that would reverse the judgment:

- **Fitness for purpose:** Do the intended users get what they asked for?
- **Efficiency:** What does it cost to do and maintain the work?
- **Clarity:** Can a newcomer find the right result and put a new item in the right place?
- **Safety:** Are data, functionality, and quality preserved?
- **Continuity:** Does it still work as items accumulate or people change roles?

Do not let a strong result in one dimension cancel a defect in another. Keep asking: Would we design it this way from scratch? Can the people, projects, agents, and automations that rely on it still do their jobs?

## Start with independent agents

For every overhaul, the lead must engage at least two other real agents in a written debate. By default, one proposes a better way to achieve the goal efficiently; the other looks for omissions, quality loss, and migration risks. Choose expertise to suit the work. No standing team is necessary. On resumption, reuse the team and evidence where appropriate.

1. Share the same goal, scope, and constraints. Have each agent record evidence and a tentative approach before seeing the other's conclusions.
2. Exchange proposals. Require a specific counterexample in writing, then a reasoned revision or defense from the agent who received it.
3. Decide from evidence. Report roles, the consequential proposal, the objection, the decision and its rationale, and any unresolved disagreement. Do not create a permanent transcript just for the debate.

A vote, merging answers, or one agent acting out multiple roles does not count. **If real agents or cross-examination are unavailable, explain what is missing and stop.** Do not present solo work as a team review. Reserve an independent tester who did not design the solution for step 5.

## Steps 1–5: Investigate and design without changing the target

### 1. Establish what actually happens

Check the original request against the user's own words. Break it into requirements and state what would prove each one met. Apply later changes and exclusions. Identify the beneficiary, the intended result, the roles and features that contribute, and what has happened so far.

Inventory the entire agreed scope. Mark items whose location and purpose are enough without opening them. Defer access if permission is unclear. Within permission, inspect actual instructions, tools, outputs, and work history. Ask whether the rules, process, and outputs serve the goal efficiently, not just whether the rules were followed.

Use real examples to identify the words people try first, items often used together, wrong turns, and confusing choices. Trace an incoming item through changes, reuse, and archiving. Define the same start, completion, and quality conditions for comparisons. Separate observations, interpretations, and gaps.

**Trace both directions.** Find what the target uses and what uses it. Follow affected names, paths, invocations, and aliases through indirect dependencies. Check installed copies, relative and configured paths, other projects, scheduled jobs, deployment, validation, and recovery as applicable. Even if search finds nothing, start at a consumer and follow the route back to the source. Record coverage, inaccessible areas, and behavior before the change.

### 2. Distinguish duplication from useful access

Examine information, rules, tasks, and approvals as well as files. Find ambiguous names, inconsistent placement, unnecessary nesting, choices, and repeated entry. Several routes to one source are different from independently maintained copies.

Compare items of the same kind together even when their contents differ. At each level, check the organizing principle, names against contents, omissions, and where the next item would go. Weigh reasons to separate against benefits of consolidation. A shared index does not consolidate the underlying sources.

- **Same role:** Consider consolidation. First identify unique content, consumers, recovery uses, and the authoritative source to retain. Matching names or paths do not prove identity.
- **Different roles:** Preserve separation when needed for recovery or independent use. If obsolete handoffs or double entry caused it, address the cause when proposing consolidation or removal.
- **Unnecessary or costly fragmentation:** Include it in the redesign before an incident occurs. Age does not prove disuse. Protect originals and sole recovery copies. Flag unknown roles rather than guessing. Delete nothing at this stage.

### 3. Compare remedies on the same work

Connect each problem to its cause, proposed change, and test of effectiveness. Explain causes to prevent recurrence, not to excuse inefficiency. First design from scratch using goals, actual use, essential functions, quality, and safeguards, without anchoring on layout or migration cost. Then compare keeping the current arrangement, a targeted repair, and a redesign on the same inputs.

Separate the long-term design from migration order and cost. Difficulty moving is not a reason to preserve needless fragmentation. When outcomes are equivalent, change less. Keep the current approach if it wins and explain why.

- **Elapsed time:** Measure comparable start-to-finish intervals including waiting, rework, checks, and handoffs. Track volume, mistakes, omissions, and manual steps. Distinguish design effort, automated check time, and user completion time. Turning a failure into a pass under the same criteria is a quality gain. One run or one segment cannot prove an end-to-end speedup.
- **Recurring work:** Use supported frequencies and time horizons. Compare transition, repeat processing, and additional maintenance and handoff effort in common units without double counting. For each period, add arrivals to the previous backlog and subtract what can actually be processed. Check whether normal capacity can clear disruption or turnover delays. State assumptions and what changes the conclusion. If evidence is missing, name the observations needed rather than inventing estimates.

### 4. Design the structure and assign responsibilities

Show where to find and file both a typical item and one spanning two categories, using the user's terms. Choose where the authoritative source lives and how other places reference it. Distinguish only relevant states such as new, revised, approved, replaced, or archived. Use approval, delivery, or actual use appropriate to the purpose, not filename or arrival order. Defer uncertain choices. Make same-named drafts and live versions distinguishable before opening them. Link each use directly to the correct version.

**Unfinished work.** Give unclassified items a temporary location. For open work, identify a specific entry in an existing record reachable from the usual starting point. If none is available, use the present report and say that the handoff location is unresolved. Specify the last verified state, responsible role, fallback recipient, when and where to resume, first check, and closure condition. Unsupported owners and dates are proposals until agreed. If access or a recipient is missing, preserve the item, put it on hold, and report what must be decided before resuming.

Show the sources and relationships in a dependency map, and who operates, reviews, approves, and receives work in a responsibility map. Distinguish scattered material from scattered ways of starting. Compare changing only the entry point or handoff while keeping sources and consumers in place. For file-based projects show the proposed tree and readable naming rules; otherwise show work units and boundaries. Combine diagrams when one answers both questions.

For each transition connect old to new, direct and indirect consumers, reasons to change or retain, owner, tests, and order of recovery. Follow checksums and release manifests to the final checker. Distinguish direct edits from derived files that must be reissued. Keep live references separate from historical records and recovery copies. Do not replace references indiscriminately.

### 5. Test as a newcomer

Show the start, sequence, branches, failures, and resumption in a flowchart. Map each step to its owner, input, acceptance check, output, and recipient. A single swimlane diagram is enough if it shows both.

Before seeing the proposed design or expected answers, an agent who did not design it must select a plausible missed case from the original request and permitted evidence. Then have that agent simulate a normal task and the exception using only the design for guidance. A designer's answer key alone is insufficient.

- **First use:** Find the right result and file a new item without coaching. Fix the causes of first-choice errors, backtracking, and questions. Repeat the same task.
- **Continuity:** Where work accumulates or ownership changes, look for unclassified items and duplicates in the next cycle. Simulate owner absence only when unfinished work needs a handoff. Can the successor find the item through the normal entry point and take the first permitted action? If access or a recipient is missing, use the hold procedure in step 4. A safe stop is not a completed handoff.
- **Exceptions:** Add tests only where the change can affect a decision or result. In isolation, make the original unavailable and test approved and unapproved cases through any fallback. Preserve authorization rules or stop safely. Compare old invocations and handoff forms with their previous results and failure signals. For shared editing, automation, or cross-device use, test relevant concurrent edits, interrupted retries, or late arrivals. Reuse evidence for the same version and conditions. Label simulations separately from live verification.

## Stop at the first report

Deliver one decision brief covering:

1. Goal, scope, and observed outcomes.
2. Key problems, evidence, causes, and priorities.
3. Proposed structure and workflow diagrams.
4. Exact changes, consolidations, and removals needing approval; protected items; implementation, verification, and rollback.

Map every original and revised requirement to a design decision, who will check it, where, and how. Close design or test gaps and identify decisions still needed. Include downstream projects and devices in the approval request. Do not expand scope silently. State which work in progress finishes under the old process and which moves. Highlight only uncertainties, objections, and risks that affect the decision.

**In both reports:** State what you evaluated and its scope. For each of the five dimensions give strengths, weaknesses, and evidence. Use **not met** for a demonstrated failure and **undetermined** for insufficient evidence. Say what to check and where to change the judgment. A fix alone does not raise a rating. Reserve **excellent** for a demonstrated success that also survives material counterexamples.

Include a timing line even in a short report. If unmeasured, write “Not measured: [starting action] → [verified success]” using the actual actions. For recurring work include expected backlog or upkeep and assumptions, or identify missing observations. Separate measurements, simulations, projections, and unknowns. Reuse existing records rather than adding unnecessary trackers.

**Wait for explicit user approval.** This report is not the final operating guide. Do not change live files, processes, or settings, or produce the final guide before approval. Follow project-specific approval rules. Implement only what the user explicitly approves after the report.

## After approval: Apply, verify, and close out

- **Before applying or restoring:** Compare the target, state, and permissions with the approved baseline. Pause only affected items if anything changed. Protect new edits and work in progress. If verification fails, stop the affected transition and undo only this overhaul's changes using the approved method. Test any risky recovery away from live originals. New deletions or wider scope require separate approval.
- **If recovery fails:** If new edits appear or restoration cannot be confirmed, stop further overwrites in that scope. Preserve the current state and recovery copy. Record the stopping point and resume conditions as in step 4. Recheck changes, permissions, and approval before retrying.
- **Verify recovery:** Even after first-attempt success, repeat a representative task at the actual point of use. Where values or permissions affect the outcome, check them as well as counts. Recovery is incomplete until verified.
- **Switch consumers:** Update approved sources and consumers in the planned order. Search again for old paths and calls, then reconcile both directions against the baseline. At each live consumer check the version actually read, downstream outcome, and failure signal. Test allowed and denied actions wherever approval or permissions affect the outcome. Repeat relevant step 5 exceptions on the applied version. Classify leftover references as missed updates, intentional compatibility, or history. Isolate risky tests. For inaccessible devices, insufficient privileges, or unverified consumers, report impact and conditions to resume. If a dependency breaks, halt that transition and restore and retest source and consumers together within approval. Unresolved operational dependencies block overall completion.
- **Decide completion:** Update ownership and handoff routes. Record open items in the agreed place and confirm successors can find them. Repeat the same representative task, find the result, and compare time and quality as in step 3. Compare forecasts with observations over an equivalent period when available; explain deviations. Do not claim long-term effects early. Reconcile the actual outcome against the original request and every approved change, not just the report. Show evidence at each recipient, tool, or downstream task. Missing, partial, and unverified outcomes are not complete. Sending, uploading, or matching files does not prove receipt, reading, or use. Keep simulation distinct from live results.
- **Retire temporary mappings:** For small changes an inline list is enough. After cutover, working routes, old-reference checks, and required recovery checks, remove temporary mappings only within approved cleanup. Retain entries still needed by old consumers, audits, or recovery with an end condition. Revisit affected entries if a name returns or a late consumer appears. Retiring the map does not authorize deleting backups.
- **Only if a consolidated guide is needed:** Write it from the approved, verified system after the five steps and first report. Omit obsolete structure and debate history. A newcomer should find the starting point, decision rules, and what to hand to whom in one place.

## Capture lessons and review future versions

Use the user's designated private lessons log for cases that could change a future decision. Append new evidence to an existing item on the same subject. Skip empty entries. For a log-only request, change only the log. If no authorized log is available, report the proposed note without claiming it was saved. Do not publish project evidence to the distribution repository. A candidate is neither a rule nor an approval.

Before revising this skill, read candidates and reasons for deferral. Check whether current guidance already covers them. Propose exact wording, scope, and tests only for transferable observations or reproducible counterexamples. Put decision-changing proposals through real cross-examination and normal and exception simulations. Apply only user-approved wording to the authoritative copy. Advance the version as year.month.day.revision for that day. Until then keep candidates or reasons for deferral or rejection. Mark an item applied with version and section only after verifying the change. Recording a lesson alone does not bump the version.
