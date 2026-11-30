---
sidebar_position: 1
sidebar_label: People org chart (Relations)
---

# People org chart on the profile (Relations)

## What is this feature for?

On a <OT code="person" /> profile, the **Relations** panel lets you see the **managerial structure** around that person as a read-only **org chart**: **managers** above, the person in the center, **reports** below.

You can also switch to the hierarchy **Browser** (step-by-step navigation), which was already available.

:::tip People org chart ≠ organization hierarchy
This chart links **people** through hierarchical **person-to-person** relationships.  
It is **not** the **organization** tree (Direction / Service) used elsewhere in Surfy to structure the company.
:::

## How to configure hierarchical relationships?

The org chart only shows relationships whose **type** forms a managerial hierarchy.

1. Open a <OT code="personToPersonType" /> (person-to-person relationship type), with the usual admin rights.
2. Set <P code="personToPersonType:hierarchyOrientation" />:
   - **No hierarchy** — this type does **not** appear in the org chart or the hierarchy browser (relationships stay in the flat list on the Relations panel).
   - **Source is the superior** — for each relationship of this type, the **source person** is the manager, the **target person** is the report.
   - **Target is the superior** — the opposite: the **target person** is the manager.
3. Save the type, then create (or check) the <OT code="personToPerson" /> records between the people concerned.

Without at least one hierarchically oriented type and matching relationships, the org chart shows only the open person (discreet message); the **Org chart** / **Browser** toggle remains available.

## Where to open it?

1. Open a person’s **profile**.
2. Go to the **Relations** panel.
3. Choose **Org chart** (default when available) or **Browser**.

## What do the outputs look like?

### Org chart (person-centered)

- The **open person** is highlighted at the center of the tree.
- **Managers** appear **above**, **reports** **below**.
- Each card typically shows the **photo** (avatar), **name**, **title**, plus **service** and **direction** when known.
- **Hover** (tooltip) repeats this information, including the photo, so you can read a card without opening it.
- When a manager has **several** direct reports, they are grouped under **Direction banners** (or “Unassigned” when the person has no linked organization).
- **+** controls to **show** or **hide** a level above / below (progressive loading).
- **Pan** (drag) and **zoom** on the large canvas; actions to **recenter** on the open person, **fit all**, and zoom.
- **Open profile** for another person from a card (the open person does not need that shortcut).

### Hierarchy browser

**Browser** mode keeps the existing **step-by-step** hierarchy walk (up / down) without the org-chart canvas. Useful for a focused path rather than a spatial overview.

### Other relationships list

Relationships whose type is **No hierarchy** stay in the Relations panel **list**: they do not populate the org chart.

## What this feature does not do

- **No** editing or creating relationships from the org chart (read-only).
- **No** whole-company tree in one go: only the neighborhood of the open person, expanded with **+** as needed.
- **Not** the **organization** org chart (Direction / Service): Direction banners on the canvas are a **display grouping** of reports by assignment, not an organization browser.
- **No** PDF export / print of the org chart in this version.

## See also

- Relationship type: [Hierarchical orientation](/entities/human/person-relations/person-to-person-type#hierarchy-orientation).
- <OT code="personToPerson" /> — relationships between people.
