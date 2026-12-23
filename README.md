# Gaurav | Finance Technology, Risk & Data Governance

I connect banking operations, finance transformation, financial risk, data privacy, and applied analytics through reproducible, evidence-driven engineering case studies.

**[Explore my interactive portfolio →](https://gavz5.github.io/)** · [LinkedIn](https://www.linkedin.com/in/gaurav-y-181927296/) · [ORCID](https://orcid.org/0009-0008-1059-2448)

Doctoral researcher in management focused on FinTech adoption, DPDP Act and GDPR, regulatory governance and responsible AI. MBA in Finance and International Business; BA in Economics. Former banking and financial services experience.

## Featured engineering case studies

| Repository | Engineering evidence | Professional focus |
|:--|:--|:--|
| [Banking Data Quality Pipeline](https://github.com/Gavz5/banking-data-quality-pipeline) | SQLite staging and validation, cross-batch reconciliation, failure injection, concurrent ingestion and audit lineage | Banking data quality · SQL · data governance |
| [Model Risk Validation Lab](https://github.com/Gavz5/model-risk-validation-lab) | ROC-AUC, Brier, calibration, PSI, four drift scenarios and bootstrap uncertainty (10,000 synthetic stress-study observations) | Model risk · analytics · responsible AI |
| [Payment Reconciliation Engine](https://github.com/Gavz5/payment-reconciliation-engine) | Deterministic matching, duplicate controls, exception queues and audit reporting | Banking operations · finance transformation |
| [Privacy Control Auditor](https://github.com/Gavz5/privacy-control-auditor) | Evidence matrices, control coverage, weighted remediation priorities | RegTech · privacy engineering · GRC |
| [Transaction Risk Monitor](https://github.com/Gavz5/transaction-risk-monitor) | Explainable risk rules, anomaly flags and ranked review queues | Financial crime analytics · operational risk |
| [Financial Planning & Analytics](https://github.com/Gavz5/financial-planning-analytics) | Budget-to-actual variance decomposition and scenario analysis | FP&A · decision support |

**6 runnable case studies · 76 local unit tests passed (24 Dec 2026) · Published sample outputs**

The [interactive portfolio](https://gavz5.github.io/) makes the sample evidence accessible without installing Python. The original interactive demonstrations use synthetic inputs for controlled testing. Separate reproducible studies use public retail data, official budget and UPI statistics, and a public privacy framework. No confidential employer or university records; these are independent studies, not production deployments. Unit-test results are local, not a claim of production certification.

## Public-data and public-reference studies

- **[Banking data quality](https://github.com/Gavz5/banking-data-quality-pipeline/blob/main/docs/technical_review.md)** — UCI retail: 500 rows, 491 accepted and independently checked against staging; 9 quarantined; synthetic routing metadata. [Results](https://github.com/Gavz5/banking-data-quality-pipeline/blob/main/public_results.json)
- **[Payment reconciliation](https://github.com/Gavz5/payment-reconciliation-engine/blob/main/docs/technical_review.md)** — 41 public retail invoices; simulated counterpart with 3 injected faults. Exact control: 38 correct matches, no false matches in this experiment. [Results](https://github.com/Gavz5/payment-reconciliation-engine/blob/main/public_results.json)
- **[Transaction risk](https://github.com/Gavz5/transaction-risk-monitor/blob/main/docs/technical_review.md)** — 41 retail invoices; 28 illustrative reviews at £250; sensitivity compared across four thresholds; no fraud labels. [Results](https://github.com/Gavz5/transaction-risk-monitor/blob/main/public_results.json)
- **[Financial planning](https://github.com/Gavz5/financial-planning-analytics/blob/main/docs/technical_review.md)** — Union Budget FY2025–26 budget versus revised estimates; gross increases, decreases and net revision in INR crore. [Results](https://github.com/Gavz5/financial-planning-analytics/blob/main/public_results.json)
- **[Model risk](https://github.com/Gavz5/model-risk-validation-lab/blob/main/docs/technical_review.md)** — 14 historical NPCI UPI quarterly observations; 10 retrospective forecasts. Trend beat previous-quarter increment in 7 of 10 quarters; all losses and four benchmarks disclosed. [Results](https://github.com/Gavz5/model-risk-validation-lab/blob/main/public_results.json)
- **[Privacy governance](https://github.com/Gavz5/privacy-control-auditor/blob/main/docs/technical_review.md)** — NIST Privacy Framework 1.1; eight illustrative local control mappings, no implementation audit or compliance determination. [Results](https://github.com/Gavz5/privacy-control-auditor/blob/main/public_results.json)

Each repository includes a dated technical review, source attribution, reproducible code, results, explicit limitations, adverse cases and regression tests. The 76 tests passed locally; no guarantee of production readiness. Synthetic controlled experiments remain labelled separately. Public retail input comes from a 500-line UCI sample mirror; invoices and group IDs have been replaced by aliases. No actual bank statement or verified fraud classification is used.

## Engineering deep dives

- [Multi-batch banking assurance](https://github.com/Gavz5/banking-data-quality-pipeline/blob/main/docs/assurance.md): independent count and currency controls, concurrent write safety, rollback and retry evidence.
- [Model monitoring under distribution shift](https://github.com/Gavz5/model-risk-validation-lab/blob/main/docs/stress_review.md): controlled stress experiments, bootstrap intervals and explicit operational review gates.

Both studies include reproducible commands, machine-readable outputs, limitations and invitations for technical peer review.

## Research and professional focus

- Banking controls: payments, reconciliations, process automation and financial reporting
- Data governance: quality checks, audit lineage, privacy engineering and risk prioritisation
- Quantitative analytics: Python, SQL, financial modelling, risk metrics and research methodology
- FinTech research: DPDP Act, GDPR, regulatory readiness, consumer trust and responsible AI

## Collaboration

Interested in open-source collaboration and opportunities across banking transformation, finance technology, governance, risk analytics and research. Constructive technical feedback and reproducible issue reports are welcome.

[Portfolio development roadmap](https://github.com/Gavz5/Gavz5/blob/main/ROADMAP.md) · [Professional network](https://www.linkedin.com/in/gaurav-y-181927296/) · [Research record](https://orcid.org/0009-0008-1059-2448)

