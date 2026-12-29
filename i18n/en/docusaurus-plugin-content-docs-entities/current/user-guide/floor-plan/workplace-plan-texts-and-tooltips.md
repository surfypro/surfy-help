---
sidebar_position: 5
sidebar_label: Workplace plan texts and tooltips
---

# Workplace plan texts and tooltips

On a floor plan (<LIV code="floor:map" />), you choose which **workplace** and **person** details appear in **workplace plan texts** (on-map labels) and in the **workplace tooltip** (content on **hover**). Configuration mirrors space texts: **Plan** and **Tooltip** tabs.

## Prerequisites

- Access to a <OT code="floor" /> plan (<LIV code="floor:map" />).
- The same permissions already required to open **map options** and configure workplace texts.

## Open the configuration

1. Open the floor plan.
2. Open **map options**, then **workplace texts**.
3. Choose the **Plan** tab (on-map labels) or the **Tooltip** tab (hover content).
4. In each tab, use the **workplace** and **person** sections to select properties.

## Enable and order properties

- Turn properties on and reorder them for the reading order you want.
- If a value is empty, the corresponding line is omitted (same behaviour as space tooltips).
- With the default configuration unchanged, hover and labels behave as before.

## Several people on a workplace

When a workplace has **several** assigned people, the **workplace tooltip** shows **one block per person**, with the same person property catalogue in each block.

## Showing person state

**Person state** (<P code="person:personState" />) is a person’s business status. Each state can have a **label** and a **person state code** in your organisation’s reference data. Codes are not fixed: they come from your master data.

It is **not** the **security profile (H&S / SST)** (<P code="person:personSecurityProfile" />).

Like **name** and **merged name** for a space, **person state** is offered as **three independent options** in the person list:

- <P code="person:personState" /> — the state **label**;
- **person state code** — the state code;
- **full label** — label and code together, as `label (code)`.

These options apply to **workplace plan texts** and to the **workplace tooltip**. When you turn them on, the label, the code, or the full label appears on the plan and on workplace hover.

## Limits

- These **person state** options do **not** extend here to people shown in a **space** (labels or tooltips for people in a room).
- Do not confuse **person state** with **security profile (H&S / SST)** — they are distinct pieces of information.

## See also

- [3D preview of a space](/entities/user-guide/floor-plan/room-3d-preview)
- [Visual edges on an object type](/entities/user-guide/floor-plan/item-type-visual-edges)
- [Pathfinding](/entities/user-guide/floor-plan/pathfinding-campus)
