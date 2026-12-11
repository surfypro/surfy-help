---
sidebar_position: 9
sidebar_label: Release your desk
---

# Release your desk

Sharing a fixed desk for one day: company and desk setup, release from My planning, a colleague’s booking, and take-back blocked while that booking stands.

## Prerequisites

- **Company** and **workplace** edit rights for setup.
- <P code="company:enableStaticDeskReleaseOnAbsence" /> enabled.
- <P code="workplace:isReleasable" /> checked on at least one fixed (non-flex) desk.
- Holder(s) assigned to that desk; a colleague with booking rights in the building.

## Steps

### 1) Turn release on (company + desk)

1. Open **company** properties and enable <P code="company:enableStaticDeskReleaseOnAbsence" />.
2. Edit the **workplace** and check <P code="workplace:isReleasable" />.

Both settings are required.

### 2) Release the desk (holder)

1. Open <LIV code="personWorkingLocation:my-planning" />.
2. On the chosen day, stay on **full day**.
3. In **Release your desk**, choose **Release**.

The declared working location does not change. Declaring remote work, leave, or off-site does not release the desk.

If several people are assigned to the same desk, each of them must release it before colleagues can book it.

### 3) Book a released desk (colleague)

1. The colleague opens <LIV code="personWorkingLocation:my-planning" /> for the same day.
2. In the building, they choose **Book a workstation**, then a **floor**.
3. On the map, released desks use a **different shade of green** from free flex desks (no legend on the map).
4. They book the desk for the day.

### 4) Take back, or wait for cancellation (holder)

1. While no colleague has booked, **Take back** removes the release.
2. If a colleague has booked, **Release** and **Take back** disappear. The note names who booked and says that booking must be cancelled.

## Limits

- No half-day release; no permanent flex conversion; no automatic relocation of the colleague.
- Do not confuse this with the [Booking security view](/entities/user-guide/booking-system/booking-security-day-view).

## See also

- Guide: [Release your desk](/entities/user-guide/booking-system/static-desk-release-on-absence)
