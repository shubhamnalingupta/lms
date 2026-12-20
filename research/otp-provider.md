# Which SMS or WhatsApp provider sends login OTPs?

Research for issue #19. Date: 2026-12-20. Context: white-label LMS on Frappe (Frappe LMS plus our custom app, Frappe `version-16`), passwordless phone-OTP login for learners in India.

## Recommendation for v1

**MSG91, SMS only, behind a small `phone_login` module in our app.** Frappe keeps the OTP and session logic, and MSG91 only delivers the code. Add WhatsApp later through MSG91 as the first channel, with SMS as fallback.

Why:
- It is Indian and built for DLT. You register the DLT template ID against the template in the MSG91 panel. MSG91 also publishes the DLT steps.
- Its OTP pricing page is public and in INR. WhatsApp is billed at Meta's rate with no markup, so adding WhatsApp later does not mean switching provider.
- Twilio Verify costs about $0.05 per verification plus the SMS fee. At Indian volumes that is several times MSG91's price.
- Meta Cloud API directly is the cheapest WhatsApp route. But it is WhatsApp only, so we would still need an SMS provider for fallback and for learners without WhatsApp. That is two integrations for v1.
- Gupshup is a capable alternative (SMS and WhatsApp). It loses on public, current India pricing: I found none.

Blocking prerequisite, whichever provider we pick: **a DLT Principal Entity, a header and an OTP content template must be approved before any SMS reaches an Indian number.** Start this now. It takes days to weeks (see the DLT section).

## Verification status

The cloud session's network blocked direct fetches of `developers.facebook.com`, `msg91.com`, `docs.msg91.com`, `twilio.com` and `trai.gov.in`. Claims about those sites come from search-engine extracts of the official pages (URLs cited) and are marked **[search extract]**. Re-check prices on the live page before committing. The Frappe source **was** read directly from `github.com/frappe/frappe` at branch `version-16` **[verified]**.

## 1. What Frappe already has (verified from source)

| Piece | File | Reusable for passwordless? |
|---|---|---|
| SMS Settings doctype: generic HTTP gateway (URL, message/receiver param names, static params, headers-as-params, GET/POST/JSON) | `frappe/core/doctype/sms_settings/sms_settings.py` (`send_sms`, `send_request`, `get_headers`) | **Yes, as the transport.** MSG91's plain send-SMS API fits it, with the DLT template ID as a static parameter. One settings record per site, so on a site-per-client setup each client gets its own sender. |
| 2FA by SMS | `frappe/twofactor.py` (`authenticate_for_2factor`, `process_2fa_for_sms`, `send_token_via_sms`) | **No, not as a login flow.** It runs inside `LoginManager.authenticate` *after* the password check (`frappe/auth.py` ~L161, `should_run_2fa` then `authenticate_for_2factor` then `confirm_otp_token`) and caches `_pwd`. It is a second factor, not passwordless. |
| `send_token_via_sms` hook | `twofactor.py` L296: `frappe.get_hooks("send_token_via_sms")` and the last hook wins | Useful: our app can route Frappe's own SMS 2FA (for staff) through MSG91 too. |
| OTP message template | `twofactor.py` `get_rendered_otp_message`, System Settings `otp_sms_template`, default `"Your verification code is {{otp}}"` | The text must match the DLT-approved template character for character, so set `otp_sms_template` to the approved text. |
| Passwordless pattern to copy | `frappe/www/login.py`: `send_login_link` / `login_via_key` (email magic link). Puts a random key in Redis with a TTL, then `frappe.local.login_manager.login_as(user)`, under `@rate_limit(limit=..., seconds=3600)` | **This is the template for phone OTP.** Replace "email a link" with "SMS a 6-digit code", and the key with `(phone, otp)`. |
| Rate limiter | `frappe/rate_limiter.py` `rate_limit(key=, limit=, seconds=, ip_based=True, user_based=False)`, Redis-backed | Use it on both endpoints (see section 7). |

What our app needs to add, roughly two whitelisted guest methods:
1. `send_login_otp(mobile)`: normalise to +91, look up User by `mobile_no`, create a code with `secrets` or `pyotp`, cache it for 5 minutes with an attempt counter, and send it through the provider.
2. `verify_login_otp(mobile, otp)`: compare, delete the cache entry, then `login_manager.login_as(user)`.

Whether to auto-create learners on first OTP is a product decision. I did not check whether Frappe LMS already ships a phone-login feature: **unverified**, check `frappe/lms` before building.

If we use MSG91's own OTP API (send, verify, retry) instead of generating codes ourselves, MSG91 holds the code and we only call verify. Either way works. Generating the code ourselves keeps one code path across providers and channels.

## 2. TRAI DLT (applies to every SMS provider in India)

