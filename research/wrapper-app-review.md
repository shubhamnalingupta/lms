# Can a Frappe web-UI wrapper app pass App Store and Play review?

Research for issue #14. Researched 2026-12-20.

**Setup:** v1 ships the Android and iOS apps as a thin shell around Frappe LMS's own Vue web UI
(e.g. `learn.techiegigs.com`). It goes out as an update to the existing store listings, with the same
bundle ID and package name.

**Short answer:** Google Play is low risk. Apple is a real risk under 4.2, and you cannot remove it,
only reduce it. Ship with Expo (`react-native-webview`). Add a native tab bar, native push, a native
offline screen, deep links and in-app account deletion. For v1, use the web UI's email/password
login, not Google sign-in.

Notation: **[P]** means I read the primary source. **[S]** means search-result snippets or third-party
sources, which I did not check against the primary page. **[U]** means unverified, inferred, or my
own judgement.

Sandbox note: this session's network blocked `support.google.com`, `play.google.com`,
`developers.google.com`, `docs.expo.dev`, `capacitorjs.com` and `docs.bunny.net`. Where those
were the owning source, I read the docs' source on GitHub instead (Expo, Capacitor, Bubblewrap,
Frappe), or marked the claim [S]. Before relying on the Google Play wording, re-check it on the live
Play Policy Center.

---

## 1. Store rules

### Apple App Review Guidelines [P]
Source: https://developer.apple.com/app-store/review/guidelines/

- **4.2 Minimum Functionality:** "Your app should include features, content, and UI that elevate it
  beyond a repackaged website. If your app is not particularly useful, unique, or 'app-like,' it
  doesn't belong on the App Store."
- **4.2.2:** "Other than catalogs, apps shouldn't primarily be marketing materials, advertisements,
  web clippings, content aggregators, or a collection of links."
- **4.2.3(i):** the app must work without another app installed.
- **4.0 intro:** "Apps that stop working or offer a degraded experience may be removed from the
  App Store at any time." This matters because the app depends on a live Frappe site.
- **4.8 Login Services:** an app that uses a third-party login such as Google Sign-In for the user's
  primary account must also offer an equivalent login. That login must limit data collection to
  name and email, allow a private email, and not track for ads. It is not required if the app
  "exclusively uses your company's own account setup and sign-in systems". It is also not required
  for an education app that "requires the user to sign in with an existing education or enterprise
  account". A public course platform probably does not qualify for that exemption [U].
  **Consequence:** if Google sign-in is in the iOS app, you also need Sign in with Apple or an
  equivalent. Email/password only is exempt.
- **5.1.1(v):** "If your app supports account creation, you must also offer account deletion within
  the app." Frappe LMS sign-up inside the web view counts as account creation [U]. The app needs a
  reachable delete-account path.
- **3.1.1 In-App Purchase:** "access to premium content" bought inside the app must use IAP. Outside
  the US storefront, apps may not link to other purchase methods. Inside the US storefront, links and
  buttons are allowed (3.1.1(a), 3.1.3). **If Frappe LMS's paid-course checkout (Razorpay/Stripe)
  shows inside the iOS app, expect a 3.1.1 rejection.** Hide or disable paid enrolment in the iOS
  shell, or limit the link-out to the US storefront [U, design judgement].
- **2.5.2:** apps may not download code "which introduces or changes features or functionality of
  the app". Loading the website is web content and is generally allowed. Do not use the web view to
  add new native capabilities after review [U].
- **2.5.6:** web browsing must use WebKit. `react-native-webview` and Capacitor use WKWebView on iOS,
  so they comply [U, standard knowledge].

**What reviewers accept in practice.** Apple publishes no list of native features that satisfy 4.2
[P: the guideline text has none]. What I found:
- Rejection text quoted by developers says features "such as push notifications, Core Location, and
  sharing do not provide a robust enough experience". Push alone is not enough. [S: vendor blog
  quote, and Apple Dev Forums thread 825080, "Repeated 2.3.1(a) + 4.2 rejection after adding more
  native features"]
