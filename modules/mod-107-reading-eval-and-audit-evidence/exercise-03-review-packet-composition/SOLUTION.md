# Exercise 03 — Review Packet Composition — Reference Solution

## 1. Solution overview

A **review packet** is the bundle an AI governance analyst assembles
when a decision-making body — an AI council, a model-risk committee,
a regulator, an internal audit team, or an executive sponsor — needs
to approve, reject, or route a decision about a specific AI system.
The packet is not a report. It is an *index* of evidence (eval
reports, red-team summaries, impact assessments, model and system
cards, control records, incident records) with a short analyst
cover note that frames the decision being asked.

The analyst's job is composition, not authorship: the underlying
artefacts exist (eval reports from ML, red-team findings from
security, impact assessments authored elsewhere, control records
from the control cycle); the analyst assembles them into a packet
that answers a single, named decision.

This solution provides:

- A canonical **packet structure** (seven parts) with the intent
  and author of each part.
- A **cover-note template** the analyst writes in their own voice,
  with the decision ask stated in one sentence and the evidence
  tied back to NIST AI RMF, ISO/IEC 42001 clauses, and the
  applicable regulatory obligations.
- A worked packet for a reference release gate: deploying
  `sys-0021-resume-rank v2.5` into the EU-NL jurisdiction with
  shared service to a UK tenant.
- A packet-manifest schema (YAML) so packets are machine-indexable
  by downstream audit tooling.
- Decision rationale, validation, rubric, and the common misreads.

Scope: the packet is a *reading and assembly* artefact. The analyst
does not re-author the underlying evidence; they frame it, cite it,
and route the resulting decision. Where evidence is missing,
contradictory, or outside the analyst's remit, the packet surfaces
the gap and names the SME who owns it (see exercise-04).

## 2. Worked answer or implementation

### 2.1 Packet structure — seven parts

| # | Part | Author | Purpose |
| - | --- | --- | --- |
| 1 | **Cover note** | AI Governance Analyst | States the decision ask in one sentence, the analyst's recommendation, and the key evidence pointers. One page maximum. |
| 2 | **System snapshot** | AI Governance Analyst | One-page system identity: inventory id, version, owner role, deployment context, intended use, out-of-scope use, dependencies. Produced from mod-102 intake record. |
| 3 | **Risk and impact pack** | AI Governance Analyst (compiler) | AIIA / FRIA / DPIA pointers with their verdicts; risk-register entries with residual-risk status. Authored under mod-103 / mod-105. |
| 4 | **Eval and red-team evidence** | ML team / security team (authored); analyst (reading note) | Eval report(s), red-team summary, and the analyst's exercise-01 reading note for each. |
| 5 | **Control status pack** | AI Governance Analyst (compiler) | Rows from the control register (mod-108) relevant to the decision. Pass / partial / fail status; open findings; open exceptions. |
| 6 | **Regulatory overlay** | AI Governance Analyst | Applicable obligations from the regulatory tracker (mod-106) with a one-line status per obligation (met / partial / open). |
| 7 | **Appendix — artefact index** | AI Governance Analyst | Machine-readable manifest of every artefact in the packet with checksums or doc-store ids and dates. |

Composition rules:

- **One decision per packet.** "Approve EU-NL + UK deployment of
  v2.5" is one decision. "Approve v2.5 and also decide the
  deprecation of v2.3" is two packets.
- **Analyst voice is confined to Part 1 and the reading notes
  inside Part 4.** The other parts are *compiled* evidence; the
  analyst does not editorialise inside them.
- **No artefact appears twice.** If a document lives in two parts
  (e.g., a model card cited by both Part 3 and Part 5), it appears
  in Part 7 once with cross-references.
- **Packet is immutable once sent.** Changes produce a new packet
  version and a short delta memo; the review record references
  the specific version.
- **Every claim in the cover note must resolve to an artefact in
  Part 7.** No unlinked assertions.

### 2.2 Cover-note template

