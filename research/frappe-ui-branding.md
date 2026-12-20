# How far can Frappe LMS's own UI be branded and lightly gamified?

Research for issue #15. Answered from source, not docs.

- **frappe/lms** at tag `v16.8.0` (`85fd526c`, 2026-12-16), the latest stable tag. Prior research used `main@adb19c73`; spot checks below agree with it.
- **frappe/frappe** at branch `version-16` (`ecba56a1`, 2026-12-18).
- Paths are relative to each repo. `lms:` = frappe/lms, `frappe:` = frappe/frappe.
- **Verified** = read in source. **Inferred** = follows from source but not run on a bench. **Unverified** = no primary source reached.

## TL;DR

1. **No-fork branding is narrow.** In the learner SPA you can change three things: brand name, sidebar logo and favicon, all stored in Website Settings. Colours, fonts, `theme-color` and the layout are compiled into the bundle. The SPA page is standalone HTML, so Website Theme, `head_html`, `web_include_css/js` and Website Script **never reach `/lms`**.
2. **Everything around the SPA brands fully.** The login and signup pages, Frappe web pages, emails and the certificate PDF can all be branded without a fork.
3. **One escape hatch, untested.** A custom app can register a `page_renderer` hook that renders LMS's `_lms.html` and injects a `<link>`/`<script>`. That would let us retheme frappe-ui's CSS variables and add widgets such as toasts or an XP chip. It is a hook, not a fork, but it couples us to LMS internals.
4. **Gamification that already exists:** a 🔥 streak chip and dialog on Home (weekends do not break a streak), badges ("Achievements") on the profile About tab, and live updates to the notification count. There is a heatmap API, but no SPA component calls it. There is no XP and no leaderboard.
5. **Video:** Bunny Stream is a first-class embed (`/play/<lib>/<id>` URL → `player.mediadelivery.net/embed/...`), with watch tracking and skip-prevention. A per-learner watermark overlay is **not possible without a fork or the escape hatch**. The editor's block list is fixed, and the Embed block refuses same-host URLs.

## 1. Per-site branding

### 1a. What the SPA reads (verified)

| Thing | Source of truth | Where it shows | Code |
|---|---|---|---|
| Brand name | Website Settings `app_name` | Sidebar header title (falls back to "Learning" if the value is empty or `"Frappe"`), `<title>`, PWA manifest, email subjects | `lms:frontend/src/components/Sidebar/UserDropdown.vue` (`appName`), `lms:lms/www/_lms.py` `get_context`, `lms:lms/lms/api.py` `get_pwa_manifest` |
| Sidebar logo | Website Settings `banner_image` (the admin UI also writes `app_logo`) | Sidebar header (falls back to `LMSLogo`) | `UserDropdown.vue` `#prefix` slot; `lms:frontend/src/components/Settings/BrandSettings.vue` `getFieldsToSave` |
| Favicon | Website Settings `favicon` → default `/assets/lms/frontend/favicon.png` | `<link rel=icon>` | `lms:lms/www/_lms.py`, `lms:frontend/index.html` |
| PWA icon | Website Settings `app_logo` | Installed app icon | `lms:lms/lms/api.py` `get_app_logo_icons` |
| SEO meta | LMS Settings `meta_description`, `meta_image`, `meta_keywords` | `<meta>`/OG tags | `lms:lms/www/_lms.py` `get_meta` |
| Sidebar items | LMS Settings `sidebar_items` (LMS Sidebar Item) | Left nav | §2c |
| Text direction / language | LMS Settings `text_direction`, user language | `<html dir/lang>` | `_lms.py` `get_boot` |

**Where admins edit this.** Admins set these in the SPA itself under **Settings → Customization → Branding**: Brand Name, Brand Logo and Favicon, written to Website Settings via `frappe.client.set_value` (`lms:frontend/src/components/Settings/settings.ts`, `BrandSettings.vue`). The first-run setup also calls `lms.lms.onboarding.save_brand` (`lms:lms/lms/onboarding.py`). All of it is per-site, because it is stored in the database.