- Forum threads show apps rejected even after they added native features (e.g. threads 835821 and
  835422). Approval depends on the app as a whole. [S]
- Apple Dev Forums thread 829592 asks exactly this question for a WKWebView PWA wrapper and has no
  answer from Apple staff. [P]
- My conclusion [U]: what moves the needle is making the app feel native. That means native
  navigation chrome (a tab bar), native push that opens the right screen, a designed offline state
  instead of a browser error, universal links, and no browser-looking UI (no URL bar, no
  "open in Safari" exits, no pinch-zoomed desktop pages). The LMS content itself (courses, progress,
  quizzes, the light gamification) also helps more than a marketing-site wrapper would. Write
  App Review notes that list the native features and give a demo account.

**Update vs new app:** an update to an existing listing is reviewed against the same guidelines
[U]. If the current live app is fully native, the reviewer may notice the regression to a web view.
That does not lower the bar.

### Google Play [S]
I could not open the live policy pages, so this is from search snippets:
- Spam policy, *Webviews and Affiliate Spam*: Play does not allow apps whose primary purpose is
  driving affiliate traffic, or "providing a webview of a website without permission from the
  website owner or administrator." [S: Play Console Help / Developer Policy Center snippets]
  **You own the site, so this clause is met.**
- *Minimum / Limited Functionality*: apps with only limited functionality and content are not
  allowed. [S]
- Families policy, if children are a target audience: "Your app must not merely provide a webview
  of a website…" [S, support.google.com/googleplay/android-developer/answer/9893335]
- Android Developers Blog, Oct 2020, *Common policy violations*: webview apps whose primary purpose
  is "driving traffic rather than providing engaging app experiences" are "webview spam" and are
  removed. [S]
- **Assessment [U]:** an own-site LMS wrapper with native push and navigation is low risk on Play.
  If the listing targets children, the Families clause applies, so check the target-audience setting.

---

## 2. Wrapper approaches compared

| Concern | Expo + react-native-webview | Capacitor (remote `server.url`) | TWA / Bubblewrap |
|---|---|---|---|
| iOS app | Yes | Yes | **No. Android only.** iOS would need a second stack. |
| Loading the remote Frappe site | Supported use case | `server.url` is documented as "**not intended for use in production**" [P] | The whole point; site must pass PWA install criteria and Digital Asset Links [P] |
| Push | `expo-notifications` gives native FCM/APNs device tokens or Expo push tokens [P] | `@capacitor/push-notifications` uses FCM on Android; iOS returns APNs token [P] | Web push via Chrome "notification delegation" (`enableNotifications`) [P]; needs the site's own web push |
| Google sign-in | Must leave the web view: `WebBrowser.openAuthSessionAsync` (ASWebAuthenticationSession / Custom Tabs) [P] | Same problem; needs a system-browser plugin [U] | Works, because it is real Chrome [P: content "rendered by the user's browser"] |
| Email/password cookies | Persist in the web view's default store; `sharedCookiesEnabled` on iOS [P] | Persist in WKWebView / Android WebView [U] | Shared with Chrome [P] |
| Fullscreen video / iframes | `allowsFullscreenVideo` (Android), `allowsInlineMediaPlayback` (iOS) [P] | Native web view defaults [U] | Chrome behaviour [U] |
| `<input type=file>` | Supported; iOS needs camera/photo usage strings or it crashes [P] | Supported [U] | Chrome behaviour [U] |
| Block screen capture | `expo-screen-capture`: Android FLAG_SECURE; iOS screenshot and recording protection [P] | Needs a plugin [U] | Host app can't touch the web content's window [P]; FLAG_SECURE probably not possible [U] |
| Keep bundle ID / signing key | `ios.bundleIdentifier` / `android.package` and existing keystore via `credentials.json` [P] | Native projects, set directly [U] | `--signingKeyPath` existing keystore [P] |
| OTA updates | EAS Update (JS/assets only) [P]; web UI updates server-side anyway | Live web content; Capgo/Appflow [U] | Web content updates server-side |

