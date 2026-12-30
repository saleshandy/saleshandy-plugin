---
name: get-started
description: Show what Saleshandy can do in Claude — what it can and can't do, a snapshot of the user's own account, and questions to try. Use when the user asks what Saleshandy can do here, how to get started, or has just connected Saleshandy.
---

1. Say in three lines what the plugin can and can't do: read only, changes happen in the app.
2. Show a real snapshot: active sequences from list_sequences and today's tasks from get_task_counts.
3. Offer four questions:
   - "How did my sequences do last week?"
   - "What tasks are due today?"
   - "Which email accounts have the most bounces?"
   - "Find VP Sales at fintech SaaS companies in London"

Rules:
- Use real data only, and say so when a tool returns nothing.
- Ask for a sequence name when it's unclear.
- For any change the user asks for, use unsupported_operation and point to the app.
