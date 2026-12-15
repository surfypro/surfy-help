---
sidebar_position: 2
---

# Nouveautés (version alpha)

Cette page décrit les **changements visibles** déjà **déployés** sur l’**application Surfy alpha** ([app-alpha.surfy.pro](https://app-alpha.surfy.pro)), avant leur diffusion sur l’application habituelle en production.

**Pour essayer ces évolutions** : [https://app-alpha.surfy.pro](https://app-alpha.surfy.pro)

L’application utilisée au quotidien par la plupart des organisations reste sur [https://app.surfy.pro](https://app.surfy.pro)

Lors d’une mise en production, seules les **nouveautés** sont reprises dans la page [Nouveautés](./app.md) ; les sections **Bugs résolus** ne sont **pas** reportées en production (elles servent à la vérification de l’équipe de test pendant le cycle alpha). Cette page est ensuite masquée en la renommant `_app-alpha.md`.

## 15 Décembre 2026

- <LIV code="personWorkingLocation:my-planning" /> — libérer son poste (règles)
  - Un **poste partagé** n’apparaît plus dans la section de libération et ne peut pas être libéré, même s’il est aussi marqué libérable.
  - Seuls les postes des **bâtiments de référence** sont proposés ; les postes situés dans un **scénario** sont exclus.
  - Guide : [Libérer son poste de travail](/entities/user-guide/booking-system/static-desk-release-on-absence).

## 11 Décembre 2026

- <LIV code="personWorkingLocation:my-planning" /> — libérer son poste
  - En **journée entière**, une section permet de **libérer** un poste libérable pour la journée sans changer le lieu de travail déclaré. On peut rester au bureau et réserver un autre poste.
  - **Reprendre** disparaît tant qu’un collègue a réservé ce poste. Déclarer un télétravail ou une absence ne libère pas le poste.
  - Guide : [Libérer son poste de travail](/entities/user-guide/booking-system/static-desk-release-on-absence).

- Espace — taille du cylindre
  - Sur un <OT code="room" />, <P code="room:cylinderDimension" /> (ex. **30/40**) indique la taille du cylindre **extérieur / intérieur** en millimètres. Visible sur l’infocarte de l’espace ; éditable depuis la fiche complète.

- Personnes · Relations — organigramme
  - Sur la fiche d’une <OT code="person" />, le panneau **Relations** propose un **organigramme** (lecture seule) centré sur la personne : les **supérieurs** au-dessus, les **subordonnés** en dessous.
  - Basculez entre **Organigramme** et **Navigateur** hiérarchie. Élargissez l’arbre avec **+**, déplacez-vous et zoomez, **recentrez** sur la personne, et **ouvrez la fiche** d’une autre personne depuis une carte.
  - Les relations hiérarchiques affichées dépendent de l’**orientation hiérarchique** configurée sur le <OT code="personToPersonType" />.
  - Guide : [Organigramme personnes (Relations)](/entities/user-guide/human/person-relations-org-chart).

- Boutons d’étage sans place libre (Mon planning)
  - Dans <LIV code="personWorkingLocation:my-planning" />, lorsqu’un étage n’a **aucune place disponible** (poste ou parking), le bouton affiche **Aucun poste disponible** / **Aucun parking disponible**, puis **Voir les réservations au** *nom de l’étage*.
  - Le bouton ouvre toujours le **même plan de réservation** de l’étage (le titre du tiroir suit « Voir les réservations… »).

- Ordre d’affichage sur le plan de réservation
  - Sur le **plan de réservation** (postes et parking), les **meubles** (tables, sièges, etc.) respectent le **même ordre d’empilement** que sur le plan d’étage classique : un siège ne passe plus au-dessus d’une table quand ce n’est pas le cas sur le plan classique.

### Bugs résolus (vérification test alpha)

Ces points sont listés pour l’équipe de test sur [app-alpha.surfy.pro](https://app-alpha.surfy.pro).
Ils ne sont **pas** reportés dans le changelog production (`app.md`).

- **Scénarios / copie de bâtiment** : après création d’un **scénario** (ou copie d’un bâtiment), les **portes** sur le plan (Work Canvas) conservent le **même sens** (même côté de battant) que sur le bâtiment source.
