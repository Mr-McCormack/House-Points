# Royal House Points

A family points board. The tablet shows the gem hourglasses; a parent unlocks with a PIN to award and spend points.

- Data is stored in Firebase Firestore under `houses/<family key>`. The key is only in the family link (`?h=...`), not in this repo.
- `firebase-config.js` holds the Firebase web settings. `firestore.rules` holds the database rules to paste into Firebase.
- Pages ask search engines not to list them (`noindex`).