### Detail and sources

**Google OAuth in web views.** Google blocks its OAuth endpoint in embedded web views (Android
WebView, WKWebView) with `disallowed_useragent`, enforced from 30 Sept 2021. The fix is the system
browser, Custom Tabs, or ASWebAuthenticationSession / SFSafariViewController. [S: Google Developers
Blog, "Upcoming security changes to Google's OAuth 2.0 authorization endpoint in embedded webviews",
June 2021. I could not reach developers.google.com.]
The hard part for Frappe [U]: social login done in the system browser sets the Frappe `sid` cookie
**in the browser, not in the app's web view**. A working flow needs a server-side handoff. Frappe
redirects to `yourapp://auth?token=<one-time>`, then the app opens
`/api/method/<custom>.exchange?token=…` in the web view, which sets `sid`. That is custom Frappe code
and not in stock LMS. With 4.8 it is also the reason to **drop Google sign-in from v1 mobile**.
In TWA, Google login just works, but that is Android only.

**Expo (`react-native-webview`).** Source: react-native-webview `docs/Reference.md` and
`docs/Guide.md` on GitHub [P].
- iOS file upload needs `NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription` and
  `NSMicrophoneUsageDescription`. Android "File uploads do not require storage permissions".
- `mediaPlaybackRequiresUserAction` defaults to true. Inline playback on iOS needs
  `allowsInlineMediaPlayback` and `playsinline`. Android fullscreen needs `allowsFullscreenVideo`.
- Bunny Stream iframe embeds need `allowfullscreen` and `allow="…fullscreen"` on the iframe
  [U; docs.bunny.net was unreachable]. Test fullscreen on a real iPhone.
- The web page can talk to native code through `window.ReactNativeWebView.postMessage`, but only if
  `onMessage` is set. Use this for push-token registration and logout.
- `expo-web-browser`: on iOS, use `openAuthSessionAsync` for auth, because SFSafariViewController
  does not share cookies with Safari [P, expo/docs/pages/.../webbrowser.mdx].
- `expo-screen-capture` [P, package source `ios/ScreenCaptureModule.swift`, `src/ScreenCapture.ts`]:
  Android sets FLAG_SECURE ("preventing it from appearing in screenshots or from being viewed on
  non-secure displays", developer.android.com). On iOS it "prevents screen recordings and
  screenshots… iOS 11+ (recordings) and iOS 13+ (screenshots)". It does this by putting a black
  overlay on screen while `UIScreen.isCaptured` is true, plus a secure-canvas layer for screenshots.
  iOS has **no public FLAG_SECURE equivalent**, so the screenshot trick is best-effort [U]. The
  robust option for video is DRM (FairPlay) on the video host [U].
- Signing: EAS accepts your existing Android keystore and iOS cert/profile through
  `credentials.json` [P, expo docs `app-signing/existing-credentials.mdx`]. On Play, the upload must
  be signed with the listing's current **upload key** (Play App Signing) [U]. Find out who holds it
  before writing any code.
- OTA: EAS Update ships JS/assets "in between app store submissions" [P]. In a wrapper, almost all
  UI lives on the Frappe server anyway, so OTA matters little.

**Push and Frappe.** Source: `frappe/frappe` `frappe/push_notification.py` (develop) [P].
- Frappe's relay client calls a central relay (`notification_relay.api.*`) at
  `frappe.conf.push_relay_server_url`. It registers device tokens as `fcm_token` through whitelisted
  `frappe.push_notification.subscribe(fcm_token, project_name)`. Sending is
  `PushNotification(project).send_notification_to_user(user_id, title, body, link=…)`.
- **The relay speaks FCM tokens.** Android gets one natively. On iOS, Expo's
  `getDevicePushTokenAsync` and Capacitor's plugin return an **APNs** token [P, Capacitor README;
  Expo notifications docs say "FCM (for Android) and APNs (for iOS)"]. So iOS needs the Firebase
  Messaging SDK (e.g. `@react-native-firebase/messaging`) to get an FCM token, with your APNs key
  uploaded to Firebase [U, standard FCM setup].
