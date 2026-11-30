# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-11-30 16:58 UTC_

- [AWS CloudFormation and CDK expand AWS-managed proactive controls for data protection and business continuity](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/)
- [AWS Quick now catches what changes in your work and follows up the way you would (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-proactive-capabilities/)
- [New features for AWS Quick include Kiro integration and a shared license](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-kiro-integration-shared-license/)
- [Find, buy, and pull premium container content on Amazon ECR Public](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ecr-public-premium-content)
- [AWS Glue Data Catalog now supports built-in lineage for data and AI assets](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-lineage/)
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
