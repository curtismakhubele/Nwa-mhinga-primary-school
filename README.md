# N'WA MHINGA P — Advanced School Data Management System

This version advances the supplied visual reference into a working responsive prototype.

## Major features
- N'WA MHINGA P inspired navy/red school dashboard look and feel
- Separate role platforms:
  - System Admin
  - Principal
  - Vice Principal
  - Teacher (Grade R–7)
  - Parent
  - Learner
- Role-based navigation and access scope
- Teacher restricted to assigned Grade + Class
- Vice Principal restricted to assigned grade range
- Parent/Learner restricted to linked learner
- Admin user management
- Admin assigns role, grade, class and status
- Admin generates temporary passwords
- Users can change their own passwords
- Learner records
- Assessments
- Upload educational data
- Cloud backup dashboard
- Reports
- Responsive mobile layout

## Demo credentials
Demo accounts and passwords are not included. Configure authorized school accounts and unique secrets on the server; never commit credentials to this repository.

## Run in Visual Studio Code
1. Extract the ZIP.
2. Open the project folder in VS Code.
3. Install/use Live Server.
4. Open index.html with Live Server.

## Important production note
This is a front-end prototype. Credentials and data are stored in browser localStorage so the role and access flows can be demonstrated without a server. Do not use real learner information in this version.

For deployment, replace localStorage authentication with a secure server/database:
- PostgreSQL
- Node.js/Express or equivalent API
- Argon2/bcrypt password hashing
- Secure session/token management
- MFA/2FA for privileged accounts
- Cloud object storage for documents
- Encrypted automated backups
- Audit logging
- Server-side authorization on every request
- POPIA-aligned privacy and retention controls

The production system should never send passwords back to the browser in plaintext and should not rely on client-side permissions alone.


## Official logo
The interface now uses the exact N'WA MHINGA P crest/logo extracted from the supplied reference image. It is stored at `assets/nwa-mhinga-p-logo.png` and is used on the login screen and sidebar.


## Current admissions and media prototype
- The login page shows public school updates, media links, lessons, and directions to 02 Ntsu Street, Saulsville, Pretoria.
- Admin and Principal accounts can add media links and review admissions saved in the same browser.
- Learner profiles show marks and captured attendance by Term 1–4 for the current year. Learner Reports can be generated and downloaded as CSV by users in the learner's access scope.

## Hosted app status
The GitHub Pages site is a static prototype. The Azure App Service branch runs the Express app: admin-published media/news, submitted admissions, learner records, assessments, attendance, and generated report records use the server API. The static Pages copy continues using browser storage for prototype data. See the F1 limitations below before using the hosted app.

Do not enter real learner identity, medical, or guardian information in this prototype. Azure hosting, authentication, a shared database, secure document storage, retention controls, and server-side role enforcement must be configured before real use. The requested 250 TB is a target capacity; Azure charges by stored data and operations rather than reserving a 250 TB block upfront.


### F1 hosting
Azure App Service F1 can be used to host a prototype with fictional data. It provides shared compute with 60 CPU minutes per day and 1 GB of storage. Microsoft states Free and Shared plans have no SLA and aren't supported for production workloads. F1 storage is not the requested 250 TB object storage; Blob Storage is a separate service and may incur charges.


## F1 live prototype
The repository includes an Express server for shared media/news publishing. On an App Service F1 Linux app:
1. Set `SCHOOL_DATA_DIR=/home/data` so uploads and the JSON content store use persistent App Service storage.
2. Set `SCHOOL_ADMIN_EMAIL` and `SCHOOL_ADMIN_PASSWORD` in App Service Configuration. Use a unique password and never commit it.
3. Set `SCHOOL_MEDIA_LIMIT_BYTES=629145600` (600 MiB) to reserve space below F1's 1 GB app-storage ceiling.
4. Enable build during deployment so App Service installs `package.json` dependencies.

Admins can publish JPG, PNG, WEBP, MP4, WEBM, MP3, M4A, OGG, WAV, and PDF content up to 50 MB. Lessons include grade, subject, teacher, and date fields; media, lessons, news, and announcements appear on the login page. Admin sign-in uses an HTTP-only Secure cookie. Admissions submitted through the hosted form are sent to the server inbox. Learners, assessments, attendance, and generated report records sync to the server when an administrator is signed in.

## South African ID verification

The server provides `POST /api/verify-id`. It requires an authenticated administrator session and explicit consent before processing the ID number, first name, and surname. The endpoint checks the 13-digit format, date of birth, citizenship indicator, and checksum. A format pass means only that the number is structurally plausible; it does not verify a person against the Department of Home Affairs (DHA) or confirm that a person is alive.

External identity verification is available only when the school has an authorized provider and sets `DHA_PROVIDER_URL` and `DHA_PROVIDER_API_KEY` as Azure App Service settings or Key Vault references. The server calls the configured HTTPS provider and interprets its response according to the provider contract. Never put provider keys or bearer secrets in browser code, README files, or source control. The current admissions page’s Verify ID control calls this administrator-protected route, so it is not available to unauthenticated public applicants. Parent account authentication must be added server-side before parent-only verification can be enabled.

## WhatsApp group announcements

When a school administrator publishes a public post of type `Announcement`, the server saves it and then attempts to send its title and description as one text message to the configured WhatsApp group. The message contains the title, a line break, and the description, with no added copy. The publishing screen reports whether delivery succeeded, is not configured, or failed; a WhatsApp failure does not undo the website announcement. An uploaded file attached to an announcement is not forwarded to WhatsApp by this text-only integration.

Set these values in Azure App Service Configuration (or Key Vault references), never in GitHub or browser code:
- `WHATSAPP_ACCESS_TOKEN`: a valid Meta WhatsApp Business Platform access token.
- `WHATSAPP_PHONE_NUMBER_ID`: the Meta phone-number ID for the business sender.
- `WHATSAPP_GROUP_ID`: the group ID returned by Meta's Groups API; a group name or phone number is not a group ID.
- `WHATSAPP_API_VERSION`: optional Graph API version; defaults to `v27.0`.

Meta's Groups API requires an Official Business Account. Groups are invite-only and limited to 8 participants. This is for an eligible group created through the Groups API; it cannot broadcast to a large existing school parent group. If the school's main group is larger than 8 members or not eligible, use an approved alternative such as consent-based individual messaging or a WhatsApp Channel. See Meta's [Groups API overview](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/) and [group messaging guide](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/groups-messaging/).

F1 is a prototype host only. It is not an Azure Blob Storage account, has no production SLA, and cannot support the 250 TB target. Records and admission document attachments are stored in a JSON file in the app's persistent storage; media files are stored on that same limited host. No separate backup is configured. Parent/learner accounts are not yet authenticated against the server, and the current shared records API is administrator-only. Do not use this build for real learner or guardian information until the school has moved to a managed database and object storage, enabled complete role-based accounts, and reviewed privacy, retention, encryption, and backups.

