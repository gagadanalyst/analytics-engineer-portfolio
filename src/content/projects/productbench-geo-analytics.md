---
title: ProductBench — Product Research & GEO Analytics
description: An independent product comparison platform and exploratory benchmark examining how product analytics platforms appear in AI-generated answers.
status: supporting
technologies:
  - Astro
  - JavaScript
  - Python
  - DuckDB
  - JSONL
  - GA4
  - Tavily
  - GitHub Actions
  - Groq
  - Cloudflare Workers AI
  - Cohere
showOnHome: false
sortOrder: 2
repositoryUrl: https://github.com/gagadanalyst/geo-to-product-journey-analytics
dashboardUrl: https://gagadanalyst.github.io/geo-to-product-journey-analytics/
---

## Project objective

ProductBench combines an independent product comparison experience with an exploratory Generative Engine Optimization (GEO) benchmark. The comparison helps evaluate PostHog, Amplitude, Mixpanel and Pendo against a consistent capability framework. The benchmark investigates how those platforms appear in a fixed set of AI-generated responses, comparing baseline answers with answers supplied with search context.

The broader question is whether AI-driven product discovery can be examined separately from conventional website traffic—not whether a small prompt sample can estimate total AI search visibility.

## Product comparison

- Compares **PostHog, Amplitude, Mixpanel and Pendo** across **15 capabilities and 60 evidence-backed assessments**.
- Uses traceable vendor documentation and explicit Full, Partial, None and Unknown classifications rather than an opaque composite score.
- Separates inbound and outbound integration direction where that distinction changes what a platform supports.
- Publishes methodology and source references so a reader can inspect how each assessment was reached.

[Open ProductBench](https://gagadanalyst.github.io/geo-to-product-journey-analytics/) · [Methodology](https://gagadanalyst.github.io/geo-to-product-journey-analytics/methodology/)

## GEO benchmark

The benchmark uses 11 versioned prompts, three model providers and two response conditions:

- **Baseline:** the model receives the prompt without retrieved search context.
- **Search-assisted:** prompt-specific Tavily search results are appended as external context.

Two one-repetition runs collected 33 successful responses per condition on 5 December 2026. Raw responses are retained as JSONL, processed with Python and analysed in DuckDB before summary data is published to the GEO benchmark page.

### Selected observations

| Vendor | Baseline responses mentioning vendor | Search-assisted responses mentioning vendor |
|---|---:|---:|
| PostHog | 26/33 (78.8%) | 31/33 (93.9%) |
| Amplitude | 33/33 (100%) | 33/33 (100%) |
| Mixpanel | 33/33 (100%) | 33/33 (100%) |
| Pendo | 27/33 (81.8%) | 31/33 (93.9%) |

These are descriptive results from one repetition per condition. They are not statistical or causal evidence that search improves real-world visibility. Only two prompts were unbranded, leaving six responses per vendor-condition subgroup. The candidate capability-claim extraction is heuristic; its status-concordance rate is not a factual-accuracy score. Retrieved sources and response URLs were not independently fact-checked.

[Explore the GEO benchmark](https://gagadanalyst.github.io/geo-to-product-journey-analytics/geo-benchmark/) · [Detailed findings and limitations](https://github.com/gagadanalyst/geo-to-product-journey-analytics/blob/main/docs/GEO_FINDINGS.md)

## Analytics engineering and measurement

- Stores raw model responses as append-only JSONL observations and processes them with Python.
- Uses DuckDB for repeatable analysis and publishes compact dashboard snapshots for the Astro site.
- Keeps prompt-level GEO observations separate from GA4 website visitor behaviour; the two streams are not joined or treated as evidence of attribution.
- Implements GA4 event instrumentation and a separate reporting workflow. The current GA4 snapshot reports zero users and sessions for 7 November–4 December 2026, so it does not yet support meaningful engagement conclusions.

## Review the implementation

- [ProductBench comparison experience](https://gagadanalyst.github.io/geo-to-product-journey-analytics/)
- [GEO benchmark dashboard](https://gagadanalyst.github.io/geo-to-product-journey-analytics/geo-benchmark/)
- [Product and benchmark methodology](https://gagadanalyst.github.io/geo-to-product-journey-analytics/methodology/)
- [Source repository, architecture and runbook](https://github.com/gagadanalyst/geo-to-product-journey-analytics)

## Interpretation and limitations

The product assessments reflect the cited vendor evidence and the documented assessment framework; they are not a universal ranking of platform quality. GEO results describe the sampled prompts, providers, models and run conditions only. A mention is not proof of a recommendation, accurate representation, citation quality or user exposure. The benchmark does not establish causal impact on real-world discovery, website visits or conversions. GA4 visitor data remains a separate measurement stream.