- Steps per TRAI: register as a **Principal Entity (PE)**, get a **header** (sender ID) assigned, register the **content template**, and pass PE ID, header and template ID to the operator with each message. Source: TRAI "advice to senders", https://trai.gov.in/advice-to-senders **[search extract]**.
- OTP SMS is a "service implicit / transactional" template using an alphanumeric 6-character header. Indian operators add a 2-letter prefix to the header. Source: Twilio India SMS guidelines, https://www.twilio.com/en-us/guidelines/in/sms **[search extract]**.
- Since late 2024, TRAI requires the **PE to Telemarketer chain** to be declared and bound (logger mode from 1 Nov 2024, rejection of undeclared chains from about 1 Dec 2024). Messages with URLs, APKs or callback numbers that are not whitelisted are blocked (enforced from 1 Oct 2024 per PIB). Sources: TRAI Direction 28-10-2024 https://trai.gov.in/sites/default/files/Direction_28102024.pdf, Direction 20-08-2024 https://trai.gov.in/sites/default/files/Direction_20082024.pdf, PIB https://pib.gov.in/PressReleasePage.aspx?PRID=2068980 **[search extract; exact enforcement date differs between press sources]**. Impact for us: whichever provider we pick must be bound as the telemarketer on our PE's chain, and the OTP template must contain no URL.
- Timelines. TRAI publishes no official turnaround; these come from operator and vendor docs and are **unverified**: entity 3 to 7 business days (BSNL up to 5 to 10), header about 24 h to 3 days, template 1 to 7 days, plus up to 5 to 7 days for cross-portal sync. Twilio adds 10 business days of its own provisioning on top. Sources: Infobip DLT doc https://www.infobip.com/docs/essentials/asia-registration/dlt-registration, Exotel https://developer.exotel.com/docs/sms-support/dlt-entity-registration, Twilio help https://help.twilio.com/articles/21162166457755 **[search extract]**. **Plan for 2 to 3 weeks end to end.**
- WhatsApp does not go through DLT. It needs a Meta Business account, a verified WABA phone number, and an approved authentication template.

## 3. Cost per OTP (INR)

| Route | Price | Source | Status |
|---|---|---|---|
| MSG91 OTP over SMS, India | Tiered: ₹0.25/SMS at 5,000 down to ₹0.18 at about 8.5 lakh; worked example ₹0.20 + 18% GST | https://msg91.com/in/pricing/otp | [search extract] |
| WhatsApp authentication, India (Meta rate card) | ₹0.115 per delivered message (per-message pricing since 1 Jul 2025; volume tiers apply) | https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/ ; same figure on https://msg91.com/in/pricing/whatsapp | [search extract; Meta page not fetched] |
| WhatsApp authentication-international (India) | ₹2.4971; applies to *eligible* India-based businesses only after a per-account start date (rate raised 1 Apr 2026) | https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/authentication-international-rates/ | [search extract]. **Check our WABA's `auth_international_rate_eligibility` field: if it applies, WhatsApp costs about 10x SMS.** |
| MSG91 WhatsApp | Meta rate passed through, no markup; failed WhatsApp not billed; SMS fallback billed at the SMS rate | https://msg91.com/in/pricing/whatsapp | [search extract] |
| Twilio Verify | $0.05 per *successful* verification + channel fee per attempt (India SMS fee not confirmed; a Twilio CSV shows 0.0682, currency unclear) | https://www.twilio.com/en-us/verify/pricing | [search extract] |
| Gupshup | Self-serve page shows India 0.0025 USD/SMS (undated, probably not the enterprise DLT route). No current WhatsApp auth INR figure found | https://stag-smapi.gupshup.io/developer/sms-overview | [search extract; likely stale] |

