---
sidebar_position: 2
---

# What's New (alpha)

This page describes **visible changes** already **deployed** on the **Surfy alpha application** ([app-alpha.surfy.pro](https://app-alpha.surfy.pro)), before they are rolled out to the standard production application.

**To try these updates**: [https://app-alpha.surfy.pro](https://app-alpha.surfy.pro)

Most organizations’ day-to-day application remains at [https://app.surfy.pro](https://app.surfy.pro).

When a release goes to production, only **features** are moved to [What's New](./app.md); the **Fixed bugs** sections are **not** copied to production (they are for the test team during the alpha cycle). This page is then hidden by renaming it to `_app-alpha.md`.

## December 11, 2026

- <LIV code="personWorkingLocation:my-planning" /> — release your desk
  - On a **full day**, a section lets you **release** a releasable desk for the day without changing your declared working location. You can stay at the office and book another desk.
  - **Take back** disappears while a colleague has booked that desk. Declaring remote work or an absence does not release the desk.
  - Guide: [Release your desk](/entities/user-guide/booking-system/static-desk-release-on-absence).

- Space — cylinder size
  - On a <OT code="room" />, <P code="room:cylinderDimension" /> (e.g. **30/40**) shows the cylinder size **exterior / interior** in millimetres. Visible on the space info card; editable from the full record.

- People · Relations — org chart
  - On a <OT code="person" /> profile, the **Relations** panel offers a read-only **org chart** centered on that person: **managers** above, **reports** below.
  - Switch between **Org chart** and the hierarchy **Browser**. Expand with **+**, pan and zoom, **recenter** on the person, and **open someone’s profile** from a card.
  - Which hierarchical relationships appear depends on the **hierarchical orientation** set on the <OT code="personToPersonType" />.
  - Guide: [People org chart (Relations)](/entities/user-guide/human/person-relations-org-chart).

- Floor buttons with no free spot (My planning)
  - In <LIV code="personWorkingLocation:my-planning" />, when a floor has **no free spot** (desk or parking), the button shows **No desk available** / **No parking available**, then **View bookings on** *floor name*.
  - The button still opens the **same floor reservation map** (the drawer title follows “View bookings…”).

- Display order on the reservation map
  - On the **reservation map** (desks and parking), **furniture** (tables, chairs, etc.) follows the **same stacking order** as on the classic floor plan: a chair no longer appears above a table when it does not on the classic plan.

### Fixed bugs (alpha QA verification)

These items are listed for the test team on [app-alpha.surfy.pro](https://app-alpha.surfy.pro).
They are **not** copied to the production changelog (`app.md`).

- **Scenarios / building copy**: after creating a **scenario** (or copying a building), **doors** on the floor plan (Work Canvas) keep the **same swing side** as on the source building.
