# Quantameridian Portfolio

Analytics engineering, operational data quality, Power BI semantic modelling,
and decision-support architecture.

This profile is a public portfolio of synthetic, non-client projects. The repos
are designed to show how reporting work becomes more reliable when source data,
quality checks, transformation logic, KPI definitions, semantic models, and
review routines are treated as one system.

## Recommended Review Path

1. [Decision Support Architecture Playbook](https://github.com/quantameridian/decision-support-architecture-playbook) - start here for the operating model and source-to-decision framing.
2. [Operational Data Quality Engine](https://github.com/quantameridian/operational-data-quality-engine) - review source-data checks, exception handling, and reporting-readiness scoring.
3. [Analytics Engineering Service Mart](https://github.com/quantameridian/analytics-engineering-service-mart) - review dbt modelling, tests, lineage, and management-facing metrics.
4. [Power BI KPI Semantic Model](https://github.com/quantameridian/powerbi-kpi-semantic-model) - review KPI definitions, DAX catalogue, model contract, and Power BI build boundaries.

## Portfolio Map

```mermaid
flowchart LR
    A["Decision-support architecture"] --> B["Operational data quality checks"]
    B --> C["dbt service performance mart"]
    C --> D["Power BI KPI semantic model"]
    D --> E["Management review and action loop"]
    E --> A
```

## What Each Repository Demonstrates

| Repository | Primary evidence | Reviewer signal |
| --- | --- | --- |
| [decision-support-architecture-playbook](https://github.com/quantameridian/decision-support-architecture-playbook) | Architecture docs, templates, Mermaid diagrams, validation script | Turns messy reporting symptoms into a controlled operating model |
| [operational-data-quality-engine](https://github.com/quantameridian/operational-data-quality-engine) | Python package, rules, tests, generated exception register, security checks | Converts tracker issues into reproducible data-quality evidence |
| [analytics-engineering-service-mart](https://github.com/quantameridian/analytics-engineering-service-mart) | dbt models, 101 tests, generated docs, mart preview, dependency audit | Builds tested source-to-mart analytics logic |
| [powerbi-kpi-semantic-model](https://github.com/quantameridian/powerbi-kpi-semantic-model) | KPI dictionary, DAX catalogue, model contract, validator, hard-stop rubric | Shows semantic-model and KPI governance thinking before visuals |

## Skills Demonstrated

| Skill area | Evidence |
| --- | --- |
| Analytics engineering | dbt staging/intermediate/mart structure, tests, model grain, metric definitions |
| Data quality engineering | Python validation rules, exception register, severity logic, reporting-readiness score |
| Business intelligence | KPI dictionary, DAX measure catalogue, semantic-model contract, report navigation plan |
| Decision support | Source-to-output maps, operating model, review routines, escalation and handover design |
| Engineering hygiene | CI, CodeQL, OpenSSF Scorecard, dependency audit, security posture docs, synthetic data boundaries |

## Review Boundaries

- All data is synthetic and non-client.
- These repos do not claim delivery for any real employer or client.
- The Power BI repo is not yet a finished PBIP/TMDL/PBIX implementation.
- The architecture playbook is documentation evidence, not a production platform.
- Public security posture is documented in each repo, but no public repo should be considered unhackable.

## Current Priority Gaps

1. Build the real Power BI PBIP/TMDL artifact from the synthetic model plan.
2. Add a profile bio, pinned repositories, and any public portfolio website link in GitHub profile settings.
3. Enable branch protection or repository rulesets on `main` for each project.
4. Add rendered diagram/report screenshots only after they are generated from committed source artifacts.
