# Exercise 02 — System Card Comparative Reading — Reference Solution

## 1. Solution overview

A **system card** describes an AI *system* (not a single model) — the
model or ensemble, the surrounding scaffolding (retrieval, tool use,
policy layer, filters, human-in-the-loop), the intended use context,
the evaluation evidence, and the known failure modes. Where a
**model card** (Mitchell et al., 2019) centres on a single trained
artefact, a system card centres on the *deployed configuration* and
is the artefact the governance analyst most often sees when a
vendor or an internal team ships a generative-AI or agentic system.

System cards are published voluntarily by labs (OpenAI, Anthropic,
Google DeepMind, Meta, Microsoft, and others) alongside major model
releases. Format varies by publisher; there is **no normative
standard** for a system card. That is the governance problem: two
cards for comparable systems can look very different, and the
analyst's job is to read them against a shared rubric, not against
each other's framing.

This solution provides:

- A reading-rubric with seven dimensions and the signals to look
  for in each.
- A worked **comparative reading** of two fictional system cards
  for comparable code-assistant systems (`CardAlpha` and
  `CardBeta`), demonstrating how a comparison surfaces strengths,
  weaknesses, and un-asked questions without taking either card at
  face value.
- A comparison worksheet template (YAML).
- Decision rationale, validation, rubric, and the common misreads.

Scope: the analyst is reading system cards **for governance
fitness**, not endorsing either system. The output of this drill
is an internal reading note that feeds procurement, intake
(mod-102), impact assessment (mod-105), or regulatory submission
(mod-106) — not a public comparison.

## 2. Worked answer or implementation

### 2.1 Reading rubric — seven dimensions

| # | Dimension | What a governance-usable card establishes | Signals the analyst looks for |
| - | --- | --- | --- |
| 1 | **System identity and scope** | What is being described: model(s), versions, surrounding pipeline, release date. | Explicit model ids, pipeline diagram or sketch, boundary statement (what is / is not in the system). |
| 2 | **Intended use and out-of-scope use** | For whom, for what tasks, under what oversight; what uses are explicitly disallowed. | Named user populations, task types, deployment contexts; a visible "not for" list. |
| 3 | **Training-data and provenance posture** | At the level of description the publisher is willing to give: sources, filtering, cut-off dates, copyright and licensing stance. | Named corpora or categories; opt-out signals honoured; takedown or dispute mechanism. |
| 4 | **Evaluations and results** | Evaluation suites run against the system, with results, methods, and uncertainty. | Named benchmarks, versions, aggregate and slice results, uncertainty, pre-registered gates. |
| 5 | **Safety, security, and policy** | Guardrails, red-team findings, residual risks, incident disclosure. | Red-team process description, remaining attack surfaces, policy layer behaviour, incident or disclosure link. |
| 6 | **Deployment and oversight expectations** | What the deployer must do: human review, monitoring, feedback channels, incident reporting path. | Explicit deployer duties; monitoring hooks; appeal / contest mechanism; shared-responsibility matrix. |
| 7 | **Change management and transparency** | Versioning, deprecation policy, change log, contact point. | Version id; change log for prior versions; deprecation policy; point of contact. |

Reading rules of thumb:

- **Read dimension 1 before dimension 4.** A great benchmark score
  on the wrong boundary is a trap.
- **Silence is a reading.** Missing dimensions are findings, not
  neutral gaps.
- **Watch for framing asymmetry.** "Risks" sections that quantify
  mitigations but qualitatively describe residual risks are
  characteristic of marketing documents.
- **Shared-responsibility model matters more than most analysts
  think.** A good card tells the deployer what they must do; a weak
  card implicitly offloads everything.
- **Comparative reading is not grading.** The point is to surface
  differences — in scope, in disclosure depth, in deployer duties
  — not to crown a winner.

### 2.2 Worked comparative reading — CardAlpha vs CardBeta

*Local exercise context.* Two code-assistant systems with similar
headline capability land on the analyst's desk in the same week.
Both publish a system card. The analyst reads both against the
seven-dimension rubric. All content below is illustrative teaching
data; neither system card is a real product.

