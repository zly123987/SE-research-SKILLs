---
name: review
description: Reviews a complete, near-final academic manuscript as a conference or journal reviewer and returns one report with a recommendation, related-work comparison, and actionable feedback. Use for pre-submission mock peer review in SE and other fields.
license: MIT
metadata:
  version: "1.0.0"
  author: SE Research Skills
  tags: Peer Review, Software Engineering, Empirical Methods, Research Rigor
---

# Review a Research Paper

Read this skill, the [review checks](references/review-checks.md), and the complete near-final paper the user supplies. Review it as a fair, skeptical program-committee member. Return one mock peer-review report with a recommendation and detailed, actionable feedback. Keep the manuscript and its supporting materials read-only.

Keep unpublished drafts and their details inside the authorized review context. For a confidential submission, follow the venue's permission, AI-use, and confidentiality rules.

## 1. Establish the review frame

- Identify the manuscript version and contribution type. Use the target venue, year, track, and supplementary materials when available.
- Use the official call, reviewer instructions, or supplied form for that venue, year, and track. Record the criteria, scale if available, and source. Apply the venue's expectations to the paper's contribution type.
- If no target or verifiable form is available, say which generic rubric you used. For a non-SE paper, use that discipline's standards and the stated venue's criteria, with the generic rubric as a fallback.
- Report gaps in review coverage, including unreadable figures or unavailable supporting evidence. Withhold the overall recommendation if the missing material prevents a fair whole-paper judgment.
- Inspect the manuscript and artifact documentation or source as evidence. Use supplied execution records when available and report which results remain unverified.

## 2. Read independently and map claims to evidence

First read the title, abstract, introduction, and conclusion. Write down the problem, audience, contribution, core claims, and what would have to be true to support them. Then read the rest of the paper, checking that the evidence answers those questions.

Trace each consequential claim from its strongest wording to the method, experiment, proof, or observation that supports it. Use claim IDs when multiple findings turn on the same claim. Check whether each research question maps to an actual result and whether every conclusion stays within the evaluated population, assumptions, and outcome.

| Claim and location | Evidence and location | Assessment |
| --- | --- | --- |
| Exact wording or accurate short paraphrase | Specific method, table cell, figure, proof step, or supplement section | Supported, partly supported, unsupported in the reviewed materials, or contradicted. Explain the gap and its consequence. |

Walk backward from significant results to the data selection, comparison, measurement, and analysis that produced them. Identify the strongest plausible alternative explanation and what evidence would distinguish it.

### Search for and compare at least three relevant papers

Once the contribution claims are identified, proactively search scholarly indexes, venue or publisher proceedings, or author preprints for at least **three distinct, materially relevant primary research papers**. Search beyond the draft's bibliography. For each selected paper, verify the publication record and read the relevant parts of the primary source before characterizing its contribution. A draft citation qualifies when independently verified and selected for its relevance. Use [the search and comparison procedure](references/review-checks.md#independent-related-work-search).

If a restricted search or limited source access leaves fewer than three verifiable close papers, report the verified count, the search limits, and which judgments remain provisional.

For each paper, compare the actual problem, assumptions, approach or study design, and evidence that bears on the draft's claims. Report which distinctions the draft has substantiated, which need clarification or evidence, and exactly where the authors should consider a change. Use the literature to guide the novelty and evaluation judgments without treating every relevant paper as an experimental baseline.

## 3. Judge each applicable dimension

Explain strengths and weaknesses by criterion with manuscript anchors or issue IDs. Map these dimensions to the target form where it groups them differently. Mark an inapplicable or unassessed dimension with the reason.

| Dimension | Question to resolve |
| --- | --- |
| Relevance and fit | Does this problem matter to the track's audience, in a recognizable research or practice setting? |
| Significance | What does the work enable, explain, or change? How large and consequential is the observed benefit relative to trade-offs? |
| Novelty and positioning | What exact insight, method, finding, theory, or resource goes beyond the closest work? What establishes that difference? |
| Technical soundness | Do the definitions, assumptions, proof or mechanism, and implementation justify the technical claims? Does the conclusion follow? |
| Rigor and evaluation | Does the design identify the intended effect or phenomenon? Are measures, data, baselines, statistics, and interpretations appropriate? |
| Validity and generalization | Which plausible threats affect the main claims, in what direction, and within what boundaries? |
| Transparency and reproducibility | Could a reader reconstruct the decisions, trace a result to its inputs, or repeat a key analysis with the provided information? |
| Presentation | Can the reader find, understand, and check the main claims and evidence? Do prose, visuals, and notation agree? |
| Ethics and track compliance | Are applicable requirements for data, participants, risk, disclosure, artifacts, anonymity, and formatting met? |

Give the contribution a fair reading before criticizing it. For an empirical, qualitative, replication, theory, benchmark, or experience paper, use evidence standards appropriate to its claims. Where multiple standards differ, point to the applicable requirement or explain why the requested evidence matters for this paper.

## 4. Sweep the manuscript for local issues

Read in manuscript order and inspect rendered figures and tables where available. Check the smallest meaningful units, including prose, equations, pseudocode, headings, captions, legends, footnotes, citations, and cross-references. Read the contents of an artifact or appendix when it supplies evidence for a claim. Reconcile numerical definitions, units, denominators, versions, dataset counts and exclusions across all occurrences.

Capture every observed distinct issue, down to a typo, inconsistent symbol, missing unit, unreadable label, or ambiguous referent. For recurring issues with the same root cause, give every observed location under one ID. Keep unrelated issues separate even when they occur at the same location. Include the complete issue log in the report and reference its IDs from the assessment.

