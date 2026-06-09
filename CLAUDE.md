# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **documentation-only repository** for a Patient Registry and Health Care Management System — a cloud-based SaaS product by Health Solutions Inc. targeting small-to-medium private clinics. There is currently no application code, build system, or test suite; the repository holds product planning and architecture documents.

## Repository Contents

- `press-release.md` — Product announcement describing the system's core feature set: Electronic Health Records (EHR), appointment scheduling, billing/invoicing, and reporting/analytics.
- `faqs.md` — Ten FAQs covering product positioning: integration with existing clinic software, staff training, 24/7 support, remotely managed periodic updates, and size-based pricing.
- `arch-decision-records.md` — Five Architecture Decision Records (ADRs), all with status "Accepted".

## Architectural Decisions (Binding Constraints)

Any future implementation work in this repository must respect the accepted ADRs:

1. **Cloud-based deployment** (not on-premises) — chosen for scalability, flexibility, and remote access, since target clinics lack extensive IT infrastructure. The product strategy is a reusable "lite" version that is easy to install and configure.
2. **HIPAA-compliant data storage** — strict adherence to HIPAA and other health data protection regulations; encryption of patient data is a stated commitment.
3. **Disaster recovery** — regular backups with data replication to a geographically separate location.
4. **Authentication/authorization** — multi-factor authentication (MFA) and role-based access control (RBAC) for access to patient data.
5. **Advanced reporting and analytics** — flexible, customizable reporting integrated into the system (patient demographics, treatment outcomes, operational efficiency).

## Conventions

- New architecture decisions go in `arch-decision-records.md`, following the existing ADR format: **Decision**, **Context**, **Rationale** and/or **Alternatives Considered** (optional), **Consequences**, **Status**.
- Documents are plain Markdown; there is no linting, build, or CI configured.
- Because this product handles sensitive health data, keep HIPAA compliance in mind when drafting any new documentation or future code (e.g., do not introduce designs that conflict with ADRs 2–4).
