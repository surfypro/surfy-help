# What's New

## December 17, 2026 - v3.5.78

- <LIV code="personWorkingLocation:my-planning" /> — release your desk
  - On a **full day**, a section lets you **release** a releasable desk for the day without changing your declared working location. You can stay at the office and book another desk.
  - **Take back** disappears while a colleague has booked that desk. Declaring remote work or an absence does not release the desk.
  - A **shared desk** no longer appears in the release section and cannot be released, even if it is also marked releasable.
  - Only desks in **reference buildings** are offered; desks in a **scenario** are excluded.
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

- <LIV code="personWorkingLocation:guest-planning" />
  - When the guest’s **start date** is after today, the proposed days begin on that date and stop at the **end date**, instead of starting today.

- Custom legends (plan export)
  - For a legend family, the **Name** property lists each item present on the floor with its **name** and **color**, without a numeric indicator.

- Building copy and scenario
  - When **copying** a building, you can include **connectors** and **people assigned to the building**.
  - When **creating a scenario**, an option **duplicates the connectors**.

- HR file import
  - Update people (identifier, name, email, start date), their manager, and cost centers from an Excel file. Managers missing from the file are reported without blocking the import.

## November 18, 2026 - v3.5.75

- <LSV code="building:dashboard" />
  - **Typology groups** tab: on **Surface types by service**, **Distribution of surface types by service**, and **m²/PdT ratio per service**, **strike through a service** via the **Service** column header or by **clicking the service label** under the chart (table toolbar toggle, on by default; can be turned off). Restore via the column header. **Session report filter** — not saved across visits.
  - You can still **strike through a series** (row) from the legend or the report data table.
  - Step-by-step guide: [Building dashboard — typology group reports](/entities/user-guide/spaces/building-dashboard-room-type-group-reports).

- Dimension comment — booking note
  - On a <OT code="dimension" />, <P code="dimension:comment" /> shows an **informational note** under the desk booking button (My planning, booking for someone else, guest planning).
  - Clearing the comment removes the note.
  - Guide: [Dimension comment — booking note](/entities/user-guide/booking-system/dimension-comment-booking-note).

- Associating a <OT code="dimension" /> with a <OT code="person" />
  - On the person record, the dialog to pick an assignment layer to link used to show **only its name**, so homonyms (same name across types or buildings) were hard to tell apart.
  - Each row now shows the **layer name**, its **layer type**, and when that type is linked to one or more buildings, the **building name(s)** — for example **East District < Neighborhoods < North Tower**.
  - Lists and selectors that show an assignment layer use the same format.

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

- <LSV code="building:building-pathfinding" />
  - From a <OT code="building" /> record, choose an **origin** and a **destination** (spaces in that building), then follow the **3D route** on the building map.
  - Available when <P code="company:enablePathfinding" /> is enabled for the company.
  - **Admin**: you can **refresh navigation** for the building so **space connectors** between floors are taken into account; Surfy stays usable while the calculation runs.
  - **Connectors mode** (off by default) highlights spaces and links tied to connectors, with **vertical lines** between floors. Colors follow the connector type (<OT code="roomConnectorType" /> and <OT code="segmentConnectorType" />); with no color set → **gray**. Edit colors on the type records.
  - **Edit mode**: attach a **space connector** by clicking a space (dedicated drawer). The connector is no longer edited from the 2D floor-plan space card.
  - In current-floor mode (with Edit mode off), clicking a space **centers the view** on that space.
  - Guide: [Pathfinding — navigating inside a building](/entities/user-guide/floor-plan/pathfinding-campus).

- <LIV code="building:3d-maplibre" />
  - Start with building **volumes** (**Structure mode**), using the **name list** on the left.
  - A click (or zoom on a building) enters **Building mode**: **read-only** 3D detail, with the **same floor controls** as the Pathfinding view (no route creation).
  - Only one building at a time in Building mode; **zoom out** returns to Structure mode.
  - The first time you enter **Building mode**, a **loading indicator** appears on the building pin / name, with **step detail** in the global loading indicator while the detail is not ready yet.
  - When you **approach** a building, detail preparation can start **before** you click.
  - Guide: [MapLibre 3D Map](/entities/user-guide/floor-plan/carte-3d-maplibre).

- 3D room preview from the floor plan
  - On a floor plan (<LIV code="floor:map" />), select a <OT code="room" />: at the bottom of its card, the **3D room preview** icon opens a panel on the right.
  - You see **this room only** in 3D (shape + desks and objects inside), **without** neighboring rooms. Orbit the view with the mouse. **Read-only**: nothing on the plan is changed.
  - Guide: [3D room preview](/entities/user-guide/floor-plan/room-3d-preview).
  <CloudinaryAsset publicId="help/changelog/v3.5.55/room-3d-preview-en" kind="video" asGif width={640} gifFps={8} alt="3D room preview from the floor plan: card icon, right panel, single room only" />

- Store new images on Azure (France)
  - New company option <P code="company:storeNewImagesOnAzureBlobStorage" /> (company record). When enabled, **new** product image uploads are hosted in **France**. Display (sizes / previews) stays the same. Existing images are **not** migrated.
  - Do not confuse this with <P code="company:proxyImages" />. Accepted formats when adding an image stay **unchanged** per upload path.
  - Guide: [Store new images on Azure (France)](/entities/user-guide/company-store-new-images-on-azure-france).

- Booking confirmation (desk and parking)
  - The <P code="company:workplaceBookingConfirmationRange" /> window now applies to same-day **desk** and **parking** bookings (full-day or morning slots).
  - A booking created **on the same day** (desk or parking) is **confirmed automatically**: no confirmation button appears for that booking.
  - In <LIV code="personWorkingLocation:my-planning" />, you can confirm the **desk**, the **parking spot**, or **both in one click** when both still need confirmation for the same slot.
  - Reminder and cancellation emails combine desk and parking into **one message** when they concern the same person on the same day.
  - Guide: [Desk and parking booking confirmation](/entities/user-guide/booking-system/workplace-booking-confirmation-window).

## September 16, 2026 - v3.5.54

- <LIV code="personWorkingLocation:booking-maps" />
  - **Parking spaces** appear on the **same floor** as workstations when parking is configured for that floor (also in the day panel of <LIV code="personWorkingLocation:booking-security-day" /> and the drawers of <LIV code="personWorkingLocation:my-planning" />).
  - A **parking-only floor** (no desks) shows the parking layer, not an empty desk layer.
  - **Person search** covers both **desk and parking** bookings.
  - Hover on a space: **space name**, **occupant** when booked, and **time slot**; colours distinguish free / booked / booked by you.
  - The **parking type icon** stays visible even when the space has a display name.
  - From <LIV code="personWorkingLocation:my-planning" />, you can book a **desk** or a **parking space** on the same floor plan, depending on configuration.

- <LIV code="personWorkingLocation:booking-security-day" />
  - New view to see where people **with** a security profile have booked (when the view is assigned to your role).
  - **Planning mode**: multi working-day horizon, then drill-down by floor or zone, profile, and person cards.
  - **Day mode**: date and filters; **colored floor plan** by bookers’ security profile when **exactly one** floor is selected.
  - One **person card** per building; several locations in the same building stay on the same card.
  - Guide: [Booking security view](/entities/user-guide/booking-system/booking-security-day-view). Guided scenario: [From planning to day](/entities/scenarios/booking-security-day-view).
  <CloudinaryAsset publicId="help/changelog/v3.5.25/booking-security-day-view-en" kind="video" asGif width={640} gifFps={8} alt="Booking security view: from planning to day with colored floor plan" />

- **Planning and bookings — desk release on absence**
  - Company option <P code="company:enableStaticDeskReleaseOnAbsence" /> (off by default) and <P code="workplace:isReleasable" /> on each relevant desk: when **everyone** assigned declares a **full day** as leave, off-site, or remote work, the desk is **bookable for that day** (**desk released by absence**) on the <LIV code="personWorkingLocation:booking-maps" /> map. The fixed assignment does not change; the desk does **not** become permanent flex.
  - On the map, **distinct shade of green** from flex desks for desks released by absence (**no legend**).
  - While a colleague has booked the desk that day, the holder **cannot remove** the absence declaration or declare a return to the office.
  - Guide: [Desk release on absence](/entities/user-guide/booking-system/static-desk-release-on-absence). Guided scenario: [Desk release on absence](/entities/scenarios/static-desk-release-on-absence).
  <CloudinaryAsset publicId="help/changelog/v3.5.33/static-desk-release-on-absence-en" kind="video" asGif width={640} gifFps={8} alt="Desk release on absence: setup, absence, booking, and block" />

