# Signal-to-Opportunity Intelligence Engine

> A multi-table, no-code GTM intelligence workflow built in Clay to connect enterprise account research with hiring, technology and business-transformation signals for potential data and AI services opportunities.

## Executive overview

This project explores how a data and AI services provider could prioritize large U.S. retail and consumer-goods accounts by combining firmographic fit with public business signals. The workflow was designed around a practical question:

**Which enterprise accounts show observable change signals that may create a relevant conversation around data modernization, data engineering, analytics or AI?**

The project is a portfolio prototype, not an internal InfoCepts system. Any business challenges or service needs are hypotheses to validate, not claims about a company's actual pain.

## Business context and hypothesis

Large retail and consumer-goods organizations operate complex data environments across stores, digital commerce, supply chains, customer analytics and enterprise operations. Hiring for data roles, visible technology footprints and public transformation initiatives can provide useful research starting points.

The engine maps those signals to potential service themes:
- Data and AI strategy
- Data modernization and cloud migration
- Data engineering and platform modernization
- AI / machine learning
- Business analytics and BI
- Data and analytics operations

A technology mention alone is not buying intent. A signal should be reviewed for source quality, recency, business relevance and service fit before outreach.

## Target account profile

| Attribute | Scope |
|---|---|
| Geography | United States |
| Industry | Retail & Consumer Goods |
| Employee bands | 1,001–5,000; 5,001–10,000; 10,001+ |
| Initial company dataset | 200 |
| Cleaned company dataset before account switch | 189 expected after duplicate and missing-domain exclusions |
| Accessible subset in the new Clay account | 50 |
| Final Opportunity Intelligence export reviewed | 50 |

The 50-row export is the dataset used for the current output summary. It should not be presented as a completed analysis of all 189 companies.

## System architecture

~~~mermaid
flowchart TD
 A["Clay company discovery: 200 accounts"] --> B["Raw company table"]
 B --> C["Company Discovery: clean names and normalize domains"]
 C --> D["Deduplication and domain quality checks"]
 D --> E["Hiring Signals table"]
 D --> F["Technology Intelligence table"]
 D --> G["Transformation Signals table"]
 E --> H["Opportunity Intelligence"]
 F --> H
 G --> H
 H --> I["Lookup matching by normalized domain"]
 I --> J["Opportunity score and priority"]
 J --> K["Sales-ready review view"]
~~~

## GTM workflow

### 1. Enterprise account discovery
Companies were sourced in Clay using U.S. geography, Retail & Consumer Goods and enterprise employee-size bands.

### 2. Data preparation
The raw source table was retained separately. Company names were cleaned and website domains normalized. Duplicate-domain groups were reviewed and redundant rows removed. Records without a usable domain were excluded from the working set.

### 3. Hiring signal research
A separate table was used for job-opening research. Relevant role families included data engineering, analytics engineering, AI/ML engineering, cloud engineering, data architecture and data/analytics leadership.

### 4. Technology intelligence
A separate table captured AI-assisted research into public technology footprint signals. Examples returned in the research included cloud and data platform references. These results are research leads and should be validated before use in an account brief.

### 5. Transformation signal research
A separate table captured AI-assisted research into public data transformation initiatives, such as cloud modernization, data platform modernization, analytics transformation and AI/ML adoption. The original-account run encountered execution limits; in the new account, the 50 accessible records were populated.

### 6. Opportunity Intelligence
The central table brought company records together with multi-row lookups to the Hiring Signals, Technology Intelligence and Transformation Signals tables. The common matching key was the normalized company domain.

A lookup match means a related record was returned. It does not independently prove that the underlying research is accurate or commercially meaningful.

### 7. Scoring and prioritization
The exported 50-row view contained Opportunity Score and Priority level. The observed output was:

| Metric | Result |
|---|---:|
| Accounts in exported view | 50 |
| High priority | 7 |
| Low priority | 43 |
| Medium priority | 0 |
| Score 80 | 7 |
| Score 55 | 43 |

The seven High-priority accounts in this export were Claire's, Total Wine & More, Signet Jewelers, Ahold Delhaize USA, B&H Photo Video, RaceTrac and Harris Teeter. Each had a score of 80. The other 43 records had a score of 55 and Low priority.

