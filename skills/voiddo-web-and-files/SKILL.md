---
name: voiddo-web-and-files
description: "Turn web pages and files into data: crawl a site to clean text, screenshot or render pages to PDF or images, extract PDF text, convert images, transcribe audio, extract video frames, download files in bulk, read sitemaps, audit SEO and detect a site's technology. Routes to 97 pay-per-result Apify Actors by vøiddo. Use when the user asks to crawl a website for its text, take website screenshots, convert HTML to PDF, extract text from PDFs, transcribe a podcast episode, list a site's URLs from its sitemap, run an SEO audit."
author: vøiddo
author_url: https://voiddo.com
license: MIT
metadata:
  category: data-extraction
  keywords: "web-crawler, website-to-text, screenshot, html-to-pdf, pdf-text, transcription, video-frames, sitemap, seo-audit"
---

# Web pages, documents and media files

Disclosure: every Actor this skill routes to is built and maintained by vøiddo (Apify Store developer `v0iddo`).
They are pay-per-result Actors on the Apify Store; no referral or tracking parameters are used.

Turn web pages and files into data: crawl a site to clean text, screenshot or render pages to PDF or images, extract PDF text, convert images, transcribe audio, extract video frames, download files in bulk, read sitemaps, audit SEO and detect a site's technology.

## Example prompts

Prompts this skill handles:

- "Crawl docs.example.com and give me every page as clean text for my knowledge base."
- "Take full-page screenshots of these 25 landing pages."
- "Transcribe this MP3 episode and give me the text with timestamps."

Out of scope (the boundary): Pages behind a login: out of scope.

## Prerequisites

