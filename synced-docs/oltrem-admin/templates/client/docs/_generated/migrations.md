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
| `0001_settings.sql` | `@oltrem/core-config` |
| `0002_outbox.sql` | `@oltrem/core-outbox` |
| `0003_audit.sql` | `@oltrem/core-audit` |
| `0004_iam.sql` | `@oltrem/iam` |
| `0005_iam_governance.sql` | `@oltrem/iam` |
| `0006_iam_handover.sql` | `@oltrem/iam` |
| `0007_users.sql` | `@oltrem/users` |
| `0008_jobs.sql` | `@oltrem/core-jobs` |
| `0009_health.sql` | `@oltrem/core-health` |
| `0010_providers.sql` | `@oltrem/providers` |
| `0011_email.sql` | `@oltrem/email` |
| `0012_backup.sql` | `@oltrem/backup` |
| `0013_github.sql` | `@oltrem/github` |
| `0014_budgets.sql` | `@oltrem/core-health` |
| `0015_alerts.sql` | `@oltrem/alerts` |
| `0016_audit_seals.sql` | `@oltrem/core-audit` |
| `0017_records.sql` | `@oltrem/records` |
| `0018_forms.sql` | `@oltrem/forms` |
| `0019_files.sql` | `@oltrem/files` |
| `0020_campaigns.sql` | `@oltrem/campaigns` |
| `0021_jobs_pause.sql` | `@oltrem/core-jobs` |
| `0022_developer.sql` | `@oltrem/developer` |
| `0023_automations.sql` | `@oltrem/automations` |
| `0024_analytics.sql` | `@oltrem/analytics` |
| `0025_privacy.sql` | `@oltrem/privacy` |
| `0026_tasks.sql` | `@oltrem/tasks` |
| `0027_approvals.sql` | `@oltrem/approvals` |
| `0028_announcements.sql` | `@oltrem/announcements` |
| `0029_bookings.sql` | `@oltrem/bookings` |
| `0030_tasks_comments.sql` | `@oltrem/tasks` |
| `0031_jobs_queries.sql` | `@oltrem/core-jobs` |
| `0032_timeoff.sql` | `@oltrem/timeoff` |
| `0033_expenses.sql` | `@oltrem/expenses` |
| `0034_assets.sql` | `@oltrem/assets` |
| `0035_timeclock.sql` | `@oltrem/timeclock` |
| `0036_customers.sql` | `@oltrem/customers` |
| `0037_customers_services.sql` | `@oltrem/customers` |
| `0038_shifts.sql` | `@oltrem/shifts` |
| `0039_forms_reply_to.sql` | `@oltrem/forms` |
| `0040_files_customers.sql` | `@oltrem/files` |
| `0041_quotes.sql` | `@oltrem/quotes` |
| `0042_invoices.sql` | `@oltrem/invoices` |
| `0043_email_outcomes.sql` | `@oltrem/email` |
| `0044_campaigns_donotmail.sql` | `@oltrem/campaigns` |
| `0045_email_senders.sql` | `@oltrem/email` |
| `0046_campaigns_sender.sql` | `@oltrem/campaigns` |
| `0047_email_templates.sql` | `@oltrem/email` |
| `0048_email_lists.sql` | `@oltrem/email` |
| `0049_campaigns_engine.sql` | `@oltrem/campaigns` |
| `0050_campaigns_watch.sql` | `@oltrem/campaigns` |
| `0051_providers_usage.sql` | `@oltrem/providers` |
| `0052_email_written.sql` | `@oltrem/email` |
| `0053_email_signatures.sql` | `@oltrem/email` |
| `0054_email_template_uses.sql` | `@oltrem/email` |
| `0055_users_views.sql` | `@oltrem/users` |
| `0056_users_notifications.sql` | `@oltrem/users` |
| `0057_records_trash.sql` | `@oltrem/records` |
| `0058_iam_sign_ins.sql` | `@oltrem/iam` |
| `0059_audit_target.sql` | `@oltrem/core-audit` |
| `0060_alerts_waiting.sql` | `@oltrem/alerts` |
| `0061_customers_by_name.sql` | `@oltrem/customers` |
| `0062_invoices_recent.sql` | `@oltrem/invoices` |
| `0063_quotes_recent.sql` | `@oltrem/quotes` |
| `0064_alerts_resolved.sql` | `@oltrem/alerts` |
| `0065_iam_blocks.sql` | `@oltrem/iam` |
| `0066_backup_progress.sql` | `@oltrem/backup` |
| `0067_parts_quiet_extras.sql` | `@oltrem/core-config` |
| `0068_files_passcodes_and_room.sql` | `@oltrem/files` |
| `0069_jobs_last_day.sql` | `@oltrem/core-jobs` |
| `0070_users_seen.sql` | `@oltrem/users` |
| `0071_forms_read.sql` | `@oltrem/forms` |
| `0072_developer_chat.sql` | `@oltrem/developer` |
| `0073_connect.sql` | `@oltrem/connect` |
| `0074_parts_summary_off.sql` | `@oltrem/core-config` |
| `0076_iam_ready_role_names.sql` | `@oltrem/iam` |
| `0077_parts_data_watch_off.sql` | `@oltrem/core-config` |
| `0078_iam_drop_policy_compiles.sql` | `@oltrem/iam` |
| `0079_files_access.sql` | `@oltrem/files` |
| `0080_files_stores.sql` | `@oltrem/files` |
| `0081_files_held.sql` | `@oltrem/files` |
| `0082_files_versions_and_stars.sql` | `@oltrem/files` |
| `0083_files_requests.sql` | `@oltrem/files` |
| `0084_files_keep.sql` | `@oltrem/files` |
| `0085_parts_sign_in_alerts_on.sql` | `@oltrem/core-config` |
| `0089_iam_api_keys.sql` | `@oltrem/iam` |
| `0090_iam_api_key_limits.sql` | `@oltrem/iam` |
| `0094_jobs_paused_until.sql` | `@oltrem/core-jobs` |
| `0096_alerts_manage.sql` | `@oltrem/alerts` |
| `0097_analytics_hours.sql` | `@oltrem/analytics` |
| `0098_alerts_resolution.sql` | `@oltrem/alerts` |
| `0101_iam_idempotency.sql` | `@oltrem/iam` |
| `0102_developer_rotation_replay.sql` | `@oltrem/developer` |
| `0103_parts_unusual_off.sql` | `@oltrem/core-config` |
| `0104_alerts_fix.sql` | `@oltrem/alerts` |
| `0105_iam_api_key_controls.sql` | `@oltrem/iam` |
| `0106_iam_api_key_app.sql` | `@oltrem/iam` |
| `0107_iam_app_tokens.sql` | `@oltrem/iam` |
| `0108_parts_audit_watch_off.sql` | `@oltrem/core-config` |
| `0109_iam_api_key_powers.sql` | `@oltrem/iam` |
| `0110_automations_incoming.sql` | `@oltrem/automations` |
| `0111_connect_google_sync.sql` | `@oltrem/connect` |
| `0112_iam_api_key_seen.sql` | `@oltrem/iam` |
| `0113_iam_api_key_mail.sql` | `@oltrem/iam` |
| `0114_crm.sql` | `@oltrem/crm` |
| `0115_crm_timeline.sql` | `@oltrem/crm` |
| `0116_github_newest.sql` | `@oltrem/github` |
| `0117_alerts_open_newest.sql` | `@oltrem/alerts` |
| `0118_crm_safety.sql` | `@oltrem/crm` |
| `0119_crm_details.sql` | `@oltrem/crm` |
| `0120_iam_api_key_guard.sql` | `@oltrem/iam` |
| `0121_crm_review.sql` | `@oltrem/crm` |
| `0122_crm_lighter.sql` | `@oltrem/crm` |
| `0123_bookings_meet.sql` | `@oltrem/bookings` |
| `0124_parts_domains_off.sql` | `@oltrem/core-config` |
| `0125_parts_monthly_off.sql` | `@oltrem/core-config` |
| `0126_crm_start.sql` | `@oltrem/crm` |
| `0127_users_look.sql` | `@oltrem/users` |
| `0128_crm_renewals.sql` | `@oltrem/crm` |
| `0129_iam_api_key_principal.sql` | `@oltrem/iam` |
| `0130_iam_reviews_open.sql` | `@oltrem/iam` |
| `0131_shifts_drafts.sql` | `@oltrem/shifts` |
| `0132_files_children.sql` | `@oltrem/files` |
| `0133_iam_principals_kind.sql` | `@oltrem/iam` |
| `0134_customers_status.sql` | `@oltrem/customers` |
| `0135_quotes_answered.sql` | `@oltrem/quotes` |
| `0136_iam_grants_by_role_place.sql` | `@oltrem/iam` |
| `0137_crm_fields_more.sql` | `@oltrem/crm` |
| `0138_crm_common_fields.sql` | `@oltrem/crm` |
| `0139_crm_owners.sql` | `@oltrem/crm` |
| `0140_crm_scale.sql` | `@oltrem/crm` |
| `0141_assets_by_name.sql` | `@oltrem/assets` |
| `0142_announcements_recent.sql` | `@oltrem/announcements` |
| `0143_connect_links_recent.sql` | `@oltrem/connect` |
| `0144_crm_scale_more.sql` | `@oltrem/crm` |
| `0145_crm_cases.sql` | `@oltrem/crm` |
| `0146_crm_projects.sql` | `@oltrem/crm` |
| `0147_crm_owner_sort.sql` | `@oltrem/crm` |
| `0148_crm_emails.sql` | `@oltrem/crm` |
| `0149_iam_section_offs.sql` | `@oltrem/iam` |
| `0150_quotes_documents.sql` | `@oltrem/quotes` |
| `0151_invoices_documents.sql` | `@oltrem/invoices` |
| `0152_crm_products.sql` | `@oltrem/crm` |
| `1000_email_pinned_route.sql` | `@oltrem/email` |
| `1001_mail_cloudflare.sql` | `@oltrem/mail` |
| `1002_mail_inbox.sql` | `@oltrem/mail` |
| `1003_email_consent.sql` | `@oltrem/email` |
| `1004_mail_familiar.sql` | `@oltrem/mail` |
| `1005_mail_answers.sql` | `@oltrem/mail` |
| `1006_email_clean_lists.sql` | `@oltrem/email` |
| `1007_mail_forwarding.sql` | `@oltrem/mail` |
| `1008_mail_test_again.sql` | `@oltrem/mail` |
| `1009_email_kind_senders.sql` | `@oltrem/email` |
| `1010_email_files.sql` | `@oltrem/email` |
| `1011_email_files_owner.sql` | `@oltrem/email` |
| `1012_campaigns_tally.sql` | `@oltrem/campaigns` |
| `1013_email_send_proof.sql` | `@oltrem/email` |
| `1014_campaigns_archive.sql` | `@oltrem/campaigns` |
| `1015_campaigns_fields.sql` | `@oltrem/campaigns` |
| `1016_mail_gmail.sql` | `@oltrem/mail` |
| `1017_email_code_for_senders.sql` | `@oltrem/email` |
| `1018_email_messages_recent.sql` | `@oltrem/email` |
| `1019_mail_unread_and_age.sql` | `@oltrem/mail` |
| `1020_campaigns_lighter.sql` | `@oltrem/campaigns` |
| `1021_email_lighter.sql` | `@oltrem/email` |
| `1022_mail_lighter.sql` | `@oltrem/mail` |

| This client's migration |
|---|
| none yet |