- <LIV code="floor:map" />
  - Group rotation of selected **workstations and/or objects** (not workstations only), keeping their relative layout. Scenario: [Group rotation on the floor plan](/entities/scenarios/workplace-group-rotation).
  <CloudinaryAsset publicId="help/changelog/v3.5.23/mixed-group-rotation-en" kind="video" asGif width={640} gifFps={8} alt="Group rotation of workstations and objects in plan edit mode" />
  - **"Distribution of selected areas (m²)"** accordion also in **Organizations**, **Space typologies**, **Space typology groups**, and **Cost centers — Rooms tab** filters (same as analysis layers); not on cost center **Workstations** / **People** tabs.
  <CloudinaryAsset publicId="help/changelog/v3.5.46/map-filter-analytics-org-typo-cc-en" kind="video" asGif width={424} gifFps={8} alt="Distribution of selected areas in floor plan organization filters" />
  - Bulk room edit: the panel now also includes <P code="room:roomType" />. Scenario: [Bulk room edit](/entities/scenarios/rooms-bulk-edit).

- <LSV code="itemType:shape-editor" />
  - Switch between **Shape points** and **Visual edges** (one active layer; default: Shape points).
  - **Visual edges** appear on the plan but **do not** affect floor area or collisions / footprint (**short dashes**).
  - Bind to a shape point only when circles **largely overlap** and the point **changes color on hover**.
  - A bound visual-edge vertex **cannot be dragged**; to detach it, **delete the edge**.
  - **Move the plan** in this editor (and in <LSV code="workplaceType:editor" />): drag the background map; without a background, the canvas still pans.
  - Guide: [Visual edges (object type)](/entities/user-guide/floor-plan/item-type-visual-edges). Scenario: [Create visual edges](/entities/scenarios/item-type-create-visual-edges).

- <LSV code="building:dashboard" />
  - **Service ratio** table: **Service**, **workstation count (PdT)**, and **m²/PdT** columns, with header hover help.
  - On report data tables: toggles for **precise figures**, **show / hide m²**, and **recalculate percentages** based on still-visible series.
  - Click the chart **legend** to hide or show a series; the table follows the same selection.
  - Some reports sort category labels **alphabetically**.

- **Surfy SDK (integrators)**
  - Embed a read-only **2D** floor plan or **3D** building (colors, zoom, selection) in your application.
  - Three integration surfaces: **Web Component**, **JavaScript API** (`SurfySdk.mountFloor2d` / `mountBuilding3d`), and **Surfy React Web** (hooks).
  - Client **data** API (buildings / floors / rooms) in the same ship, with machine JWT auth via your backend (no secret in the browser).
  - Guide: [Surfy SDK](/entities/sdk/).

## August 20, 2026 - v3.5.32

- **Floor plan**
  - **View mode:** dragging on a shape — even one already selected — **pans the plan**; a **click** (no drag) **selects** the shape.
  - **Edit mode:** dragging a selected workstation or object **moves the shape**; with **Move the space** on, dragging a room **moves the space**.
  - **Plan zoom:** during a drag (shape or pan), or just before dragging again, a scale change (wheel, pinch, zoom / fit buttons) **keeps the shape / plan under the pointer** — the move no longer jumps away.
  - On plan option icon buttons, a **long press** opens the related scenario help (e.g. focus room and neighbors), with the same content as the guided scenario.
  - After a **bulk room edit** that changes dimensions, a message confirms the update.
  - New option to **show only the selected room and its neighbors** (depth 1, 2, or 3) so you can focus on one area of the plan. Guided scenario: [Focus room and neighbors](/entities/scenarios/focus-room-neighbors).
  <CloudinaryAsset publicId="help/changelog/v3.5.21/focus-room-neighbors-en" kind="video" asGif width={640} gifFps={8} alt="Focus on a room and its neighbors on the floor plan" />
  - **Organizations (top level)** view: affected people’s **service** (organization) is shown on workstations on the plan.
  - **Edit mode**: when several workstations are selected, a rotation handle on the selection frame lets you rotate them **together** while keeping their relative layout. Guided scenario: [Group workstation rotation](/entities/scenarios/workplace-group-rotation).
  <CloudinaryAsset publicId="help/changelog/v3.5.15/workplace-group-rotation-en" kind="video" asGif width={640} gifFps={8} alt="Group rotation of workstations in plan edit mode" />

- **Floor plan — rooms**
  - In **edit mode**, when **at least two rooms** are selected, an action on the selection frame opens a panel to bulk-edit <P code="room:organization" />, <P code="room:costCenter" />, <P code="room:distributionCostType" />, <P code="room:roomConnector" />, and dimensions. Guided scenario: [Bulk room edit](/entities/scenarios/rooms-bulk-edit).
  <CloudinaryAsset publicId="help/changelog/v3.5.15/rooms-bulk-edit-en" kind="video" asGif width={640} gifFps={8} alt="Bulk room edit on the floor plan in edit mode" />

- **Building clone**
  - After a successful clone, newly accessible buildings appear in the application **without signing in again**.

- <OT code="itemType" />
  - You can add an **icon badge** (<P code="itemType:iconBadge" />) on the **right inside** the icon square: short text, background color, and text color, to tell apart variants that share the same pictogram. Guided scenario: [Icon badge on an object type](/entities/scenarios/item-type-icon-badge-create).
  <CloudinaryAsset publicId="help/changelog/v3.5.23/item-type-icon-badge-create-en" kind="video" asGif width={640} gifFps={8} alt="Create an object type with an icon badge" />

- <LIV code="roomPoint:dq-not-used" />
  - During building cloning, unused points are automatically removed so scenario creation can continue.
  - If anomalies persist, cloning stays blocked so you can manually fix the data quality report.

- <OT code="building" />
  - New <LSV code="building:building-dxf-importer" /> view to **create floors** for a building and **import a DXF plan** (with its PNG image) for each floor.
  - Import directly produces the **space topology** on the selected floor.
  - Option to **reuse the background image** already stored on the floor instead of uploading a new PNG.
  - Option to **create a dedicated map scale** for each floor during import.
  - **Automatic scale bar detection** on the PNG image: the scale can be calculated and saved on the floor.
  - Detailed error messages when the DXF drawing frame does not match the PNG or when the expected polygon layer cannot be found.

- <OT code="workplaceType" />
  - In the shape editor view (<LSV code="workplaceType:editor" />), you can set and save the default label display position (<P code="workplaceType:textAnchor" />) using the anchor option (shortcut **A**).
  - When you add a workstation on the plan, the label uses the position defined on the type. Guided scenario: [Text anchor on a workstation type](/entities/scenarios/workplace-type-text-anchor).
  <CloudinaryAsset publicId="help/changelog/v3.5.15/workplace-type-text-anchor-en" kind="video" asGif width={640} gifFps={8} alt="Move the text anchor point on a workstation type" />

## June 30, 2026 - v3.5.5

- <OT code="userRegistrationTenantRule" />
  - Automatic association of a user to a tenant when their sign-in token contains a custom claim matching the code defined on the company.
  - <P code="userRegistrationTenantRule:jwtTokenTenantMappingPropertyName" />: claim name to read in the token.
  - <P code="company:jwtClaimCode" />: expected value in that claim.
  - The existing mode using `Surfy.Tenant.{ExactTenantName}` in token roles remains available when the custom claim is not set.
  - Guide: [Associate a user to a tenant via a custom JWT claim](/en/entities/user-guide/security-model/tenant-association-via-jwt-claim).

- Sign-in
  - After authentication, redirection can target a specific URL passed in the link (for example from a **workstation assignment QR code**).
  - Search message on the platform selection screen reworded (“No platform found”).
  - Support for **OpenID via ADFS** authentication (when configured on the platform).
  - On first sign-in, the **profile picture** can be imported automatically from the sign-in token when the identity provider supplies it.