- An Apify account ([sign up](https://apify.com)); a new account gets $5 of platform credit every month.
- Authentication: `apify login` (Apify CLI), or an `APIFY_TOKEN` environment variable from
  [Console > Settings > Integrations](https://console.apify.com/settings/integrations).

## Workflow

1. Pick the Actor from the routing table by the site or source the user names. Each Actor's tested example input,
   output fields and price are in [references/actor-index.md](references/actor-index.md).
2. Fetch the live input schema and build the input from the example, changing only what the user asked for:

       apify actors info "v0iddo/google-maps-scraper" --input --json --user-agent voiddo-skills/voiddo-web-and-files 2>/dev/null

3. Size the run before it starts: cost is about rows x price per 1,000 / 1,000. Set the row cap
   (`maxItems` on most of these Actors) and tell the user the estimate when it is over $1.
4. Run the Actor and read the rows:

       apify actors call "v0iddo/google-maps-scraper" -i '{"searchQueries": ["coffee shop"], "location": "Berlin", "language": "en", "maxItems": 20}' --json --user-agent voiddo-skills/voiddo-web-and-files 2>/dev/null

5. Check before you deliver: the row count, empty columns, and rows whose fields say an item failed (several
   Actors return one row per input that could not be read, with the reason). Report what was asked, what came back
   and what is missing.

## Actor routing

| User need | Actor ID | Per 1,000 results |
| --- | --- | --- |
| Google Maps scraper for business listings by keyword and city, Maps links or Place IDs: category, address,... | `v0iddo/google-maps-scraper` | $2.00 |
| Instagram profile scraper for public accounts, no login or cookies: one row for each username with exact fo... | `v0iddo/instagram-profile-scraper` | $1.00 |
| Instagram reels transcript scraper: speech to text for public reels and video posts by link, or the latest... | `v0iddo/instagram-reels-transcript-scraper` | $14.00 |
| Instagram post details scraper for links of public posts and reels, no login or cookies: likes, comments co... | `v0iddo/instagram-post-details-scraper` | $1.00 |
| Website content crawler for any public website: follows links or sitemaps, each page as Markdown and clean... | `v0iddo/website-content-crawler` | $2.00 |
| TikTok profile scraper for public accounts, no login or cookies: one row for each username with exact follo... | `v0iddo/tiktok-profile-scraper` | $1.12 |
| Capture a public web page as a PNG, JPEG or WEBP image: any viewport size, full page, retina scaling, optio... | `v0iddo/url-screenshot` | $1.60 |
| YouTube channel scraper for public channels and playlists, no login or cookies: videos, Shorts and live str... | `v0iddo/youtube-channel-scraper` | $0.85 |
| TikTok video scraper for video links, accounts and hashtags, without login or cookies: views, likes, commen... | `v0iddo/tiktok-video-scraper` | $0.90 |
| Similarweb scraper for top websites rankings by category: global rank, domain, category, rank change, avera... | `v0iddo/similarweb-scraper` | $1.15 |
| Google Trends scraper for the Trending Now list, many countries in one run: every trend with the search vol... | `v0iddo/google-trends-trending-now` | $0.80 + $0.004/start |
| TikTok transcript scraper: the speech of public videos as text, by link, account or hashtag, without login. | `v0iddo/tiktok-transcript-scraper` | $0.90 |
| Audio transcription with Whisper: speech to text from audio and video files and podcast episodes, with time... | `v0iddo/audio-transcription` | $6.00 |
| Image to text OCR for photos, screenshots, receipts, signs and scanned pages: the text of each image with i... | `v0iddo/image-to-text-ocr` | $0.90 |
| Telegram channel scraper for public channels: every post with its text, date, views, reactions, links, phot... | `v0iddo/telegram-channel-scraper` | $0.74 |
| Video frame extractor: still frames as JPEG, PNG or WebP with timecodes: one every N seconds, evenly spaced... | `v0iddo/video-frame-extractor` | $1.50 |
| Google Autocomplete scraper for keyword suggestions from Google Search, YouTube, Shopping and Images, with... | `v0iddo/google-autocomplete-scraper` | $0.10 |
| Threads profile scraper for public accounts, no login or cookies: followers, bio, links, verified badge and... | `v0iddo/threads-profile-scraper` | $1.50 |
| Internshala scraper for internships and fresher jobs in India: title, company, city, stipends or salaries a... | `v0iddo/internshala-scraper` | $0.26 |
| Bulk file downloader: saves the files of links, web pages, a CSV or Google Sheet, or another actor's datase... | `v0iddo/bulk-file-downloader` | $2.00 |
| Merge datasets from Apify, plus JSON, CSV and Excel file links, into one and remove duplicates by chosen fi... | `v0iddo/merge-datasets` | $0.18 |
| Airbnb rooms scraper: search a city or area with dates, guests and price limits, or paste listing links. | `v0iddo/airbnb-rooms-scraper` | $0.90 |
| Snapchat scraper for public creator profiles: name, subscribers, bio, and the Spotlight stats of each video... | `v0iddo/snapchat-scraper` | $1.69 + $0.001/start |
| Domain availability checker in bulk: paste domains, or try one name in many extensions (.com, .net, .org, .... | `v0iddo/domain-availability-checker` | $0.38 |
| Hiring Cafe scraper for job listings from Hiring.Cafe: title, company, location, workplace type, seniority,... | `v0iddo/hiring-cafe-scraper` | $0.85 |
| Extract the text of PDF files page by page, as plain text or as Markdown with headings, bold, lists and par... | `v0iddo/pdf-text-extractor` | $2.90 |
| Convert, compress and resize images between PNG, JPEG, WEBP, GIF, BMP, TIFF and ICO: set the quality, a tar... | `v0iddo/image-converter` | $1.08 |
| Y Combinator scraper for the whole YC company directory: search by word, batch, industry, region, status, t... | `v0iddo/y-combinator-scraper` | $0.45 |
| On page SEO audit for any public web pages: title, meta description, headings, canonical, indexability, str... | `v0iddo/seo-audit` | $2.00 |
| Twitch scraper for public channels of streamers, live streams, clips, videos and categories, no login: foll... | `v0iddo/twitch-scraper` | $1.50 |
| Made in China scraper for Made-in-China.com product search pages by keyword: product, price range, supplier... | `v0iddo/made-in-china-scraper` | $1.44 |
| Moz scraper for the Moz Top 500 Websites list: rank, root domain, DA score, and linking root domain count. | `v0iddo/moz-scraper` | $0.90 |
| Bluesky scraper without login (bsky.app): posts of accounts and custom feeds, posts that hold your words, a... | `v0iddo/bluesky-scraper` | $0.72 |
| Y Combinator jobs scraper for every open job at YC startups that are hiring. | `v0iddo/ycombinator-was-scraper` | $0.50 |
| Turn an HTML document into a print-ready PDF with page size, margins, orientation and page-numbered header... | `v0iddo/html-to-pdf` | $3.40 |
| Truth Social scraper for public posts from accounts via the public REST API. | `v0iddo/truth-social-scraper` | $2.00 |
| Tennis scores API: ATP and WTA match results of any day with set by set scores, tiebreaks, winner and odds... | `v0iddo/tennis-scores-api` | $2.00 |
| Luma event scraper for every public event around a city, not only the 20 on its page. | `v0iddo/luma-event-scraper` | $2.00 |
| Gumroad scraper for digital products on Discover: name, price and currency, pay what you want, type, rating... | `v0iddo/gumroad-scraper` | $2.55 |
| Scrape the ForexFactory economic calendar into rows with date, time (ET), currency, impact level, event nam... | `v0iddo/forexfactory-economic-calendar` | $1.41 |
| Reclame Aqui scraper for Brazilian companies: every complaint with its title, full text, status, category,... | `v0iddo/reclame-aqui-scraper` | $2.00 |
| WHOIS lookup for any domain: registrar, creation and expiry dates, domain age, days to expiry, name servers... | `v0iddo/whois-domain-lookup` | $1.87 |
| France Travail scraper for francetravail.fr (ex Pole Emploi) jobs (offres emploi, alternance) by keyword, t... | `v0iddo/francetravail` | $0.81 |
| ALDI scraper for ALDI Australia groceries by search word, category, offer list or Special Buys date: name,... | `v0iddo/aldi-au-scraper` | $0.50 + $0.005/start |
| Kwai scraper for public videos and creators: caption, hashtags, views, likes, comment and share counts, dur... | `v0iddo/kwai-scraper` | $1.69 |
| Apna.co scraper for job listings in India: title, company, city and area, monthly salary range in INR, offi... | `v0iddo/apna-co-scraper` | $0.78 |
| North Data scraper for European company profiles from northdata.com: company name, register number, court,... | `v0iddo/north-data-scraper` | $2.34 |
| Creator leads scraper for Substack newsletter profiles by creator handle: publication name, URL, descriptio... | `v0iddo/creator-leads-scraper` | $2.00 |
| Canada jobbank scraper for jobbank.gc.ca: jobs by keyword, NOC code, city or province with employer, salary... | `v0iddo/jobbank` | $0.70 |
| JobTeaser job scraper for listings from jobteaser.com: title, company, location, contract type, posted time... | `v0iddo/jobteaser-job-scraper` | $0.79 |
| Coles scraper for Coles Australia products by search word, department, category or the specials pages: pric... | `v0iddo/coles-scraper` | $0.50 + $0.005/start |
| Stocktwits scraper for stock and crypto messages with the Bullish or Bearish label, likes, replies, cashtag... | `v0iddo/stocktwits-scraper` | $0.40 |
| Karriere.at scraper for Austrian job postings: title, company, salary from and to with its period, place, h... | `v0iddo/karriere-at-scraper` | $1.27 |
| Talabat scraper for restaurant listings by search term (cuisine or restaurant name, such as pizza) and coun... | `v0iddo/talabat-scraper` | $0.71 |
| Myntra product scraper for category and search listing pages: product rows with product ID, name, brand, pr... | `v0iddo/myntra-product-scraper` | $1.61 |
| PeoplePerHour job scraper for freelance jobs by keyword or category: title, description, budget, currency,... | `v0iddo/peopleperhour-job-scraper` | $0.85 |
| Sikayetvar scraper for Turkish brands: complaints with full text, topic, date, status and brand scores. | `v0iddo/sikayetvar-scraper` | $1.92 |
| DuckDuckGo scraper for web search results as structured rows: title, URL, snippet, position, and query. | `v0iddo/duckduckgo-scraper` | $1.00 |
| Rakuten Japan listings scraper for Rakuten Ichiba search results: product rows with title, JPY price, shop... | `v0iddo/rakuten-japan-listings-scraper` | $1.28 |
| Scrape IT job offers from JustJoin.it in Poland: title, company, city, work mode, seniority, tech stack, sa... | `v0iddo/justjoin-it` | $0.50 |
| Nykaa scraper for beauty products on nykaa.com. | `v0iddo/nykaa-scraper` | $2.07 |
| Scrape StubHub events by search term (performer, team, venue) or from performer, category and event page li... | `v0iddo/stubhub` | $2.55 |
| Hostelworld scraper for hostels in any city: name, rating and its seven parts, reviews count, lowest dorm b... | `v0iddo/hostelworld-scraper` | $1.27 |
| TheFork restaurant reviews scraper for city listing pages: restaurant rows with name, cuisine, address, The... | `v0iddo/thefork-restaurant-reviews-scraper` | $2.04 |
| BusinessesForSale scraper for businesses and franchises for sale in 27 countries and worldwide: asking pric... | `v0iddo/businessesforsale-scraper` | $0.72 |
| Elempleo scraper for Colombia jobs (empleos) from elempleo.com, the second largest: title, company, city, s... | `v0iddo/elempleo-scraper` | $0.85 |
| Snapchat ads scraper for Snap's public ad libraries: ads shown in the EU by advertiser with headline, landi... | `v0iddo/snapchat-ads-scraper` | $0.68 |
| Meteojob scraper for French job offers: title, company, salary from and to with its period, town, postcode,... | `v0iddo/meteojob-scraper` | $0.85 |
| Posh.vip scraper for party, nightlife and social events in 15 US cities: title, local and UTC start, venue,... | `v0iddo/posh-vip-scraper` | $1.68 |
| Convert a date and time between IANA time zones with exact daylight-saving handling, inspect a zone's offse... | `v0iddo/time-zone-converter` | $1.00 |
| Transentreprise scraper for businesses for sale in France: every offer of the CCI and CMA marketplace with... | `v0iddo/transentreprise-scraper` | $2.00 |
| Royal Caribbean scraper for cruises and cabin prices: every sailing of Royal Caribbean and Celebrity Cruise... | `v0iddo/royal-caribbean-scraper` | $1.00 |
| Screener.in scraper for Indian listed company fundamentals: market cap, P/E, ROCE, ROE, book value, dividen... | `v0iddo/screener-in-scraper` | $2.13 |
| Ricardo scraper for Swiss marketplace listings: title, price in CHF, current bid, bids, buy now price, end... | `v0iddo/ricardo-scraper` | $0.85 |
| Djinni.co job scraper for tech job listings: title, company, category, salary range, experience, employment... | `v0iddo/djinni-co-job-scraper` | $0.81 |
| Capcut trending templates scraper for category pages on capcut.com. | `v0iddo/capcut-trending-templates-scraper` | $1.98 |
| PriceCharting product scraper for video games, Pokemon and other trading cards, comics and coins: loose, co... | `v0iddo/pricecharting-product-scraper` | $2.00 |
| falabella scraper for Falabella Chile: name, brand, price, CMR card price, crossed price, discount, rating,... | `v0iddo/falabella-scraper` | $1.27 |
| rbauction scraper for Ritchie Bros heavy equipment and truck auctions: make, model, year, hours or mileage,... | `v0iddo/rbauction-scraper` | $1.80 |
| Sitemap URL extractor and sitemap index crawler. | `v0iddo/sitemap-url-extractor` | $1.00 |
| CarGurus zipcode search scraper for vehicle listings by ZIP code: VIN, make, model, year, trim, price, MSRP... | `v0iddo/cargurus-zipcode-search-scraper` | $0.85 |
| Eluta.ca job scraper for Canadian job listings by keyword and location. | `v0iddo/eluta-ca-job-scraper` | $0.77 |
| Homeless.co.il scraper for Israel real estate, with ad.co.il as a second site (85,000 more ads): a source b... | `v0iddo/homeless-co-il-scraper` | $3.82 |
| Arbeitnow scraper for jobs in Germany: title, company, city, salary from and to, job type, tags, remote and... | `v0iddo/arbeitnow-scraper` | $0.45 |
| Magneto365 scraper for jobs in Colombia (empleos): title, company, city, monthly salary range in COP, contr... | `v0iddo/magneto365-scraper` | $1.27 |
| momo scraper for momoshop.com.tw in Taiwan: name, brand, price, list price, discount, member price, stock,... | `v0iddo/momo-scraper` | $1.27 |
| Wongnai scraper for Thailand: restaurants, cafes, spas, hotels and shops with rating, price range, hours, o... | `v0iddo/wongnai-scraper` | $2.55 |
| Validate a JSON document, or up to 1000 of them, against a JSON Schema (draft 7, 2019-09 or 2020-12) and li... | `v0iddo/validate-json-schema` | $7.72 |
| Meinestadt.de job scraper for Germany jobs (Stellenanzeigen): search by job title and city or paste list pa... | `v0iddo/meinestadt-de-job-scraper` | $2.68 |
| MLB daily scoreboard scraper for game scores from the official Stats API: game ID, teams, final score, R H... | `v0iddo/mlb-daily-scoreboard-scraper` | $2.00 |
| World Bank tenders scraper for procurement notices of World Bank projects in 150 countries: open invitation... | `v0iddo/world-bank-tenders-scraper` | $1.70 |
| Sortlist company agency scraper for marketing, web design and software agencies: every agency of a service,... | `v0iddo/sortlist-company-agency-scraper` | $1.27 |
| FreeJobAlert scraper for India's government job notifications: recruiting board and organization, post, num... | `v0iddo/freejobalert-scraper` | $2.00 |
| FreeWork scraper for French IT job postings and contractor missions: title, company, place, contract types,... | `v0iddo/freework-scraper` | $1.70 |
| GeBIZ scraper for Singapore government procurement: open tenders and quotations with agency, category, publ... | `v0iddo/gebiz-scraper` | $2.00 |
| Render an HTML snippet to a PNG, JPEG or WEBP image at any width, with retina scaling and transparent backg... | `v0iddo/html-to-image` | $2.27 |
| Turn text or a URL into a crisp QR code as PNG or SVG, with size and error-correction control. | `v0iddo/qr-code-generator` | $1.70 |

## Other ways to call them

- Apify MCP server, only these Actors as tools: `https://mcp.apify.com/?actors=v0iddo/google-maps-scraper,v0iddo/instagram-profile-scraper,v0iddo/instagram-reels-transcript-scraper,v0iddo/instagram-post-details-scraper,v0iddo/website-content-crawler,v0iddo/tiktok-profile-scraper,v0iddo/url-screenshot,v0iddo/youtube-channel-scraper,v0iddo/tiktok-video-scraper,v0iddo/similarweb-scraper`
- One HTTP request, any language (returns the JSON rows):

      curl -X POST "https://api.apify.com/v2/acts/v0iddo~google-maps-scraper/run-sync-get-dataset-items" \
        -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' -d '{"searchQueries": ["coffee shop"], "location": "Berlin", "language": "en", "maxItems": 20}'

## Troubleshooting

- 0 rows: the input does not match the site (a wrong link, slug or country); compare it with the example in the
  index, then run again with a small cap.
- A site refused the run or showed a check page: the run's status message says so. Run again later or with fewer
  items; the Actors never bypass logins or captchas.
- Run stopped at the cap: raise the row cap or the run's maximum charge; you pay only for rows returned.
- Unknown field in the input: fetch the schema again (step 2); fields change between versions.
