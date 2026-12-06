# Rule Histories (maintainer reference)

Incidents and measurements behind the rules in `rules/`. This directory is not symlinked
into `~/.claude/`, so sessions do not load it. It keeps the evidence without adding to every
session's context.

These histories once lived in `<!-- HISTORY -->` blocks inside the rule files. HTML comments
still consume tokens, so the histories moved here.

---

## branch-discipline

An accidental commit to `main` can be repaired locally, but the repair carries avoidable risk:

1. Until the rewind, the user, an editor's auto-push, a hook, or an agent can push the commit
   to remote `main`. Projects that release from `main` may then start CI/CD.
2. Rewinding requires `git branch -f main origin/main` or a reset, both destructive operations
   that need user authorization.
3. Creating the branch first is effectively free and prevents both problems.

---

## verification-integrity

### The pipe incident (2026-07-16, AudioWebsite)

`pnpm verify 2>&1 | tail -40` reported exit 0 twice on one PR, although lint had three
TypeScript `ts(2352)` strict-mode errors. A separate `code-quality` agent reran lint and
returned FAIL, contradicting the orchestrator's "verify passed" claim. The false green had
already been cited in the PR description.

The pipe was meant to trim thousands of output lines. That reasonable cleanup hid the real
exit status.

### Believe the contradicting evidence

The sub-agent was right and the orchestrator was wrong. Ignoring the contradiction would have
shipped the errors. The same session produced two failures that initially looked code-related
but were not:

| Symptom | Actual cause | How it was settled |
|---------|--------------|--------------------|
| `apps/admin build` red in a fresh worktree | gitignored `.env.local` absent — env gap, not code | Copied env in → exit 0 |
| Cloudflare Pages check red on an untouched app | CF-side internal error at asset-publish; build itself compiled | Fetched build log; retry passed the identical commit |

### Why "instruments" earned a section (2026-08-10, AudioWebsite)

One session built or extended four instruments. Each failed to distinguish two materially
different states:

| Instrument | Reported | Could not distinguish |
|---|---|---|
| External-id linking RPC counters | `external_id_set: 36` | "already correct" vs "no evidence present" — a three-way branch counted two outcomes, so `seen − unlinked − skipped` never reconciled against `set + conflicts` |
| Monitor stall check | `STALLED` after a restart | a stalled child vs a child two minutes old — it timed the *outage*, not the child |
| Monitor gate detector | `0 gates` | no gates vs grepping the wrong file (the marker went to per-item logs, not the aggregate; 7 gated items sat on disk unseen) |
| Monitor gate all-clear | `GATE CLEARED` | not gated vs **not fetching** — it fired during a backoff, when nothing could have been gated |

Production verification had been careful; its surrounding observability had not.

The rule's curly-apostrophe example also comes from this session: the upstream service emits
`you’re`, not `you're`, so the detector had to match it exactly.

---

## branch-completion-review

Both stages came from the same branch on 2026-08-06: AudioWebsite
`feat/slide-in-demo-cta`, where parallel agents built two CMS-managed marketing features by
cloning sibling implementations.

1. **Refactor pass:** the branch contained **8 duplication sites** — cloned
   fetch functions, cloned path-condition logic plus the type shape it operates on, cloned
   storage getters/setters, cloned close-button JSX, repeated GROQ field groups, repeated
   schema field triplets. A single `refactor(...)` commit collapsed all of them. None of it
   appeared in lint, typecheck, or QA because the duplicated code worked.
2. **Adversarial review:** after every gate was green — code-quality passes, two browser-QA
   rounds, the refactor pass itself — an independent adversarial agent still found a
   code-confirmed **BLOCKER**: a root-layout-mounted exit-intent detector whose armed
   listener survived client-side navigations, so it could burn its once-per-session token
   invisibly on an excluded page and then pop its modal with no trigger on the next
   eligible page. An interrupted QA run had left that gap, and the authoring session read
   past its own mistake. The same review
   caught an undisclosed behavior change to live third-party script gating buried in a
   feature commit, and a CMS-trust hole in a "never co-occur" invariant. Verdict: NO-GO.
   One fix commit later, a re-review traced every original failure scenario against the new
   code and returned GO.