`get_branding` (`lms:lms/lms/api.py`) also returns `footer_logo`, but no SPA component renders it (verified by grep).

### 1b. What does NOT reach the SPA (verified)

`lms:frontend/index.html` is built to `lms/www/_lms.html` (`lms:frontend/vite.config.js` `indexHtmlPath`). It is a full HTML document that contains `</body>`. Frappe wraps a www page in the base template only when the source has no `{% extends %}` **and no `</body>`** (`frappe:frappe/website/page_renderers/template_page.py` `set_properties_from_source`). So `/lms/*` gets **none** of the following, all of which `frappe:frappe/templates/base.html` and `includes/head.html` inject:

- Website Theme CSS (`theme.theme_url`), so Website Theme colours and fonts have no effect on the SPA.
- Website Settings `head_html`, `brand_html`, navbar and footer templates, `banner_html`, `copyright`.
- `web_include_css` / `web_include_js` from *any* app's hooks. LMS itself sets `web_include_js = []` (`lms:lms/hooks.py`).
- Website Script (`website_script.js`) and Google Analytics from Website Settings.

**Colours and theme.** The SPA uses the frappe-ui Tailwind preset (`lms:frontend/tailwind.config.js` → `presets: [frappeUIPreset]`, `frappe-ui@1.0.0-rc.1` in `frontend/package.json`) and frappe-ui's CSS variables, for example `--surface-base` and `--outline-gray-*` (`lms:frontend/src/index.css`).

- **No LMS Settings field controls colour, theme or font.** The full field list of `lms:lms/lms/doctype/lms_settings/lms_settings.json` was checked.
- The learner can only toggle light/dark/system. That choice is stored in localStorage (`lms:frontend/src/utils/theme.ts`).
- `theme-color` meta is hard-coded to `#FFFFFF` / `#171717` (`index.html`, `get_pwa_manifest`).

**Fonts:** these come from frappe-ui's `style.css`, which is bundled. Which font family frappe-ui ships was *unverified* in this checkout, because node_modules are not installed.

### 1c. Surfaces outside the SPA: fully brandable (verified unless marked)

**Login and forgot-password (`/login`).**
- The page extends `templates/web.html` (`frappe:frappe/www/login.html`), so Website Theme (custom SCSS), `head_html`, `web_include_*` and the navbar/footer all apply.
- The logo comes from Website Settings `app_logo`, then Navbar Settings `app_logo`, then the hook (`frappe:frappe/core/doctype/navbar_settings/navbar_settings.py` `get_app_logo`). The name comes from Website Settings `app_name` (`frappe:frappe/www/login.py`).
- The SPA always sends users to `/login?redirect-to=…` (`lms:frontend/src/utils/login.ts`).

**Signup form.**
- `signup_form_template` takes the **last** hook value (`frappe:frappe/www/login.py`). LMS sets `lms.plugins.show_custom_signup`, which picks `lms/templates/signup-form.html` when LMS Settings `custom_signup_content` ("Signup Consent HTML") or `user_category` is set (`lms:lms/plugins.py`).
- A custom app installed after LMS can override the whole signup form with its own hook. *Inferred:* `frappe.get_hooks` concatenates in app install order.
- LMS Settings also has `disable_signup`.