- <OT code="company" />
  - New property <P code="company:prettyName" />: organization **display name**, in addition to the technical identifier.
  - Shown on tenant selection cards, in the search bar (filters by display name) and in the change-tenant menu.
  - Platform lists are sorted by display name.

- <OT code="building" />
  - <P code="building:regulatoryCapacity" /> is automatically recalculated from the building’s floors and shown on the building **home card**.

- Planning and bookings
  - **Parking** booking (My planning): button per building **floor** showing how many spaces are available; tooltip with current bookings and availability by parking space type.
  - **Workstation** booking: **Release this booking** button on already booked workstations in planning.
  - Same-day booking confirmation: only bookings **created before the end** of the <P code="company:workplaceBookingConfirmationRange" /> window can receive a reminder or be cancelled automatically; a booking made after that time (e.g. on a desk freed later in the day) is no longer affected.
  - <P code="company:workplaceBookingAgendaSyncEnabled" />: for each **workstation** or **parking** booking, a calendar invitation is sent to the employee (Outlook, Gmail, etc.) and removed if the booking is cancelled.
  - **Meeting room** booking: clearer error messages when calendar event creation fails via Microsoft calendar.

- <OT code="personToRoomBooking" /> and <OT code="personToWorkplaceBooking" />
  - Clearer breadcrumb trail and labels when viewing a booking (person, room or workstation concerned).

- <LIV code="person:dq-no-affectations" />
  - **Exclude scenario buildings** checkbox to remove those buildings from the people-without-assignments table.

- **Plan**
  - Background image sharper in view mode.
  - **Map scale**: clearer segment colours while drawing.
  - **Merge vertices**: option to reuse the same vertex across adjacent spaces.
  - **Person assignment** on a space or workstation: works even when the person is not yet loaded on the plan.
  - **Floor list** (right-hand strip on the plan): displayed as a column.
  - Opening the plan from a **link with selection** (workstation, space, etc.): more reliable highlighting.
  - **Space** deletion: orphan segment points are removed from the plan and database.

- **Building 3D view**
  - More reliable display of workstations and items when switching plan views.
  - Spaces are coloured according to the active **plan view** (space types, districts, cost allocation, etc.).
  - **Partitions** view: item types are no longer left selected by mistake after switching views.

- **Excel import**
  - Downloadable templates and copyable column list: headers aligned with the importer (apostrophes removed from French labels).

- <OT code="building" />
  - **Spaces** report: export includes identifiers for spaces, floors, buildings, cost centers, organizations, distribution cost types and space types.

- **Tenant operations**
  - Import **people and organizations** from an HR file in CSV format (when the operation is enabled on the tenant).
  - HR file rows can be filtered by the **authorized workplace** configured for the import.

- **General interface**
  - **Entity lists**: clear message when pagination goes beyond the number of available items.

## May 27, 2026 - v3.4.206

- Workstation booking confirmation
  - The <P code="company:workplaceBookingConfirmationRange" /> window must include an **IANA timezone** (e.g. `06:00-10:30@Europe/Paris`) so reminder and automatic cancellation emails run at the correct local time.
  - In **My planning**, the confirmation window shown for same-day bookings includes this timezone.

- <OT code="itemType" />
  - New report <LIV code="itemType:dq-family-tenant-consistency" /> to find object types linked to a family from another tenant, with a bulk fix action to assign them to the tenant’s **Unclassified** family.

## May 27, 2026 - v3.4.202

- Unconfirmed workstation bookings
  - A warning email is now sent before cancellation, and the booking is automatically cancelled if it is still not confirmed.
  - Emails in this flow now include a direct link to personal planning, with corrected URL formatting.
  - On the workstation booking record, <P code="personToWorkplaceBooking:emailConfirmationWarningNotificationSentAt" /> shows whether the pre-cancellation warning email has been sent.
  - Advanced guide: [Workplace booking confirmation windows](/entities/user-guide/booking-system/workplace-booking-confirmation-window).

- Platform emails
  - Emails sent by Surfy can now include improved branding (logo and sender settings).

- Parking booking
  - New **motorbike** parking space type is now available in parking space types.

- Booking maps (workstation and parking)
  - On maps opened from planning to book a workstation or select a district, spaces now show the **display name** (instead of the merged name), along with people on the relevant assignment layers.
  - When you open a map from planning, the view automatically centers on the relevant area (district, workstation or parking space).
  - On the parking booking map, space type icons are shown and zoom focuses on your booked space or available spaces.

## May 24, 2026 - v3.4.199

- <OT code="companyWorkingLocation" />
  - New property <P code="companyWorkingLocation:label" /> lets you set a **custom label** for each company working location (office, remote work, etc.).
  - This label replaces the default wording in **planning**, **bookings** and **global person search**.
  - In planning, each working location choice (office, remote work, etc.) shows a **tooltip** explaining what that choice means for on-site workstation and parking booking.

- Plan
  - When you assign or remove a person on a **space** or **workstation**, assignments and indicators for that space (occupancy, counts) update immediately on the plan.

- <OT code="building" />
  - Property <P code="building:surface" /> is now labeled **Declared surface**, with a description clarifying that it is a manually entered value, separate from qualified surface calculated from modeled spaces.

- Parking booking (planning)
  - The collapsible “Book parking” panel appears only when no parking space is already booked for the time slot, in the current building or another building.
  - If a parking booking already exists in another building for the same slot, a message explains this and new booking options are not offered for the current building.
  - When a booking already exists in the building, reserved spaces are shown directly, without the collapsible panel.

## May 21, 2026 - v3.4.199

- <OT code="building" />
  - New property <P code="building:code" /> on the building record.
  - <P code="building:surface" /> is also shown on the building card when set.

- <OT code="person" />
  - New property <P code="person:mainLocation" /> (reference establishment) on the person record.

- Workday import of people, organizations and cost centers
  - The import now sets <P code="person:mainLocation" /> from each person’s Workday location.
  - During the building-assignment step, <P code="personToBuilding:allowWorkplaceBookingInTheBuilding" /> and <P code="personToBuilding:allowParkingBookingInTheBuilding" /> are set according to the target building’s <P code="building:code" />.
  - The generic thermal vehicle assignment step is blocked with a clear message if the expected vehicle (external key `GENERIC-THERMIC`) does not exist in Surfy yet.

- Assigning a person on the plan (checklist dialog)
  - When you assign a person to a **space** or **workstation**, the dialog that offers to remove their other existing assignments has been improved for the **buildings** section.
  - Each other building listed shows icons for whether the person is **counted** in the building (<P code="personToBuilding:addToPeopleCount" />), may **book a workstation** (<P code="personToBuilding:allowWorkplaceBookingInTheBuilding" />), or may **book parking** (<P code="personToBuilding:allowParkingBookingInTheBuilding" />) there.
  - By default, only building assignments where the person is still counted remain **checked**; links already excluded from the count are no longer selected automatically.
  - If you confirm removing an assignment to a building where workstation or parking booking is already allowed, Surfy **no longer deletes** the link: the person is removed from the building count, but the related booking options are kept.
  - The same icons appear on the **person record** (building assignments panel) and in **global person search** results.

- Parking booking (planning)
  - Parking booking options are grouped in a collapsible “Book parking” panel.

- Workstation booking on an assignment layer
  - Clearer booking button labels when a specific floor applies to the selected time slot.

- Color properties
  - More reliable color entry when editing a color property on a record.

- <OT code="userRegistrationTenantRule" />
  - Refined help texts for OpenID claim options and tenant association.

## May 19, 2026 - v3.4.197

- Statistics in plan filters (breakdown by dimension)
  - Display as a **table** or **chart**, with an explicit choice between the two.
  - Pie and polar area charts are easier to read, with more consistent labels on the plan.

  <CloudinaryAsset publicId="help/changelog/v3.5.15/map-filter-analytics-fr" kind="video" asGif width={424} alt="Demonstration of statistics in plan filters" />
- <LIV code="dimension:dq-missing-color" />
  - New data quality report listing analysis and assignment layers without a usable color on the plan.
  - A suggested color is proposed for each affected layer, with bulk assignment of suggested colors to selected layers.
