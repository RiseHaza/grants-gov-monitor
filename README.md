[Grants Gov Monitor](https://apify.com/data_drifter/grants-gov-monitor?fpr=data)

Search and monitor **all federal grant opportunities** from the official Grants.gov REST API. Returns rich, structured data perfect for grant writers, small businesses, research institutions, consultants, and government contractors.

## What data do you get?

For each grant opportunity:

- **Funding details**: Award ceiling, floor, estimated total funding, number of awards
- **Deadlines**: Open date, close date, post date
- **Eligibility**: Eligible applicant types, detailed eligibility requirements
- **Agency info**: Funding agency, top-level department, agency code
- **Description**: Full synopsis (HTML stripped to clean text)
- **Contact**: Agency contact name, email, phone
- **Categories**: Funding activity categories (Health, Science & Tech, Education, etc.)
- **CFDA numbers**: Catalog of Federal Domestic Assistance references
- **Direct link**: URL to the full opportunity on Grants.gov

## Use cases

- **Grant writers**: Monitor new opportunities by keyword or agency. Get alerts on AI, renewable energy, cybersecurity, or any topic.
- **Small businesses**: Find SBIR/STTR opportunities and other small business grants.
- **Universities & research labs**: Track NSF, NIH, DOE funding by category.
- **Government contractors**: Monitor forecasted opportunities before they open.
- **Consultants**: Build client-facing grant dashboards with real-time data.
- **Data analysts**: Aggregate federal funding trends by agency, category, or award size.

## Input parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `keywords` | string | Search terms (e.g., "artificial intelligence", "renewable energy") |
| `agency` | string | Filter by agency code (e.g., "NSF", "NIH", "DOE", "DOD") |
| `category` | string | Funding category code: ST (Science/Tech), HL (Health), ED (Education), etc. |
| `eligibility` | string | Applicant type filter |
| `status` | string | "posted", "forecasted", "closed", "archived" (combine with pipe: "posted|forecasted") |
| `maxResults` | integer | Number of results (1-500, default 50) |
| `sortBy` | string | Sort: "openDate|desc", "closeDate|asc", "title|asc" |

## Example output

```
{
    "opportunityId": "361724",
    "opportunityNumber": "RFA-FD-26-007",
    "title": "Pathways for Regulatory Innovation and Strategic Modernization (PRISM)",
    "agency": "Food and Drug Administration",
    "agencyCode": "HHS-FDA",
    "topAgency": "Department of Health and Human Services",
    "awardCeiling": 1300000,
    "awardFloor": 0,
    "estimatedFunding": 1300000,
    "numberOfAwards": "1",
    "closeDate": "04/30/2026",
    "openDate": "03/31/2026",
    "status": "posted",
    "categories": ["Agriculture", "Health"],
    "eligibleApplicants": ["Nonprofits having a 501(c)(3) status"],
    "synopsis": "The PRISM cooperative agreement is intended to advance public health...",
    "contactEmail": "patrick.johnson@fda.hhs.gov",
    "url": "https://www.grants.gov/search-results-detail/361724"
}
```

## Data source

Uses the official [Grants.gov REST API](https://www.grants.gov/api) (search2 + fetchOpportunity endpoints). No proxy required. Public government data — no legal restrictions on use.

## Cost efficiency

- No proxy costs (direct API access)
- Rate-limited to respect Grants.gov's 60 requests/minute limit
- Each run fetches both search results AND full details for every opportunity

## Other Data APIs by Data_drifter

| Actor | What it does |
| --- | --- |
| [Federal Grant Monitor](https://apify.com/data_drifter/grants-gov-monitor) | Search all federal grant opportunities from Grants.gov |
| [DeFi Token Scanner](https://apify.com/data_drifter/defi-token-scanner) | Real-time DeFi token prices, volume, liquidity across all chains |
| [Federal Spending Tracker](https://apify.com/data_drifter/federal-spending-tracker) | Track US government contract awards by keyword, agency, contractor |
| [FDA Drug Approvals](https://apify.com/data_drifter/fda-drug-approvals) | Search FDA drug approval data, sponsors, dates, active ingredients |
| [SEC EDGAR Filings](https://apify.com/data_drifter/sec-edgar-filings) | Search SEC 10-K, 10-Q, 8-K filings by keyword or company |
| [Crypto Whale Tracker](https://apify.com/data_drifter/crypto-whale-tracker) | Track large crypto transactions across 11+ blockchains |
| [US Patent Search](https://apify.com/data_drifter/us-patent-search) | Search US patents by keyword, inventor, assignee |