# Security check: documents, payments, certificates, notifications (Person 6)

Week 8 review of Person 6's code against the project rules and decisions A1-A7, D10-D18.
Checked on 2 Dec 2026 against `mca-backend` `develop` and the open PRs #53 (payments), #54 (invoice and
receipt), #55 (GS1, letters, GS3), #56 (verify, revoke), #57 (NRC).
Updated 2 Dec 2026: G1-G3 fixed (#53, #58); Excel removed from uploads (#65).

Status: ✅ covered and tested · ⚠️ gap, fix planned · ℹ️ for another owner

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
| Limit on how much one citizen can upload | ✅ | **G2 fixed (#58)**: at most 30 uploads not yet part of an application per citizen (60 MB), 409 with what to do. A rate limit on `POST /documents` can follow now that express-rate-limit is in (#56) |
| Never-attached uploads deleted after 7 days (D10) | ✅ | **G3 fixed (#58)**: `npm run cleanup:uploads`, to be scheduled daily on a server (Person 1) |

## 2. Access to documents (A5)

| Check | Status | Where |
|---|---|---|
| Owner, assigned case officer, admins only | ✅ | `downloadAccess.js` (7 unit tests) + end-to-end tests |
| Another citizen gets **404**, not 403 (ids can't be probed) | ✅ | tested |
| Officers not assigned to the case get 403 | ✅ | tested |
| Download headers: `attachment`, `nosniff`, `private, no-store`, safe UTF-8 file name | ✅ | `sendStoredFile` (shared by documents and the GS3) |
| Delete: owner only, unattached only, safe against a submit at the same moment | ✅ | `deleteMany where applicationId: null` |
| Arts Grant reuse: the grant's officer can open reused registration files | ⚠️ | **G6**: not yet; reused files stay linked to the registration (documented in `downloadAccess.js`) |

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
| Verification codes are 128 random bits | ⚠️ | **G5**: the format is checked, but the code that *creates* certificates (in the hook) isn't written yet; it must use `crypto.randomBytes(16).toString('base64url')` |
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
| The shared error handler logs the **whole** error on a 500 | ℹ️ | **G4** (Person 2's file): database errors can include the values of a failed query (e.g. an email). Log the error name and code instead of the object, or redact |

## 6. Repository and dependencies

| Check | Status | Where |
|---|---|---|
| Uploaded and generated files never committed | ✅ | `storage/` in `.gitignore` (#24); test files go to a temporary folder |
| `.env` never committed; settings documented in `.env.example` and API.md | ✅ | |
| Versions pinned, about two weeks old or more, no known issue in my packages | ✅ | multer 2.5.0, file-type 22.3.0, nodemailer 10.6.0, pdfmake 0.2.20, express-rate-limit 8.7.4 |
| Known issues in the team's packages | ℹ️ | **G7**: `npm audit` reports 24 (most in dev tools: jest, nodemon). The ones that reach production come through `prisma` (high). A team decision for Person 1/Person 3: upgrade Prisma within 6.x when a fix is out |

## Gaps and owners

| # | Gap | Owner | Plan |
|---|---|---|---|
| G1 | Mock pay should be opt-in, not "off in production" | Person 6 | ✅ fixed in #53 (merged) |
| G2 | Upload limits per citizen | Person 6 | ✅ cap of 30 waiting uploads in #58 (merged); optional rate limit later |
| G3 | 7-day cleanup of never-attached uploads | Person 6 | ✅ `npm run cleanup:uploads` in #58 (merged); Person 1 schedules it daily |
| G4 | Full error objects in 500 logs | Person 2 | log name and code only, or redact |
| G5 | Random verification codes when certificates are created | Person 6 | when the hook issues certificates (needs Person 3's hook call) |
| G6 | Grant officer can't open reused registration files | Person 6 | with the GS1 / Annex C wiring |
| G7 | Prisma audit findings | Person 1 / Person 3 | upgrade within 6.x when fixed |
