---
title: Methodology
page_title: Methodology
description: How JobMarket Lens collects job postings from S&P 500 career sites and turns them into comparable data.
---

How postings are collected, how each field is derived, and what the numbers can and cannot tell you.

## Collection

- **Companies:** all S&P 500 companies except Berkshire Hathaway; companies with two share classes count once (499 in all).
- **Sources:** each company's official career site only; read through its recruiting platform's public job feed or the structured job data on each posting page.
- **Our collector:** identifies itself with the user agent `JobMarketLens/0.1 (+https://www.jobmarketlens.com/about/methodology)` and signs its requests to Workday career sites with [Web Bot Auth](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/). The public key is at [/.well-known/http-message-signatures-directory](/.well-known/http-message-signatures-directory). It runs once a week from GitHub Actions and spaces its requests to each site.
- **Rules:** robots.txt and crawl delays are respected. A site that refuses access is recorded as blocked; nothing is estimated or filled in.
- **Schedule:** every Monday at 2:17 a.m. Eastern Time, right after each Monday-to-Sunday week ends, so the week is complete. The date at the bottom of the dashboard shows the latest update.
- **Scope:** the first full data collection covering every reachable company was on October 16, 2026, up to the newest 3,000 per company. Postings without a date are left out. The data covers postings dated October 5, 2026 (the first full Monday-to-Sunday week) through the end of the latest complete week.
- **Open and closed:** a posting missing from a later successful collection of its company is marked closed, with the date it was last seen.

## Fields

| Field | How it is derived |
| --- | --- |
| Occupation | 2018 Standard Occupational Classification (SOC) major group, from rules applied to the job title (company job family as fallback); otherwise Unclassified |
| Job level | Title keywords, then the company's level label, then years of experience |
| Degree and major | Lowest degree in the required qualifications, and the fields of study named after it, grouped into 30 broad majors |
| Experience | The first years-of-experience requirement stated |
| Skills, licenses | Matched against fixed dictionaries |
| Pay | The posted range; U.S. dollar ranges are annualized for comparison (hourly × 2,080, monthly × 12) |
| Work arrangement, schedule | Remote, hybrid or on-site; full-time, part-time, temporary or internship, as stated |
| Location | The first listed location, split into city, state and country. When a site gives only a city name, the state and country come from the [GeoNames](https://www.geonames.org) place list (CC BY 4.0), and only when the name clearly points to one place; otherwise they are not filled in |

Anything a posting does not state shows as "Not specified".

## Limitations

- Postings measure hiring intent, not hires.
- Coverage is incomplete: some career sites block automated access or have no online job board, and those companies are left out rather than estimated.
- Companies differ in how much detail they publish, and rule-based classification makes occasional mistakes.
- Posted pay ranges are what employers advertise, not what people earn.
