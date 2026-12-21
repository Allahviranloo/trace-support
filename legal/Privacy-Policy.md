# Trace Privacy Policy

Revised December 20, 2026

## Scope and contact

Trace is a local-first expense and document organizer, operated by Sahand Allahviranlou (individual developer). The developer does not operate an account, transaction-sync, analytics, advertising, or receipt-upload service for Trace. For privacy questions, use the support contact on Trace’s public support page, linked from its App Store listing. This policy applies to the standalone iOS app; Expo Go is a separate testing environment for fictional data only.

## What stays on your device

Trace stores the expenses, recurring payments, trial reminders, receipt or invoice images and PDFs, recognized text, document details and preferences you choose to save on your device. The developer does not receive or retain those records on a server. No bank account login, payment card number, password or Apple ID is requested by Trace. A receipt may contain third-party or personal information; import only documents you are authorized to keep.

## Permissions and Apple services

Camera permission is requested when you take a photo; the system photo picker lets you choose an existing image. Files lets you select PDFs and images. Trace uses PDFKit and Apple Vision on-device. Face ID or passcode is optional and is checked by iOS; Trace does not receive biometric templates. Optional local reminders can appear on your lock screen. They omit merchant names and amounts. Automatic capture requires enabling Shortcuts Capture in Trace and creating your own Shortcuts automation. When configured for Wallet, Shortcuts passes the subtitle and body of Wallet alerts, which may include non-payment messages. Trace checks these fields locally and stores the accepted merchant and normalized payment details without keeping a separate copy of the notification. Any shortcut can supply values; these are not independently verified Wallet records. Trace does not read your entire Wallet history, access your bank, initiate payments or obtain full payment card details. Apple may process data for its own services under its own policies.

## How records are protected

The standalone app stores saved expense and document records, including imported images and PDFs, in a SQLCipher-encrypted database. Its random key is stored in device-only iOS Keychain storage. The optional Face ID/passcode lock restricts access to the interface; it is not a separate cryptographic lock while the app is running. Shortcut capture is encrypted separately with AES-GCM before import. Temporary image copies and exports are not SQLCipher-encrypted. Trace uses iOS file protection for its working cache directories and attempts cleanup after use, on the next launch and when clearing records. An interruption may leave temporary copies behind. The database and capture inbox are marked to be excluded from standard app backups; your original images and exported copies may be backed up separately. No protection can guarantee absolute security, especially on a compromised or unlocked device.

## Sharing and retention

Records remain on the device until you delete them or remove the app. Exporting or opening a link is an explicit user action. Trace creates unencrypted export files. The destination you choose may retain them. Trace cannot delete copies outside its control. Trace saves the image supplied by the system picker, which may differ from the source file and can include embedded metadata; the source image in your Photos library is not deleted by Trace. App Store and Apple-managed diagnostics are subject to Apple’s policies. The public support site is hosted on GitHub Pages, which logs visitor IP addresses for security under GitHub’s privacy policy. If you contact support, the developer receives your contact details and the information you voluntarily send to respond and resolve your request. Support correspondence is retained only as needed for that purpose or applicable legal obligations. You can ask to access, correct or delete information you sent, subject to applicable law, and contact the relevant privacy regulator. Avoid sending sensitive receipts or financial information.

## Your choices and deletion

You can remove individual expenses or documents, or use Delete All Recorded Data in Settings. Deleting a document keeps its linked expense, and deleting an expense keeps its document. Individual deletions can leave merchant preferences and import identifiers. Delete All clears saved records, preferences, import identifiers and pending captures, while retaining Keychain encryption keys. Deletion cannot guarantee forensic erasure of flash storage or undo exports. Delete All also disables Shortcuts Capture in Trace. You can separately remove your iOS automation in Shortcuts, and revoke camera, photo, notification or authentication permissions in iOS Settings. As there is no developer-hosted copy of your records, we cannot recover them if your device or storage key is lost. Export what you need before switching phones.

## Recaps, goals and suggestions

Trace calculates summaries, category shares, merchant frequency, duplicate suggestions and challenge progress on your device. It remembers your goals, challenge preferences and dismissed recap dates locally. We do not sell these records, share them for targeted advertising or use them to make credit or lending decisions. Optional recap reminders follow a calendar schedule and can arrive even if there are no entries. Goal notices can reveal a percentage and currency. You can disable notifications in iOS Settings and turn off recap reminders in Trace.

## Support and your rights

Sending a support message is optional. Your email provider, ours and our website host may process contact or technical data outside your country. We use correspondence to answer requests, troubleshoot and meet legal obligations. Where applicable, we rely on providing the requested service, legitimate interests in resolving problems and securing the service, or legal obligations. Depending on where you live, you may also request a portable copy, object to or restrict processing, or withdraw consent where it is the basis for processing. Contact support to exercise these rights. We may need to confirm your identity. You can complain to your local data protection authority. We cannot retrieve records held only on your phone.

## Changes

The current policy is available in Settings. Material changes to data handling will require updating the policy and App Store privacy disclosures and, when applicable, obtaining consent.
