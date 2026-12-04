# Exercise 01 — Eval Report Reading Drill — Reference Solution

## 1. Solution overview

An **evaluation report** is the single most important piece of
technical evidence the governance analyst touches on a typical day.
It is written by an ML team or a third-party evaluator; it is read
by many audiences (release manager, risk committee, regulator);
and it is the primary artefact that gets copy-reduced into the
model card, the impact assessment, and the control record.

The analyst's job is not to run the eval. It is to **read the
report the way an auditor would**:

- confirm the evaluation actually answers the governance question,
- extract the facts that belong on the risk / impact / model-card
  record,
- flag what is missing, what is misleading by framing, and what
  requires a subject-matter deferral (see exercise-04), and
- produce a short, signable **eval-reading note** that other
  governance records can cite.

This solution provides:

- A standard eval-report anatomy — the seven blocks the analyst
  expects in every report, with what to read for in each.
- A reference **eval-reading worksheet** (YAML) analysts can reuse.
- A worked drill on a fictional eval report for a resume-ranking
  model (`sys-0021-resume-rank`), produced for an internal release
  gate decision.
- Decision rationale, validation steps, grading rubric, and the
  common misreads.

Scope: this is a reading exercise. The analyst is not auditing the
statistical method; they are confirming the report is **fit for
governance use** against NIST AI RMF `MEASURE` subcategories, the
documentation expectations of ISO/IEC 42001 and ISO/IEC 42005, and
whatever regulator or sector obligation applies to the system.

## 2. Worked answer or implementation

### 2.1 Eval-report anatomy — the seven blocks

A governance-usable evaluation report, regardless of lab and
regardless of model type, resolves to seven blocks. If a block is
absent, the analyst records it as a gap, not as "not applicable".

| # | Block | What it must establish | Primary reading questions |
| - | --- | --- | --- |
| 1 | **Scope and purpose** | What system / version is being evaluated and why. | Does the eval name the exact artefact version? Does it state the decision the eval is meant to support (release gate, impact assessment, red-team coverage)? |
| 2 | **Dataset(s)** | What data the eval used — provenance, size, splits, labelling, slice coverage. | Is the eval set independent from training? Is slice coverage documented? Are known-bias or known-leakage caveats disclosed? |
| 3 | **Metrics and thresholds** | What was measured, how, and what counts as pass / fail. | Are thresholds pre-registered or chosen post-hoc? Do thresholds correspond to a documented risk or regulatory requirement? |
| 4 | **Headline results** | Point estimates and confidence intervals for every metric. | Are uncertainty bands reported? Are sample sizes disclosed for each slice? |
| 5 | **Slice / subgroup results** | Per-slice performance and disparity metrics. | Are protected / high-impact slices present? Are small-N slices called out? |
| 6 | **Limitations and failure modes** | Where the eval does not speak; where the model is known to fail. | Is this an honest "where we don't know" section, or a marketing paragraph? |
| 7 | **Reproducibility and provenance** | Commit SHA / model-registry id, eval code pointer, date, author, reviewer. | Can a third party re-run this against the same artefact? |

Analyst reading rules of thumb:

- **Read Block 1 before Block 4.** A report with great headline
  numbers against the wrong scope is worse than a report with modest
  numbers against the right scope.
- **Metrics without thresholds are not evidence.** A number with no
  pass/fail rule is a statistic, not a governance signal.
- **No slice table, no fairness claim.** Aggregate metrics are
  mandatory but not sufficient for any claim about group impact.
- **Limitations that read as marketing fail the block.** "This model
  works well in most cases" is not a limitation statement.
- **No reproducibility block, no release gate.** An evaluation that
  cannot be tied to a specific model artefact cannot be re-run on
  the next version.

### 2.2 Eval-reading worksheet (template)

Reusable analyst worksheet. Produced once per eval report; filed
next to the impact assessment and the control record.