```markdown
# Review Packet — <system-id> <version> — <decision>

**Packet version**: v<n>, <date>.
**Compiled by**: AI Governance Analyst (<role> only; do not name
individuals in published packets).
**Decision requested**: <one sentence>.
**Recommendation**: <approve | approve-with-conditions | defer | reject>.

## Decision ask (one paragraph)
<What is being decided, by whom, by when. Cite the policy or
governance authority that puts this decision in front of this body.>

## Recommendation and conditions
<Three to six sentences. If "approve-with-conditions", list each
condition with an owner role and target date.>

## Evidence summary
- **System snapshot** — Part 2 (intake id, inventory id, version).
- **Risk and impact** — Part 3 (AIIA id, FRIA id, DPIA id, risk-
  register ids).
- **Eval and red-team** — Part 4 (report ids and the analyst's
  reading-note ids).
- **Controls** — Part 5 (register version; counts by result).
- **Regulatory overlay** — Part 6 (obligations in scope; status).
- **Artefact index** — Part 7.

## Open gaps, questions, and deferrals
<Any gap carried forward; who owns it; whether it blocks the
decision. Explicit deferrals to SMEs (mod-107 exercise-04) appear
here.>

## Framework and regulatory linkage
- NIST AI RMF: <subcategory refs>
- ISO/IEC 42001: <clauses>
- ISO/IEC 42005: <sections>
- EU AI Act: <articles>, where in scope.
- Sector or jurisdictional rules: <refs>, where in scope.
```

### 2.3 Packet-manifest schema (YAML)

Produced once per packet and placed at `packet.manifest.yaml` at
the root of the packet directory. Downstream tooling (audit
retrieval, FOIA-style response flows, incident-trace rebuilds)
reads this manifest.

```yaml
packet:
  id: string                              # e.g. "pkt-sys-0021-v2.5-eunl-uk-2026-11"
  version: string                         # "v1"
  compiled_by: string                     # role
  compiled_on: date
  decision:
    body: enum                            # "ai-council" | "model-risk-committee" |
                                          # "executive-sponsor" | "regulator" |
                                          # "internal-audit"
    due: date
    question: string                      # one sentence
    recommendation: enum                  # "approve" | "approve-with-conditions" |
                                          # "defer" | "reject"
  system:
    id: string                            # FK to inventory
    version: string
    owner_role: string

  parts:
    - part: enum                          # the seven parts
      author_role: string
      artefacts:
        - artefact_id: string             # internal doc-store id
          title: string
          type: enum                      # "intake-record" | "aiia" | "fria" | "dpia" |
                                          # "risk-register-row" | "eval-report" |
                                          # "eval-reading-note" | "red-team-report" |
                                          # "model-card" | "system-card" |
                                          # "control-register-row" | "finding" |
                                          # "obligation-row" | "legal-opinion"
          date: date
          source_module: string           # e.g. "mod-105-exercise-02"
          checksum: string|null

  linkage:
    nist_ai_rmf:        [string]
    iso_42001_clauses:  [string]
    iso_42005_sections: [string]
    eu_ai_act_articles: [string]
    other_obligations:  [string]          # tracker ids (mod-106)
    related_risks:      [string]
    related_controls:   [string]
    related_incidents:  [string]          # if any

  immutable: true
```

### 2.4 Worked packet — `sys-0021-resume-rank v2.5` (reference scenario)

*Local exercise context.* An internal resume-ranking model is
scheduled for EU-NL deployment with shared service to a UK tenant.
The AI council meets 2026-12-03 to decide release. The ML team's
v2.5 eval closes the gaps raised against v2.4 (exercise-01); the
fairness monitor from the last cycle is now passing; the FRIA has
been re-authored for the Dutch and UK deployer contexts. All
content below is illustrative teaching data.

#### Part 1 — Cover note (worked)

