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
| `0011_email.sql` | `@oltrem/email` |
| `0020_campaigns.sql` | `@oltrem/campaigns` |
| `0043_email_outcomes.sql` | `@oltrem/email` |
| `0044_campaigns_donotmail.sql` | `@oltrem/campaigns` |
| `0045_email_senders.sql` | `@oltrem/email` |
| `0046_campaigns_sender.sql` | `@oltrem/campaigns` |
| `0047_email_templates.sql` | `@oltrem/email` |
| `0048_email_lists.sql` | `@oltrem/email` |
| `0049_campaigns_engine.sql` | `@oltrem/campaigns` |
| `0050_campaigns_watch.sql` | `@oltrem/campaigns` |
| `0052_email_written.sql` | `@oltrem/email` |
| `0053_email_signatures.sql` | `@oltrem/email` |
| `0054_email_template_uses.sql` | `@oltrem/email` |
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
