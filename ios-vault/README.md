# Ghost Vault iPhone prototype

A browser-based proof of concept intended for Safari testing. It is not yet a native iOS or Android app.

## Run
Open this folder through a static HTTPS host (for example, GitHub Pages) and visit it in Safari. Use two different 6–12 digit PINs. The private PIN opens the encrypted file list; the decoy PIN opens an empty screen.

## Prototype behavior
- Files are encrypted in the browser with AES-256-GCM.
- The encryption key is derived from the private PIN using PBKDF2-SHA-256 with a per-vault random salt.
- Encrypted file records are stored in the browser's IndexedDB.
- The decoy PIN opens an empty in-app screen.

## Important limitations
This is an early prototype, not a security-audited vault. Browser storage can be cleared, backed up, inspected by a compromised device, or removed by the operating system. A web app cannot reliably detect USB extraction, forensic tools, screenshots, or all attempts to access device data. It does not create a hidden iPhone profile, and it has no self-destruct feature. Do not use it for irreplaceable or highly sensitive files.

The next step for real deployment is a native app using iOS Keychain / Android Keystore, platform-protected file storage, secure lifecycle handling, and independent security review.