- Global person search
  - An icon now indicates in results whether the person can book a workstation in a building via <P code="personToBuilding:allowWorkplaceBookingInTheBuilding" />.
- <OT code="person" />
  - New property <P code="person:workflow" /> on the person record, usable to track integration or processing steps according to your setup.
- Workday import of people, organizations and cost centers
  - Import of **organizations** and their **hierarchy** in addition to people and cost centers.
  - Before synchronization, **scope** is displayed: recognized buildings, included people, and Workday locations without a matching Surfy building.
  - Matching people to Surfy buildings via building **external key** and Workday location (including when multiple locations are listed in one comma-separated key).
  - Dedicated step for **building assignments** in scope, enabling workstation and parking booking in the building when the link is created or corrected.
  - Automatic assignment to **districts** from the Workday cost center when building districts are correctly configured; the import reports buildings with multiple associated district types and blocks the step until configuration is fixed.
  - Refined **vehicle** handling and <P code="person:workflow" /> to chain assignment steps without unnecessarily reprocessing people already handled.
- Third-party service connection (platform)
  - When only one credential set is available for a connector, it is **selected automatically**.

## May 11, 2026 - v3.4.194

- <LIV code="personWorkingLocation:guest-planning" />
  - New **guest planning** view: create and track guests, select a guest, then access desk planning as for a regular person.
  - Improved invitation and guest list panels to make data entry clearer.
  - Guide: [Managing guests: role of the “Person type”](/entities/user-guide/guest-planning-managing-guests)
- Added <OT code="personType" /> to reference data and the menu: people can now be associated with a type, visible in records and related booking screens.
- For **roles**, it is now possible to **restrict scenarios** a profile can access, with updated help texts on buildings and guest management.
  - Configuration guide: [Restrict scenario visibility by role](/entities/user-guide/security-model/restrict-scenario-visibility-by-role)
- **Vehicle and parking bookings**: configuration has evolved (vehicle type / parking space type links and related rules), with vehicle planning administration better aligned with operational rules.
  - Guide: [Parking booking overview](/entities/user-guide/parking-booking)
- **Workday person and cost center import**: improved flow and synchronization for clearer, more reliable repeated imports.
- **Interface navigation**: breadcrumbs are now easier to read on the relevant screens.

## January 4, 2026 - v3.4.147

- The role matrix now groups object types following the menu organization.
- Plan tabs can now be configured for each role. When no tab is available, plan navigation via tabs is disabled.
- All plan options, except navigation options (zoom and cropping), are now configurable for each role.


## December 20, 2025 - v3.4.145

- Implementation of four new entities for vehicle and vehicle booking management:
    - <OT code="vehicle"/> for vehicle management
    - <OT code="vehicleType"/> for vehicle type management.
    - <OT code="vehiclePropulsionType"/> for vehicle propulsion type management
    - <OT code="personToVehicle"/> for vehicle assignments to people
- Implementation of two properties for booking configuration:
    - <P code="personToBuilding:allowWorkplaceBookingInTheBuilding"/>
    - <P code="personToBuilding:allowParkingBookingInTheBuilding"/>
- In the person card, icons now indicate whether the person can book parking or workstations in the building to which they are assigned.
- In space display options on the plan, it is now possible to choose the space type icon to display on the plan.
- In the workstation type editor
    - It is now possible to define the Z location of the object type position in the workstation type
    - There is an icon that allows previewing the 3D shape of the workstation type directly from the editor options



## December 9, 2025 - v3.4.140

- Implementation of a new district assignment report by building, which provides all information on district assignments by building in an Excel file.
- In <LIV code="personToWorkplaceBooking:dashboard-index" />, reports are now offered by building and it is possible to select multiple buildings.
    - A new report "Number of people who booked by building and by date" is available.
    - A new report "Occupancy rate by district" is available.
    - Reports including dates can now exclude weekends.
- The number of bookable workstations is now also available by floor and by district.
- A new property <P code="company:workplaceBookingConfirmationRange" /> allows defining the workstation booking confirmation period. If a period is defined in this option, on day D, the reserved workstation must be validated by the user. Otherwise, within 5 minutes after the booking period, the workstation will be automatically released.
- Various improvements to the meeting room booking page

## November 19, 2025 - v3.4.128

- Under the logo at the top left, icons are now displayed on two lines: the first for end users, the second for contributors.
- The filter on space type groups now allows coloring spaces on the plan. An option allows coloring spaces by space type or by space type group.
- Implementation of a new entity <OT code="workplaceUsageType"/> allowing to manage different workstation usages according to company terms and visualize them with different colors on plans.
    - Added a filter tab on the plan for workstations by workstation usage type.
    - Possibility to display the workstation usage type on the plan in workstation display options on plan
- The filter on space types on the plan now takes into account, without needing to reload the page, space types that are associated with spaces, even if they have just been added and associated.
- Search filters on entity list type pages now require a precise search of at least 2 characters to search in associated entities. This improves search filter performance and allows searching users in the company users page.
- The data quality report "Errors on space organizations" has been moved from organization reports to space data quality reports.
- Data reloading now checks data quality reports and displays an error message if errors are detected. It is therefore no longer possible to perform data reloading without first correcting errors present in data quality reports associated with reloading. For example, errors on space organization block reloading of floor data and therefore buildings.
- In space tooltips, depending on the chosen view, particularly organizations, rebilling and other entities with colors, the color is displayed in the tooltip, which allows the user to better associate the entity with its color on the plan.
- The "Direction" view on the plan is now simplified and no longer displays the direction and service name in spaces on the plan and includes people assigned to workstations.
- It is now possible to change the application language from the login page.
- In the 3D plan, it is now possible to display space names and floor name on the plan.
- Surfy now allows booking meeting rooms thanks to native integration with Microsoft Outlook, Microsoft Teams and Microsoft Places.
    - Implementation of a meeting room synchronization operation with Microsoft Places.
    - Added an option to view room bookings from the meeting rooms page <LIV code="room:meeting-rooms" /> and from the floor plan in 2D or 3D on the meeting room card.
- Surfy now allows user synchronization from Microsoft Azure Entra ID directory, which allows automatically creating users in Surfy as soon as they arrive in the company.


## October 15, 2025 - v3.4.122

- The platforms page now has a search engine to find platforms by name.
- Implementation of connection to Surfy respecting SAML v2.0 protocol.
- Update of Google Maps APIs allowing to select building or campus addresses on a Google plan.
- The badge indicating a new version is now also displayed in the user profile menu.
- Calibration of structures on the Google Maps plan allows updating the structure location in real time according to calibration. Calibration can also be performed using the mouse, by performing translation and rotation operations.
- In workstation booking day management, the calculation of bookable days per person takes into account only weekdays and excludes weekends.
- In the manage scale option in plan options, there is now a "Sensitive action zone" that groups options to dissociate and delete the scale, as well as modify the distance and name of the scale.
    - Scale deletion now requires confirmation.
- Assignment layers on multiple floors of the same building are now bookable.
- The administration menu now has a submenu allowing direct access to the platform company.
- When creating or modifying a company, the name format is now enforced: it must contain only lowercase letters, numbers and hyphens.


## October 6, 2025 - v3.4.110


- Plan options to zoom in and out with buttons at the top of the plan now perform zoom relative to the center of the plan visible to the user.
- All views now display space display names in addition to technical space names (merged name).
- Assignment layers now have a property <P code="dimension:workplacesBookableOnlyViaDimension" /> allowing to make workstations bookable only via district assignment and not by floor.
- In the <LIV code="personWorkingLocation:booking-maps" /> view or other consultation views without booking, unreserved workstations are now displayed in transparency.

## September 26, 2025 - v3.4.108

- Person deduplication now merges workstation bookings and work locations.

## September 21, 2025 - v3.4.103

- Added a company view allowing to display the list of all data quality reports.
- Creation of a data quality report on workstations that displays passage workstations with assignments.
- Updated FontAwesome icons to version 7.0.1.
- It is now possible to add object types with a central void in workstation types.
- Implementation of a company-level option allowing to activate building booking if all districts are crowded. [See documentation.](/en/entities/user-guide/booking/enable-building-booking-when-all-dimensions-are-crowded)
- The number of bookable workstations is now calculated by assignment layer and by building, then displayed in the assignment layer card. It is necessary to recalculate building data to see the result after modification.


