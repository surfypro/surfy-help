---
sidebar_position: 2
---

# What's New (alpha)

This page describes **visible changes** already **deployed** on the **Surfy alpha application** ([app-alpha.surfy.pro](https://app-alpha.surfy.pro)), before they are rolled out to the standard production application.

**To try these updates**: [https://app-alpha.surfy.pro](https://app-alpha.surfy.pro)

Most organizations’ day-to-day application remains at [https://app.surfy.pro](https://app.surfy.pro).

When a release goes to production, only **features** are moved to [What's New](./app.md); the **Fixed bugs** sections are **not** copied to production (they are for the test team during the alpha cycle). This page is then hidden by renaming it to `_app-alpha.md`.

## December 30, 2026 - v3.5.80

- Setup of an interface to import collaborators from Lucca.
  - The comparison shows the collaborator's <P code="person:picture" />.
  - A photo presence mismatch appears in the updates.

- Floor plan · Workplace texts and tooltips
  - **Workplace texts** now have two tabs: **Plan** (on-map labels) and **Tooltip** (content on **hover**), mirroring space texts.
  - Enable and order **workplace** and **person** properties in the **workplace tooltip**; with several people on a desk, **one block per person**.
  - For **person state** (<P code="person:personState" />), three independent list options (like space **name** and **merged name**) show the **label**, the **person state code**, or the **full label** (`label (code)`) — on **workplace plan texts** and in the **workplace tooltip**.
  - Codes come from your organisation’s reference data; **person state** is not the **security profile (H&S / SST)**.
  - With the default configuration unchanged, hover and labels behave as today.
  - Step-by-step guide: [Workplace plan texts and tooltips](/entities/user-guide/floor-plan/workplace-plan-texts-and-tooltips).

