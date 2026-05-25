# Hermes Growth Intelligence

A small open-source Hermes Agent skill pack for turning competitor updates, product launches, and market signals into concise growth intelligence briefings.

Most competitive intelligence workflows are either too manual or too bloated. This is the lightweight version: a Hermes workflow that watches public market signals, compresses the noise, and sends the useful parts where operators actually read them.

Built for PMMs, founders, growth operators, community leads, and AI/Web3 teams that care about positioning, launches, narratives, and timing.

> Hermes Agent: https://github.com/NousResearch/hermes-agent

## What it is

`hermes-growth-intelligence` gives Hermes a reusable workflow for:

- competitor and positioning scans
- launch and campaign research
- pricing and packaging changes
- customer proof and case-study monitoring
- ecosystem and category movement
- GTM implications and response ideas
- Telegram-ready briefings

It is not a dashboard and not a magic autopilot. It is a repeatable research loop for getting from messy public information to a sharper GTM point of view.

## Why it exists

Growth work starts with scattered inputs: websites, announcements, product pages, social posts, changelogs, docs, communities, investor updates, and half-remembered competitor names.

This repo helps Hermes do the first 70% faster:

1. collect public context
2. compare patterns
3. separate signal from noise
4. explain why it matters
5. suggest practical next moves

Human judgment still matters. The point is to make the research loop faster, cleaner, and easier to repeat.

## Install and use with Hermes

Install Hermes Agent first:

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
hermes setup
```

Clone this repo:

```bash
git clone https://github.com/aliceshikova/hermes-growth-intelligence.git
cd hermes-growth-intelligence
```

Install the skill locally:

```bash
mkdir -p ~/.hermes/skills/growth-intelligence
cp SKILL.md ~/.hermes/skills/growth-intelligence/SKILL.md
```

Or install directly once the repo is public:

```bash
hermes skills install https://raw.githubusercontent.com/aliceshikova/hermes-growth-intelligence/main/SKILL.md
```

The same skill also lives at `skills/growth-intelligence/SKILL.md` for people who prefer the standard Hermes skills folder layout.

Start Hermes with the skill loaded:

```bash
hermes -s growth-intelligence
```

Inside a Hermes session:

```text
/skill growth-intelligence
```

## Example prompt

```text
Use the growth-intelligence skill.

I am preparing a weekly positioning review for an AI infrastructure startup.

Compare 5 public competitors or adjacent projects. Focus on:
- positioning
- target customer
- proof points
- distribution channels
- pricing or packaging signals
- one practical campaign angle we could test

Keep it concise and cite public sources where possible.
```

## Example output

```markdown
## Growth Intel — AI infrastructure positioning

**Bottom line:** The category is moving away from generic “AI infrastructure” language and toward reliability, deployment speed, and lower engineering risk.

**Top signals**
1. **Competitor A** — added an enterprise security page.
   Why it matters: likely upmarket motion.
   Action: update sales enablement around trust, compliance, and deployment risk.
   Source: https://example.com/security

2. **Competitor B** — launched a new integration directory.
   Why it matters: they are making ecosystem coverage part of the buying argument.
   Action: review our integrations page and add clearer use cases.
   Source: https://example.com/integrations

**Watchlist**
- Pricing pages, customer logos, and docs activity.

**Possible campaign angle**
“From prototype to reliable AI workflow in days, not quarters.”
```

The exact output depends on the sources Hermes can access and the tools enabled in your setup.

## Repo structure

```text
hermes-growth-intelligence/
├── README.md
├── LICENSE
├── SKILL.md
├── skills/
│   └── growth-intelligence/
│       └── SKILL.md
├── examples/
│   ├── config.example.yaml
│   ├── digest.example.md
│   └── cron-prompt.example.md
└── .gitignore
```

## How I use it

I use this kind of Hermes workflow when I need to move from vague market awareness to a sharper point of view.

Typical loop:

1. Ask Hermes for a focused competitor or market scan.
2. Review the sources and remove anything weak.
3. Ask for patterns, gaps, and possible campaign angles.
4. Turn the best findings into a brief, launch note, LinkedIn post, or GTM recommendation.
5. Save useful patterns back into a project workspace.

The value is not “AI writes strategy.” The value is that Hermes helps structure the research loop, notice patterns faster, and leave more time for judgment, positioning, and relationships.

## Safety and privacy

This repo is designed for public-source research and personal workflow support.

It does not include:

- private client data
- personal LinkedIn workflows
- job application materials
- Obsidian notes
- API keys
- private Telegram chats
- proprietary competitor lists

Please do not use it to:

- scrape private communities or gated data without permission
- collect personal data without a clear reason and lawful basis
- impersonate people or brands
- automate spam, astroturfing, or undisclosed outreach
- publish claims that have not been checked against sources

Recommended defaults:

- Treat Hermes outputs as drafts, not facts.
- Keep source links with research notes.
- Remove private client names, internal numbers, and sensitive strategy before committing examples.
- Use synthetic or sanitized examples in public repos.
- Be explicit when something is an inference rather than a verified fact.

## Status

Early public version. The structure may change as the workflow gets tested on more real research tasks.

Contributions, suggestions, and practical examples are welcome.