<!-- ## August 27, 2025 - v3.4.100

- Added a company view allowing to have the list of all data quality reports. -->

## August 27, 2025 - v3.4.99

- Workplace booking plans now display the name of the merged space.
- Space names are now displayed above workstations in workplace booking plans.

## August 17, 2025 - v3.4.97

- Improved display of object type properties in documentation.
- The rotation icon for objects and workstations is now positioned above other shapes.
- The data quality report on district assignments now includes the email of assigned persons, the name of the assignment layer type, the assignment identifier and the district priority.
- Added district assignment priority in the building assignment report.
- In person search, only district assignments with the smallest priorities are displayed.
- Percentage types are now importable from Excel.
- Buildings in "View all bookings on a plan" are now only those with assignment layers; there is also now a photo and floor list for selection.

## July 2, 2025 - v3.4.94
- Added infinite scroll functionality in the meeting room display page to view all building rooms.
- After selecting a building in the meeting room display page, the building accordion automatically closes.
- Added functionality to manage district overload in workstation booking
    - It is now possible to define district priority in the district to person association
        - Districts are displayed in priority order in workstation booking, districts with the same priority are displayed simultaneously.
    - It is possible to define an overload threshold for each district
    - It is possible to activate overload management from the company

## May 25, 2025 - v3.4.91

- Associated object identifiers can now be exported in Excel exports from list pages if they are selected.
- A new view with occupations by Services is now available.
- Added two new reports in graphic reports for flex workstation bookings:
    - Number of people who booked by date and by district
    - Number of bookings by date and by district
- Implementation of a data quality report on district assignments to see the latest district assignments in reference buildings.

## May 15, 2025 - v3.4.88

- Improved space movement
- Improved plan image saving with the ability to select only which object types to display on the image

## May 12, 2025 - v3.4.85

- Improved space rebilling: when a space is distributed by workstation, workstations can now be part of a distributed cost center.
- Objects that are part of a workstation's physical inventory correctly change space when the workstation is moved.
- Implementation of a data quality report on workstation assignments to see the latest workstation assignments in reference buildings.

## April 22, 2025 - v3.4.82

- Improved workstation booking interface.
    - Implementation of a <OT code="companyWorkingLocation"/> entity in the "planning"/"planning administration" menu, allowing to add a work location per company. To use only certain work locations for flex workstation booking, the company must have work locations. Otherwise, all work locations will be used for booking.
    - Implementation of a view in "planning"/"person work locations" to see bookings on a plan, allowing to visualize where people who booked a workstation are located with navigation by date and floor.
    - Implementation of a search engine in this page to locate a colleague on the plan and see their schedule. This functionality is also accessible from the Teams application.
    - Added the security profile icon of people on person tooltips on booking plans.
    - When displaying a workstation booked by a person in the schedule, all bookable workstations are displayed instead of only the workstations in the workstation space.
- Added additional icons for meeting room audio/video equipment.
- Added a new property <P code="person:notAffectableEndDate"/>
- Added a new data quality report to list people whose non-assignable end date has expired

<!-- ## January 31, 2025 - v3.4.61
- Introduction of Surfy Copilot in Beta version to help with plan creation
-->

## April 2, 2025 - v3.4.70

- Improved building display on Google Maps plan
- Users can only be searched by email
- It is now possible to import campuses via Excel

## March 20, 2025 - v3.4.67

- Improved SAP interface for person import

## March 6, 2025 - v3.4.64

- Added German translations

## March 2, 2025 - v3.4.63

- Prices are now displayed with 2 decimal places and the exact value is available in the tooltip.

## February 20, 2025 - v3.4.62

- Object types can be excluded from orientation graph creation via an option in the object type properties
- Icons are all excluded from orientation graph creation

## January 23, 2025 - v3.4.59

- Objects are colored by default according to the object type color in all views, except in the occupation view where they are white.

## January 22, 2025 - v3.4.58

- Improved application performance

## January 12, 2025 - v3.4.52

- Improvements in error handling during import
- Implementation of an option to know if an object type is assigned or not to a person
    - It is necessary to check this property for lockers and assignable object types before this version
- Graphic dashboards by dates can be grouped by day, week, month, quarter or year
- In entity editing and viewing pages, associations under properties are now separated into 3 parts: base associations, reporting associations and security associations. Moreover, instead of being open and displayed directly, you now need to expand the association you want to see for details. This modification allows faster page loading, presents less irrelevant information to the user and offers more space for tables. Associations are sorted alphabetically.
- Improved API allowing the use of plans in an external context, for example integrating Surfy plans into another software to choose a free workstation to assign.

## December 27, 2024 - v3.4.49

- The color palette now has white and black.
- In space type selection there is now the typology icon
- Implementation of color selections for cost centers, organizations and security profiles

## December 14, 2024 - v3.4.47

- Improved zoom on plans on touch and mobile screens
- Implementation of a "Legend" entity allowing to create custom legends for plans to export as images
    - Legends must be configured and can be used in image exports
- Plan openings during workstation booking now use the same right window
- Dashboards to have according to the chosen period:
    - Workstation bookings by day of the week
    - Workstation bookings by date
- Synchronization implemented with Lucca HR management software
- Language choice is preserved even after disconnection from Surfy
- Image save window takes into account floor change
- 3D plans can now be saved as images

## December 3, 2024 - v3.4.44

- Overall improvement in object movement speed
    - Improved movement of space points in plan editing mode
    - Improved movement of scale points
    - Improved movement of 2D plan navigation
- Districts are now displayable on space text areas on the 2D plan and in their tooltip

## November 30, 2024 - v3.4.43

- Circle, triangle and rectangle type icon sizes are now standardized
- Icon size in workstation types is now static and is 30cm regardless of icon size in plan scale
- Flex workstation bookings can now be made on an entire building, you need to assign people directly to the building and set workstations to flex and bookable
- The number of bookable days in the schedule is now configurable from company properties

## November 20, 2024 - v3.4.40

- An icon warns of District mode configuration (In the building color bar above the plan, following the current view name). Clicking this icon exits District mode.
- Implementation of parking booking in the assignment building, on the planning page. Codes to use on space types are PARKING-CAR, PARKING-ELECTRIC-CAR and PARKING-PRM.

## November 13, 2024 - v3.4.38

- Improved 3D cuby engine.
    - Possibility to activate or not the display of ghost floors from 3D plans.
    - The building's 3D plan on the plan centers better and has better brightness
    - Spaces between floors now take into account the floor ceiling height and it is possible to have 0m gap in display between floors
- Person data quality reports have been modified
    - The report of people without assignment now excludes spaces, workstations, buildings and districts
    - The report of people without assignment but assigned to a building, now excludes assignments to spaces, workstations and districts

## November 5, 2024 - v3.4.36

- Color display in space typology selection box

## October 29, 2024 - v3.4.32
- Modified color choice palettes
- Added colors in the "organization hierarchy" page
- The "Directions" plan view now displays the Direction name and service name on the plan
- Added a "display name" for spaces, useful for displaying common meeting room names for example
    - This name can be searched or displayed on the plan
- Implementation of the "Meeting Rooms" page allowing to quickly view all building meeting rooms
    - Meeting rooms displayed are space types grouped in a space type group with code MEETING
- When creating an entity there is now a mode to "edit after creation". The "edit card after creation" mode is the default mode. It comes in addition to "continue creating" or "open after creation" modes.
- Implementation of FontAwesome icons in version 6.6.0

## October 3, 2024 - v3.4.22
- Buildings can now be searched in the global search bar
- Implementation of campuses allowing to group several buildings
    - Added an icon to have the grouped view of buildings in the top menu shortcuts
- Added privacy policy in the login page
- In 2D plan mode, tooltips now appear to the left of shapes to avoid screen shaking effect
- In automatic association to a platform via authentication rules, only the connection type of the rule allows association with the platform
- Space typology groupings now have, from the plan tab, help that recalls typologies included or not in the grouping.

## September 6, 2024 - v3.4.13