**Email templates.** There are three paths:
1. **Email Template doctype, chosen in LMS Settings → Email Templates.** Covers `certification_template`, `batch_confirmation_template` (per batch: LMS Batch `confirmation_email_template`) and `payment_reminder_template`, plus legacy mentor templates. Code: `lms:lms/lms/doctype/lms_certificate/lms_certificate.py` `send_mail`, `lms_batch_enrollment.py`, `lms_payment.py`. Per-site, fully editable.
2. **Hard-coded Jinja files** in `lms:lms/templates/emails/*.html`, 22 files: course interest, day-1 next step, progress reminder, published course/batch notices, live-class and batch reminders, job emails and others. They are rendered via `get_template("templates/emails/<name>.html")` (`frappe:frappe/utils/jinja.py` `get_email_from_template`). The Jinja loader searches `reversed(get_installed_apps())` (`_get_jloader`), so **a custom app installed after LMS can shadow any of these files** by shipping `templates/emails/<same name>.html`. *Inferred, not run.* This applies to every site the app is installed on. Per-site variation must come from DB values inside the template.
3. **Wrapper.** Every email is wrapped in `frappe:frappe/templates/emails/standard.html`, with `brand_logo` = Email Account `brand_logo` or Website Settings `app_logo` and `brand_name` = Website Settings `app_name` (`frappe:frappe/email/email_body.py`). The footer comes from the Email Account. This is per-site.

**Certificate.**
- LMS Certificate `template` is a Print Format. The default is a Property Setter `default_print_format`, or else the first Print Format for LMS Certificate (`lms_certificate.py` `get_default_certificate_template`).
- The stock `Certificate` print format (`lms:lms/lms/print_format/certificate/certificate.json`) is standard Jinja with hard-coded CSS (`#0089FF` border, Inter font). It reads Website Settings `banner_image` and `app_name`.
- To brand it, create a new custom Print Format per site and set it as the default.
- `/courses/<course>/<certificate_id>` redirects to the PDF of that format (`lms:lms/www/certificate.py`).

**Frappe web pages / custom www routes:** fully themed by Website Theme (see §2c).

**Custom domain.**
- This is standard Frappe/bench (or Frappe Cloud → Domains, which the SPA links to in `settings.ts` "Frappe Cloud → Domains"). Nothing LMS-specific blocks it.
- The SPA base path (`/lms`) is configurable only **bench-wide** via `lms_path` in `common_site_config.json`, read once at import (`lms:lms/hooks.py` `get_lms_path`).
- LMS Settings `default_home` ("Make LMS the default home") sets the landing page.

### 1d. Cannot change without a fork (or the §2b escape hatch)

- The SPA's colour palette, accent colour, fonts, radii and dark/light tokens.
- The `theme-color` meta, PWA splash images and the `LMSLogo` fallback.
- Layout and copy in the SPA: "Hey, {name} 👋", streak wording, and the "Learning" label used when `app_name` is empty.
- Which built-in pages and tabs exist, for example the Profile tabs About and Certificates.
- Adding any component inside the SPA.
- The Bunny/YouTube player chrome inside lessons.
- Frappe/LMS strings can be changed per site via the **Translation** doctype (standard Frappe). The SPA loads translations from `frappe.translate.get_boot_translations` or `lms.lms.api.get_translations` (`_lms.py`). *Inferred:* this works for copy tweaks in the site language. Not tested.

## 2. Gamification surfaces

### 2a. What the SPA already shows a learner (verified)

| Surface | Route / component | Backend |
|---|---|---|
| 🔥 Streak chip (count) top-right of Home, hidden for admins | `/lms` → `lms:frontend/src/pages/Home/Home.vue` | `lms.lms.api.get_streak_info` |
| Streak dialog "Learning Consistency": current and longest streak, "weekends don't break your streak" | `lms:frontend/src/pages/Home/Streak.vue` | `get_streak_info`. A streak counts any day with a row in LMS Course Progress, Quiz, Assignment or Programming Exercise Submission, skipping Sat/Sun (`lms:lms/lms/api.py` `fetch_activity_dates`, `calculate_streaks`) |
| "Achievements" badge grid: image, ×count, hover card with description, issue date, share to LinkedIn/Twitter | `/lms/user/:username` (About tab) → `lms:frontend/src/pages/ProfileAbout.vue` | `lms.lms.api.get_badges`; LMS Badge + LMS Badge Assignment |
| Certificates tab | `/lms/user/:username/certificates` → `ProfileCertificates.vue` | LMS Certificate |
| Certified Participants directory | `/lms/certified-participants` | — |
| Course progress bar, live-updated on lesson complete | `lms:frontend/src/pages/Lesson.vue` (`socket.on('update_lesson_progress')`) | `course_lesson.py` `publish_realtime(... user=member)` |
| Notification bell / unread count, live | `lms:frontend/src/components/Sidebar/AppSidebar.vue` (`socket.on('publish_lms_notifications')`) | Any **Notification Log** change → `lms.lms.utils.publish_notifications` (`doc_events` in `lms:lms/hooks.py`) |
| Home lists: My Courses / My Batches / Upcoming Live Classes | `lms:frontend/src/pages/Home/StudentHome.vue` | — |

