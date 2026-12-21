# Web pages, documents and media files: Actor index

Every Actor below is public on the Apify Store. The example input is the one on its Store page, run every day by Apify's own test; output fields are the Actor's overview columns.

## Google Maps Scraper: Business Listings, Phone, Hours, Place ID

- Actor ID: `v0iddo/google-maps-scraper`
- Store page: https://apify.com/v0iddo/google-maps-scraper
- Price: $2.50 per 1,000 results, nothing per run

Google Maps scraper for business listings by keyword and city, Maps links or Place IDs: category, address, phone, website, opening hours, rating, review count, coordinates and place ID.

Example input:

```json
{
  "searchQueries": [
    "coffee shop"
  ],
  "location": "Berlin",
  "language": "en",
  "maxItems": 20
}
```

Output fields: `name`, `category`, `address`, `city`, `rating`, `reviewsCount`, `phone`, `website`, `latitude`, `longitude`, `permanentlyClosed`, `placeId`, `url`

## Instagram Profile Scraper: Followers, Posts, Engagement

- Actor ID: `v0iddo/instagram-profile-scraper`
- Store page: https://apify.com/v0iddo/instagram-profile-scraper
- Price: $1.00 per 1,000 results, nothing per run

Instagram profile scraper for public accounts, no login or cookies: one row for each username with exact followers, posts count, verified badge and picture, the 6 latest posts with likes and comments, and the engagement rate.

Example input:

```json
{
  "usernames": [
    "@natgeo",
    "@adidas",
    "@lego"
  ],
  "maxItems": 20
}
```

Output fields: `username`, `fullName`, `followers`, `postsCount`, `isVerified`, `engagementRate`, `avgLikes`, `avgComments`, `lastPostAt`, `url`

## Instagram Reels Transcript Scraper: Video to Text, SRT

- Actor ID: `v0iddo/instagram-reels-transcript-scraper`
- Store page: https://apify.com/v0iddo/instagram-reels-transcript-scraper
- Price: $43.09 per 1,000 results, nothing per run

Instagram reels transcript scraper: speech to text for public reels and video posts by link, or the latest videos of an account, without login.

Example input:

```json
{
  "reelUrls": [
    "https://www.instagram.com/reel/Dg5XjFpR_aj/",
    "https://www.instagram.com/reel/Dg6WScCy448/"
  ],
  "maxItems": 2
}
```

Output fields: `url`, `ownerUsername`, `transcript`, `language`, `videoDurationSeconds`, `likes`, `views`, `note`

## Instagram Post Details Scraper: Likes, Comments, Views

- Actor ID: `v0iddo/instagram-post-details-scraper`
- Store page: https://apify.com/v0iddo/instagram-post-details-scraper
- Price: $1.00 per 1,000 results, nothing per run

Instagram post details scraper for links of public posts and reels, no login or cookies: likes, comments count, video views, caption, hashtags, mentions, music, pictures and video link, and the owner with followers and engagement rate.

Example input:

```json
{
  "postUrls": [
    "https://www.instagram.com/p/Dg3IKoGA0Rs/",
    "https://www.instagram.com/reel/DgvENhohMuK/",
    "https://www.instagram.com/p/Dg28O9NABYH/"
  ],
  "maxItems": 20
}
```

Output fields: `url`, `ownerUsername`, `type`, `likes`, `comments`, `views`, `engagementRate`, `createdAt`, `caption`, `imageUrl`

## Website Content Crawler

- Actor ID: `v0iddo/website-content-crawler`
- Store page: https://apify.com/v0iddo/website-content-crawler
- Price: $2.29 per 1,000 results, nothing per run

Crawls any public website from a start URL, follows internal links up to a set depth, and extracts title, breadcrumbs, clean text body, and word count.

Example input:

```json
{
  "startUrls": [
    "https://docs.python.org/3/library/"
  ],
  "maxDepth": 1,
  "maxPagesPerUrl": 15,
  "maxItems": 20
}
```

Output fields: `url`, `title`, `h1`, `breadcrumbs`, `description`, `textContent`, `wordCount`, `depth`

## TikTok Profile Scraper: Followers, Likes, Bio, Videos

- Actor ID: `v0iddo/tiktok-profile-scraper`
- Store page: https://apify.com/v0iddo/tiktok-profile-scraper
- Price: $1.00 per 1,000 results, nothing per run

TikTok profile scraper for public accounts, no login or cookies: one row for each username with exact followers, likes and videos count, bio and its link, verified badge, category, and the latest videos with views and the average views.

Example input:

```json
{
  "usernames": [
    "@lego",
    "@nasa",
    "@gordonramsayofficial"
  ],
  "maxItems": 20
}
```

Output fields: `username`, `nickname`, `followers`, `likes`, `videosCount`, `isVerified`, `avgViews`, `viewRate`, `lastVideoAt`, `bio`, `url`

## YouTube Channel Scraper: Videos, Shorts, Live, Subscribers

- Actor ID: `v0iddo/youtube-channel-scraper`
- Store page: https://apify.com/v0iddo/youtube-channel-scraper
- Price: $0.85 per 1,000 results, nothing per run

YouTube channel scraper for public channels and playlists, no login or cookies: one row for each channel (subscribers, videos, views, country, links) and its videos, Shorts or live streams, newest, popular or oldest first.

Example input:

```json
{
  "channels": [
    "@Apify"
  ],
  "maxVideosPerSource": 5,
  "maxItems": 20
}
```

Output fields: `type`, `title`, `channelName`, `subscribers`, `views`, `publishedText`, `duration`, `videosCount`, `country`, `url`

## Similarweb Scraper: Top Websites by Category

- Actor ID: `v0iddo/similarweb-scraper`
- Store page: https://apify.com/v0iddo/similarweb-scraper
- Price: $1.70 per 1,000 results, nothing per run

Similarweb scraper for top websites rankings by category: global rank, domain, category, rank change, average visit duration, pages per visit, and bounce rate.

Example input:

```json
{
  "categorySlugs": [
    "",
    "computers-electronics-and-technology",
    "arts-and-entertainment"
  ],
  "maxItems": 20
}
```

Output fields: `rank`, `domain`, `category`, `categorySlug`, `rankingList`, `rankChange`, `avgVisitDuration`, `avgVisitDurationSeconds`, `pagesPerVisit`, `bounceRate`, `url`

## Website Screenshot Generator: URL to PNG, JPEG or WEBP

- Actor ID: `v0iddo/url-screenshot`
- Store page: https://apify.com/v0iddo/url-screenshot
- Price: $1.60 per 1,000 results, nothing per run

Capture a public web page as a PNG, JPEG or WEBP image: any viewport size, full page, retina scaling, optional cookie-banner hiding.

Example input:

```json
{
  "url": "https://example.com"
}
```

Output fields: `index`, `file_url`, `filename`, `mime`, `bytes`, `credits`, `ms`

## TikTok Video Scraper: Views, Likes, Comments, Shares

- Actor ID: `v0iddo/tiktok-video-scraper`
- Store page: https://apify.com/v0iddo/tiktok-video-scraper
- Price: $1.00 per 1,000 results, nothing per run

TikTok video scraper for links of public videos and photo posts, or the latest videos of an account, without login or cookies: views, likes, comments, shares, saves, caption, hashtags, sound, length, commercial content label and engagement rate.

Example input:

```json
{
  "videoUrls": [
    "https://www.tiktok.com/@lego/video/7711737614746832158",
    "https://www.tiktok.com/@nasa/video/7715524278552235278",
    "https://www.tiktok.com/@gordonramsayofficial/video/7712609127603703062"
  ],
  "maxItems": 20
}
```

Output fields: `url`, `username`, `caption`, `views`, `likes`, `comments`, `shares`, `saves`, `engagementRate`, `createdAt`, `durationSeconds`

## TikTok Transcript Scraper: Video to Text, SRT, Stats

- Actor ID: `v0iddo/tiktok-transcript-scraper`
- Store page: https://apify.com/v0iddo/tiktok-transcript-scraper
- Price: $1.50 per 1,000 results, nothing per run

TikTok transcript scraper: the speech of public videos as text, by link or for the latest videos of an account, without login.

Example input:

```json
{
  "videoUrls": [
    "https://www.tiktok.com/@bbcnews/video/7718803663984053526",
    "https://www.tiktok.com/@mrbeast/video/7714042816300584223"
  ],
  "maxItems": 2
}
```

Output fields: `url`, `username`, `transcript`, `language`, `durationSeconds`, `views`, `likes`, `note`

## Google Trends Scraper: Trending Now by Country

- Actor ID: `v0iddo/google-trends-trending-now`
- Store page: https://apify.com/v0iddo/google-trends-trending-now
- Price: $0.80 + $0.004/start per 1,000 results

Google Trends scraper for the Trending Now list, many countries in one run: every trend with the search volume Google states, increase in percent, start time, related queries, category and news links, for the past 4, 24 or 48 hours or 7 days.

Example input:

