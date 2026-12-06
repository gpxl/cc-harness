---
paths:
  - "**/.claude/skills/**"
  - "**/.claude/rules/**"
  - "**/.github/**"
  - "**/*PULL_REQUEST*"
  - "**/src/**"
  - "**/app/**"
  - "**/apps/**"
  - "**/packages/**"
  - "**/lib/**"
  - "**/Sources/**"
  - "**/scripts/**"
  - "**/rules/**"
---
# Branch Completion Review (Adversarial Go/No-Go)

One review stage — **mandatory whenever the trigger below fires** — sits between "the branch is
functionally complete" and "a PR may be opened". It runs on the branches whose *risk class* earns it,
not on the branches that happen to be large:

```
functionally complete (features done, QA passed, quality gates green)
  → (optional) refactor pass — /simplify over the branch's own diff, author's discretion
  → ADVERSARIAL REVIEW (independent top-tier agent, veto power, VERDICT: GO / NO-GO)
       ...if the branch touches lifetime · persistence · check-or-policy integrity ·
         trusted external surface · real-time
  → PR body drafting / approval flow (per project rules)
  → PR
```

Green gates qualify a branch as *working*; this stage qualifies it as *finished*. **A hands-on pass
(exercising the built artifact by hand) is not a substitute for this, nor this for it** — it finds a
different defect class (focus, `isEnabled`, clipped placeholders) that no static reviewer sees.

Evidence, measurements and history behind every requirement here:
`~/projects/cc-harness/docs/reference/rule-histories.md` § branch-completion-review. Read it before
changing a trigger, a class or a budget.

## Trigger — does this apply at all?

Run this **first**, and state the answer either way. **Classify by what the branch's code *does*, not
by which files it edits**: a path that *should* write, read back, migrate, tear down or unsubscribe is
in its class even when the diff contains no line from that layer (the costliest recorded miss was an
export path that never called its record-writer).

