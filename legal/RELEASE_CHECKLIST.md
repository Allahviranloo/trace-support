# Trace release checklist — December 17, 2026
The source audit is complete within its scope; the signed release has **not** passed a device penetration test.

## Before producing the store build
- [ ] Review SECURITY_AUDIT.md; keep SQLCipher. No CryptoKit database conversion.
- [ ] Publish only the static files in trace-support on a separate public GitHub Pages repo. Replace the support email placeholder with a monitored address, confirm all HTTPS URLs and set the EAS production EXPO_PUBLIC_TRACE_SUPPORT_URL, EXPO_PUBLIC_TRACE_PRIVACY_URL, EXPO_PUBLIC_TRACE_TERMS_URL.
- [ ] Confirm Apple Developer/App Store Connect belongs to the personal developer and the existing Trace record uses com.trace.expenses. Do not submit to Submit-It.
- [ ] Confirm availability is limited to Canada, United States, Türkiye, Germany, Sweden, Switzerland, United Kingdom. France is not selected.
- [ ] Apple export documentation: standard encryption uses AES, no proprietary algorithms found. Verify the signed build's crypto inventory and Apple exemption decision; retain written rationale in SECURITY_AUDIT.md. Separately determine US EAR classification/reporting and any local import obligations with a qualified adviser or regulator. Reassess on crypto or territory changes.
- [ ] Germany and Sweden are EU markets. Complete an accurate DSA trader status declaration; if trader, provide required verified public contact information. Individual status does not resolve trader status. Confirm privacy/consumer rules applicable to the actual operator and support processing.
- [ ] Verify the public policy, retention practice, third-party services and App Privacy answers against the final signed build. No Data Collected is appropriate only if the actual build meets Apple's definition. Do not declare zero support-site processing.
- [ ] Verify third-party notices and final native pod/framework privacy manifests; do not invent required reason API codes.

## Build and inspect
- [ ] Run npm ci, npm run typecheck, npm test, npm audit. Review version changes.
- [ ] EAS production build; clear cache once for native changes; no auto-submit.
- [ ] Download the signed IPA. Verify bundle ID/build version/Release configuration, no development client, no arbitrary ATS exceptions, no remote push entitlement, no unexpected services or signing capabilities. Confirm Info.plist has correct export fields and the actual SQLCipher native module is linked. No developer bypass.
- [ ] Measure IPA size and estimated install sizes (500 MB ceiling). Use App Store Connect → TestFlight → build → Build Metadata → App File Sizes. Apple may recompress variants. The source archive size is not the app size.
- [ ] Inspect privacy manifest aggregation from included pods, unexpected SDKs and their licenses.

## Real iPhone / TestFlight checks with synthetic purchases only
- [ ] Clean install launches without Developer Mode; release displays empty state, never synthetic demo content.
- [ ] Existing authorized test data opens after upgrade without replacing the database key; force a missing/wrong key in a controlled test environment and verify fail-closed, no reset. Verify SQLCipher version/status, no plaintext in DB/journal, tampered pages rejected.
- [ ] Check iOS file protection and backup exclusions for DB/inbox/caches; no receipts in app-visible logs or app switcher.
- [ ] Enable/disable Face ID/passcode, lock device/background during scan, open original, import, auth and export; ensure stale UI does not reveal data before unlock.
- [ ] Capture disabled initially; an arbitrary Shortcut cannot write until enabled. Test enable, pending queue limits, duplicate acknowledgement, malformed input, in-flight Delete All, and disabled capture after clearing data. Wallet transaction input is not authentic payment verification.
- [ ] Scan JPEG/PNG/HEIC, malformed image and dimensions > 24MP or file > 10MiB. Review OCR/currency; verify encrypted original retained and linked expense not counted twice.
- [ ] Check export CSV formula injection and refund numeric formatting; PDF contains escaped fields. Confirm explicitly shared copies are not Trace-encrypted. Force quit during scan/share and verify next-start cache cleanup.
- [ ] Local reminder permission/denial, lock screen generic notification, delete/erase clears reminders.
- [ ] Inspect runtime network traffic for unexpected endpoints during cold start, use of app, background, camera, OCR, capture, reports, reminders; exclude user-chosen external destinations and distinguish Apple-controlled OS traffic. Verify no sensitive data leaves the app.
- [ ] Delete All clears records/images/import IDs/pending records and disables capture; check cache cleanup, file growth and correct reporting on failure. Retained keys and flash remnants mean this is not certified forensic erasure.
- [ ] Test public links, title casing, themes, accessibility, currencies, restore/reinstall behavior and real device compatibility.
- [ ] Complete TestFlight validation; resolve defects and compliance questions before public release.
