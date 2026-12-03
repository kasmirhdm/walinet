# WaliNet WhatsApp Center — implementation plan

## Decision
- Dedicated new WhatsApp number.
- Hybrid means WaliNet dashboard/backend plus the official Meta WhatsApp Cloud API.
- Do not run an unofficial WhatsApp Web session as an automatic fallback on this number.

## Existing project fit
- Repository: `kasmirhdm/walinet`.
- Existing app uses Supabase.
- Customer table: `public.pelanggan`; phone field: `nomor_hp`.
- Payment table: `public.pembayaran`.
- Tenant isolation uses `owner_id` linked to Supabase Auth.
- The migration is additive and does not rewrite existing billing data.

## Architecture
1. WaliNet frontend: settings, templates, queue, consent and message history.
2. Supabase Postgres: channel metadata, consent, outbox queue and delivery log.
3. Supabase Edge Functions: enqueue/send, Meta webhook receiver and status updates.
4. Meta WhatsApp Cloud API: official messaging transport.
5. Billing events: H-3 reminder, due notice, payment confirmation, suspension, reactivation and outage notice.

## Anti-ban / compliance controls
- Send only to customers who explicitly opted in to WhatsApp notifications.
- Support opt-out and suppress opted-out numbers.
- Use approved templates for business-initiated messages outside the customer service window.
- Separate utility notices from marketing messages.
- Queue and pace sends; use idempotency keys to prevent duplicate reminders.
- Retry temporary errors with backoff; do not retry permanent recipient/policy errors.
- Pause or reduce sending when quality, template or account status deteriorates.
- Store access tokens and app secrets only as Supabase Edge Function secrets.
- Verify Meta webhook signatures and process events asynchronously.

## Proposed Indonesian Utility templates
- `tagihan_h3`: reminder before due date.
- `tagihan_jatuh_tempo`: due date notice.
- `pembayaran_berhasil`: payment receipt.
- `layanan_terisolir`: service status notice.
- `layanan_aktif_kembali`: service restored.
- `gangguan_jaringan`: outage/maintenance notice.
All templates must be submitted to Meta and approved before use.

## Rollout
1. Apply `supabase/migrations/202612040001_whatsapp_center.sql`.
2. Create a Meta Business Portfolio, WhatsApp Business Account and app; register the new number.
3. Store a permanent system-user token and phone number ID as Edge Function secrets.
4. Configure and verify the Meta webhook callback.
5. Submit Utility templates for approval.
6. Connect billing events to the outbox queue.
7. Test with staff numbers, then a small opted-in customer cohort.
8. Enable scheduled reminders only after delivery status, deduplication and opt-out tests pass.

## Deployment status
This branch contains the database foundation and implementation plan only. No Meta number, WABA, token, webhook or production deployment has been configured.
