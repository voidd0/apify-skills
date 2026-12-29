# App stores and extension marketplaces: Actor index

Every Actor below is public on the Apify Store. The example input is the one on its Store page, run every day by Apify's own test; output fields are the Actor's overview columns.

## App Store Reviews Scraper: Ratings and Reviews by Country

- Actor ID: `v0iddo/app-store-reviews-tracker`
- Store page: https://apify.com/v0iddo/app-store-reviews-tracker
- Price: $0.09 per 1,000 results, nothing per run

Scrape Apple App Store reviews and ratings for any iOS app, storefront by storefront.

Example input:

```json
{
  "appIds": [
    "389801252",
    "544007664"
  ]
}
```

Output fields: `appName`, `country`, `rating`, `title`, `body`, `date`, `storefrontRating`, `storefrontRatingCount`, `stars5`, `stars1`, `url`

## Google Play App Details Scraper

- Actor ID: `v0iddo/google-play-scraper`
- Store page: https://apify.com/v0iddo/google-play-scraper
- Price: $0.50 per 1,000 results, nothing per run

Google Play scraper for app details by package name, link, search word or developer: rating, star counts, exact installs, price, genre, chart place, last update, full description, screenshots, similar apps and up to 20 reviews of each app.

Example input:

```json
{
  "apps": [
    "com.whatsapp",
    "com.spotify.music",
    "com.duolingo",
    "com.budget.tracker_app",
    "com.google.android.apps.maps"
  ],
  "reviewsPerApp": 5,
  "maxItems": 1000
}
```

Output fields: `appId`, `title`, `developer`, `rating`, `ratingsCount`, `installs`, `installsExact`, `chartRank`, `price`, `free`, `genre`, `contentRating`, `updated`, `version`, `url`, `icon`

## App Store Developer Scraper: All Apps by Developer

- Actor ID: `v0iddo/itunes-developer-portfolio`
- Store page: https://apify.com/v0iddo/itunes-developer-portfolio
- Price: $2.38 per 1,000 results, nothing per run

Pull every app under an Apple App Store developer identifier (artistId).

Example input:

```json
{
  "artistIds": [
    "284882218"
  ]
}
```

Output fields: `snapshotAt`, `country`, `appId`, `appName`, `artistId`, `developerName`, `price`, `ratingValue`, `ratingCount`, `version`, `lastVersionReleaseAt`, `primaryGenre`

## App Store Top Charts Scraper: Ranks by Country

- Actor ID: `v0iddo/app-store-top-charts`
- Store page: https://apify.com/v0iddo/app-store-top-charts
- Price: $0.10 per 1,000 results, nothing per run

Pull the Apple App Store top charts of paid apps and apps at no cost for any storefront country, up to 100 apps per chart.

Example input:

```json
{
  "chartTypes": [
    "topfreeapplications",
    "toppaidapplications"
  ],
  "countries": [
    "us",
    "gb"
  ]
}
```

Output fields: `rank`, `trackName`, `artistName`, `price`, `currency`, `rating`, `ratingCount`, `chart`, `country`, `appUrl`, `chartUpdatedAt`, `snapshotAt`

## iOS App Scraper: App Store Details, Developer Apps, Charts

- Actor ID: `v0iddo/app-store-app-metadata`
- Store page: https://apify.com/v0iddo/app-store-app-metadata
- Price: $0.41 per 1,000 results, nothing per run

iOS app scraper for the Apple App Store: app details, all apps of a developer, similar apps, search results, top charts and reviews by country.

Example input:

```json
{
  "appIds": [
    "389801252",
    "6448311069"
  ],
  "maxItems": 20,
  "maxReviewsPerApp": 20,
  "queries": [
    "meditation",
    "habit tracker"
  ]
}
```

Output fields: `type`, `country`, `appId`, `trackName`, `appName`, `rank`, `price`, `averageUserRating`, `userRatingCount`, `rating`, `ratingCount`, `title`

## Android App Metadata Scraper: Google Play Details, Ratings

- Actor ID: `v0iddo/google-play-app-metadata`
- Store page: https://apify.com/v0iddo/google-play-app-metadata
- Price: $0.50 per 1,000 results, nothing per run

Snapshot Android app metadata from Google Play for any package name, in any country.

Example input:

```json
{
  "packageNames": [
    "com.instagram.android",
    "com.openai.chatgpt"
  ]
}
```

Output fields: `snapshotAt`, `packageName`, `country`, `language`, `name`, `description`, `applicationCategory`, `operatingSystem`, `contentRating`, `developerName`, `developerUrl`, `imageUrl`

## Chrome Web Store Scraper: Extension Details and Ratings

- Actor ID: `v0iddo/chrome-webstore-extensions`
- Store page: https://apify.com/v0iddo/chrome-webstore-extensions
- Price: $0.50 per 1,000 results, nothing per run

Snapshot Chrome Web Store extension metadata via the public listing page.

Example input:

```json
{
  "extensionIds": [
    "bfbmjmiodbnnpllbbbfblcplfjjepjdn"
  ]
}
```

Output fields: `extensionId`, `snapshotAt`, `name`, `description`, `ratingValue`, `ratingCount`, `developerName`, `imageUrl`, `userCount`, `version`, `updatedAt`, `storeUrl`

## Steam Game Reviews Scraper

- Actor ID: `v0iddo/steam-game-reviews`
- Store page: https://apify.com/v0iddo/steam-game-reviews
- Price: $1.00 per 1,000 results, nothing per run

Scrape Steam player reviews by App ID.

Example input:

```json
{
  "appid": [
    "730",
    "570",
    "1086940"
  ],
  "maxReviewsPerApp": 20
}
```

Output fields: `appid`, `app_name`, `recommendationid`, `voted_up`, `review_text`, `date_posted`, `hours_on_record`, `votes_up`, `votes_funny`, `awards`, `comment_count`, `author_num_games_owned`

## VS Code Extension Scraper: Open VSX Registry Metadata

- Actor ID: `v0iddo/vscode-marketplace-extensions`
- Store page: https://apify.com/v0iddo/vscode-marketplace-extensions
- Price: $1.00 per 1,000 results, nothing per run

Fetches extension metadata (downloads, version, publisher, repo, license, tags, timestamps) from the Open VSX registry: the open marketplace used by VSCodium, Gitpod, Theia, Cursor.

Example input:

```json
{
  "extension_id": [
    "redhat/java",
    "ms-python/python",
    "dbaeumer/vscode-eslint"
  ]
}
```

Output fields: `extension_id`, `namespace`, `name`, `version`, `display_name`, `description`, `published_by`, `download_count`, `average_rating`, `review_count`, `published_at`, `license`

## JetBrains Marketplace Plugin Scraper

- Actor ID: `v0iddo/jetbrains-marketplace-plugins`
- Store page: https://apify.com/v0iddo/jetbrains-marketplace-plugins
- Price: $1.00 per 1,000 results, nothing per run

Scrape JetBrains Marketplace plugins by numeric ID: name, vendor, rating, downloads, description, link, preview, family.

Example input:

```json
{
  "plugin_id": [
    "164",
    "6610",
    "7973"
  ]
}
```

Output fields: `plugin_id`, `name`, `xml_id`, `link`, `description`, `vendor_name`, `rating`, `rating_votes`, `downloads`, `preview`, `family`
