# Saleshandy for Claude

Ask Claude about your Saleshandy cold email outreach and find new leads, in plain language. Works in Claude chat, Claude Desktop, Cowork and Claude Code.

It connects to Saleshandy's hosted MCP server at `https://mcp.saleshandy.com/claude/mcp`. You sign in with your Saleshandy account in the browser the first time; there are no API keys to manage.

## What you can ask

- **Sequence performance:** "How did my sequence 'Q3 Outbound' do last week?", "Compare my sequences this month"
- **Daily tasks:** "What calls are due today?", "Show my overdue tasks"
- **Sending health:** "Which email accounts have the most bounces?", "Why isn't my sequence sending?"
- **Client reports (agencies):** "Give me last month's report for client Northwind"
- **Find leads with Sage:** "Find HR managers at 51-200 employee SaaS companies in the EU"

## Read-only

The plugin reads your data and never changes it. It can't send emails, create or edit sequences, complete tasks, reveal contact details or enroll leads. Do those in the Saleshandy app.

## Requirements

- A paid Saleshandy plan.
- For lead search, a verified Lead Finder account.

## Install

In Claude chat, Desktop or Cowork: find **Saleshandy** in the Claude directory and click Connect.

In Claude Code:

```text
/plugin marketplace add saleshandy/saleshandy-plugin
/plugin install saleshandy@saleshandy-plugin
```

Already installed version 1? Run `/plugin marketplace update saleshandy-plugin` to get version 2.

## Support

Help center: https://docs.saleshandy.com/en/ · Email: support@saleshandy.com · Privacy policy: https://www.saleshandy.com/privacy-policy/

## License

MIT. See [LICENSE](LICENSE).
