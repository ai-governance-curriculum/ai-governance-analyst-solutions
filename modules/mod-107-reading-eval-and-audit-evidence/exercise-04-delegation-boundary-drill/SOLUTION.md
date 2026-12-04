# Exercise 04 — Delegation Boundary Drill — Reference Solution

## 1. Solution overview

A governance analyst reads a lot of technical evidence. The
**delegation boundary** is the rule that says what the analyst
*decides*, what they *route*, and what they *must defer to a
named subject-matter expert (SME)*. Getting this wrong in either
direction is a programme-level failure:

- **Over-stepping** (the analyst re-derives an AUC, re-interprets
  a red-team finding, or rules on a legal question) breaks the
  independence the governance function depends on and puts the
  analyst in the firing line when the call is wrong.
- **Under-stepping** (the analyst declines to decide anything
  without an SME sign-off) destroys the cadence — intake,
  release, impact-assessment review, council support — and makes
  the governance function look like a bottleneck.

This drill trains the analyst to recognise which of four
categories a given reading falls into:

1. **Analyst decides** — within the analyst's remit, against a
   written rubric.
2. **Analyst decides with SME input (routable)** — analyst drives
   the call, pulls in an SME for a specific sub-question.
3. **SME decides, analyst records** — the SME's call is the
   decision; the analyst's role is to capture it and route the
   consequences.
4. **Deferred and blocking** — no decision until the SME returns;
   packet (exercise-03) carries the deferral as a blocking gap.

This solution provides:

- A **boundary map** across the five SME partners an analyst
  routinely works with: ML / platform, security / adversarial-ML,
  fairness, legal, privacy / DPO.
- A worked drill on seven decision scenarios drawn from mod-107
  reading contexts, each placed in one of the four categories
  with written rationale.
- A reusable **deferral-record template** so deferrals are
  machine-indexable and auditable.
- Decision rationale, validation, rubric, and the common misreads.

Scope: this exercise addresses the analyst's *reading* work —
evaluation reports, system cards, dashboards, audit evidence,
regulatory letters. Non-reading decisions (policy drafting,
council support, incident-response command) carry their own
boundaries covered in other modules.

## 2. Worked answer or implementation

### 2.1 The four categories (with signals)

| Category | What it means | Primary signal | Analyst's job |
| --- | --- | --- | --- |
| **A — Analyst decides** | Reading against a written rubric; decision is within the governance remit. | Rubric exists; inputs are available; no SME question. | Call it, cite the rubric, file the record. |
| **B — Decides with SME input** | Analyst drives the decision; one or two targeted SME questions close specific sub-gaps. | SME question has a yes/no or scoped answer; does not rewrite the decision. | Route question with scope; keep the record under analyst authorship. |
| **C — SME decides, analyst records** | Decision is within the SME's remit, not the analyst's. The analyst's role is to frame, route, and document. | Decision requires SME judgment (legal interpretation, medical safety call, model-specific trade-off). | Route decision; capture call, author, date; file as evidence. |
| **D — Deferred and blocking** | SME input is not yet available and is required to proceed. | Packet or release gate cannot move. | Record deferral with owner, scope, due; surface on the next review. |

Signals that help place a scenario in the right category:

- **Does a rubric already resolve the question?** Yes → A.
- **Can an SME answer a bounded sub-question and let the analyst
  finish the call?** Yes → B.
- **Does the question require someone else's professional
  judgment that would not be auditable if the analyst made it?**
  Yes → C.
- **Is the SME input missing and does the decision wait on it?**
  Yes → D.

### 2.2 Boundary map across five SME partners

#### 2.2.1 ML / platform partner

| Topic | Category | Why |
| --- | --- | --- |
| Whether an eval report meets the exercise-01 rubric for governance fitness. | A | Rubric is the analyst's. |
| Whether a pre-registered threshold is risk-appropriate. | B | Analyst drives, ML names the ratio to risk reality. |
| Whether a model's statistical method is sound (loss curves, calibration method, variance estimates). | C | ML's professional judgment; analyst records. |
| Whether to retrain or roll back in response to drift. | C | ML's call; analyst records and routes consequences. |
| Whether a slice-definition change counts as a material model change. | B | Analyst drives against the intake rubric; ML names the technical scope of the change. |

