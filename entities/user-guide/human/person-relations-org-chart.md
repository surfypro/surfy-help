---
sidebar_position: 1
sidebar_label: Organigramme personnes (Relations)
---

# Organigramme personnes sur la fiche (Relations)

## À quoi sert cette fonctionnalité ?

Sur la fiche d’une <OT code="person" />, le panneau **Relations** permet de visualiser la **structure managériale** autour de cette personne sous forme d’**organigramme** (lecture seule) : les **supérieurs** au-dessus, la personne au centre, les **subordonnés** en dessous.

Vous pouvez aussi basculer vers le **navigateur** hiérarchie (parcours pas à pas), déjà connu.

:::tip Organigramme personnes ≠ hiérarchie des organisations
Cet organigramme relie des **personnes** via des **relations personne↔personne** hiérarchiques.  
Ce n’est **pas** l’arbre des **organisations** (Direction / Service) utilisé ailleurs dans Surfy pour structurer l’entreprise.
:::

## Comment configurer les relations hiérarchiques ?

L’organigramme n’affiche que les relations dont le **type** forme une hiérarchie managériale.

1. Ouvrez un <OT code="personToPersonType" /> (type de relation entre personnes), avec les droits d’administration habituels.
2. Réglez la propriété <P code="personToPersonType:hierarchyOrientation" /> :
   - **Aucune hiérarchie** — ce type n’entre **pas** dans l’organigramme ni dans le navigateur hiérarchie (les relations restent dans la liste plate du panneau Relations).
   - **La source est le supérieur** — dans chaque relation de ce type, la **personne source** est le supérieur, la **personne cible** le subordonné.
   - **La cible est le supérieur** — l’inverse : la **personne cible** est le supérieur.
3. Enregistrez le type, puis créez (ou vérifiez) les <OT code="personToPerson" /> entre les personnes concernées.

Sans au moins un type orienté hiérarchiquement et des relations associées, l’organigramme n’affiche que la personne ouverte (message discret) ; le bascule **Organigramme** / **Navigateur** reste disponible.

## Où l’ouvrir ?

1. Ouvrez la **fiche individuelle** d’une personne.
2. Allez dans le panneau **Relations**.
3. Choisissez **Organigramme** (mode par défaut lorsqu’il est disponible) ou **Navigateur**.

## À quoi ressemblent les sorties ?

### Organigramme (ego-centré)

- La **personne ouverte** est mise en évidence au centre de l’arbre.
- Les **supérieurs** apparaissent **au-dessus**, les **subordonnés** **en dessous**.
- Chaque carte montre en général la **photo** (avatar), le **nom**, le **titre**, ainsi que le **service** et la **direction** d’affectation lorsqu’ils sont connus.
- Un **survol** (tooltip) reprend ces informations, avec la photo, pour lire une carte sans l’ouvrir.
- Quand un manager a **plusieurs** collaborateurs directs, ceux-ci sont regroupés sous des **bandes par Direction** (ou « Non affecté » si la personne n’a pas d’organisation rattachée).
- Boutons **+** pour **afficher** ou **masquer** un niveau supérieur / inférieur (chargement progressif).
- **Pan** (glisser) et **zoom** pour naviguer dans le grand canvas ; actions pour **recentrer** sur la personne ouverte, **tout afficher**, zoomer.
- **Ouvrir la fiche** d’une autre personne depuis une carte (la personne ouverte elle-même n’a pas besoin de ce raccourci).

### Navigateur hiérarchie

Le mode **Navigateur** conserve le parcours hiérarchique **pas à pas** (monter / descendre) sans le canvas organigramme. Utile pour un chemin ciblé plutôt qu’une vue d’ensemble spatiale.

### Liste des autres relations

Les relations dont le type est en **Aucune hiérarchie** restent dans la **liste** du panneau Relations : elles ne peuplent pas l’organigramme.

## Ce que cette fonctionnalité ne fait pas

- **Pas** d’édition ni de création de relations depuis l’organigramme (lecture seule).
- **Pas** d’arbre de toute la société d’un coup : uniquement le voisinage de la personne ouverte, élargi au fur et à mesure avec **+**.
- **Pas** l’organigramme des **organisations** (Direction / Service) : les bandes Direction sur le canvas sont un **regroupement d’affichage** des collaborateurs selon leur affectation, pas un navigateur d’organisations.
- **Pas** d’export PDF / impression de l’organigramme dans cette version.

## Voir aussi

- Type de relation : propriété [Orientation hiérarchique](/entities/human/person-relations/person-to-person-type#hierarchy-orientation).
- Fiche <OT code="personToPerson" /> — relations entre personnes.
