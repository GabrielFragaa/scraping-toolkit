# Setup

This guide covers the prerequisites and the steps to import and run the two workflows in your own n8n instance.

## Prerequisites

**Services**

- An n8n instance (cloud or self-hosted) with the ability to import workflow JSON.
- A managed scraping actor platform account (Apify) with access to a media scraper actor and a search scraper actor.
- Access to an external LLM search API (a hosted model that exposes a web or social search tool), used by the optional LLM Search branch.

**n8n community node**

- The Apify node package `@apify/n8n-nodes-apify` must be installed on your instance. Install it from `Settings -> Community Nodes` before importing the workflows.

**Credentials (placeholders)**

Create these in `Settings -> Credentials` and reference them where the workflows expect them:

| Credential | Where it is used | Placeholder |
| --- | --- | --- |
| Apify API token | Scraping Actor and Search Actor nodes | `{{APIFY_API_TOKEN}}` |
| LLM search API key | LLM Search HTTP Request node (`Authorization: Bearer ...`) | `{{LLM_SEARCH_API_KEY}}` |

**Configuration placeholders**

The exported JSON uses placeholders so nothing in this repo points at a live resource. Replace them after import:

| Placeholder | Meaning |
| --- | --- |
| `{{HANDLE_SCRAPER_WEBHOOK_PATH}}` | Webhook path for the handle scraper service |
| `{{TERM_SEARCH_WEBHOOK_PATH}}` | Webhook path for the term search service |
| `{{MEDIA_SCRAPER_ACTOR_ID}}` | Apify actor ID for the media scraper |
| `{{SEARCH_SCRAPER_ACTOR_ID}}` | Apify actor ID for the search scraper |
| `{{LLM_SEARCH_API_KEY}}` | Bearer key for the external LLM search API |

The LLM Search node points at `https://example.com/v1/responses`. Replace that URL with your provider's endpoint, and set `model` and the `tools` entry to match what your provider supports.

## Import Steps

1. Open your n8n instance and go to `Workflows -> Import from File`.
2. Import `workflows/handle_media_scraper.json`.
3. Import `workflows/term_search_collector.json`.
4. For each imported workflow, open the Apify nodes and select your installed Apify credential, then set the actor ID to your real value (replacing the `{{...}}` placeholder).
5. In the term collector, open the LLM Search node, set the real endpoint URL, and attach or paste your LLM search API key in place of `{{LLM_SEARCH_API_KEY}}`.
6. Open each Webhook node and set a stable path in place of the `{{...}}` placeholder.
7. Review the Code nodes: the Query Builder ships with generic `relevanceContext` and `exclusions` strings. Adjust them to your domain so queries stay on-topic.
8. Activate each workflow and copy its production webhook URL.

## Calling the Services

Both services accept a POST body.

**Handle-Based Media Scraper**

```json
{
  "handles": "handle_one, handle_two"
}
```

**Term-Based Search Collector**

```json
{
  "searchTerms": "term one, term two",
  "limit": 30,
  "sort": "Top",
  "language": "en"
}
```

Each returns a structured JSON response with a success flag, a total/count, and the collected items.
