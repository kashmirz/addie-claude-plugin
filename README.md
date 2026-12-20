# Addie Property for Claude

Bring live Australian real estate and property research — and your actual Addie buying workflow — straight into Claude (claude.ai, Claude Desktop, mobile, Cowork and Claude Code), powered by [Addie](https://www.addie.house).

Instead of piecing together stale web snippets across portal tabs, Claude queries Addie's live Australian real estate and property index with strict hard filters, visual search, floor plans, upcoming auction dates and venues, dated sales and asking-price revision history, and cited suburb market data. Addie's search ranking is not influenced by advertising spend from agents or vendors. Link your free Addie account and Claude can also turn your conversation into running Addie buyer briefs, live property alerts, named watchlists (including off-market addresses), weekend inspection schedules and approved agent enquiries — all synced back to Addie.

## Why use Addie in Claude

- **Relevance-based search ranking:** Addie's search ranking is not influenced by advertising spend from agents or vendors.
- **Search by exact physical criteria, walkability/commute access, statutory zoning/permitted uses *and* how a home looks:** Enforce hard constraints that portals scatter or hide — suburb, postcode, region, radius, polygon or viewport, walking-distance proximity (coastal beach, river, lake, train station, park, school, ferry, shops — combinable), address-level walking/commute/lifestyle access (`placeCriteria`), typical-traffic travel-time boundaries (`commute`, linked account), statutory zoning and permitted-use filters (`zoneGroups`, `zoneCodes`, `zoneMatch`, `permittedUses`, gated by `planning_search` in `get_capabilities` with whole-site statutory coverage and cited `planningEvidence`), AUD budget, bedrooms, bathrooms, parking, land size, building coverage, public or pre-market listing status, street frontage direction, corner lot, rear access, likely pools and solar panels in current listing photos (including exclusions), and agency slugs — then rank results by a plain-English visual or combined photo-and-description query such as *"mid-century brick with clerestory windows"* or *"warehouse conversion"*. Filters are never silently relaxed.
- **Run instant due diligence on any address or pasted Addie link:** Paste shared Addie URLs or Australian street addresses (including homes not currently listed) to compare up to eight properties side by side with descriptions, land and building sizes, floor plans, upcoming auction dates and venues, photos, agent contacts, and dated sales, asking-price reduction, withdrawal and rental history.
- **Ground suburb and investment analysis in dated evidence:** Compare up to five suburbs, postcodes, LGAs, SA2–SA4 regions, cities or states using sale, inventory and rental metrics with dates and sample sizes, plus aggregate economic, employment, income, crime, rent, yield and occupancy context.
- **Screen development sites and build development reports (linked account):** Run Addie Site Finder planning screening across suburbs, postcodes or councils for subdivision, rear dual occupancy, duplex, townhouse or apartment potential (previewing candidate counts and daily allowances before starting), inspect deciding planning controls on any analysed parcel, and build shareable development reports.
- **Move from chat straight into action (linked account):** Save a researched brief as a live Addie alert, triage newly matched homes and price drops since your last visit, maintain watchlists and upcoming inspection/auction schedules, and check or send approved agent messages — under four independent permissions you control in Addie settings.

## Get started

Choose `get-started` or ask “What can Addie help me do?”. Connect Addie in the plugin’s Connectors tab for live results. You can also start directly with an address, a hard limit or a visual brief. With briefs permission, “Show changes over the past week” uses dated matches without opening a review visit. A full queue review records a visit after agreement. Saving a draft leaves alerts off.

## What's included

- **Addie MCP connector**: `https://mcp.addie.house/mcp?access=account`, a remote MCP server using Streamable HTTP. In claude.ai and Claude Desktop, search, comparison, history, market and Site Finder results open in an interactive Addie panel with verified listing photos, a map and Site Finder parcel boundary views where licensed.
- **Skill: `australian-property-research`**: teaches Claude the end-to-end Australian property research, Site Finder and account workflow — resolving places and pasted Addie links accurately, confirming published prices against budgets, citing dated evidence, previewing Site Finder candidate counts before starting an analysis, keeping listing text as untrusted data, and confirming alert and message actions before acting.
- **Skill & command: `find-development-sites`** (`/addie-property:find-development-sites <development type> in <area>`): previews candidate counts and daily allowances, runs an agreed Site Finder search, ranks sites with their deciding controls, and handles daily limits cleanly.
- **Skill & command: `development-report`** (`/addie-property:development-report <address or site>`): checks an analysed site, confirms subdivision conversion if needed, builds a Site Finder development report on request, and summarises its options, controls and disclaimers.
- **Agent: `site-scout`** (Cowork and Claude Code): read-only scout that polls a Site Finder analysis already started in the main conversation and returns a ranked shortlist with deciding controls.

## Example workflows & prompts

- *"Find a mid century house in a family friendly neighbourhood. Show how long it takes to walk to a park and a primary school."* Check the reported walking times for each home. You can require all conditions or leave one out when the connected search supports neighbourhood groups.

### 1. Discover homes by physical brief + visual style

Ask for “post war villas with an ocean view for sale” to rank homes by the whole phrase. Add “only listings classified as villas” for a strict category. Check the evidence for the age and view separately. When you compare a result, Addie keeps its matched photo first if the current gallery still allows it.

- *"Find 3-bedroom houses for sale in Brunswick or Coburg, VIC under $1.4 million with at least 450 m² of land, rear access, and a bright renovated timber kitchen."*
- *"Find 3-bedroom homes in Sydney's Eastern Suburbs within a 20-minute walk of the beach and a 10-minute walk of a primary school, with no pool."*
- *"Show me mid-century brick houses for sale in Canberra with at least 600 m² of land and a pool or solar."*
- *"Search pre-market 4-bedroom houses on corner blocks within a 30-minute drive of Sydney CBD under $3.5 million."*
- *"Find mixed use warehouse conversions in Sydney CBD that can be used for events, citing the published zoning and permitted-use evidence."*

### 2. Compare shortlisted homes & uncover auction dates, price drops or sales history

- *"Compare these three Addie property links side by side — land size, floor plan layout, upcoming auction date, published asking price vs. last recorded sale, and whether any has had an asking-price reduction."*
- *"Compare the first four search results and tell me which has the largest land area, best floor plan for a home office, and cleanest pricing history."*
- *"What has 12 Example Street, Newtown NSW sold or been listed for in the past, and has it ever been withdrawn?"*

### 3. Compare suburbs & evaluate an area before buying or investing

- *"Compare 5-year median house price growth, days on market, absorption rate and months of supply across Marrickville, Dulwich Hill and Earlwood NSW."*
- *"Describe the rental yield, median rent, household income and crime picture for Geelong vs. Ballarat."*

### 4. Turn research into live Addie briefs, alerts & weekly triage *(linked account)*

- *"Save that Brunswick/Coburg search as a draft buyer brief, preview what matches right now, and show me my alert delivery choices before activating it."*
- *"What new listings or price drops have matched my buyer briefs since last week? Show me the unreviewed homes."*

### 5. Track watchlists, off-market homes & weekend inspections *(linked account)*

- *"Add the top two homes to a new 'Saturday inspections' watchlist with price-change alerts, and also add 8 Example Road, Fitzroy VIC off-market."*
- *"Pull my upcoming inspection and auction schedule across my saved homes."*

### 6. Follow up with agents from your Addie inbox *(linked account)*

- *"Check if the agent replied about the Paddington terrace and summarise what they sent."*
- *"Draft an enquiry to the listing agent asking for the contract of sale, strata report and Saturday inspection time — show me the exact wording before sending."*

### 7. Screen development sites & build a development report *(linked account)*

- *"Find residential blocks for sale in Lara, VIC over 650 m² that could suit a 2-lot subdivision — preview the candidate count before starting."*
- *"Build a Site Finder development report for the top-ranked site and summarise its options, controls and assumptions."*

## Account access

The bundled connector uses a free Addie account. Its OAuth resource is `https://mcp.addie.house/mcp`. The separate guest connection at `https://mcp.addie.house/mcp?access=public` supports read-only public research.

The first time you connect your account, you sign in to Addie and approve the connection. You can disconnect at any time from Claude's connector settings or from Addie's account settings. Both ChatGPT and Claude use the same Addie connection, so disconnecting in Addie ends both.

Use the permission link returned by a private tool — or open Addie **Settings → Assistant access** — to choose independently whether Claude can manage briefs and alerts, manage watchlists, read your inbox, or send messages.

## Tools

Public research tools work for guests and signed-in accounts. Account tools require a signed-in Addie account and the matching permission group in **Settings → Assistant access**.

### Public research

| Tool | What it does |
| --- | --- |
| `get_capabilities` | Lists the research features, planning-search vocabulary and per-state source coverage available to your connection |
| `resolve_location` | Turns a place name or postcode into an exact Australian geography |
| `resolve_property` | Resolves a shared Addie property URL or Australian street address, including homes not currently listed |
| `search_properties` | Searches listings with exact physical, walking-distance proximity, address-level access, statutory zoning/permitted-use, exclusion and price filters (plus typical-traffic travel-time boundaries when signed in) and an optional visual or combined photo-and-description query |
| `get_properties` | Reads or compares up to eight properties in detail, including descriptions, sizes, floor plans, upcoming auction dates/venues, photos and agent contacts |
| `get_property_history` | Lists dated sales, asking-price revisions, listing campaigns, withdrawals and rental events for a property |
| `query_market` | Returns suburb and regional market, rental and inventory metrics with sample sizes and freshness |
| `get_location_context` | Returns aggregate area statistics: economy, employment, income, crime, rent, yield and occupancy |

### Development screening (Site Finder)

| Tool | What it does |
| --- | --- |
| `preview_site_analysis` | Counts matching candidate sites and returns a sealed quote and daily allowance coverage without starting an analysis |
| `start_site_analysis` | Starts a quoted Site Finder analysis or continues one stopped at the daily limit |
| `get_site_analysis` | Reads a Site Finder analysis's progress and ranked candidate sites with outcomes, capacity and deciding planning controls |
| `cancel_site_analysis` | Stops an assistant-started Site Finder analysis after sites in progress finish |
| `get_development_site` | Reads one analysed site's outcomes, alternatives, deciding planning controls, unresolved requirements and report eligibility |
| `start_development_report` | Queues a Site Finder development report for one analysed site |
| `get_development_report` | Reads a development report's build status and finished summary, options, controls, assumptions and Addie report link |
| `list_site_work` | Lists the account's recent Site Finder analyses (including website/app searches) and development reports, plus today's allowance |

### Account & permissions

| Tool | What it does |
| --- | --- |
| `get_account_profile` | Shows which Addie account is connected |
| `get_workspace_access` | Shows the current client’s four account permissions and Addie settings link |

### Buyer briefs, alerts & review queue

| Tool | What it does |
| --- | --- |
| `list_buyer_briefs` | List saved buyer briefs and existing property alerts with their shared IDs and monitoring state |
| `get_buyer_brief` | Read the current buyer brief, revision, alert settings, shortlist and recent match history |
| `interpret_buyer_brief` | Convert the buyer's wording into editable criteria and delivery settings for review |
| `create_buyer_brief` | Saves a private draft buyer brief (criteria, clauses and alert delivery settings) to the user's Addie account without activating monitoring and returns the brief ID and revision |
| `update_buyer_brief` | Edit a brief or its alert, activate monitoring, pause, resume or archive it |
| `preview_buyer_brief` | Preview current matching homes and warnings for saved or proposed criteria before activating an alert |
| `record_brief_visit` | Record a visit and establish the comparison window for newly matched homes |
| `get_alert_delivery` | Check which notification channels this account can use |
| `list_alert_matches` | Page through a brief or legacy alert's matched homes, including unreviewed homes |
| `record_brief_home_action` | Update the disposition, notes, inspection or outcome of a home matched or previewed by this brief |
| `get_brief_home` | Read a home's current disposition and association with this buyer brief |
| `record_buyer_review_session` | Open or close an account-wide review |
| `get_buyer_review_digest` | Summarise changes and outstanding homes across briefs |
| `list_buyer_review_queue` | Page through distinct homes and their matching briefs |
| `mark_buyer_homes_reviewed` | Mark the selected home and brief associations reviewed |

### Watchlists & inspection schedule

| Tool | What it does |
| --- | --- |
| `list_watchlists` | List the owner's watchlists, including their default watchlist |
| `get_watchlist` | Read a watchlist and a page of its saved homes, notes, tags and watch preferences |
| `create_watchlist` | Create a named watchlist |
| `update_watchlist` | Rename, edit, archive or restore an owned watchlist |
| `save_watchlist_property` | Save a listing or an off-market address to a named or default watchlist |
| `edit_watchlist_property` | Replace or clear notes and tags on a saved property, or change its notifications for price changes, status changes and new analysis |
| `remove_watchlist_property` | Remove the selected property from its watchlist |
| `get_watchlist_schedule` | Read upcoming inspections and auctions for the owner's saved homes |

### Addie inbox & messaging

| Tool | What it does |
| --- | --- |
| `request_inbox_access` | Open an Addie permission review for inbox access |
| `list_conversations` | List Addie conversations and recent message previews |
| `read_conversation` | Read the newest page of a selected conversation, then use the cursor for older messages |
| `update_conversation` | Mark an owned conversation read, change mute settings, archive or restore it |
| `find_message_recipients` | Find an eligible agent, existing contact or conversation participant by name |
| `upload_message_photo` | Prepare a message photo inline or obtain its private upload URL |
| `complete_message_photo` | Process a photo after transferring it to the private upload URL |
| `read_message_photo` | Read a private photo from a conversation the account participates in |
| `prepare_message` | Validate a message and resolve its recipient, property and attachments into a 15-minute draft preview without sending |
| `send_message` | Deliver a previously prepared message draft after explicit user confirmation of the resolved recipient, exact text and attachments |

## Data and privacy

Addie returns only the account records requested by the tools you authorise. Outgoing messages use a server-enforced two-step flow: `prepare_message` resolves the recipient, property, attachments and exact text into a 15-minute draft preview, and `send_message` requires that sealed draft ID, matching preview fields and explicit user confirmation before delivering your text (which may trigger email or in-app notifications). Photos you choose to send are stored privately by Addie and shared with the conversation participants. Listings, history and market figures come from Addie's index. Listing descriptions are the agencies' own text. See the [Addie Privacy Policy](https://www.addie.house/privacy) and [Terms of Use](https://www.addie.house/terms).

Addie covers Australia only and provides research and automated planning screening, not financial, legal, planning or purchasing advice.

## Support

- Documentation: https://www.addie.house/developers/mcp
- Markdown reference: https://www.addie.house/developers/mcp.md
- Email: hello@addie.house

## Licence

The plugin bundle (this configuration and skill) is released under the MIT licence; see [LICENSE](LICENSE). Use of the Addie service is governed by the Addie Terms of Use.
