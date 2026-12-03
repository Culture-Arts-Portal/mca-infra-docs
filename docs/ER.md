# Database ER diagram

Reflects the DB design session of 27 Nov 2026, amended 1-2 Dec 2026
(see `docs/decisions/2026-11-27-db-design.md`).
Organisations and group members live in `applications.form_data` for now (D14).

```mermaid
erDiagram
    users ||--o{ applications : submits
    users |o--o{ applications : "case officer"
    services ||--o{ workflow_steps : has
    services ||--o{ applications : receives
    services ||--o{ form_versions : "keeps versions"
    users ||--o{ form_versions : "changes / approves"
    users ||--o{ application_history : "acts in"
    applications ||--o{ application_history : logs
    users ||--o{ documents : owns
    applications |o--o{ documents : "attached to"
    applications ||--o{ payments : has
    users |o--o{ payments : verifies
    applications ||--o| certificates : produces
    users ||--o{ signatures : signs
    applications ||--o{ signatures : has
    documents ||--o| signatures : "signed as"
    counters {
        string name
        int year
        int value
    }
```

`counters` stands alone: it issues the MCA-, INV-, RCP- and CRT- numbers, one counter per prefix per year.
`users` and `services` also have `deleted_at` for soft delete (D16).