Stage 1's note about self-reported line counts comes from the same branch: an implementing
agent claimed −100 lines where the actual commit was +23.

**2026-09-03 — pipeline cost review (WebAppMonoRepo, a client marketing monorepo).** The review
asked three questions: were code-quality and adversarial review redundant, should their order
change, and should adversarial review move ahead of the task? Its conclusions became § Cost and
ordering:

- **Not redundant.** There, code-quality was lint + typecheck on Haiku; the adversary's founding
  BLOCKER (above) was an omission after every gate was green. Different defect classes.
- **Order stays.** Deterministic gates before a model read is fail-fast, and a NO-GO costs the
  same number of adversary runs wherever the commit sits.
- **Plan-stage review is a complement.** It catches scope/approach on schema and shared-component
  tasks and cannot see the omission class.
- **The spend was elsewhere**, in four places. (a) The project's `CLAUDE.local.md` restated the
  rule on 2026-08-06 and missed the 08-24 demotion, so both stages still appeared mandatory a
  month later. Project files now reference the rule and carry only parameters
  (`claude-md-project-templates.md`). (b) Three review passes could stack on one branch: the Codex
  stop-gate, `/codex:review`, and this stage. (c) The Model row named Opus/Fable while
  `global/CLAUDE.md` routed to `/codex:adversarial-review`; the rule contradicted its own table.
  (d) The code-quality agent ran by reflex in a repo with `quality_gate_pattern: (none)`, although
  `agents/commit.md` Step 2 already skipped that gate. It was a Haiku agent wrapping two shell
  commands; `verify_cmd` → `VERIFY RESULT:` was the whole gate.
- **Measured while checking (b):** `codex.sh setup --json` in that repo's main checkout reported
  `reviewGateEnabled: false`, contradicting the 09-02 "on in every main checkout" note in
  `global/CLAUDE.md`. The note now says to check, not assume.
- **(e) The same day, the first branch under the rewritten rule (WEB-2800) parked at the adversary.**
  The settled route is read-only `/codex:rescue` with the Stage 2 contract: an inference from the
  plugin contract that the user chose to stand behind, not a documented routing instruction. A rule
  must check command frontmatter and the plugin's agent contract before naming a route. If the
  harness refuses it, use a sanctioned route or ask the user.
- **(f) Merge gate false red in worktrees**: `scripts/install-symmetry-selftest.sh` failed at
  `origin/main` too, with a bare `FAIL` and no reason — `scripts/git-snapshot` is a gitignored
  machine-local symlink that a fresh worktree never has, and the test's `readlink` on it returned
  1 silently. The selftest now names the missing link and how to recreate it; proven both ways
  (FAIL-with-reason without the link, PASS with it).

---

### Evidence and rationale moved out of the rule (2026-12-06, cch-zrs)

The rule loads on every source-tree edit, so its measurements and history now live here; the rule
keeps the triggers, the procedure and the refusals. Text below is moved verbatim, except the Stage 2 measurement, NO-GO loop and cost-and-ordering bullets, which are condensed.

#### Why the trigger must be machine-checked

The previous trigger was diff size, and the stage still ran on only **10 of 39 eligible branches
(26%)** — branches of 1,345 to 7,465 lines that plainly cleared a numeric threshold and were skipped
anyway. Diff size did not cause that; living in prose did. A number is the *easiest* possible trigger
to comply with, so narrowing the scope to risk classes — a judgement call, made by the author, the
party this rule exists to second-guess — can only lower coverage further unless something mechanical
asks the question. Narrowing scope and leaving the check advisory is the one combination that makes
this change a net loss.

The class-1 grep: `-U0` plus the `^[+-]` filter keeps it to added and removed lines — without them,
unchanged context counts and a UI-only commit reports 53 hits. `\bactor\b` is anchored on purpose:
unanchored `actor` matches `factory` and `refactor`, and fired on a prose line in the first draft of
the rule.

