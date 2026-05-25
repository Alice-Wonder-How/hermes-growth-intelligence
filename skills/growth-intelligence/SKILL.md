---
name: growth-intelligence
description: "Use when monitoring competitors, product launches, pricing, positioning, content, partnerships, funding, hiring, and market signals, then synthesizing them into concise growth, PMM, GTM, or founder briefings with source links, implications, and recommended actions."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [growth, competitive-intelligence, pmm, gtm, monitoring, digests, market-research]
    related_skills: [competitive-intelligence-monitoring, blogwatcher, xurl]
---

# Growth Intelligence

## Overview

Use this skill to monitor a company, competitor set, market category, or buyer segment and turn public signals into concise growth and product-marketing intelligence.

The workflow is simple:

1. Define the business question and audience.
2. Build a source map across competitors, category voices, customers, channels, and analysts.
3. Collect public updates from RSS, blogs, changelogs, docs, websites, newsletters, social posts, communities, GitHub releases, job posts, funding databases, and search results.
4. Classify updates into growth-relevant signal categories.
5. Synthesize findings into a recurring PMM/GTM digest with implications, recommended actions, and source links.
6. Optionally schedule collection and delivery through Hermes cron, Telegram, email, Slack, or a document workflow.

This skill is intended for public, ethical use. Rely only on public information, user-provided documents, or authenticated APIs the user is authorized to access. Do not scrape private systems, bypass paywalls, expose credentials, or include customer-private information in generated digests.

## When to Use

Use this skill when the user asks to:

- Monitor competitors or category updates.
- Build a recurring growth, GTM, PMM, or competitive-intelligence digest.
- Track product launches, positioning changes, pricing, packaging, landing pages, partnerships, customer stories, funding, hiring, or content strategy.
- Summarize what changed in a market over the last day, week, or month.
- Create an executive brief for marketing, sales, product, founders, investors, or customer-facing teams.
- Turn raw company updates into actionable implications: "why it matters," "who should care," and "what should we do next."
- Set up a Hermes cron job that sends a weekly market or competitor brief to Telegram/email/Slack.

Do not use this skill for:

- Private account surveillance.
- Credential harvesting or paywall bypassing.
- Non-public employee, customer, or user monitoring.
- Financial, legal, or investment advice without human review and appropriate disclaimers.

## Expected Inputs

Collect only the minimum needed for a useful first pass.

```yaml
company:
  name: "ExampleCo"
  website: "https://example.com"
  category: "B2B SaaS analytics"
  target_customers:
    - "RevOps teams"
    - "Growth leaders"
    - "Product marketers"

monitoring_goal: "Weekly PMM digest for launch, positioning, pricing, and customer-story changes"

competitors:
  - name: "Competitor A"
    website: "https://competitor-a.example"
    notes: "Direct competitor"
  - name: "Competitor B"
    website: "https://competitor-b.example"
    notes: "Adjacent category leader"

keywords:
  product: [launch, released, beta, integration, API, dashboard]
  pricing: [pricing, plan, package, free trial, enterprise]
  gtm: [partnership, customer story, case study, webinar, event]
  category: [analytics, attribution, lifecycle marketing]

cadence: weekly
lookback_days: 7
delivery:
  channel: telegram
  audience: "Growth and PMM team"
```

If the user does not provide all of this, infer a reasonable draft and label assumptions clearly.

## Source Strategy

Start with reliable, official, low-noise sources, then expand into richer or noisier channels.

### Official company sources

Prioritize:

- Homepage and positioning pages.
- Product pages.
- Pricing page.
- Blog, newsroom, changelog, and release notes.
- Documentation and API docs.
- Integrations and partner directories.
- Customer stories and case studies.
- Events, webinars, and press kits.
- Careers pages.

Useful paths to check:

```text
/blog
/news
/newsroom
/changelog
/release-notes
/docs
/developers
/pricing
/customers
/case-studies
/integrations
/partners
/careers
/events
/webinars
```

### Feeds and structured sources

Prefer RSS/Atom and structured endpoints when available:

- Blog RSS.
- Changelog RSS.
- Press RSS.
- YouTube channel RSS.
- Substack or Medium feeds.
- GitHub releases.
- Product Hunt launches.
- Cloud/app marketplace listings.

If no feed exists, fall back to webpage diffing or manual source checks.

### Social and community channels

Useful channels include X/Twitter, LinkedIn company pages, YouTube, Product Hunt, Reddit, Hacker News, public Discord/Slack/Telegram communities where the user has authorized access, and GitHub repositories.

Treat social posts as signals, not confirmed facts. Link to sources and avoid over-interpreting vague posts.

### Third-party validation sources

