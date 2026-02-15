# Data Model Overview

## Purpose

This document describes the logical data model that supports the digital guest check-in workflow. It explains the core entities, their relationships, and how data moves through the system lifecycle.

This is a conceptual reference intended to support understanding, integration planning, and operational reasoning — not an implementation schema.

---

## Core Design Principles

The data model is designed to:

- preserve legal guest records
- support asynchronous PMS synchronization
- allow partial progress tracking
- maintain auditability
- enable repeat guest reuse
- support resilient recovery workflows

Data integrity and traceability are primary goals.

---

## Primary Entities

### Reservation

Represents a guest stay created by the property management system.

**Key attributes**

- reservation_id
- guest_identifier
- room_assignment
- check-in date
- check-out date
- contact metadata
- integration status

**Role**

Acts as the root object that triggers the digital check-in lifecycle.

---

### Guest Profile

Stores identity and personal information submitted by the guest.

**Key attributes**

- full legal name
- date of birth
- nationality
- identification document data
- contact details

**Behavior**

Profiles persist across stays to allow reuse for returning guests.

---

### Check-In Session

Represents a digital completion workflow tied to a reservation.

**Key attributes**

- session_id
- status (Pending / In Progress / Completed)
- timestamps
- validation flags
- completion markers

**Behavior**

Tracks guest progress and supports resumable sessions.

---

### Identity Verification Record

Stores results of document validation and biometric confirmation.

**Key attributes**

- document upload reference
- validation result
- selfie comparison status
- verification timestamps

**Purpose**

Ensures identity compliance and fraud resistance.

---

### Registration Document Record (FRNH Equivalent)

Represents the legally required guest registration artifact.

**Key attributes**

- document_id
- generation timestamp
- reservation reference
- guest reference
- immutable archive pointer

**Behavior**

Generated automatically upon successful completion.

---

### Notification Record

Tracks reminders and communication events.

**Key attributes**

- message_id
- delivery method
- timestamp
- delivery status

**Purpose**

Supports operational visibility and retry workflows.

---

### Integration Sync Record

Tracks data exchange attempts with the PMS.

**Key attributes**

- sync_id
- payload reference
- attempt timestamp
- success/failure state
- retry counter

**Behavior**

Enables resilient synchronization without data loss.

---

### Audit Log Entry

Captures system actions for traceability.

**Key attributes**

- actor
- action type
- timestamp
- affected entity

**Purpose**

Supports compliance, diagnostics, and dispute resolution.

---

## Entity Relationships

Conceptually:

Reservation
→ Check-In Session
→ Guest Profile
→ Identity Verification
→ Registration Document

Parallel support entities:

- Notification Records
- Integration Sync Records
- Audit Logs

These relationships ensure each stay maintains a verifiable lifecycle trail.

---

## Lifecycle Flow Mapping

1. Reservation created
2. Check-in session generated
3. Guest profile completed
4. Identity verified
5. Registration document produced
6. PMS synchronization
7. Audit trail finalized

Each stage persists independently to support recovery.

---

## Persistence Behavior

- Guest profiles persist indefinitely unless policy dictates otherwise.
- Registration documents remain immutable once generated.
- Sessions support pause/resume without data corruption.
- Integration attempts are retained for diagnostic visibility.

---

## Operational Guarantees

The data model ensures:

- no guest submission is lost
- legal records remain auditable
- PMS failures do not corrupt workflow
- repeat stays reuse validated identity
- partial sessions remain recoverable

This supports both guest experience continuity and operational resilience.

---

## Summary

The digital guest check-in data model is structured around:

- reservation-driven workflows
- persistent guest identity
- resumable sessions
- legal document generation
- resilient synchronization
- full audit traceability

Together, these entities create a reliable and compliant lifecycle framework.