- Implementation of FontAwesome icons in version 6.5.2
- Implementation of an advanced mode for 3D object type visualization to preview them without axes and ground occupation area
- The login page now includes a registration link and a link to the Surfy website
- Improved 3D visualizations to remove screen shaking effect
- Updated Surfy connection systems using OpenID Connect
- Cost center view opens on space cost centers by default
- Improved automatic imports by automatically creating colors for new entities
- Added current view name on tooltip text to change views on plan view
- Added current view name at the top of the plan page in parentheses after the floor name in 2D in 3D and on the building in 3D
- Added building address in plan image legend
- Added an option from plan image download to preview the legend before image export
- Improved 3D floor navigation

## June 5, 2024 - v3.3.233

- The company tile now has a link to the company dashboard
- A person can book flex workstations in several districts
- The plan view icon is now the first in the vertical icon list
- Doors are now taken into account in scenarios and 2D image exports
- Checkboxes to select objects or dimensions on the plan are more readable.

## April 30, 2024 - v3.3.232

- From the plan in editing, the shortcut to merge vertices is now shift + w
- The person's company is now called service provider company.
    - It is possible to associate a service provider company with an object type and associate a service with it (For example: Fire extinguishers managed by Dubernard)
    - It is possible to associate a service provider company with a space type (for example Otis for elevator maintenance)
- It is possible to create an intervention on an object by a service provider with a date and description
- Service providers are visible on the plan on object and space cards
- Creation of a data quality report on objects, allowing to find physical inventory objects that are not in the same space as the workstation to which they are attached
- Creation of a data quality report on spaces allowing to find spaces that have standing capacity equal to the number of seats to regularize the situation and reset standing capacity to 0 and have correct total capacity

## April 15, 2024 - v3.3.229

- The Capacity property on space is now called Standing capacity
- New calculated properties are now available
    - Total capacity which is the sum of standing capacities of spaces and seats (be careful to remove standing capacities of spaces that duplicate with seats to have correct total capacity)
    - Seating rate per workstation
- Implementation of space type groups allowing to group space types and therefore group indicators by space type group. The grouping takes into account space type inclusion or exclusion. For example:
    - Total surface excluding parking
    - Number of parking spaces (disabled, bike, motorcycle, electric, ...)
    - Total capacity excluding catering
    - Total capacity of meeting spaces

## April 10, 2024 - v3.3.228

- It is now possible to recalculate building data directly from the assignment layer selection card
- In workstation booking only workstations checked "bookable" are bookable. Non-bookable workstations are transparent, inert and have no display text
- It is possible to book workstations while being present in several districts
- In global search, links to views not available based on roles are no longer clickable

## April 4, 2024 - v3.3.224

- It is now possible to enter the number of assignments in a district manually without having to create and associate real people in Surfy

## March 25, 2024 - v3.3.223

- Double confirmation when deleting plan scales
- Added price on objects in addition to object types
- Added current day in space booking schedule for flex workstation booking
- View building assignments from search engine when a person is searched
- The person data quality report "People assigned to a building without workstation assignment" now excludes "non-assignable" people
- Implementation of a data quality report on spaces allowing to find spaces without points or with only 1 or 2 points
- Fixes
    - Improved tooltips with multiple points that were truncated

## March 7, 2024 - v3.3.219

- Added a link to go to Surfy Academy from the profile menu

## February 27, 2024 - v3.3.217

- Implementation of an option to change the quality of 2D plan image export.

<!-- 
- Implementation of PDF image export
** vault implementation for secret management **
-->

## February 15, 2024 - v3.3.211

- Improved plan navigation via touch devices
    - Touch gesture zoom activation
    - Improved shape selection
    - Disabled tooltips
- Possibility to see security icons (Surfy2) in inventory PDF export
- On the plan, clicking on space, workstation or object text has no effect
- Improved left menu
    - Added icons for first level options
    - It is now possible to reduce the left menu to have more space on the rest of the page
- Improved authentications
    - Google connection opens Google login page directly via popup
    - Improved certificate management for Microsoft 365 connection
- Harmonized building photo view display according to building type (vertical, horizontal or without images)
- The top left icon to see the company dashboard is no longer directly available, you need to go through administration menu > companies to access it

## January 13, 2024 - v3.3.208

- It is no longer possible to assign a person to a flex or passage workstation via the plan interface
- It is now possible to zoom on the selected assignment district
- Added an "is bookable" option on workstations allowing to indicate to a booking tool that the workstation is bookable

## December 2, 2023 - v3.3.205

- Implementation of an option on the company allowing to activate pathfinding features (beta)
    - Implementation of time and distance calculation between two shapes
- The default 3D view of the floor is now the zenith view
- Implementation of two new segment types
    - for sliding doors
    - for empty partitions

November 2023 news:

<Youtube code="yXREgUBb_vQ"/>

## November 17, 2023 - v3.3.204

- Implementation of a section allowing in case of error to refresh the page, disconnect or contact us
- Activation of FontAwesome icon search for object types in uppercase or lowercase
- Harmonized display of icons represented on the plan (shape, background color, border color)
     - In object selection to put on the plan
     - In global object search
     - When adding to the plan

## November 13, 2023 - v3.3.203

- Cost centers have at the end of their name:
    - a * when they are distributed by building
    - two ** when they are distributed by floor
- Implementation of an option to search in lists for fields without value
    - for example list people without employee number, email or cost center
- The news list is now available from https://help.surfy.pro
- In plan editing mode segments formerly dotted are now solid purple lines to easily add points on them

## November 10, 2023 - v3.3.202

- Improved person deduplication report by adding all person properties
- Added a segment type to create a simple partition without thickness, useful for open space boundaries for example or building outline
- Changed boolean type display in read-only from checkbox form to "Yes" or "No"
    - For example in import comparisons
- Added number of workstations per cost center in cost distribution report
- Improved cost center Excel report by adding a tab specifying surfaces to distribute by cost center

---

## November 6, 2023 - v3.3.201

- Improved synchronizations with partner applications
- Implementation of doors in 2D and 3D plans via qualification of separation segment between 2 spaces
    - Doors are now materialized in 3D partitions
    - Possibility to display the door on both sides of the segment for doors with opening in both directions
- Improved partitions in 3D plans
- Segments belonging to multiple spaces are colored red and are slightly wider in plan editing mode
    - The objective is to visually identify them in modeling phases
- Data quality reports now have pagination

## October 27, 2023 - v3.3.199

<Youtube code="0ES_njXDAec"/>

- Implementation of a data quality report on people allowing to find duplicates based on emails, employee numbers or first name and last name couple

## October 20, 2023 - v3.3.197

- Implementation of filters on lists by workstation, room, floor or building when there is a link
- Harmonized right-side option opening windows
- Implementation of a "security deposit" property on the building
- Implementation of a "cylinder number" property for spaces

<Youtube code="WP2wDykMBiY"/>

## September 18, 2023 - v3.3.194

- Added an icon on object types in the add object option in a space allowing to see if the object type has a 3D model
- Updated FontAwesome icons to version 6.4.2
- Default sorting of 3D models by name
- Implementation of contextual help in imports
- People with the "non-assignable" property checked can no longer be associated with spaces, workstations or assignment layers from plan options

<Youtube code="wdVhXVFKapU"/>

## September 6, 2023 - v3.3.192

- Improved file imports

## September 4, 2023 - v3.3.191

- Implementation of new data quality reports on plan scales
    - Allowing to detect and delete unused plan scales
    - Allowing to give unique names to plan scales with floor and building names used by scales
- Implementation of new data quality reports on spaces allowing to detect empty space names or identical space names on the same floor

## August 25, 2023 - v3.3.188

<Youtube code="M34PFhnWlj0"/>

- Implementation of a view dedicated to assignment layers with layer selection navigation
    - The first available layer is selected by default
- Views must now be included in people's roles to be visible
    - A building can have a default view that will be used when connecting for the first time when opening the plan
    - Based on user roles only views that are authorized will be available
        - This functionality is disabled for now pending adequate role configuration on platforms and administrator training
    - If the person has no view associated via these roles; the space typology view is still offered
- Sorting of assignments to analysis layers and spaces by alphabetical order of last names then first names
- Implementation of an option to create ghost floors when not all floors are modeled in the building in 3D plans on the plan
- The lowest floor above ground floor is now used as reference structure for 3D plans on the plan
- Added help for synchronization operations with other applications
- The space inventory list or assignment list on the plan remain accessible regardless of space name length
    - Also for selected dimensions