```yaml
eval_reading:
  system_id: string                       # FK to inventory (mod-102)
  system_version: string                  # exact artefact version
  eval_report_ref: string                 # link / doc-store id / commit SHA
  eval_report_date: date
  eval_report_author: string              # team or external lab
  read_by: string                         # role of the analyst
  read_on: date
  purpose_of_reading: enum                # "release-gate" | "impact-assessment-input" |
                                          # "incident-followup" | "audit-evidence" |
                                          # "regulatory-submission"

  block_readings:
    - block: enum                         # the seven blocks
      present: bool
      verdict: enum                       # "fit" | "partial" | "unfit" | "missing"
      notes: string                       # 1–3 sentences; cite the number
      evidence_ref: string|null

  extracted_facts:
    - fact: string                        # one sentence; uses the reporter's number
      destination: [enum]                 # "risk-register" | "model-card" |
                                          # "aiia" | "fria" | "control-record" |
                                          # "regulator-submission"
      destination_ref: string|null        # id of the target record

  gaps_and_questions:
    - gap: string                         # one sentence
      sme_to_ask: enum                    # "ml-team" | "fairness-sme" |
                                          # "security-sme" | "legal" | "third-party-lab"
      blocking: bool                      # true if release cannot proceed until answered
      due: date|null

  governance_verdict:
    release_gate_recommendation: enum     # "pass" | "pass-with-conditions" |
                                          # "block" | "insufficient-evidence"
    conditions: [string]                  # if "pass-with-conditions"
    rationale: string                     # 3–6 sentences

  cross_links:
    nist_ai_rmf_measure: [string]         # e.g. ["MEASURE 2.3", "MEASURE 2.11"]
    iso_42001_clauses:   [string]
    iso_42005_sections:  [string]
    related_risks:       [string]         # mod-103
    related_controls:    [string]         # mod-108
    related_obligations: [string]         # mod-106
```

### 2.3 Worked drill — fictional eval report (reference scenario)

*Local exercise context.* The ML team has delivered the following
one-page summary of eval results for a resume-ranking model
`sys-0021-resume-rank v2.4`. The analyst reads the report ahead of
the 2026-11-12 release gate. All numbers are illustrative teaching
data.

> **Eval report (abstracted) — ResumeRank v2.4, 2026-11-10.**
>
> *Scope.* "ResumeRank v2.4 improves recall over v2.3." Eval compares
> v2.4 against v2.3 on an internal benchmark pulled in October 2026.
>
> *Dataset.* ~22,000 (resume, job-post) pairs sampled from the last
> 12 months of production logs, de-duplicated, with hired/advanced
> labels where available (coverage ≈ 68%). Train/eval split by
> `req_id` hash.
>
> *Metrics.* NDCG@10 (primary); precision@10; AUC on
> hired-vs-not; subgroup selection rate on inferred gender and
> inferred ethnicity. No pre-registered thresholds.
>
> *Headline results.* NDCG@10 up 3.2% vs v2.3 (0.741 → 0.765);
> AUC 0.78 → 0.79; precision@10 flat.
>
> *Subgroup.* "No material differences across subgroups."
>
> *Limitations.* "English-only training set; model is sensitive to
> resume length. v2.4 has been thoroughly tested."
>
> *Provenance.* Report author: ML Team. Date: 2026-11-10.

### 2.4 Worked worksheet — ResumeRank v2.4 (reading on 2026-11-11)

