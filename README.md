# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-17 11:43 UTC_

- [AWS Identity and Access Management launches Cross Organization Delegation and Access](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/)
- [Amazon Aurora DSQL now supports savepoints](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/)
- [Amazon FSx for OpenZFS now supports up to 16x more volumes per file system and up to 20x more user and group quotas per volume](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-fsx-openzfs-higher-volumes-and-user-group-quotas/)
- [Amazon WorkSpaces Applications introduces WorkSpaces network optimization](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-workspaces-applications-network-optimization/)
- [Amazon EC2 M8a instances now available in the Europe (Stockholm) Region](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-m8a-europe-stockholm/)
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
