# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-24 12:31 UTC_

- [Amazon ECS Service Connect now supports FIPS mode for service-to-service communication](https://aws.amazon.com/about-aws/whats-new/2026/12/ecs-service-connect-fipsmode/)
- [Upgrade Bring Your Own License (BYOL) WorkSpaces in place](https://aws.amazon.com/about-aws/whats-new/2026/12/upgrade-windows-11-byol-workspaces/)
- [New AWS experience now places builders in four additional AWS Regions](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-experience-four-new-regions/)
- [Amazon Aurora now supports PostgreSQL 18.7, 17.12, 16.16, 15.20, and 14.25](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-postgresql-18-7-17-12-16-16-15-20-14-25/)
- [Amazon EC2 M9g instances are now available in additional regions](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-m9g-instances-additional-regions/)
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