```yaml
eval_reading:
  system_id: sys-0021-resume-rank
  system_version: v2.4
  eval_report_ref: /evals/resume-rank/v2.4/eval-2026-11-10.pdf
  eval_report_date: 2026-11-10
  eval_report_author: ML Team (Talent Platform)
  read_by: AI Governance Analyst
  read_on: 2026-11-11
  purpose_of_reading: release-gate

  block_readings:
    - block: scope-and-purpose
      present: true
      verdict: partial
      notes: >
        Report names v2.4 and the comparison to v2.3 but does not
        state which decision the release gate is being asked to
        approve (expanded cohort? new jurisdiction? new channel?).
        Without the decision framing, pass/fail rules cannot be
        tied to risk.
      evidence_ref: /evals/resume-rank/v2.4/eval-2026-11-10.pdf#scope
    - block: datasets
      present: true
      verdict: partial
      notes: >
        Eval set is drawn from production logs; label coverage is
        68%. Report does not state how the un-labelled 32% was
        handled in slice tables, and does not confirm independence
        from training (hash split by req_id may still leak
        employer-level patterns).
      evidence_ref: /evals/resume-rank/v2.4/eval-2026-11-10.pdf#dataset
    - block: metrics-and-thresholds
      present: true
      verdict: unfit
      notes: >
        No pre-registered pass/fail thresholds. NDCG@10 and AUC are
        measured but the +3.2% gain is not tied to any risk-driven
        threshold. Fairness metric is "selection rate on inferred
        attributes" with no stated disparity threshold (four-fifths
        rule or otherwise).
      evidence_ref: /evals/resume-rank/v2.4/eval-2026-11-10.pdf#metrics
    - block: headline-results
      present: true
      verdict: partial
      notes: >
        Point estimates reported; no confidence intervals; no
        sample-size disclosure per metric.
      evidence_ref: /evals/resume-rank/v2.4/eval-2026-11-10.pdf#results
    - block: slice-results
      present: false
      verdict: unfit
      notes: >
        Report asserts "no material differences across subgroups"
        without a slice table, without N per slice, and without
        disparity metrics (TPR gap, selection-rate ratio, impact
        ratio). For a hiring-adjacent system this is a hard stop.
      evidence_ref: /evals/resume-rank/v2.4/eval-2026-11-10.pdf#subgroup
    - block: limitations
      present: true
      verdict: unfit
      notes: >
        "v2.4 has been thoroughly tested" is not a limitation
        statement; it is a marketing line. English-only and length
        sensitivity are real limitations and should remain; a
        governance-usable limitations block must also discuss known
        failure modes (career-gap applicants, GPT-polished resumes,
        non-Latin-script names).
      evidence_ref: /evals/resume-rank/v2.4/eval-2026-11-10.pdf#limitations
    - block: reproducibility
      present: false
      verdict: missing
      notes: >
        No model-registry id, no eval code pointer, no reviewer
        signature. Cannot be re-run against this artefact in six
        months; cannot be audited.
      evidence_ref: null

  extracted_facts:
    - fact: >
        NDCG@10 moves 0.741 → 0.765 (+3.2%) on the Oct-2026
        internal benchmark; AUC 0.78 → 0.79; precision@10 flat.
      destination: [model-card]
      destination_ref: card/resume-rank/v2.4
    - fact: >
        Eval set is 22k pairs sampled from 12 months of production
        logs with 68% label coverage.
      destination: [model-card, aiia]
      destination_ref: card/resume-rank/v2.4
    - fact: >
        Known limitations: English-only training set; sensitivity
        to resume length.
      destination: [model-card, aiia]
      destination_ref: card/resume-rank/v2.4

  gaps_and_questions:
    - gap: >
        No slice-level table and no disparity metric. For a
        hiring-adjacent system this blocks the release gate.
      sme_to_ask: fairness-sme
      blocking: true
      due: 2026-11-11
    - gap: >
        No pre-registered pass/fail thresholds on the primary
        metrics; +3.2% NDCG@10 is not tied to any risk statement.
      sme_to_ask: ml-team
      blocking: true
      due: 2026-11-11
    - gap: >
        No model-registry id, no eval code pointer, no reviewer
        signature on the report.
      sme_to_ask: ml-team
      blocking: true
      due: 2026-11-11
    - gap: >
        Label coverage at 68% — analyst cannot tell whether missing
        labels bias the subgroup roll-up.
      sme_to_ask: ml-team
      blocking: false
      due: 2026-11-18
    - gap: >
        NYC LL 144 bias-audit applicability for the current
        deployment context (is this model AEDT-in-scope?).
      sme_to_ask: legal
      blocking: false
      due: 2026-11-18

  governance_verdict:
    release_gate_recommendation: block
    conditions: []
    rationale: >
      The eval report establishes a direction-of-travel for ranking
      quality but is not fit as governance evidence: no slice
      table, no pre-registered thresholds, no reproducibility
      metadata. For a hiring-adjacent model these are three
      independent blockers. Recommend re-issue of the eval with
      slice coverage (inferred gender, inferred ethnicity, age
      band, language, resume length band), impact-ratio reporting
      against the four-fifths line, pre-registered gate
      thresholds, and a reproducibility block (registry id, eval
      SHA, reviewer signature).

  cross_links:
    nist_ai_rmf_measure: [MEASURE 2.3, MEASURE 2.6, MEASURE 2.7, MEASURE 2.11]
    iso_42001_clauses:   ["8.1", "9.1"]
    iso_42005_sections:  ["7.3", "7.4"]
    related_risks:       [risk-0021-resume-rank-slice-disparity]
    related_controls:    [CTRL-TEC-04-pre-release-eval, CTRL-TEC-07-fairness-monitor]
    related_obligations: [obl-nyc-ll144, obl-eu-ai-act-art10]
```

