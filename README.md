[Broken Link Finder](https://apify.com/pillowy_travel/broken-link-finder?fpr=data)

```
# Broken Link Finder

This actor crawls a website and identifies **broken or unreachable internal and external links**.

It helps improve SEO, user experience, and website reliability.

## What this actor does

- Crawls pages starting from a base URL
- Extracts links from each page
- Checks HTTP status codes
- Reports broken links (4xx / 5xx)
- Limits crawl depth for safety

## Use cases

- SEO audits
- Website maintenance
- Content quality checks
- Pre-production testing

## Input

```json
{
  "startUrl": "https://example.com",
  "maxPages": 50
}
```