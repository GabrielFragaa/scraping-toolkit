<div align="center">

# Scraping and Data Collection Toolkit

**Two webhook-callable n8n services that turn ad-hoc social data collection into a clean, normalized JSON API.**

![n8n](https://img.shields.io/badge/n8n-0d1117?style=flat-square&logo=n8n&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0d1117?style=flat-square&logo=javascript&logoColor=white)
![Apify](https://img.shields.io/badge/Apify-0d1117?style=flat-square&logo=apify&logoColor=white)
![Webhook](https://img.shields.io/badge/Webhook-0d1117?style=flat-square&logo=webhooks&logoColor=white)

</div>

## The Problem

Marketing and research teams routinely need structured collection of public social media content, but they need it from two different starting points: a known list of profile handles, and open-ended search terms. Doing this by hand is slow and inconsistent. The results are noisy, mixing low-relevance and low-engagement items, and the output is unstructured, so feeding it into downstream analysis means writing one-off parsers every time.

There was no single, callable service that could take either kind of input, normalize the data, and strip out the low-value results before handing them off.

## The Solution

A toolkit of two independent n8n workflows, each exposed as an HTTP service behind a webhook. Both accept a POST payload, transform the input into a provider-ready request, delegate the heavy scraping to a managed actor platform, and post-process the raw dataset into a consistent JSON contract: a `success` flag, a total count, and a list of items.

- **Handle-Based Media Scraper:** parses a list of profile handles, runs a managed scraping actor to pull recent media, drops items below an engagement threshold, and normalizes each item into a stable field schema.
- **Term-Based Search Collector:** expands raw terms into refined queries (relevance context plus noise exclusions), then collects matching posts either through a managed scraping actor (grouped and deduplicated per term) or through an external LLM search endpoint that reinterprets intent and returns relevance-scored results.

Both return the same shape, so a downstream consumer does not need to know which collection path produced the data.

## Architecture

```mermaid
flowchart TD
    Caller([Caller])

    Caller --> HW[Handle Scraper Webhook]
    HW --> IP[Input Parser / Code]
    IP --> SA[Scraping Actor / Apify]
    SA --> EF{Engagement Filter / IF}
    EF --> NM[Normalizer / Code]
    NM --> HR[Webhook Response]

    Caller --> TW[Term Search Webhook]
    TW --> QB[Query Builder / Code]
    QB --> SS[Search Actor / Apify]
    QB --> LS[LLM Search / HTTP Request]
    SS --> GD[Grouping and Dedupe / Code]
    GD --> TR[Webhook Response]
    LS --> TR
```

## How It Works

**Handle-Based Media Scraper**

1. A caller POSTs a comma-separated list of handles to the webhook.
2. The Input Parser splits and trims that string into a clean array of usernames.
3. The Scraping Actor runs a managed media scraper with bounded settings (result limit, recency window, memory) and returns the raw dataset.
4. The Engagement Filter (an IF node) keeps only items above a view-count threshold.
5. The Normalizer reshapes each surviving item into a fixed schema (shortcode, url, date, profile, caption, transcript, views, likes, shares, comments).
6. The Webhook Response returns `{ success, total, reels }` synchronously.

**Term-Based Search Collector**

1. A caller POSTs raw search terms plus options (limit, sort, language).
2. The Query Builder expands each term, appending a relevance-context clause and negative operators to exclude noise, and assembles a provider-ready request body.
3. From there the request can take either path: the Search Actor runs a managed scraper and the Grouping and Dedupe node groups results per term and caps the count, or the LLM Search node sends the refined term to a hosted model with a search tool and a researcher persona, which returns relevance-scored results.
4. The final node returns a structured JSON response with the per-term groups.

## Engineering Decisions

**Synchronous request/response over webhooks (service-style API).** Both workflows pair a webhook trigger with a response node (or last-node response mode), so each automation behaves like a callable HTTP micro-service. External apps invoke collection on demand and receive a normalized JSON contract in the same request, instead of polling or relying on async side effects.

**Quality gating at the edge.** The handle scraper applies an engagement threshold to drop low-performing items. The term collector injects a fixed relevance-context clause plus explicit exclusion operators into each query to strip noise before scraping. Both push quality control upstream so consumers receive pre-curated data.

**Delegated scraping with output normalization.** Heavy, brittle scraping is offloaded to managed actors with configured memory, result limits, and recency windows. Dedicated Code nodes then reshape the volatile scraper output into a stable field schema. This decouples the scraper's format from the consumer-facing contract and bounds cost and runtime.

**Optional LLM-assisted path for intent-based collection.** The term collector includes an alternate branch that sends the refined term to an external LLM endpoint with a search tool and a researcher persona, asking it to reinterpret intent and return relevance-scored results above a threshold. This trades deterministic keyword scraping for semantic relevance when literal matching is not enough.

## Result / Impact

- Converts manual, ad-hoc social data collection into two reusable, on-demand API endpoints.
- Delivers a consistent, normalized JSON schema that downstream tools can consume without parsing scraper-specific formats.
- Reduces noise and low-value results through engagement thresholds, query refinement, and optional relevance scoring.
- Bounds cost and runtime by capping result limits and constraining recency windows on the managed actors.
- Supports two distinct collection intents, known handles versus open search terms, behind one uniform request/response pattern.

_Generalized metrics. Gabriel: drop in real numbers if you have them._

## Stack

- n8n (workflow automation and orchestration)
- Webhook trigger with synchronous webhook response
- JavaScript Code nodes (input parsing, query building, normalization, grouping and dedupe)
- IF / conditional node (engagement threshold filtering)
- Apify managed scraping actors (media and search scrapers)
- HTTP Request node to an external LLM search API (hosted model with a search tool)

## How to Reproduce

See [docs/setup.md](docs/setup.md) for prerequisites, credentials, and step-by-step n8n import instructions.

## Demo

![Demo](assets/demo.gif)

> Placeholder. Add a short recording of a POST request and the normalized JSON response.

---

Built by [Gabriel Fraga](https://github.com/GabrielFragaa), Software & AI Engineer. [LinkedIn](https://www.linkedin.com/in/gabrielfragatech/) - [Email](mailto:gabrielfragatech@outlook.com)
