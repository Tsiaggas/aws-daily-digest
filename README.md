# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-11 22:00 UTC_

- [Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/)
- [Amazon RDS for SQL Server and Oracle now support cross-Region automated backups on additional storage volumes](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-additional-storage-volumes-cross-region-automated-backup/)
- [Amazon S3 Vectors now supports server access logging](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/)
- [AWS Network Load Balancer now supports QUIC Connection ID Encryption](https://aws.amazon.com/about-aws/whats-new/2026/12/nlb-supports-quic-cid-encryption/)
- [AWS Sign-In now supports interface VPC endpoints in AWS GovCloud (US) Regions](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-sign-in-vpc-govcloud-us/)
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
