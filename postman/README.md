# API tests (Postman)

Shared API tests for the portal. They live here in the repo, not in anyone's private Postman
workspace, so everyone gets them with `git pull` and changes go through Pull Requests.

| File | What | Owner |
|---|---|---|
| `mca-core.postman_collection.json` | Setup (sign in), Auth, Services, Citizen applies, Back office (assign, decide), Admin (staff, suspend, stats) | Person 5 (QA lead) |
| `local.postman_environment.json` | `baseUrl`, the test password, and the tokens/ids the requests save as they run | shared |
| `files/sample.pdf`, `files/sample.png` | Tiny real files for upload requests (test only) | shared |
| *(coming)* Documents, payments, certificates, verify | One collection file of its own, e.g. `mca-documents-payments.postman_collection.json` | Person 6 |

**One collection file per area**, so two people never edit the same file and PRs don't conflict.
Everyone shares the same environment file: add your own variables to it, don't rename existing ones.

## Before you run

1. Database, backend and frontend running (`Start MCA portal.bat`, or SETUP.md).
2. A **seeded** database: `npx prisma db seed` in mca-backend. The tests sign in as
   `citizen@mca.test`, `officer@mca.test` and `admin@mca.test` (password `Password123!`).

## Run in the Postman app

1. **Import** both `mca-core.postman_collection.json` and `local.postman_environment.json`.
2. Top right, choose the environment **MCA local**.
3. Your backend not on port 5000? Change `baseUrl` in **your copy** of the environment
   (e.g. `http://localhost:5001/api`). Don't commit that change.
4. Click the collection → **Run** → run everything. Folders run in order: **0. Setup** first,
   because it signs in and saves the tokens the other folders use.
5. Upload requests use `postman/files/sample.pdf`. If Postman says the file is missing, open the
   request's **Body** tab and pick the file once (or set Settings → Working directory to the
   mca-infra-docs folder).

## Run from the terminal (Newman)

From the **mca-infra-docs** folder (so the sample files are found):

```
npx newman run postman/mca-core.postman_collection.json -e postman/local.postman_environment.json
```

Different port: add `--env-var baseUrl=http://localhost:5001/api`.

Expected today: **42 requests, 107 checks, 0 failed**. It can be run again and again on the same
database (new staff accounts get a unique email each run).

## Writing tests: the house rules

- **Every request checks something**: at least the status code, and for answers the
  `{ success, data, message }` shape (errors: `success: false`, `data: null`).
- **Test the refusals too**: 401 without a token, 403 for the wrong role, 404, 400 for bad input,
  409 for conflicts. Those are where security bugs hide.
- **Save ids and tokens with `pm.environment.set(...)`** in the Tests tab; never paste them by hand.
- **Test accounts only.** Never commit a real password, a real token or personal data.
- **Dates:** the event form refuses past dates, so requests build the date in a Pre-request script
  (see "Submit an event permit").
- Keep each request's name readable: what it does, and `-> 403` when a refusal is expected.