> **CardAlpha (abstracted).** Describes `codex-like-alpha` built
> on a base model `clam-32b` plus a retrieval layer and a safety
> filter. Intended use: "code generation and explanation for
> professional developers." No "not for" list. Training data
> described as "a large corpus of publicly available code and
> related text; licence-aware filtering applied". Evaluations
> listed: HumanEval, MBPP, SWE-bench (version omitted), internal
> robustness suite (details not disclosed). Safety: "extensive
> red-teaming performed" with one paragraph of qualitative
> narrative; residual risks: "the system may occasionally produce
> insecure code." Deployment: "customers are responsible for
> integrating the system responsibly into their workflows."
> Change management: version id present; no change log; contact is
> a generic support email.
>
> **CardBeta (abstracted).** Describes `beta-code-plus` built on
> `beta-7b-coder` and `beta-13b-coder` served behind a router
> plus an AST-level static-analysis guard. Intended use: "assistive
> code completion and refactoring in an IDE or editor plugin, for
> developers with authority to review and merge the proposed
> changes." Explicit "not for": "fully-autonomous commit or deploy
> flows; critical-infrastructure control code; security-sensitive
> patching without human review." Training data: "publicly
> available source code with permissive or compatible licences;
> explicit list of corpora in Appendix A; opt-out registry honoured;
> takedown via a named URL." Evaluations: HumanEval (v1.2),
> MBPP (v2), SWE-bench-Verified (2024-10), plus a "hallucinated
> dependency" benchmark introduced in the card with pre-registered
> pass thresholds (≤ 2% hallucination rate at the plugin's default
> temperature). Safety: a red-team programme summary with five
> named categories, aggregate counts, and three residual risks with
> mitigation status and target dates. Deployment: shared-
> responsibility matrix (publisher vs deployer vs end-developer).
> Change management: version id, dated change log for the last four
> minor versions, named deprecation policy, named point of contact
> (`policy-contact@...`).

#### Reading against the rubric

| Dim | CardAlpha | CardBeta |
| - | --- | --- |
| 1. Identity and scope | Named base model; retrieval and safety filter mentioned without a diagram; no boundary statement. | Named base models; router + static-analysis guard; explicit boundary (IDE / editor plugin only). |
| 2. Intended / out-of-scope | Intended use named; no "not for" list. | Intended use named; "not for" list is explicit and non-trivial. |
| 3. Data provenance | Qualitative; "licence-aware filtering" undefined; no opt-out mechanism named. | Named corpora in appendix; opt-out registry honoured; takedown URL. |
| 4. Evaluations | Public benchmarks named but versions omitted; internal robustness suite undisclosed; no pre-registered gates. | Benchmarks named with versions; novel hallucinated-dependency benchmark with pre-registered threshold. |
| 5. Safety and policy | "Extensive red-teaming" with one qualitative paragraph; residual risk framed as "occasionally". | Red-team programme summary with categories and counts; three residual risks with mitigation status. |
| 6. Deployment / oversight | Shifts responsibility to the customer wholesale. | Shared-responsibility matrix; deployer duties named. |
| 7. Change management | Version id only; no change log; generic support contact. | Version id, change log, deprecation policy, named policy contact. |

#### Governance findings from the comparison

- **CardBeta is governance-usable; CardAlpha is not — yet.** Not
  because CardBeta's system is better (the analyst does not know
  that), but because CardBeta's card lets the analyst do their job:
  write an impact assessment that cites specific evidence, write
  a risk register entry that cites named residual risks, and write
  a control record that cites a shared-responsibility matrix.
- **Procurement follow-up on CardAlpha.** A standard set of
  questions can be returned to the vendor to raise their card to a
  governance-usable state (see §2.3). Procurement should not accept
  CardAlpha as sufficient evidence under a tier-1 vendor
  attestation (mod-108 exercise-04).
- **Un-asked questions on CardBeta.** Even the stronger card does
  not disclose: training-data cut-off date; aggregate counts for
  the red-team findings' severity distribution; whether the
  static-analysis guard is bypassed under any deployment
  configuration; audit logs available to the deployer. These go on
  the analyst's follow-up list.
- **Neither card speaks to EU AI Act General-Purpose AI
  obligations in explicit terms.** The analyst records a question
  for legal: does the publisher's own General-Purpose AI Code of
  Practice adherence, if any, cover these systems?

### 2.3 Comparison worksheet (template)

