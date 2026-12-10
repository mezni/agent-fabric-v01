# ArchFlow — PRD Review Checklist

**Reviewed document:** [`docs/product.md`](./product.md) (v1.1, 994 lines)
**Review date:** 2026-12-09
**Status:** Open — decisions required before Domain Modeling / System Design

Line references point at `product.md` **v1.1**. If the PRD is edited, re-locate by heading instead of line number.

**How to use this file:** work top-down. P0 items are decisions that change the data model or the core regeneration semantics — resolve them before writing the domain model. Check items off (`[x]`) and append the chosen resolution inline so the PRD can be updated in one pass later.

**Summary of blocking decisions**

| ID | Question | Affects |
|---|---|---|
| D1 | Can only approved versions be generation sources? | Stale detection, source refs, journeys |
| D2 | How does staleness propagate (draft sources, transitive deps, deleted sources)? | Data model, §5.8 rules |
| D3 | Which Mermaid syntax represents C4 Context/Container/Component? | Diagram engine, prompts, export |
| D4 | What are the `GenerationJob` and `Proposal` entities and their states? | Async generation, §5.8, Generation History |
| D5 | What is in the MVP vs. the target set for doc/diagram types? | Scope, nav, DoD, FRs |

---

## P0 — Blocking (resolve before domain modeling)

### D1. Approved-vs-saved source rule
- [ ] **Pick one rule for what may be used as a generation source.**
  - Conflict: §5.3 (L274-282) makes *approved* the review gate; §5.4 (L286) says "approved **or saved**"; §6.4 (L596) and the §5.8 example (L536) assume approved.
  - **Recommendation:** only *approved* versions can be generation sources. This makes Rule 3 deterministic and keeps the "approval = reviewed source of truth" story intact.
  - Decision: ______

### D2. Stale detection semantics
- [ ] **Do draft source versions trigger staleness?** Rule 3 (L500-502) says "advances to a newer version" without qualifying approval. Recommendation: no — only approved source versions count (depends on D1).
- [ ] **Is staleness transitive?** Idea v2 → PRD (stale) → Diagram (built from PRD). Does the diagram go stale immediately, or only after the PRD is regenerated? Recommendation: stale propagates one hop per regenerated version; a diagram whose *direct* sources haven't advanced stays "current" but inherits a "downstream source stale" notice. Document whichever you pick.
- [ ] **Multi-source artifacts.** State that an artifact version tracks *all* source versions it used, and is stale if *any* referenced source has advanced.
- [ ] **Source archived/deleted.** Define the outcome: artifact stays current? marked stale? blocked from regeneration?
- [ ] **Stale representation.** State whether "stale" is **derived** (compare recorded refs to current source versions) or a stored flag. Recommendation: derived, with an optional denormalized cache column.
- [ ] **Restore interaction.** §5.3 (L266-268) offers "Restore previous versions" while Rule 1 (L490-492) says versions are immutable. Define restore = *create a new version containing the old content* (e.g. v3 from v1), and note downstream refs to v1 stay stale.

### D3. C4 diagrams in Mermaid
- [ ] **Decide the rendering strategy.** The diagram table (L343-352) lists Context/Container/Component, but the supported Mermaid list (L381-385) only names `flowchart`, `sequenceDiagram`, `erDiagram`. Mermaid's C4 support (`C4Context`/`C4Container`/`C4Component`) is experimental and is *not* in that list.
  - Option A: use Mermaid C4 syntax, accept "experimental" risk, validate carefully.
  - Option B: emulate C4 levels with `flowchart` conventions (subgraphs for containers, etc.) and own the layout conventions.
  - **Recommendation:** Option B for the MVP — deterministic rendering and export beat an experimental grammar.
  - Decision: ______
- [ ] **Add a source→diagram mapping table.** e.g. Context ← Idea/PRD; Container ← System Design; Component ← System Design/Domain Model; Sequence ← Functional Spec; ERD ← Domain Model/API Spec. State that an ERD generated from a raw idea is out of scope.

