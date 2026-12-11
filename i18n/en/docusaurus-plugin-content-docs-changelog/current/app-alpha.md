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

## November 30, 2026

- People · Relations — org chart
  - On a <OT code="person" /> profile, the **Relations** panel offers a read-only **org chart** centered on that person: **managers** above, **reports** below.
  - Switch between **Org chart** and the hierarchy **Browser**. Expand with **+**, pan and zoom, **recenter** on the person, and **open someone’s profile** from a card.
  - Which hierarchical relationships appear depends on the **hierarchical orientation** set on the <OT code="personToPersonType" />.
  - Guide: [People org chart (Relations)](/entities/user-guide/human/person-relations-org-chart).

## November 26, 2026

- Floor buttons with no free spot (My planning)
  - In <LIV code="personWorkingLocation:my-planning" />, when a floor has **no free spot** (desk or parking), the button shows **No desk available** / **No parking available**, then **View bookings on** *floor name*.
  - The button still opens the **same floor reservation map** (the drawer title follows “View bookings…”).

- Display order on the reservation map
  - On the **reservation map** (desks and parking), **furniture** (tables, chairs, etc.) follows the **same stacking order** as on the classic floor plan: a chair no longer appears above a table when it does not on the classic plan.

## November 17, 2026

- <LSV code="building:dashboard" />
  - **Typology groups** tab, on **Surface types by service**, **Distribution of surface types by service**, and **m²/PdT ratio per service**: in the **report data table** toolbar, **Show all again** restores hidden services; if no service is still hidden, it also restores hidden series (rows).
  - Same toolbar: **Show totals** — bottom Total row: % + m² per visible service; right Total column: m² only. On **m²/PdT ratio per service**, the total is the **number of desks** for visible services (ratios are not summed).
  - Step-by-step guide: [Building dashboard — typology group reports](/entities/user-guide/spaces/building-dashboard-room-type-group-reports).

## November 4, 2026 - v3.5.69

- <LSV code="building:dashboard" />
  - **Typology groups** tab: on **Surface types by service**, **Distribution of surface types by service**, and **m²/PdT ratio per service**, **strike through a service** via the **Service** column header or by **clicking the service label** under the chart (table toolbar toggle, on by default; can be turned off). Restore via the column header. **Session report filter** — not saved across visits.
  - You can still **strike through a series** (row) from the legend or the report data table.
  - Step-by-step guide: [Building dashboard — typology group reports](/entities/user-guide/spaces/building-dashboard-room-type-group-reports).

## November 2, 2026

- Dimension comment — booking note
  - On a <OT code="dimension" />, <P code="dimension:comment" /> shows an **informational note** under the desk booking button (My planning, booking for someone else, guest planning).
  - Clearing the comment removes the note.
  - Guide: [Dimension comment — booking note](/entities/user-guide/booking-system/dimension-comment-booking-note).

- Associating a <OT code="dimension" /> with a <OT code="person" />
  - On the person record, the dialog to pick an assignment layer to link used to show **only its name**, so homonyms (same name across types or buildings) were hard to tell apart.
  - Each row now shows the **layer name**, its **layer type**, and when that type is linked to one or more buildings, the **building name(s)** — for example **East District < Neighborhoods < North Tower**.
  - Lists and selectors that show an assignment layer use the same format.

## October 30, 2026 - v3.5.67


- Scenario → reference building sync
  - New <LSV code="building:scenarioSync" /> view: from the **reference building**, pick a linked **scenario** to list **gaps** (creates, deletes, edits, different geometry) for spaces, desks, and objects.
  - Then push scenario values to the reference **step by step**: for matching spaces, <P code="room:roomType" />, <P code="room:costCenter" />, then <P code="room:organization" />; for desks and objects, **position / rotation** first, then **properties** (e.g. type).
  - Each step updates **all** matching items at once. Creates and deletes stay visible in the inventory; **space outlines** are listed but **not** applied in this version.

- Typology group help (map filter)
  - On the map filter **Typology groups**, the help (`?`) for a group shows a **table** (typology, area m², share %, desks) and a **pie chart** of area breakdown for the current perimeter (building or floor).

- Floor plan view **Typology groups**
  - New floor-plan display mode to view spaces by their **typology group**.

- Data quality
  - New view <LIV code="room:dq-room-floor-points-consistency" />: spaces whose floor does not match that of their points, with an action to reassign the points’ floor.
  - On <LIV code="person:dq-only-associated-to-building" /> (people linked to a building with no other assignment), you can **filter the list by one or more buildings**.

- Building reports
  - New **Exceptional objects** report: object types with **1 to 4** occurrences on the selected buildings, with locations and the type photo.
  - The **inventory** report now includes space **display names**.

- Property selector
  - When choosing table columns, you can **filter properties by name**.

- Custom legends (plan export)
  - An export legend can start with a **floor totals** block, then a **filters** block: choose a **family** (organizations, room types, typology groups, cost centers, or dimension / neighborhood) and the **properties** to show (e.g. desk count, area).
  - For the chosen family, the legend **automatically** lists items **present on the floor** (no need to tick them one by one).
  - You can add **dividers** and **freely reorder** legend items.
  - Course: [Export a plan with a legend](/docs/courses/views/planexport).

