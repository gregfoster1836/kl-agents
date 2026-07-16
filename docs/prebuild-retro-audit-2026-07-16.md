---
status: reviewed
type: audit
domain: tooling
---
# Prebuild Walk Artifact — KL Agents (Scout + shared spine)

**Build-class label:** a multi-source data agent (fetch → LLM-classify → store) on a shared multi-agent platform spine
**Mode:** retro-audit
**Corpus pull:** empty — M1 cold-start (no corpus wired); 0a/0b reason from first principles + observed repo history
**Date:** 2026-07-16

> Substrate for every phase in retro-audit = the standing tool's code / checks / migrations / docs / claims, cited to observed reality.

---

## -1 · SYSTEM-MAP
**Mode-substrate:** the system the standing tool actually sits in. Every IN-cell cites an OBSERVED code path / migration / doc.

### §A — STAGE AXIS (probe table, iterative to closure)

| current_stage | probe | ruling | reached_stage | evidence-or-reason |
|---|---|---|---|---|
| Scout run | predecessor | IN | cron/manual invocation | `deploy/com.knifeledger.scout.plist` (launchd), `scripts/run_scout.sh`, `main.py:main(argv)` |
| Scout run | successor | IN | human review queue | `storage/posts.py:_row` sets `review_status='pending'`; posts await a human |
| Scout run | parallel | IN | **Echo (Agent 2)** | migrations 0003-0006 `kl_posts/kl_comments/kl_commenter_profiles`; `docs/reference_kl_engagement_feed.md` (Echo being ported in); shares `shared/` + `agent_runs` |
| Scout run | feedback | IN | classifier belief-map | `classifier/ica.py` BELIEF_SLUGS sourced from vault Part VII False Belief Map; run metrics → `agent_runs.metrics` |
| Scout run | handoff (human) | IN | reviewer of `classified_posts` | `review_status pending/auto_rejected`; no code for the review UI in-repo |
| Scout run | storage | IN | Supabase `agents_dev`/`agents_prod` | `shared/db/client.py`, migrations 0001-0008 |
| Scout run | constraint/dependency-owner | IN | shared `agent_runs` contract (Bucket 3) | `docs/agent-contract.md`; `shared/runs.py:KLAgentConfig` Protocol |
| Scout run | affected-actor | IN | Greg (queue consumer) + operators whose posts are read | classified_posts feeds Greg's outreach; public posts are the input |
| Echo (parallel) | successor | IN | same human review queue / engagement feed | `kl_comments` + commenter classification; reference_kl_engagement_feed.md output shape |
| Echo (parallel) | storage | IN | same Supabase, shared `agent_runs` | migrations 0003-0006 |
| Echo (parallel) | constraint-owner | IN | same Bucket 3 contract | must satisfy `KLAgentConfig` — the contract's whole proof ("a second agent builds on shared/ with zero copy-paste") |
| review queue | successor | IN | Greg's outreach/engagement action | out-of-repo; the queue's reason to exist |
| review queue | human-handoff | IN | reviewer decision (act/discard) | no in-repo code; **ownerless seam** (see §E) |
| storage | constraint-owner | IN | migration discipline + RLS | migration 0006 (RLS), 0007 (schema expose), README |
| **Closure pass** | full probe set re-applied to Echo + review-queue + storage | added **no new stage** | axis fixed point reached | — |

