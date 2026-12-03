# zentho-site

Public pages for the Zentho Android app (`com.zentho.zentho`), served by GitHub Pages from the root of `main`.

Plain static HTML. No trackers, no external scripts, and no external fonts.

## URLs

- https://michaelady.github.io/zentho-site/
- https://michaelady.github.io/zentho-site/privacy.html
- https://michaelady.github.io/zentho-site/delete-account.html
- https://michaelady.github.io/zentho-site/disclaimer.html

The privacy policy is dated 3 December 2026.

## Contact email

The source pages do not name a contact email. They point at the developer email on the Google Play listing. Every page here uses the placeholder **PLACEHOLDER_CONTACT_EMAIL**. Replace that token with the Play listing address before you submit the listing.

## Source

Wording follows `web/privacy.html`, `web/delete-account.html`, and `docs/play-data-safety.md` on `michaelady/PersonalFinanceTracker`, branch `cursor/encrypted-accounts-sync-5f24`. The app uses optional Firebase Authentication, stores only ciphertext in Cloud Firestore, encrypts the ledger on the device, and does not hold or move money.
