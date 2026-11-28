<div align="center">

# TIXHUB

### Event ticketing, seat inventory, and agency booking — in one platform.

**A full-stack ticketing application built with Next.js, Django, PostgreSQL, Redis, and Docker.**

**Status:** Active development · **Focus:** B2C ticket sales, B2B agency workflows, and reliable seat inventory
**LINK:https://6mkljstd-3000.euw.devtunnels.ms/**
</div>

---

## Overview

**TIXHUB** is a full-stack event ticketing platform designed to connect ticket buyers, sales teams, finance reviewers, ticket operators, and partner agencies through a coordinated reservation workflow.

Instead of treating checkout as a single transaction, TIXHUB models the operational lifecycle behind ticket sales: selecting a seat, temporarily reserving inventory, creating an order, submitting payment evidence, verifying payment, issuing a ticket, and handing it over to the customer.

The project emphasizes **reservation ownership, role-based authorization, transactional consistency, and protection against double-selling seats**.

> **Portfolio project — work in progress.** The application is under active development and is not presented as a production-ready public ticket marketplace. A public demo is planned; no live payment gateway or publicly accessible demo is claimed here.

## Highlights

| Area | Implemented capabilities |
| --- | --- |
| **B2C customer experience** | Customer email verification, authenticated order access, reservation details, and customer profile management |
| **Seat inventory** | Seat-level availability, temporary holds, reservation ownership checks, and state transitions |
| **Reservations** | B2C orders with per-seat ticket-holder information and protected customer ownership |
| **Payment workflow** | Payment receipt submission, sales follow-up, account-specific finance verification, and status tracking |
| **Ticketing** | Controlled manual B2C ticket issuance, ticket records and QR generation, and separate delivery actions |
| **Staff operations** | Permission-aware workflows for sales, finance, ticket operations, and Super Admin |
| **B2B agencies** | Agency-focused booking and management workflows alongside the consumer flow |
| **Quality assurance** | Automated Django security tests and PostgreSQL concurrency/regression checks |

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | **Next.js 16**, React, JavaScript |
| Backend | **Python**, Django |
| Database | **PostgreSQL** |
| Supporting services | **Redis** |
| Infrastructure | **Docker**, Docker Compose |
| Testing | Django test framework, PostgreSQL-backed integration and concurrency tests |

## Architecture

```mermaid
flowchart TD
    C[Ticket buyers] --> F[Next.js frontend]
    A[Partner agencies] --> F
    S[Staff and administrators] --> B[Django backend]
    F -->|HTTP / API requests| B
    B --> P[(PostgreSQL)]
    B --> R[(Redis)]
    B --> I[Reservations and seat inventory]
    B --> W[Payment and ticket workflows]
```

The frontend handles customer-facing journeys, while Django enforces business rules and authorization. PostgreSQL transactions and row-level locking help coordinate concurrent inventory changes and prevent conflicting seat assignments.

## How the Booking Workflow Works

1. **Select an event and seats.** Available inventory is presented to the customer.
2. **Create a temporary hold.** The system associates selected seats with a hold session to limit conflicting reservations.
3. **Register the reservation.** An authenticated customer completes the required details, including ticket-holder information.
4. **Submit payment evidence.** The customer can upload a receipt for review; this is a manual verification workflow, **not an integrated card-payment gateway**.
5. **Verify the payment.** Authorized finance users review the payment under account-ownership rules.
6. **Issue and deliver tickets.** B2C ticket issuance is reserved for the authorized Super Admin workflow; delivery is handled separately.

### Reservation and inventory rules

The project distinguishes **customer-facing deadlines** from **internal seat-protection windows**:

- Initial temporary seat hold: **15 minutes**.
- Newly registered reservation: **60 minutes**.
- Sales-claimed reservation: **24-hour customer payment deadline**, while inventory protection can extend internally to **48 hours**.
- Authorized administrative exception: an extension of up to **72 hours**, with a reason.
- A payment under review or an approved order must not lose its assigned seats through a routine expiration process.

