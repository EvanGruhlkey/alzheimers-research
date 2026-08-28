# Alzheimer's Clinical-Trial Research

**Research question:** Across Alzheimer's clinical trials, which design choices are associated with completed, failed, terminated, positive, or inconclusive outcomes?

```mermaid
flowchart LR
    A[ClinicalTrials.gov records] --> B[Clean and normalize]
    B --> C[Trial-design features]
    B --> D[Outcome labels]
    C --> E[Comparative analysis]
    D --> E
    E --> F[Patterns, limitations, and hypotheses]
```

## Planned analysis

- Compare phase, enrollment, masking, allocation, intervention type, duration, and sponsor class.
- Separate operational outcomes such as completion or termination from efficacy outcomes.
- Measure associations without presenting observational patterns as causal conclusions.
- Publish a reproducible data pipeline, analysis notebook, and visual report.

## Status

Research framing is complete; data ingestion and analysis are next. The repository will document its dataset snapshot, inclusion criteria, missing-data treatment, and limitations as those pieces land.

## Intended outputs

1. Reproducible dataset build
2. Exploratory charts and outcome comparisons
3. Statistical model with sensitivity checks
4. Plain-language findings and limitations
