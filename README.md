# Awesome-Corporate-Card-Spend-Management

## Top Corporate Card & Spend Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Corporate Cards, Expense Automation & Self-Hosted Spend Control Gateways*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Corporate Card & Spend Management**. These tools help organizations issue cards, control employee spending, automate expense reporting, and reconcile transactions—covering everything from all-in-one commercial platforms with free tiers to open-source gateways that enforce spending caps and human approvals for AI agents.

**Examples** include Ramp, Brex, Stripe Corporate Card, Navan, Spendesk, and Quarter (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted spend control, open-source expense claim systems, and community-driven financial guardrails—ideal for teams seeking data sovereignty, avoiding per-user SaaS fees, and maintaining full control over approval logic and financial data. The open-source landscape is genuinely functional but bifurcated: **expense-claims-for-claude-code** provides a complete expense claims database and agent commands with no per-seat fees , **Quarter** enforces spending caps and human approvals for AI agents with a tamper-evident ledger , and **SpendSync** pipes corporate card transactions into double-entry ledger entries with ERP sync .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Ramp](https://ramp.com/)**  
  **The most aggressive free tier in corporate spend management.** **Free: $0/user/month** with unlimited cards, expense policy enforcement, auto-receipt collection, QuickBooks/Xero integrations, and a 2% cash-back checking account . **Plus: $15/user/month** (or 20% off annual) adds AI-driven expense reviews, auto-lock cards on compliance failures, NetSuite/Sage Intacct integrations, multi-entity support, and batch payments . **Enterprise: custom** for global multi-entity organizations with local currency cards in 30+ countries . **30-day free trial** for Plus . Best for teams wanting a full-featured spend platform at zero base cost, with AI automation available as they scale.

- **[Brex](https://www.brex.com/)**  
  **AI-powered spend platform with a free Essentials tier.** **Essentials: $0/user/month** with global card acceptance, 1 local card program, up to two entities, AI-powered custom rules, travel booking, bill pay, and API access . **Premium: $12/user/month** adds multiple expense policies, dynamic approval chains, AI compliance audit detection, multi-entity (US & International), live budgets, and ERP/HRIS integrations . **Enterprise: custom** for unlimited entities and local currency cards in 50+ countries . **30-day free trial** for Premium (one per lifetime) . Best for companies wanting a free entry point with robust AI controls available on a low-cost paid tier.

- **[Stripe Corporate Card](https://stripe.com/issuing)**  
  **Free corporate card exclusively for Stripe customers.** **No annual fees, no setup fees, no foreign transaction fees, no late fees** . **Unlimited 1.5% cash back** on all purchases, redeemable as statement credits . **Zero cost for employee and virtual cards** via Stripe Issuing . Customizable spending limits per employee, merchant category controls, real-time transaction visibility . Integrates with Expensify and Xero for automatic expense sync . **Charge card only**—must pay balance in full each month; Stripe auto-debits your bank account . Best for existing Stripe customers wanting a free corporate card with simple rewards and tight integration into their payment stack.

- **[Navan](https://navan.com/)**  
  **All-in-one travel and expense platform.** Combines corporate cards with travel booking, expense automation, and spend management. Positioned for companies wanting to consolidate travel and expense under a single platform with AI-powered policy enforcement.

- **[Spendesk](https://www.spendesk.com/)**  
  **European spend management platform with corporate cards.** Combines smart corporate cards, expense management, invoice processing, and approval workflows. **No active user fees**—pricing based on platform fee + transaction fees; help-center example shows **€299/month with 100 transactions** (not a standard rate) . Positioned for European companies wanting an integrated spend stack.

## Open-Source GitHub Projects

- **[expense-claims-for-claude-code](https://github.com/Enterprise-DNA-OS/expense-claims-for-claude-code)**  
  **The most complete open-source expense claims system with zero per-seat fees.** **Free and open source**, works with Claude Code, Codex, OpenCode, or Cursor . **No web front end**—you open the folder in your agent and ask questions in plain language; it runs the right query against your own records . **Covers the full expense lifecycle**: claims and their lines, receipts and declarations, company card matching, duplicate checks, and the reimbursement batch file for your accounting system . **Record checks** include the Australian tax invoice rule and New Zealand taxable supply information rules for GST credits . **Commands**: `/claim`, `/people`, `/categories`, `/spend`, `/gst`, `/duplicates`, `/customise` . **No seats, no tiers, no add-ons, no lock-in**—export your data anytime . **Runs on embedded Postgres (PGlite) or your own Postgres/Supabase** . **Best for teams wanting a complete expense claims backend** they control, with agent-driven interaction replacing a traditional UI.

- **[Quarter](https://github.com/quarterso/quarter)**  
  **The most security-focused open-source spend control gateway for AI agents.** **Pre-release**, self-hosted . **Works in five steps**: holds the worst-case cost of a call, checks it against caps, forwards the call with the agent's own vendor key (never stored), records real cost per agent/task/customer, and gives finance a dashboard, approvals, and a month-end journal . **Spending caps** with configurable limits (default $100/month total); **human approvals** for calls that exceed caps or match payee rules . **Tamper-evident ledger** for auditability . **Shadow mode** lets you test rules without blocking—`would_hold` rows log what would have been stopped . **Runs on your machine** with a mock vendor demo that costs nothing; Docker image available . **Critical caveat**: without agent keys, the gateway refuses to listen beyond localhost . **Best for teams deploying AI agents** that need spending guardrails and audit trails before letting agents transact autonomously.

- **[SpendSync](https://github.com/topics/dlq?l=typescript&o=desc&s=stars)**  
  **The most production-oriented open-source pipeline for corporate card → ledger → ERP sync.** **TypeScript**, receives **real-time corporate card transaction webhooks**, creates **auditable double-entry journal entries** in a local PostgreSQL ledger, and **asynchronously syncs to Odoo 17 ERP** via BullMQ job queues . **Built-in retry logic and dead letter queue (DLQ) alerting** for failed syncs . **Best as a reference architecture** for teams building custom spend reconciliation pipelines—it handles the hard part of reliable, idempotent financial data movement .

- **[AwoExpense](https://wordpress.org/plugins/awoexpense/)**  
  **Self-contained corporate expense and invoice management for WordPress.** **100% local**—runs entirely inside your WordPress site with **zero automatic external HTTP requests** by default . **Employee expense receipts, supplier purchase invoices, multi-rate VAT calculations, 4-stage manager approvals, bilingual A4 reporting in 10 languages, numbered receipt photo appendix printing, CSV export, and JSON backup/restore** . **All features unlocked locally with zero artificial limits** . **Privacy**: all records and company settings stored in your own `wp_options` table; no data transmitted externally without explicit admin action . **Best for organizations already on WordPress** wanting a no-cost, no-cloud expense management workspace.

### Additional Strong Open-Source Options

- **Receipt Wrangler** — **Self-hosted receipt tracker with AI-assisted tagging** via Ollama, OpenAI, or Gemini . **Docker deployment** on a NAS or home server; **no data sent to someone else's cloud** . **Best for individuals and small teams** wanting to own their receipt archive with searchable metadata—not a full corporate card platform, but a practical receipt layer .
- **12Bucks** — **Django-based finance app for freelancers and small businesses** with income/expense tracking, receipt uploads, and PDF export . **MIT licensed** . **Best for solo operators** needing basic expense tracking without corporate card features .
- **Wallos** — **Open-source, self-hostable personal subscription tracker** with **9k+ GitHub stars** . Visualizes recurring expenses and manages budget . **Best for tracking SaaS subscriptions** rather than employee spending .

**Frameworks for building custom systems**: Choose **expense-claims-for-claude-code** for a complete agent-driven expense claims backend with GST/tax rules , **Quarter** for AI agent spending guardrails with human approvals , and **SpendSync** as a reference for reliable card-to-ERP reconciliation pipelines .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Corporate card and spend management platforms handle payment credentials, employee PII, and financial transactions; enforce PCI DSS compliance, least-privilege card controls, and **never store raw card numbers**—Quarter explicitly refuses to store agent vendor keys .
- **The corporate card itself cannot be open-sourced.** Issuing cards requires banking partnerships and regulatory compliance—Stripe Issuing, Brex, and Ramp provide the rails. **Open-source projects handle the layers around the card**: expense claims (expense-claims-for-claude-code ), spending guardrails for AI agents (Quarter ), and card-to-ERP reconciliation (SpendSync ). **Pricing varies significantly**: Ramp Free is genuinely $0/user with unlimited cards and a 2% cash-back account , Brex Essentials is $0 with a 30-day Premium trial , and Stripe Corporate Card is free with 1.5% cash back but requires a Stripe account . **Quarter is pre-release**—validate stability before relying on it for production spending controls . **Validate whether you need a managed card platform (Ramp, Brex, Stripe) or open-source expense/spend layers (expense-claims, Quarter, SpendSync)** before committing.

---

**Made for finance teams, operations leaders, and developers building spend control infrastructure.**  
Let's make corporate card and spend management more open, auditable, and agent-safe.
