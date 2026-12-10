# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-10 20:56 UTC_

- [Route 53 Resolver endpoints is now  available on Second Generation Outpost](https://aws.amazon.com/about-aws/whats-new/2026/12/route-53-resolver-outpost-gen-2/)
- [AWS Marketplace now supports Tax collection and self-service tax management for sellers in Colombia](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-marketplace-colombia-tax-collection/)
- [You can now talk with AWS Quick (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-talk-preview/)
- [Amazon Redshift simplifies federated permissions setup across multiple warehouses](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-federated-permissions-multi-warehouse)
- [AWS Transform now validates modernized .NET applications (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/atx-dotnet-validation)
<!-- LATEST:END -->

## How it works

```
GitHub Actions (daily cron, 05:00 UTC)
        │
        ▼
fetch_digest.py ──► AWS What's New RSS feed
        │
        ▼
digests/YYYY/MM/YYYY-MM-DD.md  +  README "Latest" section
        │
        ▼
auto commit & push
```

- **Python + feedparser** for RSS parsing with graceful failure handling
- **GitHub Actions** scheduled workflow, `workflow_dispatch` for manual runs
- Digests archived by year/month for easy browsing

## Why

I work with AWS daily (migrations, EC2, IAM) and I'm preparing for the **Solutions Architect Associate** cert — this keeps me on top of new AWS releases and doubles as a small, honest automation project.

<!-- docs: add maintenance note 2026-10-09 -->

<!-- docs: update maintenance note 2026-10-09 -->
