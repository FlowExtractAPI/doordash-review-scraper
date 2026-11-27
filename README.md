**[DoorDash Reviews Scraper](https://apify.com/dz_omar/doordash-review-scraper?fpr=smcx63)** extracts **customer reviews from any DoorDash store** — **star ratings, review text, reviewer profiles, the items each customer ordered (with prices) and attached photos**. Paste a store URL and get one clean record per review.

Perfect for **restaurant owners**, **food-delivery analysts** and **market researchers** who need DoorDash review data without copying it by hand.

https://www.youtube.com/watch?v=q5PGi7bmdXw

## What does DoorDash Reviews Scraper do?

- **Review content** — full review text, star rating, verification status and submission time.
- **Reviewer identity** — display name, contributor tier (Local Expert, Emerging Expert), contribution count and profile URI.
- **Ordered items** — every menu item from the linked order, with name, price, image and upvote/downvote rating.
- **Review photos** — all attached photos, with UUID, upload time and the item they are tagged to.
- **Order linkage** — `order_uuid` ties each review to its order.
- **Moderation & quality** — `moderation_status` and `quality_rating_v2` as returned by DoorDash.

### What data can you extract from DoorDash reviews?

| Category | Fields |
|---|---|
| Review | `review_id`, `num_stars`, `review_text`, `reviewed_at`, `is_verified`, `helpful_count` |
| Reviewer | `reviewer_name`, `reviewer_data` (badge, contributions, profile URI, ID) |
| Order | `items` (name, price, image, vote rating, orderability), `order_uuid`, `tagged_item_ids` |
| Photos | `review_photo_details` (URL, UUID, upload time, tagged item) |
| Metadata | `store_id`, `experience`, `review_source`, `moderation_status`, `quality_rating_v2`, `_scrapedAt` |

### Why use DoorDash Reviews Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **proxy rotation** without managing infrastructure.

## How to scrape DoorDash reviews

1. Open [DoorDash Reviews Scraper](https://apify.com/dz_omar/doordash-review-scraper?fpr=smcx63) in Apify Console.
2. Open a store on doordash.com and copy its URL.
3. Paste it into **Start URLs** (add several stores if you like).
4. Set **Max reviews** per store (start small: `10`; `0` fetches every available review).
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape DoorDash reviews?

Runs are billed through your Apify plan. Start with `maxReviews: 10` to see the cost of a run in the Console before scaling up. Any change to the pricing is shown in the Apify Store before you run.

## Input and output examples

### Input

```json
{
  "startUrls": [
    { "url": "https://www.doordash.com/store/freds-20919" },
    { "url": "https://www.doordash.com/store/shake-shack-12345" }
  ],
  "maxReviews": 100
}
```

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `startUrls` | array | ✅ | — | One or more direct DoorDash store URLs |
| `maxReviews` | integer | ❌ | 10 | Max reviews per store. `0` fetches all available reviews |

| URL format | Example |
|------|-------------|
| Store with slug | `https://www.doordash.com/store/freds-manhattan-20919` |
| Store by numeric ID | `https://www.doordash.com/store/20919` |
| Full store URL | `https://www.doordash.com/store/20919?cursor=...` |

Only direct store URLs are accepted. For search-based store discovery use the [DoorDash Scraper](https://apify.com/dz_omar/doordash-scraper?fpr=smcx63).

### Output

One record per review, identified by `record_type: "review"`:

```json
{
  "record_type": "review",
  "store_id": "20919",
  "review_id": "4e36ee56-a322-4ca6-984f-ed0f75223cb7",
  "reviewer_name": "Hope T",
  "reviewer_display_name": "Hope T",
  "num_stars": 5,
  "review_text": "Fred's makes some of the best Burgers I've ever had in this city. Two juicy patties are so filling and fresh every time I get it delivered. One of my faves to grab for lunch.",
  "reviewed_at": "2025-06-06T22:30:08.047245Z",
  "is_verified": true,
  "tagged_item_ids": [],
  "items": [
    {
      "id": "49793295",
      "name": "Burger Stack",
      "price": {
        "unit_amount": 1375,
        "currency": "USD",
        "display_string": "$13.75"
      },
      "image": {
        "url": "https://img.cdn4dd.com/..."
      },
      "rating_info": {
        "rating_type": "RATING_TYPE_VOTE_RATING",
        "rating_value": "RATING_VALUE_UPVOTE"
      },
      "orderability_info": {
        "orderable": true,
        "orderable_path": [{ "menu_id": "530519", "category_id": "6213939" }]
      }
    }
  ],
  "reviewer_data": {
    "display_name": "Hope T",
    "description": "Local Expert • 21 contributions",
    "profile_image": { "url": "" },
    "id": "29224299",
    "creator_profile_status_icon": "local_expert_fill_16",
    "creator_profile_uri": "/consumer/profile/29224299"
  },
  "review_photo_details": [
    {
      "photo_url": "https://img.cdn4dd.com/u/media/ac42dc72-003a-48c1-b679-66b4806f558a-npp.jpg",
      "photo_uuid": "ac42dc72-003a-48c1-b679-66b4806f558a",
      "created_at": "2025-06-06T22:30:08.340983Z",
      "photo_tagged_items": [
        {
          "item_id": "49793295",
          "item_name": "Burger Stack",
          "price": { "display_string": "$13.75" }
        }
      ]
    }
  ],
  "order_uuid": "96cba90a-6f4e-44d5-ba42-007d3a3a9efe",
  "experience": "DOORDASH",
  "review_source": "DOORDASH",
  "consumer_review_source": "CONSUMER_REVIEW_SOURCE_DOORDASH",
  "helpful_count": "0",
  "marked_helpful": false,
  "moderation_status": "MODERATION_STATUS_APPROVED",
  "quality_rating_v2": 3,
  "_source": "doordash-review-scraper",
  "_scrapedAt": "2026-05-24T21:05:34.717Z"
}
```

### Field reference

| Field | Type | Description |
|-------|------|-------------|
| `record_type` | string | Always `"review"` |
| `store_id` | string | DoorDash store identifier |
| `review_id` | string | UUID of this review. Mirrors `consumer_review_uuid` |
| `consumer_review_uuid` | string | Canonical DoorDash review UUID |
| `reviewer_name` | string | Reviewer display name |
| `reviewer_display_name` | string | Display name as shown in the review UI |
| `num_stars` | integer | Star rating (1–5) |
| `review_text` | string | Full plain-text review body |
| `reviewed_at` | string | ISO 8601 UTC time of submission |
| `is_verified` | boolean | True when the review is tied to a confirmed order |
| `tagged_item_ids` | array | Item IDs tagged in the review. Often empty |
| `items` | array | Menu items in the linked order — name, price, image, vote rating, orderability path |
| `reviewer_data` | object | Reviewer profile — display name, contributor badge, profile URI, internal ID |
| `review_photo_details` | array | Attached photos with UUID, time and tagged item. Absent when there are no photos |
| `order_uuid` | string | UUID of the linked order |
| `experience` | string | Platform experience type, e.g. `"DOORDASH"` |
| `review_source` | string | Platform that originated the review, e.g. `"DOORDASH"` |
| `consumer_review_source` | string | Enum for the consumer review origin |
| `helpful_count` | string | Users who marked the review helpful |
| `marked_helpful` | boolean | Whether the current viewer marked it helpful |
| `moderation_status` | string | Moderation outcome, e.g. `"MODERATION_STATUS_APPROVED"` |
| `quality_rating_v2` | integer | DoorDash internal quality score |
| `_source` | string | Always `"doordash-review-scraper"` |
| `_scrapedAt` | string | ISO 8601 time the record was scraped |

### Dataset views

| View | Fields |
|------|--------|
| ⭐ **Review overview** | store ID, review ID, reviewer, stars, text, reviewed at, verified, moderation status, helpful count, scraped at |
| 🍔 **Ordered items** | store ID, review ID, reviewer, stars, item photo, item name, price, item vote, orderable |
| 👤 **Reviewer profiles** | display name, badge, reviewer ID, profile URI, stars, reviewed at, experience, source, order UUID |
| 📸 **Review photos** | store ID, review ID, reviewer, photo, photo UUID, uploaded at, tagged item name and price |

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[DoorDash Scraper](https://apify.com/dz_omar/doordash-scraper?fpr=smcx63)** | DoorDash stores, full menus, featured items, delivery fees & customer reviews |
| **[Etsy Product & Reviews Scraper](https://apify.com/dz_omar/etsy-product-reviews-scraper?fpr=smcx63)** | Full Etsy product data from any URL plus buyer reviews with rating & media filters |
| **[Shopee Reviews Scraper](https://apify.com/dz_omar/shopee-reviews-scraper?fpr=smcx63)** | Photos, Videos & Star-Rating Filters |
| **[TikTok Shop Reviews Scraper](https://apify.com/dz_omar/tiktok-shop-reviews-scraper?fpr=smcx63)** | 16 Markets, Photos & Ratings |
| **[Etsy Search Scraper](https://apify.com/dz_omar/etsy-search-scraper?fpr=smcx63)** | Filters & 1,000+ Results |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Do I need a DoorDash account?

No. The Actor reads publicly visible reviews from a store URL — no login and no cookies.

### Why are some stores returning no reviews?

Not every store has public reviews; if a store has none, no records are pushed for it. Review counts on the store page can also differ from what the reviews feed returns. Set `maxReviews: 0` to fetch every available review.

### Why is `review_photo_details` missing on some reviews?

The field is absent (not null) when the reviewer uploaded no photos. `rating_info` inside `items` can be an empty object when the reviewer did not vote on individual items.

### Can I scrape search results or a whole city?

Not with this Actor — it takes direct store URLs. Use the [DoorDash Scraper](https://apify.com/dz_omar/doordash-scraper?fpr=smcx63) to discover stores by search.

### Is it legal to scrape DoorDash reviews?

The Actor extracts publicly available data. Comply with DoorDash's Terms of Service and data-protection laws (GDPR, CCPA) and use the data responsibly. This is not legal advice.

### Can I use DoorDash Reviews Scraper in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — reviews visible to any visitor, no login, no cookies.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by DoorDash is implied.

---

*DoorDash Reviews Scraper — by FlowExtract API. Turn any website into structured data.*