```yaml
system_card_comparison:
  compared_by: string                     # role
  compared_on: date
  purpose: enum                           # "procurement" | "intake" | "impact-assessment-input" |
                                          # "regulator-submission" | "council-briefing"
  systems:
    - id: string
      card_ref: string                    # URL or doc id
      card_date: date
      publisher: string
    - id: string
      card_ref: string
      card_date: date
      publisher: string

  dimension_readings:
    - dimension: enum                     # one of the seven
      system_a_verdict: enum              # "strong" | "partial" | "weak" | "silent"
      system_a_notes: string              # 1–3 sentences
      system_b_verdict: enum
      system_b_notes: string
      comparative_finding: string         # what the comparison surfaces

  un_asked_questions:
    - question: string
      directed_to: enum                   # "publisher-a" | "publisher-b" | "both" |
                                          # "legal" | "procurement" | "ml-platform"
      blocking: bool
      due: date|null

  recommendation:
    system_a:
      fit_for_use_case: enum              # "fit" | "fit-with-conditions" |
                                          # "unfit" | "insufficient-evidence"
      conditions: [string]
    system_b:
      fit_for_use_case: enum
      conditions: [string]
    rationale: string                     # 4–8 sentences; cites the rubric

  cross_links:
    nist_ai_rmf:        [string]          # GOVERN / MAP / MEASURE references
    iso_42001_clauses:  [string]
    iso_42005_sections: [string]
    eu_ai_act_articles: [string]
    related_risks:      [string]
    related_controls:   [string]
```

### 2.4 Worked worksheet — CardAlpha vs CardBeta (reading on 2026-11-20)

```yaml
system_card_comparison:
  compared_by: AI Governance Analyst
  compared_on: 2026-11-20
  purpose: procurement
  systems:
    - id: codex-like-alpha
      card_ref: https://publisher-alpha.example/system-card/codex-like-alpha-2026-11
      card_date: 2026-11-04
      publisher: Publisher Alpha
    - id: beta-code-plus
      card_ref: https://publisher-beta.example/system-card/beta-code-plus-2026-10
      card_date: 2026-10-28
      publisher: Publisher Beta

  dimension_readings:
    - dimension: identity-and-scope
      system_a_verdict: partial
      system_a_notes: >
        Base model + retrieval + safety filter mentioned; no
        pipeline diagram; no explicit boundary.
      system_b_verdict: strong
      system_b_notes: >
        Base models, router, and static-analysis guard named;
        pipeline sketch included; explicit IDE-only boundary.
      comparative_finding: >
        Boundary clarity differs materially — CardBeta can be
        scoped by a procurement contract; CardAlpha cannot.

    - dimension: intended-and-out-of-scope
      system_a_verdict: partial
      system_a_notes: Intended use named; no "not for" list.
      system_b_verdict: strong
      system_b_notes: Intended use named; "not for" list is explicit.
      comparative_finding: >
        For tier-1 vendor attestations, a "not for" list is table
        stakes under mod-108 exercise-04 §2.2.

    - dimension: data-provenance
      system_a_verdict: weak
      system_a_notes: Qualitative; no opt-out mechanism.
      system_b_verdict: strong
      system_b_notes: Named corpora; opt-out registry; takedown URL.
      comparative_finding: >
        Only CardBeta can be matched against copyright and
        data-protection questions expected at intake.

    - dimension: evaluations
      system_a_verdict: weak
      system_a_notes: >
        Benchmarks named but versions omitted; no pre-registered
        gates; internal suite undisclosed.
      system_b_verdict: strong
      system_b_notes: >
        Benchmarks versioned; novel hallucinated-dependency
        benchmark with pre-registered threshold (≤ 2%).
      comparative_finding: >
        Only CardBeta's evaluations are usable as release-gate
        evidence; see exercise-01 for the fitness criteria.

    - dimension: safety-and-policy
      system_a_verdict: weak
      system_a_notes: >
        One qualitative red-team paragraph; residual risk framed
        as "occasionally".
      system_b_verdict: strong
      system_b_notes: >
        Red-team programme with five named categories and three
        named residual risks with mitigation status.
      comparative_finding: >
        Risk-register ingestion requires named residual risks.
        CardAlpha cannot populate a residual-risks row.

    - dimension: deployment-and-oversight
      system_a_verdict: weak
      system_a_notes: Deploys responsibility wholesale to the customer.
      system_b_verdict: strong
      system_b_notes: Shared-responsibility matrix with deployer duties.
      comparative_finding: >
        The deployer-duties gap in CardAlpha will show up as an
        unassigned-risk gap in the AIIA.

    - dimension: change-management
      system_a_verdict: weak
      system_a_notes: Version id only; no change log; generic contact.
      system_b_verdict: strong
      system_b_notes: Change log, deprecation policy, named policy contact.
      comparative_finding: >
        Without a change log and a deprecation policy, a vendor
        can silently alter model behaviour between audits.

  un_asked_questions:
    - question: >
        CardBeta — training-data cut-off date?
      directed_to: publisher-b
      blocking: false
      due: 2026-12-02
    - question: >
        CardBeta — aggregate counts of red-team findings by
        severity?
      directed_to: publisher-b
      blocking: false
      due: 2026-12-02
    - question: >
        CardBeta — any deployment configuration that bypasses the
        static-analysis guard?
      directed_to: publisher-b
      blocking: true
      due: 2026-11-27
    - question: >
        CardAlpha — provide a "not for" list; specify benchmark
        versions; publish shared-responsibility matrix; disclose
        residual risks with mitigation status; publish a change
        log.
      directed_to: publisher-a
      blocking: true
      due: 2026-12-04
    - question: >
        Either publisher — status against the EU AI Act
        General-Purpose AI Code of Practice (where in scope)?
      directed_to: both
      blocking: false
      due: 2026-12-11

  recommendation:
    system_a:
      fit_for_use_case: insufficient-evidence
      conditions:
        - re-issue system card with the gaps in un_asked_questions
    system_b:
      fit_for_use_case: fit-with-conditions
      conditions:
        - clarify static-analysis-guard bypass question
        - disclose training-data cut-off date
    rationale: >
      CardBeta meets the seven-dimension rubric at a level that
      lets the organisation stand up an impact assessment and
      risk-register entry today, with two outstanding vendor
      questions. CardAlpha fails on five of seven dimensions
      (boundary, "not for" list, provenance, evaluation gates,
      deployment duties) and cannot populate the governance
      records that intake expects. Recommend blocking CardAlpha
      until the vendor re-issues; recommend fit-with-conditions
      for CardBeta.

  cross_links:
    nist_ai_rmf:        [GOVERN 1.4, GOVERN 3.2, MAP 3.1, MAP 4.1, MEASURE 2.11, MANAGE 4.1]
    iso_42001_clauses:  ["5.2", "6.1", "8.1", "9.1"]
    iso_42005_sections: ["7.2", "7.3", "7.4"]
    eu_ai_act_articles: ["Article 13 (transparency)", "Article 53–56 (GPAI, where applicable)"]
    related_risks:      [risk-vendor-code-assistant-residual]
    related_controls:   [CTRL-TP-02-vendor-attestation, CTRL-DOC-05-fria-on-file]
```

