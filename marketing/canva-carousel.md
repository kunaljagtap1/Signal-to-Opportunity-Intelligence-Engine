# Canva Carousel — Signal-to-Opportunity Intelligence Engine

## Slide 1 — Cover
**Signal-to-Opportunity Intelligence Engine**
Turning enterprise account research into evidence-led GTM opportunities.

## Slide 2 — The GTM problem
A company list tells a team who an account is. It often does not explain why the account deserves attention now.
Enterprise prospecting needs context: hiring, technology footprint and transformation activity.

## Slide 3 — The target
A focused U.S. Retail & Consumer Goods account universe.
- Enterprise employee bands: 1,001+
- Initial sourced list: 200 companies
- Cleaned working set: 189 expected after data-quality exclusions
- Accessible execution subset after account switch: 50 companies

## Slide 4 — The architecture
Separate tables for:
- Company Discovery
- Hiring Signals
- Technology Intelligence
- Transformation Signals
- Opportunity Intelligence

Normalized company domain connects the account and signal layers.

## Slide 5 — The signal model
**Hiring:** relevant data, analytics, cloud and AI roles.
**Technology:** public technology-footprint clues.
**Transformation:** public modernization, analytics and AI initiatives.

Signals are research leads, not proof of buying intent.

## Slide 6 — The output
The exported 50-account view showed:
- 7 High priority
- 43 Low priority
- 0 Medium priority

Seven accounts scored 80; 43 scored 55.

## Slide 7 — Engineering decisions
- Multi-table architecture instead of one oversized sheet.
- Domain-based lookups.
- One-to-many handling for job openings.
- AI-assisted research separated from scoring.
- Coverage and execution limitations documented.

## Slide 8 — What comes next
Validate source evidence, verify the live score formula, add confidence and freshness rules, map signals to service relevance, and require human review before outreach.

**Footer:** GTM Engineering Portfolio | Project 04
