# API Documentation – Culture & Arts e-Services Portal

This document lists every backend endpoint. Frontend and backend
must both follow it. **Change this file before changing an endpoint.**

## Basics

| Item | Value |
|---|---|
| Base URL (local) | `http://localhost:5000/api` |
| Data format | JSON |
| Authentication | JWT token in the header: `Authorization: Bearer <token>` |

## Standard response format

Every response uses the same shape.

**Success**
```json
{
  "success": true,
  "data": { },
  "message": "Optional short message"
}
```

**Error**
```json
{
  "success": false,
  "data": null,
  "message": "What went wrong, in plain English"
}
```

## Status codes we use

| Code | Meaning | When |
|---|---|---|
| 200 | OK | Request worked |
| 201 | Created | Something new was saved |
| 400 | Bad Request | Missing or invalid data |
| 401 | Unauthorized | Not logged in / bad token |
| 403 | Forbidden | Logged in, but not allowed (wrong role) |
| 404 | Not Found | Item or route doesn't exist |
| 409 | Conflict | Already exists (e.g. email already registered) |
| 429 | Too Many Requests | Rate limit reached (e.g. `GET /verify/:code`) |
| 500 | Server Error | Bug on the backend |

## User roles

| Role | Can do |
|---|---|
| `CITIZEN` | Browse services, apply, track own applications |
| `OFFICER` | Review applications, approve or reject |
| `ADMIN` | Create and manage services and users |

## Endpoint summary