#### Why these classes

Measured over 43 PRs on one project (AudioApp, a native macOS/Swift audio app, 2026-08-17 → 08-24; 39 cleared the old size gate).

**Every BLOCKER, and every MAJOR the audit classified, that Stage 2 *produced* in the window came
from one of these surfaces.** That wording is deliberate and the limit matters: Stage 2 ran on 10 of 39 eligible
branches, so this describes **the reviewed quarter**, not the population. The other 29 branches
contribute no findings *by construction*, and "that branch produced no BLOCKER" is not a
measurement when nothing looked — `verification-integrity.md` §"Instruments must distinguish
healthy from not looking" applies to this table as much as to anything else.

What keeps the classes standing despite the sampling problem is a second, independent set: the
same window's **9 post-merge escapes**, found by gates and users rather than by Stage 2, fall in
classes 1 and 3 (a `requestStop()` with zero call sites — cancellation; three uitest regressions —
check integrity). Consistent, but consistency is not a second sample. Treat the classes as
well-evidenced for correctness-critical surfaces and **provisional at the edges** — if escapes rise
above this window's baseline of 9 post-merge escapes over 43 PRs, widen the classes before
touching anything else.

| Finding | Class |
|---|---|
| `disconnect()` cancelled asynchronously then emptied the queue synchronously — a half-written export folder that looks finished in Finder, plus a stale handle that would later delete the *wrong* track's folder | 1 lifetime/ordering |
| A validation run in `Task.detached` (which does not inherit cancellation) landed the first job's late verdict on the second job's row | 1 lifetime/ordering |
| An export path bypassed its own record-writer, so the index was never written — dig a crate, quit, come back empty. Had been live on `main` for two days | 2 persistence |
| Provenance was never populated in production: three navigation links dead for 100% of real exports (MAJOR, not BLOCKER) | 2 persistence |
| A stored loop range was clamped at load before the tempo arrived, silently narrowing it | 2 persistence |
| A target was in the gate's *trigger* list but not in the scanner's own target list — the stage fired, scanned zero files, and printed PASS. Four such gates, including one that had never built the second app product at all | 3 check integrity |

**Classes 1 and 4 additionally carry the founding incident** — a different project and a different
stack, which is the point: this rule is global and the 43-PR window is one Swift app. From the
founding entry above (2026-08-06, AudioWebsite, a CMS-backed marketing web app,
`feat/slide-in-demo-cta`):

| Finding | Class |
|---|---|
| An exit-intent listener registered in the root layout survived client-side navigations, firing the modal on pages that never opted in (the BLOCKER) | 1 lifetime |
| A live third-party script's gating was changed with no disclosure in the branch inventory | 4 external surface |
| A "these two never co-occur" invariant held only while the CMS kept behaving — nothing enforced it | 4 external surface |

That branch read as *pure UI and copy* under any size- or path-based trigger, which is exactly how
it reached review unclassified. Under the five classes it now triggers three ways: CMS-managed
content (4), a root-layout listener outliving navigation (1), and a once-per-session storage token
(2). Class 4 is the class that closes that gap — do not delete it for want of a row in the AudioApp
table, because its evidence is here, not there.

The counter-evidence, which is why the trigger is not simply "everything": roughly **40% of Stage
2's findings by count were doc/comment minors**, and the pure-UI and pure-copy branches it did
review yielded no BLOCKER — while the project's hands-on pass found 7 real user-facing defects on
those same surfaces in four days. The two reviews have different yields on different surfaces.
Narrowing this trigger buys back the budget that makes running it on 100% of the branches that
*do* owe it affordable, which is the trade — not a saving.

#### Stage 1 demotion (2026-08-24)

