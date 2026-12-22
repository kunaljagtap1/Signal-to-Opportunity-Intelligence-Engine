# Scoring and Validation Notes

## Exported output summary

The Opportunity Intelligence export reviewed for this portfolio contains 50 company rows.

| Priority | Count |
|---|---:|
| High | 7 |
| Low | 43 |
| Medium | 0 |

| Opportunity Score | Count |
|---|---:|
| 80 | 7 |
| 55 | 43 |

The seven High-priority rows were Claire's, Total Wine & More, Signet Jewelers, Ahold Delhaize USA, B&H Photo Video, RaceTrac and Harris Teeter.

## What the export confirms

- All 50 rows have a Transformation Match Status of Record Found.
- The Technology Intelligence Lookup (2) field reports one record returned for all 50 rows.
- The separate Technology Intelligence Lookup field reports one record returned for 28 rows and zero records for 22 rows.
- Hiring Signals Lookup reports zero records for 42 accounts, one record for 3, two records for 4 and three records for 1.
- One company row is missing City and State / Province; all 50 have Country, company name, normalized domain and LinkedIn company URL.

## What the export does not confirm

The export contains lookup status strings, not the full research text, source URLs or individual score-component values. It therefore does not establish the evidence behind each score or the exact formula.

Do not claim a validated 100-point scoring model or specific signal weighting until the live Clay formula and its component columns are inspected and documented.

## Recommended validation before sales use

1. Open each matched transformation and technology record and inspect the actual research content.
2. Check source URLs, publication dates and whether the signal is company-specific.
3. Distinguish a provider lookup match from a verified signal.
4. Verify the Opportunity Score formula and map each term to a visible input.
5. Require human review of service relevance before adding an account to outreach.

## Interpretation boundaries

A hiring lookup with zero returned records means no matching record was found in the linked table. It does not prove that the company has no open jobs. Technology presence alone is not buying intent. AI-generated research should be treated as a lead for validation, not as confirmed fact.
