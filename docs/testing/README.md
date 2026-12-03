# API test collection

`mca-api.postman_collection.json` is the team's collection of API requests, with a check on every
response. It is a Postman v2.1 file: **Postman**, **Bruno** and **Insomnia** can all import it.
It complements the automated Jest tests (which run on every PR): this one is for trying the API by
hand against your own backend, and for demos.

## Use it

1. Start the database and the backend (SETUP.md), and seed it (`npx prisma db seed`).
2. Import the file: Postman → **Import** → choose `mca-api.postman_collection.json`
   (Bruno: **Import Collection** → Postman; Insomnia: **Import** → From File).
3. Run folder **0 Log in** first. It logs in as the seeded test citizen, officer and admin and saves
   their tokens in the collection variables (`citizenToken`, `officerToken`, `adminToken`).
4. Run the other folders. Each request has tests; Postman shows them under **Test Results**.

Some requests need a value you set yourself (collection → **Variables**):

| Variable | What to put | Used by |
|---|---|---|
| `referenceNo` | one of the test citizen's application references, e.g. `MCA-2026-00001` | documents of an application |
| `paymentId` | a PENDING payment's id (`GET /applications/{{referenceNo}}`, "payments") | mock pay, verify payment |
| `certificateId` | a **test** certificate's id (revoking cannot be undone) | GS3 download, revoke |
| `verificationCode` | from a GS3 QR code, or the `certificates` table | public verify |

`documentId` is filled in by "Upload a PDF". In that request, choose a small PDF, JPEG or PNG
(max 2 MB) in the **Body** tab first; the file must come after the two text fields.

Mock pay needs `ENABLE_MOCK_PAYMENTS=true` in the backend `.env` (it is off by default).

## Rules

- **Test data only.** The accounts and password are the seeded test ones (`prisma/seed.js`). Never put
  a real person's data, a real password or a real token in this file.
- **Don't commit your tokens.** The token variables are saved empty; if you export the collection after
  running it, clear them first (or edit only the requests and re-import).
- **One folder per person.** Add your endpoints in your own folder (e.g. "5 Applications (Person 3)"),
  with at least a status check and the `{ success, data, message }` shape check, copied from an existing
  request.

## Folders

| Folder | Owner | Endpoints |
|---|---|---|
| 0 Log in | everyone | `POST /auth/login`, `POST /auth/staff/login` |
| 1 Documents | Person 6 | upload, download, remove, documents of an application |
| 2 Payments | Person 6 | mock pay, verify payment |
| 3 Certificates | Person 6 | GS3 download, revoke |
| 4 Public verify | Person 6 | `GET /verify/:code` |
