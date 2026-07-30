# Are You Going to College Tomorrow?

College attendance tracker — a simple, privacy-minded web app for students to mark whether they will attend classes the next day and to view a live roll call summary for the group.

This repository contains a single-page HTML app (index.html) that uses the Firebase Firestore real-time database to store and show responses for a target date (by default the next calendar day).

## Features

- Mark "I'm Coming" or "Skipping" for tomorrow's classes.
- Real-time summary and list of student responses (Attending / Skipping).
- Stores each student's name and USN (unique student number) keyed by USN to avoid duplicate entries.
- Saves the student's name and USN to localStorage for convenience in the browser.

## How it works

- The app computes the target date as "tomorrow" in YYYY-MM-DD format and listens to the Firestore collection `attendance/<date>/responses`.
- Each response document is written using the student's USN as the document ID and contains:
  - name: Full name
  - usn: USN (uppercased)
  - status: `YES` or `NO`
  - updatedAt: ISO timestamp of last update

## Setup (Local + Firebase)

1. Copy or fork this repository and open `index.html` in a browser for a quick demo (no build step required).

2. Firebase (recommended for live use):
   - Create a Firebase project at https://console.firebase.google.com/
   - Enable Firestore in the project and set appropriate rules for your use case (see Security below).
   - Replace the `firebaseConfig` object in `index.html` with your project's configuration.

3. Open `index.html` in a modern browser that supports ES modules and the Firebase Modular SDK (Chrome, Firefox, Edge, Safari).

## Security & Privacy

- The demo code writes directly to Firestore from the client. That is convenient but not secure for production — configure Firestore rules or use Firebase Authentication to restrict writes.
- Consider these rule ideas:
  - Require authentication for writes (Firebase Auth) or issue short-lived tokens from a trusted backend.
  - Validate USN format and limit the size of name/status fields in Firestore rules.
- The app intentionally stores only minimal data: name, USN, status, and timestamp. If you require anonymity, remove the `name` or use hashed identifiers.

## Customization

- Date selection: currently the app always targets tomorrow. You can change `getTomorrowDateString()` or replace it with a UI date-picker to allow arbitrary dates.
- Status labels and badges are inlined in `index.html` CSS — modify colors and text as needed.
- To avoid exposing your Firebase API key and project ID in the client, proxy writes through a small backend (for example a Cloud Function) that enforces additional validation.

## Troubleshooting

- If the attendance list doesn't update, open DevTools console for Firestore or network errors.
- Ensure your Firebase project ID and API key are correct and Firestore is enabled.

## License

MIT — add a LICENSE file if you plan to publish this project.

---

If you'd like, I can also:
- Add a CONTRIBUTING section and a sample Firestore security rules file;
- Add a date-picker to select an arbitrary date;
- Move Firebase initialization into a separate config file and add environment tips.

Tell me which of these you'd like and I'll make the changes.