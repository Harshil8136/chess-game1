---
title: "Migrations"
status: generated
source: `migrations/` and its `kit.json`
---

# Migrations

> Written by `oltrem docs` from the files named above; never edited by hand. `oltrem docs --check` in verify refuses a stale copy.

The kit's migrations are copied in by `oltrem migrations sync` and never edited; this
client's own start at 5000. `oltrem migrations apply` runs the pending ones
before each deploy and records them in the `oltrem_migrations` table.

Each kit file's integrity hash is in `kit.json`.

| Kit migration | From |
|---|---|
| `0000_baseline.sql` | `@oltrem/core-config` |
| `0153_quotes_follow_up.sql` | `@oltrem/quotes` |
| `0154_quotes_sent.sql` | `@oltrem/quotes` |
| `0155_shipping_shipments.sql` | `@oltrem/shipping` |
| `0156_receiving_items.sql` | `@oltrem/receiving` |
| `0157_quotes_own.sql` | `@oltrem/quotes` |
| `0158_invoices_own.sql` | `@oltrem/invoices` |
| `0159_iam_deactivate.sql` | `@oltrem/core-config` |
| `0160_quotes_link.sql` | `@oltrem/quotes` |
| `0161_invoices_link.sql` | `@oltrem/invoices` |
| `0162_quotes_viewed.sql` | `@oltrem/quotes` |
| `0163_shipping_link.sql` | `@oltrem/shipping` |
| `0164_invoices_customer_name.sql` | `@oltrem/invoices` |
| `0165_quotes_customer_name.sql` | `@oltrem/quotes` |
| `0166_receiving_made.sql` | `@oltrem/receiving` |
| `0167_approvals_more.sql` | `@oltrem/approvals` |
| `0168_crm_product_breaks.sql` | `@oltrem/crm` |
| `0169_crm_product_prices.sql` | `@oltrem/crm` |
| `0170_quotes_template.sql` | `@oltrem/quotes` |
| `0171_receiving_ncr.sql` | `@oltrem/receiving` |
| `0172_invoices_viewed.sql` | `@oltrem/invoices` |
| `0173_server.sql` | `@oltrem/server` |
| `0174_invoices_repeat.sql` | `@oltrem/invoices` |
| `0175_forms_first_reply.sql` | `@oltrem/forms` |
| `0176_bookings_public.sql` | `@oltrem/bookings` |
| `0177_crm_follow_ups.sql` | `@oltrem/crm` |
| `0178_tasks_board.sql` | `@oltrem/tasks` |
| `0179_crm_case_emails.sql` | `@oltrem/crm` |
| `0180_bookings_guest_recent.sql` | `@oltrem/bookings` |
| `0181_users_prefs.sql` | `@oltrem/users` |
| `0182_usage_indexes.sql` | `@oltrem/core-config` |
| `0183_audit_signal_indexes.sql` | `@oltrem/core-config` |
| `0184_audit_fold.sql` | `@oltrem/core-config` |
| `0185_files_room.sql` | `@oltrem/files` |
| `0186_principal_indexes.sql` | `@oltrem/core-config` |
| `0187_crm_field_look.sql` | `@oltrem/crm` |
| `0188_crm_activities_due_day.sql` | `@oltrem/crm` |
| `0189_crm_products_search.sql` | `@oltrem/crm` |
| `0190_jobs_recent.sql` | `@oltrem/core-config` |
| `0191_iam_key_data.sql` | `@oltrem/core-config` |
| `0192_automations_flows.sql` | `@oltrem/core-config` |
| `0193_automations_runs_at.sql` | `@oltrem/core-config` |
| `0194_files_uploads.sql` | `@oltrem/files` |
| `0195_wiki.sql` | `@oltrem/wiki` |
| `0196_stock.sql` | `@oltrem/stock` |
| `0197_staffdocs.sql` | `@oltrem/staffdocs` |
| `0198_goals.sql` | `@oltrem/goals` |
| `0199_timeclock_breaks.sql` | `@oltrem/timeclock` |
| `0200_survey.sql` | `@oltrem/survey` |
| `0201_timeclock_invoiced.sql` | `@oltrem/timeclock` |
| `0202_staffdocs_onboarding.sql` | `@oltrem/staffdocs` |
| `0203_server_link.sql` | `@oltrem/server` |
| `0204_crm_project_plan.sql` | `@oltrem/crm` |
| `0205_crm_contacts_sorts.sql` | `@oltrem/crm` |
| `0206_files_recent.sql` | `@oltrem/files` |
| `0207_invoices_paid.sql` | `@oltrem/invoices` |
| `0208_tasks_done.sql` | `@oltrem/tasks` |
| `0209_developer_sealed_address.sql` | `@oltrem/developer` |
| `0211_principal_email_case.sql` | `@oltrem/core-config` |
| `0220_stock_counts.sql` | `@oltrem/stock` |
| `0221_timeclock_project.sql` | `@oltrem/timeclock` |
| `0226_invoices_payments.sql` | `@oltrem/invoices` |
| `0227_invoices_quote_part.sql` | `@oltrem/invoices` |
| `0230_iam_sessions_ended.sql` | `@oltrem/core-config` |
| `1023_email_baseline.sql` | `@oltrem/email` |
| `1024_campaigns_baseline.sql` | `@oltrem/campaigns` |
| `1025_mail_baseline.sql` | `@oltrem/mail` |
| `1026_campaigns_tracking.sql` | `@oltrem/campaigns` |
| `1027_mail_people.sql` | `@oltrem/mail` |
| `1028_mail_delivery.sql` | `@oltrem/mail` |
| `1029_email_consent.sql` | `@oltrem/email` |
| `1030_mail_speed.sql` | `@oltrem/mail` |
| `1031_email_speed.sql` | `@oltrem/email` |
| `1032_mail_updates_unread.sql` | `@oltrem/mail` |
| `1033_email_quick_replies.sql` | `@oltrem/email` |
| `1034_mail_team.sql` | `@oltrem/mail` |
| `1035_campaigns_builder.sql` | `@oltrem/campaigns` |
| `1036_email_audience.sql` | `@oltrem/email` |
| `1037_email_review.sql` | `@oltrem/email` |
| `1038_campaigns_topic.sql` | `@oltrem/campaigns` |

| This client's migration |
|---|
| none yet |