State the reason precisely, because the obvious phrasing is a category
error: over the same 43-PR window Stage 1 had **zero measured correctness yield**, and its
**maintainability yield was not measured at all**. It is defined by its own step 4 as a
*zero-behaviour-change* pass — judging it by defects-found asks it for something it was never
designed to produce, and four days cannot see the horizon on which duplication becomes divergent
clones. What the window does show is a cost: on one branch the pass **injected** a defect, swapping
a passing text run for a captioned badge measuring 3.03:1 in dark — a WCAG 1.4.3 AA failure on the
appearance that product ships by default, caught by the hands-on HIG checklist and by nothing else.
Its one demonstrated yield was 8 duplication sites on the founding branch, authored by
clone-the-sibling — hence the fan-out trigger.

Standing tension, deliberately left visible: `parallel-authoring.md` actively *encourages* the
clone-the-sibling authoring that manufactures this debt. If a project leans on fan-out, the trigger
will fire often, and that is correct.

#### Why the self-check exists

First deliveries reach round 1 with no adversarial pass at all, and round 1 then
spends itself on defects the author could have found. Measured 2026-09-16 — one repo's R1 returned
five MAJORs including a concurrency test that could not fail; another's returned four, every one of
them the "this check cannot go red" class.

#### What the `/codex:rescue` review route rests on

Stated exactly: (i) the plugin's agent contract (`skills/codex-cli-runtime`, line 24) says to omit
`--write` when the user "only wants review, diagnosis, or research without edits" — a flag rule that
presupposes review-shaped `task` requests, not a routing instruction; its routing line (18:
"diagnosis, planning, research, and explicit fix requests") does not list review; (ii) `task` is not
one of the subcommands the contract bars (`review`, `adversarial-review`, `status`, `result`,
`cancel`), and it runs the caller's own prompt rather than re-entering the flagged review template;
(iii) a user decision on 2026-09-03. An inference the user chose to stand behind, not a documented
instruction. The Claude-subagent fallback, measured 2026-09-03, produced two NO-GOs with real MAJORs
on the rule's own branch, so it is a fallback on cost, not on quality. Cross-vendor parity with a
Codex-authored branch is assumed, not verified.

#### Stage 2 prompt and output measurements

- **R2+ calibration** is partly machine-checked since 2026-09-17: `review-round-selftest.sh` asserts
  on the dispatched prompt that the classification line, the anti-manufacture sentence and the POLISH
  cap are sent, and that the sentence is withheld at R1. The `dig_deeper_nudge` clause is not checked:
  the nudge lives in the prompting skill, not in `review-round.sh`. The checked half exists because
  for four branches the row was mandated and the script sent none of it: R1 and R2 alike got a bare
  classify-and-ship line, so every reviewer carried the dig-deeper posture and none carried the
  sentence restraining it.
- **POLISH cap**: measured 2026-09-17, 37 of 59 findings across four branches were MINOR/NIT and every
  open backlog item was review-spawned, so an unbounded polish list is backlog nobody reads.
- **Coverage map**: measured 2026-09-16, round 3 of the 6-round branch found five defects in files
  unchanged since round 2, and round 5's finding had been present since round 2 — each fresh reviewer
  sampled a different third of the diff and nothing carried the gaps forward.

#### NO-GO loop measurements

- **Per-scope budget**: the 6-round branch measured on 2026-09-16 carried six tracker items, and its
  reviewed diff went 856 → 6,685 → 9,339 lines while the counter climbed as though nothing had
  changed (rounds per branch then ran at a median of 3 against a target of ≤2).
- **Blind dispatch**: the acceptance-criteria and missing-findings-file refusals were silent
  placeholders until 2026-09-16, and both rendered on every round of the 6-round branch.
- **Fresh reviewers**: openai-codex 1.0.6 `executeTaskRun`; measured 6 of 6 rounds fresh.
- **Fix-round template**: on the branch measured 2026-09-16, round 3's fix built a mechanism, rounds 4
  and 5 each found a *different* defect inside it, one fix shipped with a test pinning the behaviour
  its finding called wrong, and round 6 returned GO in one minute once it asked whether the mechanism
  should be restructured instead of patched a third time. Telling the fixer the remaining budget is
  banned because the fixer can neither see nor spend it and answers the pressure by widening its own
  scope.