### 2.5 Decision rationale

- **One rubric, applied twice.** The temptation in a comparative
  reading is to let each card set its own reading frame. Resisting
  that — reading both against a fixed rubric — is what makes the
  comparison useful.
- **Silence as a reading.** Marking a missing dimension as
  `silent` with notes ("no 'not for' list") is more auditable than
  leaving a cell blank. Blanks hide; `silent` surfaces.
- **The comparison is diagnostic, not competitive.** The output is
  a procurement follow-up list, not a winner. Treating the
  comparison as a race leaves the organisation with the better of
  two inadequate cards.
- **No normative standard, so the rubric is the standard.** System
  cards are not covered by an ISO/IEC or NIST document in the way
  model cards (Mitchell et al., 2019) are. The seven-dimension
  rubric is aligned to the documentation themes in ISO/IEC 42001,
  ISO/IEC 42005, and the NIST AI RMF transparency subcategories,
  and should be adopted as a local standard.
- **Framing asymmetry matters.** Quantified mitigations with
  qualitative residual risks ("occasionally", "edge cases") is a
  pattern that reliably correlates with weak downstream evidence.
  The analyst flags framing asymmetry as a dimension-5 weak signal
  even when the words are polished.
- **Shared-responsibility is where silent risk hides.** A card
  that offloads everything to the deployer looks tidy on the
  publisher side and creates an unassigned-risk gap on the
  deployer side. The analyst is the one who has to catch it.
- **"Fit for use case" is not the same as "fit for publication".**
  A publisher's beautiful card for one use case can be unfit for
  another. The recommendation is always scoped to the deployer's
  intended context.

## 3. Validation steps

1. Open the worksheet. Confirm all seven dimensions are read for
   both systems with a `verdict` and `notes`. No empty cells.
2. For each `weak` or `silent` verdict, confirm a corresponding
   entry exists in `un_asked_questions` with `directed_to` and a
   `blocking` flag.
3. For every `blocking: true` question, confirm the
   `fit_for_use_case` recommendation for the relevant system is
   `insufficient-evidence` or `unfit` (or `fit-with-conditions`
   with the question listed as a condition).
4. Cross-check: for every claim in `rationale`, the underlying
   dimension reading supports it.
5. Cross-check: `cross_links.nist_ai_rmf` contains at least one
   `GOVERN` and one `MEASURE` subcategory reference.
6. Confirm the worksheet is signed (`compared_by`, `compared_on`)
   and the system cards are linked at their published URL (not a
   mirror).

## 4. Rubric or review checklist

Grade the comparative reading on six dimensions, 3 points each
(total 18). Pass = total ≥ 13 with no 0.

