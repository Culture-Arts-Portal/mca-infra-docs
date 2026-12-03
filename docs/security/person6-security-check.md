# Security check: documents, payments, certificates, notifications (Person 6)

Week 8 review of Person 6's code against the project rules and decisions A1-A7, D10-D18.
Checked on 2 Dec 2026 against `mca-backend` `develop` and the open PRs #53 (payments), #54 (invoice and
receipt), #55 (GS1, letters, GS3), #56 (verify, revoke), #57 (NRC).
Updated 2 Dec 2026: G1-G3 fixed (#53, #58); Excel removed from uploads (#65).
Updated 3 Dec 2026 (Week 8 final pass) against `develop` after #69, #71, #73: G4 fixed (Person 2), G5 fixed
(#69), G6 and the upload rate limit fixed (#74, open), G7 recorded as an accepted risk; new section 7 for the
status hook and the documents it generates.
Updated 3 Dec 2026: G6 follows D9 (amended 2 Dec): a revoked or expired registration certificate is not reused (#74);
known limitation G8 added (a deleted user's login token keeps working until it expires).

Status: ✅ covered and tested · ⚠️ gap, fix planned · ℹ️ for another owner · 🟡 accepted risk

## 1. Uploaded files

| Check | Status | Where |
|---|---|---|
| File type from the **content**, never the extension or the browser's claim | ✅ | `detectFileType.js` (file-type 22.3.0); a renamed `.exe` is refused (tested) |
| Only JPEG, PNG and PDF, for every field, the grant budget included (A4, confirmed by the team lead) | ✅ | `checkFiles.js` allow-list; a schema can narrow but never widen it |
| Excel, Word, ZIP files and renamed programs refused, even if a schema lists them | ✅ | detected by content and refused by the allow-list (tested); the `.xlsx` check was removed with the Excel rule (#65) |
| SVG and other unknown content refused (SVG can carry scripts) | ✅ | unknown type = refused |
| 2 MB per file, 10 files per request, small text fields | ✅ | `upload.js` (multer limits) + `checkFiles.js` |
| Files read into memory and checked **before** anything is written to disk | ✅ | `upload.js` (memory storage) |
| Saved under a **random name**; the citizen's file name is never used as a path | ✅ | `storage.js`; `../../x` refused by `resolve()` (tested) |
| Stored path never sent to the client (A5) | ✅ | API returns metadata only, never `file_path` |
| A failed save leaves no half-done state | ✅ | files removed again if the database rows fail |
| file-type version without the endless-loop bug (GHSA-5v7r-6r5c-r473) | ✅ | 22.3.0 |
| Limit on how much one citizen can upload | ✅ | **G2 fixed (#58)**: at most 30 uploads not yet part of an application per citizen (60 MB), 409 with what to do |
| Limit on how fast one citizen can upload | ✅ | **#74**: 30 upload requests a minute per account, 429 `Too many uploads, try again in a minute`, refused before any file is read (tested) |
| Never-attached uploads deleted after 7 days (D10) | ✅ | **G3 fixed (#58)**: `npm run cleanup:uploads`, to be scheduled daily on a server (Person 1) |

## 2. Access to documents (A5)

| Check | Status | Where |
|---|---|---|
| Owner, assigned case officer, admins only | ✅ | `downloadAccess.js` (7 unit tests) + end-to-end tests |
| Another citizen gets **404**, not 403 (ids can't be probed) | ✅ | tested |
| Officers not assigned to the case get 403 | ✅ | tested |
| Download headers: `attachment`, `nosniff`, `private, no-store`, safe UTF-8 file name | ✅ | `sendStoredFile` (shared by documents and the GS3) |
| Delete: owner only, unattached only, safe against a submit at the same moment | ✅ | `deleteMany where applicationId: null` |
| Arts Grant reuse: the grant's officer can open reused registration files | ✅ | **G6 fixed (#74)**: `grantReuse.js`. Only the uploads in the grant form's `requires.reuseDocuments`, only from the citizen's **approved** registration (`APPROVED_FOR_ISSUANCE`, or issued with a `VALID`, unexpired certificate: D9 amended 2 Dec), only while the officer is assigned to that citizen's **open** grant. Never the registration's GS1 or other files; no access once the grant is decided. Also listed in the grant's documents with `reusedFrom` (6 tests, one for a revoked and an expired certificate) |
| Generated documents (GS1, letters, GS3...) follow the same rule as uploads | ✅ | owned by the applicant, linked to the application: owner, assigned officer, admins (`generated.js`) |

## 3. Payments

| Check | Status | Where |
|---|---|---|
| Only the owner pays; others get 404; staff can't pay | ✅ | `payments.service.js`, tested |
| A double click pays **once**; the payment and the status change save together | ✅ | conditional update in one transaction (tested with two requests at once) |
| Amount copied from the fee saved at submit, never from the request | ✅ | `createInvoice` (D12) |
| Receipt and invoice numbers never reused | ✅ | counters table (A2) |
| Only the assigned officer or an admin verifies; once only | ✅ | tested |
| Mock payments can never run on a real server | ✅ | **G1 fixed (#53)**: opt-in, only with `ENABLE_MOCK_PAYMENTS=true` and never with `NODE_ENV=production`; a forgotten setting means off (tested) |

## 4. Certificates and the public verify page

| Check | Status | Where |
|---|---|---|
| Shows only certificate no., service, holder's name, validity, status, signature; never NRC, email, phone, bank details, answers | ✅ | tested: exactly 8 fields |
| Rate limit 30/min per address; 429 in the team's format | ✅ | express-rate-limit 8.7.4, tested |
| Junk codes never reach the database; unknown and junk get the same 404 | ✅ | `looksLikeCode` |
| Fingerprint compared in constant time | ✅ | `crypto.timingSafeEqual` |
| A revocation shows at once (no caching) | ✅ | `Cache-Control: no-store` |
| Revoke: admin only, reason required, once only, audited in history | ✅ | tested |
| Revoked fields always match the status | ✅ | database CHECK (migration 7) |
| Signatures can't be changed or deleted | ✅ | append-only trigger (migration 8) |
| Verification codes are 128 random bits | ✅ | **G5 fixed (#69)**: the hook creates them with `crypto.randomBytes(16).toString('base64url')` (tested: 22 characters); the end-to-end test checks a real code on the public page |
| A certificate is never issued twice | ✅ | the hook skips APPROVED_FOR_ISSUANCE if the application already has one (D13, tested); `application_id` is unique |
| Real client address behind a proxy | ℹ️ | deployment: set Express `trust proxy`, or the rate limit sees the proxy's address |

## 5. Personal data and logs (D15, D18)

| Check | Status | Where |
|---|---|---|
| My logs never contain an email, name, NRC, token, file content or bank detail | ✅ | every log line in my modules checked: only ids, status names, error codes, message ids |
| A failed email never undoes or blocks a decision | ✅ | `sendMail` never throws; the hook catches its own errors |
| NRC number never printed on the GS1 (D15) | ✅ | `gs1.js`; and no form asks for it any more (#57) |
| Bank account numbers masked on documents (last 4 digits) | ✅ | `gs1.js` |
| Emails: names and comments escaped in HTML (no injected links) | ✅ | `emailTemplates.js`, tested with `<script>` and `<a href>` |
| Emails in development never reach a real inbox | ✅ | Mailpit, bound to 127.0.0.1 only |
| Generated documents can't pass as real | ✅ | placeholder emblem, SPECIMEN watermark (A7); mock receipts say "test only, no real money" |
| The shared error handler logs the **whole** error on a 500 | ✅ | **G4 fixed (Person 2)**: `errorHandler.js` now logs only the error's name, code and `at file:line` lines, never `err.message`, the body or the headers; the answer never contains `err.message` either |
| A deleted user's login token stops working at once | ℹ️ | **G8 (Person 2)**: `requireAuth.js` only checks the token's signature and expiry, not the database. A token issued before the user was deleted keeps working until it expires (`JWT_EXPIRES_IN`, 1 hour). The same will apply to suspended staff (A9). Possible fix: look the user up in `requireAuth` and refuse if `deletedAt` (or `suspended_at`) is set; one small query per request |
| Emails carry only what the citizen needs | ✅ | attachments are the GS2 notice, invoice, letters, receipt, GS3; the GS1 (phone, email, answers) is never emailed, only downloaded |

## 6. Repository and dependencies

| Check | Status | Where |
|---|---|---|
| Uploaded and generated files never committed | ✅ | `storage/` in `.gitignore` (#24); test files go to a temporary folder |
| `.env` never committed; settings documented in `.env.example` and API.md | ✅ | |
| Versions pinned, about two weeks old or more, no known issue in my packages | ✅ | multer 2.5.0, file-type 22.3.0, nodemailer 10.6.0, pdfmake 0.2.20, express-rate-limit 8.7.4 |
| Known issues in the team's packages | 🟡 | **G7**: `npm audit --omit=dev` (3 Dec) reports 4 high, all in `deepmerge-ts` and `effect`, used only by `@prisma/config`, the Prisma **command-line tool** (it reads the config when running `migrate`/`generate`). They are not in `@prisma/client`, so no request ever reaches them. 6.19.3 is the newest Prisma 6; the fix needs Prisma 7 (breaking). Suggested: accepted risk until after the project (Person 1 / Person 3 decide) |

## 7. Status hook and generated documents (#69, #71, #73)

| Check | Status | Where |
|---|---|---|
| The hook never throws back to the caller and never writes a status directly | ✅ | system moves go through Person 3's `changeStatus`; errors are caught and logged (16 unit tests) |
| Each status's documents are **all or nothing** | ✅ | **#73**: one `prisma.$transaction` per status; if any PDF, number or signature fails, no rows are kept and the files already written are deleted. `hookRollback.test.js` fails the letter after the GS3, its signature and the certificate: nothing is left |
| A failed step can't leave a case stuck for good | ✅ | **#73**: `npm run retry:stuck` re-runs cases at APPROVED_FOR_PAYMENT / APPROVED_FOR_ISSUANCE for more than 5 minutes, as the admin who approved them; re-runs never make a second invoice, letter or certificate. Person 1: schedule it every few minutes on a server |
| Every signature's fingerprint is of the exact bytes saved | ✅ | `generated.js` hashes the saved buffer; tests compare it with the file on disk; `/verify` reports `fingerprintMatches` |
| The GS1 is signed only with a real declaration | ✅ | **#71** (Person 3): submit needs `declaration: { typedName, agreed: true }` with the account's name; the hook signs only if `agreed === true` and a name is given |
| A grant rejected after payment is refunded | ✅ | REJECTED marks the paid payment REFUNDED with `refunded_at` (A3, tested) |
| The whole journey works end to end | ✅ | `npm run test:e2e` (CI step 9): upload → submit → approve → invoice → mock pay → verify payment → certificate → public verify, checking documents, 4 signatures, history and 4 emails |
| Behind a proxy, rate limits see the real client address | ℹ️ | deployment (Person 1): set Express `trust proxy`, or the verify-page limit counts the proxy as one visitor |

## Gaps and owners

| # | Gap | Owner | Plan |
|---|---|---|---|
| G1 | Mock pay should be opt-in, not "off in production" | Person 6 | ✅ fixed in #53 (merged) |
| G2 | Upload limits per citizen | Person 6 | ✅ cap of 30 waiting uploads in #58 (merged); rate limit of 30 a minute in #74 |
| G3 | 7-day cleanup of never-attached uploads | Person 6 | ✅ `npm run cleanup:uploads` in #58 (merged); Person 1 schedules it daily |
| G4 | Full error objects in 500 logs | Person 2 | ✅ fixed: name, code and file/line only |
| G5 | Random verification codes when certificates are created | Person 6 | ✅ fixed in #69 (merged) |
| G6 | Grant officer can't open reused registration files | Person 6 | ✅ fixed in #74, with the D9 rule (valid, unexpired certificate) |
| G7 | Prisma CLI audit findings (`deepmerge-ts`, `effect`) | Person 1 / Person 3 | 🟡 CLI only, not in requests; fix needs Prisma 7. Suggested: accepted risk until after the project |
| G8 | A deleted (or suspended) user's token works until it expires (at most 1 hour) | Person 2 | ℹ️ known limitation; fix: `requireAuth` checks the user still exists and isn't deleted or suspended |

## For the server (Person 1)

- Schedule `npm run cleanup:uploads` daily and `npm run retry:stuck` every few minutes.
- Set Express `trust proxy` if the backend runs behind a proxy.
- Never set `ENABLE_MOCK_PAYMENTS=true` on a real server (and `NODE_ENV=production` turns it off anyway).
- Set `MINISTRY_STATION`, `PUBLIC_VERIFY_URL` and a real SMTP server (Mailpit is for development only).