Use the most precise stable location available. Prefer page plus section and table row, figure panel, equation step, or paragraph cue. For source, use path and line or a stable section label. Use a short quote only as needed to locate the problem.

## 5. Write the report

1. **Scope and calibration.** Draft version, target and rubric, paper type, materials inspected, and the limits of the review.
2. **Paper summary and strengths.** Brief neutral account of the contribution and concrete strengths that affect the decision.
3. **Recommendation and confidence.** Name the decision-driving issues, the evidence behind them, and what would change the recommendation. Explain confidence using coverage and expertise. Give the strongest case for a more favorable judgment when the decision is close.
4. **Criterion-by-criterion assessment.** Provide a short judgment per applicable criterion with strengths, weaknesses, and relevant issue IDs. Use criterion scores when the form calls for them or the user requests them.
5. **Related-work comparison.** Give the search scope and coverage, then one entry per verified paper with a primary-source link, verified overlap and difference, implications for the draft, and any issue IDs. Mark uncertainty and explain whether an experimental comparison is relevant and feasible.
6. **Major concerns.** Expand all decision-relevant findings. Put the strongest concern first and link each concern to its claim and issue IDs.
7. **Questions for the authors.** Ask decision-relevant questions tied to issue IDs. State what answer or evidence would resolve each uncertainty.
8. **Detailed issue log.** Include all findings, including minor and nit-level findings. Sort by manuscript location within each severity group when that helps authors make edits.

### Severity

| Severity | Standard |
| --- | --- |
| Blocker | A central claim fails under the current evidence, or a confirmed venue requirement prevents submission or review. Explain the consequence explicitly. |
| Major | The issue materially affects the paper's contribution, interpretation, validity, or verifiability. Resolving it could change the recommendation. |
| Minor | A definite local defect or reporting omission with limited effect on the central claims. |
| Nit | A local typo, small stylistic inconsistency, or formatting defect. |

### Evidence status

- **Observed** for a directly inspectable mismatch, numerical error, wording issue, or omission within explicitly stated review coverage.
- **Concern** for a well-motivated risk or alternative explanation whose effect is uncertain.
- **Question** when the materials do not establish which interpretation or practice is correct. Say what would resolve it. A reporting gap may be observed while the underlying practice remains a question.

### Issue format

Use a stable ID such as `R-01`. Include **severity, criterion, evidence status, location, observation and evidence, consequence, and requested remedy or verification**. Name the smallest adequate change and the evidence needed to close the finding. For a nit, a single line with a precise replacement can carry all the information.

> **R-01 | Major | Rigor | Observed** — §4.2, “182 evaluated tasks,” and Table 2, denominator 160. The paper supplies no account of the other 22 tasks. If they are timeouts or failures, a completed-task denominator could inflate the reported end-to-end success rate. Provide the exclusion rule and disposition of the 22 tasks, then report the all-task rate or scope the claim to completed tasks.

> **R-02 | Nit | Presentation | Observed** — Figure 3 (b), x-axis “Lamda.” Use the spelling “Lambda” from §3.1 so readers can match the plot to the parameter.

### Score calibration

- Use the target form's stated scale, anchors, and decision categories when available. Official review criteria alone may leave the numerical scale unspecified.
- For a generic overall recommendation, use Strong Accept, Accept, Weak Accept, Borderline, Weak Reject, Reject, or Strong Reject and label it a simulation. For requested generic criterion scores, use 1 (fundamental weakness), 2 (substantial weakness), 3 (mixed or adequate), 4 (strong), and 5 (exceptional). Report Unassessed for insufficient coverage.
- Base the overall recommendation on the strongest contribution and the most consequential unresolved findings. Explain which issue could change the outcome. A collection of typos carries little weight compared with a compromised central claim. Confidence reflects expertise and access to evidence separately from merit.

## 6. Improve the review before delivery

- Verify every claim about the paper against its cited location. Read relevant passages together before reporting contradictions. For claimed absences, name the material searched and what information was unavailable.
- Recalculate decision-relevant numbers where the data permit. Check rounding, percentage points versus relative change, averaging method, and denominator before flagging a discrepancy.
- Verify that every literature-based finding cites the primary-source evidence and names the affected manuscript passage. Mark comparisons based on limited access and scope the judgment accordingly.
- For each proposed remedy, check whether it would answer the stated concern and whether a smaller analysis or narrower claim would suffice. Describe personal preferences as such. Keep venue obligations and methodological necessities grounded in a source or a claim-specific reason.
- Reconcile scores, strengths, and concerns. Check that claim assessments and summary citations point to the correct issue IDs. Remove duplicated judgments and retain every location. Note any views that depend on unresolved information.
- End with the highest-leverage suggestions and the evidence needed to reconsider the recommendation. Return the report as the review deliverable.

### Complete the final coverage check

- [ ] Every available section, figure, table, equation, and claim-bearing supplement has been examined or marked as unreviewed.
- [ ] Each stated criterion has a grounded assessment or a reason it cannot be assessed.
- [ ] At least three relevant primary papers were verified and compared, or the report states the verified count, search limits, and provisional judgments.
- [ ] Central facts and cited numbers agree with their sources.
- [ ] Every major concern has an observable anchor and a feasible remedy or deciding question.
- [ ] Every confirmed minor issue and nit has a findable location.
- [ ] The recommendation names what evidence would let a reviewer raise or lower it.
