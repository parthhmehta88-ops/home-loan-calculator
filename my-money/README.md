# My Money — Phase 1

Private, offline-first iPhone PWA.

## Deployment
This app is kept in the `my-money/` subfolder so the existing Home Loan Calculator at the repository root is not changed.

URL (when GitHub Pages is enabled for this repository):
`https://parthhmehta88-ops.github.io/home-loan-calculator/my-money/`

## Privacy design
- Application code only is hosted in the public repository.
- No financial documents or transaction data are sent to a server.
- No third-party scripts, fonts, analytics, or APIs are loaded.
- Local vault verification is encrypted with AES-GCM using a PIN-derived key (PBKDF2).
- The encryption key exists only in page memory while unlocked.
- The service worker caches only the local application shell and refuses cross-origin requests.

## Phase 1.1 security foundation
- A random 256-bit data-encryption key encrypts the local vault payload with AES-GCM.
- The data key is wrapped by a PIN-derived key; changing the PIN re-wraps the same data key.
- Encrypted backups are protected with a separate password using PBKDF2-SHA256 and AES-GCM.
- Backup creation and restore run locally in the browser. Backup files are not transmitted to GitHub or another server.
- Backups should be stored securely and the backup password kept separately. My Money cannot recover a forgotten backup password.

## Important Phase 1 limitations
- The dashboard currently displays empty/zero states; no transactions or card balances are fabricated.
- Phase 1 establishes the encrypted local vault and app shell. Financial records, statement import, OCR, reminders, and backup/restore are future phases.
- If the PIN is forgotten, the encrypted vault cannot be recovered. A future backup feature must be tested before real financial data is entered.
- iOS may evict website storage. Keep an encrypted export backup once that feature is implemented.
- This is a prototype, not yet security-audited. Do not enter real financial information until security and recovery testing is complete.

## Local development
Serve this folder over HTTPS or localhost. Service workers and Web Crypto require a secure context.
