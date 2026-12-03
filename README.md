# ☁️ AWS Daily Digest

Automated pipeline that tracks the [AWS "What's New"](https://aws.amazon.com/new/) feed and commits a daily Markdown digest — fully hands-off via **GitHub Actions cron**.

## Latest announcements

<!-- LATEST:START -->
_Last update: 2026-12-03 05:06 UTC_

- [AWS Ops Agent code change risk analysis is now generally available](https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/)
- [Announcing database branching for Amazon Aurora PostgreSQL (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [Simplify your network operations with AWS Ops Agent for networking, now available in preview](https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-AWS-ops-agent-for-networking-preview/)
- [AWS Ops Agent for FinOps (Preview. Formerly known as AWS FinOps Agent) now works across your AWS Organization](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/)
- [AWS Ops Agent integrates with Well-Architected optimization](https://aws.amazon.com/about-aws/whats-new/2026/12/well-architected-optimization/)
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
