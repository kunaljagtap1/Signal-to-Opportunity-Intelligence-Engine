# Architecture and Data Model

## Logical architecture

~~~mermaid
flowchart TB
 subgraph DISCOVERY["Account discovery"]
  A["Find Companies"] --> B["Raw Company Table"]
  B --> C["Company Discovery"]
  C --> D["Clean names / normalize domain / deduplicate"]
 end
 subgraph SIGNALS["Signal research tables"]
  D --> E["Hiring Signals"]
  D --> F["Technology Intelligence"]
  D --> G["Transformation Signals"]
 end
 subgraph DECISION["Opportunity decision layer"]
  E --> H["Opportunity Intelligence"]
  F --> H
  G --> H
  H --> I["Domain-based lookup matching"]
  I --> J["Opportunity Score"]
  J --> K["Priority Level"]
 end
 K --> L["Sales-ready review"]
~~~

## Table responsibilities

| Table | Grain | Purpose |
|---|---|---|
| Raw Company Table | One row per sourced company | Preserve original source |
| Company Discovery | One row per cleaned company | Canonical company master |
| Hiring Signals | One row per job opening | Capture role-level hiring evidence |
| Technology Intelligence | Company-level research | Capture technology footprint clues |
| Transformation Signals | Company-level research | Capture transformation initiatives |
| Opportunity Intelligence | One row per company | Join signals and prioritize accounts |

## Matching strategy

Normalized company domain is the common company key. Hiring uses Company Domain; technology and transformation tables use their domain field. Matching should be checked for missing, stale or mismatched domains.

A one-to-many hiring relationship is expected: one company may have multiple job openings. Technology and transformation research are company-level outputs in this implementation.

## Entity relationship model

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

## Signal-to-service hypotheses

| Signal theme | Potential service conversation |
|---|---|
| Cloud migration / modernization | Data modernization, cloud and platform engineering |
| Data platform modernization | Data engineering, data architecture, platform modernization |
| Analytics transformation | Business analytics, BI modernization |
| AI / ML adoption | AI strategy, ML engineering and deployment |
| Data / analytics operations | Managed data operations, governance and reliability |

These are hypotheses for account research, not proof that a company needs a service.
