# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-21 13:03 UTC_

- [AWS Control Tower AFT 1.25.0 adds AWS European Sovereign Cloud and security controls](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-control-tower-aft/)
- [Amazon Aurora DSQL now supports three-active multi-Region cluster peering](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/)
- [Amazon Aurora DSQL now supports PostgreSQL triggers](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-triggers/)
- [Amazon EC2 G7 instances now available in AWS GovCloud (US-West) Region](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-g7-govcloud-west/)
- [Amazon EC2 G7 instances now available in additional Regions](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-g7-additional-regions/)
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
