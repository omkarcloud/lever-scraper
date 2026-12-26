# 💼 Lever Scraper

Lever Scraper is a **free and open-source** scraper that gets you **unlimited** Lever job data from 1,500+ companies for free.

## ✨ What Can I Get?

- 🔍 **Search 61,000+ live jobs at 1,500+ companies** — keyword, location, remote, country, salary & posting date
- 📄 **Full job postings** — description, requirements, benefits, salary, team & company logo
- 🏢 **Company hiring profiles** — open roles, hiring pace, jobs by team, location & workplace type
- 📝 **Application forms & new-job feeds** — every question an application asks, plus jobs posted in the last 24h or 7 days

## 🎥 Example: A Full Lever Job Posting

```json
{
  "id": "dab396d4-2f14-4796-aac0-0d82883dccf0",
  "title": "Forward Deployed Software Engineer",
  "link": "https://jobs.lever.co/palantir/dab396d4-2f14-4796-aac0-0d82883dccf0",
  "apply_link": "https://jobs.lever.co/palantir/dab396d4-2f14-4796-aac0-0d82883dccf0/apply",
  "company": {
    "slug": "palantir",
    "name": "Palantir Technologies",
    "logo": "https://lever-client-logos.s3.us-west-2.amazonaws.com/b8300af6-ed1c-4d0b-8956-cee7839555b9-1599675095718.png"
  },
  "team": "Delta",
  "location": "New York, NY",
  "commitment": "Full-time",
  "workplace_type": "hybrid",
  "country": "US",
  "posted_at": "2014-01-23T00:00:00Z",
  "description": {
    "opening": { "text": "A World-Changing Company\n\nPalantir builds the world’s leading software for data-driven decisions and operations…" },
    "sections": [
      { "title": "What We Value", "items": ["Experience or curiosity about working with and using large scale data to take on valuable business problems."] },
      { "title": "What We Require", "items": ["1+ years of relevant, post-college work experience."] }
    ],
    "closing": { "text": "Salary\n\nThe salary range for this position is estimated to be $135,000 - $200,000/year…" }
  }
}
```

*Trimmed for readability.*

## 🚀 Unlimited Free Lever Data — Get It in 60 Seconds

1️⃣ Clone and install:
```bash
git clone https://github.com/omkarcloud/lever-scraper
cd lever-scraper
python -m pip install -r requirements.txt
```

2️⃣ Start the API:
```bash
python run.py
```

3️⃣ Get your first data:
```bash
curl "http://localhost:8000/jobs/search?companies=spotify,palantir&query=software%20engineer&per_page=2"
```

```json
{
  "count": 139,
  "per_page": 2,
  "current_page": 1,
  "total_pages": 70,
  "next": "http://localhost:8000/jobs/search?companies=spotify%2Cpalantir&query=software+engineer&per_page=2&page=2",
  "jobs": [
    {
      "id": "29630180-0f10-4826-801f-12e226d3c7f1",
      "title": "Forward Deployed Software Engineer - US Government",
      "link": "https://jobs.lever.co/palantir/29630180-0f10-4826-801f-12e226d3c7f1",
      "company": { "slug": "palantir", "name": "Palantir Technologies", "link": "https://jobs.lever.co/palantir" },
      "team": "Delta",
      "location": "Laurel, MD",
      "workplace_type": "on_site",
      "country": "US",
      "posted_at": "2026-10-13T16:40:52Z"
    }
  ]
}
```

All 8 endpoints are now live at `http://localhost:8000`.

Searching every company at once? Give it ~6 minutes after start-up — it reads all 1,500+ companies into memory in the background.

## 📚 Endpoints

8 endpoints cover everything you need.