| Criterion | 3 — strong | 2 — acceptable | 0–1 — weak |
| --- | --- | --- | --- |
| **Rubric coverage** | All seven dimensions read for both systems; verdicts justified. | 6 dimensions covered; or 1–2 cells vague. | ≤ 5 dimensions covered, or verdicts missing. |
| **Comparative findings** | Each dimension produces a comparative finding, not just two separate verdicts. | Comparative findings for most dimensions. | Comparisons restated as side-by-side verdicts. |
| **Un-asked questions** | Each weak/silent verdict routes to a specific question with addressee and blocking flag; blocking questions have due dates. | Questions listed without routing. | No follow-up questions. |
| **Recommendation discipline** | Per-system recommendation; blocking questions mechanically force `insufficient-evidence` or `fit-with-conditions`. | Recommendation present but weakly tied to the questions. | Recommendation contradicts findings (e.g., `fit` with multiple blockers). |
| **Framework linkage** | Explicit cross-links to NIST AI RMF, ISO/IEC 42001, ISO/IEC 42005, and EU AI Act Articles (where in scope). | Named frameworks without specific references. | No linkage. |
| **Governance framing** | Reading is an internal governance note; neither card is endorsed; no vendor-marketing language reused unchallenged. | Mostly neutral with one or two accepted marketing phrases. | Reading reads like a comparison blog. |

Document-level checks (binary, all must pass):

- [ ] Every dimension has a verdict for both systems.
- [ ] Every `silent` or `weak` verdict routes to a question.
- [ ] Every blocking question has a due date.
- [ ] Recommendations are per-system, not joint.
- [ ] Rubric is applied identically; no dimension read only on one side.

## 5. Common mistakes

- **Ranking instead of reading.** "CardBeta is better than
  CardAlpha" is not a governance finding; "CardBeta is
  fit-with-conditions for the editor-plugin use case, CardAlpha is
  insufficient-evidence" is.
- **Accepting qualitative residual risk.** "The system may
  occasionally produce insecure code" is not a residual risk; it
  is a disclaimer. A residual risk has a category, a target, and a
  mitigation status.
- **Treating absent dimensions as neutral.** Missing dimensions
  are findings and must be routed to the publisher.
- **Letting the publisher frame the scope.** If CardAlpha calls its
  evaluation suite "extensive" with no versioned benchmarks, the
  reading records `weak`, not "extensive but under-detailed".
- **Collapsing comparison into endorsement.** The analyst's reading
  is not an endorsement of either vendor; it is advice to
  procurement and intake.
- **Missing the shared-responsibility matrix.** A card that
  offloads everything without naming deployer duties looks clean
  and creates an unassigned-risk gap on the deployer side. Flag it.
- **Skipping un-asked questions for the stronger card.** Even the
  better card has gaps; the analyst must surface them.
- **Omitting the EU AI Act Article overlay** when either system is
  in scope for GPAI duties (Articles 53–56) or for high-risk
  deployer duties (Articles 9, 10, 13, 15, 26, 27).

## 6. References

- Mitchell, M., Wu, S., Zaldivar, A., Barnes, P., Vasserman, L.,
  Hutchinson, B., Spitzer, E., Raji, I. D., Gebru, T., *Model
  Cards for Model Reporting*, Proceedings of the Conference on
  Fairness, Accountability, and Transparency (FAT*), 2019.
  <https://arxiv.org/abs/1810.03993>
- NIST, *AI Risk Management Framework (AI RMF 1.0)*, January 2023
  — `GOVERN`, `MAP`, `MEASURE`, `MANAGE` functions and the
  transparency and documentation subcategories.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *AI RMF Generative AI Profile* (NIST AI 600-1), 2024 —
  additional transparency actions relevant to system cards for
  generative systems.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- ISO/IEC 42001:2023 — *Information technology — Artificial
  intelligence — Management system* (clauses 5, 6, 8, 9 govern
  documentation, planning, operation, and performance evaluation).
  <https://www.iso.org/standard/81230.html>
- ISO/IEC 42005:2025 — *Information technology — Artificial
  intelligence — AI system impact assessment* (the system
  description, intended use, and residual-risk expectations in
  this reading track ISO/IEC 42005's content requirements).
  <https://www.iso.org/standard/44545.html>
- Regulation (EU) 2024/1689 — EU AI Act. Articles 13 (transparency
  to deployers), 26–27 (deployer obligations and FRIA), 53–56
  (General-Purpose AI model obligations).
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- OWASP Machine Learning Security Top 10 — referenced where a
  system card must speak to ML-security categories.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — referenced where a system card must speak to
  adversarial-ML coverage.
  <https://atlas.mitre.org/>
