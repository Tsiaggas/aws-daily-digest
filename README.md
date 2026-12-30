# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-30 12:53 UTC_

- [Amazon EC2 supports Organizations and OUs in Allowed AMIs](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-allowed-ami-org/)
- [Amazon Connect Customer now lets you disable after contact work for individual agents](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-disable-acw/)
- [Amazon RDS Blue/Green Deployments now support changing database encryption with minimal downtime](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-blue-green-encryption-changes/)
- [AWS IoT Core now supports P-384 server certificates for custom domains](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iot-core-p384-custom-domain/)
- [AWS Quick brings Flows automation, research, upgraded agents, and a new web experience to AWS GovCloud (US-West)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-flows-govcloud-west/)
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
