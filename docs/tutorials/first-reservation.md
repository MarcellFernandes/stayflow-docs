# Tutorial — First Reservation to Digital Check-In

This tutorial walks you through the complete happy-path flow that turns a hotel reservation into an active digital guest check-in.

By the end, you will:

✅ Create a reservation  
✅ Trigger system integration  
✅ Send a guest check-in invitation  
✅ Confirm the workflow is working

No prior knowledge is required — just follow each step in order.

---

## Scenario Setup

We will simulate a new hotel reservation for a guest who will complete their digital check-in remotely.

Example data:

- Guest name: Alex Carter
- Email: alex.carter@example.com
- Phone: +1 555-0100
- Room number: 204

You can replace these values with your own test data.

---

## Step 1 — Create a Reservation in the PMS

Open your Property Management System (PMS).

Create a new reservation using the example guest details.

Required fields:

- Guest name
- Email address
- Phone number
- Room assignment

Save the reservation.

### Expected result

The PMS automatically sends reservation data to the Digital Guest Check-In system.

You should see confirmation that synchronization was successful.

---

## Step 2 — Verify Reservation Sync

Open the Digital Check-In dashboard.

Locate the newly created reservation.

You should see:

- Guest name listed
- Reservation status marked as **Pending**
- Invitation ready to send

If the reservation does not appear:

- Use the PMS manual sync option (if available)
- Refresh the dashboard

---

## Step 3 — Send the Check-In Invitation

Select the reservation.

Click:

**Send Check-In Invitation**

The system sends a secure form link to the guest via email.

### Expected result

Dashboard status changes to:

➡ **Initiated**

This means the guest can begin filling out their check-in form.

---

## Step 4 — Simulate Guest Access

Open the invitation link in a browser (or use test preview mode).

Confirm:

- The guest form loads correctly
- Required identity fields appear
- The form can be partially saved

You do not need to complete the form for this tutorial.

---

## Step 5 — Confirm Workflow State

Return to the dashboard.

Verify the reservation shows:

- Guest record linked
- Status: **Initiated**
- Invitation timestamp logged

This confirms that the reservation → invitation pipeline is working.

---

## Success Criteria

You have successfully:

✔ Created a reservation  
✔ Triggered system synchronization  
✔ Sent a guest invitation  
✔ Verified dashboard workflow

The digital check-in process is now active.

---

## What You Learned

You completed the core reservation-to-check-in pipeline:

Reservation → Sync → Invitation → Guest access

This is the foundation of the entire digital check-in workflow.

---

## Next Tutorial

Continue with:

👉 **Completing a guest check-in**

to learn how guest submission updates system status and generates official documentation.

---

End of tutorial.