**Not shown:**
- **Heatmap.** `lms.lms.api.get_heatmap_data` exists, but no SPA file calls it at v16.8.0 or at `adb19c73` (grep). The only "heatmap" in the frontend is a course-funnel chart for instructors.
- **XP, points, levels, leaderboard.** None exist.

**Badges are rule-driven without code.** LMS Badge has `reference_doctype`, `event` (New / Value Change / Manual Assignment), `condition` (Python expression via `frappe.safe_eval`), `user_field` and `grant_only_once` (`lms:lms/lms/doctype/lms_badge/lms_badge.py`). They are evaluated on every doc `on_change` (`doc_events["*"]`).

- Badges can therefore be keyed to a **custom app's doctype**, for example an "XP Ledger" row.
- Admins edit them in SPA Settings → Course Configuration → Badges / Badge Assignments.
- Award is silent: it creates no Notification Log (the `lms_badge_assignment.py` and `award()` code were checked). A custom app can add one with a `doc_events` hook on `LMS Badge Assignment.after_insert`. That would bump the bell live.

### 2b. Injecting custom JS/CSS into the SPA

- **No supported path (verified).** There is no LMS Settings field for custom CSS or JS. `web_include_js/css`, Website Theme and `head_html` do not reach `_lms.html` (§1b).
- **Dead legacy hooks.** `lms_lesson_page_extension` / `PageExtension` and `profile_tabs` (`lms:lms/plugins.py`, commented in `hooks.py`) are legacy Jinja-era hooks that nothing reads any more (grep).
- **Unused batch fields.** LMS Batch `custom_script` / `custom_component` exist in the doctype JSON, but the SPA never renders them (grep).
- **Escape hatch (inferred, untested).** `page_renderer` hooks are tried **before** the built-in renderers (`frappe:frappe/website/path_resolver.py` `resolve`, `get_custom_page_renderers`). `/lms/*` resolves to the endpoint `_lms` via `website_route_rules`.
  - A custom app could add `page_renderer = ["ourapp.renderers.BrandedLMS"]`: a `TemplatePage` subclass with `can_render` → `self.path == "_lms"`, whose `render()` calls `super().render()` and inserts `<link rel=stylesheet href=/assets/ourapp/lms-theme.css>` and `<script src=/assets/ourapp/lms-extras.js>` before `</head>`/`</body>`.
  - LMS's own `SCORMRenderer` only claims `scorm/` paths (`lms:lms/page_renderers.py`).
  - **What it enables:** per-site CSS overriding frappe-ui CSS variables (colours, fonts), plus vanilla JS that can open its own socket.io listener and show toasts or an XP chip.
  - **Risks:** it depends on `_lms.html` markup and frappe-ui class names, which change between LMS releases; `@cache_html` behaviour must be checked; and it is unsupported. Treat it as a v1.5 option, not v1.

### 2c. Sidebar links to a custom app page (verified)

LMS Sidebar Item `item_type` is one of `Built-in`, `Web Page`, `Route` or `External` (`lms:lms/lms/doctype/lms_sidebar_item/lms_sidebar_item.json`, validated in `lms:lms/lms/sidebar.py`). An icon is required for non-built-ins.