### D4. Generation job and proposal entities
- [ ] **Define a `GenerationJob`** with states (`queued → running → succeeded | failed | cancelled`), inputs, retries, error payload, timings, token usage/cost, prompt version, model.
- [ ] **Define a `Proposal`** as a first-class entity with states (`open → accepted | rejected`), the base artifact version, the proposed content, source-version diff, and generation metadata. The §5.8 lifecycle (L526-532) implies this entity but it never appears in §5.7 or the FRs.
- [ ] **Decide the acceptance workflow for mixed-quality proposals.** Rule 5 (L516) is atomic accept/reject; §5.4 (L323) allows section regeneration. Recommendation: section regeneration modifies the *proposed* version; acceptance stays atomic; recovery path is accept → new version → manual edit.
- [ ] **Decide cancel/retry.** Can a user cancel a running job? Is retry a new job or a resumed job?
- [ ] **Define `Generation History`** (nav item, L892, but unspecced): what it lists, scope (per project), retention, visibility.

### D5. MVP vs. target scope
- [ ] **Split the doc/diagram-type tables.** §5.4 (L288-299) lists 7 document types; MVP §9.4 covers only PRD + System Design; FRs only FR-012/013. Mark the tables "MVP" vs "post-MVP" (or "target set"). Same for diagrams: `Flowchart` (L352) is not in MVP §9.5 or the nav.
- [ ] **Reconcile the nav tree (§11)** with MVP scope: `User Personas`, `Requirements` (L875-876), `Generation History` (L892), `Account Settings` (L896) have no requirements or journeys. Spec them or remove them from the MVP tree.
- [ ] **Reconcile §15 Definition of MVP** with the FRs: DoD omits async status/error handling, version comparison (FR-025), account settings, and archive (FR-006). Add or downgrade.

---

## P1 — Contradictions to fix in the PRD

- [ ] **Diagram approval is undefined.** Documents have a lifecycle + FR-030; diagrams do not. Either state "diagrams need no approval" or add lifecycle + FR + journey step. (`L331-337`, `L608-620`)
- [ ] **"Manage project ownership"** (L193) contradicts the single-user MVP (L235-239, `L941`). Remove, or define ownership transfer (needs a second account — out of scope).
- [ ] **"Generate structured content from raw notes"** (L270) is an AI capability with no FR and no step in journey §6.3. Add FR + journey step, or drop it.
- [ ] **"View recent project activity"** (L195) is absent from MVP scope §9.2 and the FRs.
- [ ] **Journeys missing for:** version comparison (FR-025), archive/unarchive, generation failure display, proposal rejection retry. Add short journeys or drop the requirements.
- [ ] **Per-type document templates.** The single skeleton (L300-315) does not fit ADRs or API Specifications. Specify per-type section templates.
- [ ] **Archive reversal.** Define whether an archived project can be unarchived and whether archived projects accept writes.

---

## P2 — Missing requirements