```json
{
  "geos": [
    "US"
  ],
  "hours": "24",
  "includeNews": true,
  "maxItems": 20
}
```

Output fields: `trend`, `geo`, `searchVolumeText`, `increasePercent`, `startedAt`, `active`, `category`, `relatedQueries`, `news`, `trendUrl`

## Audio Transcription: Speech to Text, Audio to Text, Whisper

- Actor ID: `v0iddo/audio-transcription`
- Store page: https://apify.com/v0iddo/audio-transcription
- Price: $6.00 per 1,000 results, nothing per run

Audio transcription with Whisper: speech to text from audio and video files and podcast episodes, with timestamps and SRT or VTT subtitles.

Example input:

```json
{
  "mediaUrls": [
    "https://upload.wikimedia.org/wikipedia/commons/5/50/Jfk_rice_university_we_choose_to_go_to_the_moon.ogg"
  ],
  "maxMinutesPerFile": 8,
  "maxItems": 1
}
```

Output fields: `fileName`, `episodeTitle`, `language`, `durationSeconds`, `billedMinutes`, `wordCount`, `text`, `mediaUrl`

## Image to Text OCR: Read Text from Photos, Screenshots, Scans

- Actor ID: `v0iddo/image-to-text-ocr`
- Store page: https://apify.com/v0iddo/image-to-text-ocr
- Price: $4.90 per 1,000 results, nothing per run

Image to text OCR for photos, screenshots, receipts, signs and scanned pages: the text of each image with its confidence and size, and every word with its box when asked.

Example input:

```json
{
  "imageUrls": [
    "https://upload.wikimedia.org/wikipedia/commons/f/f4/LibreOffice_7.2.4.1_Writer_screenshot.png",
    "https://upload.wikimedia.org/wikipedia/commons/2/2e/British_Library_business_card.jpg",
    "https://upload.wikimedia.org/wikipedia/commons/c/c6/2_pages_of_New_England_Primer%2C_1773%2C_with_illus._of_letters_G_through_S%3B_illus._and_text_have_been_hand_colored._LCCN2002708440.jpg"
  ],
  "maxItems": 3
}
```

Output fields: `imageUrl`, `text`, `confidence`, `wordCount`, `width`, `height`, `language`, `imageEvents`, `error`, `source`

## Bulk File Downloader and Image Downloader: Web Pages, PDFs

- Actor ID: `v0iddo/bulk-file-downloader`
- Store page: https://apify.com/v0iddo/bulk-file-downloader
- Price: $2.00 per 1,000 results, nothing per run

Bulk file downloader: saves the files of links, web pages, a CSV or Google Sheet, or another actor's dataset: images, video, audio, PDFs, documents, archives.

Example input:

```json
{
  "pageUrls": [
    "https://en.wikipedia.org/wiki/Hummingbird"
  ],
  "fileTypes": [
    "image"
  ],
  "maxItems": 20
}
```

Output fields: `fileUrl`, `fileName`, `fileType`, `fileBytes`, `imageWidth`, `imageHeight`, `altText`, `url`, `error`

## Telegram Channel Scraper: Posts, Views, Reactions

- Actor ID: `v0iddo/telegram-channel-scraper`
- Store page: https://apify.com/v0iddo/telegram-channel-scraper
- Price: $0.74 per 1,000 results, nothing per run

Telegram channel scraper for public channels: every post with its text, date, views, reactions, links, photos, videos, polls and forwarded source, plus the channel title, subscribers and description.

Example input:

```json
{
  "channels": [
    "telegram",
    "cointelegraph"
  ],
  "maxItems": 20
}
```

Output fields: `channel`, `postId`, `date`, `text`, `views`, `reactionsTotal`, `mediaType`, `forwardedFrom`, `url`

## Internshala Scraper

- Actor ID: `v0iddo/internshala-scraper`
- Store page: https://apify.com/v0iddo/internshala-scraper
- Price: $0.26 per 1,000 results, nothing per run

Internshala scraper for internships and fresher jobs on internshala.com: title, company, location, stipend, duration, work from home flag, and direct URL.

Example input:

```json
{
  "startUrls": [
    "https://internshala.com/internships/computer-science-internship/"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `title`, `company`, `location`, `workFromHome`, `stipend`, `duration`, `listingType`, `postedOn`, `url`

## Merge and Dedupe Datasets: Combine, Deduplicate, Clean Rows

- Actor ID: `v0iddo/merge-datasets`
- Store page: https://apify.com/v0iddo/merge-datasets
- Price: $0.40 + $0.005/start per 1,000 results

Merge datasets from Apify, plus JSON and CSV file links, into one and remove duplicates by chosen fields or the whole row.

Example input:

```json
{
  "fileUrls": [
    "https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/od/rates_of_exchange?format=csv&filter=record_date:eq:2024-12-31&fields=record_date,country_currency_desc,exchange_rate&sort=country_currency_desc&page[size]=300",
    "https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/od/rates_of_exchange?format=json&filter=record_date:eq:2025-03-31&fields=record_date,country_currency_desc,exchange_rate&sort=country_currency_desc&page[size]=300"
  ],
  "samplePerSource": 500,
  "dedupeFields": [
    "country_currency_desc"
  ],
  "keep": "last",
  "selectFields": [
    "country_currency_desc",
    "exchange_rate",
    "record_date"
  ],
  "maxItems": 20
}
```

Output fields: `country_currency_desc`, `exchange_rate`, `record_date`

## Threads Profile Scraper: Followers, Bio, Links, Posts

- Actor ID: `v0iddo/threads-profile-scraper`
- Store page: https://apify.com/v0iddo/threads-profile-scraper
- Price: $1.50 per 1,000 results, nothing per run

Threads profile scraper for public accounts, no login or cookies: one row for each username with followers, bio, links, verified badge and picture, up to 4 recent posts with likes, replies and reposts, and the average engagement of these posts.

Example input:

```json
{
  "usernames": [
    "@nike",
    "@natgeo",
    "@nasa"
  ],
  "maxItems": 20
}
```

Output fields: `username`, `fullName`, `followers`, `threadsCount`, `isVerified`, `avgLikes`, `engagementRate`, `lastPostAt`, `bio`, `url`

## Google Autocomplete Scraper: Keyword Suggestions

- Actor ID: `v0iddo/google-autocomplete-scraper`
- Store page: https://apify.com/v0iddo/google-autocomplete-scraper
- Price: $0.77 per 1,000 results, nothing per run

Google Autocomplete scraper for search suggestions of any keyword list, with position and relevance score.

Example input:

```json
{
  "keywords": [
    "running shoes"
  ],
  "expand": "alphabet",
  "maxItems": 20
}
```

Output fields: `seed`, `query`, `suggestion`, `position`, `relevance`, `type`, `language`, `country`

## Video Frame Extractor: Extract Frames from Video, Thumbnails

- Actor ID: `v0iddo/video-frame-extractor`
- Store page: https://apify.com/v0iddo/video-frame-extractor
- Price: $1.50 per 1,000 results, nothing per run

Extract still frames from video files as JPEG, PNG or WebP images with timecodes: one every N seconds, a number evenly spaced, exact times, one per scene or every keyframe, plus a contact sheet.

Example input:

```json
{
  "videoUrls": [
    "https://upload.wikimedia.org/wikipedia/commons/8/86/Modern_Times_trailer_%281936%29.webm"
  ],
  "mode": "count",
  "frameCount": 20,
  "maxItems": 20
}
```

Output fields: `imageUrl`, `timecode`, `frameNumber`, `kind`, `videoFile`, `imageWidth`, `imageHeight`, `videoDurationSeconds`

## Airbnb Rooms Scraper: Listing Details, Amenities, Ratings

- Actor ID: `v0iddo/airbnb-rooms-scraper`
- Store page: https://apify.com/v0iddo/airbnb-rooms-scraper
- Price: $1.70 per 1,000 results, nothing per run

Airbnb rooms scraper: paste listing links or IDs and get one row each with type, guests, beds by room, every amenity, house rules, rating with its six parts, review topics, coordinates and all photos.

Example input:

```json
{
  "roomUrls": [
    "https://www.airbnb.com/rooms/23391910",
    "https://www.airbnb.com/rooms/1195206575229724261"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `propertyType`, `location`, `guests`, `bedrooms`, `beds`, `bathrooms`, `rating`, `reviewsCount`, `amenities`, `photosCount`, `url`

## PDF Text Extractor: PDF to Text, OCR for Scanned PDFs

- Actor ID: `v0iddo/pdf-text-extractor`
- Store page: https://apify.com/v0iddo/pdf-text-extractor
- Price: $3.82 per 1,000 results, nothing per run

Extract the text of PDF files page by page, as plain text or as Markdown with headings, bold, lists and paragraphs, ready for LLM and search pipelines.

Example input:

```json
{
  "file_urls": [
    "https://www.irs.gov/pub/irs-pdf/fw9.pdf"
  ],
  "format": "markdown"
}
```

Output fields: `index`, `page_count`, `chars`, `pages`, `metadata`

## Snapchat Scraper: Spotlight, Highlights

- Actor ID: `v0iddo/snapchat-scraper`
- Store page: https://apify.com/v0iddo/snapchat-scraper
- Price: $1.69 + $0.001/start per 1,000 results

Snapchat scraper for public creator profiles: name, subscribers, bio, and the Spotlight stats of each video: views, likes, comments, shares, upload date, duration, thumbnail.

Example input:

```json
{
  "handles": [
    "daviddobrik",
    "kyliejenner"
  ],
  "includeHighlights": true,
  "maxItems": 20
}
```

Output fields: `handle`, `rowType`, `displayName`, `subscriberCount`, `isVerified`, `videoTitle`, `viewCount`, `likeCount`, `recommendCount`, `uploadDate`, `highlightTitle`, `snapCount`, `thumbnailUrl`, `url`, `mediaUrls`

## Hiring.Cafe Jobs Scraper

- Actor ID: `v0iddo/hiring-cafe-scraper`
- Store page: https://apify.com/v0iddo/hiring-cafe-scraper
- Price: $1.00 per 1,000 results, nothing per run

Hiring Cafe scraper for job listings from Hiring.Cafe: title, company, location, workplace type, seniority, job category, technical tools, requirements summary, visa sponsorship, and apply link.

Example input:

```json
{
  "workplaceType": "Any",
  "maxItems": 20
}
```

Output fields: `jobTitle`, `companyName`, `location`, `workplaceType`, `seniorityLevel`, `employmentType`, `yearlySalaryMin`, `yearlySalaryMax`, `jobCategory`, `technicalTools`, `applyUrl`, `url`

## Moz Top 500 Scraper: Domain Rankings

- Actor ID: `v0iddo/moz-scraper`
- Store page: https://apify.com/v0iddo/moz-scraper
- Price: $4.59 per 1,000 results, nothing per run

Scrape Moz's Top 500 Websites list: rank, root domain, DA score, and linking root domain count.

Example input:

```json
{
  "minDaScore": 0,
  "maxRank": 500,
  "maxItems": 20
}
```

Output fields: `rank`, `rootDomain`, `daScore`, `linkingRootDomains`, `externalUrl`, `url`

## Domain Availability Checker: Bulk RDAP

- Actor ID: `v0iddo/domain-availability-checker`
- Store page: https://apify.com/v0iddo/domain-availability-checker
- Price: $1.00 per 1,000 results, nothing per run

Domain availability checker for domains in bulk: one row per domain with available or registered, registrar, creation and expiry dates and days to expiry, straight from the registry that runs the TLD (RDAP).

Example input:

```json
{
  "domains": [
    "google.com",
    "github.com",
    "wikipedia.org",
    "python.org",
    "mozilla.org",
    "voiddo.com",
    "bbc.com",
    "example.net",
    "voiddo-availability-sample-7q3.com",
    "voiddo-availability-sample-7q3.org",
    "shop.github.com"
  ],
  "maxItems": 20
}
```

Output fields: `domain`, `available`, `status`, `registrar`, `expirationDate`, `daysToExpiry`, `registrationDate`, `note`

## Twitch Scraper: Channels, Live Streams, Clips, Videos and Kick

- Actor ID: `v0iddo/twitch-scraper`
- Store page: https://apify.com/v0iddo/twitch-scraper
- Price: $2.55 per 1,000 results, nothing per run

Twitch scraper for public channels, live streams, clips, videos and categories, no login: followers, live viewers, stream titles, categories, view counts, dates and links.

Example input:

```json
{
  "dataType": "channels",
  "channels": [
    "riotgames",
    "twitch"
  ],
  "maxItems": 20
}
```

Output fields: `type`, `channel`, `title`, `category`, `followers`, `viewers`, `views`, `createdAt`, `url`

## Y Combinator Scraper: Company Directory, Batch, Status

- Actor ID: `v0iddo/y-combinator-scraper`
- Store page: https://apify.com/v0iddo/y-combinator-scraper
- Price: $0.85 per 1,000 results, nothing per run

Y Combinator scraper for the public company directory: name, batch, status, industries, location, website, one liner, team size, open job count, and YC profile link.

Example input:

```json
{
  "companyUrls": [
    "https://www.ycombinator.com/companies/stripe",
    "https://www.ycombinator.com/companies/airbnb",
    "https://www.ycombinator.com/companies/dropbox",
    "https://www.ycombinator.com/companies/reddit",
    "https://www.ycombinator.com/companies/doordash",
    "https://www.ycombinator.com/companies/coinbase",
    "https://www.ycombinator.com/companies/instacart",
    "https://www.ycombinator.com/companies/gitlab",
    "https://www.ycombinator.com/companies/gusto",
    "https://www.ycombinator.com/companies/brex",
    "https://www.ycombinator.com/companies/zapier",
    "https://www.ycombinator.com/companies/razorpay"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `batch`, `status`, `industries`, `location`, `website`, `oneLiner`, `teamSize`, `jobCount`, `url`

## Image Converter: WEBP to PNG, PNG to JPG, JPG to WEBP, GIF

- Actor ID: `v0iddo/image-converter`
- Store page: https://apify.com/v0iddo/image-converter
- Price: $1.61 per 1,000 results, nothing per run

Convert and resize images between PNG, JPEG, WEBP, GIF, BMP, TIFF and ICO, with quality, fit modes, transparency handling and optional metadata stripping.

Example input:

```json
{
  "file_base64": "iVBORw0KGgoAAAANSUhEUgAAABgAAAAQCAYAAAAMJL+VAAAATUlEQVR42mOUX1z1n/UvEwOtMBMDjcHQt4AFl8TOpDSSDGqu2jTIfAADgTPm4U0lPbUhwzySBz4O1mckDVEfuM+bRVq5g8Oto6mIIAAA89w1GtnVjpwAAAAASUVORK5CYII=",
  "to": "webp",
  "width": 48,
  "quality": 90
}
```

Output fields: `index`, `file_url`, `filename`, `mime`, `bytes`, `credits`, `ms`

## SEO Audit Tool (On-Page Checker, Canonical, Alt Text)

- Actor ID: `v0iddo/seo-audit`
- Store page: https://apify.com/v0iddo/seo-audit
- Price: $6.80 per 1,000 results, nothing per run

On page SEO audit for any public web pages: title, meta description, headings, canonical, indexability, structured data types, image alt text, link counts and social tags, with a list of issues and a 0 to 100 score per page.

Example input:

```json
{
  "startUrls": [
    "https://www.python.org/",
    "https://docs.python.org/3/",
    "https://www.joelonsoftware.com/"
  ],
  "maxPagesPerSite": 5,
  "maxItems": 20
}
```

Output fields: `url`, `statusCode`, `score`, `indexable`, `title`, `titleLength`, `metaDescriptionLength`, `h1Count`, `wordCount`, `imagesMissingAlt`, `internalLinks`, `externalLinks`, `canonicalIsSelf`, `issues`

## Tennis Scores and Results Scraper: ATP, WTA, Odds, Rankings

- Actor ID: `v0iddo/tennis-scores-api`
- Store page: https://apify.com/v0iddo/tennis-scores-api
- Price: $3.82 per 1,000 results, nothing per run

Scrape tennis scores: ATP and WTA match results of any day with set by set scores, tiebreaks, winner and pre-match odds, the day's schedule, current WTA singles or doubles rankings, or the WTA season calendar.

Example input:

```json
{
  "dataType": "match_results",
  "matchType": "all",
  "days": 1,
  "maxItems": 20
}
```

Output fields: `date`, `time`, `tournamentName`, `player1`, `player2`, `score`, `winner`, `odds1`, `odds2`, `rank`, `playerName`, `rankingPoints`, `tour`, `url`

## Convert HTML to PDF (A4, Letter, Legal, A3 and more)

- Actor ID: `v0iddo/html-to-pdf`
- Store page: https://apify.com/v0iddo/html-to-pdf
- Price: $3.40 per 1,000 results, nothing per run

Turn an HTML document into a print-ready PDF with page size, margins, orientation and page-numbered header and footer.

Example input:

```json
{
  "html": "<h1>Invoice #1042</h1><p>Total due: 120.00 USD, payable within 14 days.</p>"
}
```

Output fields: `index`, `file_url`, `filename`, `mime`, `bytes`, `credits`, `ms`

## Truth Social Scraper

- Actor ID: `v0iddo/truth-social-scraper`
- Store page: https://apify.com/v0iddo/truth-social-scraper
- Price: $2.72 per 1,000 results, nothing per run

Truth Social scraper for public posts from accounts via the public REST API.

Example input:

```json
{
  "usernames": [
    "realDonaldTrump"
  ],
  "maxPostsPerUser": 20,
  "excludeReblogs": false,
  "maxItems": 20
}
```

Output fields: `postId`, `accountId`, `createdAt`, `content`, `likesCount`, `reblogsCount`, `repliesCount`, `mediaUrls`, `sensitive`, `postUrl`

## Y Combinator Work at a Startup Jobs Scraper

- Actor ID: `v0iddo/ycombinator-was-scraper`
- Store page: https://apify.com/v0iddo/ycombinator-was-scraper
- Price: $2.00 per 1,000 results, nothing per run

Ycombinator was scraper for the Work at a Startup jobs board.

Example input:

```json
{
  "keywords": [
    "engineer",
    "designer"
  ],
  "maxItems": 20
}
```

Output fields: `jobId`, `jobTitle`, `jobUrl`, `companyName`, `ycBatch`, `salaryRange`, `equityRange`, `location`, `visaSponsorship`, `skills`, `remoteOk`, `minExperience`

## Bluesky Scraper

- Actor ID: `v0iddo/bluesky-scraper`
- Store page: https://apify.com/v0iddo/bluesky-scraper
- Price: $0.72 per 1,000 results, nothing per run

Scrape public Bluesky accounts: posts with text, like count, repost count, reply count, language, media flag, and timestamp.

Example input:

```json
{
  "handles": [
    "bsky.app"
  ],
  "postsPerHandle": 20,
  "maxItems": 20
}
```

Output fields: `postUri`, `url`, `handle`, `did`, `text`, `likeCount`, `repostCount`, `replyCount`, `indexedAt`, `hasMedia`, `lang`

## France Travail Scraper: Pole Emploi Jobs and Salaries

- Actor ID: `v0iddo/francetravail`
- Store page: https://apify.com/v0iddo/francetravail
- Price: $0.81 per 1,000 results, nothing per run

France Travail scraper for francetravail.fr (ex Pole Emploi) job offers by job title, town, department or all of France: title, company, town, contract and its length, weekly hours, schedule, salary with its period and minimum and maximum in euros, benefits, posting age, source and offer link.

Example input:

```json
{
  "locationCodes": [
    "75D",
    "69D"
  ],
  "domainCode": "M18",
  "contractType": "",
  "includePartners": true,
  "includeSalary": true,
  "maxItems": 20
}
```

Output fields: `offerId`, `title`, `companyName`, `location`, `city`, `contractType`, `contractDuration`, `workingHours`, `weeklyHours`, `schedule`, `salaryText`, `salaryPeriod`, `salaryMin`, `salaryMax`, `salaryCurrency`, `benefits`, `snippet`, `postedAge`, `source`, `url`

## Luma Event Scraper

- Actor ID: `v0iddo/luma-event-scraper`
- Store page: https://apify.com/v0iddo/luma-event-scraper
- Price: $2.38 per 1,000 results, nothing per run

Luma event scraper for public event listings from luma.com city and calendar pages.

Example input:

```json
{
  "pageUrls": [
    "https://luma.com/nyc",
    "https://luma.com/sf"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `startDate`, `endDate`, `locationType`, `city`, `fullAddress`, `latitude`, `longitude`, `price`, `priceCurrency`, `soldOut`, `url`, `pageUrl`

## Made-in-China.com Product Scraper

- Actor ID: `v0iddo/made-in-china-scraper`
- Store page: https://apify.com/v0iddo/made-in-china-scraper
- Price: $1.44 per 1,000 results, nothing per run

Made in China scraper for Made-in-China.com product search pages by keyword.

Example input:

```json
{
  "keywords": [
    "LED Light",
    "Solar Panel"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `keyword`, `page`, `position`, `name`, `category`, `lowPriceUsd`, `highPriceUsd`, `supplierName`, `inStock`, `image`, `url`

## Apna.co Scraper: India Jobs and Monthly Salaries

- Actor ID: `v0iddo/apna-co-scraper`
- Store page: https://apify.com/v0iddo/apna-co-scraper
- Price: $0.78 per 1,000 results, nothing per run

Apna.co scraper for job listings in India: title, company, city and area, monthly salary range in INR, office, field or work from home, full or part time, experience and link.

Example input:

```json
{
  "keywords": [
    "delivery boy"
  ],
  "cities": [
    "Mumbai"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `companyName`, `city`, `location`, `salaryMin`, `salaryMax`, `workMode`, `workType`, `experience`, `englishLevel`, `url`

## WHOIS Domain Lookup: Registrar, Age, Expiry, Name Servers

- Actor ID: `v0iddo/whois-domain-lookup`
- Store page: https://apify.com/v0iddo/whois-domain-lookup
- Price: $2.29 per 1,000 results, nothing per run

WHOIS lookup for any domain: registrar, creation and expiry dates, domain age, days to expiry, name servers, status and DNSSEC, read live from the registry's RDAP service.

Example input:

```json
{
  "query": "github.com"
}
```

Output fields: `index`, `query`, `ldhName`, `registrar`, `events`, `age_days`, `days_to_expiry`, `status`, `nameservers`, `dnssec`

## ForexFactory Scraper: Economic Calendar, Forecast, Actual

- Actor ID: `v0iddo/forexfactory-economic-calendar`
- Store page: https://apify.com/v0iddo/forexfactory-economic-calendar
- Price: $1.41 per 1,000 results, nothing per run

Scrape the ForexFactory economic calendar into rows with date, time (ET), currency, impact level, event name, actual, forecast, and previous values.

Example input:

```json
{
  "dateFrom": "2026-11-10",
  "dateTo": "2026-11-16",
  "maxItems": 20
}
```

Output fields: `eventDate`, `time`, `currency`, `impact`, `event`, `actual`, `forecast`, `previous`, `url`

## Gumroad Scraper: Digital Products, Prices and Ratings

- Actor ID: `v0iddo/gumroad-scraper`
- Store page: https://apify.com/v0iddo/gumroad-scraper
- Price: $2.55 per 1,000 results, nothing per run

Gumroad scraper for digital products on Discover: name, price and currency, pay what you want, type, rating and count, rank and link.

Example input:

```json
{
  "searchQueries": [
    "notion template"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `price`, `currency`, `isPayWhatYouWant`, `productType`, `ratingAverage`, `ratingCount`, `position`, `thumbnailUrl`, `url`

## North Data Scraper

- Actor ID: `v0iddo/north-data-scraper`
- Store page: https://apify.com/v0iddo/north-data-scraper
- Price: $1.70 per 1,000 results, nothing per run

North Data scraper for European company profiles from northdata.com: company name, register number, court, LEI code, address, founding date, corporate purpose, and officer count.

Example input:

```json
{
  "companyUrls": [
    "https://www.northdata.com/BMW-AG,+M%C3%BCnchen/HRB+42243",
    "https://www.northdata.com/Volkswagen+AG,+Wolfsburg/HRB+100484",
    "https://www.northdata.com/Siemens+AG,+M%C3%BCnchen/HRB+6684",
    "https://www.northdata.com/Deutsche+Telekom+AG,+Bonn/HRB+6794",
    "https://www.northdata.com/BASF+SE,+Ludwigshafen+am+Rhein/HRB+6729",
    "https://www.northdata.com/Bayer+AG,+Leverkusen/HRB+48248",
    "https://www.northdata.com/Allianz+SE,+M%C3%BCnchen/HRB+164232",
    "https://www.northdata.com/SAP+SE,+Walldorf/HRB+755676",
    "https://www.northdata.com/Mercedes-Benz+Group+AG,+Stuttgart/HRB+19360",
    "https://www.northdata.com/Deutsche+Bank+AG,+Frankfurt+am+Main/HRB+30000"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `registerNumber`, `registerCourt`, `leiCode`, `street`, `city`, `postalCode`, `country`, `foundingDate`, `corporatePurpose`, `officerCount`, `url`

## Kwai Scraper: Videos, Views, Likes and Creator Stats

- Actor ID: `v0iddo/kwai-scraper`
- Store page: https://apify.com/v0iddo/kwai-scraper
- Price: $1.69 per 1,000 results, nothing per run

Kwai scraper for public videos and creators: caption, hashtags, views, likes, comment and share counts, duration, posted date, thumbnail and music, with the creator's followers, total likes, video count and bio.

Example input:

```json
{
  "urls": [
    "https://www.kwai.com/@cnnbrasil"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `creatorName`, `viewCount`, `likeCount`, `commentCount`, `shareCount`, `durationSeconds`, `publishedAt`, `hashtags`, `thumbnail`, `url`

## Reclame Aqui Scraper: Complaints and Company Reputation

- Actor ID: `v0iddo/reclame-aqui-scraper`
- Store page: https://apify.com/v0iddo/reclame-aqui-scraper
- Price: $4.25 per 1,000 results, nothing per run

Reclame Aqui scraper for Brazilian companies: every complaint with its title, full text, status, category, problem, product, city and date, newest first, plus each company's RA reputation, score and answer rates over 6 and 12 months.

Example input:

```json
{
  "companyUrls": [
    "nubank"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `companyName`, `status`, `createdAt`, `category`, `problem`, `product`, `city`, `state`, `score`, `text`, `url`

## Canada Job Bank Scraper: Jobs, Salaries and NOC Codes

- Actor ID: `v0iddo/jobbank`
- Store page: https://apify.com/v0iddo/jobbank
- Price: $0.70 per 1,000 results, nothing per run

Scrape Canada jobbank listings from jobbank.gc.ca by keyword and location: job title, employer, city and province, salary range, posting date, remote status, direct apply flag, and posting source.

Example input:

```json
{
  "keywords": [
    "software developer",
    "nurse"
  ],
  "location": "",
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `jobId`, `title`, `employer`, `location`, `salaryMin`, `salaryMax`, `salaryUnit`, `postingDate`, `remote`, `directApply`, `source`, `jobUrl`

## ALDI Scraper: Australia Groceries, Unit Prices, Special Buys

- Actor ID: `v0iddo/aldi-au-scraper`
- Store page: https://apify.com/v0iddo/aldi-au-scraper
- Price: $0.50 + $0.005/start per 1,000 results

ALDI scraper for ALDI Australia groceries by search word, category, offer list or Special Buys date: name, brand, pack size, price, unit price per kg, L or 100 g, Special Buy on sale date, category, image and product link.

Example input:

```json
{
  "categories": [
    "dairy-eggs-fridge/milk"
  ],
  "maxItems": 20
}
```

Output fields: `productId`, `name`, `brand`, `size`, `price`, `unitPrice`, `unitMeasure`, `specialBuy`, `category`, `url`

## Sitemap URL Extractor: Robots.txt and Sitemap Index to URLs

- Actor ID: `v0iddo/sitemap-url-extractor`
- Store page: https://apify.com/v0iddo/sitemap-url-extractor
- Price: $1.00 per 1,000 results, nothing per run

Sitemap URL extractor and sitemap index crawler.

Example input:

```json
{
  "domains": [
    "stripe.com",
    "shopify.com",
    "vercel.com"
  ],
  "maxUrlsPerDomain": 20
}
```

Output fields: `domain`, `url`, `lastmod`, `changefreq`, `priority`, `source`

## Coles Scraper: Specials and Unit Prices

- Actor ID: `v0iddo/coles-scraper`
- Store page: https://apify.com/v0iddo/coles-scraper
- Price: $1.00 + $0.005/start per 1,000 results

Coles scraper for Coles Australia: price, was price, unit price, specials, stock, aisle.

Example input:

```json
{
  "categories": [
    "dairy-eggs-fridge/yoghurt"
  ],
  "maxItems": 20
}
```

Output fields: `productId`, `name`, `brand`, `size`, `price`, `wasPrice`, `unitPrice`, `unitMeasure`, `available`, `url`

## Substack Newsletter Scraper

- Actor ID: `v0iddo/creator-leads-scraper`
- Store page: https://apify.com/v0iddo/creator-leads-scraper
- Price: $3.40 per 1,000 results, nothing per run

Scrape Substack newsletter profiles by creator handle: publication name, URL, description, paid tier status, community flag, homepage type, logo, and creation date.

Example input:

```json
{
  "handles": [
    "lenny",
    "noahpinion",
    "astralcodexten",
    "mattstoller",
    "platformer",
    "natesilver",
    "worksinprogress",
    "slowboring",
    "persuasion",
    "thedispatch"
  ],
  "maxItems": 20
}
```

Output fields: `handle`, `publicationName`, `publicationUrl`, `subdomain`, `description`, `hasPaidTier`, `paymentsState`, `homepageType`, `communityEnabled`, `createdAt`, `logoUrl`

## Karriere.at Scraper: Austrian Jobs with Salaries

- Actor ID: `v0iddo/karriere-at-scraper`
- Store page: https://apify.com/v0iddo/karriere-at-scraper
- Price: $1.27 per 1,000 results, nothing per run

Karriere.at scraper for Austrian job postings: title, company, salary from and to with its period, place, home office, employment type, company size, the posting summary and the date posted.

Example input:

```json
{
  "keywords": [
    "Disponent",
    "Buchhalter"
  ],
  "locations": [
    "Wien"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `company`, `location`, `employmentType`, `salaryText`, `salaryMin`, `salaryMax`, `salaryPeriod`, `homeOffice`, `companySize`, `postedDate`, `url`

## Talabat Scraper

- Actor ID: `v0iddo/talabat-scraper`
- Store page: https://apify.com/v0iddo/talabat-scraper
- Price: $0.71 per 1,000 results, nothing per run

Talabat scraper for restaurant listings by search term (cuisine or restaurant name, such as pizza) and country, or from listing page URLs: restaurant ID, name, slug, cuisines, logo and direct URL.

Example input:

```json
{
  "listingUrls": [
    "https://www.talabat.com/uae/restaurants"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `restaurantId`, `name`, `slug`, `country`, `cuisines`, `logoUrl`, `url`, `searchTerm`

## Stocktwits Scraper: Messages, Sentiment and Trending Stocks

- Actor ID: `v0iddo/stocktwits-scraper`
- Store page: https://apify.com/v0iddo/stocktwits-scraper
- Price: $0.77 per 1,000 results, nothing per run

Stocktwits scraper for stock and crypto messages with the Bullish or Bearish label, likes, replies, cashtags, price at post and price targets, plus trending symbols with rank, trend summary, market cap, P/E, EPS, beta and sector.

Example input:

```json
{
  "mode": "symbol",
  "symbols": [
    "AAPL",
    "TSLA",
    "BTC.X"
  ],
  "maxItems": 20
}
```

Output fields: `symbol`, `createdAt`, `sentiment`, `body`, `likes`, `replies`, `priceAtPost`, `symbolUrl`

## Myntra Product Scraper

- Actor ID: `v0iddo/myntra-product-scraper`
- Store page: https://apify.com/v0iddo/myntra-product-scraper
- Price: $1.61 per 1,000 results, nothing per run

Scrape Myntra category and search listing pages into product rows: product ID, name, brand, price, MRP, discount percent, rating, sizes, category, image, and product URL.

Example input:

```json
{
  "categoryUrls": [
    "https://www.myntra.com/men-tshirts"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `productId`, `name`, `brand`, `price`, `mrp`, `discountPercent`, `rating`, `ratingCount`, `sizes`, `category`, `image`, `url`

## DuckDuckGo Scraper: Search Results with Titles and Links

- Actor ID: `v0iddo/duckduckgo-scraper`
- Store page: https://apify.com/v0iddo/duckduckgo-scraper
- Price: $1.00 per 1,000 results, nothing per run

DuckDuckGo scraper for web search results as structured rows: title, URL, snippet, position, and query.

Example input:

```json
{
  "queries": [
    "web scraping tools",
    "python tutorial"
  ],
  "region": "us-en",
  "maxPages": 1,
  "safeSearch": "moderate",
  "maxItems": 20
}
```

Output fields: `query`, `position`, `title`, `url`, `displayUrl`, `snippet`, `page`

## JustJoin.it Scraper: Poland IT Jobs and Salaries

- Actor ID: `v0iddo/justjoin-it`
- Store page: https://apify.com/v0iddo/justjoin-it
- Price: $0.50 per 1,000 results, nothing per run

Scrape IT job offers from JustJoin.it in Poland: title, company, city, work mode, seniority, tech stack, salary from and to with currency, period and gross or net, B2B or employment contract, date and link.

Example input:

```json
{
  "categories": [
    "python"
  ],
  "salaryOnly": true,
  "maxItems": 20
}
```

Output fields: `title`, `companyName`, `city`, `workMode`, `seniority`, `skills`, `salaryFrom`, `salaryTo`, `currency`, `salaryInterval`, `salaryType`, `contractType`, `publishedAt`, `url`

## PeoplePerHour Job Scraper

- Actor ID: `v0iddo/peopleperhour-job-scraper`
- Store page: https://apify.com/v0iddo/peopleperhour-job-scraper
- Price: $0.85 per 1,000 results, nothing per run

PeoplePerHour job scraper for freelance job listings from category pages, or the jobs that hold your search words: title, description, budget, currency, project type, category, proposal count, posted date, expiry date and job URL.

Example input:

```json
{
  "categorySlugs": [
    "technology"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `jobId`, `title`, `budget`, `currency`, `projectType`, `category`, `subCategory`, `proposalCount`, `postedAt`, `expiresAt`, `description`, `url`, `searchTerm`

## Rakuten Ichiba Listings Scraper

- Actor ID: `v0iddo/rakuten-japan-listings-scraper`
- Store page: https://apify.com/v0iddo/rakuten-japan-listings-scraper
- Price: $1.28 per 1,000 results, nothing per run

Scrape Rakuten Ichiba search results into product rows: title, JPY price, shop name, review score, review count, Rakuten points, shipping included flag, sold-out flag, item URL, and thumbnail image.

Example input:

```json
{
  "keywords": [
    "カメラ"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `title`, `price`, `shopName`, `reviewScore`, `reviewCount`, `points`, `freeShipping`, `isSoldOut`, `image`, `url`

## JobTeaser Job Scraper

- Actor ID: `v0iddo/jobteaser-job-scraper`
- Store page: https://apify.com/v0iddo/jobteaser-job-scraper
- Price: $0.79 per 1,000 results, nothing per run

Scrape job listings from jobteaser.com: title, company, location, contract type, posted time, easy-apply and featured flags, company logo, and direct apply link.

Example input:

```json
{
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `jobId`, `title`, `company`, `location`, `contractType`, `postedAt`, `easyApply`, `featured`, `companyLogoUrl`, `url`

## Sikayetvar Scraper: Turkish Complaints and Brand Scores

- Actor ID: `v0iddo/sikayetvar-scraper`
- Store page: https://apify.com/v0iddo/sikayetvar-scraper
- Price: $1.92 per 1,000 results, nothing per run

Sikayetvar scraper for Turkish brands: every complaint with its full text, topic, category, hashtags, filing date, views, resolved status, star rating and how fast the brand replied, newest first, plus each brand's satisfaction score and resolve rates.

Example input:

```json
{
  "brands": [
    "turkcell"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `brandName`, `status`, `filedAt`, `topic`, `category`, `rating`, `replyMinutes`, `views`, `text`, `url`

## TheFork Restaurant Reviews Scraper

- Actor ID: `v0iddo/thefork-restaurant-reviews-scraper`
- Store page: https://apify.com/v0iddo/thefork-restaurant-reviews-scraper
- Price: $2.38 per 1,000 results, nothing per run

Scrape TheFork city listing pages into restaurant rows: name, cuisine, address, TheFork rating, review count, average price, price range level, Michelin distinctions, booking status, and a direct link.

Example input:

```json
{
  "cityUrls": [
    "https://www.thefork.com/restaurants/paris-c415144"
  ],
  "maxItems": 20
}
```

Output fields: `restaurantId`, `name`, `cuisine`, `address`, `rating`, `reviewCount`, `avgPriceEur`, `priceRangeLevel`, `distinctions`, `imageUrl`, `url`

## BusinessesForSale Scraper: Businesses and Franchises for Sale

- Actor ID: `v0iddo/businessesforsale-scraper`
- Store page: https://apify.com/v0iddo/businessesforsale-scraper
- Price: $0.72 per 1,000 results, nothing per run

BusinessesForSale scraper for businesses and franchises for sale in 27 countries and worldwide: asking price, revenue and profit as numbers, currency, place, tags, New or Updated and the link.

Example input:

```json
{
  "countries": [
    "uk"
  ],
  "categories": [
    "Coffee Shops"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `listingType`, `location`, `askingPrice`, `revenue`, `profit`, `currency`, `listedBy`, `listingStatus`, `url`

## Nykaa Scraper: Beauty Products, Prices, Ratings

- Actor ID: `v0iddo/nykaa-scraper`
- Store page: https://apify.com/v0iddo/nykaa-scraper
- Price: $2.07 per 1,000 results, nothing per run

Nykaa scraper for beauty products on nykaa.com.

Example input:

```json
{
  "categoryUrls": [
    "https://www.nykaa.com/makeup/eyes/c/14"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `productId`, `name`, `brand`, `category`, `price`, `mrp`, `discountPercent`, `rating`, `ratingCount`, `inStock`, `imageUrl`, `productUrl`

## StubHub Scraper: Events, Tickets, Venues and Dates

- Actor ID: `v0iddo/stubhub`
- Store page: https://apify.com/v0iddo/stubhub
- Price: $2.55 per 1,000 results, nothing per run

Scrape StubHub events by search term (performer, team, venue) or from performer, category and event page links into event rows: event name, date, time, venue, city, location, ticket price display, active listings flag, and direct event link.

Example input:

```json
{
  "pageUrls": [
    "https://www.stubhub.com/new-york-yankees-tickets/performer/5650",
    "https://www.stubhub.com/concert-tickets/category/1"
  ],
  "maxItems": 20
}
```

Output fields: `eventId`, `eventName`, `startDate`, `startTime`, `venueName`, `venueCity`, `venueLocation`, `minPriceDisplay`, `hasActiveListings`, `url`

## elempleo Scraper: Colombia Jobs and Salaries

- Actor ID: `v0iddo/elempleo-scraper`
- Store page: https://apify.com/v0iddo/elempleo-scraper
- Price: $0.85 per 1,000 results, nothing per run

Scrape job postings from elempleo.com, Colombia's second largest job board: title, company, city, salary band in COP with min and max, contract, work mode, tags and description; with details, region, dates, education, experience and schedule.

Example input:

```json
{
  "keywords": [
    "contador"
  ],
  "location": "Bogotá",
  "includeDetails": false,
  "maxItems": 20
}
```

Output fields: `title`, `company`, `city`, `salaryText`, `salaryMin`, `salaryMax`, `contractType`, `workMode`, `postedText`, `url`

## Hostelworld Scraper: Hostels, Ratings, Dorm and Room Prices

- Actor ID: `v0iddo/hostelworld-scraper`
- Store page: https://apify.com/v0iddo/hostelworld-scraper
- Price: $1.27 per 1,000 results, nothing per run

Hostelworld scraper for hostels in any city: name, rating and its seven parts, reviews count, lowest dorm bed and private room price, address, coordinates, distance to the centre, badges, awards and link.

Example input:

```json
{
  "locations": [
    "Lisbon"
  ],
  "startUrls": [
    "https://www.hostelworld.com/hostels/europe/spain/barcelona/"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `rating`, `reviewsCount`, `dormPriceFrom`, `privatePriceFrom`, `city`, `cityCenterDistanceKm`, `badges`, `imageUrl`, `url`

## Snapchat Ads Scraper: EU Ads Gallery and Political Ads

- Actor ID: `v0iddo/snapchat-ads-scraper`
- Store page: https://apify.com/v0iddo/snapchat-ads-scraper
- Price: $0.68 per 1,000 results, nothing per run

Snapchat ads scraper for Snap's public ad libraries: ads shown in the EU by advertiser with headline, landing page, media, dates, impressions by country and targeting, plus political and advocacy ads of every country since 2018 with spend, impressions, candidate and targeting.

Example input:

```json
{
  "advertisers": [
    "Nike"
  ],
  "library": "gallery",
  "countries": [
    "DE",
    "FR"
  ],
  "maxItems": 20
}
```

Output fields: `advertiser`, `library`, `headline`, `status`, `startDate`, `endDate`, `impressions`, `countries`, `spend`, `currency`, `landingUrl`, `creativeUrl`

## Royal Caribbean Ships Scraper

- Actor ID: `v0iddo/royal-caribbean-scraper`
- Store page: https://apify.com/v0iddo/royal-caribbean-scraper
- Price: $1.16 per 1,000 results, nothing per run

Scrape the Royal Caribbean fleet directory: every cruise ship with its class, name, description, image, and direct link.

Example input:

```json
{
  "shipClasses": [],
  "maxItems": 20
}
```

Output fields: `shipName`, `shipClass`, `description`, `imageUrl`, `position`, `url`

## Transentreprise Scraper: Businesses for Sale in France

- Actor ID: `v0iddo/transentreprise-scraper`
- Store page: https://apify.com/v0iddo/transentreprise-scraper
- Price: $2.00 per 1,000 results, nothing per run

Transentreprise scraper for businesses for sale in France: every offer of the CCI and CMA marketplace with asking price, revenue and staff bands, sector, town, department, region, advertiser, labels and full description.

Example input:

```json
{
  "locations": [
    "Bas-Rhin"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `price`, `revenueText`, `employeesText`, `sectors`, `location`, `department`, `region`, `advertiser`, `url`

## Posh.vip Scraper: Events, Ticket Prices and Organizers

- Actor ID: `v0iddo/posh-vip-scraper`
- Store page: https://apify.com/v0iddo/posh-vip-scraper
- Price: $1.68 per 1,000 results, nothing per run

Posh.vip scraper for party, nightlife and social events in 15 US cities: title, local and UTC start, venue, city, lowest ticket price with fees, sold out flag, status, organizer, category and description.

Example input:

```json
{
  "locations": [
    "miami"
  ],
  "categories": [
    "party"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `startLocal`, `venueName`, `city`, `price`, `soldOut`, `organizerName`, `category`, `url`

## Ricardo Scraper: Swiss Listings, Prices, Bids and Auctions

- Actor ID: `v0iddo/ricardo-scraper`
- Store page: https://apify.com/v0iddo/ricardo-scraper
- Price: $0.85 per 1,000 results, nothing per run

Ricardo scraper for Swiss marketplace listings: title, price in CHF, current bid, bids, buy now price, end time, condition, brand, shipping options and costs, item town and postcode, image and link.

Example input:

```json
{
  "searchTerms": [
    "rolex"
  ],
  "startUrls": [
    "https://www.ricardo.ch/de/c/computer-netzwerk-39091/"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `price`, `offerType`, `bidsCount`, `buyNowPrice`, `endDate`, `condition`, `itemCity`, `shippingCostMin`, `imageUrl`, `url`

## Meteojob Scraper: French Jobs with Salaries

- Actor ID: `v0iddo/meteojob-scraper`
- Store page: https://apify.com/v0iddo/meteojob-scraper
- Price: $0.85 per 1,000 results, nothing per run

Meteojob scraper for French job offers: title, company, salary from and to with its period, town, postcode, department, contract type, working time, experience, telework, description and date posted.

Example input:

```json
{
  "keywords": [
    "comptable",
    "infirmier"
  ],
  "locations": [
    "Lyon"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `company`, `location`, `contractType`, `salaryText`, `salaryMin`, `salaryMax`, `salaryPeriod`, `telework`, `experienceLevels`, `postedDate`, `url`

## Time Zone Converter: IANA Zones, DST, Offsets, Batch

- Actor ID: `v0iddo/time-zone-converter`
- Store page: https://apify.com/v0iddo/time-zone-converter
- Price: $1.00 per 1,000 results, nothing per run

Convert a date and time between IANA time zones with exact daylight-saving handling, inspect a zone's offset and transitions, or list a country's zones.

Example input:

```json
{
  "op": "convert",
  "datetime": "2026-03-29T01:30:00",
  "from_tz": "Europe/Berlin",
  "to_tz": "America/New_York"
}
```

Output fields: `index`, `input`, `from_tz`, `output`, `offset_from`, `offset_to`, `dst_to`, `day_offset`

## CarGurus Zipcode Search Scraper

- Actor ID: `v0iddo/cargurus-zipcode-search-scraper`
- Store page: https://apify.com/v0iddo/cargurus-zipcode-search-scraper
- Price: $0.85 per 1,000 results, nothing per run

Scrape CarGurus vehicle search pages by ZIP code: VIN, make, model, year, trim, price, MSRP, mileage, fuel economy, dealer name and location, and direct listing link.

Example input:

```json
{
  "searchUrls": [
    "https://www.cargurus.com/Cars/new/nl-New-Ford-Mustang-d2"
  ],
  "zipCode": "10001",
  "radiusMiles": 100,
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `listingId`, `vin`, `year`, `make`, `model`, `trim`, `price`, `msrp`, `mileage`, `dealerName`, `dealerState`, `url`

## Djinni.co Scraper: Tech Jobs with Salary

- Actor ID: `v0iddo/djinni-co-job-scraper`
- Store page: https://apify.com/v0iddo/djinni-co-job-scraper
- Price: $0.81 per 1,000 results, nothing per run

Djinni.co job scraper for tech job listings: title, company, category, salary range, experience, employment type, location, date posted, and direct link.

Example input:

```json
{
  "primaryKeyword": "Python",
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `jobId`, `title`, `companyName`, `category`, `employmentType`, `salaryMin`, `salaryMax`, `experienceMonths`, `location`, `datePosted`, `jobUrl`, `description`

## Screener.in Scraper: Stock Fundamentals, P/E, ROCE, ROE

- Actor ID: `v0iddo/screener-in-scraper`
- Store page: https://apify.com/v0iddo/screener-in-scraper
- Price: $4.25 per 1,000 results, nothing per run

Scrape Indian listed company fundamentals from screener.in: market cap, P/E, ROCE, ROE, book value, dividend yield, 52-week high/low, and NSE/BSE codes for any ticker symbol.

Example input:

```json
{
  "tickers": [
    "RELIANCE",
    "TCS",
    "INFY",
    "HDFCBANK",
    "ICICIBANK",
    "HINDUNILVR",
    "ITC",
    "SBIN",
    "BAJFINANCE",
    "WIPRO"
  ],
  "consolidated": true,
  "maxItems": 20
}
```

Output fields: `ticker`, `name`, `currentPrice`, `marketCapCr`, `stockPE`, `roce`, `roe`, `bookValue`, `dividendYield`, `high52w`, `low52w`, `faceValue`, `nseCode`, `bseCode`, `url`

## Rbauction Scraper: Ritchie Bros Heavy Equipment Auction Lots

- Actor ID: `v0iddo/rbauction-scraper`
- Store page: https://apify.com/v0iddo/rbauction-scraper
- Price: $1.80 per 1,000 results, nothing per run

rbauction scraper for Ritchie Bros heavy equipment and truck auctions: make, model, year, hours or mileage, serial number, start price, current bid, currency, auction and end time, place and lot link.

Example input:

```json
{
  "categories": [
    "Excavators"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `make`, `model`, `year`, `usageHours`, `currentBid`, `currency`, `auctionEnd`, `city`, `country`, `url`

## PriceCharting Scraper: Game, Card and Collectible Prices

- Actor ID: `v0iddo/pricecharting-product-scraper`
- Store page: https://apify.com/v0iddo/pricecharting-product-scraper
- Price: $2.13 per 1,000 results, nothing per run

PriceCharting product scraper for video games, Pokemon and other trading cards, comics, coins, Funko Pops and LEGO: loose, complete and new prices of every product in a console or set, or of a search.

Example input:

```json
{
  "startUrls": [
    "https://www.pricecharting.com/console/super-nintendo"
  ],
  "maxItems": 20
}
```

Output fields: `productId`, `title`, `consoleName`, `loosePrice`, `cibPrice`, `newPrice`, `imageUrl`, `url`

## Eluta.ca Job Scraper

- Actor ID: `v0iddo/eluta-ca-job-scraper`
- Store page: https://apify.com/v0iddo/eluta-ca-job-scraper
- Price: $0.77 per 1,000 results, nothing per run

Scrape Canadian job listings from eluta.ca by keyword and location.

Example input:

```json
{
  "keyword": "software developer",
  "location": "Toronto ON",
  "maxPages": 2,
  "maxItems": 20
}
```

Output fields: `jobId`, `title`, `employer`, `location`, `remote`, `salaryMin`, `salaryMax`, `topEmployer`, `snippet`, `lastSeen`, `url`

## CapCut Scraper: Trending Templates, Uses, Likes

- Actor ID: `v0iddo/capcut-trending-templates-scraper`
- Store page: https://apify.com/v0iddo/capcut-trending-templates-scraper
- Price: $1.98 per 1,000 results, nothing per run

Capcut trending templates scraper for category pages on capcut.com.

Example input:

```json
{
  "categories": [
    "editors-pick"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `templateId`, `title`, `category`, `useCount`, `likeCount`, `durationMs`, `description`, `coverImageUrl`, `previewVideoUrl`, `templateUrl`, `createdAt`

## Falabella Scraper: Chile Prices, CMR Price, Sellers and Ratings

- Actor ID: `v0iddo/falabella-scraper`
- Store page: https://apify.com/v0iddo/falabella-scraper
- Price: $1.27 per 1,000 results, nothing per run

falabella scraper for Falabella Chile: name, brand, price, CMR card price, crossed price, discount, rating, reviews, seller shop, sponsored and best seller flags, delivery, colors, sizes, image and link.

Example input:

```json
{
  "searchTerms": [
    "celular"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `brand`, `price`, `cardPrice`, `originalPrice`, `discountPercent`, `rating`, `reviewsCount`, `sellerName`, `url`

## Arbeitnow Scraper: Germany Jobs with Salaries and Visa Lists

- Actor ID: `v0iddo/arbeitnow-scraper`
- Store page: https://apify.com/v0iddo/arbeitnow-scraper
- Price: $1.00 per 1,000 results, nothing per run

Arbeitnow scraper for jobs in Germany: title, company, city, salary from and to, job type, tags, remote and time posted; on request the full text, postcode and visa sponsorship, English speaking and relocation marks.

Example input:

```json
{
  "searchTerms": [
    "python"
  ],
  "postedInLastDays": 7,
  "maxItems": 20
}
```

Output fields: `title`, `company`, `location`, `salaryText`, `salaryMin`, `salaryMax`, `salaryPeriod`, `remote`, `postedAt`, `url`

## Magneto365 Scraper: Colombia Jobs with Salaries

- Actor ID: `v0iddo/magneto365-scraper`
- Store page: https://apify.com/v0iddo/magneto365-scraper
- Price: $1.27 per 1,000 results, nothing per run

Magneto365 scraper for job postings in Colombia: title, company, city, monthly salary range in COP, contract type, sector, skills, experience, education, description and date posted.

Example input:

```json
{
  "keywords": [
    "contador"
  ],
  "locations": [
    "Bogota"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `company`, `location`, `contractType`, `salaryText`, `salaryMin`, `salaryMax`, `remote`, `experienceMonths`, `postedDate`, `url`

## meinestadt.de Scraper: Germany Jobs by Title and City

- Actor ID: `v0iddo/meinestadt-de-job-scraper`
- Store page: https://apify.com/v0iddo/meinestadt-de-job-scraper
- Price: $1.76 per 1,000 results, nothing per run

Meinestadt.de job scraper for listings from jobs.meinestadt.de: search by job title and city or paste list pages.

Example input:

```json
{
  "startUrls": [
    "https://jobs.meinestadt.de/deutschland/jk/0-15777",
    "https://jobs.meinestadt.de/deutschland/praktikum"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

Output fields: `jobId`, `title`, `company`, `city`, `industry`, `employmentType`, `datePosted`, `validThrough`, `salaryMin`, `salaryMax`, `url`

## Momo Scraper: Taiwan Prices, Stock, Sales, Ratings and Shops

- Actor ID: `v0iddo/momo-scraper`
- Store page: https://apify.com/v0iddo/momo-scraper
- Price: $1.27 per 1,000 results, nothing per run

momo scraper for momoshop.com.tw in Taiwan: name, brand, price, list price, discount, member price, stock, total sales, rating, reviews, marketplace shop, sponsored flag, badges and link.

Example input:

```json
{
  "keywords": [
    "iphone"
  ],
  "maxItems": 20
}
```

Output fields: `imageUrl`, `name`, `brand`, `price`, `originalPrice`, `discountPercent`, `stock`, `salesVolume`, `rating`, `reviewsCount`, `sellerName`, `url`

## Wongnai Scraper: Thailand Restaurants, Ratings and Reviews

- Actor ID: `v0iddo/wongnai-scraper`
- Store page: https://apify.com/v0iddo/wongnai-scraper
- Price: $2.55 per 1,000 results, nothing per run

Wongnai scraper for Thailand: restaurants, cafes, spas, hotels and shops by keyword and place, with rating, review and rating counts, price range, categories, district, province, hours and ranking, or the reviews of each business with rating, date and text.

Example input:

```json
{
  "keywords": [
    "sushi"
  ],
  "locations": [
    "Chiang Mai"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `type`, `categories`, `rating`, `ratingCount`, `reviewCount`, `priceRange`, `district`, `province`, `rank`, `rankList`, `url`

## Homeless.co.il Scraper: Israel Homes for Sale and Rent

- Actor ID: `v0iddo/homeless-co-il-scraper`
- Store page: https://apify.com/v0iddo/homeless-co-il-scraper
- Price: $3.82 per 1,000 results, nothing per run

Homeless.co.il scraper for Israeli property ads: homes to buy or rent and commercial property, from owners and agencies, with price, rooms, floor, area, city, neighborhood, street, features, entry date, photos and agency descriptions.

Example input:

```json
{
  "cities": [
    "Tel Aviv"
  ],
  "dealType": "rent",
  "maxItems": 20
}
```

Output fields: `propertyType`, `price`, `rooms`, `city`, `neighborhood`, `street`, `areaM2`, `listedBy`, `updatedAt`, `description`, `url`

## JSON Schema Validator: Bulk, Draft 7, 2019-09, 2020-12

- Actor ID: `v0iddo/validate-json-schema`
- Store page: https://apify.com/v0iddo/validate-json-schema
- Price: $1.00 per 1,000 results, nothing per run

Validate a JSON document, or up to 1000 of them, against a JSON Schema (draft 7, 2019-09 or 2020-12) and list every error with its path.

Example input:

```json
{
  "schema": {
    "type": "object",
    "required": [
      "name",
      "age"
    ],
    "properties": {
      "name": {
        "type": "string"
      },
      "age": {
        "type": "integer",
        "minimum": 0
      }
    }
  },
  "instance": "{\"name\": \"Ada\", \"age\": -3}"
}
```

Output fields: `index`, `valid`, `count`, `errors`

## FreeJobAlert Scraper: India Government Job Notifications

- Actor ID: `v0iddo/freejobalert-scraper`
- Store page: https://apify.com/v0iddo/freejobalert-scraper
- Price: $2.23 per 1,000 results, nothing per run

FreeJobAlert scraper for India's government job notifications: recruiting board and organization, post, number of posts, qualification, advertisement number, post date and last date, state, city and pay when the notice states it.

Example input:

```json
{
  "sections": [
    "Banks",
    "Railways"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `board`, `organization`, `vacancies`, `qualification`, `postDate`, `lastDate`, `section`, `city`, `salaryText`, `url`

## MLB Scraper: Daily Scoreboard, Scores, Linescore

- Actor ID: `v0iddo/mlb-daily-scoreboard-scraper`
- Store page: https://apify.com/v0iddo/mlb-daily-scoreboard-scraper
- Price: $2.00 per 1,000 results, nothing per run

Fetch MLB game scores from the official Stats API: game ID, teams, final score, R-H-E totals, inning-by-inning linescore, venue, day/night flag, and status for any date or short date range.

Example input:

```json
{
  "date": "2024-09-15",
  "gameType": "R",
  "maxItems": 20
}
```

Output fields: `gamePk`, `date`, `status`, `awayTeam`, `homeTeam`, `awayScore`, `homeScore`, `venue`, `dayNight`, `inningScores`, `url`

## Sortlist Agency Scraper

- Actor ID: `v0iddo/sortlist-company-agency-scraper`
- Store page: https://apify.com/v0iddo/sortlist-company-agency-scraper
- Price: $1.27 per 1,000 results, nothing per run

Sortlist company agency scraper for agency listings on sortlist.com service category pages.

Example input:

```json
{
  "categorySlugs": [
    "software-development",
    "web-design"
  ],
  "maxItems": 20
}
```

Output fields: `name`, `url`, `country`, `city`, `teamSize`, `avgRating`, `reviewCount`, `budgetMinEur`, `budgetMaxEur`, `services`, `languages`, `verified`

## World Bank Tenders Scraper: Bids, Awards and Winning Bidders

- Actor ID: `v0iddo/world-bank-tenders-scraper`
- Store page: https://apify.com/v0iddo/world-bank-tenders-scraper
- Price: $1.70 per 1,000 results, nothing per run

World Bank tenders scraper for procurement notices of World Bank projects in 150 countries: open invitations for bids and expressions of interest with deadline and buyer, plus contract awards read into rows: winner, contract price, every bidder with bid price, scores and rank.

Example input:

```json
{
  "status": "open",
  "maxItems": 20
}
```

Output fields: `noticeId`, `noticeType`, `title`, `country`, `buyer`, `procurementGroup`, `procurementMethod`, `publishedAt`, `deadlineDate`, `awardedTo`, `contractValue`, `contractCurrency`, `bidderCount`, `url`

## FreeWork Scraper: French IT Missions and Day Rates

- Actor ID: `v0iddo/freework-scraper`
- Store page: https://apify.com/v0iddo/freework-scraper
- Price: $1.70 per 1,000 results, nothing per run

FreeWork scraper for French IT job postings and contractor missions: title, company, place, contract types, remote mode, day rate and salary ranges, mission length, skills, the full description and date posted.

Example input:

```json
{
  "searchTerms": [
    "Python",
    "DevOps"
  ],
  "contracts": [
    "contractor"
  ],
  "maxItems": 20
}
```

Output fields: `title`, `company`, `location`, `contracts`, `remoteMode`, `dailyRateMin`, `dailyRateMax`, `salaryMin`, `salaryMax`, `durationText`, `postedDate`, `url`

## GeBIZ Scraper: Singapore Government Tenders and Awards

- Actor ID: `v0iddo/gebiz-scraper`
- Store page: https://apify.com/v0iddo/gebiz-scraper
- Price: $2.00 per 1,000 results, nothing per run

GeBIZ scraper for Singapore government procurement: open tenders and quotations with agency, category, published and closing time, plus awarded notices with the supplier company, award value and date.

Example input:

```json
{
  "status": "open",
  "maxItems": 20
}
```

Output fields: `documentNo`, `noticeType`, `status`, `title`, `agency`, `category`, `publishedAt`, `closingAt`, `awardedTo`, `awardValue`, `awardedAt`, `url`

## HTML to Image Converter: Convert HTML to PNG, JPG and WEBP

- Actor ID: `v0iddo/html-to-image`
- Store page: https://apify.com/v0iddo/html-to-image
- Price: $3.40 per 1,000 results, nothing per run

Render an HTML snippet to a PNG, JPEG or WEBP image at any width, with retina scaling and transparent background.

Example input:

```json
{
  "html": "<div style='font:700 48px sans-serif;padding:40px;background:#1fa37a;color:#fff'>Hello, v&oslash;iddo</div>",
  "width": 600,
  "height": 200
}
```

Output fields: `index`, `file_url`, `filename`, `mime`, `bytes`, `credits`, `ms`

## QR Code Generator (PNG and SVG)

- Actor ID: `v0iddo/qr-code-generator`
- Store page: https://apify.com/v0iddo/qr-code-generator
- Price: $1.21 per 1,000 results, nothing per run

Turn text or a URL into a crisp QR code as PNG or SVG, with size and error-correction control.

Example input:

```json
{
  "text": "https://utils.voiddo.com",
  "format": "png",
  "size": 256
}
```

Output fields: `index`, `file_url`, `filename`, `mime`, `bytes`, `credits`, `ms`