- **Built-in** must be a `name1` known to the `standard_sidebar_items` hook. The hook comment says the "JavaScript entry of the same name1 says what it is", so a custom app **cannot** add a working Built-in without SPA code.
- **Route** takes a path starting with a single `/` on the same site, for example `/xp` served from the custom app's `www/xp.html` or `www/xp.py`. **Web Page** links a Web Page doc. **External** takes any http(s) URL, opened in a new tab unless `open_in_new_window = 0`.
- **How it navigates.** `lms:frontend/src/components/Sidebar/SidebarLink.vue` renders non-router targets as a plain `href`. Clicking leaves the SPA with a **full page load**.
- **What the page looks like.** It is a normal Frappe website page (`{% extends "templates/web.html" %}`). It gets the Website Theme, Website Settings navbar/footer and `web_include_*`: the "website" look, not the SPA look.
- To look native, the custom app can ship its own small frappe-ui/Vue bundle on that route, or style its Jinja page with Website Theme SCSS to approximate frappe-ui. A Desk page (`/app/...`) is possible too, but it is Desk UI and learners (Website Users) cannot open Desk.
- **Return path.** There is no SPA sidebar on that page, so it needs a "Back to courses" link to `/lms`.
- Admins configure it in SPA Settings → Customization (`sidebarSettingsPage` in `settings.ts`).

### 2d. Realtime toast possibilities (verified)

The SPA's socket listeners are limited to the following (grep for `socket.on`):

| Event | Effect | Code |
|---|---|---|
| `publish_lms_notifications` | Reload the unread count; no toast | `AppSidebar.vue` |
| `update_lesson_progress` | Refresh progress/outline | `Lesson.vue` |
| `new_discussion_topic` | Discussions UI updates | `Discussions.vue` |
| `publish_message`, `update_message`, `delete_message` | Discussions UI updates | `DiscussionReplies.vue` |

- The SPA does **not** handle Frappe's desk `msgprint`/`eval_js` realtime events. So `frappe.publish_realtime("msgprint", …)` from a custom app shows nothing.
- **Best no-fork "toast":** insert a **Notification Log** for the learner, for example "+10 XP · Badge earned". The bell count updates live and the item appears in the notifications panel. It is not a pop-up toast.
- A real toast needs the §2b hatch.

## 3. Video

### 3a. How lessons embed external video (verified)

- **Lesson content is Editor.js JSON.** The tool list is fixed in `lms:frontend/src/utils/index.js` (`getEditorTools`: heading, list, upload, table, assignment, program, markdown, paragraph, codeBox, embed, inline tools).
- **Unknown block types.** A block type with no registered tool renders "This content is not available" (`lms:frontend/src/utils/unknownBlock.ts`). **A custom app cannot register an Editor.js block** without a fork.
- **Embed services:** youtube, vimeo, cloudflareStream, **bunnyStream**, codepen, aparat, github, Google Slides/Drive/Docs/Sheets, codesandbox. There is no generic iframe service.
- **Bunny regex:** `^https://(iframe.mediadelivery.net|video.bunnycdn.com|player.mediadelivery.net)/play/<libId>/<videoId>$`. It becomes `https://player.mediadelivery.net/embed/<libId>/<videoId>` in a plain `<iframe allowfullscreen>`.
  - The regex is anchored with `$` and allows **no query string**. So Bunny token-auth parameters (`?token=&expires=`) cannot be pasted. Even if they could, they would be stored statically in the lesson JSON.
- **Bunny playback tracking.** `lms:frontend/src/utils/bunnyStreamPlayer.ts` drives Bunny via the player.js postMessage protocol. It feeds watch time (LMS Video Watch Duration) and `prevent_skipping_videos` / `enforce_video_completion` from LMS Settings (`videoSkipGuard.ts`).
- **Embed safety.** `SafeEmbed` (`lms:frontend/src/utils/safeEmbed.ts`) frames only http(s) URLs whose hostname differs from the current site. **An Embed cannot iframe a page of our own custom app on the same host.**
- **Uploads and legacy fields.** Uploaded files (mp4/webm/mov/…) play in Plyr with in-video quizzes (`upload.ts`, `VideoBlock.vue`). The legacy `youtube` field and `{{ Video }}`/`{{ Embed }}` macros are converted (`lessonMacros.ts`).

