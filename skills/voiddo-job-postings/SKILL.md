---
name: voiddo-job-postings
description: "Collect open job postings from company careers pages (Greenhouse, Lever, Ashby, Workday, Workable and more) and national job boards into one table: title, company, location, remote flag, posting date, salary where the employer publishes it, and the link. Routes to 35 pay-per-result Apify Actors by vøiddo. Use when the user asks to find jobs, scrape job postings, export a company's careers page, monitor new roles, collect salary data, build a job board feed, track hiring at competitors."
author: vøiddo
author_url: https://voiddo.com
license: MIT
metadata:
  category: data-extraction
  keywords: "jobs, job-postings, careers-page, greenhouse, lever, ashby, workday, workable, ats, salary-data, recruiting"
---

# Job postings from careers pages and job boards

Disclosure: every Actor this skill routes to is built and maintained by vøiddo (Apify Store developer `v0iddo`).
They are pay-per-result Actors on the Apify Store; no referral or tracking parameters are used.

Collect open job postings from company careers pages (Greenhouse, Lever, Ashby, Workday, Workable and more) and national job boards into one table: title, company, location, remote flag, posting date, salary where the employer publishes it, and the link.

## Example prompts

Prompts this skill handles:

- "Export every open job at Spotify, Notion and Discord to a CSV with location and remote flag."
- "Which engineering roles did NVIDIA post on its Workday site in the last 7 days?"
- "Give me remote data engineer jobs from these careers pages, only the new ones since yesterday."

Out of scope (the boundary): LinkedIn Jobs or Google Jobs: this skill does not cover them.

## Prerequisites

