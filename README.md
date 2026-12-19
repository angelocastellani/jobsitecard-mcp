# Jobsite Card MCP server

Which safety card a U.S. job needs (OSHA 10/30, NYC SST, forklift), with the law and course prices.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://jobsitecard.com/mcp`. Official MCP Registry name: `com.jobsitecard/jobsitecard`. Docs: https://jobsitecard.com/agents

## Tools

- `find_required_osha_cards`: Use this when someone asks which safety card they need for a U.S. job: "Do I need an OSHA 10 card in New York?", "What card does a foreman need in Nevada?", "Do forklift operators need a license?". Returns each card with its level (required by state or city law, by federal OSHA rules, on some projects, or only by employers), why, the deadline, the law's citation with its text and link (checked 2026-11-21), notes, and the 3 cheapest online courses with price, OSHA authorization and the date checked. Do not use for injury claims, OSHA complaints or legal advice. Free.
- `compare_osha_course_prices`: Use this when someone wants to know what an online safety course costs or where it is cheapest: OSHA 10 or 30 (construction or general industry), NYC SST, forklift, flagger, scissor/aerial lift, HAZWOPER, in English or Spanish. Returns every provider Jobsite Card checked, cheapest first: price, list price, whether the provider is on OSHA's authorized list, how fast the card is mailed, notes, untested sale codes, the date checked (2026-11-21) and a link. Do not use to decide which card a job needs (use find_required_osha_cards). Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://jobsitecard.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http jobsitecard https://jobsitecard.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/jobsitecard-mcp` then `/plugin install jobsitecard@jobsitecard-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/jobsitecard-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=jobsitecard&config=eyJ1cmwiOiJodHRwczovL2pvYnNpdGVjYXJkLmNvbS9tY3A/c3JjPWN1cnNvciJ9)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522jobsitecard%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fjobsitecard.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://jobsitecard.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/jobsitecard-mcp` (skill `osha-card-requirements`)
- **No MCP?** POST JSON to `https://jobsitecard.com/agent-api/v1/<tool>` ([OpenAPI](https://jobsitecard.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://jobsitecard.com/privacy · Support: hello@jobsitecard.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://jobsitecard.com.
