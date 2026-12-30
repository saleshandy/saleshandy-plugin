---
name: sending-health
description: Check the health of the user's Saleshandy sending setup — email accounts, bounce rates, sending window and schedules. Use when the user asks if their email accounts are ok, why bounces are high, or why a sequence isn't sending.
---

1. List accounts with list_email_accounts.
2. Get numbers with get_email_account_stats.
3. Check the sequence's steps and sending window with list_sequence_steps, get_sequence_settings and list_schedules.
4. Flag disconnected accounts and high bounce rates.
5. Explain causes in plain words.

Rules:
- Use real data only, and say so when a tool returns nothing.
- Ask for a sequence name when it's unclear.
- For any change the user asks for, use unsupported_operation and point to the app.
