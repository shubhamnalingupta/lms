# The Branded App talks only to our custom Frappe app, never to Frappe LMS directly

Frappe LMS stays unmodified (no fork). Everything we add (XP and streaks, missing endpoints, push, Client config) lives in a separate custom Frappe app installed on each **Client Site**. That app is also the **only** API the **Branded App** calls: it wraps the LMS endpoints we use. The LMS API is internal, undocumented and changes often. Calling it directly would mean an **Upstream** update can break a screen, and fixing it would need a new store build for every **Client**. With the wrapper, the break is in one place on the server and gets fixed there.

## Consequences

- Upstream is taken as tagged stable releases only, pinned per Client Site.
- Updates run monthly, and right away for security fixes.
- Each update arrives as a bot PR, reviewed by Claude against the endpoints and events we depend on, and must pass contract tests on staging.
- Rollout is TechieGigs first, then the other Clients a week later.
- Fixes to LMS itself are sent to Frappe as PRs, never kept as a fork.