| Endpoint | Path | Returns |
|---|---|---|
| Search Jobs | `/jobs/search` | Live jobs across 1,500+ companies, filtered your way |
| Job Details | `/jobs/details` | One full posting: description, requirements, salary, company logo |
| New Jobs | `/jobs/new` | Jobs posted in the last 24h, 7 days or since any date |
| Company Jobs | `/companies/jobs` | Every open job at one company, with filters |
| Company Details | `/companies/details` | Hiring profile: open roles, hiring pace, jobs by team and location |
| Job Application Form | `/jobs/application-form` | Every question an application asks, custom questions included |
| Find Company Board | `/companies/resolve` | A company's Lever board from its name or website |
| Search Companies | `/companies/search` | 1,500+ companies hiring on Lever, by country and size |

## 🔍 Exploring Parameters

The same API is hosted on Omkar Cloud, and its playground is the easiest place to try parameters and see raw responses. Once a request looks right, run it locally for **unlimited free** data.

1. [Try the endpoints in the playground](https://www.omkar.cloud/tools/lever-scraper/playground?utm_source=github&utm_medium=readme&utm_campaign=lever-scraper&utm_content=exploring-parameters). Every parameter is pre-filled, so you see real data in one click. No sign-up needed.
2. [Sign up free](https://www.omkar.cloud/auth/sign-up?redirect=/tools/lever-scraper/playground&utm_source=github&utm_medium=readme&utm_campaign=lever-scraper&utm_content=exploring-parameters-sign-up) for 1,000 calls every month, no credit card.
3. Open the **Code** tab, copy the code, replace `https://lever-scraper.omkar.cloud` with `http://localhost:8000` and drop the `API-Key` header. It now runs against your local API.

```python
import requests

# copied from the playground, host swapped for the local API
response = requests.get(
    "http://localhost:8000/jobs/search",
    params={"query": "software engineer", "workplace_type": "remote"},
)
print(response.json())
```

## 💬 Have Questions? We Have Answers.

You're a developer — we know how hard completing a project can be. So we offer full support: just message us and we'll reply ✅ with a solution within 1 working day.

[![Message Us on WhatsApp about Lever Scraper](https://raw.githubusercontent.com/omkarcloud/assets/master/images/whatsapp-us.png)](https://www.omkar.cloud/l/lever-scraper-github-whatsapp)

[![Ask Us by Email about Lever Scraper](https://raw.githubusercontent.com/omkarcloud/assets/master/images/ask-on-email.png)](mailto:happy.to.help@omkar.cloud?subject=Help%20with%20Lever%20Scraper%20API&body=I%20need%20help%20using%20the%20Lever%20Scraper%20API.)

## ⚡ Popular Scrapers by Omkar Cloud

- [**Google Maps Scraper (3,100+ GitHub Stars)**](https://github.com/omkarcloud/google-maps-scraper) — type "dentists in New York", get every business as a ready-to-call lead list: phones, emails, websites & reviews. Up to 100K free leads/month.
- [**Y Combinator Scraper**](https://github.com/omkarcloud/y-combinator-scraper) — 6,300+ YC startups & 13,900+ founders: LinkedIn, batches, open jobs & launches
- [**G2 Scraper**](https://www.omkar.cloud/tools/g2-scraper) — G2 product details, ratings & AI-found contacts
- [**Website Email Contact Scraper**](https://www.omkar.cloud/tools/website-email-contact-scraper) — emails, phones & socials from any website
- [**AliExpress Scraper**](https://www.omkar.cloud/tools/aliexpress-scraper-api) — live product details, SKU variants, stock & shipping
- [**Booking Scraper**](https://www.omkar.cloud/tools/booking-scraper) — Booking.com hotels: prices, ratings, rooms & amenities
- [**Etsy Scraper**](https://www.omkar.cloud/tools/etsy-scraper) — Etsy products: prices, discounts, shops & variations

## ⭐ Love It? [Star It ⭐!](https://github.com/omkarcloud/lever-scraper)

Star the repo ⭐ and become my star hero!

It's just 1 click, but it means the world to me.

[![Star us on GitHub](https://raw.githubusercontent.com/omkarcloud/google-maps-scraper/master/screenshots/star-us.png)](https://github.com/omkarcloud/lever-scraper)
