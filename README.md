# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2027-01-01 13:42 UTC_

- [Amazon Connect Customer now supports proficiency levels from 0 to 10](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-proficiency-0-to-10/)
- [Kimi K3.2 Flash now available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/kimi-k3-2-flash-available-amazon-bedrock/)
- [Amazon EC2 supports Organizations and OUs in Allowed AMIs](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-allowed-ami-org/)
- [Amazon Connect Customer now lets you disable after contact work for individual agents](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-disable-acw/)
- [Amazon WorkSpaces now supports Identity and Access Management (IAM) roles for WorkSpaces Personal](https://aws.amazon.com/about-aws/whats-new/2026/12/workspaces-iam-roles-personal/)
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
