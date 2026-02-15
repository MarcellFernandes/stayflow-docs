# PMS Integration Reference

## Purpose

This document defines how the digital guest check-in system integrates with a Property Management System (PMS).

It describes integration models, synchronization behavior, data exchange expectations, and resilience characteristics required for reliable hospitality operations.

This is a system reference — not an implementation tutorial.

---

## Integration Overview

The digital guest check-in system receives reservation data from the PMS and returns validated guest information after completion.

The integration supports:

- reservation creation synchronization
- guest data updates
- check-in status reporting
- FRNH metadata exchange

The PMS remains the operational system of record for reservations, while the digital platform manages identity and compliance workflows.

---

## Supported Integration Models

Two primary integration approaches are supported.

### REST Push Integration

In this model:

- the PMS sends reservation data via authenticated API calls
- transmission occurs automatically upon reservation creation
- optional updates are pushed when reservation data changes

Characteristics:

- near real-time synchronization
- token-based authentication
- retry logic for delivery failures

This is the preferred architecture.

---

### Direct Database Synchronization

Used in environments where API integration is unavailable:

- a secure service reads reservation data directly
- synchronization runs on scheduled intervals
- local network access is required

Characteristics:

- resilient offline behavior
- limited real-time capability
- controlled execution environment

This model is typically deployed for legacy PMS systems.

---

## Reservation Data Exchange

The PMS provides the minimum dataset required to initiate digital check-in:

- guest name
- email address
- phone number
- assigned room identifier
- reservation reference

Additional metadata may be transmitted depending on PMS capabilities.

Incomplete data blocks invitation delivery.

---

## Check-In Status Reporting

The digital system communicates lifecycle states back to the PMS.

Typical statuses:

- Pending — invitation sent, not started
- In Progress — partially completed
- Completed — validated and finalized

Status synchronization enables reception visibility without opening a secondary interface.

---

## Synchronization Flow

Standard flow:

1. PMS creates reservation
2. Reservation payload transmitted
3. Digital system generates guest invitation
4. Guest completes check-in
5. Validation occurs
6. Status returned to PMS
7. FRNH metadata synchronized

Each stage includes retry safeguards.

---

## Failure Recovery Behavior

If communication fails:

- transmissions are queued
- retry attempts occur automatically
- audit logs capture failure events

Manual resend capability allows reception staff to trigger synchronization when needed.

The digital system operates independently until reconnection succeeds.

---

## Standalone Resilience

During PMS outages:

- guest completion continues uninterrupted
- data is stored securely
- synchronization resumes automatically

This prevents front desk disruption and preserves compliance workflows.

---

## Security Model

Integration security includes:

- token-based authentication
- encrypted transport
- access validation
- audit logging

Credentials are scoped to integration permissions only.

---

## Data Integrity Controls

To prevent inconsistency:

- payload validation occurs before processing
- duplicate reservations are reconciled
- timestamp ordering ensures update accuracy

Conflicts are flagged for administrative review.

---

## Operational Visibility

Integration health can be monitored via dashboards:

- transmission success rates
- queued sync events
- failure alerts

This enables proactive troubleshooting.

---

## Administrative Controls

Authorized users may:

- trigger manual resend
- review synchronization logs
- validate payload status

Access is logged for accountability.

---

## Limitations

Integration behavior depends on PMS capability:

- some systems support only creation push
- update propagation may vary
- latency differs by deployment model

Operational procedures should account for these variations.

---

## Summary

The PMS integration layer provides:

- automated reservation synchronization
- guest status reporting
- resilient offline operation
- secure data exchange
- audit visibility

It enables seamless coordination between operational management and digital compliance workflows.

---
