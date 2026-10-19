# Visa sponsor companies · 签证担保公司清单

An open list of tech and international companies that sponsor work visas — built from public data and real job postings, updated with [azjob.work](https://azjob.work).

一份公开的「愿意办工作签证的公司」清单：来自美国、英国政府的公开数据和公司官方招聘贴，和 [azjob.work](https://azjob.work) 同步更新。

<!-- stats -->
**405** companies · **333** with open jobs that say they sponsor visas · **120** with H-1B approvals (FY2025) · **137** on the UK register of licensed sponsors · updated 2026-10-19
<!-- /stats -->

## What's inside · 有什么

| File | What |
|---|---|
| [`data/companies.csv`](data/companies.csv) / [`.json`](data/companies.json) | Every company we track with a sponsorship signal: open jobs that say they sponsor visas, USCIS H-1B approvals in the latest fiscal year, and whether it is on the UK register of licensed sponsors. Each row links to the company's page on azjob with its open jobs. |
| [`data/h1b-top-employers.csv`](data/h1b-top-employers.csv) | The 200 employers with the most H-1B approvals (all employers, not only tech), latest fiscal year vs the year before. |

### Columns of `companies.csv`

| Column | Meaning |
|---|---|
| `company` | Company name as used on azjob |
| `industry`, `hq_country` | Industry and headquarters country (ISO code) |
| `open_jobs` | Open jobs on the company's official careers page today |
| `jobs_stating_visa_sponsorship` | How many of them **say** in the posting that they sponsor visas (e.g. "visa sponsorship available") |
| `h1b_approvals_latest_fy`, `h1b_fiscal_year` | USCIS H-1B approvals (new, continuing and change-of-employer petitions) |
| `uk_licensed_sponsor`, `uk_sponsor_routes` | On the UK Home Office register of licensed sponsors, and for which routes (e.g. Skilled Worker) |
| `hiring_countries` | Countries with open jobs |
| `azjob_page` | The company's page on azjob: open jobs, visa notes, H-1B record |

## How to use it · 怎么用

- **US (H-1B)**: a company with many approvals has the process and lawyers in place. Check `h1b_approvals_latest_fy`, then read the posting itself.
- **UK (Skilled Worker)**: the company must be on the register; `uk_licensed_sponsor = yes` means it is. Your salary still has to meet the threshold.
- **Europe**: most EU countries do not require a sponsor licence; look at `jobs_stating_visa_sponsorship`.
- **"Approvals" are not "this job sponsors"**: a company with H-1B history may still hire some roles without sponsorship. The posting has the final word.

美国看 H-1B 获批数，英国看是否在担保名单上，欧洲看招聘贴有没有写明支持签证；最终以招聘原文和公司答复为准。

Guides (Chinese): [US OPT / H-1B](https://azjob.work/guide/us-h1b-opt) · [UK Skilled Worker](https://azjob.work/guide/uk-skilled-worker) · [All visa guides](https://azjob.work/guide/) · Salary report: [azjob.work/report/salary](https://azjob.work/report/salary)

## Method · 方法

- Companies: the ones whose official careers pages azjob reads every day (Greenhouse, Lever, Ashby and other public job boards).
- "States visa sponsorship": read from the posting text; postings that require citizenship or security clearance count as "no".
- H-1B: [USCIS H-1B Employer Data Hub](https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub). Company names are matched exactly or by a reviewed override list; an unclear match shows nothing, because a wrong number is worse than none.
- UK: [Register of licensed sponsors: workers](https://www.gov.uk/government/publications/register-of-licensed-sponsors-workers), refreshed weekly.

Found a mistake? Open an issue.

## Licence · 许可

- The compiled list (`data/companies.*`) is licensed under [CC BY 4.0](LICENSE): free to use, please credit "azjob.work".
- H-1B figures are U.S. government works (public domain), from the USCIS H-1B Employer Data Hub.
- Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) (UK register of licensed sponsors).

Not legal advice. Visa rules change; check the official sources before you apply.