Use external sources to validate or contextualize official claims:

- Review sites and app stores.
- Funding announcements.
- Analyst notes.
- Job boards.
- Public customer quotes.
- Conference agendas.
- Partner directories.
- Cloud marketplaces.

## Signal Categories

Classify updates into practical growth and PMM categories.

### Product and roadmap

Look for feature launches, beta announcements, API changes, integrations, platform expansions, developer tooling, AI features, performance claims, security/compliance updates, and mobile/browser/desktop launches.

Ask:

- Does this change the product comparison?
- Does it close a gap or create a new wedge?
- Which buyer or user segment cares?

### Positioning and messaging

Look for homepage headline changes, new category language, ICP shifts, comparison pages, "for X team" pages, repeated launch phrasing, analyst amplification, and narrative shifts.

Ask:

- What claim are they trying to own?
- Are they moving upmarket, downmarket, or into an adjacent category?
- Does this create a differentiation opportunity?

### Pricing and packaging

Look for pricing tiers, free trial changes, usage-based pricing, seat-based pricing, enterprise plans, bundles, add-ons, discounts, calculators, and marketplace offers.

Ask:

- Is this a monetization change or acquisition tactic?
- Which customer segment benefits?
- Does sales need updated objection handling?

### GTM and distribution

Look for partnerships, reseller programs, marketplace listings, channel launches, communities, certifications, affiliate programs, events, webinars, and co-marketing.

Ask:

- Which channel are they investing in?
- Does this reveal a target segment?
- Should we respond with content, enablement, partnership outreach, or product messaging?

### Customer proof

Look for case studies, testimonials, logo wall changes, reviews, named enterprise accounts, vertical wins, migration stories, and ROI claims.

Ask:

- Which verticals are they winning?
- What use cases are customers citing?
- Are they using customers to enter a new segment?

### Content and demand generation

Look for content hubs, SEO landing pages, comparison pages, templates, tools, reports, benchmarks, podcasts, webinars, buyer guides, and thought-leadership campaigns.

Ask:

- What keyword or narrative territory are they trying to own?
- Is this aimed at awareness, evaluation, or conversion?
- Are there obvious gaps we can exploit?

### Hiring and organization

Look for jobs by function, executive hires, geography expansion, sales hiring, partner/channel hiring, solutions engineering, compliance, and developer relations roles.

Ask:

- What does the hiring pattern imply about strategy?
- Are they moving upmarket?
- Is this weak signal or confirmed by other sources?

## Signal Scoring

Use scoring to prioritize, not to pretend precision.

```yaml
source_quality:
  official_announcement: 3
  official_minor_update: 2
  credible_third_party: 2
  social_only: 1
  unverified_rumor: 0
strategic_relevance:
  directly_affects_positioning: 3
  affects_key_segment: 2
  category_context_only: 1
  unrelated: 0
novelty:
  new_major_signal: 3
  incremental_update: 2
  repeated_message: 1
  duplicate: 0
actionability:
  requires_response_this_week: 3
  useful_for_enablement: 2
  monitor_only: 1
  no_action: 0
```

Suggested interpretation:

- 9-12: high-signal. Include in executive summary.
- 6-8: medium-signal. Include in notable updates.
- 3-5: low-signal. Archive unless a pattern emerges.
- 0-2: ignore or deduplicate.

Always show why an item scored highly. Do not hide reasoning behind a number.

## Digest Format

Use a format a growth, PMM, product, or leadership audience can read quickly.

```markdown
# Growth Intelligence Brief — <Company or Category>

Generated: <timestamp>
Lookback: <date range>
Audience: <team or stakeholder>
Scope: <competitors/category/sources>

## Executive Summary

- <Most important market movement.>
- <Strongest competitor signal.>
- <Recommended response.>

## Top Signals

### 1. <Competitor or Source>: <Signal Title>

- Signal type: <product_launch | positioning_change | pricing_packaging | customer_story | partnership | hiring | content_campaign | funding | other>
- Score: <0-12>
- Source: <source name>
- URL: <link>
- Date observed: <date>
- What happened: <plain-English summary>
- Why it matters: <growth/PMM/GTM implication>
- Recommended action: <specific next step>
- Confidence: <high | medium | low>
- Evidence: <short quote or source detail>

## Recommended Actions

### Do now

- <action owner/type>: <action>

### Monitor

- <open question or weak signal to keep watching>

### Optional response ideas

- Sales enablement: <talk track or objection handling>
- Content: <post, page, webinar, or comparison idea>
- Product marketing: <positioning or launch adjustment>
- Product: <roadmap or discovery prompt>

## Source Coverage

- Sources checked: <count>
- Items collected: <count>
- High-signal items: <count>
- Warnings: <count>

## Collection Warnings

- <source>: <warning or limitation>
```