| Method | Endpoint | Who | Owner | Status |
|---|---|---|---|---|
| GET | `/health` | Public | Person 2 | Built |
| POST | `/auth/register` | Public | Person 2 | Built |
| POST | `/auth/login` | Public (citizens) | Person 2 | Built |
| POST | `/auth/staff/login` | Public (officers, admins) | Person 5 | Draft |
| GET | `/auth/me` | Logged in | Person 2 | Built |
| PATCH | `/auth/password` | Logged in | Person 2 | Draft |
| POST | `/auth/forgot-password` | Public | Person 2 | Draft |
| POST | `/auth/reset-password` | Public | Person 2 | Draft |
| GET | `/services` | Public | Person 3 | Built|
| GET | `/services/:slug` | Public | Person 3 | Built |
| POST | `/services` | Admin | Person 5 | Draft |
| PUT | `/services/:id` | Admin | Person 5 | Draft |
| DELETE | `/services/:id` | Admin | Person 3 | Agreed (code in the form-versions PR) |
| GET | `/services/:id/form-versions` | Officer, Admin | Person 3 | Agreed (code in the form-versions PR) |
| GET | `/services/:id/form-versions/:version` | Officer, Admin | Person 3 | Agreed (code in the form-versions PR) |
| POST | `/services/:id/form-versions` | Officer, Admin | Person 3 | Agreed (code in the form-versions PR) |
| PATCH | `/services/:id/form-versions/:version/approve` | Admin | Person 3 | Agreed (code in the form-versions PR) |
| PATCH | `/services/:id/form-versions/:version/return` | Admin | Person 3 | Agreed (code in the form-versions PR) |
| POST | `/applications` | Citizen | Person 3 | Built |
| GET | `/applications/mine` | Citizen | Person 3 | Draft (until PR #12 merges) |
| GET | `/applications/queue` | Officer, Admin | Person 5 | Draft |
| GET | `/applications/:referenceNo` | Owner, Officer, Admin | Person 5 | Draft |
| PUT | `/applications/:referenceNo/resubmit` | Citizen (owner) | Person 3 | Agreed (code in the resubmit PR) |
| GET | `/applications/:id/history` | Owner, Officer, Admin | Person 5 | Draft |
| PATCH | `/applications/:id/status` | Officer, Admin | Person 5 | Draft |
| PATCH | `/applications/:id/assign` | Admin | Person 5 | Draft |
| GET | `/admin/stats` | Admin | Person 5 | Draft |
| GET | `/admin/services` | Admin | Person 5 | Draft |
| GET | `/admin/services/:id` | Admin | Person 5 | Draft |
| GET | `/admin/staff` | Admin | Person 5 | Draft |
| POST | `/admin/staff` | Admin | Person 5 | Draft |
| PATCH | `/admin/staff/:id` | Admin | Person 5 | Draft |
| POST | `/documents` | Citizen | Person 6 | Built |
| GET | `/documents/:id` | Owner, assigned officer, Admin | Person 6 | Built |
| DELETE | `/documents/:id` | Owner | Person 6 | Built |
| GET | `/applications/:referenceNo/documents` | Owner, assigned officer, Admin | Person 6 | Built |
| POST | `/payments/:id/mock-pay` | Owner (citizen) | Person 6 | Built |
| PATCH | `/payments/:id/verify` | Assigned officer, Admin | Person 6 | Built |
| GET | `/certificates/:id/pdf` | Owner, assigned officer, Admin | Person 6 | Built |
| PATCH | `/certificates/:id/revoke` | Admin | Person 6 | Built |
| GET | `/verify/:code` | Public | Person 6 | Built |

Status: **To do** → **Draft** (written here) → **Agreed** (team approved) → **Built**

---

## Endpoint details

Copy this format for every endpoint.

### GET /health

Checks that the backend is running.

- **Auth:** None
- **Request body:** None

**Response 200**
```json
{
  "success": true,
  "data": { "status": "ok" }
}
```

---

### Auth endpoints

**Public user.** Every auth answer returns the user in this shape. The password hash is never returned.
```json
{ "id": 1, "name": "Test Citizen", "email": "citizen@mca.test", "phone": "0970000001", "role": "CITIZEN" }
```

**Token.** A JWT that lasts 1 hour. Send it on every protected request:
`Authorization: Bearer <token>`. It holds only the user id and role, never personal data.
When it expires, protected requests answer 401 and the user logs in again.

**Protecting a route (for backend developers).** Two middlewares in `mca-backend/src/middleware/`:

- `requireAuth` checks the token. If it is valid, it sets `req.auth = { userId, role }`
  (`userId` is a number). A missing, forged or expired token answers 401 `Please log in`.
- `requireRole(roles, message)` goes **after** `requireAuth`. A user whose role is not in `roles`
  gets 403 (default message `You do not have permission to do this`).

```js
router.post('/', requireAuth, requireRole('CITIZEN'), controller.submit);
router.patch('/:id/status', requireAuth, requireRole(['OFFICER', 'ADMIN']), controller.updateStatus);
```

Always take the caller from `req.auth`, never from the request body (a user could send someone
else's id). `req.auth` comes from the token, so it can be up to 1 hour old: when you need the
user's current details, read them from the database, as `/auth/me` does.

**Rate limits.** To stop password guessing, each IP address gets a limited number of tries.
The count is per IP address, never per email, so nobody can lock someone else out on purpose.

| Endpoint | Limit |
|---|---|
| `POST /auth/login` | 10 failed tries per 15 minutes (successful logins don't count) |
| `POST /auth/staff/login` | 10 failed tries per 15 minutes (successful logins don't count) |
| `POST /auth/register` | 5 accounts per hour |
| `PATCH /auth/password` | 5 failed tries per 15 minutes |
| `POST /auth/forgot-password` | 5 requests per hour |
| `POST /auth/reset-password` | 10 failed tries per 15 minutes |

Over the limit, the answer is 429 with the usual error shape and a `Retry-After` header (seconds to wait).
The 429 comes before the password is checked and is the same whether or not the email exists.

---

### POST /auth/register

Creates a citizen account and logs the user in.

- **Auth:** None
- **Request body:**

| Field | Required | Rules |
|---|---|---|
| `name` | Yes | 2–100 characters |
| `email` | Yes | Valid email; stored in lowercase; must not already be registered |
| `password` | Yes | 8 to 72 characters (bcrypt ignores anything longer; emoji and accents count as more than one) |
| `phone` | No | `0` or `+260`, then 9 digits (e.g. `0970000001` or `+260970000001`); always stored as `0970000001` |

Any other field (for example `role`, `nrc` or `fullName`) is ignored. Every new account is a `CITIZEN`.
The NRC is not collected at registration: a service that needs it asks for it on its application form.

```json
{ "name": "Mwila Banda", "email": "mwila@example.com", "password": "Password123!", "phone": "0970000001" }
```

**Response 201**
```json
{
  "success": true,
  "data": {
    "token": "<jwt>",
    "user": { "id": 4, "name": "Mwila Banda", "email": "mwila@example.com", "phone": "0970000001", "role": "CITIZEN" }
  },
  "message": "Account created"
}
```

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | `Name is required` (or the first rule broken) | A field is missing or breaks a rule |
| 409 | `An account with this email already exists` | Email already registered |
| 429 | `Too many accounts created. Please try again in an hour.` | More than 5 registrations from this IP address in an hour |

---

### POST /auth/login

- **Auth:** None
- **Request body:** `email`, `password` (both required)

```json
{ "email": "citizen@mca.test", "password": "Password123!" }
```

**Response 200**: same `data` shape as register (`token` and `user`), message `Logged in`.

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | `Email and password are required` | Either is missing |
| 401 | `Email or password is incorrect` | Wrong email **or** wrong password (same message on purpose, so nobody can find out which emails are registered) |
| 403 | `Staff accounts sign in on the staff portal.` | The email and password are right, but it's an `OFFICER` or `ADMIN` account |
| 429 | `Too many attempts. Please wait 15 minutes and try again.` | More than 10 failed tries from this IP address in 15 minutes |

---

### POST /auth/staff/login

The staff portal's door (frontend page `/staff/login`). Same request, response and errors as `/auth/login`,
but for **officers and admins only**. Citizens and staff sign in at separate places, as on real government portals.

| Status | Message | When |
|---|---|---|
| 403 | `This sign-in is for ministry staff only. Citizens log in on the main site.` | The email and password are right, but it's a `CITIZEN` account |
| 429 | `Too many attempts. Please wait 15 minutes and try again.` | More than 10 failed tries from this IP address in 15 minutes |

Both doors check the portal **after** the password, so a wrong password always gets the same 401 and never reveals which emails exist.

---

### GET /auth/me

Returns the logged-in user, read fresh from the database.

- **Auth:** Logged in (`Authorization: Bearer <token>`)
- **Request body:** None

**Response 200**
```json
{
  "success": true,
  "data": { "user": { "id": 1, "name": "Test Citizen", "email": "citizen@mca.test", "phone": "0970000001", "role": "CITIZEN" } },
  "message": "OK"
}
```

**Errors**

| Status | Message | When |
|---|---|---|
| 401 | `Please log in` | No token, a bad token, an expired token, or the user no longer exists |

---

### PATCH /auth/password

Changes the logged-in user's password. Works for every role.

- **Auth:** Logged in (`Authorization: Bearer <token>`)
- **Request body:**

| Field | Required | Rules |
|---|---|---|
| `currentPassword` | Yes | The password the user has now |
| `newPassword` | Yes | Same rule as register (8 to 72 characters), and different from the current one |

```json
{ "currentPassword": "Password123!", "newPassword": "NewPassword456!" }
```

**Response 200**: a fresh `token` and the `user`, the same `data` shape as login, message `Password changed`.
The frontend replaces its saved token with the new one.

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | `Current password and new password are required` | Either is missing |
| 400 | `New password must be 8 to 72 characters (fewer if you use emoji or accents)` | Breaks the password rule |
| 400 | `New password must be different from the current one` | Same as the current password |
| 400 | `Current password is incorrect` | Wrong current password. 400, not 401: the user is still logged in, so the frontend must not log them out |
| 401 | `Please log in` | No token, a bad token, an expired token, or the account was deleted |
| 429 | `Too many attempts. Please wait 15 minutes and try again.` | More than 5 failed tries from this IP address in 15 minutes |

**Why the current password?** Someone who finds a computer left logged in, or who stole a token, must not be able to lock the real owner out.

**Known limit:** tokens issued before the change keep working until they expire (at most 1 hour).

---

### POST /auth/forgot-password

Starts a password reset: emails the user a one-time link. Works for every role.

- **Auth:** None
- **Request body:** `email` (required)
- **Setting:** `PASSWORD_RESET_URL`, the frontend page the email links to (e.g. `http://localhost:5173/reset-password`)

```json
{ "email": "citizen@mca.test" }
```

**Response 200**, always the same, whether or not an account exists, so nobody can find out which emails are registered:
```json
{ "success": true, "data": null, "message": "If an account exists for this email, we've sent a link to reset the password." }
```

If a live account exists, the server emails the link `PASSWORD_RESET_URL#token=<code>`:
- the code is 64 random hex characters, valid for **30 minutes**, and works **once**;
- only its SHA-256 hash is stored (table `password_resets`), never the code itself;
- asking again cancels any earlier unused code;
- the answer is sent before the email, so a registered email answers as fast as an unknown one.

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | `Email is required` | No email sent |
| 429 | `Too many requests. Please try again in an hour.` | More than 5 requests from this IP address in an hour |

---

### POST /auth/reset-password

Sets a new password with the code from the email link. The frontend page reads the code from the link
(after `#`, so it never reaches a server or a log) and sends it in the body.

- **Auth:** None
- **Request body:**

| Field | Required | Rules |
|---|---|---|
| `token` | Yes | The code from the link |
| `newPassword` | Yes | Same rule as register (8 to 72 characters) |

```json
{ "token": "9f3c…(64 characters)", "newPassword": "NewPassword456!" }
```

**Response 200**: `{ "success": true, "data": null, "message": "Password reset. Please log in with your new password." }`
The code can't be used again, and any other unused codes of that user are cancelled.

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | `Token and new password are required` | Either is missing |
| 400 | `New password must be 8 to 72 characters (fewer if you use emoji or accents)` | Breaks the password rule |
| 400 | `This reset link is invalid or has expired. Please ask for a new one.` | Unknown, used or expired code, or the account was deleted. One message for all, so the answer reveals nothing |
| 429 | `Too many attempts. Please wait 15 minutes and try again.` | More than 10 failed tries from this IP address in 15 minutes |

**Known limit:** login tokens issued before the reset keep working until they expire (at most 1 hour).

### Service endpoints
#### GET /services

Lists published services, sorted by name.

- **Auth:** None
- **Request body:** None

**Response 200**
```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "Artist / Creative Registration", "slug": "artist-registration",
      "description": "Register as a musician, visual artist or performer and receive a registration certificate.",
      "fee": "150" }
  ],
  "message": "Services retrieved"
}
```

`fee` is a string in **kwacha** (a database Decimal). Convert with `Number()`.

---

#### GET /services/:slug

One service with its form and approval steps.

- **Auth:** None
- **Request body:** None

**Response 200** (`formSchema.steps` shortened; the full form is in `form-schemas/event-permit.json`)
```json
{
  "success": true,
  "data": {
    "id": 2,
    "name": "Event / Performance Permit",
    "slug": "event-permit",
    "description": "Apply for a permit to hold a concert, festival or public performance.",
    "formSchema": {
      "version": 1,
      "feeRules": {
        "field": "expectedAttendance", "currency": "ZMW", "unit": "kwacha",
        "amounts": { "under-500": 500, "500-2000": 1500, "2000-10000": 5000, "over-10000": 15000 }
      },
      "steps": [ "..." ],
      "declaration": "..."
    },
    "fee": "500",
    "isPublished": true,
    "createdAt": "2026-11-25T08:00:00.000Z",
    "updatedAt": "2026-11-25T08:00:00.000Z",
    "workflowSteps": [
      { "id": 3, "serviceId": 2, "stepOrder": 1, "name": "Officer Review", "roleRequired": "OFFICER" },
      { "id": 4, "serviceId": 2, "stepOrder": 2, "name": "Permit Approval", "roleRequired": "ADMIN" }
    ]
  },
  "message": "Service retrieved"
}
```

**Money units:** all amounts are in **kwacha**. `fee` is a string (e.g. `"500"`), and `formSchema.feeRules.amounts` are numbers (e.g. `500`).

`formSchema` follows `form-schemas/README.md` (form_schema v1).

**Response 404**
```json
{ "success": false, "data": null, "message": "Service not found" }
```


### Application endpoints
#### POST /applications

Submits a completed form for a service.

- **Auth:** Logged in, role `CITIZEN`
- **Request body:**

| Field | Required | Rules |
|---|---|---|
| `serviceSlug` | Yes | A published service, e.g. `event-permit` |
| `formData` | Yes | The answers, keyed by field `name` from the service's form_schema |

The backend checks `formData` against the service's form_schema v1: required fields, `validation` rules, and `showIf` (a hidden field is not required, and its answer is dropped). Unknown field names are rejected.

**File fields** (validated since mca-backend #64): the answer is the list of document ids from `POST /documents`, e.g. `"nrcCopy": [41]`. A single id on its own is accepted and stored as a list. The `showIf` check runs first, so only the file fields shown are required. Each id must be the citizen's own upload, made for that same field, and not yet part of an application; at most the field's `maxFiles`, no id twice. The documents are linked to the new application in the same transaction as the application itself (see "How a file gets onto an application").

After the save the status hook runs for `SUBMITTED` (actor: the citizen). The case then waits, unassigned, for an administrator to assign it (D6 amended, `PATCH /applications/:id/assign`). Until that endpoint is built, the backend still gives it to the next case officer in turn at submit (mca-backend #64), which moves it to `UNDER_REVIEW` and runs the hook for that too (actor: System). See "Notifications and the status hook".

**Response 201**
```json
{
  "success": true,
  "data": { "id": 12, "referenceNo": "MCA-2026-00012", "status": "SUBMITTED", "currentStep": 1, "fee": "500" },
  "message": "Application submitted"
}
```

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | The first problem found, e.g. `Venue name is required` | `formData` breaks a rule |
| 400 | `Samples of your work must be a list of uploaded file ids` / `… lists the same file twice` / `… can have at most 3 files` | A file answer isn't a list of ids, repeats one, or has more than `maxFiles` |
| 400 | `NRC copy (both sides): a file wasn't found. Upload it again.` | An id doesn't exist or is someone else's upload (same message, so ids can't be probed) |
| 400 | `Passport-size photo: a file was uploaded for a different question` | The document was uploaded for another field |
| 401 | `Please log in` | No or bad token |
| 403 | `Only citizens can apply` | Officer or admin token |
| 409 | `Grants are only for registered artists. Register as an artist first.` | Arts grant: no artist registration at `APPROVED_FOR_ISSUANCE`, or at `PERMIT_ISSUED` with a valid certificate (D9) |
| 409 | `Your registration certificate has expired or been revoked. Renew your registration before applying.` | Arts grant: the registration was issued, but its certificate is `REVOKED` or past `valid_to` (D9) |
| 404 | `Service not found` | Unknown or unpublished slug |
| 409 | `Passport-size photo: a file is already part of another application. Upload it again.` | The document is already linked to an application |
| 409 | `One of your files was just removed or used in another application. Reload the page and try again.` | Two submits raced for the same upload; nothing was saved |

---

#### GET /applications/mine

The logged-in citizen's applications, newest first.

- **Auth:** Logged in, role `CITIZEN`

**Response 200**
```json
{
  "success": true,
  "data": [
    { "id": 12, "referenceNo": "MCA-2026-00012", "status": "SUBMITTED", "currentStep": 1,
      "createdAt": "2026-11-26T09:14:02.000Z",
      "service": { "name": "Event / Performance Permit", "slug": "event-permit" } }
  ],
  "message": "Applications retrieved"
}
```

---

#### GET /applications/:referenceNo

One application with its answers and history.

- **Auth:** The citizen who owns it, or an `OFFICER` / `ADMIN`
- **404** `Application not found` if it doesn't exist **or** belongs to someone else (so nobody can find out which reference numbers exist)

#### PUT /applications/:referenceNo/resubmit

Resubmitting a returned application: the citizen fixes what the case officer asked for (the `REVERTED`
comment) and sends the application back.

- **Auth:** Logged in, role `CITIZEN`, and the owner of the application.
- **Rule:** only while the application is `REVERTED`.
- **Request body:** the same as `POST /applications`, without `serviceSlug`:

```json
{
  "formData": { "...": "the whole form again, every answer" },
  "declaration": { "typedName": "Test Citizen", "agreed": true }
}
```

- `formData` is checked exactly as at submit: required fields, rules, `showIf`, unknown fields, the
  `requires` rule, and the declaration. Until form versions are kept (migration 11), answers are
  checked against the service's current form; the application keeps its `formVersion`.
- **Files replace, per field.** A file field's list is that field's complete new set:
  - ids already on this application for that field are **kept**: send them again;
  - new uploads (`POST /documents`) are **attached**;
  - this application's uploads left out of every list are **unlinked** (and, like any upload that
    isn't part of an application, deleted after 7 days).
  A file that belongs to another application is still refused (409).
- The fee is worked out again from the new answers (e.g. a changed attendance for the event permit).

**What happens**
1. `REVERTED` → `SUBMITTED` at **step 1**: every approval step runs again on the changed answers.
   History: `RESUBMITTED` (from `REVERTED` to `SUBMITTED`, actor: the citizen).
2. If the application has a case officer, it goes straight back to them (`UNDER_REVIEW`, history
   `ASSIGNED`, "Back to the case officer after the applicant's changes"). Without one it is assigned
   as at submit (D6).
3. The status hook runs for `SUBMITTED` again: a new GS1 signed with the declaration, and the GS2
   "Submission received" by email.

**Response 200:** the same shape as `POST /applications`, message `Application resubmitted`.
```json
{ "success": true,
  "data": { "id": 12, "referenceNo": "MCA-2026-00012", "status": "UNDER_REVIEW", "currentStep": 1, "fee": "500", "submittedAt": "..." },
  "message": "Application resubmitted" }
```

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | The first problem found, e.g. `Passport-size photo is required` | `formData` breaks a rule, or a file is missing or uploaded for another question (as at submit) |
| 400 | `Tick the declaration and type your name to submit` | No declaration, not ticked, or not the account's name |
| 401 | `Please log in` | No or bad token |
| 403 | `Only citizens can resubmit` | Officer or admin token |
| 409 | `Grants are only for registered artists...` or `Your registration certificate has expired or been revoked...` | The `requires` rule isn't met any more (D9, as at submit) |
| 404 | `Application not found` | Unknown reference, or someone else's application |
| 409 | `Only an application returned for changes can be resubmitted. This one is UNDER_REVIEW.` | Not `REVERTED` |
| 409 | `Passport-size photo: a file is already part of another application. Upload it again.` | A file id belongs to another application |

---

## Back office endpoints (officers and admins)

Built on branch `feature/back-office-api` in mca-backend, on top of Person 3's `feature/applications-submit`.

### Who works on which case (D6, changed 2 Dec 2026)

- A submitted case is `SUBMITTED` with **no case officer**. Nothing is assigned automatically.
- An **administrator** assigns it to a chosen, active case officer (`PATCH /applications/:id/assign`), which moves it to `UNDER_REVIEW`. Administrators can reassign any open case.
- **Every staff member sees every case** (queue, details, history).
- A **case officer can only act** on cases assigned to them: those have `canAct: true` and make up their "My cases". `PATCH /status` on any other case answers `403`.
- Administrators can act on every case, at any step.

### How an application moves through its approval steps

Each service has approval steps in `workflow_steps`, e.g. the event permit: 1 Officer Review (OFFICER), 2 Permit Approval (ADMIN).

Staff actions (`PATCH /applications/:id/status`), with the statuses of D8:

| Action | From | To |
|---|---|---|
| `APPROVE` on a step that isn't the last | `SUBMITTED` / `UNDER_REVIEW` | `UNDER_REVIEW`, `currentStep` + 1 |
| `APPROVE` on the last step, service with a fee (`fee_amount` > 0) | `SUBMITTED` / `UNDER_REVIEW` | `APPROVED_FOR_PAYMENT` (D8, A3: payment comes next) |
| `APPROVE` on the last step, no fee (e.g. Arts Grant) | `SUBMITTED` / `UNDER_REVIEW` | `APPROVED_FOR_ISSUANCE` |
| `APPROVE` once the payment is verified (`verified_at` set, D12) | `PAYMENT_PAID` | `APPROVED_FOR_ISSUANCE` |
| `REJECT` (comment required) | `SUBMITTED` / `UNDER_REVIEW` / `PAYMENT_PAID` | `REJECTED` (after payment the hook refunds, A3) |
| `RETURN` (comment required) | `SUBMITTED` / `UNDER_REVIEW` | `REVERTED` |

Moves the system makes, not staff:

| Move | Made by |
|---|---|
| `APPROVED_FOR_PAYMENT` → `PENDING_PAYMENT` | The status hook, after creating the invoice (`changeStatus`) |
| `PENDING_PAYMENT` → `PAYMENT_PAID` | `POST /payments/:id/mock-pay` |
| `APPROVED_FOR_ISSUANCE` → `PERMIT_ISSUED` | The status hook, after the GS3 and certificate (`changeStatus`) |

- An `OFFICER` may only act on steps whose `roleRequired` is `OFFICER`, on cases assigned to them. An `ADMIN` may act on any step of any case. At `PAYMENT_PAID` the application is still on its last step, so the same role rule applies.
- Every change writes one `application_history` row with `from_status` and `to_status` (D7). Its `action` is `STEP_APPROVED`, `APPROVED_FOR_PAYMENT`, `APPROVED_FOR_ISSUANCE`, `REJECTED` or `REVERTED` for staff actions, `ASSIGNED`, `REASSIGNED` or `UNASSIGNED` (when an officer is suspended) for assignment, and the new status for system moves. `decided_at` is set on the first `APPROVED_FOR_PAYMENT`, `APPROVED_FOR_ISSUANCE` or `REJECTED` (D5).
- The rules are in `src/modules/applications/workflow.js` (tested in `tests/workflow.test.js`); every status change is saved by `src/modules/applications/statusChange.js`.

---

### GET /applications/queue

- **Auth:** `OFFICER` or `ADMIN`
- **Query (optional):** `status` (comma-separated, default `SUBMITTED,UNDER_REVIEW`), `service` (a slug)
- Oldest first, at most 200.
- Each row also has `assignedOfficerId` and `assignedOfficer` (`{ id, name }` or `null` = unassigned).

**Response 200**
```json
{
  "success": true,
  "data": [
    { "id": 12, "referenceNo": "MCA-2026-00012", "status": "SUBMITTED", "currentStep": 1,
      "createdAt": "2026-11-26T09:14:02.000Z", "updatedAt": "2026-11-26T09:14:02.000Z",
      "applicant": { "name": "Test Citizen" },
      "service": { "name": "Event / Performance Permit", "slug": "event-permit" },
      "step": { "order": 1, "name": "Officer Review", "roleRequired": "OFFICER", "total": 2 },
      "canAct": true }
  ],
  "message": "Queue retrieved"
}
```
`canAct` is `true` when the caller's role may act on the current step **and** (for a case officer) the case is assigned to them.

**Errors:** 400 `Unknown status "X"`, 401, 403 `Only ministry staff can do this`.

---

### GET /applications/:referenceNo

One application with everything needed to review it.

- **Auth:** the citizen who owns it, or `OFFICER` / `ADMIN`
- `data` has: `id`, `referenceNo`, `status`, `currentStep`, `formData`, `createdAt`, `updatedAt`,
  `service` (`id`, `name`, `slug`, `formSchema`), `workflowSteps`, `applicant` (`id`, `name`, `email`, `phone`; never the password hash or NRC),
  `history` (`action`, `comment`, `createdAt`, `actor: { name, role }`), `documents`, `payments` (`amount` in kwacha as a string, `status`, `method`, `paidAt`), `step` and `canAct` (as in the queue).
- **404** `Application not found` if it doesn't exist **or** belongs to someone else.

### GET /applications/:id/history

Just the `history` list from above. Same auth and 404 rule.

---

### PATCH /applications/:id/status

- **Auth:** `OFFICER` or `ADMIN`
- **Request body:**
```json
{ "action": "RETURN", "comment": "Please upload the venue owner's letter of consent." }
```
`comment` is optional for `APPROVE`, required for `REJECT` and `RETURN`, at most 1000 characters.

**Response 200:** the updated application, in the same shape as `GET /applications/:referenceNo`. Message e.g. `Application under review`.

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | `action must be APPROVE, REJECT or RETURN` | Unknown action |
| 400 | `A comment is required when you reject or return an application` | |
| 403 | `Only an admin can act on "Permit Approval"` | Wrong role for the current step |
| 404 | `Application not found` | |
| 409 | `This application is PENDING_PAYMENT and can no longer be changed` | Not `SUBMITTED` / `UNDER_REVIEW` / `PAYMENT_PAID` |
| 409 | `Verify the payment first` | `APPROVE` at `PAYMENT_PAID` before an officer has verified the payment (D12) |
| 409 | `A paid application can only be approved for issuance or rejected` | `RETURN` at `PAYMENT_PAID` |
| 409 | `Someone else just updated this application. Reload the page and check it again.` | Two staff acted at the same moment |

A case officer gets `403 This case is assigned to another case officer. Only they can act on it.` or `403 This case isn’t assigned yet. An administrator assigns it to a case officer first.` for a case that isn't assigned to them.

---

### PATCH /applications/:id/assign

Give an open case to a case officer, or move it to another one. **Administrators only.**

```json
{ "officerId": 7 }
```
- A `SUBMITTED` case moves to `UNDER_REVIEW`; an `UNDER_REVIEW` case keeps its status.
- History: `ASSIGNED` ("Assigned to Mutale Phiri") or `REASSIGNED` ("Reassigned from Test Officer to Mutale Phiri"), with from/to status (D7).
- Assigning to the officer who already has it changes nothing.

**Response 200:** the updated application (same shape as `GET /applications/:referenceNo`), message `Assigned to Mutale Phiri`.

| Status | Message | When |
|---|---|---|
| 400 | `Choose an active case officer` | `officerId` is missing, not an `OFFICER`, or suspended |
| 403 | `Only administrators assign cases` | Caller isn't an `ADMIN` |
| 404 | `Application not found` | |
| 409 | `Only open cases can be assigned. This one is REJECTED.` | Not `SUBMITTED` / `UNDER_REVIEW` |

---

### Admin: service builder

#### POST /services and PUT /services/:id

- **Auth:** `ADMIN`
- **Request body** (PUT replaces the whole service):
```json
{
  "name": "Film Screening Licence",
  "slug": "film-screening-licence",
  "description": "Licence to screen films in public.",
  "fee": 250,
  "isPublished": true,
  "workflowSteps": [ { "name": "Officer Review", "roleRequired": "OFFICER" } ],
  "formSchema": { "version": 1, "steps": [ { "id": "details", "title": "Details", "fields": [ { "name": "filmTitle", "type": "text", "label": "Film title", "required": true } ] } ] }
}
```
- `formSchema` is checked against form_schema v1 (`form-schemas/README.md`): steps, unique camelCase field names, known types, options for `select`/`choice`, `showIf` pointing at a real field.
- **Team rule:** a **published** service whose `feeRules.amounts` has an empty (`null`) amount is refused: 400 `The fee for "500 to 1,999 people" has no amount. Set it before publishing.` Drafts may have gaps.
- Approval steps can't be changed while the service has applications in `SUBMITTED` / `UNDER_REVIEW` (409).

- **Form versions (D4):** creating a service keeps its form as version 1 (`APPROVED`). Saving with a
  changed form keeps it as the next version, approved by the admin who saved it, and the live form's
  `version` becomes that number. Saving without changing the form adds no version.

**Responses:** 201 `Service created` / 200 `Service saved`, with the service and its `workflowSteps`. 400 for the first problem found, 403 for non-admins, 404 unknown id, 409 `A service with this slug already exists`.

#### DELETE /services/:id

Soft delete (D16, migration 11). Admin only.

- A service **with applications** is never really deleted: `deleted_at` is set and it is unpublished.
  Every row stays (applications, history, documents, payments), and citizens still see their own
  applications. Response 200 `Service hidden: it has 3 application(s), so it is kept but no longer offered`,
  `data: { id, deleted: "hidden", applications: 3 }`.
- A service **nobody has applied for** is deleted for real, with its steps and form versions.
  Response 200 `Service deleted`, `data: { id, deleted: "removed", applications: 0 }`.
- A deleted service is gone from `GET /services`, `GET /services/:slug` (404), `GET /admin/services`
  and `GET /admin/services/:id` (404), and `POST /applications` answers 404 `Service not found`.
- 403 for non-admins; 404 `Service not found` if unknown or already deleted.

### Form versions (D4, A11, migration 12)

Every version of a service's form is kept in `form_versions` (`version`, `formSchema`, `status`,
`changedBy`, `approvedBy`, `createdAt`, `approvedAt`). **Case officers propose a change; only an
administrator approves it** before it goes live. The live form stays `services.formSchema` (what
`GET /services/:slug` returns), and its `version` is the newest approved version.

| `status` | Meaning |
|---|---|
| `PENDING_APPROVAL` | Proposed, waiting for an administrator. Not live |
| `APPROVED` | Approved; the newest approved version is the live form |
| `DRAFT` | Returned by the administrator. Not live; propose again with changes |

**Applications keep the version they started on** (`applications.formVersion`): a resubmit is checked
against that version, not the newest one.

#### GET /services/:id/form-versions

Every version, newest first, without the forms: `[{ id, version, status, createdAt, approvedAt, changedBy: { id, name } | null, approvedBy: { id, name } | null }]`.
Officer or admin. 404 `Service not found`.

#### GET /services/:id/form-versions/:version

One version, with its `formSchema` (e.g. to compare it with the live form before approving). Officer or admin. 404 `Form version not found`.

#### POST /services/:id/form-versions

Proposes a change. Officer or admin. Body: `{ "formSchema": { ... } }`, checked like the builder's
`formSchema` (400 for the first problem). The server numbers it (the next version) and sets
`formSchema.version` to match.

**Response 201** `Version 4 saved and waiting for an administrator's approval`, with the version (`status: "PENDING_APPROVAL"`).

| Status | Message | When |
|---|---|---|
| 400 | e.g. `The form needs at least one step` | The form breaks a form_schema v1 rule |
| 400 | `This is the same as the live form: change something first` | Nothing changed |
| 403 | `Only ministry staff can do this` | Citizen token |
| 404 | `Service not found` | Unknown or deleted service |
| 409 | `Version 3 is already waiting for approval. Ask an administrator to approve or return it first.` | One change waits at a time |

#### PATCH /services/:id/form-versions/:version/approve and /return

Admin only (403 `Only an administrator can approve form changes`).

- **approve:** the version becomes `APPROVED` (`approvedBy`, `approvedAt`) and is the live form from now on.
  200 `Version 4 approved: it is now the live form`.
- **return:** the version goes back to `DRAFT` and never goes live. 200 `Version 4 returned to draft`.
- 404 `Form version not found`; 409 `Version 4 is APPROVED, not waiting for approval` if it was already decided.

#### GET /admin/services

Every service, **including unpublished ones**: `id`, `name`, `slug`, `fee`, `isPublished`, `updatedAt`, `_count: { applications, workflowSteps }`. Admin only.

#### GET /admin/services/:id

One service with its `workflowSteps`, to load into the builder. Admin only. 404 if unknown.

### Admin: staff accounts

Case officers (`OFFICER`) and administrators (`ADMIN`) are created **only** here, by an administrator.
`POST /auth/register` can only ever make `CITIZEN` accounts. All three endpoints need an `ADMIN` token (else 401/403).

#### GET /admin/staff

Every officer and administrator (never citizens): `id`, `name`, `email`, `phone`, `role`, `createdAt`. Administrators first, then by name.

#### POST /admin/staff

```json
{ "name": "Mutale Phiri", "email": "mutale.phiri@mca.test", "phone": "0977123456", "role": "OFFICER", "password": "jrpa-pTtp-746" }
```
- `name`, `email`, `phone` and `password` follow the same rules as `POST /auth/register`.
- `role` must be `OFFICER` or `ADMIN` (400 otherwise).
- `password` is a temporary password the administrator gives the new staff member privately. The frontend generates one.
- **201** `Staff account created` with the new user (no password hash). **409** `An account with this email already exists`.

#### PATCH /admin/staff/:id

Change a staff member's role, **suspend** their access, or restore it. Send either or both:
```json
{ "role": "ADMIN" }
{ "suspended": true }
{ "suspended": false }
```
| Status | Message | When |
|---|---|---|
| 200 | `Role updated` / `Account suspended` / `Account restored` | |
| 400 | `You can’t change your own account. Ask another administrator.` | `:id` is the caller |
| 400 | `Send a role or suspended` | Neither was sent |
| 404 | `Staff member not found` | Unknown id, or the account is a citizen's |
| 409 | `There must always be at least one active administrator` | Demoting or suspending the last active administrator |

**Suspending** (`users.suspended_at`, migration 10):
- the person can't sign in: `POST /auth/staff/login` answers `403 This account is suspended. Contact an administrator.`;
- an open session stops at once: every staff request and `GET /auth/me` answer `401 Please log in`;
- their open cases (`SUBMITTED` / `UNDER_REVIEW`) go back to unassigned, each with an `UNASSIGNED` history row. The response has `unassignedCases` (how many).

Role changes and suspensions apply **immediately**: staff routes read the account fresh from the database (`requireActiveAccount` middleware) instead of trusting the 1-hour token.

`GET /admin/staff` rows also have `suspendedAt` (`null` = active).

#### GET /admin/stats

Numbers for the dashboard. Admin only.
```json
{
  "total": 12, "open": 5, "overdue": 1, "slaDays": 7,
  "byStatus": { "DRAFT": 0, "SUBMITTED": 3, "UNDER_REVIEW": 2, "RETURNED": 1, "APPROVED": 5, "REJECTED": 1, "ISSUED": 0 },
  "byService": [ { "id": 2, "name": "Event / Performance Permit", "slug": "event-permit", "isPublished": true, "total": 7, "open": 3, "counts": { "SUBMITTED": 2, "...": 0 } } ],
  "fees": { "PENDING": "6500", "PAID": "0" },
  "recentActivity": [ { "id": 40, "action": "APPROVED", "createdAt": "...", "actor": { "name": "Test Admin", "role": "ADMIN" }, "referenceNo": "MCA-2026-00001", "serviceName": "Event / Performance Permit" } ]
}
```
`overdue` = open applications older than `slaDays`. `unassigned` = open applications waiting for an administrator to assign a case officer.

## Documents, payments and certificates (Person 6)

Follows the DB design decisions in `docs/decisions/2026-11-27-db-design.md` (D10, D12, D13, A1-A8).
Statuses are the 10 of D8: `DRAFT`, `SUBMITTED`, `UNDER_REVIEW`, `APPROVED_FOR_PAYMENT`,
`PENDING_PAYMENT`, `PAYMENT_PAID`, `APPROVED_FOR_ISSUANCE`, `PERMIT_ISSUED`, `REVERTED`, `REJECTED`.

### How a file gets onto an application

1. The citizen uploads each file **before** submitting: `POST /documents` returns document ids.
   A document belongs to the user; its `application_id` stays empty until submit (D10).
2. In `POST /applications`, a file field's answer is the **list of those ids**, e.g. `"venuePermission": [41]`.
3. On submit, the backend checks each id belongs to this user and this field, is not attached to
   another application, and respects the field's `maxFiles`. Then it links the documents to the application.
   **Built (2 Dec):** `validateFormData.js` checks each file answer is a list of ids, that required file
   questions have at least one and `maxFiles` isn't exceeded; `attachFiles.js` checks each document and links it,
   inside the submit transaction (if anything is wrong, nothing is saved).

   | Status | Message | When |
   |---|---|---|
   | 400 | `Copy of NRC is required` | A required file question is empty |
   | 400 | `Copy of NRC: upload at most 1 file` | More ids than `maxFiles` |
   | 400 | `Copy of NRC: a file wasn't found. Please upload it again.` | Unknown id, or someone else's file |
   | 400 | `Copy of NRC: a file was uploaded for a different question` | The document's `field_name` is another question |
   | 409 | `Copy of NRC: a file is already part of another application` | Already linked to an application |
   **Exception:** the Arts Grant may reuse documents already attached to the citizen's own artist
   registration (D9, D10). Those keep their link to the registration. Which questions can be reused is
   in the grant form's `requires.reuseDocuments` (`nrcCopy`, `nrcFront`, `nrcBack`, `photo`,
   `workSamples`). The grant's officer sees them in the grant's documents list and can open them
   (security check G6, see `GET /documents/:id`).
4. When an application is `REVERTED`, the citizen uploads new files the same way and resubmits with
   `PUT /applications/:referenceNo/resubmit`: each file field's list replaces that field's files
   (send the old ids to keep them). See that endpoint.

Uploads never attached to an application are deleted after **7 days**, so a citizen can take their
time over a long form.

Files are stored on the server's disk, outside Git and outside any public folder. They are only
ever served through `GET /documents/:id`, which checks who is asking. Each file is saved under a random name (e.g. `3f9c…e1.pdf`); `originalName` is kept only for the download, never used as a path.

### Document endpoints
#### POST /documents

Uploads the file(s) for one file field of a service's form.

- **Auth:** Logged in, role `CITIZEN`
- **Request body:** `multipart/form-data` (not JSON)

| Field | Required | Rules |
|---|---|---|
| `serviceSlug` | Yes | A published service, e.g. `event-permit` |
| `fieldName` | Yes | A field of type `file` in that service's form, e.g. `venuePermission` |
| `files` | Yes | One or more files: JPEG, PNG or PDF, at most 2 MB each (A4), checked against the field's `accept`, `maxSizeMB` and `maxFiles` |

Send `serviceSlug` and `fieldName` **before** `files` in the form data, so the server knows the field's rules before the file arrives.

The file type is worked out from the file's **content** (its first bytes), not from its name or
extension. A `.pdf` that is really something else is refused.

**Response 201**
```json
{
  "success": true,
  "data": {
    "documents": [
      { "id": 41, "kind": "UPLOAD", "fieldName": "venuePermission", "originalName": "venue-letter.pdf", "mimeType": "application/pdf", "sizeBytes": 248331, "uploadedAt": "2026-12-01T09:30:00.000Z" }
    ]
  },
  "message": "File uploaded"
}
```

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | `serviceSlug is required` | No slug sent |
| 400 | `fieldName is required` | No field name sent |
| 400 | `Choose a file to upload` | No file sent |
| 400 | `venuePermission is not a file field of this service` | Unknown field, or not `type: "file"` |
| 400 | `Venue permission must be a JPEG, PNG or PDF file` | Type not in `accept` |
| 400 | `Venue permission must be 2 MB or smaller` | Bigger than `maxSizeMB` |
| 400 | `Venue permission takes at most 1 file` | More than `maxFiles` in this upload (checked again in total on submit) |
| 400 | `venue-letter.pdf is empty` | A file of 0 bytes |
| 400 | `Each file must be 2 MB or smaller` | Over the 2 MB cap for any upload (checked while reading, before the field rules) |
| 400 | `Send at most 10 files at once` | More than 10 files in one request |
| 400 | `Send the files in a form field called "files"` | Files sent under another form field name |
| 400 | `Send the upload as multipart/form-data` | Not a multipart request |
| 401 | `Please log in` | No or bad token |
| 403 | `Only citizens can upload application files` | Officer or admin token |
| 409 | `You have 30 files not yet part of an application (the limit is 30). Remove some, or submit your application first.` | Too many uploads waiting (G2); they are deleted after 7 days if never attached (D10) |
| 404 | `Service not found` | Unknown or unpublished slug |
| 429 | `Too many uploads, try again in a minute` | More than 30 upload requests in a minute from one account (G2). Checked before the files are read; comes with a `Retry-After` header |

---

#### GET /documents/:id

Downloads one file: an upload, or a generated document (GS1, GS2, GS3, letter).

- **Auth:** Logged in. Allowed (A5): the owner, the application's **assigned case officer** (`assigned_officer_id`, D6) and admins.
  Also (G6): the officer assigned to the citizen's **open** Arts Grant may open the uploads the grant reuses
  from the citizen's **approved** artist registration (questions in `requires.reuseDocuments` only; never the
  registration's GS1 or other files). Open = not `DRAFT`, `REJECTED` or `PERMIT_ISSUED`.
  "Approved" (D9, amended 2 Dec) = `APPROVED_FOR_ISSUANCE`, or `PERMIT_ISSUED` with a certificate that is `VALID` (not revoked) and not past `valid_to`.
- **Response 200:** the file itself (not JSON), with these headers:
  - `Content-Type`: the stored `mimeType`
  - `Content-Disposition: attachment; filename="<originalName>"; filename*=UTF-8''<encoded name>` (downloads, never opens inside the site)
  - `X-Content-Type-Options: nosniff` (the browser must not guess another type)
  - `Cache-Control: private, no-store` (personal documents are never cached)

**Errors** (JSON, as usual)

| Status | Message | When |
|---|---|---|
| 401 | `Please log in` | No or bad token |
| 403 | `Only the assigned case officer can open this file` | An officer who isn't assigned to the application |
| 404 | `Document not found` | Unknown id, **or** a citizen asking for someone else's file, **or** the file is missing on the server |

A citizen gets 404 rather than 403 for another person's file, so ids can't be used to find out which documents exist.

---

#### DELETE /documents/:id

Removes a wrong upload before it is used.

- **Auth:** Logged in, the owner only
- **Rule:** only while the document is **not attached** to an application. Generated documents can't be deleted.

**Response 200:** `{ "success": true, "data": null, "message": "File removed" }`. The file is deleted from disk too.

**Errors:** 401, 404 `Document not found` (unknown id or someone else's), 409 `This file is part of an application and can't be removed`.

---

#### GET /applications/:referenceNo/documents

Lists every document of one application: the citizen's uploads and the generated ones (GS1, GS2
notices, letters, invoice, receipt, GS3). Each is downloaded with `GET /documents/:id`.

- **Auth:** Logged in. The owner, the assigned case officer and admins (A5).

**Response 200**
```json
{
  "success": true,
  "data": {
    "documents": [
      { "id": 41, "kind": "UPLOAD", "fieldName": "venuePermission", "originalName": "venue-letter.pdf", "mimeType": "application/pdf", "sizeBytes": 248331, "uploadedAt": "2026-12-01T09:30:00.000Z", "reusedFrom": null },
      { "id": 52, "kind": "GS1", "fieldName": null, "originalName": "GS1-MCA-2026-00012.pdf", "mimeType": "application/pdf", "sizeBytes": 91210, "uploadedAt": "2026-12-01T09:40:00.000Z", "reusedFrom": null },
      { "id": 53, "kind": "GS2", "fieldName": null, "originalName": "GS2-submission-received-MCA-2026-00012.pdf", "mimeType": "application/pdf", "sizeBytes": 60433, "uploadedAt": "2026-12-01T09:40:01.000Z", "reusedFrom": null }
    ]
  },
  "message": "Documents retrieved"
}
```

**Errors:** 401, 403 `Only the assigned case officer can see these documents`, 404 `Application not found` (also for a citizen asking about someone else's application).

Oldest first. Only documents already part of the application (uploads not yet submitted aren't listed). Never returns the stored file path (A5).

`reusedFrom` (G6): for an Arts Grant, the list also shows the registration uploads it reuses, **after** its own
documents, with `reusedFrom` set to the registration's reference (e.g. `"MCA-2026-00004"`). They come from the
citizen's newest approved artist registration (D9: a revoked or expired registration certificate doesn't count),
questions in `requires.reuseDocuments` only. Every other document
has `reusedFrom: null`.

---

### Payment endpoints

Payment comes **after** approval for payment (A3), not at submit:

`APPROVED_FOR_PAYMENT` → invoice → `PENDING_PAYMENT` → mock pay → `PAYMENT_PAID`

- `POST /applications` saves the fee as `fee_amount` (D3). It does **not** create a payment.
- When an admin moves the application to `APPROVED_FOR_PAYMENT`, the status hook (see Notifications)
  creates the payment: invoice number `INV-YYYY-NNNNN` (A2), amount copied from `fee_amount`,
  status `PENDING`, an `INVOICE` document, then moves the application to `PENDING_PAYMENT` through
  Person 3's `changeStatus` (see Notifications).
- The Arts Grant has no fee and skips payment (`UNDER_REVIEW` → `APPROVED_FOR_ISSUANCE`).

The payment's `id` comes back in `GET /applications/:referenceNo` under `payments`.

#### POST /payments/:id/mock-pay

Pays an invoice with the mock provider (no real money). For development and demos only:
**opt-in**: it only works when the backend has `ENABLE_MOCK_PAYMENTS=true`, and never when
`NODE_ENV=production`. Otherwise it answers 404, as if it didn't exist (security check G1).

- **Auth:** Logged in, role `CITIZEN`, owner of the payment's application
- **Rule:** the application must be `PENDING_PAYMENT` and the payment `PENDING`
- **Request body:**

| Field | Required | Rules |
|---|---|---|
| `method` | Yes | `MOCK` for now. Later: `MOBILE_MONEY`, `CARD`, `BANK` |

On success: payment `PAID` with `receipt_no` `RCP-YYYY-NNNNN`, `provider_reference` and `paid_at`;
a `RECEIPT` document (it shows the payment method); the application moves to `PAYMENT_PAID`.
The payment and the status change are saved in one transaction (`applyStatusChange(tx, …)`), then the
hook runs for `PAYMENT_PAID`.
The invoice and receipt PDFs are listed in `GET /applications/:referenceNo/documents`.

**Response 200**
```json
{
  "success": true,
  "data": {
    "id": 7, "amount": "1500", "status": "PAID", "method": "MOCK",
    "invoiceNo": "INV-2026-00007", "receiptNo": "RCP-2026-00007", "providerReference": "MOCK-5f2c9a1e",
    "paidAt": "2026-12-01T09:45:00.000Z", "applicationStatus": "PAYMENT_PAID"
  },
  "message": "Payment received"
}
```

**Errors**

| Status | Message | When |
|---|---|---|
| 400 | `method must be MOCK` | Missing or unknown method |
| 401 | `Please log in` | No or bad token |
| 403 | `Only citizens can pay` | Officer or admin token |
| 404 | `Payment not found` | Unknown id, someone else's payment, or production |
| 409 | `This payment is already PAID` | Payment status is not `PENDING` |
| 409 | `This application is not waiting for payment` | Application is not `PENDING_PAYMENT` |

---

#### PATCH /payments/:id/verify

The case officer confirms the payment arrived, before the admin approves for issuance. A check, not a
status (D12): it records `verified_by_id` and `verified_at`.

- **Auth:** Logged in. The application's assigned case officer, or an admin
- **Rule:** the payment must be `PAID` and not yet verified
- **Request body:** none

**Response 200:** the payment with `verifiedBy: { id, name }` and `verifiedAt`. Message `Payment verified`.

**Errors:** 401, 403 `Only the assigned case officer can verify this payment`, 404 `Payment not found`, 409 `This payment is not PAID yet`, 409 `This payment is already verified`.

Person 3's status change refuses `PAYMENT_PAID` → `APPROVED_FOR_ISSUANCE` with 409 `Verify the payment first`
until `verified_at` is set (added with the payment statuses, after migration 6).

---

### Certificate endpoints

All three services issue a **GS3** (artist certificate, event permit, grant certificate) and a
**letter** (certificate letter, decision letter with conditions, award letter). When an admin
approves and signs for issuance (`APPROVED_FOR_ISSUANCE`), the status hook generates both PDFs
(`GS3` and `LETTER` documents) and the GS2 "Permit issued", saves the certificate (D13:
`certificate_no` `CRT-YYYY-NNNNN`, random `verification_code`, `valid_from`, `valid_to`, `status`
`VALID`) and the signature (A1: signer, role, `signed_at`, `sha256` of the final PDF), then moves the
application to `PERMIT_ISSUED` through Person 3's `changeStatus`.

The GS3 carries a QR code linking to the public verify page, the placeholder emblem and the
"SPECIMEN, student project, not valid" watermark (A7).

#### GET /certificates/:id/pdf

Downloads the GS3 PDF. Same access rule and 403/404 behaviour as `GET /documents/:id`.

---

#### PATCH /certificates/:id/revoke

Revokes a certificate, e.g. a permit issued by mistake. It can't be undone; a new application is needed.

- **Auth:** Logged in, role `ADMIN`
- **Request body:**

| Field | Required | Rules |
|---|---|---|
| `reason` | Yes | 1 to 1000 characters. Shown on the verify page as "Revoked", not the reason itself |

**Response 200:** `{ id, certificateNo, status: "REVOKED", revokedAt, revokeReason }`, message `Certificate revoked`.
The revocation is also written to the application's history (`action: "CERTIFICATE_REVOKED"`, with the reason as comment).

**Errors:** 400 `A reason is required to revoke a certificate`, 400 `Keep the reason to 1000 characters or fewer`, 401, 403 `Only an admin can revoke a certificate`, 404 `Certificate not found`, 409 `This certificate is already revoked`.

---

#### GET /verify/:code

Public check that a certificate is genuine (what the QR code opens). Shows as little personal data as possible.

- **Auth:** None
- **Limits:** 30 checks a minute per address, so codes can't be guessed by trying many (429 `Too many checks, try again later`)
- **Code:** 16 to 32 URL-safe characters (the GS3 uses 22). Anything else gets the same 404 without reaching the database
- **Header:** `Cache-Control: no-store`, so a revocation shows at once

**Response 200**
```json
{
  "success": true,
  "data": {
    "certificateNo": "CRT-2026-00003",
    "serviceName": "Artist / Creative Registration",
    "holderName": "Test Citizen",
    "issuedAt": "2026-12-01T10:00:00.000Z",
    "validFrom": "2026-12-01T10:00:00.000Z",
    "validTo": "2027-12-01T10:00:00.000Z",
    "status": "VALID",
    "signature": {
      "signer": "Test Admin",
      "role": "ADMIN",
      "signedAt": "2026-12-01T10:00:00.000Z",
      "sha256": "9b1f…c4d2",
      "fingerprintMatches": true
    }
  },
  "message": "Certificate found"
}
```
- `status` is `VALID`, `REVOKED`, `EXPIRED` (after `validTo`) or `NOT_YET_VALID` (before `validFrom`, e.g. an event permit before the event).
- **Fingerprint check:** the server hashes the stored GS3 PDF again and compares it with the `sha256`
  saved when it was signed (A1). `fingerprintMatches: false` means the stored file changed after
  signing. Anyone can also hash their own copy and compare it with `sha256`.
- `signature` is `null` while a certificate has no signature row yet.
- Never returns an NRC, email, phone, bank details or form answers.

**Response 404:** `No certificate matches this code`.

---

### Settings (Person 6, in the backend `.env`)

| Setting | Example | Used for |
|---|---|---|
| `UPLOAD_DIR` | `./storage` | Where uploaded and generated files are saved (kept out of Git) |
| `SMTP_HOST`, `SMTP_PORT` | `localhost`, `1025` | Where emails go (Mailpit in development) |
| `MAIL_FROM` | `Ministry of Culture and Arts (SPECIMEN) <no-reply@mca.test>` | The sender of every email |
| `PUBLIC_VERIFY_URL` | `http://localhost:5000/api/verify` | The address in the GS3 QR code; for a phone demo, the PC's network address |
| `ENABLE_MOCK_PAYMENTS` | `true` | Turns on mock payments for development and demos; off unless exactly `true`, always off in production. Never set it on a real server |
| `MINISTRY_STATION` | `Head Office, Lusaka` | The station in the signature block: "Location: Ministry of Culture and Arts, <station>" |

### Generated documents (no endpoint)

Adapted from the government GS forms. All are PDFs with the placeholder emblem and the
"SPECIMEN, student project, not valid" watermark (A7), stored as documents of the matching `kind`.

| Document | When | Contents | Who sees it |
|---|---|---|---|
| **GS1** Application for a Government Service | `SUBMITTED` | Case details, applicant, consent disclaimer, applicant signature; Annex A applicant details, Annex B service details (all form answers, labelled from the form_schema), Annex C eligibility (grant: the approved artist registration; all: uploaded documents) | Applicant, staff on the case |
| **GS2** Notice of Government Action | `SUBMITTED` ("Submission received"), `REVERTED` ("Returned for changes"), `REJECTED` ("Not approved"), `PENDING_PAYMENT` ("Payment required"), `PERMIT_ISSUED` ("Permit issued") | Case details, notice type, action required, instructions, document links, final decision, help desk | Applicant (also emailed) |
| **LETTER** | Made at `APPROVED_FOR_PAYMENT` (decision letter) and `APPROVED_FOR_ISSUANCE` (artist certificate / event permit / grant award letter); emailed at `PENDING_PAYMENT` and `PERMIT_ISSUED` | The decision, conditions for the event permit | Applicant, staff |
| **INVOICE** | `APPROVED_FOR_PAYMENT` | `INV-` number, amount (kwacha), service, reference | Applicant, staff |
| **RECEIPT** | `PAYMENT_PAID` | `RCP-` number, amount, **method**, `paid_at`, provider reference | Applicant, staff |
| **GS3** Authorisation Document | Made at `APPROVED_FOR_ISSUANCE` with the certificate; emailed at `PERMIT_ISSUED` | QR code to `/api/verify/:code`, issuing authority "Ministry of Culture and Arts", document number, valid from/to, holder, service details, conditions, digital signature | Applicant, staff, anyone verifying |

Fields we don't collect (passport, representative, village) are left out of the GS layouts.

**Signature block** (on every signed document, like the government one): emblem, then
"Digitally signed by: `<name>` / Reason: `<reference no.>` / Location: Ministry of Culture and Arts,
`<station>` / Date: `<date time>`". Each signature is stored (A1: signer, role, application,
document, reason, location, `signed_at`, `sha256` of the final PDF). The admin signs the decision
letter at `APPROVED_FOR_PAYMENT` and the GS3 and letter at `APPROVED_FOR_ISSUANCE`.

**Applicant's signature on the GS1 (agreed with Person 3):** `POST /applications` requires, outside
`formData`, `"declaration": { "typedName": "Test Citizen", "agreed": true }`. Without `agreed: true`,
or with a `typedName` that doesn't match the account's name (ignoring case and spaces), it answers
400 `Tick the declaration and type your name to submit`. Person 3 passes the declaration to the hook
in `extra` (below; mca-backend #71), and the hook stores it in `signatures` as `APPLICANT_DECLARATION`
with the GS1's fingerprint (#69). The GS1 shows the typed name, the declaration tick, the time and the
PDF's fingerprint.

### Notifications and the status hook (no endpoint)

Agreed with Person 3 (PR #42):

```js
onStatusChange(application, from, to, actor, comment, extra = {})
```

- **Where:** `src/modules/notifications/onStatusChange.js` (Person 6). Person 3's `updateStatus` and the
  submit call it **after** the status and history are saved, outside the transaction, **without
  waiting** for it: `onStatusChange(...).catch(...)`. A slow PDF never delays the officer's answer.
- `actor` is who made the change: `{ id, name, role }`. Person 3 looks up the name. Changes made by the
  system (e.g. the hook's moves to `PENDING_PAYMENT` and `PERMIT_ISSUED`) use `{ id: null, name: 'System', role: 'SYSTEM' }` when the
  hook is called.
- `comment` is the officer's comment or `null`. `extra` carries anything else, e.g. `{ declaration }` at submit.
- **The hook never writes a status itself.** For the system moves (`APPROVED_FOR_PAYMENT` →
  `PENDING_PAYMENT`, `APPROVED_FOR_ISSUANCE` → `PERMIT_ISSUED`) it calls Person 3's
  `changeStatus(applicationId, to, actor, comment)`, which saves the status and its history row
  (D7, `from_status` / `to_status`) in its own transaction and then calls the hook again for the new
  status. So every change has history and fires the hook. The hook for `PENDING_PAYMENT` and
  `PERMIT_ISSUED` only sends emails, so there is no loop. `changeStatus` refuses (409) any other move.
- **History needs a user.** `application_history.actor_id` can't be empty, so for a system move the hook
  passes `{ ...SYSTEM_ACTOR, id: <the id of the person whose change triggered it> }`, e.g. the admin who
  approved for payment.
- **Saving something else in the same transaction** (e.g. mock pay: the payment and `PAYMENT_PAID`
  together): call `applyStatusChange(tx, application, to, actor, { comment, action, currentStep })` inside
  your transaction, then `notify(application, from, to, actor, comment)` after it commits. Both are in
  `src/modules/applications/statusChange.js`; `actorFor(auth)` gives the `{ id, name, role }` for a token.
- The hook catches its own errors and logs them without personal data (D18); it never throws back.
- **All or nothing (mca-backend #73):** each status's documents are saved in one transaction. If any part
  fails, none of its rows are kept and the files already written are deleted. Order: documents, then the
  email (sent even if the documents failed), then the system move.
- **Stuck cases:** if the documents or the system move fail at `APPROVED_FOR_PAYMENT` or
  `APPROVED_FOR_ISSUANCE`, nothing moves the case on. `npm run retry:stuck` re-runs the hook for cases at
  those statuses for more than 5 minutes, as the admin who approved them. A re-run never makes a second
  invoice, letter or certificate.

| `to` | What the hook does |
|---|---|
| `SUBMITTED` | GS1 (signed by the applicant from `extra.declaration`) and GS2 "Submission received"; emails the GS2 |
| `REVERTED` | GS2 "Returned for changes" with the officer's `comment` (what to fix); emails it |
| `APPROVED_FOR_PAYMENT` | Creates the payment (invoice `INV-`), decision letter (signed by `actor`), invoice PDF; then `changeStatus(id, 'PENDING_PAYMENT', System)`. No email of its own |
| `PENDING_PAYMENT` | GS2 "Payment required"; emails it with the invoice and the decision letter |
| `PAYMENT_PAID` | Receipt; emails it |
| `APPROVED_FOR_ISSUANCE` | Certificate (`CRT-`, 128-bit code), GS3 and letter (both signed by `actor`); then `changeStatus(id, 'PERMIT_ISSUED', System)`. No email of its own |
| `PERMIT_ISSUED` | GS2 "Permit issued"; emails it with the GS3 and letter |
| `REJECTED` | After payment, the payment becomes `REFUNDED` (A3); GS2 "Not approved" with the `comment`; emails it |

The `SUBMITTED` email goes out with the GS2 "Submission received". Emails go to Mailpit
(`http://localhost:8025`) in development (A6). If an email fails, the status change still stands.

### Open questions (for the DB session)
- **Decided 26 Nov: kwacha everywhere.** 
- **File fields:** decided. Uploads exist (`POST /documents`), so file answers are checked and the files attached on submit (see "How a file gets onto an application"; mca-backend #64).
- **Person 6: certificates.** Decided: number format `CRT-YYYY-NNNNN` (A2), separate from the application's `MCA-` reference. Validity (team lead): Artist Registration 5 years, Event Permit the event's start to end (Lusaka time), Arts Grant the project period (12 months if none) (mca-backend #66). The decision log's A8 still says 12 months for all: Person 1 to update it.
- **Person 6: GS2 for REVERTED and REJECTED.** Decided and built (#69).
- **Person 6 with the team lead:** the standard conditions printed on the GS3 and letter are still to be written into the decision log.