- **UNVERIFIED**: the fabricated BLOCKER on AudioApp PR #10 (2026-09-04) is the standing
  counterexample.
- **Ack line**: until it was wired up the merge rested on the orchestrator's own report of its own
  review, which is the same shape of evidence the rule refuses everywhere else.

#### Cost and ordering (2026-09-03)

Settled after a project asked whether the stage and the code-quality gate were redundant, whether to
reorder them, or to move the adversary in front of the task.

- **Redundant with code-quality / verify?** No. Those are lint, typecheck, tests — deterministic. The
  stage's one founding BLOCKER was an *omission* after every gate was green.
- **Order**: cheap, falsifiable checks before an expensive model read is fail-fast, and a NO-GO costs
  the same number of adversary runs wherever the commit sits. Committing first also makes the
  reviewed diff exactly `origin/<integration>...HEAD`.
- **Rounds**: measured 2026-09-04, 12-round and 4-round chains, blockers diverging 4→9→6
  (`docs/retrospectives/2026-09-05-codex-integration-and-review-loops.md`).
- **One pass per branch**: the overlap between the Codex stop-time gate, `/codex:review` and Stage 2
  is assessed, not measured — the stop-gate has one recorded catch (a reap-while-running bug) and
  reviews at the stop that introduced a defect rather than at branch end.

## agent-isolation

AudioWebsite had two collisions on 2026-08-10:

- **Phase `aw-tj7b.5`** — another session had already implemented and shipped the AudioWebsite
  half (RPC + migration + admin hook). This surfaced only after the phase was picked up, when
  someone read the tracker's unusually thorough notes.
- **Phase `aw-tj7b.6`** — two sessions built the same design six minutes apart: the same pure
  module (in two different packages) and **the same script filename**, both uncommitted.
  A `PreToolUse` branch guard happened to refuse a write; inspection then found the `+` marker
  in `git worktree list`.

Rules caught neither collision. The preflight now requires reading a tracker's NOTES, not only
its status: `aw-tj7b.5` was both "open" and half-shipped.

---

## parallel-authoring

Running N independent items end to end in sequence produces N runs of an expensive shared gate
and leaves available parallelism idle.

Measured on a real run (CMS phases 9d–9h, May 2026): five workflow-skill beads, each a new
skill file plus two eval scenarios. Five parallel authoring agents and one consolidated
`eval/run.sh all` replaced five sequential ~60-min gate runs — roughly 3–6 h saved — and
avoided compounding a known eval-pool flake by running the heavy gate once instead of five
times.

---

## windowed-gate-serialization

On 2026-07-20, six AudioApp worktree agents independently ran the project's
UI gates (`uitest.sh`, `check-clipping.sh`, `archive-ux.sh`, `bundle.sh --verify`, and
`swift run App --measure/--audit/--scenario` harness modes). Every one of those pops real
windows via the window server. Six agents × several gate runs each left the desktop flickering
with windows until the user stopped the run to ask what was wrong. AudioApp had already fixed
uitest scenario spillover caused by engine contention between overlapping harness runs, so this
concurrency risks flaky results as well as disruption.

---

## peer-session-coordination

On 2026-08-22, sessions for AudioApp PR #A (a canvas-editing surface) and AudioApp PR #B
(a shared UI target) found overlapping `Sources/AudioApp/` diffs. One offered to route the issue
through the user, but the peer messaged directly. Two exchanges settled ordering, `package`
visibility, and window-server ownership. The user did not need to become a message bus.

The peer had already tested an important detail: a `package struct` with `package` members does not
synthesize a `package` memberwise init — the synthesized init stays `internal` — which is why its
branch carried 36 hand-written `package init`s. The useful asymmetry was not that the peer knew
more, but that it had already paid for the experiment. That measurement was available for the cost
of a message. The exchange also caught a gate gap: `ui_review_gate_pattern` naming
`Sources/AudioApp/` would silently miss the new sibling target.

---

### Revision, 2026-08-22 — scope by shared resource

