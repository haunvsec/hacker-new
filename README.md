# Vulnerability and patch news corpus

This repository stores news articles from established security publications for downstream AI analysis. It is not an authoritative vulnerability/advisory database: use linked vendor advisories and CVE records as primary evidence.

## Scope and sources

The crawler keeps only articles whose title or feed summary mentions a vulnerability/exploit/CVE or a security patch/update. General breach, malware, policy, and product news without vulnerability or patch signals is excluded.

| Source | Feed |
|---|---|
| The Hacker News | https://thehackernews.com/feeds/posts/default |
| BleepingComputer | https://www.bleepingcomputer.com/feed/ |

## File layout

- `news-YYYY-MM.jsonl`: one JSON object per line, grouped by publication month; stable IDs deduplicate by `(source, url)`.
- `metadata.json`: crawl timestamp, record count, feed registry, and per-source crawl failures.
- `schema/article.schema.json`: machine-readable record contract.

Article summaries are copied from RSS descriptions/content and truncated to 12,000 characters. The crawler does not create CVEs, severity, CVSS, affected-product assertions, or patch status beyond the literal signal that a patch was reported. Empty extraction fields remain empty.

## Record fields

`id`, `source`, `source_name`, `title`, `url`, `published_at`, `collected_at`, `first_seen_at`, `content_summary`, `topics` (`vulnerability`, `patch`), `cves`, `products`, `patch_status` (`reported` / `not_reported`), `categories`, `source_feed`, and `schema_version`.

## Run

From the parent crawler repository:

```sh
python3 src/crawl_security_news.py --output-dir hacker-new
```

The job uses public news pages and needs Python `requests`. Commit and push the generated JSONL and metadata from this repository after reviewing crawl failures.

CISA KEV is maintained separately in the [CISA repository](https://github.com/CISAGov/kev-data).