## Telegram Delivery Format

Telegram digests should be mobile-readable.

```markdown
## Growth Intel — <Company/Category>

**Bottom line:** <1-2 sentence summary>

**Top signals**
1. **<Competitor>** — <signal>
   Why it matters: <brief implication>
   Action: <recommended next step>
   Source: <url>

2. **<Competitor>** — <signal>
   Why it matters: <brief implication>
   Action: <recommended next step>
   Source: <url>

**Watchlist**
- <weak signal or question>

**Coverage**
Sources checked: <N>
Warnings: <N>
```

Avoid large tables in Telegram. Use bullets and labeled fields.

## Hermes Cron Guidance

For recurring monitoring, create a self-contained cron prompt. Future runs do not remember the current chat, so include all config or point to a safe config file.

Example prompt:

```markdown
Run the Growth Intelligence monitor for the configured company/category.

Inputs:
- Config file: ./examples/config.example.yaml
- Lookback: last 7 days
- Output directory: ./digests
- Audience: Growth and PMM team
- Delivery style: concise Telegram-ready Markdown

Instructions:
1. Read the config.
2. Collect public updates from listed sources.
3. Classify and score updates using the Growth Intelligence signal taxonomy.
4. Produce a Markdown digest with executive summary, top signals, why each signal matters, recommended actions, warnings, and source links.
5. If no meaningful updates are found, say so briefly and include sources checked.
6. Do not expose credentials, private account data, cookies, or local secrets.
7. Return the final digest as the final response.
```

Recommended toolsets for a scheduled job:

```yaml
enabled_toolsets:
  - terminal
  - file
  - web
skills:
  - growth-intelligence
```

## Quality Bar

A useful growth intelligence brief does more than summarize links.

For each important signal, include:

- What happened: factual summary.
- Why it matters: strategic implication.
- Who cares: audience, buyer, persona, or internal team.
- Confidence: high, medium, or low.
- Recommended action: concrete next step.
- Source: link or citation.

Weak synthesis:

```text
Competitor A launched a new integration.
```

Better synthesis:

```text
Competitor A launched a Salesforce integration, which likely supports an upmarket sales motion. This matters for PMM because their enterprise narrative now has stronger CRM workflow proof. Recommended response: update sales enablement with a comparison note and review whether our integrations page should better highlight Salesforce-related workflows.
```

## Common Pitfalls

1. Collecting too much and synthesizing too little. A digest is not a link dump.
2. Treating every social post as a strategic move. Social is weak signal unless confirmed elsewhere.
3. Overreacting to minor website edits. Ignore boilerplate, footer changes, cookie banners, and tiny copy edits.
4. Missing pricing and packaging changes. Pricing pages are often more strategic than blog posts.
5. Ignoring source coverage. A quiet week only means something if source coverage was good.
6. Not separating fact from interpretation. Label facts, then implications.
7. Hard-coding private or customer-specific data. Put project specifics in config.
8. Making authenticated APIs mandatory. Public web/RSS should work first.
9. Letting old competitors linger forever. Review the competitor list periodically.
10. Delivering long reports to mobile chat. Telegram needs concise summaries.
11. Skipping deduplication. Merge syndicated launches into one signal with multiple sources.
12. Confusing category news with competitor action. Label them separately.

## Ethical and Legal Guidelines

- Use public sources or sources the user is authorized to access.
- Respect robots.txt, API terms, rate limits, and platform policies.
- Do not bypass paywalls, login walls, CAPTCHAs, or access controls.
- Do not collect sensitive personal data.
- Do not expose credentials, cookies, tokens, private chat IDs, or account-specific secrets.
- Include links and confidence levels so humans can verify important claims.
- Treat generated recommendations as decision support, not final business, legal, financial, or investment advice.

## Verification Checklist

Before finalizing a setup or digest, confirm:

- [ ] Target company/category is correctly named.
- [ ] Audience and business question are clear.
- [ ] Competitors are represented in config, not hard-coded into the skill.
- [ ] Sources include official pages, product/changelog sources, pricing, customer proof, and at least one validation path where appropriate.
- [ ] Collection warnings are visible.
- [ ] Duplicates are merged.
- [ ] Each top signal has a source link.
- [ ] Each top signal has what happened, why it matters, and recommended action.
- [ ] Confidence levels are included for interpretive claims.
- [ ] No credentials, private account details, customer data, or user-specific paths appear in output.
- [ ] Telegram output is mobile-readable if delivering to chat.
- [ ] Scheduled jobs include self-contained prompts or safe config references.
- [ ] The first scheduled run has been manually tested before relying on automation.