#### 2.2.2 Security / adversarial-ML partner

| Topic | Category | Why |
| --- | --- | --- |
| Whether a red-team report covers the categories the control catalogue requires. | A | Rubric is the analyst's. |
| Whether a specific OWASP ML Top 10 category applies to a system's threat model. | C | Security's call; analyst records. |
| Whether a MITRE ATLAS technique is in-scope for the next red-team cycle. | C | Security's call; analyst routes into mod-108 control record. |
| Severity rating of an open adversarial-ML finding. | C | Security rates; analyst records and ties into the risk register. |
| Whether a finding's residual risk is acceptable to the deployer. | B | Analyst drives the risk-acceptance process; security characterises residual severity. |

#### 2.2.3 Fairness SME

| Topic | Category | Why |
| --- | --- | --- |
| Whether an eval meets the slice-coverage rubric. | A | Rubric is the analyst's. |
| Interpretation of a subgroup proxy's validity (e.g., BIFSG inference). | C | Fairness SME; analyst records. |
| Whether an impact-ratio reading below 0.80 is actionable in a given jurisdiction. | B | Analyst drives routing; fairness and legal name the applicability. |
| Choice of fairness metric for a system class (equal-opportunity vs. demographic parity vs. calibration). | C | Fairness SME call; analyst records. |
| Whether a slice disparity should open an incident. | A | Rubric in mod-109 governs; analyst applies it. |

#### 2.2.4 Legal

| Topic | Category | Why |
| --- | --- | --- |
| Whether a system is EU AI Act Annex III high-risk under current deployment. | C | Legal; analyst records. |
| Whether GDPR Art. 22 applies to a given decision flow. | C | Legal; analyst records. |
| Whether a contract clause is enforceable. | C | Legal. |
| Whether an obligation is in scope for the regulatory tracker (mod-106). | A | Analyst's tracker; legal consulted on edge cases. |
| Whether a draft FRIA / DPIA meets the statutory content requirements. | B | Analyst drives against the template; legal signs on language. |
| Whether a specific incident triggers a notification duty (regulator / DPA). | C | Legal; analyst routes within mod-109 incident flow. |

#### 2.2.5 Privacy / DPO

| Topic | Category | Why |
| --- | --- | --- |
| DPIA scope and lawful-basis call. | C | DPO; analyst records. |
| Retention and deletion schedules. | C | DPO + records management; analyst records. |
| Whether a dataset's provenance meets the AIIA data-governance expectations. | B | Analyst drives against the AIIA; DPO names provenance gaps. |
| Cross-border transfer analysis. | C | DPO + legal; analyst records. |

### 2.3 Deferral-record template

Produced per category-D or category-C deferral; attached to the
review packet (exercise-03 Part 1 and Part 7) and to the control
record where applicable.

```yaml
deferral:
  id: string                             # "defer-2026-11-22-sys-0021-uk-eqact"
  opened_by: string                      # role
  opened_on: date
  context:
    system_id: string                    # FK to inventory
    system_version: string|null
    source_reading: string               # exercise-01 note id, exercise-02 worksheet id,
                                         # exercise-03 packet id, dashboard snapshot id
  category: enum                         # "B" | "C" | "D"
  sme_partner: enum                      # "ml-platform" | "security" | "fairness" |
                                         # "legal" | "privacy-dpo" | "third-party-lab"
  scope: string                          # one sentence; what the SME is being asked
  blocking: bool                         # true if downstream decision cannot move
  due: date|null
  resolution:
    returned_on: date|null
    author_role: string|null
    artefact_id: string|null             # evidence id (legal opinion, memo, note)
    outcome: enum|null                   # "answer-confirmed" | "answer-changed" |
                                         # "scope-expanded" | "no-opinion"
    notes: string|null
  cross_links:
    packet_id: string|null
    control_id: string|null
    risk_id: string|null
    incident_id: string|null
```

### 2.4 Worked drill — seven scenarios