- Frappe HR docs say the relay is for **Frappe Cloud** sites (v15+). Self-hosted users report needing
  `push_relay_server_url`, and the relay app was not public at the time [S, docs.frappe.io/hr/push-notification
  and discuss.frappe.io threads]. Check which one applies to `learn.techiegigs.com`.
- I found no call to `PushNotification` in `frappe/lms` `lms/lms/utils.py` or `lms/hooks.py`
  [P, grep of those two files only]. LMS creates `Notification Log` entries, but nothing turns them
  into mobile push. **A small custom hook is needed** (`Notification Log` `after_insert` →
  send push).
- Simpler alternative [U]: skip the relay. Store Expo push tokens in a custom DocType and send through
  Expo's push API from a Frappe hook. Expo push covers both stores with one token type.

**Capacitor.** `server.url`: "Load an external URL in the Web View. This is intended for use with
live-reload servers. **This is not intended for use in production.**" [P, `ionic-team/capacitor`
`cli/src/declarations.ts`]. A remote-site wrapper is off-label for Capacitor. Push plugin: FCM on
Android, and on iOS it posts the raw APNs `deviceToken` [P, `capacitor-plugins/push-notifications`
README].

**TWA / Bubblewrap.** Source: developer.android.com Trusted Web Activities page and Bubblewrap
CLI README [P]. Content is "rendered by the user's browser… run fullscreen". "The host app doesn't
have direct access to web content… cookies and localStorage". It needs Digital Asset Links
(`bubblewrap fingerprint generateAssetLinks`) and the PWA install criteria. It can sign with an
existing keystore (`--signingKeyPath`) and supports notification delegation. It is **Android only**,
and you can't apply FLAG_SECURE to Chrome's window [U]. Frappe LMS does register a service worker
(`VitePWA` in `frontend/vite.config.js`, `manifest: false`) [P]. You would need to provide a web
manifest for TWA.

---

## 3. Recommendation for v1

**Use Expo (managed workflow, prebuild) with `react-native-webview` for both stores.** One codebase,
same bundle ID and package name, existing signing keys through `credentials.json`. It is the only
option of the three that is both supported for remote content and covers iOS.

Minimal native feature set to give Apple 4.2 a fair chance [U: judgement based on §1]:
1. **Native bottom tab bar** (Courses, My Learning, Notifications, Profile) that drives web view
   routes. Hide the web UI's own sidebar and header on mobile with an injected CSS class.
2. **Native push** (FCM on Android; FCM through Firebase iOS SDK, or Expo push) plus a Frappe hook on
   `Notification Log`. Tapping a notification deep-links to the lesson.
3. **Native offline / error screen** with retry, instead of the web view's error page.
4. **Universal links / App Links** for `learn.techiegigs.com/lms/...`.
5. **Login:** Frappe's email/password form inside the web view; the cookie persists. **No Google
   sign-in in v1**, which avoids both `disallowed_useragent` and 4.8.
6. **In-app account deletion** path (5.1.1(v)).
7. **iOS: hide paid checkout** or limit it to the US storefront (3.1.1).
8. Screen-capture block with `expo-screen-capture` on lesson screens (FLAG_SECURE on Android,
   best-effort on iOS).
9. External links (non-LMS domains) open in the system browser. No in-app URL bar.
10. Review notes: a demo account plus a list of the native features above.

Even with all of this, a 4.2 rejection is possible [S: forum reports]. Plan for one round of review
appeal or extra native screens. Expo lets you replace a tab with a native screen later without
changing approach. Android/Play risk is low.

**Open questions for the team:**
- Who holds the Play upload key and the iOS distribution cert for the existing listings?
- Is the current live app native? If so, reviewers will see a regression.
- Is `learn.techiegigs.com` on Frappe Cloud (relay available) or self-hosted?
- Are paid courses sold in-app?
