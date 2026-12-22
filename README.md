# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-22 12:44 UTC_

- [Amazon VPC now supports custom rule limits for individual security groups](https://aws.amazon.com/about-aws/whats-new/2026/12/custom-rule-limits/)
- [AWS Deadline Cloud now includes idle worker costs in usage explorer and budget manager](https://aws.amazon.com/about-aws/whats-new/2026/12/deadline-cloud-idle-worker-costs/)
- [Claude Sonnet 5.6 and Claude Opus 5.6 are now available on Amazon Bedrock in AWS GovCloud (US)](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-sonnet-opus-5-6-govcloud/)
- [Amazon Connect Customer adds 50 new voices for agentic self-service](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-customer-50-new-voices/)
- [Amazon Connect Customer Profiles now supports Amazon Connect Customer Global Resiliency](https://aws.amazon.com/about-aws/whats-new/2026/12/connect-profiles-global-resiliency/)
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
