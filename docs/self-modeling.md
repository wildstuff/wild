# Self-modeling — relational self-knowledge (ADR-0034 dogfood)

A tribe accumulates knowledge about its own work — heuristics that paid
off, failure-modes to avoid. Historically that lived only in flat
`briefs/<cap>.md` files the chief had to **re-read every cycle**: prose,
not queryable, no relationships. Self-modeling puts that accumulated
learning into `wild:data` + the graph so the chief can ask its
understanding **relationally** ("what do I know about capability X")
instead of re-loading every brief.

This is eat-your-own-dogfood: Wild manages its own intelligence with its
own primitives — and validates the platform on itself. It is an
**extension** of existing pieces, not a new store: model-first born-types
(#928), the graph interface (#867), `reflect`, and the decisions trail.

## The boundary (load-bearing)

Only the **accumulated, relational learning layer** goes to
`wild:data` + graph. Everything else stays where it is:

- **Declarations** (mission, specs, blueprint) stay **FS-canonical** —
  two-entrances, human authority. They are NOT moved into `wild:data`.
- **Decisions** stay in their trail; a learning only **references** a
  `DEC-…` id (`decision_ref`), it does not re-model the decision.

## The moving parts

1. **Born-with ontology.** Every tribe is born with two empty types
   (the seed: `crates/runtime/providers-core/src/wild_data/self_knowledge_seeds.rs`;
   the birth seam: `crates/runtime/data-cli/src/self_modeling.rs`), seeded through the same
   idempotent, human-edit-wins `declare_tribe_ontology` path as a
   model-first `entity_model`, FS-canonical under `types/<slug>.yaml`:
   - `learning` — the insight fields `{id, summary, kind, severity,
     cap_ref, decision_ref, model_ref, created_at}`, plus the fields the
     later parts add (outcome history, commons provenance,
     supersession); the seed file is the full list. `write_authority:
     authored`; `summary` is marked `searchable` (part 7); the type sets
     `strict_validation: false`, because its kinds carry different
     shapes and police their own. Two graph relations:
     `about_capability` (`via_field: cap_ref`) to `capability`, and
     `cites` (part 8). (`model_ref` is ADR-0108 §4's domain-model
     anchor — a Type/Verb slug, an indexed reference like
     `decision_ref`, recalled by `find-by-field`.)
   - `capability` — a thin anchor node so a graph walk that *starts* from
     a capability has a pinned start type. The capability *declaration*
     still lives in specs; this is only a graph anchor.

   **Coverage.** No tribe needs a re-creation or a hand-applied type
   to hold today's shape. Root is declared at bootstrap; `tribe.create`
   declares the new tribe's own (exactly where model-first #928 seeds
   an `entity_model`); every deploy/start self-heals a tribe born
   earlier; every lake declares both types at its first open
   (`crates/runtime/wild-data-plugin/src/self_model.rs`); and the first
   commons sweep after a daemon start re-declares the seed into every
   tribe it reads, so a field the seed grew since arrives as the type's
   next version (no row is written). A write that still fails — no
   lake, a refused declare — comes back from `record_learning` as
   `{ok: false, error}`, never a crash.

2. **`reflect` writes relationally.** When a reflect tick surfaces a
   reasoning learning (behaviour already correct, but a heuristic /
   failure-mode emerged), the chief calls **`record_learning`** →
   `wild:data/store.upsert` against the `learning` type. The `cap_ref`
   value materialises the `about_capability` graph edge automatically on
   write (host-side projection). The id is a content hash so re-recording
   the same insight is an idempotent overwrite. The flat brief-delta path
   (`propose_change`) stays available; the structured path is additive and
   is the new value.

