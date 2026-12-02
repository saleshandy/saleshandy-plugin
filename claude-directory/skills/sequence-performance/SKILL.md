---
name: sequence-performance
description: Explain how the user's Saleshandy sequences are performing — single sequence stats, comparisons over a date range, and what to improve. Use when the user asks how a sequence or campaign is doing.
---

1. If the user names a sequence, find it with list_sequences. Never invent an ID.
2. One sequence: call get_sequence_stats. Several, or a date range: get_consolidated_stats.
3. Report sent, opened, replied, bounced, unsubscribed, as numbers and rates.
4. Suggest one or two things to check, such as the first step (list_sequence_steps) or the sending accounts. You cannot change anything; if asked, call unsupported_operation.

Rules:
- Use real data only, and say so when a tool returns nothing.
- Ask for a sequence name when it's unclear.
- For any change the user asks for, use unsupported_operation and point to the app.
