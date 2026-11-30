# Ran-Tevu

[![tests](https://github.com/ntinosgkiou-code/ran-tevu/actions/workflows/tests.yml/badge.svg)](https://github.com/ntinosgkiou-code/ran-tevu/actions/workflows/tests.yml)

Booking and back-office platform for small Greek clinics. Patients book through a chat that reads real availability;
the clinic gets a day view, patient files with encrypted clinical notes, invoicing with Greek VAT rules, Stripe
billing, a voice receptionist and a FHIR R4 export.

**Status:** offline since October 2026. It ran on Railway with a password-gated pilot and did not reach paying
customers. This is a source snapshot: secrets, patient data and business documents are excluded, and contact details
are replaced with placeholders. Code and docs are in English; patient- and clinic-facing screens are in Greek.

## What it does

- **Chat booking.** An LLM (Anthropic Claude) turns "Tuesday after 5" into a slot query, checks
  availability in the database and books. The model proposes; the server validates the slot and writes the booking.
- **Back office.** Day view with check-in, patient folders, invoicing with the Greek VAT medical exemption, payments,
  inventory, and an outstanding-balance ledger.
- **Back-office assistant.** Natural-language requests ("who hasn't paid this month?") go through
  ask → propose → approve → execute. Nothing changes until the clinician approves.
- **No-show recovery.** A scheduled loop finds no-shows and lapsed patients and drafts win-back messages. Every
  message needs consent and approval, and is logged.
- **Channels.** SMS (Twilio), email (Resend), and a voice receptionist (Vapi, ElevenLabs Greek voice, Twilio) on the
  same booking core.
- **Billing.** Stripe subscriptions with a 14-day trial; provisioning is driven by webhooks.
- **FHIR R4.** Appointments, patients and invoices exposed as FHIR resources.

## Architecture

```text
 patient chat / voice / SMS ──► Flask app (app.py + routes/ blueprints, ~270 endpoints)
                                   │
            ┌──────────────────────┼─────────────────────────┐
            ▼                      ▼                         ▼
   booking core              back office                 billing
   database.py (SQLite,      back_office*.py,            Stripe webhooks →
   29 tables, `slug` per     autonomous_loop.py          provisioning.py
   tenant)                   (APScheduler)
            │                      │
            └──────► clinic_bridge.py (in-process event bus) ──► fhir_bridge.py
```

- **Tenancy.** One SQLite database; every table carries the clinic's `slug` and every query filters on it.
- **Encryption at rest.** Clinical fields are encrypted with Fernet through `MultiFernet`, so keys can be rotated.
  In production the app refuses to start without a real key instead of falling back to a derived one.
- **Auth.** Constant-time comparison for admin tokens; per-clinic access links are HMAC-signed.
- **Scheduling.** APScheduler runs reminders, weekly reports and the recovery loop inside the web process.

## Layout

```text
app.py                    Flask app, route registration, chat-booking endpoint
database.py               schema and all data access
back_office.py            finance, inventory, automations
back_office_assistant.py  ask → propose → approve → execute assistant
autonomous_loop.py        no-show and win-back loop (consent-gated)
clinic_bridge.py          event bus: booking → back office → billing
crypto_util.py            field encryption, fail-closed in production
fhir_bridge.py            FHIR R4 mapping
provisioning.py           new-clinic setup
routes/                   blueprints: booking, back office, billing, voice, FHIR, admin
voice/                    Vapi / Twilio / ElevenLabs integration
public/                   patient and clinic HTML
tests/                    end-to-end booking day, concurrency, security, bridges
omnios/                   earlier agent layer for clinics (see omnios/README.md)
```

## Running the tests

```bash
pip install -r requirements.txt
python tests/smoke_test.py            # temp database: VAT, encryption, provisioning, back-office agents
python tests/test_clinic_day_e2e.py   # a full clinic day through the real code paths
```

The tests are plain scripts that exit non-zero on failure. CI runs all of them on every push except
`test_mass_simulation.py`, which takes several minutes.

## What I would do differently

- **Narrower first version.** Voice, FHIR, inventory and invoicing were built before a single clinic used the booking
  flow every day. The later plan cut it to a back-office assistant for solo practitioners: confirmations, reminders,
  messages to lapsed patients, every message approved by the clinician.
- **Tenant isolation in the database, not in every query.** Filtering on `slug` works only if no query forgets it.
  On Postgres I would use row-level security so a missing `WHERE` cannot leak data between clinics.
- **Smaller modules.** `app.py` (about 4,800 lines) and `database.py` (about 3,200) grew past the point where they
  were easy to review. They should be split by domain, the way `routes/` already is.
- **CI from day one.** The tests were run by hand before deploys. When I added CI to this snapshot, three scripts had
  gone stale against later changes: a guard that rejects bookings in the past broke two tests that seed visit
  history, and one used a hard-coded date that had passed. A fourth predated the consent gate on outreach.

## The `omnios/` folder

An earlier experiment for clinics: patient data stripped before documents reach the model, a question-answering loop
that refuses to answer below a confidence threshold and hands off to a human, an autopilot that proposes actions for
approval, and a Merkle-tree audit log. The audit-log part was later rebuilt as a standalone project:
[ntinosgkiou-code/omnios](https://github.com/ntinosgkiou-code/omnios).
