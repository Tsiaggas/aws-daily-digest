# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-09 19:00 UTC_

- [Amazon RDS for Oracle now supports October 2026 Release Update and Supplemental Patch Bundle](https://aws.amazon.com/about-aws/whats-new/2026/12/rds-oracle-oct-2026-ru-spb/)
- [Account Resolution Center is now available in AWS Support](https://aws.amazon.com/about-aws/whats-new/2026/12/account-resolution-center/)
- [Amazon S3 Tables now support up to 100,000 tables per table bucket](https://aws.amazon.com/about-aws/whats-new/2026/12/s3-tables-100k-per-bucket/)
- [Amazon Aurora DSQL previews always-online upgrade to MVR 2026.1](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-major-version-upgrades-preview/)
- [Amazon ECS now provides Quick Search in the AWS Management Console](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ecs-console-quick-search/)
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