```markdown
# Review Packet — sys-0021-resume-rank v2.5 — EU-NL + UK release

**Packet version**: v1, 2026-11-26.
**Compiled by**: AI Governance Analyst.
**Decision requested**: Approve EU-NL and UK shared-service
deployment of ResumeRank v2.5, effective 2026-12-15, under the
conditions stated below.
**Recommendation**: approve-with-conditions.

## Decision ask
The AI council is asked to approve the EU-NL deployment of
ResumeRank v2.5 and its shared-service availability to the UK
subsidiary at 2026-12-15 go-live. The council owns this decision
under the AI governance charter (v3, 2026-04) and under the deployer
obligations of EU AI Act Article 26 (notification, oversight) and
Article 27 (FRIA) for high-risk employment systems.

## Recommendation and conditions
Approve subject to three conditions:
1. The fairness monitor (CTRL-TEC-07) is extended to include the
   `resume_language` and `resume_length_band` slices by go-live.
   Owner: Head of ML Engineering. Due: 2026-12-10.
2. The deployer-side FRIA (FRIA-2026-0021-EUNL, FRIA-2026-0021-UK)
   is published to the council registry; signed by the Dutch and UK
   deployer leads. Owner: Head of AI Governance. Due: 2026-12-05.
3. A post-launch 30-day review is scheduled; the analyst will
   produce a short note against the exercise-01 reading rubric on
   the v2.5 eval under production load. Owner: AI Governance
   Analyst. Due: 2027-01-15.

## Evidence summary
- System snapshot — Part 2. Inventory id `sys-0021-resume-rank`;
  version v2.5; registry artefact `rr-v2.5-9fe41c`; intended use
  "assistive long-list ranking for recruiter review"; out-of-scope
  "auto-reject", "sole decision basis".
- Risk and impact — Part 3. AIIA AI-0902 (refreshed 2026-11-19);
  FRIA-2026-0021-EUNL (draft, due 2026-12-05); FRIA-2026-0021-UK
  (draft, due 2026-12-05); DPIA DPIA-0902 (refreshed 2026-11-19);
  risk ids `risk-0021-slice-disparity` (residual rating
  Low-Medium), `risk-0021-language-bias` (residual rating Medium,
  mitigated by Condition 1).
- Eval and red-team — Part 4. Eval report
  `eval-rr-v2.5-2026-11-18` (exercise-01 reading note
  `note-rr-v2.5-2026-11-19`: verdict `pass` with the caveat that
  drives Condition 1); red-team summary
  `rt-rr-v2.5-2026-11-20` (no S1 findings; two S2 findings closed,
  one open with mitigation).
- Controls — Part 5. Register slice as of 2026-11-26: 7 controls
  in scope for this system, 6 pass / 1 partial (CTRL-TEC-07
  passing after routing fix); no fails; 1 open corrective action
  from previous quarter (now re-tested pass).
- Regulatory overlay — Part 6. EU AI Act Annex III (point 4(a))
  high-risk; GDPR Art. 22 mitigations in place (human-in-the-loop
  recruiter review); UK ICO guidance on AI and data protection
  noted; NYC LL 144 not in scope (deployment is EU-NL and UK).
- Artefact index — Part 7 (manifest).

## Open gaps, questions, and deferrals
- Legal deferral (exercise-04): applicability of the UK Equality
  Act 2010 indirect-discrimination test to the automated long-list
  under shared service. Legal has returned a note
  (`legal-rr-v2.5-uk-2026-11-22`); no change to deployer duties.
- ML deferral (exercise-04): the fairness monitor's
  slice-definition change is an ML decision, not a governance one;
  the analyst routes and does not dictate.
- No open blocking gaps.

## Framework and regulatory linkage
- NIST AI RMF: GOVERN 1.4, GOVERN 3.2, MAP 3.1, MAP 4.1, MEASURE
  2.3, MEASURE 2.11, MANAGE 2.4.
- ISO/IEC 42001: Clauses 6.1, 8.1, 9.1, 10.2.
- ISO/IEC 42005: Sections 7.3, 7.4, 7.5.
- EU AI Act: Article 9 (risk management), Article 10 (data and
  data governance), Article 13 (transparency), Article 14 (human
  oversight), Article 26 (deployer obligations), Article 27
  (FRIA).
- GDPR: Article 22 (automated decision-making).
- UK: Equality Act 2010 (per legal note).
```

#### Part 2 — System snapshot (worked outline)

