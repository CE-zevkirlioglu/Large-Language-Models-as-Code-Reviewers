# Replication package

**Paper:** Large Language Models as Code Reviewers: A Systematic Review of Approaches, Evidence, and Open Challenges
**Authors:** Coşkun Emre Zevkirlioğlu, Burcu Yılmazel

This package contains the study-level data behind the review. All files are UTF-8 CSV or Markdown; `Replication_Package.xlsx` holds the same tables as one workbook.

| File | Content |
|---|---|
| 01_search_log.csv | Sources, dates, exact query strings, restrictions and record counts |
| 02_control_set.csv | Validation of the query against the 73 studies of the earlier corpus |
| 03_excluded_records.csv | Every excluded or non-retrieved record with stage, reason code and justification |
| 04_title_abstract_decisions.csv | All title and abstract decisions of the supplementary search |
| 05_included_studies.csv | The 229 included studies with identifiers, bibliographic data, tasks, evidence tiers, setting, models (version as printed), adaptation and quality class |
| 06_task_tier_matrix.csv | Study x task x evidence tier matrix behind Table 2 of the paper |
| 07_quality_scores.csv | QA1-QA9 scores with justifications for the 209 primary empirical studies |
| 08_extraction.csv | Datasets, baselines, metrics, practice outcome measures, findings with verbatim quotations, limitations |
| 09_kappa.csv | Inter-rater agreement (Cohen's kappa) on a stratified random sample |
| 10_codebook_and_criteria.md | Eligibility criteria, extraction codebook and quality checklist |
| 11_PRISMA_2020_checklist.md | Completed PRISMA 2020 checklist with the location of each item |

Exclusion codes: E1_SETTING (code review only the setting or data source), E2_OFFTOPIC (review mentioned in passing or other object), E3_NOT_LLM, E4_TYPE (not a research paper, thesis, abstract only), E5_PEER_REVIEW (scientific peer review), E6_WINDOW (outside 1 Jan 2023 to 1 Oct 2026), E7_LANGUAGE, DUP_POOL and DUP_SET (duplicates). Records prefixed WoS- come from the Web of Science search of 1 October 2026.
