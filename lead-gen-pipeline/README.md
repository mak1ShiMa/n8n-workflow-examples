# Lead gen pipeline: ICP form to Notion and Monday

A form where a client describes their ideal customer. The workflow finds matching companies and people in Apollo, enriches and scores them with AI, writes a pitch per lead and records everything in Notion and Monday.com.

## Problem

Lead research per client is repetitive. This turns one form submission into a reviewed, deduplicated lead list, and it keeps Apollo calls inside rate limits.

## Flow

```mermaid
flowchart TD
  A[ICP form] --> B[Notion: find or create client page]
  B --> C[Monday: find or create board and group]
  C --> D[AI cleans form input]
  D --> E[Build ICP]
  E --> F[Guard, Apollo org search]
  F --> G[Skip companies already in Notion]
  G --> H[Guard, org enrich, AI company summary]
  H --> I[Notion: create company]
  I --> J[Guard, people search, bulk enrich]
  J --> K[Skip existing leads]
  K --> L[AI scorer, AI pitch writer]
  L --> M[Notion lead and Monday item]
  M --> N{Enough leads?}
  N -->|No| F
  N -->|Yes| O[Done]
```

## How it works

- **Client workspace:** the form trigger uses basic auth. A Notion page per client and a Monday board and group per client are created only if they do not exist yet.
- **Input cleaning:** a fast model normalizes the form values with a strict output parser before the ICP is built.
- **Dedup:** companies are matched against Notion before enrichment, and people against existing leads, so reruns do not create duplicates.
- **AI steps:** one agent summarizes the company, one scores the lead against the ICP, one writes the pitch. Each has a structured output parser.
- **Rate guards:** a Set node tags each Apollo call with the endpoint and item count and calls a sub-workflow before the request. The sub-workflow is not included here, you need to build your own (for example a counter that waits when a limit is reached) and set its ID on the four `Rate Guard` nodes.
- **Pagination:** a controller node keeps per-run counters in workflow static data and loops to the next Apollo page until the target lead count is reached or no progress is made.

## Credentials needed

Notion, OpenRouter, an Apollo API key (header auth), a Monday API token (header auth) and basic auth for the form.

## Setup notes

- Replace the `YOUR_...` placeholders: Notion database IDs, Monday template board ID, rate checker workflow ID and the client form URL.
- Monday column IDs in the lead creation body come from my board. Remap them to your own board's columns.
- The Notion databases need properties matching the field mappings in the Notion nodes. Open each node to see what it writes.
- The "notify" and "target reached" end nodes are empty placeholders. Connect them to Slack or email if you want alerts.
