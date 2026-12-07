LAUNDRY SHOP MANAGER - FIREBASE SETUP PACKAGE

FILES
- index.html: app page
- icon-192.png / icon-512.png: app icons
- manifest.webmanifest and sw.js: installable PWA shell
- firestore.rules: Firestore rules for the current app data layout

GITHUB PAGES
1. Extract this ZIP.
2. In your GitHub repository, choose Add file > Upload files.
3. Upload the CONTENTS of this folder to the repository root (not the folder itself).
4. Commit changes to the main branch.
5. In Settings > Pages, use Deploy from a branch, main, /(root).
6. Wait for the Pages deployment to finish, then hard-refresh the site.

FIREBASE
1. In Firebase Console > Authentication > Sign-in method, enable Google and select a support email.
2. In Authentication > Settings > Authorized domains, add tmitchiko21-art.github.io.
3. In Firestore Database > Rules, replace the rules with the contents of firestore.rules and Publish.
4. Test first with a new test business and test data.

IMPORTANT LIMITATIONS
- This app stores the business records together in one Firestore document. The interface hides delete controls from staff, but Firestore rules cannot securely distinguish deletion of an item inside the shared records object from other edits. A technically skilled staff member could bypass the interface. Do not rely on this version for strict owner-only deletion.
- This version does not yet provide a tamper-resistant activity/audit log.
- Simultaneous edits by multiple staff may overwrite each other because records are saved as one shared document.
- Import the JSON backup into the correct business after signing in. A newly created business starts empty; the app deliberately does not copy browser-local records into a new business automatically, to avoid mixing data between businesses.
- Keep exporting backups. Test with sample data before using it for live business operations.