These policies are implemented and tested incrementally. **Automatic release of expired registered inventory is intentionally not enabled** while its operational safeguards are being finalized.

## Security and Data Integrity

Security is built into the application workflow rather than treated as a UI-only restriction:

- **Verified-customer ownership:** customers can access and modify only their own eligible B2C reservations.
- **CSRF protection:** state-changing customer actions, including receipt submission and sales-contact tracking, require the relevant protections.
- **Role-based staff access:** sensitive actions are protected by staff role and permission checks.
- **Finance account ownership:** finance approval checks the payment account assigned to the case.
- **Controlled ticket issuance:** B2C issuance is restricted to the appropriate Super Admin path, including protection against bypassing it through delivery or the management command.
- **PostgreSQL row locks:** concurrent changes to reservation and seat inventory are coordinated within database transactions.
- **Safe ticket retries:** repeated issuance does not silently duplicate valid tickets or reset already-sent ticket states.

> Security checks evolve along with the project. This README describes tested implementation areas; it is **not** a claim of a completed independent security audit.

## Testing

The project includes automated tests for customer authorization, staff permissions, inventory ownership, payment verification, ticket issuance, and concurrent seat operations.

**Last fully passing security regression suite:** **144 tests** (November 2026). Additional HTTP staff-authorization tests are under review as development continues.

Run the existing Django tests from the project root after starting the containers:

```bash
# Run Django's test suite against a separate test database
docker compose exec -T backend python manage.py test --noinput
```

For an application-level check:

```bash
docker compose exec -T backend python manage.py check
```

Django test runs create and use a **test database**. Do not run inventory-release or ticket-issuance management commands against real customer data just to verify the demo.

## Running Locally

### Prerequisites

- Docker and Docker Compose
- Git
- Project-specific environment configuration and secrets

### Setup

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_DIRECTORY>

# Configure local environment variables required by the Compose services.
# Do not commit .env files or credentials.

docker compose up --build -d

docker compose exec -T backend python manage.py migrate

docker compose ps
```

Once the services are running, the development stack is normally available at:

| Service | Local address |
| --- | --- |
| Next.js frontend | `http://localhost:3000` |
| Django backend | `http://localhost:8000` |

**Configuration note:** Required environment variable names and initial demo data depend on the local deployment configuration. Review the repository's Docker Compose and Django settings before running the app; do not assume production credentials or seed users are included.

## Screenshots and Demo

**Live demo:** In preparation — a separate demo deployment will use synthetic events, accounts, and payment data.

Screenshots to add as the public presentation is prepared:

- Event browsing and event details
- Interactive seat selection
- Reservation and customer profile views
- Staff operations and payment-review screens
- Agency booking interface

<!-- Add screenshots to docs/screenshots/ and link them here after removing personal, customer, and financial information. -->

## Development Status and Roadmap

**Built and tested in the current version:** customer identity and reservation ownership; seat-hold safeguards; payment/receipt workflows; finance account checks; manually controlled B2C ticket issuance; and automated concurrency/security regression tests.

**In progress:** remaining HTTP staff-permission edge cases, post-ticket payment-state invariants, safe inventory-expiration automation, final operational hardening, and a public demo environment.

The repository is intended to show the **engineering process as well as the product**: business rules, transaction safety, authorization boundaries, tests, and ongoing iteration.

## Repository and Publication Safety

Before publishing the repository publicly:

- Exclude `.env` files, API keys, Django secrets, database dumps, private uploads, generated ticket files, and local backups.
- Review Git history for secrets; deleting a file in the latest commit does **not** remove it from earlier commits.
- Use synthetic data for screenshots and demonstrations.
- Keep demo/staging databases separate from any real customer or financial data.
- Run a production deployment/security checklist before enabling public access.

---

<div align="center">

**TIXHUB** · Full-stack engineering portfolio project · **In active development**

</div>