**Important:** This describes the exported output, not a validated prediction of purchase intent. The CSV does not include the full underlying research text or an auditable breakdown of each score component. Therefore the exact score formula and evidence-to-score mapping should be documented from the live Clay formula before treating the score as a fully explainable 100-point model.

## Data model

The project uses separate tables rather than one oversized spreadsheet:

| Table | Role | Join key |
|---|---|---|
| Raw Company Table | Preserved source data | Source record |
| Company Discovery | Clean company master | Normalized Domain |
| New Job Openings / Hiring Signals | One row per matching job opening | Company Domain |
| Technology Intelligence | Company-level technology research | Domain / Normalized Domain |
| Transformation Signals | Company-level transformation research | Domain / Normalized Domain |
| Opportunity Intelligence | Central account and scoring view | Normalized Domain |

~~~mermaid
erDiagram
 COMPANY ||--o{ HIRING_SIGNAL : has
 COMPANY ||--o| TECHNOLOGY_PROFILE : researched_for
 COMPANY ||--o| TRANSFORMATION_SIGNAL : researched_for
 COMPANY ||--o| OPPORTUNITY : prioritized_as
 COMPANY {
   string company_name
   string normalized_domain
   string industry
   string employee_band
   string country
 }
 HIRING_SIGNAL {
   string job_title
   string location
   string posted_at
   string job_url
 }
 TECHNOLOGY_PROFILE {
   string technology_name
   string technology_category
   string confidence
   string reasoning
 }
 TRANSFORMATION_SIGNAL {
   string initiative_summary
   string signal_category
   string research_status
 }
 OPPORTUNITY {
   number opportunity_score
   string priority_level
 }
~~~

## Tools

- **Clay:** company sourcing, enrichment, AI-assisted research, table lookups, formulas and views.
- **Mermaid:** architecture documentation.
- **GitHub:** versioned portfolio case study.
- **Canva / LinkedIn:** project communication assets.

## Limitations and validation notes

1. The original company list contained 200 records. After duplicate and missing-domain cleanup, the expected working set was 189.
2. A Clay account change restricted access to 50 rows in the new account. The exported Opportunity Intelligence output contains 50 records, not all 189.
3. The transformation research run in the original account hit execution limits on some rows. Do not describe that run as fully successful across 189 companies.
4. The new-account 50-row Transformation Signals table was populated, but the exported Opportunity Intelligence CSV shows lookup status rather than the underlying research text.
5. The CSV contains a Technology Intelligence lookup column with 28 one-record matches and 22 no-record results. A second technology lookup/status column shows one record returned for all 50; these are separate fields in the export and should not be conflated.
6. Hiring lookups returned no matching records for 42 accounts, one record for 3, two records for 4 and three records for 1. A zero lookup means no matching record was found in the linked hiring table; it does not prove the company is not hiring.
7. The exported file does not contain the full evidence text or score-component breakdown. The score should be treated as a preliminary prioritization output until the live Clay formula and research evidence are documented.
8. No outreach campaign, meetings, pipeline or revenue outcomes were measured.

## What makes this a GTM Engineering project?

- Multi-table architecture with a shared company-domain key.
- Separation of source, enrichment and decision layers.
- One-to-many handling for job-opening records.
- AI-assisted research organized into dedicated intelligence tables.
- Cross-table lookup orchestration in Clay.
- Account prioritization from multiple signal families.
- Explicit handling of data coverage, research uncertainty and execution limits.

## Future improvements

1. Store source URLs, publication dates and evidence excerpts for every research signal.
2. Add a confidence and freshness policy before signals contribute to scoring.
3. Verify the live Opportunity Score formula and publish the exact component weights.
4. Create a service-relevance mapping with evidence-based rationale.
5. Add a Buying Committee table and account briefs after the core evidence model is reliable.
6. Add a final review workflow that requires human validation before outreach.

## Repository guide

- [Architecture and table design](docs/architecture-and-data-model.md)
- [Scoring and validation notes](docs/scoring-and-validation.md)
- [Implementation notes](docs/implementation-notes.md)
- [Portfolio presentation notes](docs/portfolio-presentation.md)
- [Screenshots guide](assets/screenshots/README.md)
- [Canva carousel content](marketing/canva-carousel.md)
- [LinkedIn announcement draft](marketing/linkedin-announcement.md)

---

**Project:** GTM Engineering Portfolio — Project 04
