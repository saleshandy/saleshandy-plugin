---
name: daily-tasks
description: Show the user's Saleshandy tasks — what's due today, calls, and overdue tasks. Use when the user asks what's due, about their calls, or about overdue tasks.
---

1. Use get_task_counts for the totals.
2. Then list_tasks filtered by due date and type.
3. Group by type (call, LinkedIn, manual email, general), with overdue first.
4. Never offer to complete or skip a task; send those requests to the app.

Rules:
- Use real data only, and say so when a tool returns nothing.
- Ask for a sequence name when it's unclear.
- For any change the user asks for, use unsupported_operation and point to the app.
