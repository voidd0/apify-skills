# Papers, articles, newsletters and podcasts: Actor index

Every Actor below is public on the Apify Store. The example input is the one on its Store page, run every day by Apify's own test; output fields are the Actor's overview columns.

## News Article Scraper

- Actor ID: `v0iddo/news-scraper`
- Store page: https://apify.com/v0iddo/news-scraper
- Price: $2.12 per 1,000 results, nothing per run

News scraper for articles from any publisher.

Example input:

```json
{
  "feedUrls": [
    "https://www.nasa.gov/news-release/feed/"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `publishedAt`, `siteName`, `section`, `language`, `wordCount`, `paywalled`, `url`, `topImage`

## Substack Scraper: Newsletter Posts by Publication

- Actor ID: `v0iddo/substack-newsletter-posts`
- Store page: https://apify.com/v0iddo/substack-newsletter-posts
- Price: $1.06 per 1,000 results, nothing per run

Substack scraper for newsletter posts.

Example input:

```json
{
  "newsletters": [
    "on.substack.com",
    "astralcodexten",
    "www.slowboring.com"
  ]
}
```

Output fields: `newsletter`, `newsletterTitle`, `title`, `link`, `author`, `pubDate`, `summary`

## Substack Scraper

- Actor ID: `v0iddo/substack-scraper`
- Store page: https://apify.com/v0iddo/substack-scraper
- Price: $0.85 per 1,000 results, nothing per run

Substack scraper for newsletters, posts and comments: find newsletters by keyword or category with subscriber count, subscription price and description, read the posts of any publication with reactions, word count and full text, and the comments under each post.

Example input:

```json
{
  "publications": [
    "on.substack.com"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `subtitle`, `date`, `audience`, `reactions`, `comments`, `wordCount`, `section`, `url`, `isNew`, `firstSeenAt`

## Crossref Scraper: Recent Publications by Query

- Actor ID: `v0iddo/crossref-recent-publications`
- Store page: https://apify.com/v0iddo/crossref-recent-publications
- Price: $0.20 per 1,000 results, nothing per run

For each query, pull recent works from Crossref's public REST API with a server-side date filter.

Example input:

```json
{
  "queries": [
    "climate change adaptation",
    "battery recycling"
  ],
  "maxResultsPerQuery": 20
}
```

Output fields: `doi`, `title`, `type`, `subtype`, `publisher`, `container`, `shortContainer`, `issn`, `isbn`, `authors`, `authorCount`, `published`
