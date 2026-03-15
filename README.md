# Influencer Marketing Intel

> Discover and analyze social media influencers with engagement metrics, audience data, and contact info

[![Try on Apify](https://img.shields.io/badge/Try_on-Apify_Store-00C7B7?style=for-the-badge&logo=apify)](https://apify.com/george.the.developer/influencer-marketing-intel)
[![GitHub](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/the-ai-entrepreneur-ai-hub/influencer-marketing-finder)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

---

## Overview

Influencer Marketing Intel finds relevant influencers across social platforms, analyzes their engagement rates, audience demographics, and content performance. Get actionable data for informed partnership decisions including estimated rates, contact information, and audience overlap analysis across Instagram, TikTok, YouTube, and Twitter.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white) ![Crawlee](https://img.shields.io/badge/Crawlee-00C7B7?style=flat&logo=apify&logoColor=white) ![Puppeteer](https://img.shields.io/badge/Puppeteer-40B5A4?style=flat&logo=puppeteer&logoColor=white) ![Apify](https://img.shields.io/badge/Apify_SDK-00C7B7?style=flat&logo=apify&logoColor=white)

---

## Architecture

```mermaid
graph LR
    A["Input: Niche / Platform"] --> B["Crawlee Engine"]
    B --> C["Social Platforms"]
    C --> D["Data Extraction"]
    D --> E["Clean & Structure"]
    E --> F["Output: JSON/CSV"]

    style A fill:#F5C542,stroke:#D4A017,color:#1a1a2e
    style B fill:#6366f1,stroke:#4338ca,color:#ffffff
    style C fill:#f97316,stroke:#c2410c,color:#ffffff
    style D fill:#8b5cf6,stroke:#6d28d9,color:#ffffff
    style E fill:#06b6d4,stroke:#0891b2,color:#ffffff
    style F fill:#34d399,stroke:#065f46,color:#1a1a2e
```

---

## How It Works

```mermaid
sequenceDiagram
    participant U as User
    participant A as Influencer Marketing Intel
    participant T as Social Platforms
    participant D as Apify Dataset

    U->>A: Provide input (Niche / Platform)
    A->>A: Validate & configure
    A->>T: Navigate & extract data
    T-->>A: Raw HTML / JSON
    A->>A: Parse, clean & deduplicate
    A->>D: Store structured results
    D-->>U: Download JSON / CSV / Excel
```

**Step-by-step:**

1. **Input Validation** — Your configuration is validated and the scraping session is initialized with optimal proxy settings
2. **Smart Crawling** — Crawlee manages request queues, retries, and proxy rotation automatically for maximum reliability
3. **Data Extraction** — Structured data is parsed from each page using optimized selectors and anti-detection measures
4. **Deduplication** — Results are deduplicated and cleaned to ensure high data quality with no duplicates
5. **Output Delivery** — Clean, structured data is saved to your Apify dataset for download or API access

---

## Input Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `platform` | `String` | Platform: instagram, tiktok, youtube, twitter |
| `niche` | `String` | Industry niche (e.g., fitness, tech) |
| `minFollowers` | `Number` | Minimum follower count |
| `maxFollowers` | `Number` | Maximum follower count |
| `location` | `String` | Geographic location filter |

### Input Example

```json
{
  "platform": "instagram",
  "niche": "fitness",
  "minFollowers": 10000,
  "maxFollowers": 500000,
  "location": "United States"
}
```

---

## Output Fields

| Field | Type | Description |
|-------|------|-------------|
| `username` | `String` | Influencer handle |
| `platform` | `String` | Social platform |
| `followers` | `Number` | Total followers |
| `engagementRate` | `Number` | Avg engagement rate % |
| `avgLikes` | `Number` | Average likes per post |
| `avgComments` | `Number` | Average comments per post |
| `niche` | `String` | Content category |
| `email` | `String` | Contact email if available |
| `estimatedRate` | `String` | Estimated sponsored rate |

### Output Example

```json
{
  "username": "@fitness_pro",
  "platform": "instagram",
  "followers": 125000,
  "engagementRate": 4.8,
  "avgLikes": 6000,
  "avgComments": 185,
  "niche": "Fitness & Wellness",
  "email": "collab@fitnesspro.com",
  "estimatedRate": "$500-$1,200/post"
}
```

---

## Use Cases

- **Brand Campaigns** — Find micro and macro influencers matching your brand demographics and budget
- **Competitor Monitoring** — Track which influencers your competitors partner with
- **Agency Prospecting** — Build curated influencer databases for marketing agency clients
- **Market Research** — Analyze influencer landscape and pricing trends in specific niches

---

## Data Flow

```mermaid
flowchart TD
    subgraph Input
        A["Niche / Platform"] --> B[Proxy Configuration]
        B --> C[Max Results & Filters]
    end
    subgraph Processing
        D[Smart Request Queue] --> E[Anti-Bot Handling]
        E --> F[Data Extraction]
        F --> G[Deduplication & Cleaning]
    end
    subgraph Output
        H[JSON Dataset] --> I[CSV Export]
        I --> J[API Access]
    end
    Input --> Processing --> Output

    style A fill:#F5C542,stroke:#D4A017,color:#1a1a2e
    style G fill:#06b6d4,stroke:#0891b2,color:#ffffff
    style J fill:#34d399,stroke:#065f46,color:#1a1a2e
```

---

## Pricing

This actor uses Apify's **Pay-Per-Event** pricing. You only pay for what you use.

| Event | Price | Description |
|-------|-------|-------------|
| `profile-analyzed` | $0.005 | Per influencer profile analyzed |
| `search-executed` | $0.01 | Per niche/platform search |

> Free tier available on Apify. No credit card required to start.

---

## Getting Started

### Run on Apify Console

1. Go to [Influencer Marketing Intel on Apify Store](https://apify.com/george.the.developer/influencer-marketing-intel)
2. Click **"Try for free"**
3. Configure your input parameters
4. Click **"Start"** and wait for results
5. Download your data as JSON, CSV, or Excel

### Run via API

```bash
curl -X POST "https://api.apify.com/v2/acts/george.the.developer~influencer-marketing-intel/runs" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -d '{"platform":"instagram","niche":"fitness","minFollowers":10000,"maxFollowers":500000,"location":"United States"}'
```

### Run with Python

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("george.the.developer/influencer-marketing-intel").call(
    run_input={
    "platform": "instagram",
    "niche": "fitness",
    "minFollowers": 10000,
    "maxFollowers": 500000,
    "location": "United States"
}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Node.js** | Runtime environment |
| **Crawlee** | Web scraping and crawling framework |
| **Puppeteer** | Browser automation for JavaScript-rendered pages |
| **Apify SDK** | Actor lifecycle, storage, and proxy management |

---

## Related Actors

More data extraction tools by [George The Developer](https://apify.com/george.the.developer):

- [Reddit Scraper Pro](https://apify.com/george.the.developer/reddit-scraper-pro) — Extract posts, comments, user profiles, and subreddit data from Reddit at scale 
- [AI Training Data Scraper](https://apify.com/george.the.developer/ai-training-data-scraper) — Collect structured, clean datasets from the web purpose-built for training machi
- [Google Maps Leads & Website Audit](https://apify.com/george.the.developer/google-maps-leads-website-audit) — Extract business leads from Google Maps with automated website audits for contac
- [App Review Pain Miner](https://apify.com/george.the.developer/app-review-pain-miner) — Extract and analyze app store reviews to discover user pain points, feature requ
- [TikTok Shop Affiliate Sales Scraper](https://apify.com/george.the.developer/tiktok-shop-affiliate-sales-scraper) — Extract TikTok Shop products, affiliate commissions, sales volumes, and trending

[View all actors on Apify Store >>>](https://apify.com/george.the.developer)

---

## Support

- **Apify Store**: [https://apify.com/george.the.developer/influencer-marketing-intel](https://apify.com/george.the.developer/influencer-marketing-intel)
- **GitHub Issues**: [Report a bug](https://github.com/the-ai-entrepreneur-ai-hub/influencer-marketing-finder/issues)
- **Author**: [George The Developer](https://apify.com/george.the.developer)

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

*Built with Crawlee and the Apify SDK by [George The Developer](https://apify.com/george.the.developer). Star this repo if you find it useful!*
