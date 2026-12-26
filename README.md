# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-26 11:43 UTC_

- [Amazon EC2 M8a instances now available in the Europe (London) Region](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-m8a-europe-london/)
- [Amazon RDS now supports the latest Cumulative Update and GDR updates for Microsoft SQL Server](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-supports-latest-cumulative-update-gdr-microsoft-sql-server/)
- [Amazon ECS Service Connect now supports FIPS mode for service-to-service communication](https://aws.amazon.com/about-aws/whats-new/2026/12/ecs-service-connect-fipsmode/)
- [Upgrade Bring Your Own License (BYOL) WorkSpaces in place](https://aws.amazon.com/about-aws/whats-new/2026/12/upgrade-windows-11-byol-workspaces/)
- [New AWS experience now places builders in four additional AWS Regions](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-experience-four-new-regions/)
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
