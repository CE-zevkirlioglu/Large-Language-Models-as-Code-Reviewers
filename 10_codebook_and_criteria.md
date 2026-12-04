
ELIGIBILITY CRITERIA (applied at title/abstract and full-text stages)
I1 The main object of the study is LLM or transformer-based support for reviewing code changes: review comment generation; review necessity or change quality estimation; code refinement in response to review comments; LLM reviewers detecting defects, vulnerabilities, specification or issue inconsistencies in code changes; evaluation, benchmarks, metrics or datasets for LLM code review (incl. LLM-as-judge); integration of LLM reviewers in review workflows or deployments; human factors of LLM-assisted review; education settings where an LLM reviews student code or supports peer review and the tool is the object; review-adjacent tasks done for the reviewer (reviewer recommendation, comment classification, PR description for reviewers, context retrieval); secondary or vision papers specifically about LLM/AI-assisted code review.
I2 An LLM or transformer-based model is part of the approach or the object of study.
I3 Research paper in English with extractable methods and results (theses, abstracts, posters, withdrawn preprints excluded).
I4 First publicly available between 1 January 2023 and 1 October 2026.
Exclusion codes: E1_SETTING, E2_OFFTOPIC, E3_NOT_LLM, E4_TYPE, E5_PEER_REVIEW, E6_WINDOW, E7_LANGUAGE, DUP_POOL, DUP_SET (see README).
Borderline rule: the object stated in the paper's own research questions or contribution statement decides. Code review must be the purpose of the LLM use, not only the source of data. When review is one minor task among many (e.g., one of several benchmark tasks), the study is excluded as E2.
Versions: one record per study; when the published version was not retrievable, the preprint text was used and the published version is recorded.


# Data extraction and quality appraisal codebook (v5 revision)

Each study is read in FULL from its text file. Every coded value that states a fact must be supported by a short verbatim quote (max ~30 words) copied exactly from the text, with no paraphrase inside the quote. If something is not reported, code it as "not reported" — never guess. 

## A. Bibliographic
- title (exact), first_author_surname, year (as printed on the PDF / venue), venue (full name), venue_type: conference | journal | workshop | preprint | thesis | other; peer_reviewed: yes | no | unclear; doi (if printed).
- If the PDF is a preprint, note any statement that it was accepted/published at a venue.

## B. Study type (one)
- primary_empirical: reports original data (benchmark experiments, human study, survey/interviews, field deployment, mining).
- secondary: literature review/survey/mapping.
- vision_or_proposal: vision, agenda, doctoral proposal, idea paper, study design without results, experience report without systematic data.

## C. Review tasks addressed (multi-label; use these codes exactly)
- necessity_prediction (predicting whether a change needs review comments / quality estimation / accept-reject decision of a change)
- comment_generation (generating natural-language review comments)
- code_refinement (revising code in response to review comments, or generating patches from comments)
- defect_security_detection (LLM reviewer detecting defects/vulnerabilities/spec or issue inconsistencies in changes)
- review_evaluation (metrics, benchmarks, LLM-as-judge, usefulness assessment of review comments)
- data_curation (cleaning/classifying/rewriting review data)
- reviewer_recommendation
- change_understanding (PR description/summary, change intent, link previews, context retrieval for reviewers)
- workflow_integration (tool integrated into a real review workflow / platform)
- human_factors (perception, trust, accountability, cognition, adoption)
- education (course setting)
primary_focus (exactly one, as used in the paper's Table 2): comment_generation | workflow_human | defect_security | evaluation_benchmark | data_quality | code_refinement | secondary_vision

## D. Evidence (multi-label) and tiers
evidence_types: automatic_metrics | human_rating (people or LLM judge rating outputs) | controlled_experiment (participants perform review tasks under conditions) | survey | interviews | field_deployment (tool used in a real development workflow with outcome data) | repository_mining (observational data of real-world use in repositories)
tiers derived: benchmark = automatic_metrics; human = human_rating/controlled_experiment/survey/interviews; deployment = field_deployment/repository_mining of real use.

## E. Setting
setting: open_source | industrial | both | education | not_applicable (benchmark programs, synthetic tasks). company name if stated.

## F. Models and adaptation
- models: list every LLM/transformer used as the system under study, with the exact version string as printed (e.g., "GPT-4o-2024-05-13", "Llama-2-7B", "CodeT5-base", "GPT-3.5-turbo"). Also: open_weights yes/no; largest parameter count if stated.
- model_version_specified: yes (exact version/date/checkpoint for all main models) | partial (family/name only, e.g. "GPT-4", "ChatGPT") | no.
- adaptation (multi): full_fine_tuning | peft (LoRA, prefix, etc.) | zero_shot_prompting | few_shot_prompting | rag | agents_multi_agent | static_analysis_hybrid | other (specify).

## G. Data, baselines, metrics
- datasets: names and sizes (e.g., "CodeReviewer dataset (Li et al. 2022)", "Tufano et al. dataset", "SWR-Bench 1,000 PRs", proprietary company data).
- baselines: what the approach is compared with (models/tools/humans/none).
- metrics: list (BLEU-4, exact match, CodeBLEU, precision, recall, F1, human usefulness rating, resolution rate, acceptance rate, time, ...).

## H. Outcome measures for human/field evidence (only when present)
For each practice outcome (comment resolution, code change after comment, acceptance, perceived usefulness, review time, etc.) give: measure name, operational definition as stated (quote), numerator/denominator or unit of analysis, value, comparison condition (e.g., human comments, baseline tool, before/after), and quote.

## I. Key findings
Up to 3 main quantitative or qualitative findings, each with a verbatim quote and the numbers exactly as printed.

## J. Reported limitations (multi-label, from the authors' own limitations/threats/discussion; quote one)
low_precision_false_positives | narrow_context | noisy_data | metric_validity | trust_accountability | hallucination_overcorrection | privacy_cost_latency | generalizability | model_change_reproducibility | other (specify)

## K. Quality appraisal (only for primary_empirical; secondary/vision = "NA")
Score each item Y (1), P (0.5), N (0), or NA (not applicable), with a one-line justification (quote where possible):
- QA1 aims: research aim/questions clearly stated.
- QA2 context_data: setting, data/participants and their size described so the study could be understood/replicated.
- QA3 model_spec: models and versions specified (Y exact version/date/checkpoint; P family only; N not stated).
- QA4 comparison: a baseline or comparison condition exists and is fair (same data, comparable tuning/budget). NA only for purely descriptive/qualitative studies.
- QA5 sample: sample size (items, participants, raters, PRs) reported and adequate for the claims (P if small, e.g. <20 participants or <100 items for quantitative claims).
- QA6 leakage: risk of training-data contamination addressed (time-based split, post-cutoff data, private data, or explicit discussion). NA when no pre-trained model is evaluated on public data (e.g., interview studies, proprietary data only → Y).
- QA7 rating_reliability: for human or LLM-judge ratings, agreement statistic or calibration reported. NA if no ratings.
- QA8 threats: threats to validity / limitations discussed.
- QA9 artefacts: replication package, code or data publicly available (Y link given; P partial or "upon request"; N none).
quality_score = sum of item scores / number of applicable items (0–1), rounded to 2 decimals. quality_class: high (>=0.75), medium (0.50–0.74), low (<0.50).