- [ ] **Concurrency / optimistic locking.** Two browser tabs can fork a version. Requirement: every version records the base version it was created from; conflicting saves are rejected with a diff/merge prompt.
- [ ] **Rate limiting and quotas.** §8.2 (L698-707) has no rate limiting or per-user generation quota, yet cost is tracked. Add a simple per-user/day quota and state whether **FR-029 cost tracking** (L681) is internal observability or user-facing.
- [ ] **Who configures limits?** "20,000 tokens, configurable" (L427) + FR-031 "Configure generation limits" (L683) — there is no admin persona. Decide: env/config file managed by operator, or per-user workspace settings UI. Recommendation: operator config for MVP.
- [ ] **Account lifecycle.** Password reset, email verification, session expiry/refresh (implied by "access token management", L228), account deletion. Explicitly resolve **account deletion vs. immutable history** (§8.3, L715).
- [ ] **Validation rules for generated documents.** "Validate generated content" (L405) is unspecified for Markdown. Define: required sections present, source-ref metadata present, length bounds, forbidden content. Diagram validation (syntax) is already defined — mirror it.
- [ ] **Async UX contract.** How does the client learn job status — polling, SSE, websocket? What is shown on failure, on timeout, on retry? (§8.1 only says "users must receive status and error information", L696.)
- [ ] **Accessibility and responsive requirements.** Add at least a WCAG 2.1 AA target and a minimum viewport for the workspace/diagram canvas.
- [ ] **Telemetry/analytics.** §10 defines metrics but nothing requires instrumenting them. Add an NFR for event tracking sufficient to compute the §10 tables.
- [ ] **Prompt-injection mitigations.** §8.2 (L704) names the risk but not the mitigation. Require: untrusted input delimited, output schema-constrained, generated content never executed as instructions/tools.
- [ ] **Server-side diagram rendering.** SVG/PNG export + async generation imply headless rendering (`mermaid-cli`/headless browser). Record as an explicit implementation dependency with a version pin.

---

## P3 — Metrics and NFR precision

- [ ] **"Generated PRD sections retained with minor edits ≥ 70%"** (L843) — define "minor" and the measurement method (edit-distance threshold? reviewer rubric?).
- [ ] **"Reduce manual documentation effort by 50%"** (L856) — define the baseline and how it is measured.
- [ ] **"Manual changes lost during regeneration: 0"** (L836) — phrase as a test invariant ("a property test asserts no accepted proposal discards a user edit") rather than a forecast.
- [ ] **Performance baselines** (L691-694) — state load assumptions (concurrent users, artifact size) and the network vantage point for "dashboard < 2 s".
- [ ] **Deduplicate "Generation Limits"** (§5.6, L419-434) against §8 — keep targets in one place and cross-reference (retry policy, timeout, cost live in §8.x; per-type time targets in §8.1).
- [ ] **Data model for tags and status.** Define tags as free-form vs. controlled vocabulary, and project status as `active | archived` (no soft-delete?) — decide whether a delete path exists at all.
- [ ] **Artifact type duplication.** §5.7 (L440-447) lists "Architecture diagrams" and "Sequence diagrams" as artifact types while §5.5 lists diagram types; consolidate into one taxonomy.

---

## P4 — Editorial / structural

- [ ] **Add a glossary** distinguishing: artifact, artifact version, idea version, document, diagram, proposal, generation job, staleness.
- [ ] **Clarify whether idea versions are artifacts.** §5.7's artifact types exclude ideas, but §5.8 refers to "source artifact version IDs" for ideas. Either unify the model or add an explicit note that ideas use a parallel version store.
- [ ] **Source refs on hand-written versions.** Rule 2 (L496-498) covers "every *generated* artifact version"; define what a manually created artifact version records (empty refs → never stale?).
- [ ] **AI Architect persona (§3.2)** has no product consequence. Either add AI-specific templates/sections (LLM providers, evals, RAG, observability) or merge it into Software Architect.
- [ ] **Add a revision-history table** to the PRD header (v1.0, v1.1, …) since the doc already carries version numbers.
- [ ] **Declare explicit non-goals for:** i18n/localization, offline mode, mobile-native apps, data retention window, bulk import.
- [ ] **Cross-reference §10 targets** to the features that make them achievable, so stale metrics are caught on review.

---

## Suggested disposition

1. Answer D1–D5 (one short ADR each, or a single `docs/decisions/0001-mvp-core-semantics.md`).
2. Apply P1 + P2 edits to `product.md` as v1.2.
3. Then start Domain Modeling with the resolved `Artifact / ArtifactVersion / GenerationJob / Proposal / SourceReference` model.

*This file is a review artifact and can be deleted once its items are folded into the PRD or the decision records.*
