# Signal-to-Opportunity Intelligence Engine

A multi-table Clay workflow for researching large U.S. retail and consumer-goods accounts and organizing possible data and AI services opportunities.

The workflow combines company information with three research areas: hiring activity, technology footprint and public transformation initiatives. It then brings those records together in an Opportunity Intelligence table for review.

This is a portfolio prototype. It is not an internal InfoCepts system, and the research signals should be treated as hypotheses to validate—not as proof that a company is buying services.

## The question behind the project

For a large enterprise account, a company name and employee count are not enough to start a useful sales conversation.

I wanted to see whether public signals could help answer a more specific question:

**Is there a recent, observable change at this company that could make a conversation about data engineering, analytics, cloud modernization or AI more relevant?**

A signal can suggest a research direction. It cannot establish a company's needs on its own.

## Target account profile and coverage

| Attribute | Scope |
|---|---|
| Geography | United States |
| Industry | Retail and Consumer Goods |
| Employee bands | 1,001–5,000; 5,001–10,000; 10,001+ |
| Initial company list | 200 |
| Expected working set after cleanup | 189 |
| Rows accessible after switching Clay accounts | 50 |
| Opportunity Intelligence export reviewed | 50 |

The 50-row export is the basis for the results below. It should not be described as a completed analysis of all 189 expected working records.

## Workflow overview

```mermaid
flowchart TD
    A["Clay: discover 200 companies"] --> B["Preserve raw company table"]
    B --> C["Clean names and normalize domains"]
    C --> D["Deduplicate and check domain quality"]
    D --> E["Hiring Signals table"]
    D --> F["Technology Intelligence table"]
    D --> G["Transformation Signals table"]
    E --> H["Opportunity Intelligence"]
    F --> H
    G --> H
    H --> I["Match records by normalized domain"]
    I --> J["Opportunity score and priority"]
    J --> K["Review accounts and validate evidence"]
```

## How the workflow is organized

### 1. Discover and prepare accounts

I sourced 200 U.S. retail and consumer-goods companies in the selected enterprise employee bands. The raw table was kept as a source snapshot.

In the working table, company names were cleaned, domains normalized, duplicate groups reviewed and records without a usable domain excluded. The expected cleaned set was 189 companies.

### 2. Research hiring signals

A separate table was used for job-opening research. The role families included data engineering, analytics engineering, AI/ML engineering, cloud engineering, data architecture and data/analytics leadership.

The hiring table is job-level: one company can be associated with more than one matching opening.

### 3. Research technology footprint

A dedicated table captured AI-assisted research into public technology references, including cloud and data-platform signals.

These results are starting points for account research. A technology mention does not show that a company is replacing a platform or planning a new project.

### 4. Research transformation activity

Another table captured public references to initiatives such as cloud modernization, data-platform modernization, analytics transformation and AI/ML adoption.

The first transformation research run encountered execution limits. After the Clay account switch, 50 accessible records were populated in the new account. The project should not be described as having completed this research for all 189 companies.

### 5. Bring the research together

The Opportunity Intelligence table connects the company record to Hiring Signals, Technology Intelligence and Transformation Signals using the normalized company domain.

A lookup match means a related record was returned. It does not confirm that the research is accurate, current or commercially meaningful.

### 6. Review the exported opportunity view

The 50-row Opportunity Intelligence export contained the following priority distribution:

| Metric | Count |
|---|---:|
| Accounts in export | 50 |
| High priority | 7 |
| Medium priority | 0 |
| Low priority | 43 |

The seven High-priority accounts in that export were Claire's, Total Wine & More, Signet Jewelers, Ahold Delhaize USA, B&H Photo Video, RaceTrac and Harris Teeter. Each had an Opportunity Score of 80. The remaining 43 rows had a score of 55 and Low priority.

These are observed export values, not measured conversion outcomes.

## Data model

The workflow uses separate tables so that company records, job openings and company-level research are not mixed into one oversized table.

| Table | What one row represents | Purpose |
|---|---|---|
| Raw Company Table | One sourced company | Preserve original data |
| Company Discovery | One cleaned company | Main company record |
| Hiring Signals | One job opening | Capture role-level hiring evidence |
| Technology Intelligence | Company-level research | Capture technology references |
| Transformation Signals | Company-level research | Capture transformation initiatives |
| Opportunity Intelligence | One company | Bring signals together for review |

The normalized company domain is the common matching key. Hiring is a one-to-many relationship; technology and transformation research are modeled at company level.

More detail: [Architecture and data model](docs/architecture-and-data-model.md).

## What the exported data tells us—and what it does not

The export contains lookup statuses and priority values, but it does not include the full research text, source URLs or score-component values.

A few details matter when reading it:

- All 50 rows showed a Transformation Match Status of Record Found.
- The separate Technology Intelligence lookup fields did not show identical coverage: one reported a match for 28 rows, while another lookup/status field reported one returned record for all 50.
- Hiring Signals lookup returned no records for 42 accounts, one for 3, two for 4 and three for 1.
- One company row was missing City and State / Province; all 50 had a company name, normalized domain, country and LinkedIn company URL.

Because the export does not expose the underlying evidence or live formula, the exact score calculation cannot be independently audited from the exported file. The score should be treated as a preliminary prioritization output until the formula and its inputs are documented from Clay.

See [Scoring and validation notes](docs/scoring-and-validation.md).

## Tools used

| Tool | Role in the workflow |
|---|---|
| Clay | Company sourcing, enrichment, AI-assisted research, table lookups, formulas and views |
| Mermaid | Architecture and data-model diagrams |
| GitHub | Project documentation and version history |
| Canva / LinkedIn | Portfolio communication |

## What this project demonstrates

- Separating source data, research tables and account decisions.
- Using a normalized company domain to connect records across tables.
- Handling multiple job-opening records for one company.
- Combining several research areas into one account review.
- Distinguishing provider lookup results from verified evidence.
- Documenting coverage limits and execution issues instead of hiding them.

## Limitations

- The current opportunity export covers 50 rows, not the full expected 189-company working set.
- The initial transformation research run encountered execution limits.
- Lookup status does not expose or validate the full research evidence.
- The export does not provide the score-component breakdown or enough information to reproduce the exact score formula.
- Hiring lookup misses do not prove that a company has no relevant openings.
- Technology presence and transformation references do not prove buying intent.
- No outreach, meetings, pipeline or revenue outcomes were measured.

## Next improvements

1. Store a source URL, publication date and short evidence excerpt for every signal.
2. Add a freshness and evidence-quality check before a signal contributes to priority.
3. Verify the live Opportunity Score formula and document each component.
4. Add a clear mapping from validated signals to possible service conversations.
5. Require a human review before an account is treated as ready for outreach.
6. Extend coverage only after confirming access, execution limits and enrichment cost.

## Repository guide

- [Architecture and data model](docs/architecture-and-data-model.md)
- [Implementation notes](docs/implementation-notes.md)
- [Scoring and validation notes](docs/scoring-and-validation.md)
- [Portfolio walkthrough notes](docs/portfolio-presentation.md)
- [Screenshot capture guidance](assets/screenshots/README.md)
- [Canva carousel content](marketing/canva-carousel.md)
- [LinkedIn announcement draft](marketing/linkedin-announcement.md)

---

**Project 04 · GTM Engineering Portfolio**
