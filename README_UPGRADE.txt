LAUNDRY SHOP MANAGER - FIREBASE CLOUD SYNC PREVIEW

Included files
- index.html: original app with Google sign-in, business workspace setup, invitations, and Firestore cloud sync added
- firestore.rules: Firestore security rules for business/member/invitation/data access
- manifest.webmanifest, sw.js, icons: original PWA files

IMPORTANT BEFORE PUBLISHING
1. Keep your existing live site and backup. Do not delete the current repository contents until you have tested this package.
2. In Firebase Console > Authentication > Settings > Authorized domains, confirm tmitchiko21-art.github.io is listed.
3. In Authentication > Sign-in method, enable Google.
4. In Firestore Database > Rules, replace the rules with firestore.rules and Publish.
5. Upload ALL files in this folder to the ROOT of your GitHub repository, replacing index.html and sw.js only after preserving the old version/backup.
6. Open https://tmitchiko21-art.github.io/laundry-shop-manager/ and sign in with Google.
7. The first account creates a business. The owner can invite staff by the exact Google account email; share the displayed Business ID with them. Staff sign in with that invited Google account and enter the Business ID.

DATA MODEL LIMITATION IN THIS PREVIEW
The current app's data is synchronized as one Firestore document per business. Firestore documents have a 1 MiB size limit. Keep product photos small and export backups regularly. This is a first cloud-sync upgrade, not a full production audit-log implementation. It does not yet provide a tamper-proof activity history or granular per-record permissions. Staff who are members can write the shared records document; do not treat this as a compliance-grade audit system. Existing local records are not automatically migrated to cloud; use the app's Import Backup after creating your business, then the next save syncs the records.

SECURITY
The Firebase web config in index.html is client configuration, not a service-account secret. Firestore Rules enforce signed-in business membership. Never publish a Firebase service-account key.
