# Diagnostic Checks for Paper Review

Use the passes that match the claims and evidence. A missing item is reviewable when it changes the interpretation, weakens the evidence, prevents verification, or violates the target track's rules. Preserve the checked locations and the specific failure mechanism.

## Venue calibration

Use the current target's official research track, year, reviewer form, and any artifact or ethics instructions. These published examples show how criteria can be grouped.

- ICSE 2027 Research Track groups technical soundness and the completeness of evaluation under rigor. It also evaluates novelty, relevance, presentation, and the ability to verify the work. [ICSE 2027 Research Track](https://conf.researchr.org/track/icse-2027/icse-2027-research-track)
- FSE 2027 Research Papers considers originality, importance, soundness, presentation, related-work comparisons, and evaluation where applicable. [FSE 2027 Research Papers](https://conf.researchr.org/track/fse-2027/fse-2027-papers)
- ASE 2027 Research Papers evaluates significance, novelty, soundness, verifiability, and presentation. [ASE 2027 Research Papers](https://conf.researchr.org/track/ase-2027/ase-2027-research-track)
- For an empirical SE study, use the standards relevant to the actual methodology. [ACM SIGSOFT Empirical Standards](https://www2.sigsoft.org/EmpiricalStandards/docs/standards)

## Independent related-work search

1. Derive search terms from the research problem, contribution, and evaluation task. Search combinations of general problem terms with approach synonyms, established benchmark or task names, and names from relevant public citations. Inspect references and citing papers from a close match when the first search is too narrow. Omit unpublished titles, manuscript text, results, and identifying details from external queries.
2. Select at least three distinct papers by substantive overlap with the draft's core claims. Seek the closest approach, a credible competing explanation or comparison, and a study that constrains the evaluation or scope, where they exist. Count a preprint and its published version once. Prefer the authoritative version. Search snippets, surveys, and repositories can lead to primary papers. Verify the author, year, version, and contribution against the primary publication or author manuscript before counting a paper.
3. Read enough of each paper to support the specific comparison. Record where the evidence appears and which claims remain uncertain. An accessible abstract may verify the broad problem and claimed contribution. Reserve method details and numerical comparisons for what the sources actually establish, and mark inaccessible details as unverified.
4. Compare each paper with the draft using the relevant dimensions below. Tie material gaps to an issue ID and the exact draft location. Identify the smallest supported remedy, such as adding a missing distinction in Related Work, qualifying an Introduction claim, proposing a like-for-like baseline, or explaining a difference in assumptions in Limitations. When a paper is relevant context and the draft handles it adequately, say so in the comparison.

| Primary paper and source location | Overlap with the draft | Verified difference and comparability | Review implication |
| --- | --- | --- | --- |
| Authors, year, title, DOI or direct primary-source link, and relevant section, page, or result | Specific claim, problem, method, or evaluation the two papers share, with its manuscript location | Inputs and assumptions, mechanism or study design, evaluation setting, and limits relevant to the claim | Manuscript location and suggested change or sufficient existing distinction. Link decision-relevant gaps to issue IDs. |

Recommend a head-to-head experiment only when it would test a meaningful claim and a fair comparison is feasible. Check task, input access, dataset, metric, and effort comparability. If an essential baseline is infeasible, identify the missing capability or resource and ask for a justified exclusion, an appropriately qualified comparison, or a narrower claim. Separate factual contradictions with prior work from unverified overlap and from optional improvements.

## Contribution, relevance, and novelty

- Identify the target reader, decisions the work can inform, realistic use conditions, and conditions under which the result has practical value. Check that the motivating example exposes the stated problem and that the proposed mechanism handles it.
- Compare the strongest contribution to the closest verified work along problem, inputs and assumptions, mechanism, outputs, evaluation setting, and resulting insight. For a named missing comparison, explain the overlap and how it bears on a claim. Look beyond wording and acronyms.
- Test the right kind of novelty. A new finding, dataset, replication, operational context, or counterexample can be the contribution. Check what prior knowledge it changes and what evidence supports the advance.
- Quantify significance where the data permit. Interpret absolute effects, variation, cost, and practical trade-offs. Check whether a small gain shifts an actual decision or depends on an unusual condition.

## Technical soundness

- Reconcile problem definition, types and units, assumptions, inputs, outputs, and success/failure conditions. Walk through a representative case and a boundary case using the paper's own definitions.
- Check proof obligations and quantifiers, ambiguous assumptions, exceptional paths, termination, and complexity parameters where claimed. Distinguish formal guarantees from empirical observations.
- Check correspondence between conceptual method, pseudocode, implementation description, and evaluated configuration. Flag information assumed available at inference or deployment that actually comes from labels or manual intervention.
- Ask whether claimed design elements are necessary to explain the result. A targeted ablation or a well-matched simpler comparison may isolate the key mechanism. Name the alternative explanation it would test.

## Empirical design and measurement

### Units, sampling, and leakage

- Record the target population, selection frame, units of observation and inference, inclusion/exclusion rules, time period, and counts at each stage. Check for survivors-only analyses, omitted failures and timeouts, and cohort differences behind aggregate results.
- Check duplicate or near-duplicate samples, shared repositories or participants, temporal overlap, and preprocessing or tuning performed across train/test boundaries. Inspect split units for dependent observations and grouping. For pretrained models, consider plausible contamination based on dataset dates and provenance. Mark unverified leakage as a risk or question.
- Inspect labels, adjudication rules, annotator instructions, disagreement, and measurement error. Check that the operational measure matches the named construct and that proxies support the claimed inference.

### Comparators and controls

- Verify baseline relevance and versions. Check that comparisons use comparable inputs, splits, budgets, tuning effort, and success definitions, with exceptions identified and justified. Check the strongest comparable and simplest credible alternatives.
- For manual, heuristic, and learned methods, check availability of data, human assistance, tool access, retries, compute, and stopping conditions. Count crashes, abstentions, and unsupported inputs consistently or report them explicitly.
- Where selection or allocation is observational, identify confounding, temporal ordering, and plausible alternative mechanisms. Acknowledge what design or sensitivity check could distinguish them. Match causal wording to the identification strategy.

### Analysis and interpretation

- Verify metric definitions, direction, denominator, aggregation level, unit, uncertainty, and treatment of missing data. Recalculate counts, rates, deltas, and weighted versus unweighted averages where inputs are available.
- When inferential statistics are used, check whether the estimator and test fit the design, including pairing, nesting, repeated measures, distributional assumptions, multiplicity, effect sizes, and uncertainty. Distinguish statistical significance from practical importance.
- Check sample or run adequacy relative to the claim, plus run-to-run variation, seeds or randomness control as relevant, subgroup or per-project variability, and sensitivity to choices that could change the result.
- Inspect failure cases. Look for concentrated failures, trade-offs, misleading averages, and examples selected in ways that hide known limits. Ask for the smallest analysis needed to qualify the finding.
- Trace threats through construct, internal, statistical conclusion, and external validity. For a consequential threat, state the affected claim, mechanism, likely direction where knowable, available mitigation, and residual boundary.

## Adapt to the contribution

| Contribution type | Checks to emphasize |
| --- | --- |
| Technique or systems | Task definition, usable assumptions, versions, relevant comparators, evaluation parity, cost, scalability, failure modes, and an ablation or discriminating comparison where it bears on mechanism claims |
| Empirical or observational study | Sampling frame, unit of inference, measurement validity, dependence, confounding, missing data, uncertainty, replication, and generalization |
| Qualitative or mixed methods | Recruitment and context, sampling rationale, coding and interpretation process, reflexivity or positionality where relevant, negative cases, data-to-theme traceability, and how evidence types are integrated. Follow the stated methodology when judging reliability procedures. |
| Controlled or human-subject study | Recruitment, allocation, task order and carryover, outcome construction, attrition, participant burden, context, consent or review as applicable, and anonymity |
| Theory or formal methods | Definitions, scope, tractability or complexity assumptions, correctness of arguments, representative counterexamples, and whether the stated contributions follow from the results |
| Dataset or benchmark | Provenance, licensing and consent, deduplication, coverage and representativeness, split leakage, labeling reliability, documented exclusions, metric validity, reproducible generation, and versioning |
| Replication or experience report | Fidelity or documented departures, context, rationale and selection of comparisons, implications of agreements and disagreements, and transferability of lessons |
| Tool or demo | Workflow, supported tasks and failure paths, availability, installation and working example, user burden, and evidence for usability or effectiveness claims actually made |
| LLM-based work | Model identifiers and access dates where relevant, prompts and examples, generation settings, sampling and retries, test contamination, judge calibration, human validation where needed, variance, and comparable cost or token/time budgets |
| Systematic review or mapping study | Search sources and dates, reproducible queries, eligibility criteria, duplicate handling, screening and coding decisions, quality appraisal, synthesis, and coverage bias |

## Artifact, research ethics, and compliance

- Trace at least the principal result to the documented data, configuration, script or analysis, and expected outputs. Check version pins, dependencies, seeds, licenses, and instructions. Record whether evidence was inspected, rerun, restricted, or unavailable.
- If data cannot be shared, assess the restriction, the materials that can be shared, and the independent verification the paper supports. Apply the actual artifact expectations of the track.
- Check ethics review or exemption, informed consent, data rights, sensitive attributes, and applicable disclosures where the research or venue calls for them. State concrete evidence and implications. Refer an unresolved concern to the relevant requirement and avoid speculation about intent.
- Check declared submission rules when the venue is known, including scope, anonymity, policy disclosures, and page and supplement rules. Inspect PDF metadata and links where available and relevant.

## Section-by-section sweep

| Location | Look for |
| --- | --- |
| Title and abstract | Claim strength and scope, undefined acronym, inconsistent number or unit, unstated comparator, and a result that answers the stated problem |
| Introduction and background | Audience and motivating example, missing definitions, contribution boundaries, and alignment between the problem, difficulty, method, and evaluation |
| Method and algorithms | Missing input, exception, parameter rationale, domain or default, overloaded symbol, ambiguous step, or mismatch among prose, diagram, and algorithm |
| Evaluation and results | RQ-to-result links, claim-to-cell accuracy, exclusion counts, sanity-check arithmetic, training/evaluation separation, inconsistent captions, and whether the paper explains failures and variation |
| Discussion and conclusion | New uncited claims, trend-to-causal leaps, overstated generality, practical interpretation, limitations, and consistency with results |
| Related work and references | Verified closest comparisons, accurate characterizations, citation-to-claim alignment, mistaken metadata, citation order where relevant, and missing links |
| Visuals, tables, and appendices | Readability in final layout, legible labels, axes and units, legend consistency, colors, ordering and scales, table totals, rounding, footnotes, error-bar meaning, and statements the body relies on |
| Prose and symbols | Broken references, undefined variables and acronyms, ambiguous antecedents, imprecise terms, inconsistently named baselines, factual ambiguity introduced by grammar, typos, spacing, and formatting |
