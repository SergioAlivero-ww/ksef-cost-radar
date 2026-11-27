# KSeF Cost Radar

**A weekly cost report for small businesses, built automatically from purchase invoices in KSeF, Poland's national e-invoicing system.**

Every Monday at 8:00 the owner gets one email: how much the business spent last week, how that compares with a typical week, and what stands out and why. No new app, no login, no spreadsheets.

![KSeF Cost Radar](cover.jpg)

> All screenshots use test data. 🇵🇱 [Wersja po polsku](README.pl.md)

---

## The problem

The owner of a small hospitality business tracked costs by hand in a notebook. It took about an hour a day, and overspending only showed up after the month had ended.

Since 2026 most purchase invoices in Poland go through KSeF, with every line item in structured XML. The data already exists. Nobody has time to read it.

## What it does

Every Monday at 5:00 the workflow:

1. **Logs in to the KSeF API** and downloads all purchase invoices that reached KSeF last week (Monday to Sunday, Polish time).
2. **Reads the XML** (FA(3) schema) and turns every invoice into line items. It handles correction invoices, foreign currencies and gross-price invoices, so every item ends up as a net amount in PLN.
3. **Assigns a category** to each item (food, cleaning supplies, laundry, fixed costs, other). Known items come from memory. Only new items go to an AI model.
4. **Calculates the week** in plain code: totals per category, comparison with a typical week (median of the last 4 weeks) and alerts that explain *why*: which item, which supplier, how much more.
5. **Sends the report to us for approval.** At 8:00 it goes to the client as an email, a short Telegram message and a link to a web page with the full report. If nobody clicks, it goes out on its own.

On the web page the client can mark any invoice as "don't count" (for example a private purchase). Totals, comparisons and alerts recalculate instantly, also for past weeks.

![Demo](demo.gif)

## Screenshots

| Weekly email | Alerts with reasons |
| --- | --- |
| ![Email report](email-report.jpg) | ![Alerts](alerts.jpg) |

| Categories and line items | Invoices with "don't count" |
| --- | --- |
| ![Categories](categories-and-items.jpg) | ![Invoices](invoices-exclude.jpg) |

## Architecture

```mermaid
flowchart TD
    A[Schedule<br/>Mon 5:00] --> B[KSeF login<br/>RSA-OAEP token]
    B --> C[Last week's<br/>invoices]
    C --> D[Skip invoices<br/>already processed]
    D --> E[XML FA3<br/>to line items]
    E --> F{Category<br/>in memory?}
    F -- yes --> H[Calculate week<br/>plain code]
    F -- no --> G[AI: item name only<br/>closed list + validation]
    G --> H
    H --> I[Report to us<br/>approve / hold]
    I -- approved or<br/>no click by 8:00 --> J[Client at 8:00<br/>email + Telegram]
    I -- hold --> K[Nothing sent<br/>alert to us]
    J --> L[Save the week<br/>Google Sheets]

    P[Web page<br/>static HTML] <-->|POST /radar<br/>token + CORS| Q[n8n API workflow]
    Q <--> L

    X[Error workflow] -.->|any failure| Y[Telegram + email<br/>to the team]
```

Three n8n workflows:

| Workflow | Nodes | What it does |
| --- | --- | --- |
| Radar | 79 | KSeF, parsing, categories, weekly calculation, approval gate, sending, saving |
| Page API | 21 | One webhook for the web page: read 8 weeks of data, exclude or restore an invoice |
| Alerts | 4 | Error workflow: any failed node sends the step, error and time to the team |

## Engineering decisions

**AI does one job only.** The model assigns a category to new line items. It never calculates, never writes report text and never sees amounts. Memory comes first, so the model only sees each new item once. Its answers are checked against a closed list, and anything outside the list becomes "other". If the AI call fails three times, the report still goes out on time and memory stays clean.

**Privacy by design.** The model gets a number and an item name, for example `{"id": 1, "nazwa": "Jaja L 30 szt."}`. No tax IDs, no supplier names, no amounts. The KSeF token is read-only and the client can revoke it at any time. The Telegram message contains totals only, without product or supplier names.

**A human checks every report, without becoming a bottleneck.** The report reaches us at 5:00 with two buttons: "send at 8:00" or "hold". No decision by 8:00 means the report goes out automatically and we get a notice. The client never waits for us.

**Safe to run twice.** Invoices are de-duplicated by their KSeF number. A week that was already sent is recognised and nothing goes out again. The week is saved only after the email is sent, so an interrupted run leaves no half-written data.

**Same numbers everywhere.** The Monday email and the web page use the same calculation and the same thresholds. Without exclusions the results match to the grosz (verified on five test weeks).

**Fails loudly.** An empty week, a second empty week in a row, KSeF not responding, the AI failing, Telegram not delivering, a report sent without approval: each case has its own handling and its own message to the team.

**Respects API limits.** KSeF allows 16 invoice downloads per minute and 64 per hour, so downloads run one every 5 seconds with retries. A backfill mode loads past weeks for a new client without sending anything.

## Tested cases

Correction invoices (a "before" row counted as negative, so the sum is the difference), an invoice in EUR, gross-price invoices, weeks with no invoices, KSeF outage, AI outage and invalid AI answers, running the workflow twice, approval with no click, "hold", a Telegram failure, and the web page on Safari, Chrome, Android and iPhone.

## Tech stack

- **n8n Cloud**: three workflows, 20 Code nodes in JavaScript
- **KSeF API v2** (Polish Ministry of Finance): token login with RSA-OAEP, invoice queries, XML download
- **OpenAI API**: classification only
- **Google Sheets**: storage (line items, category memory, weekly totals, excluded invoices)
- **Gmail** (report, approval gate with buttons) and **Telegram Bot API**
- **Web page**: one static HTML/CSS/JS file, n8n webhooks as the API, access token in the URL fragment, CORS limited to the page, `noindex`

## How it was built

- Started with a customer interview (The Mom Test), not with technology. The pain came first: one hour a day with a notebook and no warning before the month went over budget.
- Customer interview and problem discovery in September 2026, then about five weeks of building in October and November, around two hours a day next to a full-time job with night shifts.
- Every decision went through a written technical report (five versions) reviewed by my business partner.

## Want to see more?

KSeF Cost Radar is a commercial product of AmberLabs, so the workflows and code are not public. If you'd like the full technical case study or a live walkthrough of the system, get in touch.

## About

Built by **Serhii Likhachov**, technical co-founder of AmberLabs (Gdańsk), a two-person studio helping small businesses solve real problems with modern technology, including AI.

- LinkedIn: [linkedin.com/in/serhiilikhachov](https://www.linkedin.com/in/serhiilikhachov/)
- Portfolio: [serhii-likhachov-portfolio.netlify.app](https://serhii-likhachov-portfolio.netlify.app)
