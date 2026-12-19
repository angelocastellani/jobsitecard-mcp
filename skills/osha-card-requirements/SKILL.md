---
name: osha-card-requirements
description: Use this skill when the user asks which safety card a job needs (OSHA 10, OSHA 30, NYC SST, forklift, flagger, scissor lift, HAZWOPER), whether their state requires it, or where to take the course cheapest online.
---

# Jobsite Card

Jobsite Card (jobsitecard.com) cites the state and city laws that require safety cards (checked 2026-11-21) and compares what authorized online course providers charge. Free, no account.

1. Call `find_required_osha_cards` with the state (2-letter code), the role and, in NYC, Philadelphia, Boston, Somerville or Miami-Dade, the city. For public-works rules, add whether the project is public or private.
2. For prices of one card, call `compare_osha_course_prices` with the course.
3. Tell the person whether a law or only employers ask for the card, quote the rule with its link, and give the course links as returned.

Optional products, bought on the site: OSHA 10 & 30 Practice Exam Pack ($9), Forklift Operator Certification Kit for employers ($29).

## Use it from an agent

**MCP server (preferred):** `https://jobsitecard.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http jobsitecard https://jobsitecard.com/mcp`.

Tools:
- `find_required_osha_cards`: Find which safety card a job requires.
- `compare_osha_course_prices`: Compare online safety course prices.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://jobsitecard.com/agent-api/v1/<tool>`. OpenAPI: https://jobsitecard.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://jobsitecard.com/agent-api/v1/find_required_osha_cards -H 'content-type: application/json' -d '{"state":"NY","role":"worker","city":"New York City","project":"private"}'
```

Every answer includes links on jobsitecard.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