The same-day rule said to coordinate automatically within a project. A census of 134 peer messages
over 45 days—109 on that day—found 37 cross-directory messages, all AudioApp ↔
AudioWebsite/AudioWebsiteMedia. The five categories showed that the right boundary is the shared
resource, not the session directory:

- **~22 machine-resource handoffs:** valid window-server, CPU, and Swift-toolchain notices; host-01
  waited 49 minutes for a one-minute `pnpm verify` because a queue did not release it automatically.
- **7 cc-harness collision-check messages:** a user-requested check found a real rule defect and a
  live-ruleset symlink; a premature merge approval was withdrawn.
- **5 same-repo collisions that looked cross-project:** an `audio-website/` session worked the
  AudioWebsiteMedia checkout under a live AudioWebsiteMedia session; the worked repo, not cwd, matters.
- **2 cross-repo file landings:** user-directed, unanswered, and safely defaulted to a worktree.
- **6 open-ended engineering discussions:** off-charter debate, median ~2,300 chars, never surfaced.

The rule now uses tiers: repo → full protocol; machine → resource notices only; shared dependency
→ one collision check. It also limits message length and prefers a mechanism to a message. The
machine tier exists because a per-project lock cannot reach another repo.

---

## computer-control-release

Computer-control tools take over something the user might otherwise be using: a screen,
simulator window, or logged-in browser. Tool instructions covered attaching early but said little
about handing control back. An agent could therefore open a surface for a valid reason and leave it
attached through unrelated edits, builds, and reading.

This is the single-agent analogue of `windowed-gate-serialization.md`: duration instead of
concurrency, but the same shared resource.

---

## codex-dispatch-protocol

The following advice arrived on 2026-09-01 from a long-running, collaboration-heavy session on the
same plugin. Each point was checked against plugin 1.0.6 source before entering the rule:

- **Wrapper ≠ job.** `enqueueBackgroundTask` spawns `task-worker` with `detached: true` +
  `unref()`; `runForegroundCommand` runs `runTrackedJob` in the calling process, so a harness
  timeout on the Bash call kills the worker while the app-server turn under the detached broker
  continues. The record then shows `running` with a dead pid → `unknown/orphaned` at the next status.
- **Status is per-session/per-workspace.** `resolveStateDir` keys on the git root of `--cwd`;
  `filterJobsForCurrentSession` drops jobs whose `sessionId` ≠ `CODEX_COMPANION_SESSION_ID`.
  Measured: the AudioApp store held eight completed jobs from session `5f8ebb39…`, all invisible
  to session `90ccab88…` in the same checkout.
- **`queued` never reconciles.** `reconcileJobLiveness` returns early unless `status === "running"`.
- **Stale brokers.** 30 `app-server-broker.mjs serve --cwd $TMPDIR/codex-plugin-test-*` pairs
  (plugin selftest residue) had been alive for 28 h. Killed by explicit PID.
- **Config key.** `strings` on codex-cli 0.147.0 finds `writable_roots` (31×), never
  `writeable_roots` — the advice's spelling would have been silently ignored.
- First live use of the protocol was the delegation that wrote its own helper scripts
  (job `task-mtj313h3-8xmdqg`, cc-harness): placement verified via `status --json --cwd`,
  waited via a background PID loop. First attempt of that loop died on zsh's read-only `status`
  variable — hence the scripts, so the loop is written once.