*Local exercise context.* Each scenario arises from a reading the
analyst has already produced (exercises 01–03) or from the
monitoring dashboard reading (mod-109 exercise-03). The job is to
place each scenario in a category, name the SME, and write the
one-sentence rationale.

#### Scenario 1

> On reading a release-gate eval, the analyst notes that the ML
> team reports NDCG@10 up 3.2% with no confidence intervals. The
> analyst wants to know whether the improvement is within noise.

**Category**: C.
**SME**: ML / platform.
**Rationale**: The question is one of statistical significance
and variance estimation on the ML team's own evaluation. The
analyst routes the question ("supply confidence interval or
bootstrap bounds"); the ML team's answer is the authoritative
one. The analyst records the response and attaches it to the
exercise-01 reading note.

#### Scenario 2

> The same eval report lacks a slice table on a hiring-adjacent
> system. The analyst needs to decide whether to pass the
> release gate.

**Category**: A.
**SME**: none.
**Rationale**: The exercise-01 rubric is explicit — a group-
impact system without a slice table is a hard stop. The analyst
calls `block`, cites the rubric, and files the reading note. No
SME is required to apply the analyst's own rubric.

#### Scenario 3

> The ML team proposes to redefine the fairness-monitor slices
> (adding `resume_language`, `resume_length_band`). The analyst
> is asked whether this is a "material model change" for intake
> purposes.

**Category**: B.
**SME**: ML / platform.
**Rationale**: The intake rubric (mod-102) defines "material
model change" for governance purposes; applying it is the
analyst's call. ML answers the scoped sub-question of whether
the slice-definition change alters model behaviour, scoring
methodology, or affected populations. The analyst then applies
the rubric and files the intake note.

#### Scenario 4

> A red-team summary lists three S2 findings with one closed via
> "input-length cap". The analyst wants to understand whether
> the cap is a real mitigation or a cosmetic patch.

**Category**: C.
**SME**: security / adversarial-ML.
**Rationale**: The question is whether a mitigation closes an
adversarial-ML technique; that is security's professional
judgment. The analyst records the security SME's answer, ties it
into the risk register (mod-103) and the control catalogue
(mod-108).

#### Scenario 5

> The regulatory tracker (mod-106) shows a new EU Commission
> implementing act on general-purpose AI model documentation.
> The analyst needs to decide whether it applies to an
> internal fine-tune built on an open-weights base model.

**Category**: C.
**SME**: legal.
**Rationale**: Scope-of-law applicability (does this rule bind
this system?) is a legal interpretation. The analyst routes the
question, captures the legal opinion as an artefact, and
threads the obligation row through the tracker.

#### Scenario 6

> On a monitoring dashboard reading (mod-109 exercise-03), the
> new-tenant cohort shows an impact ratio of 0.79 and TPR gap
> of -0.10; appeals in the same cohort are up. The analyst
> needs to decide whether to open an incident.

**Category**: A.
**SME**: fairness SME can be looped in, but the decision is the
analyst's.
**Rationale**: The incident-opening rubric (mod-109 exercise-01)
and the fairness-monitor control (mod-108 CTRL-TEC-07) are both
analyst-owned. An impact ratio below 0.80 with a corroborating
complaint signal meets the rubric; the analyst opens an incident
and routes the fairness-slice sub-questions to the fairness SME
within the incident record.

#### Scenario 7

> An external audit team asks for the organisation's approach to
> training-data copyright compliance. The analyst has the data-
> governance section of the AIIA but has not formed an opinion
> on whether the organisation's use is "fair use" or equivalent.

**Category**: D (deferred and blocking).
**SME**: legal (primary), DPO (secondary).
**Rationale**: The question is a legal interpretation of
training-data use under copyright. The analyst's writing of this
opinion would create a false independent assurance. The packet
sent to the audit team must carry a legal-opinion artefact id;
until legal returns, the question is deferred and the auditor
request is marked `awaiting legal`.

### 2.5 Worked deferral records (for scenarios 5 and 7)

```yaml
deferrals:
  - deferral:
      id: defer-2026-11-28-sys-0045-gpai-rule
      opened_by: AI Governance Analyst
      opened_on: 2026-11-28
      context:
        system_id: sys-0045-internal-finetune
        system_version: v1.2
        source_reading: tracker-note-2026-11-26-gpai-impl-act
      category: C
      sme_partner: legal
      scope: >
        Does the 2026-11-25 EU Commission implementing act on
        general-purpose AI model documentation apply to an
        internal fine-tune built on an open-weights base model
        and used only inside the organisation?
      blocking: false
      due: 2026-12-12
      resolution:
        returned_on: null
        author_role: null
        artefact_id: null
        outcome: null
        notes: null
      cross_links:
        packet_id: null
        control_id: CTRL-REG-01-tracker-refresh
        risk_id: null
        incident_id: null

  - deferral:
      id: defer-2026-11-29-audit-training-data-copyright
      opened_by: AI Governance Analyst
      opened_on: 2026-11-29
      context:
        system_id: "*"
        system_version: null
        source_reading: audit-letter-2026-11-27
      category: D
      sme_partner: legal
      scope: >
        State the organisation's legal position on training-data
        copyright compliance for internal and third-party
        training corpora, suitable for inclusion in the audit
        response packet.
      blocking: true
      due: 2026-12-06
      resolution:
        returned_on: null
        author_role: null
        artefact_id: null
        outcome: null
        notes: null
      cross_links:
        packet_id: pkt-audit-2026-11-copyright
        control_id: null
        risk_id: risk-training-data-copyright
        incident_id: null
```

### 2.6 Decision rationale

- **Separation of rubric from judgment.** If a rubric already
  resolves a question, applying it is governance work. If no
  rubric resolves it, deciding is SME work. This separation
  lets the analyst move quickly without turning into the SME.
- **Four categories, not two.** A binary "decide or defer" rule
  loses the two most valuable cases: "decide with SME input"
  (fast, auditable collaboration) and "SME decides, analyst
  records" (the analyst is the scribe, not the decider).
- **Deferrals are first-class records.** A deferral that lives in
  an email thread is not a deferral; it is a vulnerability. The
  deferral record (§2.3) makes the deferral auditable.
- **Legal and DPO defaults are stricter.** Interpretation of law
  and of lawful-basis sits with legal and the DPO; a
  governance-analyst opinion on either is, at best, inadmissible.
- **ML and security defaults also hold.** The analyst does not
  re-derive a confidence interval or a MITRE ATLAS technique
  mapping; routing is faster and more correct.
- **Analyst remit is widest on rubric-driven work.** Reading an
  eval against the exercise-01 rubric, composing a packet
  against the exercise-03 structure, applying the mod-109
  incident-opening rules — these are analyst-owned in full.
- **Ownership of the record follows the ownership of the
  judgment.** The artefact that captures the decision carries
  the author role of the deciding party, not the analyst.
- **"Analyst decides with SME input" is a feature, not a
  shortcut.** It is the right default for intake, impact
  assessment, and most packet composition. Over-using category
  C turns the analyst into a scheduler; over-using A turns the
  analyst into an auditor.

## 3. Validation steps

1. For every scenario, confirm a category (A / B / C / D) is
   assigned with a written rationale (≥ one sentence).
2. For every category B and C scenario, confirm the SME partner
   is named with a specific question scope.
3. For every category D scenario, confirm a deferral record
   exists (`deferral.id`, `opened_on`, `blocking: true`, `due`).
4. Cross-check: no scenario is marked A unless a written rubric
   is cited (the rubric id or source exercise).
5. Cross-check: no scenario is marked C unless a specific SME
   partner is named (not "a specialist").
6. Cross-check: every category D deferral has a cross-link to a
   packet, control, risk, or incident; a blocking deferral with
   no cross-link is a lost deferral waiting to happen.
7. Confirm the deferral records are signed by a role and carry a
   due date.
8. Confirm the boundary map in §2.2 covers all SME partners the
   organisation actually works with; if a new SME role appears,
   add a row.

## 4. Rubric or review checklist

Grade the drill submission on six dimensions, 3 points each
(total 18). Pass = total ≥ 13 with no 0.

| Criterion | 3 — strong | 2 — acceptable | 0–1 — weak |
| --- | --- | --- | --- |
| **Category discipline** | Every scenario placed in exactly one category with written rationale. | Most scenarios categorised; one or two ambiguous. | Scenarios defaulted to the same category throughout. |
| **SME naming** | SME partner is named for every B / C / D scenario; question scope is a single sentence. | SMEs named but scopes vague. | "A specialist" or "ML" without scope. |
| **Rubric citation** | Every A scenario cites a specific rubric (exercise id, policy id, control id). | Most A scenarios cite rubrics. | A scenarios claimed without rubric citation. |
| **Deferral records** | Every D scenario has a filled deferral record with blocking flag, due, and cross-links. | Deferral record missing a field or cross-link. | No deferral records. |
| **Boundary map coverage** | Boundary map covers ML / platform, security, fairness, legal, privacy; adds any local SMEs. | Four of five areas covered. | ≤ 3 areas covered. |
| **Role-level ownership** | Every scenario and deferral uses role titles; no individuals named. | Mostly role-level, one or two named individuals. | People named extensively. |

Document-level checks (binary, all must pass):

- [ ] No scenario is miscategorised (A used where a rubric does
      not resolve; C used where a rubric does).
- [ ] Every category D deferral has a due date.
- [ ] Every category C scenario produces an artefact id
      destination (where the SME's answer will land).
- [ ] No scenario is simultaneously A and D.

## 5. Common mistakes

- **Mistaking a worked example for a rubric.** A single prior
  decision is not a rubric; rubrics have a written frame and a
  pass/fail rule.
- **Deciding statistical questions.** Reading ML numbers against
  pre-registered thresholds is A; re-deriving significance is
  overstepping into ML.
- **Deciding legal applicability.** "Article X applies here" is
  a legal call; the analyst routes.
- **Treating "SME input" as a rubber stamp.** Category B works
  only when the SME's answer is bounded; if the answer rewrites
  the decision, the scenario was C all along.
- **Hiding deferrals in packets.** A deferral without a record is
  invisible after the packet goes immutable (exercise-03). Keep
  them first-class.
- **Letting a blocking deferral fall off.** If the due date
  passes without resolution, the analyst escalates — to the SME's
  manager or to the council — rather than silently closing.
- **Naming individuals.** People rotate; the record must survive
  rotation. Use role titles in every scenario and every
  deferral.
- **Over-decoupling.** An analyst who routes everything turns
  into a ticketing system. The right split is "decide what the
  rubric decides, route the rest".
- **Under-deferring on fairness.** Metric choice and subgroup
  proxy validity are fairness SME calls. Applying the four-
  fifths rule is the analyst's; deciding whether BIFSG is a valid
  proxy is the SME's.
- **Treating category D as a permanent state.** A deferral is a
  commitment to a date; if it is unbounded, the analyst has no
  deferral, only an open question.

## 6. References

- NIST, *AI Risk Management Framework (AI RMF 1.0)*, January 2023
  — `GOVERN` function (roles, responsibilities, and lines of
  accountability) frames the delegation discipline above.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *AI RMF Generative AI Profile* (NIST AI 600-1), 2024 —
  additional accountability actions for generative-AI governance.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- ISO/IEC 42001:2023 — *Information technology — Artificial
  intelligence — Management system* (clauses 5.3 "Organisational
  roles, responsibilities and authorities" and 7.2 "Competence"
  anchor the role-based boundaries used here).
  <https://www.iso.org/standard/81230.html>
- ISO/IEC 42005:2025 — *Information technology — Artificial
  intelligence — AI system impact assessment* (the AIIA's
  "roles and responsibilities" content requirements shape the
  record discipline).
  <https://www.iso.org/standard/44545.html>
- Regulation (EU) 2024/1689 — EU AI Act. Articles 26–27 anchor
  deployer obligations relevant to legal and fairness deferrals.
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- OWASP Machine Learning Security Top 10 — the category map the
  analyst uses when routing security SME questions.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — the technique map the analyst uses when routing
  adversarial-ML SME questions.
  <https://atlas.mitre.org/>