**Closure pass:** re-running the full probe set against Echo, review-queue, and storage surfaced no stage not already listed (Echo's predecessor = same cron class; its feedback = same belief/queue; storage already IN). Fixed point reached.

**Ordered axis:** invocation → **[Scout run ∥ Echo run]** → shared run-lifecycle/storage → human review queue → Greg's action.

### §B — THE GRID

| stage | before | after | feedback | ownerless | artifact | human-handoff | constraint-owner | affected-actor | missing |
|---|---|---|---|---|---|---|---|---|---|
| **invocation** | launchd/cron (IN) | Scout+Echo (IN) | OUT: triggers don't loop | OUT: launchd owns it | plist (IN) | OUT: unattended | env/.env (IN) | OUT | **missing successor? OUT** — both agents wired |
| **Scout run** | invocation (IN) | storage+queue (IN) | belief-map source (IN) | OUT: main.py owns orchestration | classified_posts (IN) | reviewer (IN, §E) | agent_runs contract (IN) | Greg + operators (IN) | **missing: no per-source run record** — a source that silently fetches 0 is indistinguishable from disabled (see §1 / findings) |
| **Echo run** | invocation (IN) | storage+queue (IN) | same belief/commenter classes (IN) | **IN — ownerless: Scout↔Echo shared-table concurrency** (§E) | kl_* tables (IN) | reviewer (IN) | agent_runs contract (IN) | Greg (IN) | **missing: shared `agent_runs` has no `agent_name` filter enforced in reporting** — uncertain, →§F |
| **run-lifecycle/storage** | agent run (IN) | reporting/consumers (IN) | metrics backfill (IN, migr 0008) | **IN — ownerless: deprecated posts_* columns** (§E) | agent_runs.metrics (IN) | OUT: machine only | migration discipline (IN) | downstream reporters (IN) | **missing: metrics consumer** — who READS agent_runs.metrics? uncertain →§F |
| **review queue** | classified_posts write (IN) | Greg's action (IN) | OUT: no loop back to classifier from review | **IN — ownerless: no reviewer code in-repo** (§E) | pending rows (IN) | **IN: the core human handoff** | queue semantics (IN) | Greg (IN) | **missing: no feedback path** — a human "this classification was wrong" never returns to tune the classifier (IN → finding) |

### §C — THE SLICE

The build under audit = **Scout run** (invocation→fetch→classify→store) PLUS the **shared run-lifecycle/storage** spine it defines. Two lifecycle stages, one primary responsibility each (Scout = produce classified posts; shared = own the run contract). **Boundary note:** this spans >1 stage, but they were built together and the shared spine's entire purpose is defined by Scout as reference agent. Recorded as a **boundary exception** (not a rescope-block): the audit target is deliberately "Scout + the spine it anchors," because the claims-vs-behavior gaps live on that seam. Echo is a §D sibling, NOT in the slice.

### §D — SIBLING LEDGER

| sibling (IN-cell not in slice) | tag | evidence |
|---|---|---|
| Echo (Agent 2) | **building** | migrations 0003-0006 landed; `reference_kl_engagement_feed.md` says port in progress; no `agents/echo/` dir on disk yet → the CODE is `missing-unbuilt`, the SCHEMA is `built` |
| review-queue reviewer (the human UI/process) | **missing-unbuilt** | no in-repo code; `review_status` written but nothing reads it in this repo |
| metrics/reporting consumer | **missing-unbuilt** | `agent_runs.metrics` written (migr 0008) but no reader in-repo |
| resolved-channel-id writeback | **deferred-named** | `config.yaml` comment: "future improvement is to write resolved IDs back here" |

### §E — SEAM LEDGER

| from | to | owner | contract | evidence | missing-owner? |
|---|---|---|---|---|---|
| invocation | Scout run | main.py | argv → config → run | main.py:main | no |
| Scout run | storage | storage/posts.py + shared/db | upsert on source_url, dedup | posts.py | no |
| Scout run | review queue | storage/posts.py:_row | pending iff belief-match ∧ confidence≥threshold | posts.py:_row | no |
| **main.py** | **review-queue count** | **DUPLICATED** | `_count_queued` re-derives the SAME gate as `_row`, "kept in sync by hand" | main.py:52-68 | **YES — no single owner of the gate rule** |
| Scout ∥ Echo | shared `agent_runs` | shared/runs.py | both insert rows; `agent_name` distinguishes | runs.py | **YES — no enforced agent_name filter in any reader; concurrency unowned** |
| finish_run | deprecated posts_* columns | shared/runs.py:legacy_counts | mirror-write for "consumers still reading them" | runs.py:153 | **YES — claimed consumer (Echo/dashboards) does not read them in-repo; owner of the deprecation-completion is unnamed** |
| review queue | classifier (feedback) | — | NONE — no path exists | grid `feedback` cell | **YES — missing by omission** |

### §F — THE CUT

- **Echo code (missing-unbuilt):** DEFER — it's an active separate thread (`building`), not this audit's job to build. Cut: audit must not assume Echo reads/writes anything Scout depends on; flag the shared-table seam as the risk surface.
- **review-queue reviewer (missing-unbuilt):** DEFER (out of repo scope) — but the **missing feedback seam** (queue→classifier) is a real finding, carried to §1, NOT cut.
- **metrics consumer (missing-unbuilt):** DEFER naming, but carry the "metrics written, nobody reads" as a §1 finding (dead-output risk).
- **resolved-channel-id writeback (deferred-named):** DEFER — genuine minor optimization, correctly parked.
- **`agent_runs` concurrency / agent_name filter (uncertain):** terminates as a §1 finding (shared-table seam), NOT a silent skip.
- **deprecated posts_* mirror (ownerless):** terminates as a §1 finding (verify the cross-repo reader, then cut).

**Defeater (Phase -1, completeness claim — 4-part):**
1. **Named missing-component hypotheses:** (a) there may be a THIRD agent or a shared scheduler/orchestrator above both Scout and Echo that I OUT-ruled invocation-loop for; (b) there may be an out-of-repo reporting/dashboard that DOES read `posts_*` or `metrics`, which would flip two findings; (c) the `kl-engagement-feed` standalone repo may still be the live producer, making Echo-in-this-repo a not-yet-active sibling I mis-tagged `building`.
2. **Evidence sources checked:** repo file tree (no `agents/echo/`, no scheduler dir), all 8 migrations, agent-contract.md, reference_kl_engagement_feed.md, config.yaml, plist. NOT checked: the separate `kl-engagement-feed` repo; any Supabase dashboard / GHL reporting; the vault's Echo spec/plan docs referenced but not in this repo.
3. **Unresolved uncertainty:** whether ANY live consumer reads `agent_runs.metrics` or the deprecated `posts_*` columns (the whole "dead output" + "safe to cut legacy_counts" question); whether Echo is live or still frozen-standalone.
4. **Escalation transcript:** dispatched to an independent second-model map-read (fresh general-purpose agent, blind to this grid, given raw framing + repo evidence). Transcript folded in below.

**Self-classification: VALID** (names specific missing-X, cites what was/wasn't checked, states residual uncertainty, escalates). Escalation is the expected path for a completeness claim.

---

## 0a · FAILURE-CLASS
**Artifact — how a "multi-source fetch→LLM-classify→store agent on a shared spine" CLASS fails (first-principles, corpus empty):**
- **Silent partial-fetch:** one source returns 0 (auth lapsed, API shape drift, quota) and the run reports success on the other source's data; the gap is invisible.
- **Classifier drift / silent-fallback masking:** an unparseable LLM response falls back to "unclassified" and the post is lost from the queue with no signal that classification is degrading.
- **Duplicated business rule across layers:** the same threshold/gate encoded in 2+ places drifts.
- **Schema-deprecation half-migration:** old columns kept "for consumers" long after the consumer moved; nobody owns finishing the cut.
- **Shared-table multi-writer contention:** two agents on one `agent_runs` table; reporting that forgets to filter by agent conflates them.
- **Dead output:** a column/metric written every run that no live consumer reads.
- **No feedback loop:** human corrections to classifications never tune the classifier — the system can't learn it's wrong.

**Defeater:** this class-read could be miscategorized — the tool is as much "a platform-contract spine" as "a scraper," and spine-class failures (contract-too-narrow, false `built` tags) differ. Check: run 0a a second time under the "shared-platform-contract" label. → Done: that reframe surfaced the shared-table + false-consumer findings, which a pure-scraper lens missed. **VALID.**

## 0b · PRECEDENT
**Artifact:** No corpus wired (M1). But observed in-repo prior rulings on THIS tool: (a) `agent-contract.md` — "LIGHT contract, not a framework" (a deliberate anti-over-abstraction ruling); (b) migration 0008 — the metrics-over-columns decision explicitly reasoned "no fake zeros, no per-agent column sprawl" (Greg, PLAN.md Decision A); (c) the AST import-invariant test — a ruling that `shared/`→`agents/` must be enforced mechanically, not by convention.
**Defeater:** these are the tool's OWN self-justifications, which anchor toward "it's fine as built" (the exact bias 0b+4e exist to break). Check: carry each into 4e and challenge whether it still holds given the audit findings. → carried. **VALID.**

## 1 · CASE-SPACE
**Artifact (dimensions × guide-words; retro-audit = ACTUAL vs CLAIMED; findings emerge in the delta):**

| dim | guide-word | ruling | claims-vs-behavior delta |
|---|---|---|---|
| input | omission (a source returns 0) | **GAP** | run status can't distinguish "source disabled" from "source fetched nothing" from "source silently broke"; `_classify_run` treats attempted-with-0 as could-be-success. **F1** |
| input | other-than (API shape drift) | partial | fetchers catch exceptions per-source, but a shape change that returns wrong-but-parseable data (e.g. YouTube quota-partial page) is not detected |
| output | commission (wrong classification queued) | **GAP** | no feedback path; a wrong "pending" is never corrected back into the classifier. **F2** |
| output | omission (classify fallback silently drops) | partial | `_unclassified()` keeps the row in corpus (good) but there's no metric for "how many fell back" → a degrading classifier is invisible. **F3** |
| state | as-well-as (2nd writer on agent_runs) | **GAP** | Echo shares the table; no reader is guaranteed to filter `agent_name`; `_count_queued`-style reporting could conflate agents. **F4** |
| state | reverse (deprecated columns still written) | **GAP** | `legacy_counts` mirror-writes posts_* for a consumer not present in-repo; either dead code or a cross-repo dependency nobody named. **F5** |
| logic | part-of (business rule split across layers) | **GAP** | queue-gate in `main.py:_count_queued` AND `storage/posts.py:_row`, "kept in sync by hand" — drift trap. **F6** |
| invocation | part-of (extend to source #3) | **GAP** | `fetchers/base.py:Fetcher` Protocol claims "drop one file, no orchestrator changes" but has ZERO implementers; adding YouTube required hand-wiring in main.py. Claim ≠ behavior. **F7** |
| output (metrics) | omission (nobody reads) | **GAP** | `agent_runs.metrics` written every run (migr 0008); no in-repo reader → dead output OR out-of-repo consumer unnamed. **F8** |
| timing | delayed | OUT | no real-time constraint; batch cron job, staleness tolerated |
| timing | intermittent | partial | classifier retry logic exists (`retry_on_rate_limit`) — handled |

**Defeater:** the grid's cell-rulings could be wrong on F5/F8 specifically — both hinge on "no in-repo reader," which is a repo-scoped check that CANNOT see the separate `kl-engagement-feed` repo or a Supabase dashboard. Check: grep the sibling repo + confirm with Greg whether any dashboard reads `posts_*`/`metrics` before acting on F5/F8. Carried as an explicit blocked-precondition on those two findings. **VALID.**

## 3b · SEVERITY-FIRST RANKING (retro-audit; clustered by root cause)

**Cluster A — "one business rule, two hand-synced homes" (root: no single owner for a derived rule).** Severity **H** (silent wrong-queue on drift; the classifier's whole job).
- F6 (queue-gate duplicated main.py ∥ posts.py). — the live instance.
- F7 (Fetcher Protocol: a claimed single-owner extension seam that isn't wired — same disease, inverted: the abstraction that WOULD centralize source-handling exists but is bypassed). — SAME root: the orchestrator hand-wires what a contract claims to own.

**Cluster B — "silent partial / degradation invisibility" (root: run-status & metrics don't distinguish healthy-zero from broken-zero).** Severity **H** (a broken source or degrading classifier ships as green).
- F1 (source-omission indistinguishable from disabled).
- F3 (classifier fallback count not surfaced).

**Cluster C — "written output, no proven reader" (root: deprecation/consumer bookkeeping unowned across repo boundary).** Severity **M** (dead code at worst, hidden cross-repo coupling at worst — but not silent-wrong-data; gated on an external check).
- F5 (deprecated posts_* mirror-write).
- F8 (agent_runs.metrics reader).

**Cluster D — "shared-table multi-writer, unenforced partitioning" (root: the Bucket-3 contract owns columns but not read-time agent partitioning).** Severity **M** (bites when Echo goes live + a report forgets the filter; not yet firing).
- F4 (agent_runs agent_name filter unenforced).

**Cluster E — "no learning loop" (root: human review is a terminal sink, not a feedback source).** Severity **M** (the system can't discover its classifier is wrong; strategic, not acute).
- F2 (queue→classifier feedback path missing).

**Defeater (3b):** Cluster A lumps F6 (literal duplication) and F7 (unfulfilled abstraction) — are these really ONE root or two? Check: the fix for both is "make the orchestrator consume a single owned rule/contract instead of hand-reimplementing," so they share a remediation → one cluster holds. But F7 could ALSO be pure-YAGNI (delete, don't wire) — that's a genuine fork the human must rule. Flagged. **VALID.**

## 2 · CONTRACT
**Artifact:**
- **Input `config` (precondition: valid YAML + required env):** owner = `config.py` `_require_env` / `_read_yaml`, fails loud. **Real, owned.** ✔
- **Input `posts` from a fetcher (precondition: well-formed FetchedPost):** owner = each fetcher; but "well-formed" for a source that returns quota-partial data is NOT guaranteed — precondition has a **soft owner** (F1). ⚠
- **Output `classified_posts` write (postcondition):** PROMISE = "every row is a real fetched post with a classification, and pending ⟺ belief-match ∧ confidence≥threshold." REAL claim. ✔ BUT the same postcondition is re-computed in `main.py:_count_queued` → two owners of one claim (F6). ⚠
- **Output `agent_runs` finish (postcondition):** PROMISE = "run status reflects source outcomes." WEAK — `_classify_run` can't express "a source silently returned 0" (F1); postcondition is secretly "it ran to completion," not "the data is complete." ✗
- **`finish_run` legacy_counts (postcondition):** PROMISE = "consumers reading posts_* see current values." Owner of the CONSUMER = unnamed (F5). ✗

**Defeater:** the `agent_runs` postcondition critique assumes "complete data" is the intended promise; maybe the tool only ever promised "best-effort fetch, partial is acceptable." Check: confirm intent with Greg — if partial-is-fine is the design, F1 downgrades from correctness-gap to observability-gap (still real, lower severity). **VALID.**

## 3 · GREEN-CLAIM
**Artifact — invariant "done/green" should claim over the whole input space:**
> "For every run, the recorded status + metrics let a reader distinguish (healthy full fetch) from (partial fetch) from (source silently broke), AND every queued post's gate decision is computed by exactly one owner."
**Named falsifying input:** a run where Reddit auth has silently lapsed → `_fetch_reddit` catches, returns `[], hit_failure=True`, BUT if YouTube succeeds, `_classify_run` returns `partial` — and NOTHING records WHICH source produced zero or whether zero was expected. A reader sees "partial, N posts" and cannot tell a broken Reddit from a quiet news week. The current suite has NO test asserting this distinction → the green claim is an **example-oracle** (proves the pipeline runs on fixtures, not that health is observable over the input space).
**Defeater:** the invariant may be too strong — "exactly one owner of the gate" is a code-structure claim, not a behavior claim; a suite could satisfy behavior (both owners agree on all fixtures) while failing structure. Check: the real falsifier is a fixture where confidence == threshold exactly and the two owners' float comparisons diverge — write it; if they agree, the drift risk is latent-not-active (still worth fixing, lower urgency). **VALID.**

## 4 · ATTACK
**Mode-substrate:** premortem the EXISTING tool — "a bad artifact shipped anyway; how?"

- **(a) Key-Assumptions-Check:**
  - *Stated:* "shared/ never imports agents/" (enforced ✔). "Each source fails independently" (true ✔).
  - *Unstated & dangerous:* (1) "a source that's enabled will return data if healthy" — false, healthy sources legitimately return 0, which is WHY F1 is invisible. (2) "the queue gate in main.py and posts.py will stay in sync because they're short" — the classic hand-sync assumption. (3) "posts_* consumers exist" — asserted in a comment, never verified. (4) "Echo will satisfy the contract when it lands" — the contract's proof is claimed but Echo's code doesn't exist yet, so the contract is UNTESTED by a second real agent (its stated proof).
- **(b) Disconfirmation ("case-space is complete" — what disproves it?):** a disconfirming case = a failure that is neither input/output/state/logic/timing. Candidate: a **cost/quota exhaustion cascade** — YouTube quota burns across channels mid-run, later channels silently get 0, and this reads as "those channels had no recent videos." That's an input-omission the grid HAS (F1) — so it does NOT disprove completeness. Weak disconfirmation found → the grid holds for this pass, but see (d).
- **(c) Premortem ("it shipped and failed; post-mortem now"):** Six months out: Echo went live. A weekly report counted "posts_queued" off `agent_runs` without filtering `agent_name`, so Echo's runs inflated Scout's queue metric; simultaneously Reddit's API auth had silently lapsed for 3 weeks (F1) so the "healthy" numbers were all YouTube; and a threshold tweak to `_row` was never mirrored to `_count_queued` (F6) so the dry-run preview disagreed with the real queue. Three of the five clusters fired at once, none caught, because none is observable. **The post-mortem's one-liner: the system had no way to see itself degrade.**
- **(d) NEW-DIMENSION-CANDIDATE:** the grid's dimensions {input·output·state·logic·timing·invocation} are all INTERNAL. The premortem surfaced a variation not on any axis: **cross-agent / cross-repo COUPLING** (Echo ∥ Scout on one table; Scout ∥ the standalone engagement-feed repo; posts_* consumer possibly in a third place). This is a real dimension the original build never enumerated because at build time there was only one agent. **ACCEPTED.** Re-open: added as the lens behind Clusters C + D (F4/F5/F8) — already ruled IN the grid via the `state:as-well-as` and `output:omission` cells, so the re-rule confirms F4/F5/F8 are the cross-coupling dimension's cells. No NEW finding beyond those three, but their shared root (cross-boundary, not internal) is now named — which changes their remediation (they need a cross-repo/reporting convention, not a Scout code fix). Converged in one pass.
- **(e) Precedent-Challenge:** 0b precedent (a) "LIGHT contract, not a framework" — **confidence: high, SURVIVES** but with a caveat: the contract is light AND unproven (no 2nd agent live), so "it works" is aspirational. (b) migration 0008 "metrics over columns, no fake zeros" — **confidence: high, SURVIVES**, but it created the F5/F8 orphan-output residue as a side effect (the deprecation it started was never finished). (c) AST import-invariant — **SURVIVES, high** — genuinely good, no challenge.

**Weak-defeater escalations:** Phase -1 (completeness) → second-model read (below). Phase 1 F5/F8 → BLOCKED on an external check (sibling repo + dashboard) before action — routed to Greg, not self-cleared.

**Defeater (Phase 4 itself):** this whole attack was run by the same model that drew the grid — the premortem and new-dimension beats could share my blind spots. Check: the Phase -1 second-model read is the independent adversary; if IT names a component/dimension my Phase-4d missed, this attack was incomplete. Folded below. **VALID (escalated to second model).**

---

## Second-model map-read (escalation transcript)

An independent general-purpose agent drew its OWN 8-stage axis + component/seam list blind to this grid, then compared. **It CONFIRMED every one of F1-F8** with independent file:line evidence (queue-gate duplication, zero Protocol implementers + orchestrator hand-wiring, write-only posts_*/metrics, shared agent_runs multi-writer seam, missing review-queue reader). It independently reached my Phase-4d "cross-agent/cross-repo coupling" dimension (it found Echo=schema-only + Validation=spec-only, the shared-table seam untested by any 2nd writer).

**It named THREE items my Phase-4d MISSED. Adjudicated (constrained rejection per §protocol):**

- **F9 — ACCEPTED (new finding). `theme` column absent despite "mandatory day-one."** CONTEXT.md states theme "must exist on every stored signal from day one, or trends can't be reconstructed retroactively." There is NO `theme` in `classified_posts` (migration 0002) or `models.py:Classification`. A stated day-one data requirement is already violated in shipped schema → the trending capability is silently foreclosed. **New root cause → Cluster F below.** Re-opened Phase 1: adds a `state:omission (mandated field absent)` cell. Severity **M** (strategic capability quietly lost; not acute, but irreversible for historical rows once runs accumulate without it).
- **F10 — ACCEPTED (new finding, low). Migration-number collision.** Live `0008_agent_runs_metrics.sql` vs planned `0008_symptom_classification.sql` (Validation spec). Next Scout-extension migration collides. Severity **L** (caught at apply time, mechanical). → Cluster F.
- **F11 — ACCEPTED (new finding, low). Classifier-model doc drift.** `config.yaml` pins `claude-haiku-4-5-20251001`; `scout-scheduler.md` claims config pins `claude-sonnet-4-5`. Doc is stale/wrong about live config. Severity **L** (doc-only; but a reader trusting the doc mis-estimates cost/quality). → Cluster F.

**Not accepted as separate:** the second model's "review-queue UI missing" + "trending layer missing" + "symptom_tag spec-only" all fold into EXISTING findings (my §D missing-unbuilt siblings + F2 no-feedback-loop + the Echo-not-built sibling) — classified `already-owned`, cite §D + F2.

**New Cluster F — "capability promised in prose/schema, foreclosed or drifting in shipped reality" (root: docs+spec ran ahead of the schema/code, and nothing reconciles them).** Severity **M** (F9 drives it; F10/F11 are low riders). Distinct from Cluster A (A = a rule duplicated across code layers; F = a promise that never reached code at all). Holds as its own cluster.

**Escalation resolution:** grid survived the second-model read; every candidate accepted-and-folded (F9/F10/F11 → Cluster F) or rejected-with-classification (already-owned). Phase -1 completeness defeater is now **VALID + adjudicated**. Residual uncertainty (dashboard reader of posts_*/metrics) → Greg answered "need to check" → F5/F8 stay **BLOCKED-pending-Supabase-check**, NOT resolved.

## Named-section completeness check

- Phase -1 §A (probe table + closure pass) ✔ · §B (grid, no empty cell) ✔ · §C (slice + boundary exception) ✔ · §D (sibling ledger) ✔ · §E (seam ledger) ✔ · §F (cuts) ✔ · defeater VALID+escalated+adjudicated ✔
- 0a (failure-class) ✔ defeater VALID · 0b (precedent) ✔ defeater VALID
- 1 (case-space grid, F1-F8) ✔ + re-opened for F9 ✔ · defeater VALID (F5/F8 blocked-precondition noted)
- 2 (contract) ✔ defeater VALID · 3 (green-claim + falsifier) ✔ defeater VALID
- 3b (severity-first, clustered A-F) ✔ defeater VALID
- 4 (a-e all present) ✔ · 4d accepted new dimension + re-opened ✔ · defeater VALID+escalated
- Second-model read ran (mandatory, non-trivial build) ✔ · all candidates resolved ✔
- Structural verifier `verify-system-map.js`: **PASS**

**Walk COMPLETE.** 11 findings, 6 root-cause clusters (A-F), 2 findings (F5/F8) blocked on one external Supabase check. Boundary exception recorded (§C: slice = Scout + spine). One new dimension accepted (cross-agent/cross-repo coupling) + one new cluster from the second-model read (F, capability-promised-not-shipped).
