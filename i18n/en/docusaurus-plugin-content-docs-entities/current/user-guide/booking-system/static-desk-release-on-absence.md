---
sidebar_position: 5
sidebar_label: Release your desk
---

# Release your desk

When a fixed desk is **releasable**, its holder can **release it for the day** from **My planning**. Colleagues can then book it **for that day**, without changing the fixed assignment and without turning the desk into flex.

## What is this for?

- Let a colleague use a fixed desk for one day while you stay at the office.
- Book another desk the same day, without declaring an absence.
- Keep the assignment: the next day the desk is the holder’s again, unless they release it once more.

This is **not**:

- a permanent flex desk ;
- **Static shape** on the floor plan (magnetism when placing) ;
- the [Booking security view](./booking-security-day-view) (different map, different purpose).

Declaring **remote work**, **leave**, or **off-site** does **not** release the desk.

## Prerequisites (administration)

**Both** of the following must be in place. If either is missing, the section does not appear.

### 1) Company option

Turn on <P code="company:enableStaticDeskReleaseOnAbsence" /> in company properties.

See also [Company](/entities/admin/company#enable-static-desk-release-on-absence).

### 2) Releasable desk

On each relevant desk, check <P code="workplace:isReleasable" /> when editing the workplace.

See also [Workplace](/entities/things/workplace#is-releasable).

## For holder(s) — release your desk

1. Open <LIV code="personWorkingLocation:my-planning" />.
2. For the day in question, stay on **full day** (not half-day).
3. Above the working location, **Release your desk** (or **Release your desks**) lists each releasable desk: its name, then the room, floor, and building.
4. Choose **Release** on the desk to open for the day.

The **declared working location** does not change. You can stay at the office and book another desk the same day. Releasing one desk does not release the others.

A desk with no name is shown as **Unnamed workstation**.

## Take back

On the same day, **Take back** removes the release: the desk is no longer offered for booking.

If a colleague has already booked that desk, **Release** and **Take back** disappear. A note names who booked it and says their booking must be cancelled first. Changing the declared working location remains possible.

## For a colleague — book a released desk

1. Open <LIV code="personWorkingLocation:my-planning" /> for the day you plan to come to the office.
2. In a building where you may book, choose **Book a workstation**, then the **floor** you want.
3. On the **building booking map**, released desks appear in a **different shade of green** from free flex desks. There is **no legend** on the map.
4. Click the released desk and confirm the booking.

You need booking rights in that building.

## Limits (current version)

- **Full day only** — no release for half-days.
- **No automatic relocation** of the colleague who booked if the holder takes the desk back later.
- **Flex desk** — if a desk is both flex and releasable, flex behaviour wins.
- **Shared desk** — a desk marked <P code="workplace:isShared" /> does **not** appear in the release section and cannot be released, even if it is also releasable.
- **Reference buildings only** — only desks in **reference buildings** can be released. Desks in a **scenario** (building copy) are not offered.
- **Desk with no assignment** — already free permanently; out of scope here.
- The fixed assignment is **not removed** — only that day’s booking is opened to colleagues.

## See also

- [Workplace booking confirmation window](./workplace-booking-confirmation-window) — another My planning rule (confirmation window).
- Property pages: [Company](/entities/admin/company#enable-static-desk-release-on-absence) · [Workplace](/entities/things/workplace#is-releasable).
