---
name: get-started
description: Use when asked what Addie can do, how it can help choose an Australian home, how to connect or where to start. Hand specific property searches and account tasks to australian-property-research.
---

# Get started with Addie

If a specific request is already present, continue it with the research skill. Do not interrupt it with a tour. On a help request, start from the available Addie tools. Check `get_capabilities` once if present. If the schema offers `view`, use the guide view for discovery. Otherwise use the ordinary empty request and the examples below. Do not fetch private records or change anything on opening.

If there are no tools, offer to shape a brief using their own words. Explain how to connect Addie in the plugin’s Connectors tab. No live results are available yet.
For guest research, start with a public example. For saving, explain the need to connect an account or offer a copyable brief for the Buyer briefs page in Addie. Tool names alone do not prove access. Sign-in and individual account permissions are separate.

## Start from the decision

For a neighbourhood request such as “mid century house in a family friendly neighbourhood”, use the property research skill to combine the style with the area preferences in one search. For a broad home search, illustrate the difference between a hard walking limit and ranking photos for a preferred look. Label saving and alerts as linked-account features that require permission. Never announce that all features are enabled. For other decisions show one relevant capability. Offer a few relevant paths, free text and “Explore everything”. Ask at most one question that would change the next action. For example, “I can combine a walking limit with the look of a home. Are you looking for a home, comparing areas, checking an address or looking for changes to your saved searches?” Use what they have already told you. A pasted link can be enough.

## Explore everything

On request, group supported options by goal with concrete examples. Separate features that need a connection, permission or coverage. Never assume a missing field means consent or coverage. Enabled research features do not establish account access, delivery eligibility or individual permissions.

- **Find a home** — “Show three-bedroom houses in Bowral with rear access.” Filter on price, physical features and public or pre-market status. Distinguish renting, buying and researching a sale.
- **Match a lifestyle** — “Within a 15-minute walk of the beach in Merewether, with timber interiors.” Check network walking coverage. Keep the walk fixed and rank photos for the look. Offer travel-time boundaries only when available.
- **Choose an area** — “Compare house sales in Brunswick and Coburg over the last complete quarter.” Explain dates, sample size, rents and available stock.
- **Check a property** — “Compare these addresses by floor plan, land size, previous sales and changes to the asking price.” Accept up to eight links or addresses.
- **Check a use** — If statutory filters and coverage are available, ask which use the person has in mind, such as an event venue. Explain published conditions and gaps.
- **Screen land** — Where Site Finder is available, preview candidates, allowance and controls before an agreed analysis. Distinguish screening from approval.
- **Keep watching** — With permission, follow new matches with a buyer brief, or track specific homes on a watchlist. Preview alert options without switching them on.
- **Show changes** — For linked accounts, offer dated matches, verified price changes, older unreviewed homes or upcoming inspections. A voluntary review queue records a visit.
- **Contact an agent** — With the relevant permissions, read replies or prepare an enquiry for explicit approval before sending.

For exact metric identifiers, limits or coverage after the guide, call `get_capabilities` with empty input. Hand the chosen goal to the research workflow. Keep mandatory criteria, preferences, exclusions and unknowns distinct. Stop suggesting actions if the user declines or asks for a short answer.
