---
name: selar-meta-capi-audit
description: Audit and configure Meta Pixel + Conversions API (CAPI) setups for Selar stores and custom Next.js or WordPress landing pages with Event ID deduplication and high Event Match Quality (EMQ).
---

# Selar & Custom Web Meta Pixel + CAPI Audit Skill

When auditing or implementing Meta tracking for a creator store (Selar) or custom web funnel (`Next.js` / `WordPress`), enforce these rules:

1. **Single Central Pixel Rule (Selar):**
   - Selar supports only one active Meta Pixel per store; inserting a new Pixel ID overwrites the previous one.
   - Always share one Business Manager Dataset across multiple ad accounts via `Business Settings -> Data Sources -> Datasets -> Connected Assets`.

2. **Conversions API + Real Purchase Integrity:**
   - Always connect both Pixel ID and CAPI Access Token inside `Selar -> Integrations -> Facebook Pixel`.
   - Enable `Automatic Advanced Matching` inside Meta Events Manager Settings.
   - NEVER tag `"I have sent the money"` or bank-detail reveal buttons as `Purchase` inside Meta's Event Setup Tool; rely strictly on Selar's verified checkout `Purchase` events to protect ad optimization from non-paying clicks.

3. **Custom Web Server-Side CAPI Match Parameters (`EMQ 8.5+`):**
   - Send matching `event_id` on both client `fbq('track', eventName, data, { eventID })` and server CAPI requests for deduplication.
   - Hash normalized PII (`SHA-256` lowercase trimmed `em`, `ph` digits-only, `fn`, `ln`, `ct`, `st`, `country`, `external_id`).
   - Send **unhashed**: `client_ip_address`, `client_user_agent`, `fbc` (`_fbc` cookie), and `fbp` (`_fbp` cookie).

4. **Pre-Launch Verification:**
   - Verify browser pixel loading via Meta Pixel Helper.
   - Test Selar checkout using a **100% single-use coupon** via `Events Manager -> Test Events -> Website` rather than temporarily setting a live product price to zero.