- Added line breaks in object type descriptions in PDF inventory
- Added object type manufacturer in PDF inventory
- Implementation of Warning and Safety Condition icons from ISO 7010 standard in Surfy icons
- Implementation of triangle icons
    - Possibility to configure icon background color
    - Possibility to configure icon border color
- Security icons now have default color, background color, border color and shape values
- A second confirmation is requested when deleting object type families
- Implementation of a data quality report allowing to find problems on organization hierarchy associated with spaces
- Filters implemented on organizations
    - From the plan, in space editing, only services are associable to the space
    - From the organization editing page, only directions can be associated as parent organization
- Assignment layers must now be associated with at least one building to be used as assignment layer via "assignment layer to building" association from assignment layer editing page
    - Scenarios will be associated with this layer if "Associate analysis and assignment layers with spaces" is checked
    - It is no longer possible to associate people with analysis layers
- Separation of surface and workstation graphic reports in distinct tabs for better readability in building and company report pages
- Improved Excel reports
    - Added assignment or analysis layers of spaces for each physical or virtual object in inventory report
    - Added organizations and cost centers of spaces for workstation or space assignments in building person report
- People assigned only to scenarios are now correctly displayed in the global search bar

## June 14, 2023 - v3.3.184

- Proposal to delete a person's assignments on workstations or spaces when assigning the person to a space
    - Assignments in the same building are checked by default

## June 9, 2023 - v3.3.183

- Possibility to refresh all entity data from the import page
    - Practical for example to refresh full names of people after an import which will improve person search

## June 6, 2023 - v3.3.182

- Added object type family, number of seats and carbon footprint in merged building inventory report
- Implementation of an icon to optimize space for the plan and hide plan navigation menu
- Implementation of an option to include or not scenarios in global search
- Reuse of a vertex on multiple spaces
    - Implementation of an option to separate a vertex on multiple spaces
    - Implementation of an option to merge vertices on multiple spaces into a single vertex
- Possibility to rotate icons in 2D, rotation is only applied in 3D and in 2D editing mode.

## May 25, 2023 - v3.3.180

- Added a building chart representing qualified surface by space typology
- Implementation of 2D heat maps. Heat maps are not exportable as images for now. Don't hesitate to contact us if you want to add other heat maps. The following maps are available for now:
    - Assignment density of workstations
    - Seating density
    - Workstation density
    - Furniture carbon footprint density
- Possibility to search on integer and decimal types in search fields to the right of lists

## May 23, 2023 - v3.3.179

- Added company name and building name in image exports

## May 16, 2023 - v3.3.177

- Improved navigation experience with browser scroll bars
- Replaced icons in calculated data displays from the plan with a more readable property list
- On page reload plan editing mode is no longer saved and must be reset via option or keyboard shortcut "e".
    - Users tended to leave it activated without making plan modifications which reduces navigation performance and impacts user experience
    - Editing mode should only be activated to make plan modifications
- Implementation of transparency on space colors in image export

## May 15, 2023 - v3.3.176

- Added a photo field on a space
- Added direction and service fields in the "List people without workstation assignments" report

## May 2, 2023 - v3.3.175

- Implementation of an option to see space colors with transparency

## April 28, 2023 - v3.3.174

- Added a tab in building person report with building district assignments

## April 27, 2023 - v3.3.173

- Added employee number and email as filter in person search for assignments
- Added an option to change partition display mode in 3D plan
- Implementation of mechanism to assign people to workstations based on days of the week
- Added carbon footprint management in kilograms of CO2
    - Carbon footprint per object type
    - Carbon footprint per analysis layer per square meter
- Grouping of security profiles assigned to workstations or floor spaces in a single tab
- Harmonized navigation and coloring of 2D and 3D plans
- Added icons in workstation types
- Introduction of red security icons from ISO 7071 standard
- Possibility to have square icons
- Added an option to choose segment creation distance and mouse point will be used for direction
    - This option allows creating squares or rectangles
- Added object type family in building inventory report
- Implementation of a free text field on workstation called "Comment"
- Workstation coloring on the plan now has a dedicated tab to the left of the plan: Color workstations according to their state
- Following an assignment to a workstation or space, a window detects other person assignments on workstations, spaces or buildings and proposes to delete them
    - By default for deletion only assignments in the same building are checked
    - If the workstation is passage, the same window proposes to delete the workstation passage type
    - Scenario assignments are not proposed for deletion
- Added an option to assign people to workstations based on presence days in the week
    - Possibility to see free workstations based on days of the week
- Adding company users requires using a filter with the exact email or name of the person to find them
- Analysis layer and typology colors on the plan are now the real defined colors and are no longer "softened" by Surfy, allowing plans respecting exactly the company's graphic charter

## March 30, 2023 - v3.3.168

- Verification of company associations at each connection
- Added an option to directly open a page after connection via Microsoft accounts
- Increased space around objects and workstations after zoom

## March 26, 2023 - v3.3.167

- Added room assignments in transfer matrix in its dedicated tab and import of room assignments from matrix in space transfer matrix import page from room assignments

## February 27, 2023 - v3.3.164

- Possibility to see from the plan the security profiles of people assigned to spaces in the people tab
- Possibility to display on the plan the security profiles of people assigned to spaces
    - Configuration is available from space display text management tab in People tab
- Possibility to define the number of people to display on the plan per line
    - Configuration is available from space display text management tab in People tab
- Possibility to display on plans only people with security profiles
    - Option available from views tab
- Implementation of a new "Security Compliance" view
    - Allows quick analysis of people assigned to workstations or spaces with security profiles.

## February 21, 2023 - v3.3.163

- The building inventory page, as well as inventory PDF export, now presents all physical and virtual inventory objects

## February 16, 2023 - v3.3.162

- Scenario floors now have the correct scale directly after creation without needing to refresh the page

## February 6, 2023 - v3.3.161

- Reorganization of 2D plan icon options by grouping contextual options to the right of the list
    - The add room option is only available when nothing is selected on the plan
- Possibility to reuse a vertex when creating a space
    - Option to merge multiple spaces into one via vertex options
- Object type default color is now white
- Re-implementation of transfer matrices

## January 25, 2023 - v3.3.160

- Consideration of complex identifiers in synchronization with zbre application.
- User emails no longer overflow from menu when connecting with Surfy accounts

## January 12, 2023 - v3.3.157

- Implementation of new menu for all users
- Possibility to choose colors via advanced mode
- Implementation of certificate for connection with SAP Success Factors (Security improvement)
- Renaming of flex places and free places to flex workstations and free workstations to dissociate workstations and free seats
- Error on surface calculation of direction type organizations
- Surface calculation in 3D tooltip

## January 9, 2023 - v3.3.152

- Creation of a view for organization hierarchy
    - A role update is necessary to see this view by Surfy
- Display on plan of cost centers associated with people assigned to workstations
    - Accessible via plan cost center tab
    - Use of multiple coloring (hatching) of workstation in case of assignments of people with different colored cost centers
        - Implementation of hatching for person security profiles
- Space types with "do not display walls" option now have dotted polygons in 2D plan image as outline.
- Implementation of loading and blocking of vertex creation while vertices are being created
- Implementation of an option to reset rotation angle of workstations and objects on 2D plan
- Implementation of full name in person card
    - Full name is calculated after saving from person card. Data must be reloaded after Excel import.
    - It is possible to search full name from search bar
    - Full name can be used as key in Excel import

## December 1, 2022 - v3.3.145

- Implementation of new 3D plans (floor and building)
    - Role adjustment necessary
- Implementation of automatic calculation of monthly work hours in cleaning service report
- Use of correct background image in exports of entire building in zip

## November 28, 2022 - v3.3.142

- Implementation of object type manufacturer for object types to identify brand or manufacturer
- Possibility to see number of seats on plan and in tooltip

## November 24, 2022 - v3.3.139

- Copy to cart
    - Protection of entity type copies by an option in roles
    - Possibility to copy to cart from entity list (object types and workstation types)