Meta also requires Indian businesses to move WhatsApp billing to INR by end of 2026. From 1 Jan 2027, non-INR accounts of eligible customers stop delivering (third-party report https://montymobile.com/blogs/whatsapp-business-api-pricing-in-india-inr-rates-gst-and-the-2026-currency-migration-deadline). **Unverified against Meta.**

## 4. Delivery speed, reliability, fallback

- No provider publishes India latency SLAs that I could verify. **Unverified:** treat claims like "OTP in 3 seconds" as marketing.
- WhatsApp authentication templates come in three types: `copy_code` (all platforms), `one_tap` (Android, needs package name and signature hash), `zero_tap` (Android, must also define one-tap and copy-code fallbacks). Code expiry is 1 to 90 minutes. No URLs, media or emojis; parameters are capped at 15 chars. One-tap and zero-tap matter only for a native Android app; for our web LMS use `copy_code`. Source: https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/authentication-templates/authentication-templates **[search extract]**. An older Gupshup doc said the newer auth template was not supported for Indian businesses. That is probably obsolete, but **unverified**.
- Fallback, WhatsApp then SMS: MSG91 bills SMS fallback separately (above), so it has fallback built in. Exact OTP-API parameters were not confirmed. **Unverified.** MSG91's legacy retry endpoint supports `retrytype=voice|text`. Source: https://api.msg91.com/apidoc/sendotp/retry-otp.php **[search extract]**. Simplest for us: our `send_login_otp` tries channel A, and the user's "resend via SMS" button calls channel B. We keep our own code, so channels are interchangeable.

## 5. Python/HTTP usability from Frappe

All candidates are plain HTTPS + JSON with a key in a header, so `requests` (already a Frappe dependency) is enough. No SDK needed.
- **MSG91:** `authkey` header. OTP send, verify and retry endpoints, plus a newer OTP widget API (POST, `reqId`). Template created in the panel with an `##OTP##` placeholder. Source: https://docs.msg91.com/otp , https://docs.msg91.com/otp-widget **[search extract]**. Its plain SMS API can also go through Frappe's SMS Settings with no code.
- **Twilio Verify:** two calls (create verification, check verification), with Twilio holding the code. Twilio says Verify "will automatically take care of all applicable registrations" (https://www.twilio.com/docs/api/errors/30018), but I found **no doc confirming a pre-registered DLT sender for Verify in India**. Its Programmable SMS needs our own DLT data emailed to Twilio, then about 10 business days.
- **Meta Cloud API:** Graph API `POST /{phone-number-id}/messages` with a template; needs WABA setup and Business verification.
- **Gupshup:** separate products (Enterprise SMS, WhatsApp partner API); auth template API supports `COPY_CODE` / `ONE_TAP`. Source: https://docs.gupshup.io/docs/authentication-template **[search extract]**.

## 6. Per-client sender IDs (white-label resale)

The DLT rule that drives this: a **header belongs to the PE that registered it**, and the template sits under that PE. The PE is the brand the learner sees.

Options:
1. **Each client registers its own DLT PE, header and template**, and binds our provider (MSG91) as telemarketer on its chain. Each client's Frappe site holds that client's sender ID and template ID in its own SMS Settings (or our app's settings). Correct branding, and compliance is the client's. Cost: each client spends 2 to 3 weeks on DLT before launch.
2. **One PE (SmartOwls) with a neutral header for all clients.** Fastest, but the SMS shows SmartOwls' header, not the client's brand. Do not put the brand in a `{#var#}` of a shared template: TRAI has told operators to curb misuse of headers and template variables (https://www.deccanherald.com/amp/story/india/crackdown-on-pesky-telemarketers-trai-asks-telcos-to-curb-misuse-of-msg-headers-content-templates-3157217) **[search extract]**.
3. **Provider sub-accounts / reseller panel** (MSG91 and Gupshup both market reseller programmes) only split billing and credit. **They do not remove the need for each client's own DLT PE if the client wants its own header.** Whether MSG91 sub-accounts can each carry a different PE: **unverified**, ask MSG91 sales.

On WhatsApp the same rule applies: the sender is a WABA phone number with a display name, so per-client branding means a WABA per client (one Business Manager can hold several).

Suggested v1: option 2 (SmartOwls' PE and header) for launch, with option 1 offered to clients who want their own brand later. The provider config lives per site, so switching needs no code change.

## 7. Rate limiting and abuse protection (SMS pumping)

Passwordless OTP endpoints are guest-callable and cost money per call, so they are a target for SMS pumping. Minimum for v1, all doable with Frappe built-ins:
- `@frappe.rate_limit` on `send_login_otp`, per IP (for example 5 per hour, same default as email-link login) **and** a second limit keyed on the mobile number (for example 3 per 15 minutes, 10 per day). Use the `key=` argument for the mobile.
- `verify_login_otp`: at most 5 attempts per issued code, then invalidate it. Rate limit per IP.
- Accept only Indian mobiles (`+91` with 10 digits starting 6 to 9). This blocks international pumping, which is the expensive kind.
- Only send to numbers that already exist as Users (enrolled learners), at least for v1. This alone stops most abuse.
- Codes expire after 5 minutes (Frappe's 2FA SMS default `token_expiry` is 300 s). Compare in constant time, delete after use, and never return the code in a response.
- Set a daily spend cap or low-balance alert in the provider panel. Twilio Verify has built-in "Fraud Guard"; MSG91 has OTP-level limits in its panel. **Both unverified**, I could not fetch the pages.

## Comparison summary

| | MSG91 | Gupshup | Twilio Verify | Meta Cloud API | Frappe built-in |
|---|---|---|---|---|---|
| SMS (India, DLT) | Yes, native | Yes | Yes, but extra 10-day Twilio provisioning; Verify-India DLT unclear | No | Transport only (SMS Settings) |
| WhatsApp auth | Yes, Meta rate pass-through | Yes | Yes (channel) | Yes, cheapest | No |
| Public INR price | Yes | Not found | USD, about $0.05 + fee | Yes (₹0.115) | n/a |
| Passwordless flow | OTP API or our code | Our code | Verify API | Our code | Copy `login_via_key` pattern |
| v1 fit | **Best** | Alternative | Too expensive for India | Phase 2 channel | Reuse pieces |

## Open questions
1. Is our WABA (once created) eligible for the authentication-international rate? That decides whether WhatsApp is cheaper or 10x dearer than SMS.
2. Can MSG91 sub-accounts each bind a different client PE and header? (Ask sales.)
3. Does Frappe LMS already have mobile-number login or signup we should hook into?
4. Whose DLT PE do we launch under: SmartOwls or the first client?
