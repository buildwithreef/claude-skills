# Reef Claude Skills — for small business

Free, open-source [Claude Skills](https://www.anthropic.com/news/skills) written for people who run small businesses: contractors, dentists, restaurants, shops, and the folks who build for them.

Each skill is a real operating procedure — escalation ladders, audit checklists, named copywriting formulas — not a page of "act as an expert" filler. They work in Claude Code, Claude.ai, and the Claude API.

## Install

All skills, pick what you want during install:

```bash
npx skills add buildwithreef/claude-skills
```

Or grab any skill manually: copy its folder from [`skills/`](skills/) into `~/.claude/skills/` (Claude Code) or upload it as a .zip under **Settings → Capabilities → Skills** (Claude.ai).

## The skills

| Skill | What it does |
|---|---|
| [invoice-chaser](skills/invoice-chaser/) | Overdue-invoice reminder emails that escalate the right amount — friendly nudge to final demand — based on how late and who's paying |
| [review-responder](skills/review-responder/) | Owner responses to Google/Yelp reviews — positive, negative, or fake — in a local-business voice |
| [google-business-profile-optimizer](skills/google-business-profile-optimizer/) | Audits and improves a Google Business Profile: categories, services, photos, posts, Q&A |
| [missed-call-textback](skills/missed-call-textback/) | SMS follow-up scripts and flows for missed customer calls |
| [local-seo-audit](skills/local-seo-audit/) | Step-by-step local SEO audit: citations, NAP consistency, service pages, reviews, on-page |
| [landing-page-critique](skills/landing-page-critique/) | Brutal, structured landing-page teardown: hero, offer, trust, CTA, mobile |
| [website-conversion-audit](skills/website-conversion-audit/) | Full CRO checklist for small-business sites with prioritized fixes |
| [service-page-writer](skills/service-page-writer/) | High-converting local service pages with schema markup guidance |
| [cold-email-personalizer](skills/cold-email-personalizer/) | Researches a prospect and writes a short personalized cold email from proven frameworks |
| [proposal-writer](skills/proposal-writer/) | Turns discovery notes into a scoped proposal with pricing presented right |
| [viral-hooks](skills/viral-hooks/) | Scroll-stopping short-form hooks from named formulas |
| [midwest-mode](skills/midwest-mode/) | A blunt, plain-talk Iowa editor that strips corporate speak from any copy or plan |

Every skill has a full page with examples, install options, and FAQs at [buildwithreef.com/skills](https://buildwithreef.com/skills/).

## What's a Claude Skill?

A skill is a folder with a `SKILL.md` file: instructions Claude loads automatically when your request matches what the skill does. Say "chase this overdue invoice" and Claude follows the invoice-chaser procedure — the right questions, the right escalation stage, the right template — instead of improvising.

## License

MIT. Use them, fork them, ship them to clients.

---

Built by [Reef](https://buildwithreef.com) — AI websites, systems, and automation for small businesses. Founder-led, Iowa-based.
