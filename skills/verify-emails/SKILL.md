---
name: verify-emails
description: Verify email addresses with MailValid before sending. Use when the user wants to check if an email is real or deliverable, clean a lead or contact list, reduce bounces, or find disposable, role or catch-all addresses.
---

1. For one address, call `verify_email` with the address. Report the status (valid, invalid, risky or unknown), the reason, and flags such as catch-all, disposable or role-based.
2. For a list, call `submit_bulk_verification` with the emails, then poll `get_bulk_job` with the returned job_id until it is complete. Summarize counts per status and list the invalid and risky addresses so the user can remove them.
3. Before a large list, call `get_credit_balance` and tell the user how many credits the job may use. Each check costs 1 credit; unknown results are free.
4. Use `list_bulk_jobs` to find earlier jobs and `cancel_bulk_job` to stop one the user no longer needs.
5. If a tool says an API key is missing or invalid, ask the user to create a free key at https://mailvalid.io/dashboard/api-keys (100 free credits, no card) and add it to the MailValid server in Integrations as the `X-API-Key` header.
