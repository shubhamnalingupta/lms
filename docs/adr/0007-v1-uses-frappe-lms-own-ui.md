# v1 uses Frappe LMS's own UI; the custom Expo app moves to v2

For v1, **Learners** use Frappe LMS's built-in web interface, re-branded per **Client** (logo, colours), at learn.techiegigs.com. The Android and iOS apps are a thin wrapper around that same interface, shipped as an update to the existing TechieGigs listings (ADR 0004). Gamification stays, kept light: it reuses Frappe's built-in streaks and badges, and the custom Frappe app adds XP and a leaderboard. We chose the fastest route to a working **Platform** over a custom UI; the custom gamified Expo app (ADR 0001) becomes v2.

## Consequences

- **Upstream UI improvements now reach us for free.** The flip side is that our UI changes are limited to what Frappe's interface lets a separate app add: sidebar links, our own pages and toasts. Deep in-app gamification waits for v2.
- **App Store risk.** Apple guideline 4.2 rejects apps that are only a repackaged website, so the wrapper needs some native value, such as push notifications. Whether that is enough is open research.
- **Video protection is weaker in v1.** The in-app Learner watermark from the Bunny decision needs either a custom player page or Bunny's own features.
