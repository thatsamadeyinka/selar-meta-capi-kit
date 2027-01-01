# Selar Meta Pixel & Conversions API (CAPI) Setup Checklist
**Author:** Sam Adeyinka (`@thatsamadeyinka`) | [samadeyinka.com](https://samadeyinka.com)

Follow this exact flow step-by-step before spending a single naira or dollar on Meta Sales ads. Every step mirrors the exact sequence I use across my own digital products and client ad accounts.

---

## Phase 1: Create One Clean Dataset (Pixel) & Lock Permissions
- [ ] **1. Open Business Manager (`business.facebook.com`):** Go to **Business Settings -> Data Sources -> Datasets & Pixels**.
- [ ] **2. Create or Select One Central Pixel:** Click **Add** if no dataset exists yet, give it a clear brand name, and create it.
  - *Selar One-Pixel Rule:* Your Selar store supports only **one active Meta Pixel at a time** (adding a new Pixel overwrites the old one). Keep one central Pixel and share it across all your ad accounts instead of splitting data across multiple Pixels.
- [ ] **3. Assign People (Admin Access):** Under the Dataset's **People** tab, add yourself and grant **Full Control (Manage Dataset)** so you never hit silent permission errors later.
- [ ] **4. Assign Ad Account (Connected Assets):** Under **Connected Assets**, link the exact Ad Account(s) that will run ads to your Selar store.

---

## Phase 2: Generate Your CAPI Access Token & Match Parameters
- [ ] **5. Open Events Manager:** Click **All Tools -> Events Manager**, then select **Datasets** on the left sidebar and pick your newly created Pixel.
- [ ] **6. Start Manual CAPI Integration (Token + Blueprint):** Scroll down on your Dataset **Settings** or **Overview -> Add Events -> Setup new integration -> Conversions API -> Setup -> Set up manually -> Next -> Conversions API and Meta Pixel -> Next -> Start CAPI setup -> Continue**.
- [ ] **7. Select Key Events:** Pick the core funnel events for your offer: `ViewContent`, `AddToCart`, `InitiateCheckout`, `Purchase` (and `CompleteRegistration`, `Lead`, or `Search` when running on a custom website).
- [ ] **8. Toggle High-Impact Customer Information & Deduplication Parameters:** For each event, make sure these exact fields are switched ON so your Event Match Quality (`EMQ`) hits `8.5+`:
  - `Event ID` (critical for Pixel + Server CAPI deduplication)
  - `Email`
  - `First Name` & `Last Name`
  - `Phone`
  - `City` & `Country` (recommended)
  - `External ID`
  - `Client IP Address - Do Not Hash`
  - `Client User Agent - Do Not Hash`
  - `Click ID (fbc) Cookie - Do Not Hash`
  - `Browser ID (fbp) Cookie - Do Not Hash`
  - *(Note: Only leave `messaging_channel` and `page_id` checked if you are tracking Click-to-WhatsApp / Messenger sales; for web checkouts, focus on `IP`, `User Agent`, `fbc`, `fbp`, `Event ID`, and PII fields above.)*
- [ ] **9. Review, Finish & Generate Access Token:** Click **Continue -> Review Setup -> Finish** (or generate the token directly under **Settings -> Conversions API -> Generate access token**) and save that token somewhere safe immediately.
- [ ] **10. Enable Automatic Website Matching:** Under Events Manager **Settings**, ensure **Turn on automatic advanced matching** is toggled ON.

---

## Phase 3: Connect Pixel + CAPI to Selar Safely
- [ ] **11. Open Selar Integrations:** Log into your Selar Dashboard, click the top menu, go to **Integrations -> Facebook Pixel + Conversion API**.
- [ ] **12. Paste Credentials:** Paste your **Dataset / Pixel ID** into the Pixel ID field, toggle ON **Enable Conversion API**, and paste your **CAPI Access Token** cleanly.
- [ ] **13. Save & Confirm:** Click **Update Pixel** and confirm the success notification shows.
- [ ] **14. Critical Reality Check (What Fires on Selar vs. Custom Sites):**
  - On **Selar**, pasting your Pixel ID + CAPI Token causes Selar's servers to automatically fire **4 fixed commerce events** (`PageView`, `AddToCart`, `InitiateCheckout`, and `Purchase`).
  - **NEVER** use Meta's Event Setup Tool to tag *"I have sent the money"* as a `Purchase` event; anyone tapping that button without paying poisons Meta's AI optimization with fake buyers and causes duplicate reporting.
  - On **custom websites** (Next.js, WordPress, custom landing pages), your server endpoint must send all 10 parameters from Step 8 plus matching `event_id` values alongside `fbq(...)`.

---

## Phase 4: Verify Live Events Before Launching Ads
- [ ] **15. Install Meta Pixel Helper (Chrome):** Open your live Selar product page and confirm your Pixel ID turns green with `PageView` firing cleanly.
- [ ] **16. Create a 100% Free Single-Use Coupon on Selar:** Do **not** drop a live paid product price to `₦0` just to test; a coupon lets you run an end-to-end real checkout on your actual product URL without risking accidental free public purchases.
- [ ] **17. Run Meta `Test Events`:** Go back to **Events Manager -> Datasets -> Test Events -> Confirm your website's events are set up correctly -> Website**, paste your **Selar product URL**, and hit **Open Website**.
- [ ] **18. Complete Checkout With Your 100% Coupon:** Trigger `ViewContent`, `AddToCart`, `InitiateCheckout`, and finish checkout cleanly with your coupon. Return to the **Test Events** tab to confirm every browser event fired immediately and check **Events Manager Overview** (`15–30 minutes` later) to confirm server CAPI events and Deduplication look healthy.

---

## Phase 5: Launch the Right Sales Campaign
- [ ] **19. Campaign Objective:** Create a **Sales** campaign (never Traffic for digital product sales).
- [ ] **20. Ad Set Conversion Settings:** Set Conversion Location to **Website**, pick your connected **Selar Pixel**, set Conversion Event to **`Purchase`**, and keep placements focused on **Mobile only** if selling to mobile-first social audiences.

---

**Ready to scale your Meta Ads & digital products too?**
- Free Meta Ads & Digital Products Mentoring Group: [Join on WhatsApp](https://chat.whatsapp.com/LKfzXs7L75j9twX1snY9VH)
- Free AI Video Creation & Editing Masterclass: [samadeyinka.com/ai-video-masterclass](https://samadeyinka.com/ai-video-masterclass)
- WhatsApp: `+234 816 164 6027` | Email: `samknowsfunnels@gmail.com` (Alt: `mailsam@samadeyinka.com`)
