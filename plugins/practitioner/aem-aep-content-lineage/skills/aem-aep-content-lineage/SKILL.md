---
name: aem-aep-content-lineage
description: "Trace the full lineage of AEM content (pages, content fragments, assets) into Adobe Experience Platform — which AEP datasets, audiences, AJO journeys, campaigns, and destination activations consume or reference a given piece of AEM content. Answers questions like 'Where is this content fragment used downstream?', 'Which AJO campaigns reference this AEM asset?', 'What audiences are personalized with content from this AEM page?', 'Show me the end-to-end path from this AEM fragment to a destination activation.'"
apis:
  - aem
  - aep
  - ajo
databases:
  - hkg_db
metadata:
  version: "1.0.0"
  author: "Adobe Agent Orchestrator"
  dependencies:
    skills:
      - ref: knowledge-graph
        required: true
      - ref: dx-api
        required: true
    external:
      - name: AEM Assets HTTP API
        docs: https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/admin/mac-api-assets
      - name: AEM Content Fragment API
        docs: https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/headless/content-fragments/content-fragments-graphql
---

# AEM-to-AEP Content Lineage Tracker

> **Tools available:**
> - **`api_request`** — for AEM, AEP, and AJO API calls (`service="aem"`, `service="aep"`, `service="ajo"`)
> - **`run_sql`** — for Knowledge Graph lineage queries (`db_name="hkg_db"`)
> - **`read`** / **`glob`** / **`grep`** — for system skill and endpoint docs
> - **`search_document_index`** — for product documentation lookup

Traces the full forward lineage of AEM content into AEP and AJO: from content authoring through ingestion, audience personalization, journey/campaign usage, and destination activation. Produces a structured content lineage map.

Use these two system skills as the foundation:
- **`knowledge-graph`** — SQL rules, HKG schema, entity relationships
- **`dx-api`** — endpoint discovery and live API enrichment

---

## When to Use

- "Where is this AEM content fragment used in AEP?"
- "Which AJO campaigns or journeys reference this AEM asset?"
- "What audiences are personalized using content from this AEM page?"
- "Show me the end-to-end path from this content fragment to a destination"
- "What AEP datasets contain data sourced from AEM?"
- "If I change this AEM fragment, what downstream experiences are affected?"
- Impact analysis before modifying or deleting AEM content
- Content dependency mapping across AEM → AEP → AJO → Destinations

## When NOT to Use

- **AEM-only questions** — content fragment structure, AEM templates, component authoring (use `product-knowledge` skill)
- **AEP-only lineage** — audience-to-destination lineage without AEM content (use `audience-lineage` skill)
- **Creating or modifying AEM content** — this workflow is read-only
- **Conceptual questions** — "What is a content fragment?" (use `product-knowledge`)

---

## Key Concepts

### Content Types Tracked

| AEM Content Type | Identifier | Description |
|------------------|-----------|-------------|
| **Content Fragment** | Fragment path or ID (e.g., `/content/dam/my-site/fragments/hero-banner`) | Structured, reusable content authored in AEM and delivered headlessly |
| **Experience Fragment** | Fragment path (e.g., `/content/experience-fragments/my-site/hero`) | Pre-composed experience blocks (HTML/JSON) usable across channels |
| **Asset** | Asset path or UUID (e.g., `/content/dam/my-site/images/promo.jpg`) | Images, videos, PDFs managed in AEM Assets |
| **Page** | Page path (e.g., `/content/my-site/en/homepage`) | Full AEM pages that may source behavioral event data via Web SDK |

### Lineage Dimensions

The lineage flows through these layers:

```
AEM Content (Fragment / Asset / Page)
  ↓ [authored & published]
AEP Ingestion (via source connector, Edge Network, or API)
  ↓ [lands in]
AEP Dataset (XDM-mapped content or behavioral events)
  ↓ [feeds]
Real-Time Customer Profile / Audiences
  ↓ [used in]
AJO Journeys / Campaigns (personalization, offers, messages)
  ↓ [activated to]
Destinations (ad platforms, email, analytics, etc.)
```

### Integration Touchpoints

| Integration | Mechanism | What Flows |
|-------------|-----------|-----------|
| AEM → AEP (content) | AEM Content Source Connector, Assets HTTP API, GraphQL API | Content fragment data mapped to XDM schemas, asset metadata |
| AEM → AEP (behavioral) | Web SDK / Edge Network on AEM Sites pages | Page view events, interaction events tied to content IDs |
| AEP → AJO | Native integration | Profile attributes sourced from AEM content, audience qualifications |
| AJO → AEM | Content fragment references in AJO messages | AJO email/push/in-app templates referencing AEM fragments or assets via Dynamic Media URLs or fragment IDs |

---

## Workflow

### Step 1: Resolve AEM Content