- **Identity**: `sys-0021-resume-rank v2.5`, registry artefact
  `rr-v2.5-9fe41c`.
- **Owner role**: Head of Talent Platform (business owner), Head of
  ML Engineering (technical owner).
- **Deployment context**: EU-NL primary; UK shared-service tenant
  (contractual boundary described in Appendix).
- **Intended use**: assistive long-list ranking for recruiter
  review.
- **Out-of-scope**: auto-reject; sole decision basis; cross-border
  uses not listed in the intake record.
- **Dependencies**: candidate-parsing service (internal), vector
  store (internal), fairness monitor (CTRL-TEC-07).

#### Part 3 — Risk and impact pack (worked outline)

- **AIIA** `AI-0902` v2 (refreshed 2026-11-19).
- **FRIA** `FRIA-2026-0021-EUNL` v1 (draft; completion due
  2026-12-05).
- **FRIA** `FRIA-2026-0021-UK` v1 (draft; completion due
  2026-12-05).
- **DPIA** `DPIA-0902` v2 (refreshed 2026-11-19).
- **Risk rows**:
  - `risk-0021-slice-disparity` (residual Low-Medium; monitored by
    CTRL-TEC-07).
  - `risk-0021-language-bias` (residual Medium; mitigated by
    Condition 1).
  - `risk-0021-shadow-use` (residual Low; mitigated by intake
    enforcement and the out-of-scope list).

#### Part 4 — Eval and red-team evidence (worked outline)

- **Eval report** `eval-rr-v2.5-2026-11-18`. Pre-registered gates
  on NDCG@10, AUC, calibration ECE, and impact ratio at the
  four-fifths line across the standard slice set. All gates met.
  Reading note `note-rr-v2.5-2026-11-19` under exercise-01's
  rubric gives verdict `pass` and raises Condition 1.
- **Red-team report** `rt-rr-v2.5-2026-11-20`. Programme summary
  with five categories (prompt-injection-adjacent for the
  pipeline's natural-language summarisation step; template
  manipulation; data exfiltration; adversarial-resume attack;
  pipeline-layer policy bypass). Two S2 findings closed; one S2
  finding open with mitigation in place (monitor coverage). No S1
  findings.

#### Part 5 — Control status pack (worked outline)

Register slice as of 2026-11-26 for this system:

| Control id | Result | Note |
| --- | --- | --- |
| CTRL-TEC-04-pre-release-eval | pass | v2.5 gate passed. |
| CTRL-TEC-07-fairness-monitor | pass | Routing fix in place; coverage extension is Condition 1. |
| CTRL-DOC-02-model-card-published | pass | `card-rr-v2.5` published 2026-11-22. |
| CTRL-DOC-05-fria-on-file | partial | FRIA drafts are in-flight; Condition 2. |
| CTRL-PROC-03-intake-complete | pass | Intake record refreshed for EU-NL + UK contexts. |
| CTRL-PROC-08-incident-postmortem | not-run | No open incident for this system. |
| CTRL-TP-02-vendor-attestation | pass | No tier-1 third-party dependency in the critical path. |

#### Part 6 — Regulatory overlay (worked outline)

- EU AI Act, Annex III, point 4(a): high-risk (employment-related
  decisions). Deployer obligations under Articles 26–27 apply.
- EU AI Act Article 9 (risk management): met via AIIA / risk
  register.
- EU AI Act Article 10 (data governance): met via DPIA and eval
  dataset provenance.
- EU AI Act Article 13 (transparency): met via model and system
  cards.
- EU AI Act Article 14 (human oversight): met via recruiter-in-the-
  loop workflow; see AIIA §6.
- EU AI Act Article 26 (deployer obligations): in-flight; Condition
  2.
- EU AI Act Article 27 (FRIA): in-flight; Condition 2.
- GDPR Article 22: not auto-decisioning; mitigations retained.
- UK: Equality Act 2010 indirect-discrimination monitoring covered
  by CTRL-TEC-07 extension (Condition 1).
- NYC LL 144: not in scope for this deployment.

