---
name: verify-emails
description: Verify email addresses with MailValid before sending. Use when the user wants to check if an email is real or deliverable, clean a lead or contact list, reduce bounces, or find disposable, role or catch-all addresses.
---

1. For one address, call `verify_email` with the address. Report the status (valid, invalid, risky or unknown), the reason, and flags such as catch-all, disposable or role-based.
2. For a list, call `submit_bulk_verification` with the emails, then poll `get_bulk_job` with the returned job_id until it is complete. Summarize counts per status and list the invalid and risky addresses so the user can remove them.
3. Before a large list, call `get_credit_balance` and tell the user how many credits the job may use. Each check costs 1 credit; unknown results are free.
4. Use `list_bulk_jobs` to find earlier jobs and `cancel_bulk_job` to stop one the user no longer needs.
5. If the user attached a CSV or text file, call `preview_email_file`, confirm the column and count with the user, then `verify_email_file`. Use `download_bulk_results` to give them a CSV of results.
6. If a tool says the user is not signed in, ask them to choose Sign in on the MailValid server in Integrations. New accounts get 100 free credits, no card.