Accept a content **path**, **name**, or **ID** from the user.

1. **Determine content type** — Infer from the path or ask the user:
   - Paths under `/content/dam/` → Asset or Content Fragment
   - Paths under `/content/experience-fragments/` → Experience Fragment
   - Paths under `/content/` (other) → Page
   - Fragment model name or UUID → Content Fragment

2. **Fetch content metadata from AEM** — Use `api_request(service="aem")`:
   - **Content Fragments**: `GET /api/assets/{path}.json` or the Content Fragment Management API
   - **Assets**: `GET /api/assets/{path}.json` — retrieve metadata, renditions, tags
   - **Pages**: `GET /api/content/{path}.json` — retrieve page properties and components

3. **Extract identifiers for downstream tracing:**
   - Fragment path and model name
   - Asset UUID and Dynamic Media URL (if configured)
   - Page path and any `data-content-id` or `data-fragment-ref` attributes
   - Tags, categories, and custom metadata that may appear in XDM mappings

**After resolution:**
- Not found → report "No AEM content found at that path or matching that name."
- Found → proceed with extracted identifiers.

---

### Step 2: Trace AEM → AEP Ingestion

Search for how this content enters AEP. Run these in parallel:

#### 2a. Source Connector Discovery

Query the Knowledge Graph for AEM source connectors and their dataflows:

```sql
-- Find AEM-type source connections and their target datasets
SELECT source_name, dataflow_name, dataset_id, dataset_name, state, schedule
FROM source_connections
WHERE source_type ILIKE '%aem%' OR source_type ILIKE '%experience-manager%'
```

Then cross-reference the content identifier against the source connector's configuration to determine if this specific content flows through.

#### 2b. Dataset Content Search

Search AEP datasets for records containing the AEM content identifier. Use the `dx-api` skill to find relevant endpoints:

- **Catalog API**: List datasets whose schema references AEM content fields
- **Data Access API**: Sample records from candidate datasets, searching for the content path, fragment ID, or asset URL
- **Query Service** (if available): Run a targeted query against candidate datasets:

```sql
SELECT *
FROM candidate_dataset
WHERE content_fragment_path = '/content/dam/my-site/fragments/hero-banner'
   OR asset_url LIKE '%hero-banner%'
LIMIT 10
```

#### 2c. Behavioral Event Tracing (for Pages)

If the content type is a Page, search for Web SDK event datasets containing page-level interaction data:

- Look for `web.webPageDetails.URL` or `web.webPageDetails.name` matching the page path
- Identify which event datasets capture interactions on this page

**Output of Step 2:** A list of AEP datasets (with IDs) that contain or are fed by this AEM content.

---

### Step 3: Trace AEP Datasets → Audiences & Profiles

For each dataset discovered in Step 2:

1. **Check profile enablement** — via Catalog API, determine if the dataset feeds Real-Time Customer Profile
2. **Find dependent audiences** — Query the Knowledge Graph:

```sql
-- Find audiences whose definitions reference attributes from these datasets
SELECT audience_id, audience_name, definition
FROM audiences
WHERE dataset_id IN ('{dataset_ids}')
```

3. **Check schema field usage** — Identify which XDM fields from the dataset's schema are used in audience definitions (parse PQL for field references matching the schema's field paths)

**Output:** List of audiences that use data originating from the AEM content, with the specific fields/attributes involved.

---

### Step 4: Trace Audiences → AJO Journeys & Campaigns

For each audience discovered in Step 3, run in parallel:

#### 4a. Journey Discovery

Query the Knowledge Graph and enrich with live AJO API:

```sql
SELECT journey_id, journey_name, journey_state
FROM journeys
WHERE audience_id = '{audience_id}'
```

Then `api_request(service="ajo")` to get journey details — classify the audience's role (Entry condition, Split/Criterion).

#### 4b. Campaign Discovery

Use `api_request(service="ajo")` to search campaigns targeting each audience. Page through results and filter on the audience ID.

#### 4c. Direct AEM References in AJO Messages

**Critical additional check** — Search AJO message templates for direct references to the AEM content:

- Scan email/push/in-app message content for:
  - Content fragment paths or IDs
  - Dynamic Media URLs pointing to the AEM asset
  - AEM page URLs used as landing pages
- This captures cases where AEM content is used directly in message personalization, independent of audience logic.

Use `api_request(service="ajo")` to retrieve message templates from discovered journeys and campaigns, then search the HTML/JSON body for the AEM content identifiers extracted in Step 1.

**Output:** Journeys, campaigns, and specific messages that reference or depend on the AEM content (either via audience data or direct content embedding).

---

### Step 5: Trace to Destinations

For each audience discovered in Step 3, find activated destinations:

```sql
SELECT destination_id, destination_name, destination_type, dataflow_state
FROM destination_activations
WHERE audience_id = '{audience_id}'
```