#### Part 7 — Artefact index (worked manifest excerpt)

```yaml
packet:
  id: pkt-sys-0021-v2.5-eunl-uk-2026-11
  version: v1
  compiled_by: AI Governance Analyst
  compiled_on: 2026-11-26
  decision:
    body: ai-council
    due: 2026-12-03
    question: >
      Approve EU-NL and UK shared-service deployment of
      ResumeRank v2.5 effective 2026-12-15, subject to three
      conditions.
    recommendation: approve-with-conditions
  system:
    id: sys-0021-resume-rank
    version: v2.5
    owner_role: Head of Talent Platform

  parts:
    - part: system-snapshot
      author_role: AI Governance Analyst
      artefacts:
        - artefact_id: intake-sys-0021-v2.5-2026-11-19
          title: ResumeRank v2.5 intake record
          type: intake-record
          date: 2026-11-19
          source_module: mod-102-exercise-01
          checksum: null
    - part: risk-and-impact
      author_role: AI Governance Analyst (compiler)
      artefacts:
        - artefact_id: AI-0902
          title: AIIA ResumeRank
          type: aiia
          date: 2026-11-19
          source_module: mod-105-exercise-02
          checksum: null
        - artefact_id: FRIA-2026-0021-EUNL
          title: FRIA ResumeRank EU-NL
          type: fria
          date: 2026-11-22
          source_module: mod-105-exercise-03
          checksum: null
        - artefact_id: FRIA-2026-0021-UK
          title: FRIA ResumeRank UK
          type: fria
          date: 2026-11-22
          source_module: mod-105-exercise-03
          checksum: null
        - artefact_id: DPIA-0902
          title: DPIA ResumeRank
          type: dpia
          date: 2026-11-19
          source_module: mod-105-exercise-04
          checksum: null
        - artefact_id: risk-0021-slice-disparity
          title: Residual-risk row — slice disparity
          type: risk-register-row
          date: 2026-11-19
          source_module: mod-103-exercise-05
          checksum: null
        - artefact_id: risk-0021-language-bias
          title: Residual-risk row — language bias
          type: risk-register-row
          date: 2026-11-19
          source_module: mod-103-exercise-05
          checksum: null
        - artefact_id: risk-0021-shadow-use
          title: Residual-risk row — shadow use
          type: risk-register-row
          date: 2026-11-19
          source_module: mod-103-exercise-05
          checksum: null
    - part: eval-and-redteam
      author_role: ML team + Security team (authored); analyst (reading notes)
      artefacts:
        - artefact_id: eval-rr-v2.5-2026-11-18
          title: ResumeRank v2.5 release-gate eval
          type: eval-report
          date: 2026-11-18
          source_module: external-ML
          checksum: null
        - artefact_id: note-rr-v2.5-2026-11-19
          title: Eval-reading note — ResumeRank v2.5
          type: eval-reading-note
          date: 2026-11-19
          source_module: mod-107-exercise-01
          checksum: null
        - artefact_id: rt-rr-v2.5-2026-11-20
          title: Red-team summary — ResumeRank v2.5
          type: red-team-report
          date: 2026-11-20
          source_module: external-security
          checksum: null
    - part: control-status
      author_role: AI Governance Analyst (compiler)
      artefacts:
        - artefact_id: ctrl-register-2026Q4-sys-0021
          title: Control register — 2026 Q4 slice for sys-0021
          type: control-register-row
          date: 2026-11-26
          source_module: mod-108-exercise-01
          checksum: null
    - part: regulatory-overlay
      author_role: AI Governance Analyst
      artefacts:
        - artefact_id: obl-eu-ai-act-art9
          title: Obligation row — EU AI Act Article 9
          type: obligation-row
          date: 2026-11-26
          source_module: mod-106-exercise-01
          checksum: null
        - artefact_id: obl-eu-ai-act-art10
          title: Obligation row — EU AI Act Article 10
          type: obligation-row
          date: 2026-11-26
          source_module: mod-106-exercise-01
          checksum: null
        - artefact_id: obl-eu-ai-act-art27
          title: Obligation row — EU AI Act Article 27
          type: obligation-row
          date: 2026-11-26
          source_module: mod-106-exercise-01
          checksum: null
        - artefact_id: obl-uk-equality-act
          title: Obligation row — UK Equality Act 2010
          type: obligation-row
          date: 2026-11-26
          source_module: mod-106-exercise-04
          checksum: null
        - artefact_id: legal-rr-v2.5-uk-2026-11-22
          title: Legal opinion — UK Equality Act applicability
          type: legal-opinion
          date: 2026-11-22
          source_module: external-legal
          checksum: null

  linkage:
    nist_ai_rmf:        [GOVERN 1.4, GOVERN 3.2, MAP 3.1, MAP 4.1,
                         MEASURE 2.3, MEASURE 2.11, MANAGE 2.4]
    iso_42001_clauses:  ["6.1", "8.1", "9.1", "10.2"]
    iso_42005_sections: ["7.3", "7.4", "7.5"]
    eu_ai_act_articles: ["Art. 9", "Art. 10", "Art. 13", "Art. 14",
                         "Art. 26", "Art. 27"]
    other_obligations:  [obl-uk-equality-act]
    related_risks:      [risk-0021-slice-disparity,
                         risk-0021-language-bias,
                         risk-0021-shadow-use]
    related_controls:   [CTRL-TEC-04-pre-release-eval,
                         CTRL-TEC-07-fairness-monitor,
                         CTRL-DOC-05-fria-on-file]
    related_incidents:  []

  immutable: true
```

