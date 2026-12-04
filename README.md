# Hyderabad Tech Jobs 🟢

**A free, auto-updating board for software, data, AI, cloud and other tech roles in Hyderabad and remote — refreshed every 2 hours.**

### 👉 [Browse the live board »](https://ganeshreddy08.github.io/Hyd-Tech/)

---

## Why I built this

Job-hunting is a grind of open tabs. This board gathers public technology roles in Hyderabad and remote listings, with direct links to the original posting.

I got tired of checking job feeds by hand, so I built one that checks them for me.
The scheduled workflow refreshes its sources every two hours and filters to technology roles. Remote jobs are open worldwide, with a country filter populated from the current results. No account is needed.

## Who it helps

- **Freshers and new grads** looking for entry-level roles
- **Experienced engineers** filtering from 0 to 9+ years
- **Career switchers** looking for Hyderabad or remote technology roles

If that's you, this is yours to use freely.

## A note 🍀

Job searching is hard, and it can make you feel small — especially when you're doing it from
a new country, a new field, or after a setback. Please remember: a rejection is one company on
one day, not a verdict on you. The right role often comes after the one that felt like "the
one." Keep applying, keep building, keep going. You only need it to work **once**.

This board exists to take one annoying part off your plate so you have more energy for the
parts that matter. Rooting for you. 💚

---

| | |
| --- | --- |
| 🔄 **Refresh** | every 2 hours via GitHub Actions |
| 🎯 **Scope** | Hyderabad and remote technology roles; Hyderabad hybrid where the source labels it |
| 🏢 **Sources** | public job feeds and configured company/staffing career pages |
| 🧹 **Filtered** | software, data, AI/ML, cloud, security, QA and other IT roles |
| 📦 **Archive** | full searchable board at [`docs/index.html`](docs/index.html) · raw data in [`data/jobs.json`](data/jobs.json) |
| 🧭 **Sibling** | [JobsBuddy](https://github.com/SIDDARTHAREDDY8/JobsBuddy) does the same for full-time, H1B-sponsor roles |

## 🆕 Live Jobs

<!-- JOBS:START -->
### 🆕 15 new roles this update · 432 tracked total · updated `2026-12-04T09:06:40+00:00`

| Firm | New roles |
| --- | ---: |
| Root Insurance | 10 |
| TRU Staffing Partners | 3 |
| Sermo | 1 |
| Hyland Software | 1 |

| Role | Firm | Location | Found |
| --- | --- | --- | --- |
| [AI Marketer](https://remoteOK.com/remote-jobs/remote-ai-marketer-sermo-1138497) | Sermo | Remote (Worldwide) | 2026-12-04 |
| [AI Advisor](https://jobs.trustaffingpartners.com/?jobid=7492#/jobs/7492) | TRU Staffing Partners | Anywhere | 2026-12-04 |
| [Senior Data Engineer](https://jobs.trustaffingpartners.com/?jobid=7606#/jobs/7606) | TRU Staffing Partners | Anywhere | 2026-12-04 |
| [Platform Engineer, U.S.](https://jobs.trustaffingpartners.com/?jobid=7610#/jobs/7610) | TRU Staffing Partners | Anywhere | 2026-12-04 |
| [Engineering Manager II, AI Systems](https://ats.rippling.com/joinroot/jobs/436fa07d-a14c-4778-9fd1-2ee5efb8430c) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Lead Data Scientist, Telematics](https://ats.rippling.com/joinroot/jobs/bae91667-0606-40bb-9ff5-ee606d82ef72) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Lead Software Engineer, AI Platform](https://ats.rippling.com/joinroot/jobs/3c8a3de6-12c7-4fa8-aa35-5ba7909145d0) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Principal Software Engineer](https://ats.rippling.com/joinroot/jobs/4d54fd0e-2d2d-48e8-803a-e4b4720c80a0) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Senior Security Engineer - Data Security](https://ats.rippling.com/joinroot/jobs/bd4002aa-91a5-4338-87f9-9816dd00e999) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Staff Data Engineer](https://ats.rippling.com/joinroot/jobs/273bd499-90f1-47fd-9ea5-bf5e427260d5) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Staff Data Scientist / ML Engineer, LTV](https://ats.rippling.com/joinroot/jobs/478d6fff-8380-4fa1-beaa-cc8b1c063b23) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Staff Machine Learning Engineer, Pricing Platform](https://ats.rippling.com/joinroot/jobs/eb244920-c537-4fdc-a01c-0fc811a35630) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Staff Software Engineer](https://ats.rippling.com/joinroot/jobs/913143f4-df5f-45e7-8ee8-652d907807b8) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Staff Software Engineer, AI Systems](https://ats.rippling.com/joinroot/jobs/81f9b048-86d1-40cf-bdc4-200643cf551f) | Root Insurance | Remote (United States) | 2026-12-04 |
| [Cloud Support Analyst](https://careers-hyland.icims.com/jobs/14959/cloud-support-analyst/job?in_iframe=1) | Hyland Software | Hyderabad, TG | 2026-12-04 |
<!-- JOBS:END -->

## How it works

```
config/firms.yaml   →  one entry per firm (URL + how to read its job cards)
scraper/engine.py   →  fetch each firm (api / api_html / dom / apify_search)
scraper/filters.py  →  keep tech roles in Hyderabad or remote
scraper/store.py    →  dedupe + first-seen tracking into data/jobs.json
build_site.py       →  render data/jobs.json into docs/index.html (GitHub Pages)
build_readme.py     →  inject newly-found roles into this README (JOBS markers)
.github/workflows   →  run every 2 hours, commit fresh jobs + site + README
```

Each firm can run in one of two modes:

- **`dom`** — Playwright renders the page and reads job cards via CSS selectors.
  Works on any site. Breaks if the firm redesigns (just re-fix the selectors).
- **`api`** — call the JSON endpoint the page itself calls (DevTools → Network → XHR).
  Faster and more stable. Use it when you can find the endpoint.

## Setup

```bash
cd HyderabadTechJobs
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m playwright install chromium
```

## Run

```bash
python run.py                      # all firms
python run.py --only "TEKsystems"  # one firm
python run.py --headful            # watch the browser (debug selectors)
python build_site.py               # rebuild the HTML board
open docs/index.html
```

## Calibrating a firm  (the one manual step)

Career pages differ, so each firm needs its selectors confirmed once:

1. Open the firm's job-search URL in Chrome.
2. Right-click a job listing → **Inspect**.
3. Find the repeating container element → that's your `card` selector.
4. Inside it, find the title / location / link elements → fill those selectors.
5. Run `python run.py --only "<Firm>" --headful` and watch it pull jobs.

**Tip:** before writing selectors, check the **Network → XHR** tab. If you see a
clean JSON request returning the jobs, switch that firm to `mode: api` instead —
it's far more reliable than scraping rendered HTML.

## Adding more firms

Append to `config/firms.yaml`. Your Desktop already has
`Comprehensive_List_of_US_Tech_Staffing_&_Vendor_Companies.pdf` — pull names from there.

## Notes / honesty

- These firms **want** their jobs found (that's how they fill reqs), so listings are
  public — no login wall.
- Be polite: the 2-hour cron is the refresh interval. Don't hammer.
- Some firms use anti-bot (Cloudflare). If a firm returns nothing in `dom` mode,
  it may need `mode: api` or an Apify Actor.
- Selectors in `firms.yaml` are **starting points** and must be confirmed live.
