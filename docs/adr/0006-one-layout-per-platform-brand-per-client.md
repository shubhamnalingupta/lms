# One shared UI for every Client; Clients change brand and features, not layout

Every **Branded App** runs the same custom UI. A **Client** customises its brand (name, logo, colours, font from an approved list, icon, splash screen) and switches features on or off, but never gets its own layouts or screens. With a small team, per-Client screens would each become a fork to maintain through every update, and they are hard to take away once a Client depends on them. Bespoke screens, if ever offered, are paid custom work outside the **Platform**.

## Consequences

- **Fixed at build time** (a store release is needed to change them): app name, icon, splash screen, bundle ID, and which Client Site the app points to.
- **Everything else is live:** stored on the **Client Site**, edited by the Client's admin in Frappe Desk, and fetched by the app on launch.