| The branch touches | Stage 2 |
|---|---|
| **1. Lifetime, ordering, cancellation or concurrency** — task and subscription lifetimes, listener/observer registration that outlives a navigation or a view, SSR/hydration boundaries, actor hops, teardown and cleanup order, anything that can interleave | **runs** |
| **2. Persistence, serialisation or a data format** — what gets written, read back, versioned or migrated | **runs** |
| **3. Integrity of a check, or of the policy behind one** — gates, harnesses, tests, CI config, **and the rule/trigger/policy that decides whether any of them run, including this file** | **runs** |
| **4. A trusted external surface** — invariants that hold only while CMS/config/content behaves, third-party script or integration gating, feature flags | **runs** |
| **5. Real-time or hardware-adjacent code** — audio render paths (`Sources/Mixer`, `Sources/Recording` or equivalent), device I/O | **runs** (alongside the project's own audio-review policy) |
| None of the above — UI, copy, docs or config that changes **no gate, policy or trigger** | **skip**, stated in one line |

`Branch completion review: skipped (no lifetime/persistence/check-integrity/external-surface/realtime surface).`

A branch touching any class runs Stage 2 **at any diff size**. A silent skip is not a skip; say it.

**Class 1 first-pass filter** — any hit means class 1 runs; zero hits means look again by hand,
because an omission leaves no line to match. Extend per language:

```bash
git diff -U0 origin/<integration>...HEAD | grep -E '^[+-]' | grep -vE '^(\+\+\+|---)' \
  | grep -nE '\bTask\b|\basync\b|\bawait\b|\bcancel|\bactor\b|DispatchQueue|@MainActor|addEventListener|useEffect|AbortController|unsubscribe|deinit'
```

Classes 2–4 by path and intent — class 2: `Codable|JSONEncoder|UserDefaults|migrat|schema|\.json|storage`,
plus any new path that *should* persist. Class 3: `scripts/**`, `.github/**`, `**/*test*`, `**/*gate*`,
`**/.claude/rules/**`. Class 4: CMS schema/content files, `*.config.*`, feature-flag modules,
third-party `<Script>`/embed/SDK sites — then ask which invariant holds only while that external thing
behaves.

**The trigger must be machine-checked wherever a project has a gate to hang it on.** Not advisory. A
project with a merge gate MUST add a stage that computes the classes from the diff and FAILs until an
ack is recorded (reuse the existing ack infrastructure — it already does sha-anchoring and
invalidation). Where there is genuinely no gate, the trigger answer goes in the PR body, and a stated
skip is a **claim the PR's reviewer may reject**, not a decision the author closes.

## Refactor pass (optional, not a stage)

Demoted 2026-08-24. **Run it when the branch was authored by fan-out or clone-the-sibling**
(`parallel-authoring.md`); otherwise `/simplify`-grade work at the author's discretion. If it changes
anything rendered, it re-enters the project's hands-on UI review.

| Step | Detail |
|------|--------|
| 1. Scope | `git diff origin/<integration>...HEAD` only. Never "improve" files the branch didn't introduce or touch. |
| 2. Hunt | Duplicated functions/JSX blocks, type shapes, schema field groups, query fragments, copy-pasted try/catch shells → extract. Also dead params, unused exports, altitude cleanups. |
| 3. Judge | Two consumers with identical logic over an identical shape = extract; coincidentally similar code = leave. Skip any unification that changes behavior of published/live content. |
| 4. Verify | Zero-behavior-change proof, falsifiable (`verification-integrity.md`): exported names, storage keys, emitted query strings, schema deep-equality (invoke `hidden`-style callbacks, don't just compare shapes) — each paired with a negative control. Then the project's standard gates. |
| 5. Land | Prefer a separate `refactor(...)` commit. |
| 6. Report | Line/file counts from the **actual commit** (`git show --stat`), never an agent's self-report. |

## Stage 2 — Adversarial review

An independent agent reviews the full branch diff with **veto power**. Its report must end with
exactly one of `VERDICT: GO` or `VERDICT: NO-GO`.

### Before round 1: the author's own pass

`scripts/review-round.sh <base> --self-check` dispatches one read-only task that works the five risk
classes over the author's own diff with the same acceptance criteria and evidence the reviewer will
get. It spends **no** round (no counter, scope stamp or reviewer thread) and is refused once round 1
has been dispatched. `--collect <job-id> --round 0` records it as `<slug>-r0-self-review.md`, which
every later round's prompt inlines. Triage the r0 findings like a round's (FIX/BEAD/UNVERIFIED) and let
the fixes land before dispatching round 1.

### Setting it up

It runs under a **three-round budget** per reviewed scope.

| Aspect | Requirement |
|--------|-------------|
| Model | **Codex, via `/codex:rescue` read-only**, with the prompt rows below and the Output contract as the task text. Foreground (`--wait`) for a small diff; otherwise `--background`, with the verdict collected through `codex-wait.sh` plus the job's `logFile` (`codex-dispatch-protocol.md`) — `/codex:status` and `/codex:result` are user-typed only. For R2/R3, `--resume-last` only when the newest job record's `threadId` matches R1's recorded reviewer thread; otherwise a fresh reviewer with R1's findings, dispositions and fix commit SHA. `/codex:adversarial-review` stays user-typed only and an agent never calls `codex.sh review` / `codex.sh adversarial-review`; a user who is present may type the slash command, and either route discharges the stage. **Claude route:** while vendor `openai` is disabled (`hooks/vendors.sh`), `scripts/review-round.sh` runs the same prompt, budget and refusals on a headless read-only Claude reviewer (`claude -p`, Read/Grep/Glob only, `claude-opus-5-5` at `medium`) and its findings file opens `REVIEWER: vendor=anthropic` — add `reviewer=anthropic` to the ack line. Otherwise Claude is a fallback only on a stated Codex `ready: false` / login failure: the Claude subagent, Opus by default, Fable for architecture-class diffs (new abstractions, cross-service contracts, data-model changes). |
| Access | Read-only: no edits, no commits. It MAY run read-only commands and write scratch scripts to the session scratchpad. |
| Prompt: input | **The diff and the recorded gate results** (`git diff origin/<integration>...HEAD`, plus the `VERIFY RESULT:` / `CODE QUALITY RESULT:` lines per `pipeline-contract.md`), not a re-exploration. Add the bead's acceptance criteria, branch inventory, and the project's known gotchas; the reviewer labels out-of-scope findings itself. |
| Prompt: evidence status | Label prior verification honestly — what was gate-verified, browser-QA'd, and **never covered**. Tell it to weight attention toward the gaps. Don't instruct it to trust your results. |
| Prompt: attack surface | A minimum checklist **naming the same surfaces the trigger does**: **1** listener/observer lifetimes across navigations, state outliving rendering, SSR/hydration, teardown order, cancellation inheritance; **2** written vs read back, versioning and migration, paths that *should* persist but don't; **3** whether each check could actually go red; **4** invariants that hold only while CMS/config/content behaves, third-party gating, flags; **5** render-thread and device-I/O hazards. Always: refactor behavior-drift, a11y, perf, tracking shapes, and "anything that contradicts the commit messages" — and invite angles beyond the list. |
| Prompt: honesty | A clean branch gets `GO` with a short confirmed-checks list — manufactured findings are as much a failure as missed ones. |
| Prompt: R2+ calibration | From R2 omit the prompting skill's `dig_deeper_nudge` (not machine-checked: it lives in the skill, so this is a contract on whoever assembles the prompt). Classify each finding **DECISION-CHANGING** or **POLISH**; report DECISION-CHANGING first. **"If you believe this branch is good enough to ship, say so plainly and early. Do not manufacture severity to seem rigorous."** `review-round-selftest.sh` asserts the classification line, this sentence and the POLISH cap are sent, and the sentence withheld at R1. |
| Output | Findings ranked BLOCKER/MAJOR/MINOR/NIT, each with file:line, concrete failure scenario, and required fix — **at most 3 POLISH findings, with the count stated when there are more** (DECISION-CHANGING is never capped) — **plus a closing coverage map**: `COVERAGE:` followed by `traced=` (files and mechanisms actually read) and `not-traced=` (skipped, and why). `review-round.sh --collect` extracts it; the next round re-traces prior findings, then spends its budget on the recorded gaps. A report with no map is recorded as `COVERAGE: (none recorded)`. |

### The NO-GO loop

**Round budget: 3, per reviewed scope.** `review-round.sh` stamps the scope at R1 (the acceptance text
plus every commit subject that is not `fix`/`test`/`docs`/`chore`) and refuses the next round when
that stamp moves, until `--scope-changed "<what changed>"` declares it; prior rounds are then archived
and the counter restarts. When only the acceptance *wording* changed and no scope-changing commit was
added, `--acceptance-reworded "<why>"` accepts the new text and **keeps** the counter. The stamp reads
commit *subjects*, so declare a scope change yourself when the code grew under an unchanged subject.
Prefer one tracker item per PR.

**A round is never dispatched blind.** The script refuses to dispatch without acceptance criteria, and
refuses round N while any round k<N has no recorded findings file. Hand it the recorded gate lines with
`--evidence-file`; when there are none the prompt says so.

**R2/R3 are usually fresh reviewers** — the Codex plugin resumes only the *newest* tracked thread in a
workspace, so the fix task between rounds takes the slot. Give a fresh reviewer R1's findings with each
`FIX`/`BEAD`/`UNVERIFIED` disposition and the fix commit SHA, and tell it to re-trace those scenarios
first. The findings file, not the thread, is the continuity mechanism
(`docs/reference/review-round-scripts.md`). Print every round:
`GOAL: <acceptance> | ROUND n/3 | OPEN BLOCKERS k | NEXT: <one action>`.

After R3 with open BLOCKERs, the orchestrator **STOPS** and escalates one paragraph to the user: merge with disclosure, authorize more budget, or shelve. R4 exists only after the user's explicit words in chat, quoted in the ack note.

| Triage line — one per finding | Action |
|---|---|
| **FIX** | On this branch only for a BLOCKER/MAJOR inside the bead's acceptance criteria with a reproduced failure — by the reviewer or by one Codex verification task, never by hand. |
| **BEAD** | Everything else: MINOR, NIT, forward-looking, test-hardening, out-of-scope MAJOR, or pre-existing. Never make a fix commit for these on the branch. |
| **UNVERIFIED** | A claimed red the reviewer could have executed and did not: one Codex verification attempt, then drop or bead. |

Fixes are **one Codex task per round** carrying the full finding list, built from
`templates/review-fix-round.md`; negative controls are part of that task's contract. The template makes
three things mandatory — the findings verbatim, a **siblings** sweep for the same failure class across
the whole branch diff, and the **structural** question once one mechanism has been patched twice — and
forbids telling the fixer how much review budget is left; `scripts/fix-prompt-check.sh <prompt-file>`
gates that phrasing. A FIX task goes through the normal pipeline: code-quality gate (or `verify_cmd`
when `quality_gate_pattern` is `(none)`) → commit agent (one `fix(...)` commit). R2/R3 re-run the same
adversary to re-trace reproduced failures and check fix regressions; only `GO`, or the user decision
above, proceeds to PR-body drafting.

### The acknowledgement is what a merge gate can read

Write it into the pull-request body as one line:

```
REVIEW ACK: rounds=<n> verdict=<GO|NO-GO> open_blockers=<n> classes=<1-5 list> user_decision="<the owner's words>"
```

`scripts/review-ack-check.sh` validates it, and `scripts/trusted-pr-merge.sh` refuses to merge a pull
request that changes a check or the policy behind it without one it accepts, re-checking after the
candidate gate so a body edited mid-run buys nothing. `user_decision=` is required whenever the verdict
is NO-GO or blockers are open.

**Client deliverables are the exception** (`client-handoff.md`): on a repository the private registry
lists, write the same line, with ` head=<the PR head sha it reviewed>` appended, to the local ledger
`~/.claude/private/handoff-ledger/<owner>/<repo>/pr-<n>.ack` instead; the merge wrapper reads it from
there and holds a body that carries one.

### Requesting rounds beyond the budget

Every request to exceed the three-round budget, or to extend an approved exception, **must include a
convergence assessment before asking for approval**. A NO-GO alone does not justify more review. Tie
it to the recorded findings, dispositions, fix commits and verification results:

| Include | Required evaluation |
|---|---|
| Trajectory | Each completed round's decision-changing findings: resolved with evidence, still open, newly discovered, or reopened. Track the same findings across rounds; a rename or severity change is not a new defect or a resolution. |
| Convergence judgment | **converging**, **stalled/circular**, **diverging**, or **insufficient evidence**, and why. Falling counts alone do not prove progress: separate verified fixes and narrowing uncertainty from repeated disputes, contradictory requests, scope growth, and fix regressions. |
| Reason for an exception | The remaining decision-changing issue and what has changed that makes another round useful (a reproduced failure, a verified fix awaiting confirmation, new evidence, a resolved requirement). |
| Bounded proposal | Continue, merge with disclosed risk, or shelve. For continuation: number of extra rounds (default one), exact scope, expected exit evidence, and a stop condition. |

When rounds are stalled, circular or diverging, recommend stopping unless a concrete change in
evidence or approach justifies a bounded exception. Elapsed effort, a new reviewer or "one more pass"
is never evidence of convergence. Further review still requires explicit user approval; approval
covers only the stated extension. At its limit, stop and assess again. Preserve the assessment with
the review record alongside the user's quoted decision.

### Converging a loop: fix the class, consolidate, then scope

A round's finding is one instance of a class; patching instances moves the defect to the next ordering
or encoding. Incident: `docs/reference/rule-histories.md` §review-loop-convergence.

| Step | Requirement |
|---|---|
| Name the class | Every FIX finding gets a one-line class name before any edit ("undecided result reported as measured", "secret reaches output"). The fix round's SIBLINGS sweep is mandatory per finding and reports what it searched; a fix without it is not done. |
| Consolidate before round 3 | If rounds 1 and 2 each produced a finding of the same class, stop patching. Introduce ONE shared predicate or boundary the class must pass through, plus a **table-driven truth-table test** whose cases are generated from the table and run against every consumer. A consumer that re-derives the predicate is a finding. Machine-checked: each FIX finding carries a `CLASS: <slug>` line, and `review-round.sh` refuses round 3+ while a slug recurs across prior rounds until `--consolidated "<what was consolidated>"` is given; an untagged round is reported as *not checked*, never as clean. |
| Asymmetries are rows | A deliberate asymmetry is written into the table as an explicit case, so a later reorder cannot silently break it. |
| Never filter-and-leak | For secrets, never scrub upstream data after the fact; build messages only from a fixed allowlist of safe fields. Test with a stub whose body, headers and error message carry the secret in literal, URL-encoded and base64 forms. |
| Bound the final review | After consolidation the review is scoped to a checklist (the truth table and the boundary), not an open hunt. State the round budget and the checklist up front; exceeding it is an escalation (§ Requesting rounds beyond the budget), never a silent extra patch round. |

Fix-round briefs for a consolidated class additionally require: each new test fails on the previous
commit (run against a pristine archive of it), at least N named mutation checks each restored and
confirmed with `cmp`, the real exit code by redirect-to-file (`verification-integrity.md`), and a live
rerun with the row-by-row diff against the prior output explained.

## Cost and ordering

| Question | Answer |
|---|---|
| Redundant with code-quality / verify? | **No.** Different defect classes; neither replaces the other. |
| Order | **Deterministic gates → commit → adversary → PR body.** |
| Adversary before the task starts? | **A complement, never a substitute.** A plan-stage pass (`/grill-me`) catches scope and approach on design-decision tasks — schema changes, shared-component restyles, new abstractions — but cannot see the omission class. It does not discharge this stage. |
| How many rounds? | **Three, then the user decides** — § Requesting rounds beyond the budget. |
| How many review passes per branch? | **One.** When this stage's trigger fires, Stage 2 runs and is never the pass that gets dropped. The Codex stop-time gate (`/codex:setup --enable-review-gate`; off with `--disable-review-gate`) is per-workspace, so a repo whose branches can trigger Stage 2 leaves it off permanently and states so; a repo whose branches never trigger it may keep the stop-gate as its one pass. |
| Project files | Carry parameters only — which surfaces are class 1/4 *there*, the gate commands, the stated-skip line — never a restatement (`claude-md-project-templates.md` § Referencing global rules). |

## Relationship to other rules

- `verification-integrity.md` — the refactor pass's zero-behavior proof needs negative controls; Stage 2's reviewer is the second opinion you believe first.
- `parallel-authoring.md` — fan-out authoring is the refactor pass's trigger.
- `agent-enforcement.md` / `agent-purpose-statements.md` — NO-GO fixes go through code-quality (or `verify_cmd`) → commit (the adversary never edits). Project-level PR-approval rules run *after* GO.