3. **Relational recall.** The chief calls **`recall_learnings`** to read
   its self-knowledge without re-reading briefs. One selector applies,
   in this order:
   - `lineage_of` → an outcome's attempt lineage over `cites` (part 8).
   - `query` → free text, recalled by meaning (part 7); it beats the
     keyed selectors below.
   - by `goal_form` → `query.find-by-field` on the indexed goal-shape key
     (prior `kind=outcome` learnings for exactly that shape).
   - by capability → `query.find-by-field` on `cap_ref`, or
     `via_graph` → `graph.descendants(capability, X, about_capability)`
     (the learnings reach the capability backward along the edge), then
     hydrate via `store.get`. `via_graph` reads the own lake only.
   - by `model` (ADR-0108 §4) → `query.find-by-field` on `model_ref`
     ("what have I learned about the `dunning` verb / the `invoice`
     type").
   - no selector → most-recent learnings (`store.list-records`).

   `scope: commons` routes the same selectors to the fleet commons
   (part 6). `limit` defaults to 20 and is clamped to 1..200.

4. **Injected recall (deterministic).** Outcome recall does not depend on
   the model deciding to call the tool. The standard runner re-keys the
   `goal_form` off a scored Result wake's `quality` verdict (the same
   verdict the outcome recorder uses), queries the indexed column, and
   puts the rows into the cycle's user-message preamble as `## Recalled
   outcomes for this goal-shape (auto-injected)` (only the static
   recall guidance sits in the system prompt, where it caches). The
   root tribe's chief gets the analog `## Recalled outcome ledger
   (auto-injected)` in its system prompt — one line per MISSION
   goal-shape pursued (`target=self` shapes stay out; root-scoped;
   learnings are tribe-scoped by design). Empty lake or fresh shape ⇒ no
   section, zero prompt-token cost. Each injection logs
   `loop.recall_injected` / `elder.design_recall_injected`, so recall is
   observable instead of inferred from the model's tool use. The
   `recall_learnings` tool stays for capability recall and for digging
   beyond the injected digest.

5. **Outcome history (ADR-0058 Strand 0).** Outcome records are
   **attempt-keyed**: the id hashes `(goal_form, target, strategy,
   cycle_ref)`, so re-running a strategy appends a row instead of
   overwriting the score, and `recorded_at` (full RFC-3339) totally
   orders same-day attempts. The injected digest renders one **score
   series per strategy** (`0.65 → 1.00 (2 attempt(s), mission)` — the
   line names the target; freshest strategy first, dropped counts
   named, a one-strategy evidence base called out explicitly); the
   design ledger renders the **trend per
   shape** (`first → best`, attempt + strategy counts). Outcome rows
   optionally carry `strategy_caps` (the worker's capability slugs —
   the globally-shared vocabulary that makes a row readable
   cross-tribe) and `cited` (the prior-outcome ids that were injected
   around the attempt — the Strand C efficacy seam). `record_learning`
   gates `kind`/`severity` to the closed vocabulary writer-side (the
   engine has no record-value enums) and returns the existing
   learnings for the same capability, so duplicates and contradictions
   surface at the moment of writing; capability recall is ranked
   operator facts first, then failure-modes, then heuristics — severity
   before recency within each.

6. **Knowledge commons (ADR-0058 Strand A).** The ROOT tribe's lake
   is the fleet's commons: a host reconciler (boot-flush + 60s
   convergence loop, `wild_knowledge::commons`) mirrors every tribe's
   shareable learnings — every `kind=outcome` row, and any row that
   carries a `cap_ref`, whatever its kind — into the root lake.
   Mirrored rows are re-keyed per source tribe and carry
   `source_tribe` + `source_key`; rendering shows foreign evidence as
   `(from <tribe>)` and never merges it into a local series. The
   reconciler also seeds the `capability` anchor records (tool slug +
   description) — from the live tool-provider registry first, then
   from the component catalog on disk — so `about_capability` graph
   edges land on real nodes. Derived state (ADR-0041 pattern):
   tribe lakes stay canonical, value-equal rows skip (no version
   churn), deleting the commons rows converges back. Writers are
   HOST-only (`host:knowledge-commons`) — a guest can never inject
   rows into another tribe's evidence.

   **The operator's facts.** A fact the operator promotes with
   `elder_record_operator_learning(scope=commons)` (a fact for every
   tribe; never a preference, and not open to an external principal) is
   not a mirror row: it is written straight into the root lake with
   `source_tribe` and no `source_key`. It is pushed into every tribe's
   chat frame — the `## What the operator told you` block
   (`wild-elder-tools`, `grounding::operator_statements`), beside the
   tribe's own operator facts and preferences — unless that tribe
   recorded its own fact on the same subject (ADR-0239 D7). The block
   is capped (`FACTS_MAX`, newest first, own and promoted together), so
   a promoted fact is a push only while it is among the newest.

   **The operator chat reads the commons** through the
   `elder_recall_learnings` MCP tool (the outside model's tool, in root
   and tribe chats): `scope=commons` by default, `scope=own` + `tribe`
   for one tribe's lake, by `goal_form` / `capability` / `model` /
   `query`. The host Elder runner that carried the outcome ledger into
   an Intake design prompt is gone (ADR-0316 D7); the ledger's one
   reader is the root tribe's chief (part 4), and because root's lake
   is the commons, that ledger is fleet-wide. The chat gets NO pushed
   lessons: the `## What <tribe> has learned` grounding section went
   with the built-in Elder turn (ADR-0418), and nothing reads a tribe's
   heuristics/failure-modes into a chat turn today — they are a pull
   through `elder_recall_learnings`.

   **Chiefs read the commons too (ADR-0058 Strand A2).**
   `recall_learnings scope: commons` routes the keyed selectors through
   the host-fixed `wild:data` verb `query.recall-commons`, and `query`
   through `query.recall-commons-by-meaning` — the two read-only,
   root-fixed cross-tribe reads (no guest write path into another
   tribe's lake). The chief reads the commons deterministically at
   three points (A2b/A2c): a **capability-lessons** section (`##
   Capability lessons — you + the fleet (auto-injected)`: own + fleet
   heuristics/failure-modes, failure-modes first) in the user-message
   preamble of every standard cycle before it dispatches; a **commons
   outcomes** sub-section beside the goal-shape digest on a scored
   Result wake; and the same capability lessons appended to the
   reflect prompt before it records a new learning (so it revises
   instead of duplicating). The outcome sections are keyed by
   `goal_form`. The lessons section is NOT keyed by the cycle's
   capability: it queries the indexed `kind` column (`heuristic`,
   `failure_mode`) and keeps every row that carries any `cap_ref` — so
   it shows lessons about every capability, and leaves out only the
   cap-less ones. `target=self` autonomy rows — outcomes under a
   `self:` goal-form, with no `cap_ref` — reach neither (ADR-0057 fit).

   Observability: `loop.commons_mirror` (a sweep that mirrored or
   retired a row) + `capability.anchors_seeded` + one `audit.effect`
   summary row per sweep that mirrored a row or seeded an anchor (a
   retire-only sweep writes none).

7. **Semantic recall (ADR-0058 Strand B).** Exact-match keys
   (`goal_form` check-ids) never collide across freely-authored tribes,
   so a learning is also recallable by MEANING. The seed marks
   `summary` `searchable`; there is no `summary_vec` value field. The
   host's declare road turns the mark into a derived carrier field that
   the LAKE embeds — on write, and again when an embedding is due —
   under the embedding model the daemon has wired. No host reconciler
   backfills any more; `wild_knowledge::embed` only holds the adapter
   registry that host-side consumers reach. No model wired and no embed
   on the lake yet ⇒ the carrier is declared without one and nothing
   fills it. The mark is part of the seed, so it reaches a tribe the
   way the type does (part 1).

   The read is `recall_learnings query=…`: the own lake through
   `query.find-by-meaning`, the commons through
   `query.recall-commons-by-meaning` (part 6); `elder_recall_learnings`
   takes `query` too. Fail-soft: when recall by meaning has no answer
   to give, the chief gets the most-recent list with a note that says
   so, never an error.

   There is no auto-injected "near goal-shapes" section: its function
   and its one caller (the host Elder runner's Intake design turn,
   deleted with that runner, ADR-0316 D7) are gone. The `near_shapes`
   probe in the embed conformance suite (`llm-adapter-conformance`)
   remains and checks that a live embedding model separates near pairs
   from far ones.

8. **The earned graph edge (ADR-0058 Strand C).** Until now the
   `about_capability` edge was decoration (depth-1, scalar, anchors
   unpopulated). Strand C lands the first relation the graph genuinely
   earns: `cites` (`learning → learning`, self), materialised ONE edge
   per element of the `cited` array via the array-`via_field` projection
   generalisation. Today `cited` carries the prior outcomes in context
   when an attempt was produced, so `cites` is an attempt LINEAGE;
   `recall_learnings lineage_of=<outcome-id>` traces it both ways —
   `built_on` (outbound `neighbors`: what it built on) and `cited_by`
   (inbound `descendants`: later attempts that cited it — the read no
   single `cited` field can give, which is what earns the edge). The
   relation is part of the seed, so it reaches a tribe the way the type
   does (part 1). **Strand C-B (SHIPPED):** `record_outcome` also
   cites the capability lessons that existed for the worker's capability
   at production time (re-derived at record time — the record-before-
   inject mirror), so the same edge becomes a lesson's *windowed
   efficacy*: its `cited_by` outcomes are exactly those produced AFTER
   it was recorded (its post-recording window). The reflect tick gets a
   deterministic `## Learning efficacy — reconsideration candidates
   (auto-injected)` digest surfacing lessons whose window scores
   systematically low (mean < 0.5 over ≥ 3) as
   RECONSIDERATION candidates. Two honest bounds: it is ABSOLUTE not
   counterfactual (the "before" outcomes don't cite the lesson and
   aren't compared — so it never proves causation, hence reconsider not
   auto-demote), and per-lesson only to the degree lessons on one
   capability were recorded at different times (co-recorded lessons
   collapse toward a per-capability signal). Reach is bounded by the
   worker→capability map (`primary_tool_name_for`) that populates
   `cited` — a worker with no known capability cites no lesson, so a
   richer roster is a follow-up.

9. **Operator-feedback candidates (issue #4712 Slice B).** A decision
   the operator REJECTS with a stated reason
   (`decision_resolve outcome=rejected note=…`) no longer feeds only the
   autonomy statistics: the hook-carrying resolve seam
   (`daemon-lib::manager::decisions_backend`) records the reason
   deterministically as ONE `target=self kind=outcome` learning on the
   `self:operator-feedback` goal-form
   (`common::self_modeling::operator_rejection_candidate`) — the FACT
   ("operator rejected `<rule_key>` because …"), with `decision_ref`
   provenance back to the trail row and `judge_score 0.0` (a rejection
   IS the operator's zero score). The same note also lands as the
   DDR `rejection_reason` (the note wins; with no note, a non-empty
   outcome blob is still the fallback). Deterministic here means the
   EVENT reliably produces the record — attempt-keyed on the decision
   id, so a
   retried resolve collapses onto one row (upsert, never a duplicate);
   a reason-less rejection records nothing (no lake litter). Whether
   the reason GENERALISES into a `heuristic` / `failure_mode` stays
   with the reflect cycle's model judgement — the quality filter is
   not bypassed. Recall works through the existing surfaces
   (`recall_learnings goal_form=self:operator-feedback`, plus semantic
   recall over the `searchable` note summary); a deterministic reflect
   PUSH (an `autonomy_history_digest`-style injection) is the named
   follow-up. Observability: `loop.operator_feedback`. Guests can never
   mint these rows — the WIT resolve shape carries no `note`, so the
   plugin conversion pins it to `None`.

The chief world imports `wild:data/{ontology, store, query, graph}`; the
vocabulary (slug / field / relation names) is shared host↔chief via
`common::self_modeling` so the writer and the schema can't drift.

## Versioning (living)

Self-knowledge accumulates and evolves: the ontology is content-addressed
by `schema_hash` (version-independent), so an edited `types/learning.yaml`
bumps to a new version while identical content is a no-op. Learnings
themselves are upserts (revisable), not write-once.

## Toggle

`WILD_SELF_MODELING` (`cfg.tribe.self_modeling`, default **on** —
additive). Off → the `record_learning` / `recall_learnings` tools are not
advertised and the flat brief path is untouched. The flag does not govern
the types: a lake declares `learning` and `capability` at its first open
either way, reserved and empty until a chief writes to them, so
`wild data type ls` lists both with the flag off. Read host-side at deploy
and **stamped into the chief component's `wasi:config/runtime`**
(`wild-self-modeling`) so the wasm runners gate their own tool surface. A
daemon with no `wild:data` surface opens no lake and holds neither type. See
[`config-vars.md`](config-vars.md).

## Forgetting — the learning-hygiene sweep

Learnings accumulate unbounded and silently crowd the recall windows
(every digest scans a fixed window; the oldest rows push the newest
out). The records already carry their own evidence — `recorded_at` /
`created_at` is the clock, an outcome's `cited` array is the usage
testimony — so forgetting needs no counters. A host sweep (riding the
DDD-reconciler tick, `WILD_TRIBE_DDD_RECONCILE_SECS`, plus one
boot-flush; **all** tribes, not lane-gated) asks the one shared verdict
`common::self_modeling::stale_learnings` which rows to let go — three
rules, in this order:

- **Refusal echoes** — a row of ANY kind whose summary only repeats a
  tool's schema refusal: it carries both a refusal phrase and a
  schema-shaped detail. No clock — such a row is worthless the moment
  it lands, and waiting for it to fall out of use only lets it crowd
  the recall window meanwhile. The match leans towards catching too
  much on purpose, because the sweep only proposes.
- **Outcome-history compression** — per `goal_form` group past
  `OUTCOME_PRUNE_MIN_GROUP` (8), retain the newest
  `OUTCOME_KEEP_RECENT` (5) plus the single best-scoring witness; the
  rest is superseded history.
- **Uncited-lesson aging** — a `heuristic`/`failure_mode` older than
  `LEARNING_STALE_AFTER_DAYS` (45) that no retained outcome cites, with
  at least one outcome recorded since (proof the loop ran and had the
  chance to cite it). A tribe with no outcome traffic never forgets —
  zero evidence is not evidence of disuse.

**The commons follows the origin.** Mirrored commons rows carry
`source_tribe` + `source_key`; the 60-second mirror reconciler retires a
mirror whose origin row was tombstoned (both stamps present, the origin
lake answered this sweep, definite `NotFound`) — so an accepted prune
never leaves an orphan in the fleet recall, and there is no second
policy or gate at root: the origin accept WAS the decision. The inverse
stays convergent (a mirror deleted while its origin lives is re-created);
a deleted tribe's fleet evidence stays; pre-stamp legacy mirrors are kept.

The sweep only ever **proposes**: one curation change-folder per tribe
(`learning-hygiene-<12hex>`, content-addressed over the prune KEYS so a
pending proposal dedups while day counters tick), risk `low`, no
auto-accept stamp — the operator accepts, or the `data.curate` autonomy
rule merges it if armed. Accept tombstones the keys via `store.delete`
(append-only; the event log keeps full history). A pruned insight that
proves needed again is simply re-recorded — content-hash ids make that
idempotent.

## Deferred (not P0)

Full-text recall in the chief's `recall_learnings` (the platform has
`query.find-by-fts`; the chief's recall does not call it) + a pluggable
`wild:learner` · replacing `briefs/<cap>.md`
entirely (P0 is additive — ADR-0058 pins the flip-off gate) · modelling
decisions themselves as `wild:data` · automatic relation inference
(ask-don't-hallucinate).
