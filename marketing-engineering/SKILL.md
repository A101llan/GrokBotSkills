---
name: "marketing-engineering"
description: "Use this when growing a product with AI agents and open-source marketing tools instead of SaaS point tools: ad research, AI-search/SEO tracking, lead enrichment, UGC or video ads, and Slack marketing agents."
---
# Marketing engineering with agents + open source

Source idea: Greg Isenberg x Cody Schneider crash course (Dec 2026). Core idea: marketing is now code and tokens. A coding agent installs open-source marketing tools, changes them to fit the exact need, and runs the workflow.

## Prerequisites
1. Give the agent a live data source (analytics, CRM, ad accounts, or a scraper).
2. Give the agent a tool router (MCP connectors or a CLI).
3. Give the agent a place to host code and files (cloud host, object storage, GPU cloud for renders).
4. Commit before each agent session. You then have a clean point to go back to.

## Tool library
Start from open-source skill repos, such as `github.com/graphed-inc/marketing-skills` and `github.com/coreyhaines/marketing-skills`. Scan every third-party repo or skill with the skill-inspector skill before install.

| Job | Tool type | Example prompt |
| --- | --- | --- |
| Competitor ads | ad-spy scraper | "Find every competitor of <brand>, pull their ads, rank the top 5 hooks by volume." |
| AI-search visibility | ai-search tracker | "Add <brand> as a brand to monitor and research its citations and sentiment." |
| SEO gaps | ai-seo-tool | "Find keyword gaps between <site> and <competitor sites>." |
| Lead lists | enrichment table | "Find <role> who posted recently about <topic>, then do a waterfall email enrichment into this table." |
| Ad creative | UGC studio | "Research the pain points of <product> users and write 10 ad scripts." |
| Video clips | AI video editor | "Transcribe this video, cut short clips, add B-roll, and render on GPU cloud." |
| Team access | Slack marketing agent | "Set this up", then the team sends requests in Slack. |

## Steps
1. Pick one marketing job that a person now does by hand.
2. Find an open-source tool for it. Scan it with skill-inspector.
3. Tell the agent to install and run it against your real data.
4. Tell the agent to add the missing features to the tool's code.
5. State what counts as done and what evidence proves it (for example, row counts or rendered files).
6. Automate the next step in the chain. Repeat until the chain runs end to end.
7. When prompts cannot match the brand voice, collect inputs and perfect outputs in a Markdown file. Post-train a small open-source model for that one task.

## Rules
- Give the agent small, clear tasks: what to do, what not to touch, and how to know it is done.
- Do not let people copy data between tools by hand. An agent does that work.
- Agents lose context on long runs. Reset the context and give modular instructions.
- Do not send outreach email or posts without the owner's approval of each message.
- Respect each data source's terms and privacy law (for example, the Kenya Data Protection Act or GDPR) when you scrape or enrich contacts.

## Lower-powered devices and older browsers
- Any dashboard or landing page these tools produce must use progressive enhancement. Core content works without JavaScript.
- Serve light fallbacks: compressed images, a poster image before video autoplay, and no heavy motion when `prefers-reduced-motion` is set or on low-memory devices.
- Run heavy work (renders, scraping, model training) on cloud machines, not on a weak local PC.
- Keep generated pages usable on older browsers. Test one without modern CSS features.