# Reminder System Behavior

## Overview

This document describes the automated reminder system in the Stayflow Digital Guest Check-In platform. Reminders are used to prompt guests to complete their check-in before arrival, improving completion rates and operational efficiency.

---

## Reminder Types

- **Initial Reminder:** Sent immediately after reservation import.
- **Follow-up Reminder:** Sent a few days before arrival if check-in is incomplete.
- **Final Reminder:** Sent on the day of arrival as a last prompt.

---

## Delivery Channels

- Email
- WhatsApp
- SMS (where supported)

---

## Scheduling Logic

- Reminders are scheduled based on reservation and arrival dates.
- The system avoids sending excessive reminders to prevent guest annoyance.
- Reminder frequency and timing are configurable by hotel staff.

---

## Operational Notes

- Guests can opt out of reminders via a link in the message.
- All reminder deliveries and failures are logged for audit.
- Staff can manually trigger or suppress reminders as needed.