- An Apify account ([sign up](https://apify.com)); a new account gets $5 of platform credit every month.
- Authentication: `apify login` (Apify CLI), or an `APIFY_TOKEN` environment variable from
  [Console > Settings > Integrations](https://console.apify.com/settings/integrations).

## Workflow

1. Pick the Actor from the routing table by the site or source the user names. Each Actor's tested example input,
   output fields and price are in [references/actor-index.md](references/actor-index.md).
2. Fetch the live input schema and build the input from the example, changing only what the user asked for:

       apify actors info "v0iddo/linkedin-jobs-scraper" --input --json --user-agent voiddo-skills/voiddo-job-postings 2>/dev/null

3. Size the run before it starts: cost is about rows x price per 1,000 / 1,000. Set the row cap
   (`maxItems` on most of these Actors) and tell the user the estimate when it is over $1.
4. Run the Actor and read the rows:

       apify actors call "v0iddo/linkedin-jobs-scraper" -i '{"searchTerms": ["data analyst"], "locations": ["United States"], "postedWithin": "week", "maxItems": 20}' --json --user-agent voiddo-skills/voiddo-job-postings 2>/dev/null

5. Check before you deliver: the row count, empty columns, and rows whose fields say an item failed (several
   Actors return one row per input that could not be read, with the reason). Report what was asked, what came back
   and what is missing.

## Actor routing

| User need | Actor ID | Per 1,000 results |
| --- | --- | --- |
| LinkedIn jobs scraper for the public job search, no login: title, company, place, date posted, salary as sh... | `v0iddo/linkedin-jobs-scraper` | $0.85 |
| All jobs scraper: one run over the job boards we read for a country, or over company career sites on Greenh... | `v0iddo/all-jobs-scraper` | $1.00 |
| India jobs feed: one scraper run over Instahyre, Apna.co, Hirist, IIMJobs and Internshala. | `v0iddo/india-jobs-feed` | $1.50 |
| Poland jobs feed: one scraper run over Pracuj.pl, JustJoin.it, No Fluff Jobs and RocketJobs.pl. | `v0iddo/poland-jobs-feed` | $2.00 + $0.010/start |
| Remote jobs scraper for Remote OK, We Work Remotely, Jobicy, Working Nomads and Arbeitnow in one feed: titl... | `v0iddo/remote-jobs-scraper` | $0.50 |
| Ashby jobs API and scraper. | `v0iddo/ashby-public-jobs` | $1.70 |
| Instahyre jobs scraper for India: title, company, locations, skills, experience in years, posting date, emp... | `v0iddo/instahyre-jobs-scraper` | $0.82 |
| ATS jobs scraper for career site jobs from 11 systems: Greenhouse, Lever, Workday, Ashby, SmartRecruiters,... | `v0iddo/ats-jobs-scraper` | $3.00 + $0.005/start |
| Greenhouse jobs API and scraper. | `v0iddo/greenhouse-public-jobs` | $0.20 |
| Wellfound jobs scraper for startups (AngelList Talent) by role and location, remote jobs or a search page:... | `v0iddo/wellfound-jobs-scraper` | $0.50 |
| Workday jobs scraper for every open job on any Workday careers site (myworkdayjobs.com): title, location, c... | `v0iddo/workday-jobs-scraper` | $0.90 |
| Lever jobs API and scraper. | `v0iddo/lever-public-jobs` | $0.20 |
| Seek scraper for job ads on seek.com.au and seek.co.nz, no login: title, company, place, salary with min, m... | `v0iddo/seek-scraper` | $1.02 |
| Hirist jobs scraper for India tech jobs from hirist.tech: title, company, locations, experience in years, s... | `v0iddo/hirist-jobs-scraper` | $0.50 |
| For recruiters and HR analysts: only new, changed or expired Computrabajo job offers in 18 LATAM countries,... | `v0iddo/computrabajo-job-alerts` | $2.00 |
| Reed jobs scraper for UK job postings from reed.co.uk: title, company, agency or employer, place, county, r... | `v0iddo/reed-jobs-scraper` | $0.42 |
| Computrabajo scraper for jobs in 18 Latin American countries: title, company with rating, city, region, sal... | `v0iddo/computrabajo-scraper` | $1.39 + $0.000/start |
| Watch pracuj.pl searches and get only new, changed or expired job offers, with salary and link, in one aler... | `v0iddo/pracuj-pl-job-alerts` | $2.00 |
| Scrape job postings from IrishJobs.ie and Jobs.ie in Ireland: title, company, town, county, salary in EUR w... | `v0iddo/irishjobs-scraper` | $1.23 |
| Jobs.ch scraper for Swiss job postings from jobs.ch and jobup.ch: title, company, address, canton, workload... | `v0iddo/jobs-ch-scraper` | $0.90 |
| Scrape Freelancer.com job listings by skill: project title, description, average bid and whether it is hour... | `v0iddo/freelancer-jobs-projects-scraper` | $0.11 |
| Pracuj.pl scraper for Polish job postings: title, company, workplaces and address, salary per contract type... | `v0iddo/pracuj-pl-scraper` | $0.95 + $0.004/start |
| Scrape job listings from Kariyer.net, the largest job board in Turkey, by city, keyword or listing link. | `v0iddo/kariyer-scraper` | $0.84 |
| Scrape open job postings from joinhandshake.com into structured rows: title, department, employment type, l... | `v0iddo/handshake-jobs` | $0.85 |
| iimjobs scraper for India finance, sales, consulting, HR and operations jobs from iimjobs.com: company, loc... | `v0iddo/iimjobs-scraper` | $4.25 |
| Scrape IT job offers from No Fluff Jobs (nofluffjobs.com) in Poland: title, company, category, seniority, m... | `v0iddo/nofluffjobs` | $0.54 |
| WeWorkRemotely jobs scraper for remote job listings from weworkremotely.com by category or keyword. | `v0iddo/weworkremotely-jobs-scraper` | $0.85 |
| rocketjobs.pl scraper that collects Polish job offers: title, company, salary range, city, contract type, c... | `v0iddo/rocketjobs-pl-scraper` | $0.85 |
| Catho jobs scraper for Brazilian job postings on catho.com.br: title, company, city, salary in BRL, benefit... | `v0iddo/catho-jobs-scraper` | $0.79 |
| JobServe scraper for UK IT, engineering and finance jobs: title, agency or employer, location, day rate or... | `v0iddo/jobserve-scraper` | $1.85 |
| Rozee.pk jobs scraper for listings by keyword and optional city. | `v0iddo/rozeepk-jobs-scraper` | $0.79 |
| Scrape Brazilian job postings from Gupy, the hiring system of most large employers in Brazil: title, compan... | `v0iddo/gupy-scraper` | $0.50 |
| Get a salary benchmark for any job title from Computrabajo postings in 18 Latin American countries: monthly... | `v0iddo/computrabajo-salary-benchmark` | $490.00 |
| Mercor jobs scraper for the open listings of work.mercor.com: title, field, commitment, hourly rate from an... | `v0iddo/mercor-jobs-scraper` | $1.00 |
| Get a salary benchmark for any job title from pracuj.pl postings in Poland: gross monthly median, quartiles... | `v0iddo/pracuj-pl-salary-benchmark` | $490.00 |

## Other ways to call them

- Apify MCP server, only these Actors as tools: `https://mcp.apify.com/?actors=v0iddo/linkedin-jobs-scraper,v0iddo/all-jobs-scraper,v0iddo/india-jobs-feed,v0iddo/poland-jobs-feed,v0iddo/remote-jobs-scraper,v0iddo/ashby-public-jobs,v0iddo/instahyre-jobs-scraper,v0iddo/ats-jobs-scraper,v0iddo/greenhouse-public-jobs,v0iddo/wellfound-jobs-scraper`
- One HTTP request, any language (returns the JSON rows):

      curl -X POST "https://api.apify.com/v2/acts/v0iddo~linkedin-jobs-scraper/run-sync-get-dataset-items" \
        -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' -d '{"searchTerms": ["data analyst"], "locations": ["United States"], "postedWithin": "week", "maxItems": 20}'

## Troubleshooting

- 0 rows: the input does not match the site (a wrong link, slug or country); compare it with the example in the
  index, then run again with a small cap.
- A site refused the run or showed a check page: the run's status message says so. Run again later or with fewer
  items; the Actors never bypass logins or captchas.
- Run stopped at the cap: raise the row cap or the run's maximum charge; you pay only for rows returned.
- Unknown field in the input: fetch the schema again (step 2); fields change between versions.