- **Sandbox probe.** After adding `writable_roots` + `network_access`, a task touched
  `~/Library/Caches/org.swift.swiftpm/...` and got `HTTP/2 200` from api.github.com on the *next*
  thread with no broker restart — config is read per thread. `swift build` still fails inside the
  sandbox: swiftc's macro plugin server needs nested `sandbox-exec` (`sandbox_apply: Operation not
  permitted`), independent of the module cache. Builds stay with the orchestrator.
- **setsid (2026-09-02).** The advice said wrappers should `setsid` long-running Codex sessions so a killed
  wrapper does not take the session with it. Measured with a 5 s Bash timeout: the harness kills the
  call's process group (`sleep 90 &` died), while a Node `detached: true` child (pgid == pid, ppid 1)
  survived. `spawnDetachedTaskWorker` and `spawnBrokerProcess` both pass `detached: true`, so the
  advice is already implemented for `--background`; only a foreground task is exposed, and the rule
  routes long work to `--background` rather than adding a wrapper that would orphan a tracked worker.

---

## bounded-review-loops (2026-09-05)

AudioApp review→fix→review chains had no usable budget. PR #8 reached 12 rounds, 22 commits,
and 19 `fix(` commits. PR #10 reached four rounds with BLOCKER counts 4→9→6. The sources disagree
about which PR contained the fabricated blocker, and that attribution was cited rather than
replayed. One session (`5f8ebb39`) produced 2,360 assistant messages, 65 merge-gate invocations,
and 60 Agent calls; peer traffic reached 29, 20, and 17 messages per session.

The response added `loop-report.sh`, a hermetic counter test, a measured baseline, a three-round
Stage 2 budget with same-reviewer resume and user-only extension, per-finding
fix/bead/unverified triage, and peer-message bounds. It also imposed a 14-day rule freeze through
19 September. Until then, a rule edit is allowed only when a `loop-report` metric shows the need,
and the change must cite that metric.

On 2026-09-05, `cch-9o4` recorded that `--resume-last` can resume an intervening fix thread.
Later rounds therefore resume conditionally; otherwise they receive a controlled R1 handoff.

---

## review-loop-convergence (2026-10-20)

A measurement-reporting CLI command in an internal tooling repo returned NO-GO in five consecutive
adversarial rounds (rounds 2-5, after a first round that found the initial set). Each round was
fixed per repro and the next round found the next ordering or encoding of one of two recurring
classes: an undecided result reported as measured, fixed, caught or agreed; and a secret reaching
error output (literal, then URL-encoded, then base64 forms, via body, header and request id). Both
fit the existing 2026-09-16 pattern, where a mechanism patched repeatedly produced a defect per
round until restructured.

What ended it was a consolidation pass: a single `isDecided` predicate used by every consumer with
a truth-table test run across all of them, a single error boundary that builds messages only from
allowlisted fields, and a final review scoped to that checklist. The rule edit (`rules/
branch-completion-review.md` § Converging a loop) makes that sequence the default instead of the
fallback: name the class, sweep siblings, consolidate after two same-class rounds, and escalate
rather than grant another patch round. Not yet measured: whether branches that follow it end in
fewer rounds; compare `loop-report.sh` rounds-per-branch after a few cycles.

---

## model-routing (2026-09-18)

A usage-dashboard review found `gpt-6-astra` dominating recent days' Codex spend. Job-record
inspection (`~/.claude/plugins/data/codex-openai-codex/state/*/jobs/*.json`, `request.model` and
`createdAt` per job) traced most of it to one PR in a now-retired AudioApp worktree: rounds 1-3 of
a bounded fix loop correctly used `gpt-5.6-terra`, round 4 escalated to `gpt-6-astra` for a
genuinely hard hardware-only bug (a same-cycle audio monitor going silently inaudible on a
mid-take default-output-device change — a real defect that 6 prior review rounds and 82 negative
controls never caught because the existing tests simulated buffer delivery instead of exercising
the real path), and every subsequent round — 13 total, several near-identical "FRESH THREAD
CONTEXT" re-dispatches — stayed pinned to `gpt-6-astra` without the tier ever being re-evaluated
against what each new round was actually asking for. The branch was abandoned (its host app was
dropped and the worktree removed) before the loop converged.

Root cause: the Model Routing rule had language for *choosing* a tier but none for *re-choosing*
one round over round, so an escalation made in one round for one hard question was carried
forward by inertia into rounds that were plain build/debug work. Separately,
`codex-dispatch-protocol.md` §4's runaway-signature list covered only a single *live* job's
liveness (pid, mtime, wall cap) — it had no signature for this pattern, which spans many
individually-completed job records.

Fix: `~/.claude/CLAUDE.md` § Equivalence table (since cch-ypu: `rules/model-routing-codex.md`
§ Tier selection beyond the equivalence table) now states that an escalation is scoped to the
round that needed it, and names three consecutive rounds held *above* the Build / implementation
row (not merely "same tier as before or higher" — that earlier wording tripped on the compliant
case of three rounds correctly held at `gpt-5.6-terra`, caught in review round 2 before it shipped)
as a Mismatch protocol trigger; the Mismatch protocol bullet itself now names "every round boundary
in a multi-round Codex fix loop" as a trigger moment, not only ExitPlanMode.
`codex-dispatch-protocol.md` gained a new §4a for the cross-round form specifically, since it
cancels differently from a live job (no worker to kill — the action is "stop dispatching, drop
back to the right tier or spend one round on diagnosis"). Not yet machine-checked, and §4a records
why a naive checker would fail: `request.model` is `null`, not absent, on 53% of this machine's
`codex-openai-codex` job records (61% across all its job stores) because leaving `--model` unset
— the documented default path — silently inherits the top tier from `~/.codex/config.toml`, so a
checker must resolve that default whenever the field is `null` rather than trust the field alone.
§4a names `codex-dispatch.sh` and `codex-jobs.sh --json` as the data source a future selftest
would use.

---

## model-routing (2026-09-20)

Follow-up to the 09-18 entry above, and a distinct root cause. That entry fixed escalation
*sticking* across rounds of an already-explicit tier choice. It did not touch the far more common
case: a dispatch that never sets `--model` at all. A 30-day, all-workspace pull of every Codex job
record (`scripts/codex-jobs.sh --all-workspaces --json`, 374 jobs) found 259 (69%) resolving to
`gpt-6-astra` — 234 by unset `--model` alone, 25 explicit — against 101 (27%) on `gpt-5.6-terra`.
The pattern was daily and present on every project measured (cc-harness 100% default-astra,
AudioApp 67%, WebAppMonoRepo 44%, AudioWebsite 57%), including 2026-09-19 and 09-20, after the
prior fix had already landed — confirming the two problems are independent. A sample of the
default-astra job summaries read as ordinary implementation/fix work ("Implemented aa-oq2u.6",
review-round fix language), not architecture-shaped requests, so this was misrouted spend rather
than legitimate escalation.

Root cause: `~/.codex/config.toml` set `model = "gpt-6-astra"` (the Architecture / design row),
while the large majority of real dispatches are Build / implementation work by the Equivalence
table's own definition. `scripts/codex-dispatch.sh` only appends `--model` when a caller passes
one, so every dispatch that left it unset — the path the Model Routing rule itself documents as
normal for "just do the work" prompts — silently inherited the wrong tier at high/xhigh effort.

Fix (`cch-w50`): flipped `~/.codex/config.toml` to `model = "gpt-5.6-terra"`,
`model_reasoning_effort = "high"`, matching the Build / implementation row exactly, since that row
is what most real dispatches are. `~/.claude/CLAUDE.md` § Equivalence table's "local Codex default"
annotation moved from the Architecture row to the Build row; the "leave `--model` unset" bullet
(since cch-ypu in `rules/model-routing-codex.md`) now
says escalating to `gpt-6-astra` requires `--model` explicitly (previously the reverse — routine
work needed the explicit flag to step *down*). `codex-dispatch-protocol.md` §4a's illustrative
"which is `gpt-6-astra` locally" was time-bound to the measurement it cites; corrected to record
that a future null-resolving checker must look up the config default **as of the job's
`createdAt`**, not the config's current value, since the default itself is now known to change.

This does not fully close the gap: `codex-dispatch.sh` still has no way to *require* an explicit
`--model gpt-6-astra` for a call site that genuinely means architecture-tier work, so a caller that
leaves `--model` unset for a hard design question will now silently under-route to Build tier
instead of over-routing to Architecture tier — the same blind spot, inverted. Not fixed here;
candidate for the same kind of measurement pass in another 30 days.
