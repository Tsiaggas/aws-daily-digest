# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-18 11:23 UTC_

- [Apache Iceberg materialized views now build entire data lake pipelines in SQL and run queries up to 9x faster](https://aws.amazon.com/about-aws/whats-new/2026/12/iceberg-materialized-views-for-data-pipelines/)
- [AWS CloudFormation introduces stack alias to simplify stack renaming](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudformation-stack-aliases/)
- [Amazon Connect expands Answering Machine Detection to all outbound calls](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-answering-machine-detection/)
- [Amazon Connect Customer now provides visibility into AI agent traces and flow logs for self-service chat](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-customer-visibility-ai-agents-self-service-chat-traces-flow-logs/)
- [Amazon MWAA Provisioned environments now available in AWS GovCloud (US)](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-mwaa-provisioned-aws-govcloud/)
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
