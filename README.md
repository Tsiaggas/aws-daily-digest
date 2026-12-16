# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-16 16:00 UTC_

- [AWS HealthOmics private workflows now support Requester Pays for Amazon S3 buckets](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-s3-requester-pays/)
- [AWS Private CA now supports synchronous issuance and higher request rates](https://aws.amazon.com/about-aws/whats-new/2026/12/private-ca-synchronous-issuance/)
- [Amazon Connect Customer now provides APIs to manage agent time-off requests and balances](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-customer-time-off-api/)
- [Amazon Connect Customer now provides an event stream for agent time-off events](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-customer-time-off-event-stream/)
- [Amazon Connect Customer now supports automated evaluations in two new AWS Regions](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-customer-automated-evaluations-new-aws-regions/)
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
