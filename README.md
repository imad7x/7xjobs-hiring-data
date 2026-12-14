# 7xjobs hiring data

Monthly snapshots of the job openings that companies list on their own career sites in India, the United States,
the United Kingdom, Canada, Germany, Singapore, Australia and the UAE, collected by
[7xjobs.com](https://7xjobs.com). Counts and shares only: the ads themselves are on 7xjobs.com.

## Latest snapshot: 14 December 2026

94,297 open postings in all. 163 remote postings are open to people anywhere and
carry no country, so they are not in the country rows.

| Country | Open postings | Companies | Pay stated | Remote | Hybrid | Reposted | Open 90+ days |
|---|--:|--:|--:|--:|--:|--:|--:|
| [United States](https://7xjobs.com/jobs-in-usa) | 45,863 | 1,341 | 68.5% | 33.0% | 11.0% | 1.3% | 31.3% |
| [India](https://7xjobs.com/jobs-in-india) | 32,958 | 901 | 1.0% | 5.5% | 12.0% | 3.5% | 26.8% |
| [United Kingdom](https://7xjobs.com/jobs-in-uk) | 7,937 | 746 | 17.2% | 35.8% | 18.1% | 1.1% | 25.3% |
| [Canada](https://7xjobs.com/jobs-in-canada) | 5,312 | 492 | 57.3% | 47.9% | 11.8% | 1.3% | 24.4% |
| [Germany](https://7xjobs.com/jobs-in-germany) | 3,492 | 377 | 17.4% | 42.6% | 8.0% | 1.0% | 40.5% |
| [Singapore](https://7xjobs.com/jobs-in-singapore) | 1,607 | 244 | 5.0% | 23.7% | 11.0% | 1.1% | 31.7% |
| [Australia](https://7xjobs.com/jobs-in-australia) | 1,172 | 253 | 10.0% | 36.3% | 12.9% | 0.9% | 28.4% |
| [United Arab Emirates](https://7xjobs.com/jobs-in-uae) | 559 | 138 | 9.1% | 43.8% | 7.3% | 0.2% | 29.3% |

Live figures, updated every half hour: [7xjobs.com/market](https://7xjobs.com/market#data).

## Files

`latest/` holds the newest snapshot; `snapshots/YYYY-MM-DD/` keeps each one. Every snapshot has the same five
files (percentages are of the row's open postings):

| File | One row per | Columns |
|---|---|---|
| `countries.csv` | country | postings, companies hiring, % stating pay, % remote, % hybrid, % reposted, % first posted 90+ days ago |
| `roles.csv` | country and role (roles with 100+ postings in that country) | postings, % stating pay |
| `companies.csv` | country and company (top 25 with 25+ postings) | postings, % stating pay |
| `experience.csv` | country and years of experience asked (the posting's stated minimum) | postings, % |
| `notice.csv` | notice period, all countries (only the few postings that state one) | postings, % |

## How the figures are made

- Source: companies' own hiring systems (Workday, Oracle, Greenhouse, Lever, Ashby, iCIMS, SmartRecruiters and
  others), read daily. Jobs that only appear on job boards are left out, and so are copies of the same ad.
- A posting is one opening as the company lists it, one per city, so one job hiring in three cities counts three
  times. A posting can count in more than one country.
- Pay stated means the posting itself gives a figure. Nothing is estimated.
- Reposts are only those seen since our first crawl on 8 Nov 2026, so early snapshots undercount them.
- Each snapshot is the open postings on its date, not the postings of the whole month.

## Licence

[CC BY 4.0](LICENSE): use the data for anything, crediting "7xjobs.com" with a link to https://7xjobs.com.

## Snapshots

- [2026-12-14](snapshots/2026-12-14/)
