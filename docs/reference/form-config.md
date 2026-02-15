# Form Configuration Reference

## Purpose

This document describes how the digital guest check-in system structures and manages configurable form templates. It defines the behavior, components, and rules governing how guest data collection forms are built and validated.

This is a system reference — not an operational guide.

---

## Overview

Form configuration allows administrators to customize the guest check-in questionnaire while preserving:

- legal compliance requirements
- identity validation workflows
- system compatibility
- data integrity

Templates define what information is requested from guests and how that information is validated.

---

## Configuration Model

Each form template is composed of modular elements:

- required legal fields
- identity verification fields
- optional hospitality fields
- validation rules
- display logic

Templates are versioned to preserve audit traceability.

---

## Field Categories

### Mandatory Legal Fields

These fields cannot be removed or disabled because they support compliance workflows.

Examples:

- legal name
- date of birth
- nationality
- identity document reference

The system enforces their presence.

---

### Identity Validation Fields

These fields support document and biometric validation:

- document upload capture
- selfie capture
- digital acknowledgment

They are tightly coupled to the validation pipeline.

---

### Optional Hospitality Fields

Hotels may customize guest experience or operational needs:

Examples:

- estimated arrival time
- special requests
- accessibility preferences
- loyalty identifiers

These fields are editable or removable.

---

## Field Properties

Each configurable field may define:

- label text
- input type (text, date, selection, upload)
- validation requirements
- visibility conditions
- optional or required status

System-protected fields override custom validation conflicts.

---

## Conditional Display Logic

Templates support contextual behavior:

- show fields only when relevant
- adapt to guest nationality
- respond to previous selections

Conditional logic improves guest experience and reduces friction.

---

## Template Versioning

Every modification creates a new template version.

Versioning ensures:

- audit traceability
- legal defensibility
- compatibility with existing sessions

Active check-in sessions continue using the template version they started with.

---

## Compatibility Safeguards

The system prevents configuration changes that would:

- break identity validation
- remove required legal elements
- invalidate compliance workflows
- disrupt PMS synchronization

Administrative warnings appear before applying risky changes.

---

## Validation Integration

Form configuration is tightly connected to:

- document validation pipeline
- session lifecycle states
- FRNH generation readiness

A template cannot be activated if it violates validation requirements.

---

## Multi-Language Support

Templates may define:

- translated field labels
- localized instructions
- culturally appropriate formatting

Localization does not alter validation rules.

---

## Administrative Scope

Authorized administrators may:

- edit optional fields
- reorder presentation
- adjust helper text
- enable or disable hospitality-specific inputs

Protected compliance components remain locked.

---

## Recovery Behavior

If a template becomes invalid due to configuration conflicts:

- activation is blocked
- previous valid version remains active
- administrators receive actionable feedback

This prevents operational disruption.

---

## Audit and Logging

Template changes record:

- administrator identity
- timestamp
- version history
- affected components

This supports compliance and accountability.

---

## Operational Impact

Well-designed form templates:

- reduce guest friction
- maintain legal safety
- improve completion rates
- support accurate data capture

Improper configuration may increase abandonment or validation failure.

---

## Summary

Form configuration provides:

- structured customization
- legal safeguards
- validation compatibility
- versioned accountability
- guest experience optimization

Templates balance flexibility with compliance integrity.
