# blonote-legal
terms and political privacy app 


# BloNote Platinum — Legal, Privacy & Security Overview

**Developer:** Cafe Bar Tech (`andredodf`)  
**App ID:** `com.andredodf.blonote`  
**Contact:** `andrealvesantunes@gmail.com`  
**Last Updated:** December 2026

---

## 1. Privacy Policy Summary
BloNote Platinum is designed as a **local-first, Zero-Knowledge** note-taking application. Notes, checklists, voice recordings, images, documents, and encryption keys are stored locally on the user's device rather than on developer-controlled servers.

- **Local Encryption:** Local databases are encrypted with **SQLCipher (AES-256)** and attached media/documents use **AES-256 GCM** local sealing.
- **Credentials & Recovery:** Master Passwords are never stored in plain text by the developer and cannot be recovered by support if lost without a locally generated Recovery Code.
- **Permissions:** Uses only permissions required for active features (such as Camera, Microphone, Biometrics, and Notifications/Exact Alarms) without broad media/storage permissions (`READ_MEDIA_*` / `READ_EXTERNAL_STORAGE`).
- **Google Services & Drive:** Free versions may show ads via **Google AdMob** and manage consent via **Google UMP**; optional PRO features use **Google Play Billing**. Optional cloud backups use **Google Sign-In** and the private **Google Drive `appDataFolder`** (`.../auth/drive.appdata`) with encrypted snapshots.
- **Deletion & Control:** Users can delete notes locally, trigger forensic 3-pass shredding, export/import backups, or revoke Google Drive app access at any time.

---

## 2. Terms of Service Summary
- **Ownership:** You retain full ownership of all notes, checklists, attachments, and content you create in BloNote.
- **User Responsibility:** You are responsible for safeguarding your Master Password, Recovery Code, secondary/decoy credentials, and Google account access.
- **As-Is Service:** BloNote is provided *"as-is"* and *"as-available"*. Permanent deletions and forensic shredding are irreversible, and the developer is not liable for data loss caused by lost credentials, device compromise, OS battery/background restrictions, or user actions.
- **Data Portability:** You can export your data via encrypted (`.blonote`) or open formats (`JSON + Markdown`) at any time.

---

## 3. Security & Architecture Highlights
- Multi-layer local protection (integrity checks, session/biometric lock options, optional decoy/lockdown protocols, and 3-pass forensic file shredding).
- Local/on-device processing design for note utilities and AI controls without sending private notes to developer servers.

---

## Full Documentation in This Repository
- Privacy Policy (`privacy_policy.md`)
- Terms of Service (`terms_of_service.md`)
- Security & Protocol Notes (`security.txt`, `PLATINUM_SECURITY_PROTOCOL.txt`, `manual.txt`)
