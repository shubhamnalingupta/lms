# Ship the new TechieGigs app as an update to the existing store listings

TechieGigs already has a live app on the App Store and Play Store. The new **Branded App** reuses the same bundle ID / package name and ships as an update, so existing **Learners** upgrade in place and the listings keep their ratings, reviews and installs. Two listings can't be merged later, so a fresh listing was rejected.

## Consequences

We need the current Android signing key or Play App Signing access (an upload-key reset via Google if lost), and the cutover must carry over existing **Learner** accounts so the update doesn't log everyone out into an empty app.

## Update: the listings belong to Smartowls

The current app is a Smartowls white-label, and Smartowls publishes it under its own developer accounts. This ADR therefore depends on Smartowls transferring both listings to TechieGigs' own Apple and Google developer accounts, which both stores support with conditions. We request the transfer before building. If it isn't agreed by the time the app is ready to submit, we publish new listings under TechieGigs' accounts, and the old app points Learners to the new one until it is retired.
