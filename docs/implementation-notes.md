# Implementation Notes

## Clay table architecture

The workflow deliberately separates source data, company-level research, job-level hiring signals and the account-prioritization layer. This avoids creating a single table with hundreds of unrelated columns and makes the data relationships easier to inspect.

## Domain-based joins

The normalized company domain is the intended join key between Company Discovery and the research tables. Hiring records may be one-to-many because a company can have multiple relevant openings. Technology and transformation research are modeled as company-level intelligence.

## Account switch and coverage

The original company sourcing workflow began with 200 records. After duplicate and missing-domain cleanup, the expected working set was 189. When the user switched Clay accounts, the new account exposed 50 rows for continued work. The portfolio output therefore focuses on the accessible 50-row subset.

The original transformation run encountered execution limits. Do not describe the earlier run as successful for every company.

## Scoring caution

The export includes Opportunity Score and Priority Level, but does not expose all score inputs or the live formula. The documented score distribution is an output snapshot. The exact scoring methodology remains to be confirmed in Clay before the score is used as an explainable sales qualification model.

## Human review gate

Before an account is treated as sales-ready:
- confirm the source and date of each signal;
- verify that the signal belongs to the correct company;
- assess whether the signal maps to an InfoCepts service;
- distinguish provider lookup success from evidence validation;
- record a clear reason for prioritization.
