---
name: client-report
description: Build a short performance report for one of an agency's clients — the client's sequences, headline numbers, best and worst sequence. Use when the user asks for a report on a client or how their clients are doing.
---

1. Find the client with list_clients, and ask if the name matches more than one.
2. Get that client's sequences with list_sequences filtered by clientIds.
3. Get numbers for the period with get_consolidated_stats.
4. Optionally list the client's sending accounts with list_email_accounts(clientIds).
5. Write a short report the agency can forward to its client: headline numbers, best and worst sequence, one recommendation.

Rules:
- Use real data only, and say so when a tool returns nothing.
- Ask for a sequence name when it's unclear.
- For any change the user asks for, use unsupported_operation and point to the app.