### 3b. Per-learner watermark overlay

- **Inside the SPA lesson page: not possible without a fork or the §2b hatch (verified).** There is no extension point in `Lesson.vue` and no custom block. With the hatch, injected JS could absolutely position a semi-transparent "name · email · timestamp" div over each `iframe[src*="mediadelivery.net"]`.
  - This is a deterrent only. It can be removed in devtools, and it does not survive fullscreen of the iframe, because the overlay is outside the iframe. *Inferred.*
- **Custom app page.** A `/watch/<lesson>` www route in the custom app can render the Bunny iframe with a signed token generated server-side per request, plus an overlay. A lesson can only link to it, not embed it, because of the same-host block.
  - It could sit on a **different subdomain**, for example `video.<client-domain>`. That passes the hostname check, but the URL still has to match a service regex, which only a real Bunny or Vimeo URL does. So it cannot be embedded either. A link from the lesson body or a sidebar Route item is the practical path.
- **Bunny-side features (unverified).** These are token authentication, a library-level watermark baked in at encode time (static, not per learner) and MediaCage DRM. `docs.bunny.net` was not reachable from this session (network allowlist). The LMS code only cites `https://bunny.net/docs/playback-control-api`. **Verify before relying on any Bunny feature.**

## What a v1 learner will see (stock LMS + Website Settings branding, no fork)

1. **`/login`.** Frappe login with our logo (Website Settings `app_logo`), our name, and Website Theme colours and fonts. Signup is optional (LMS Settings `disable_signup`), with consent HTML (`custom_signup_content`). Files: `frappe:frappe/www/login.html`, `lms:lms/plugins.py`.
2. **`/lms` Home.**
   - The sidebar header shows our logo (`banner_image`) and brand name; the subtitle is the learner's name (`UserDropdown.vue`).
   - The main area shows "Hey, {name} 👋", the 🔥 streak chip and streak dialog, then My Courses, My Batches and Upcoming Live Classes (`Home.vue`, `Streak.vue`, `StudentHome.vue`).
   - The colours are frappe-ui grey/neutral (not ours), with a light/dark toggle in the user menu.
3. **Sidebar.** It shows the built-ins we leave visible (home, search, notifications, courses, programs, batches, certifications, …; `lms:lms/hooks.py` `standard_sidebar_items`). It can also show our own Route/Web Page/External links, for example "My XP" → custom app page (full page load, website look).
4. **Course / lesson pages.** Bunny, YouTube or Vimeo video in the stock iframe, progress bar updating live, quizzes and assignments, completion rules from LMS Settings → Progress. There is no watermark. Files: `Lesson.vue`, `lms:frontend/src/utils/index.js`, `bunnyStreamPlayer.ts`.
5. **Notifications bell.** Live count. Our custom app can post "+XP" or "badge earned" items as Notification Log (`AppSidebar.vue`, `lms:lms/lms/utils.py` `publish_notifications`).
6. **Profile `/lms/user/<username>`.** About (bio + **Achievements** badge grid with share buttons) and Certificates tabs. Badges come from LMS Badge rules, which can target our custom doctypes (`ProfileAbout.vue`, `lms_badge.py`).
7. **Certificate PDF.** Our custom Print Format, with logo and name from Website Settings (`lms:lms/lms/print_format/certificate/certificate.json` is the template to copy).
8. **Emails.** The Frappe wrapper with our logo, name and Email Account footer. Certificate, batch-confirmation and payment-reminder bodies are editable per site. The other LMS emails are stock text unless the custom app shadows `templates/emails/*.html`.
9. **Browser tab / PWA.** Our favicon and `app_name` title, our `app_logo` as the PWA icon, and a white or near-black `theme-color` (not ours).

**Not in v1 without the §2b hatch:** brand colours or fonts inside `/lms`, pop-up toasts, an XP counter or leaderboard inside the SPA, a heatmap, and a per-learner video watermark.