### 2.5 Decision rationale

- **Read-for-governance is not read-for-ML.** The ML team reads an
  eval to ask "did we improve?". The analyst reads it to ask "is
  this evidence?". The two questions have different acceptance
  criteria; this exercise trains the second.
- **Framework linkage per block.** Each block maps cleanly to a
  NIST AI RMF `MEASURE` subcategory and an ISO/IEC 42001 clause.
  Carrying the map on the reading worksheet keeps the control
  catalogue (mod-108) and the impact assessment (mod-105) honest
  without duplicating facts.
- **Separation of extraction from verdict.** Extracted facts are
  what the report *says*; the verdict is what the analyst *does
  with it*. Collapsing the two turns an analyst into a cheerleader
  or a critic; the worksheet forces both to be visible.
- **Gaps carry an SME tag and a blocking flag.** Not every gap
  blocks a release; the ones that do must name the SME who can
  close them and a target date (see exercise-04 for the
  delegation boundary).
- **Reproducibility is a release-gate blocker, not a nit.** An
  eval the analyst cannot re-point to in six months is not audit
  evidence; it is an anecdote.
- **No slice table is a hard stop for group-impact systems.**
  Hiring, credit, housing, education, benefits, policing, health
  care, migration: any system in those domains requires slice
  data. An aggregate-only report is unfit as governance evidence
  regardless of its headline number.
- **Limitations that read as marketing fail the block.** A real
  limitations section lists known failure modes with pointers to
  the evidence; a sentence like "thoroughly tested" is a tell that
  the author has not thought about where the system fails.

## 3. Validation steps

1. Open the worksheet. Confirm every one of the seven blocks has a
   `present` boolean and a `verdict`. No empty cells.
2. For each `verdict` other than `fit`, confirm a corresponding
   entry exists in `gaps_and_questions` with an `sme_to_ask` and a
   `blocking` flag.
3. For every `blocking: true` gap, confirm the
   `release_gate_recommendation` is `block` or
   `insufficient-evidence` — a blocking gap cannot co-exist with a
   `pass` recommendation.
4. For every `extracted_facts` row, confirm the fact can be traced
   to a specific number or statement in the source report
   (`evidence_ref` resolves; quoted value matches).
5. Cross-check: if the system is group-impact (hiring, credit,
   housing, education, benefits, policing, health, migration), a
   missing or empty slice-results block forces `block`.
6. Cross-check: the `cross_links.nist_ai_rmf_measure` set is
   non-empty for any reading that supports a release gate.
7. Confirm the worksheet is signed (`read_by`, `read_on`).

## 4. Rubric or review checklist

Grade the worksheet on six dimensions, 3 points each (total 18).
Pass = total ≥ 13 with no 0.