### 2.5 Decision rationale

- **Packet is composition, not re-authorship.** The analyst's
  comparative advantage is *framing* and *routing*; re-authoring
  evidence duplicates work and introduces drift between the packet
  and the underlying records.
- **One decision per packet is a discipline.** Two decisions share
  a cover note; the body hears one argument; the losing decision
  drags the winner. Separate packets force separate hearings.
- **Immutable once sent.** If the decision body revisits the
  packet three weeks later for an incident trace, the artefacts
  must not have shifted under them. Changes produce a new
  version.
- **Explicit SME deferrals belong in the cover note.** Carrying
  unspoken deferrals ("legal said it's fine") into a decision
  body is a reliable way to get a decision overturned later. The
  cover note names the SME, the artefact id, and the scope.
- **Framework and regulatory linkage in the cover note, not just
  in the manifest.** The decision body needs to see the linkage
  without opening Part 7; the analyst's role is to make the
  obligations visible.
- **Author roles, not people.** Published packets reference role
  titles. Individuals rotate, packets persist.
- **Manifest is machine-readable.** Audit retrieval, FOIA-style
  response flows, and incident reconstruction all benefit from a
  YAML manifest they can parse without scraping prose.
- **Conditions have owners and dates.** An approval-with-conditions
  that says "do better next time" is a soft fail. Conditions are
  commitments.

## 3. Validation steps

1. Open the manifest. Confirm all seven parts are present with at
   least one artefact each (except Part 7, which is the manifest
   itself) and that `immutable: true`.
2. For every claim in Part 1 (cover note), confirm the resolving
   artefact appears in Part 7.
3. For every condition in the cover note, confirm there is an
   `owner_role` and a `due` date, and that the condition's
   artefact (where applicable) is listed in Part 7.
4. Cross-check: the system id and version in Part 2 match those
   referenced in Part 1 and in every artefact in Part 7.
5. Cross-check: for every obligation in Part 6, the obligation
   row's `obligation_id` appears in `linkage.other_obligations`
   or in `linkage.eu_ai_act_articles`.
6. Cross-check: for every residual risk listed in Part 3, there
   is a mitigation statement in the AIIA / FRIA / DPIA and (where
   mitigated by a control) a control row in Part 5.
7. Confirm the packet's `decision.question` is a single sentence
   and the `recommendation` is one of the allowed enums.
8. Confirm the packet is compiled by a role, not a named person.

## 4. Rubric or review checklist

Grade the packet on six dimensions, 3 points each (total 18).
Pass = total ≥ 13 with no 0.