- Implementation of dedicated navigation on plan icons for assignment layers in 2D plan
- Possibility to add videos in news list
- Added available seats per object types
    - Calculation of seating ratios for analysis dimensions
    - Possible update of seats per object types from workstation type editing page
    - Display of number of seats and seating rate per person in all dimensions
- Implementation of fields
    - "Created by user" which specifies the name of the user who created the entity
    - "Updated by user" which specifies the name of the user who last modified the entity
- Added pagination navigation on building pages (map, 3d, ...)
- Initial limitation of 3D building display to 10, as it's impossible to display more than 16 buildings in 3D simultaneously
- Introduction of functionality to separate a space into 2 spaces by selecting two vertices
    - Role configuration is necessary to benefit from this functionality
<Youtube code="7tGXPZaw3c0"/>
- Updated Microsoft 365 authentication to support connections via all mobile phones and tablets
    - Automatic Microsoft 365 token extension from 35 minutes before end.
        - Token duration remains one hour
- Implementation of "Building owner user" property on buildings
    - Building owner user always sees the building and building floors even if there are content roles in place.
    - Owner can be modified or removed on building
    - When creating a scenario, the user who creates the scenario becomes the building owner
- Building dashboard loading problem

## November 7, 2022 - v3.3.124

- Possibility to copy a building to cart via scenarios page
    - Plan scales must have unique names in source and target platform
    - Plan structures must have unique names in source and target platform
    - Rooms and workstations must all have a name
    - Object types must have unique names in source and target platform
- Refresh of building scenario data from an icon in scenarios page

## November 5, 2022 - v3.3.123

- Floor navigation on the right now occupies its own space instead of being above the plan
- Moving object types and workstation types across multiple platforms via cart
- File import allows importing multiple entity types
    - One per Excel tab
    - Tab names can be technical names of entity types

## October 23, 2022 - v3.3.109

- District management in Flex environments
    - Grouped selection via plan of an analysis layer
    - Direct assignment of a person to an analysis layer
    - Association of an analysis layer to a building to calculate assignments by analysis layer
    - List of analysis layer assignments
    - List of analysis layer inventory

## October 18, 2022 - v3.3.108

- Export of multiple floor images in png in a zip file from 2D plan image export tab

## October 14, 2022 - v3.3.106

- Rooms with icons via icon display on plan have white background by default.
- Added number of objects in object type list on plan
- Added object type family and shape in object card on plan
- Added an icon on person security profiles
    - Icon display in assigned person list
    - Icon display in assigned workstation tooltip
- Added person gender
    - Requires view and content update
- Proxy of plan background images
- Center on plan option no longer takes into account room anchoring when display line is not checked (cuby alignment)
- Data quality report of unused object types correctly deletes object types

## September 14, 2022 - v3.3.99

- Added complete inventory tab (merged physical and virtual) in building inventory report
- Updated information presentation on the left of the plan
    - Moved navigation icons to the left
    - Dimensions and indicators are available via accordion under the element
    - Possibility to open or close all at once
- Readjustment of rates and ratios on building dimensions

## August 18, 2022 - v3.3.96

- Added help for roles in Surfy allowing to recall roles and associated functionalities
- Added space analysis layer report by building
- Opening of global backup file

## August 13, 2022 - v3.3.92

- Updated Z#bre interface allowing synchronization of multiple buildings
- Added new security icons

## July 26, 2022 - v3.3.90

- Added room assignments in transfer matrix in its dedicated tab and import of room assignments from matrix in space transfer matrix import page from room assignments

## July 25, 2022 - v3.3.89

- Improved quality of "Screenshot without legend" option renders

## July 23, 2022 - v3.3.88

- Improvements to floor and building 3D plan navigation
- Introduction of new navigation menu available from user photo
- Sorting of scenarios by creation order (last created first in list)
- Added name filter for workstation selection from workstation selection dialog
- Added animations in 2D plan zooms
- Plan grid only available in 2D plan editing mode
- Conservation of plan view in 2D plans.
    - Modifications made after changing plan view are not saved
- Added an option to move a person assigned to a workstation to the workstation room from room assignment view
    - Requires page refresh
- Simplified and enlarged workstation tooltip to read assignments more easily
- Copy of object identifiers identical to comparison in import
- Display via icon when a person is assigned to a building without being counted in person card
- Updated workstation card
    - Opening person card by clicking on photo from plan
    - Zoom on workstation on plan from workstation list
- Added flex workstation ratios as indicator
- Re-implementation of zoom on loading of object type and workstation type editors

## June 26, 2022 - v3.3.81

- Creation of data and image export to Sharingcloud
- Replacement of 3D floor display including 3D shapes
- Added an option to see person information from sidebar accessible from person options
- Recentering of workstation positions according to center of occupied space on ground
- Inventory
    - Added tab containing virtual inventory in building inventory report
    - Sorting by floor level order in PDF inventory
- Changed zoom in/out behavior in plan to stay centered on selected shapes
- Improved rotation of workstations and objects from 2D plan
- Readjustment of analysis dimension, organization and room type foisonnement rates

## May 12, 2022 - v3.3.73

- Added service and direction in data quality report of people not assigned to workstation but being in a building

## May 5, 2022 - v3.3.70

- Added building structure
- Integration of building structure in 3D plans
- Improved ergonomics of room and object type creation
- Loading of 3D models of object types

## April 23, 2022 - v3.3.67

- Added person company for service provider occupation management

## April 19, 2022 - v3.3.63

- Use of relative size for texts and circles in polygon creation

## April 17, 2022 - v3.3.62

- Updating space analysis layers from plan requires space data to be saved beforehand.
- Scenarios no longer copy external keys of buildings
- Copy image url in lists and simple view
- Data quality
    - Excel export of data quality table selection
    - Person data quality report for people who have contract end date after today and who are assigned to a workstation
- Added deletion in entities in context of HR data import from SAP SF and Talentsoft

## March 22, 2022 - v3.3.58

- Added news list from user profile

## March 22, 2022 - v3.3.57

- Search bar closes when clicking outside search area
- Updated texts to associate entities
    - For example "Create and associate workstation assignment" becomes "Create workstation assignment"
    - Removed "Associate workstation assignment" tab when not relevant
- Fix of 3D rotation behavior (Stop and refresh)

## March 20, 2022 - v3.3.55

- Added an option to remove object colors on plan
- Added a filter option to color workstations according to person security profile on 2D plan
- Possibility to add as text on plan:
    - Person organizations
    - Person cost center
    - Person security status
    - Workstation organizations

## March 13, 2022 - v3.3.54

- Updated global search bar behavior
    - Preserves search, but closes results window

## March 10, 2022 - v3.3.50

- Creation of person card, link via search
- Added number of building assignments in sum of building assignments
- Explicit message in entity dialog when no entity is found
- Re-implementation of legend in image exports

## March 5, 2022 - v3.3.43

- Display images via Surfy server as option per platform. Configurable from company page.
- Add an option to clear saved filters
- Distances and decimal numbers can be saved with decimal values containing 0 like 5.0004
- Implementation of tooltips on Google map for locations with multiple buildings
- Added enterprise authentication via OKTA
- Automatic redirection to page with company list if there is only one company
- Possibility to set up rules for authentication (automatically associate users with a platform with roles and content roles during registration)
- Management of text movement in role options
- Saving filters on associated entities from editing pages (for example room organizations)
- Export of Surfy icons in images
- Delete or remove scale from plan

## February 26, 2022 - v3.3.38

- Excel import formats now accept schema names in titles for example "person:code" instead of "Employee Number (person)"
- Added Italian as language
- Implementation of a menu dedicated to data qualities and a new data quality report for people assigned only to a building
- Implementation of property selection in tables (list type pages)
- Person to building import in SAP SF import
- It is now possible to navigate to more than 5 entities for associated objects from an entity viewing page by default

## February 13, 2022 - v3.3.38

- Implementation of a tab dedicated to data qualities to filter:
    - People assigned only to a building
    - Unused workstation types
    - Unused object types
- Field selection in list filters and corresponding Excel outputs.
- Filter memorization in lists.
- Possibility to associate a person with a building.
- Added a 2nd confirmation for building, floor and room deletion.
- Object height is now respected in Floor 3D view.
- Memorization of search for adding workstations or objects.