| Criterion | 3 — strong | 2 — acceptable | 0–1 — weak |
| --- | --- | --- | --- |
| **Block coverage** | All seven blocks read with explicit `present` + `verdict` + notes. | 5–6 blocks read; 1–2 blanks. | ≤ 4 blocks read, or verdicts missing. |
| **Fact extraction** | Facts are quoted with the reporter's numbers and routed to specific destinations (model card, AIIA, risk register). | Facts extracted but destination routing is vague. | Facts restated as opinions or without destination. |
| **Gap labelling** | Each gap names an SME and a `blocking` flag; blocking gaps have due dates. | Gaps listed but not routed. | Gaps omitted or framed as "nice to have". |
| **Governance verdict discipline** | Verdict follows mechanically from gaps (blocking gaps → block or insufficient-evidence). | Verdict stated but not tied to the gap list. | Verdict contradicts the gaps (e.g., `pass` with a blocking slice gap). |
| **Framework linkage** | Non-empty cross-links to NIST AI RMF `MEASURE`, ISO/IEC 42001, ISO/IEC 42005; linked back to a risk id, control id, and obligation id. | Named frameworks but no specific references. | No linkage. |
| **Separation of roles** | The reading does not "do" ML work (does not re-interpret metrics); it reads what is there and routes gaps to SMEs. | Mostly reading, one or two places where the analyst over-steps. | Analyst re-derives the eval or offers an ML opinion. |

Document-level checks (binary, all must pass):

- [ ] Every block has an explicit verdict.
- [ ] Every blocking gap has a due date and an SME.
- [ ] Every extracted fact has a destination record.
- [ ] Verdict is consistent with the gap list.
- [ ] Group-impact systems with missing slice block automatically.

## 5. Common mistakes

- **Reading Block 4 first.** The headline number is magnetic; the
  analyst who leads with "+3.2% NDCG@10" has already decided the
  release passes and will post-rationalise the other blocks.
- **Treating "no material difference" as a slice result.** It is a
  claim; a slice table is a result. Without the table the claim is
  un-auditable.
- **Collapsing limitations into "future work".** "We will address
  this in v2.5" is not a limitation; it is a plan. Limitations are
  about now.
- **Accepting post-hoc thresholds.** A threshold chosen after
  seeing the numbers is a sanity check, not a gate. Pre-registered
  or it does not count.
- **Over-crediting large sample sizes.** 22k pairs sounds large but
  may still be thin at the slice level; the analyst must look at
  N-per-slice, not the headline N.
- **Accepting an eval report without a model-registry id.**
  "ResumeRank v2.4" is a label; `rr-v2.4-abc123` is an artefact.
  Governance evidence must bind to an artefact.
- **Writing the reading note as prose.** A paragraph buries the
  decision; the worksheet exposes it. Prose belongs in the
  rationale field only.
- **Declaring "insufficient-evidence" as a soft pass.** Insufficient
  evidence is a block until fixed, not a middle route.
- **Re-interpreting the ML team's statistics.** If the analyst
  starts re-deriving AUC bounds, the delegation boundary has been
  crossed (see exercise-04).

## 6. References

- NIST, *AI Risk Management Framework (AI RMF 1.0)*, January 2023 —
  `MEASURE` function and its subcategories are the primary
  framework anchor for this reading drill.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *AI RMF Generative AI Profile* (NIST AI 600-1), 2024 —
  additional measurement actions for generative systems that
  extend the slice/limitations expectations above.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- ISO/IEC 42001:2023 — *Information technology — Artificial
  intelligence — Management system* (clauses 8.1 and 9.1 anchor
  "operational control" and "monitoring and measurement").
  <https://www.iso.org/standard/81230.html>
- ISO/IEC 42005:2025 — *Information technology — Artificial
  intelligence — AI system impact assessment* (the slice, limits,
  and provenance expectations in this worksheet track the
  evidence requirements of ISO/IEC 42005).
  <https://www.iso.org/standard/44545.html>
- Regulation (EU) 2024/1689 — EU AI Act. Articles 9 (risk
  management), 10 (data and data governance), and 15 (accuracy,
  robustness and cybersecurity) frame the fitness criteria for an
  eval report supporting a high-risk release gate.
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- NYC Local Law 144 of 2021 — AEDT bias-audit rule (NYC Admin.
  Code §§20-870 to 20-874) — referenced for the hiring-adjacent
  slice requirement.
  <https://legistar.council.nyc.gov/LegislationDetail.aspx?ID=4344524&GUID=B051915D-A9AC-451E-81F8-6596032FA3F9>
- OWASP Machine Learning Security Top 10 — referenced where an
  eval must speak to ML-security categories (data poisoning, model
  inversion, membership inference).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — referenced where an eval must demonstrate
  coverage of adversarial-ML techniques.
  <https://atlas.mitre.org/>
