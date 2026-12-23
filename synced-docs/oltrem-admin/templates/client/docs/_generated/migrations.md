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
| `0210_crm_phone_search.sql` | `@oltrem/crm` |
| `0211_principal_email_case.sql` | `@oltrem/core-config` |
| `0220_stock_counts.sql` | `@oltrem/stock` |
| `0221_timeclock_project.sql` | `@oltrem/timeclock` |
| `0222_timeclock_week_index.sql` | `@oltrem/timeclock` |
| `0223_shifts_week_index.sql` | `@oltrem/shifts` |
| `0224_expenses_receipt_key.sql` | `@oltrem/expenses` |
| `0225_stock_sources.sql` | `@oltrem/stock` |
| `0226_invoices_payments.sql` | `@oltrem/invoices` |
| `0227_invoices_quote_part.sql` | `@oltrem/invoices` |
| `0228_invoices_ledger.sql` | `@oltrem/invoices` |
| `0229_invoices_reminded.sql` | `@oltrem/invoices` |
| `0230_iam_sessions_ended.sql` | `@oltrem/core-config` |
| `0231_timeclock_exported.sql` | `@oltrem/timeclock` |
| `0232_stock_short.sql` | `@oltrem/stock` |
| `0233_announcements_removed.sql` | `@oltrem/announcements` |
| `0234_timeoff_holidays.sql` | `@oltrem/timeoff` |
| `0235_receiving_bills.sql` | `@oltrem/receiving` |
| `0236_quotes_revised.sql` | `@oltrem/quotes` |
| `0237_invoices_credits.sql` | `@oltrem/invoices` |
| `0238_shipping_address.sql` | `@oltrem/shipping` |
| `0239_quotes_mail_waiting.sql` | `@oltrem/quotes` |
| `0240_server_watch.sql` | `@oltrem/server` |
| `0241_server_terms_apps.sql` | `@oltrem/server` |
| `0242_server_security.sql` | `@oltrem/server` |
| `0243_invoices_mail_waiting.sql` | `@oltrem/invoices` |
| `0245_forms_entries_day.sql` | `@oltrem/forms` |
| `0246_sign_in_false_alarms.sql` | `@oltrem/users` |
| `0247_crm_timeline_pinned.sql` | `@oltrem/crm` |
| `0248_crm_case_wake.sql` | `@oltrem/crm` |
| `0249_crm_contact_other_email.sql` | `@oltrem/crm` |
| `0250_bookings_things.sql` | `@oltrem/bookings` |
| `0251_bookings_series.sql` | `@oltrem/bookings` |
| `0252_expenses_kept.sql` | `@oltrem/expenses` |
| `0253_expenses_client.sql` | `@oltrem/expenses` |
| `0254_announcements_kind.sql` | `@oltrem/announcements` |
| `0255_records_look.sql` | `@oltrem/records` |
| `0256_users_morning.sql` | `@oltrem/users` |
| `0257_records_added.sql` | `@oltrem/records` |
| `0261_access_use.sql` | `@oltrem/core-config` |
| `0262_survey_answers.sql` | `@oltrem/survey` |
| `0264_crm_project_health.sql` | `@oltrem/crm` |
| `0265_fieldjobs.sql` | `@oltrem/fieldjobs` |
| `0266_timeclock_break.sql` | `@oltrem/timeclock` |
| `0267_iam_overrides_capability.sql` | `@oltrem/core-config` |
| `0268_timeoff_half.sql` | `@oltrem/timeoff` |
| `0269_staffdocs_needed.sql` | `@oltrem/staffdocs` |
| `0270_receiving_deliveries.sql` | `@oltrem/receiving` |
| `0271_crm_activities_todo.sql` | `@oltrem/crm` |
| `0272_receiving_slips.sql` | `@oltrem/receiving` |
| `0273_survey_ref.sql` | `@oltrem/survey` |
| `0274_crm_suppliers.sql` | `@oltrem/crm` |
| `0275_receiving_fast.sql` | `@oltrem/receiving` |
| `0276_stock_moves_day.sql` | `@oltrem/stock` |
| `0277_moneyahead.sql` | `@oltrem/moneyahead` |
| `0278_fieldjobs_repeat.sql` | `@oltrem/fieldjobs` |
| `0279_checklists.sql` | `@oltrem/checklists` |
| `0280_shifts_swaps.sql` | `@oltrem/shifts` |
| `0281_fieldjobs_month_day.sql` | `@oltrem/fieldjobs` |
| `0282_invoices_repeat_day.sql` | `@oltrem/invoices` |
| `0283_tasks_month_day.sql` | `@oltrem/tasks` |
| `0284_jobcosts.sql` | `@oltrem/jobcosts` |
| `0285_stock_list.sql` | `@oltrem/stock` |
| `0286_tasks_lists.sql` | `@oltrem/tasks` |
| `0287_approvals_lists.sql` | `@oltrem/approvals` |
| `0288_expenses_tax.sql` | `@oltrem/expenses` |
| `0289_fieldjobs_board.sql` | `@oltrem/fieldjobs` |
| `0290_quotes_texts.sql` | `@oltrem/quotes` |
| `0291_invoices_texts.sql` | `@oltrem/invoices` |
| `0292_shipping_texts.sql` | `@oltrem/shipping` |
| `0293_server_access.sql` | `@oltrem/server` |
| `0294_moneyahead_bank.sql` | `@oltrem/moneyahead` |
| `0295_crm_list_order.sql` | `@oltrem/crm` |
| `0296_fewer_reads.sql` | `@oltrem/core-config` |
| `0297_iam_sign_ins_ended.sql` | `@oltrem/core-config` |
| `0298_server_copies.sql` | `@oltrem/server` |
| `0299_files_share_note.sql` | `@oltrem/files` |
| `0300_find.sql` | `@oltrem/core-config` |
| `0301_find_jobs.sql` | `@oltrem/fieldjobs` |
| `0302_shipping_arrives.sql` | `@oltrem/shipping` |
| `0303_quotes_heard.sql` | `@oltrem/quotes` |
| `0304_fieldjobs_report.sql` | `@oltrem/fieldjobs` |
| `0305_crm_linked_events.sql` | `@oltrem/crm` |
| `0306_providers_work.sql` | `@oltrem/core-config` |
| `0307_plans.sql` | `@oltrem/plans` |
| `0308_invoices_pages.sql` | `@oltrem/invoices` |
| `0309_providers_work_held.sql` | `@oltrem/core-config` |
| `0310_bookings_remind.sql` | `@oltrem/bookings` |
| `0311_fieldjobs_remind.sql` | `@oltrem/fieldjobs` |
| `0312_bookings_waiting.sql` | `@oltrem/bookings` |
| `0313_providers_work_record.sql` | `@oltrem/core-config` |
| `0314_forms_after.sql` | `@oltrem/forms` |
| `0315_users_later.sql` | `@oltrem/users` |
| `0316_forms_waiting.sql` | `@oltrem/forms` |
| `0317_crm_came_from.sql` | `@oltrem/crm` |
| `0318_fieldjobs_units.sql` | `@oltrem/fieldjobs` |
| `0319_invoices_books.sql` | `@oltrem/invoices` |
| `0320_shipping_follow.sql` | `@oltrem/shipping` |
| `0321_crm_arrivals.sql` | `@oltrem/crm` |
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
| `1039_email_links.sql` | `@oltrem/email` |
| `1040_campaigns_welcome.sql` | `@oltrem/campaigns` |
| `1041_mail_share.sql` | `@oltrem/mail` |
| `1042_mail_late.sql` | `@oltrem/mail` |
| `1043_campaigns_list_part.sql` | `@oltrem/campaigns` |
| `1044_mail_rule_automate.sql` | `@oltrem/mail` |
| `1045_campaigns_rest.sql` | `@oltrem/campaigns` |
| `1046_mail_moved.sql` | `@oltrem/mail` |
| `1047_campaigns_design_subject.sql` | `@oltrem/campaigns` |
| `1048_mail_task.sql` | `@oltrem/mail` |
| `1049_campaigns_design_subject_all.sql` | `@oltrem/campaigns` |

| This client's migration |
|---|
| none yet |