| Criterion | 3 — strong | 2 — acceptable | 0–1 — weak |
| --- | --- | --- | --- |
| **One-decision discipline** | Exactly one decision; one-sentence ask; recommendation taken from the enum. | One decision but ask is multi-sentence or ambiguous. | Multiple decisions bundled, or no clear recommendation. |
| **Parts coverage** | All seven parts present with at least one artefact each. | 6/7 parts present. | ≤ 5 parts present. |
| **Linkage to artefacts** | Every claim in the cover note resolves to a Part 7 artefact. | Most claims linked; one or two unlinked. | Unlinked assertions. |
| **Conditions discipline** | Every condition names an owner role and a due date; tied to a Part 7 artefact where applicable. | Conditions present but missing dates or owners. | Vague conditions. |
| **Framework and regulatory linkage** | Explicit NIST AI RMF, ISO/IEC 42001, ISO/IEC 42005, and EU AI Act (where in scope) references in cover and manifest. | Named frameworks without specific references. | No linkage. |
| **Role discipline** | Role-level authorship throughout; no individuals named. | Mostly role-level; one or two named individuals. | People named extensively. |

Document-level checks (binary, all must pass):

- [ ] Packet is immutable once compiled.
- [ ] Decision body and due date are stated.
- [ ] Every condition has an owner role and a due date.
- [ ] No artefact is listed in more than one part.
- [ ] The manifest validates against the schema in §2.3.

## 5. Common mistakes

- **Bundling decisions.** "Approve v2.5 release and the v2.3
  deprecation plan and the retention policy change" is three
  packets, not one.
- **Analyst re-authoring.** The analyst paraphrases the eval
  report in the cover note instead of citing it. The paraphrase
  drifts; the audit fails.
- **Soft conditions.** "Monitor closely" is not a condition;
  "extend CTRL-TEC-07 by 2026-12-10, owner Head of ML
  Engineering" is.
- **Missing manifest.** The packet ships as a folder of PDFs
  without a manifest; six months later an incident trace cannot
  rebuild the state.
- **Named individuals in a published packet.** "Reviewed by
  Alice" ties the record to a person who rotates. Use the role.
- **No regulatory overlay.** The packet shows controls and evals
  but leaves the obligation status implicit. The council has to
  take the compliance posture on faith.
- **Including evidence that is not cited.** "Attached for
  completeness" clutters the packet and invites questions the
  decision ask does not need to answer. Only cited artefacts go
  in Part 7.
- **Mutable packet.** Edits to artefacts after send without a new
  packet version mean the record of the decision cannot be
  reconstructed.
- **Deferrals left unnamed.** "Legal has looked at this" without a
  legal-opinion id breaks the audit trail.

## 6. References

- NIST, *AI Risk Management Framework (AI RMF 1.0)*, January 2023
  — `GOVERN`, `MAP`, `MEASURE`, `MANAGE` functions; packets anchor
  decision bodies into the `MANAGE` function.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *AI RMF Generative AI Profile* (NIST AI 600-1), 2024.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- ISO/IEC 42001:2023 — *Information technology — Artificial
  intelligence — Management system* (clauses 6, 8, 9, 10 anchor
  planning, operation, performance evaluation, and improvement —
  the lifecycle the packet exists to document).
  <https://www.iso.org/standard/81230.html>
- ISO/IEC 42005:2025 — *Information technology — Artificial
  intelligence — AI system impact assessment* (the impact-and-
  mitigation evidence requirements that Part 3 inherits).
  <https://www.iso.org/standard/44545.html>
- Regulation (EU) 2024/1689 — EU AI Act. Articles 9, 10, 13, 14,
  26, 27, 53–56 as applicable.
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- Mitchell, M. et al., *Model Cards for Model Reporting*, FAT*
  2019 — anchors Part 4's model-card artefact type.
  <https://arxiv.org/abs/1810.03993>
- OWASP Machine Learning Security Top 10 — referenced where a
  packet carries ML-security evidence.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — referenced where a packet carries
  adversarial-ML red-team evidence.
  <https://atlas.mitre.org/>