- Pathfinding — Edit mode and focus
  - On the <LSV code="building:building-pathfinding" /> view, turn on **Edit mode** to attach a **space connector** by clicking a space (dedicated drawer). The connector is no longer edited from the 2D floor-plan space card.
  - In current-floor mode (with Edit mode off), clicking a space **centers the view** on that space.
  - Guide: [Pathfinding — navigating inside a building](/entities/user-guide/floor-plan/pathfinding-campus#edit-mode).

### Fixed bugs (alpha QA verification)

These items are listed for the test team on [app-alpha.surfy.pro](https://app-alpha.surfy.pro).
They are **not** copied to the production changelog (`app.md`).

- **Floor-plan image export**: organization **names** in the legend now show correctly on the exported image (no loading indicator instead of the name).
- **Scenarios / building copy**: after creating a **scenario** (or copying a building), **doors** on the floor plan (Work Canvas) keep the **same swing side** as on the source building.

## October 23, 2026

- MapLibre 3D Map — detail loading feedback
  - On the <LIV code="building:3d-maplibre" /> view, the first time you enter **Building mode**, a **loading indicator** appears on the building pin / name, with **step detail** in the global loading indicator while the detail is not ready yet.
  - When you **approach** a building, detail preparation can start **before** you click, for a smoother transition.
  - Guide: [MapLibre 3D Map](/entities/user-guide/floor-plan/carte-3d-maplibre#detail-loading).

## October 22, 2026

- MapLibre 3D Map — Structure mode and Building mode
  - On the <LIV code="building:3d-maplibre" /> view, start with building **volumes** (**Structure mode**), using the **name list** on the left.
  - A click (or zoom on a building) enters **Building mode**: **read-only** 3D detail, with the **same floor controls** as the Pathfinding view (no route creation).
  - Only one building at a time in Building mode; **zoom out** returns to Structure mode.
  - Guide: [MapLibre 3D Map](/entities/user-guide/floor-plan/carte-3d-maplibre).

## October 5, 2026

- Connectors mode (building Pathfinding)
  - On the <LSV code="building:building-pathfinding" /> view, turn on **Connectors mode** (off by default) to highlight spaces and links tied to connectors, with **vertical lines** between floors.
  - Colors follow the connector type (<OT code="roomConnectorType" /> and <OT code="segmentConnectorType" />); with no color set → **gray**. Edit colors on the type records.
  - Guide: [Pathfinding — Connectors mode](/entities/user-guide/floor-plan/pathfinding-campus#connectors-mode).

## September 30, 2026

- Pathfinding inside a building
  - New <LSV code="building:building-pathfinding" /> view: from a <OT code="building" /> record, choose an **origin** and a **destination** (spaces in that building), then follow the **3D route** on the building map.
  - Available when <P code="company:enablePathfinding" /> is enabled for the company.
  - **Admin**: you can **refresh navigation** for the building so **space connectors** between floors are taken into account; Surfy stays usable while the calculation runs.
  - Guide: [Pathfinding — navigating inside a building](/entities/user-guide/floor-plan/pathfinding-campus).

## September 28, 2026

- 3D room preview from the floor plan
  - On a floor plan (<LIV code="floor:map" />), select a <OT code="room" />: at the bottom of its card, the **3D room preview** icon opens a panel on the right.
  - You see **this room only** in 3D (shape + desks and objects inside), **without** neighboring rooms. Orbit the view with the mouse. **Read-only**: nothing on the plan is changed.
  - Guide: [3D room preview](/entities/user-guide/floor-plan/room-3d-preview).
  <CloudinaryAsset publicId="help/changelog/v3.5.55/room-3d-preview-en" kind="video" asGif width={640} gifFps={8} alt="3D room preview from the floor plan: card icon, right panel, single room only" />

## September 17, 2026 - v3.5.54

- Store new images on Azure (France)
  - New company option <P code="company:storeNewImagesOnAzureFrance" /> (company record). When enabled, **new** product image uploads are hosted in **France**. Display (sizes / previews) stays the same. Existing images are **not** migrated.
  - Do not confuse this with <P code="company:proxyImages" />. Accepted formats when adding an image stay **unchanged** per upload path.
  - Guide: [Store new images on Azure (France)](/entities/user-guide/company-store-new-images-on-azure-france).
- Booking confirmation (desk and parking)
  - The <P code="company:workplaceBookingConfirmationRange" /> window now applies to same-day **desk** and **parking** bookings (full-day or morning slots).
  - A booking created **on the same day** (desk or parking) is **confirmed automatically**: no confirmation button appears for that booking.
  - In <LIV code="personWorkingLocation:my-planning" />, you can confirm the **desk**, the **parking spot**, or **both in one click** when both still need confirmation for the same slot.
  - Reminder and cancellation emails combine desk and parking into **one message** when they concern the same person on the same day.
  - Guide: [Desk and parking booking confirmation](/entities/user-guide/booking-system/workplace-booking-confirmation-window).
