# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-23 12:22 UTC_

- [AWS Account Management now supports self-service account reopening](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-account-management-self-service-reopening/)
- [Amazon S3 Tables now support writing rows directly into Apache Iceberg tables in 9 additional AWS Regions](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-tables-direct-streaming-ingestion-additional-regions/)
- [Amazon Cognito now supports shared managed login branding](https://aws.amazon.com/about-aws/whats-new/2026/12/cognito-shared-branding/)
- [Amazon S3 Files is now available in the AWS European Sovereign Cloud](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-files-european-sovereign-cloud/)
- [Amazon RDS for PostgreSQL announces Extended Support minor versions 13.23-rds.20261112 ,12.22-rds.20261113, and 11.22-rds.20261202](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-postgresql-extended-support/)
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
