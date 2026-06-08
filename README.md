# LinkedIn Customer Support Job Scraper Actor

An Apify Actor to scrape LinkedIn job postings specifically for Customer Support and Customer Service roles.

This actor uses [Crawlee](https://crawlee.dev/) and its `CheerioCrawler` to efficiently scrape guest job postings without requiring a login or browser automation (using standard HTTP requests).

## Features

- **Guest Access Scrape**: Scraping via guest LinkedIn job search APIs, meaning no accounts or sessions are needed.
- **Support-Specific Filtering**: Filters job titles to ensure results are highly relevant to Customer Support, Customer Service, and Customer Success roles.
- **Customizable Inputs**: Easy configuration for keywords, locations, search depth (limit), and date posted constraints.
- **Rate-Limit Safe**: Configured with random user-agents and navigation delays to minimize blocking.

## Input Parameters

The actor accepts the following inputs via the Apify UI or direct JSON payload:

- `keywords` (Array of Strings): Search keywords (e.g., `"Customer Support Specialist"`, `"Customer Service"`).
- `locations` (Array of Strings): Geographical search areas (e.g., `"Greater Toronto Area, Ontario, Canada"`).
- `maxItems` (Integer): Maximum number of job postings to scrape in total. Default is `40`.
- `postedWithin` (Select): Filter jobs by when they were posted:
  - `r86400`: Past 24 Hours (Default)
  - `r604800`: Past Week
  - `r2592000`: Past Month
  - `all`: Anytime

## Local Run

To run the actor locally:

1. Install dependencies:
   ```bash
   npm install
   ```

2. (Optional) Configure input parameters locally by creating a file at `storage/key_value_stores/default/INPUT.json`. For example:
   ```json
   {
     "keywords": ["Customer Support Specialist", "Customer Service"],
     "locations": ["Toronto, Ontario, Canada"],
     "maxItems": 10,
     "postedWithin": "r86400"
   }
   ```

3. Start the scraper:
   ```bash
   npm start
   ```

Outputs will be saved under the `storage/datasets/default/` directory in JSON format.