Enrich with live data via `api_request(service="aep")`:
- Destination connection status
- Last activation run timestamp
- Marketing actions and data usage labels

**Output:** Final destinations where data influenced by the AEM content is delivered.

---

### Step 6: Present Lineage Results

Assemble a structured markdown summary organized as a forward-flowing lineage:

#### 1. Content Summary
- AEM content type, path, title, model (for fragments), last modified
- Tags, categories, and key metadata

#### 2. Ingestion Layer
- Source connectors ingesting this content (name, type, state, schedule)
- Target AEP datasets (name, ID, profile-enabled flag, record count)
- For pages: behavioral event datasets capturing interaction data

#### 3. Profile & Audience Layer
- XDM fields sourced from this content
- Audiences using these fields (name, ID, profile count, evaluation type)
- Highlight the specific PQL predicates that reference AEM-sourced attributes

#### 4. Orchestration Layer
- Journeys referencing these audiences (name, state, audience role)
- Campaigns targeting these audiences (name, status, channel)
- **Direct content references**: messages embedding the AEM fragment/asset directly (show the message name and how the content is used — hero image, CTA link, personalization block, etc.)

#### 5. Activation Layer
- Destinations receiving these audiences (name, type, status, last run)

#### 6. Impact Summary
- Total downstream reach: X datasets → Y audiences → Z journeys/campaigns → W destinations
- Risk assessment: "Modifying this content fragment would affect [N] live journeys and [M] active campaign messages"

**Formatting rules:**
- Omit empty layers
- Use indentation to show parent-child relationships
- Flag inactive/draft entities with status badges
- If any API enrichment failed, note "(live status unavailable)"
- For complex lineage, suggest visualization via the `visual-artifacts` skill

---

## Error Handling

| Scenario | Action |
|----------|--------|
| **AEM content not found** | Report "No AEM content found at that path." Ask user to verify the path or provide an alternative identifier. |
| **No AEP ingestion found** | Report "This content does not appear to be ingested into AEP. It may be used only within AEM, or ingestion may use a mechanism not tracked by this skill." |
| **No downstream usage** | Report "This content is ingested into AEP dataset [X] but is not currently used in any audiences, journeys, or campaigns." |
| **AEM API unavailable** | Skip AEM metadata enrichment, proceed with user-provided identifiers, note "(AEM metadata unavailable)" |
| **KG query failures** | Follow the `knowledge-graph` skill's retry rules; continue with remaining branches and note gaps |
| **Multiple content matches** | Present list and ask user to disambiguate |
| **Partial lineage** | Present what was found with clear notes on where the trace was incomplete and why |

---

## Example Queries

### Example 1: Content Fragment Lineage
**User:** "Where is the hero-banner content fragment used downstream?"

**Resolution flow:**
1. Resolve `/content/dam/site/fragments/hero-banner` in AEM
2. Find it's ingested via AEM Source Connector → `aem_content_fragments` dataset
3. The `fragmentTitle` field is used in audience `High-Value Homepage Viewers`
4. That audience enters journey `Welcome Series` and campaign `Spring Promo`
5. The fragment is also directly embedded in the Spring Promo email template
6. The audience activates to Google Ads and Braze

### Example 2: Asset Impact Analysis
**User:** "If I replace promo-banner.jpg, what experiences are affected?"

**Resolution flow:**
1. Resolve `/content/dam/site/images/promo-banner.jpg` — extract Dynamic Media URL
2. Search AJO message templates for the Dynamic Media URL
3. Found in 2 email templates across 3 campaigns
4. Present impact: "Replacing this asset would affect 3 active campaigns reaching ~250K profiles"

### Example 3: Page Behavioral Lineage
**User:** "What downstream audiences use behavioral data from our checkout page?"

**Resolution flow:**
1. Resolve `/content/site/en/checkout` page
2. Find Web SDK event dataset capturing `commerce.checkout` events on this page
3. Find 4 audiences using checkout event attributes
4. Trace to 2 journeys (Cart Abandonment, Post-Purchase) and 1 destination (Meta Ads)

---

## Limitations

- **AEM Content Services / GraphQL federation**: This skill traces content that has been ingested into AEP. Content served directly from AEM via GraphQL to a front-end (without AEP ingestion) is outside scope.
- **Real-time content personalization via Offers**: AJO Offer Decisioning may reference AEM assets in offer representations. Tracing into the Offer Decisioning catalog is a future enhancement.
- **Content versioning**: The skill traces the current published version. Historical version lineage (which version was active when a campaign ran) is not tracked.
- **Edge delivery**: Content delivered via AEM Edge Delivery Services may not flow through standard source connectors. Manual mapping may be required.
- **Cross-sandbox**: Lineage is traced within the current sandbox only.
