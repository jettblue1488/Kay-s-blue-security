# Ghost Vault iPhone prototype

A browser-based proof of concept intended for Safari testing. It is not yet a native iOS or Android app.

## Run
Open this folder through a static HTTPS host (for example, GitHub Pages) and visit it in Safari. Set three different 6–12 digit PINs. The private PIN opens the encrypted file list; the decoy PIN opens an empty screen; the duress PIN clears the app’s encrypted file store and removes the private/duress unlock records, then shows the decoy screen.

## Prototype behavior
- Files are encrypted in the browser with AES-256-GCM.
- The encryption key is derived from the private PIN using PBKDF2-SHA-256 with a per-vault random salt.
- Encrypted file records are stored in the browser's IndexedDB.
- The decoy PIN opens an empty in-app screen.\n- The duress PIN clears the app’s IndexedDB file store and replaces the vault configuration with decoy-only unlock data. The phone and app remain usable.

## Important limitations
This is an early prototype, not a security-audited vault. Browser storage can be cleared, backed up, inspected by a compromised device, or removed by the operating system. A web app cannot reliably detect USB extraction, forensic tools, screenshots, or all attempts to access device data. It does not create a hidden iPhone profile. The duress wipe is best-effort logical deletion of this browser app’s stored records, not a certified forensic erase: flash storage, browser backups, device backups, caches, or prior copies may retain recoverable data. Do not rely on it as a guaranteed self-destruct mechanism. Do not use it for irreplaceable or highly sensitive files.

The next step for real deployment is a native app using iOS Keychain / Android Keystore, platform-protected file storage, secure lifecycle handling, and independent security review.