---
name: find-leads
description: Find people or companies in Saleshandy Lead Finder from a plain-English description, using Sage. Use when the user asks to find, search, list or discover prospects, leads, contacts or companies, e.g. "find HR managers at fintech SaaS companies" or "companies like Acme in Germany".
---

1. Call sage_search once with the user's description as `query`.
2. Show the link to the full results first: "View full results on Saleshandy" pointing to `payload.resultUrl`.
3. Say in one line how Sage read the query (`payload.agentMessage`).
4. List every entry in `payload.results`: name, title, company and location for people; name, industry, size and location for companies. Skip empty fields.
5. To refine ("only Series B and later", "just Germany"), call sage_search again with the new instruction as `query` and the earlier `payload.conversationId`.

Rules:
- One sage_search call per user message. A small result set is the answer; point to `resultUrl` for more instead of searching again.
- Show only leads that are in `payload.results`, with their exact values. Never invent leads or fill in missing fields.
- Emails, phone numbers and enrolling leads into a sequence aren't available here. If asked, use unsupported_operation and point to Lead Finder in the Saleshandy app.
