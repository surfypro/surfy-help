---
sidebar_position: 5
sidebar_label: Textes plan et info-bulles des postes
---

# Textes plan et info-bulles des postes

Sur le plan d’un étage (<LIV code="floor:map" />), vous choisissez quelles informations de **poste** et de **personne** apparaissent dans les **textes plan postes** (libellés sur le plan) et dans l’**info-bulle poste** (contenu au **survol**). La configuration suit le même principe que les textes des espaces : onglets **Plan** et **Info-bulle**.

## Prérequis

- Accès au plan d’un <OT code="floor" /> (<LIV code="floor:map" />).
- Droits déjà requis pour ouvrir les **options du plan** et configurer les textes postes.

## Ouvrir la configuration

1. Ouvrez le plan de l’étage.
2. Ouvrez les **options du plan**, puis **textes postes**.
3. Choisissez l’onglet **Plan** (libellés sur le plan) ou **Info-bulle** (contenu au survol).
4. Dans chaque onglet, utilisez les sous-parties **poste** et **personne** pour sélectionner les propriétés.

## Activer et ordonner les propriétés

- Activez les propriétés à afficher et réordonnez-les selon la lecture souhaitée.
- Si une valeur est vide, la ligne correspondante n’apparaît pas (comme pour les info-bulles des espaces).
- Sans changement de configuration, le survol et les labels restent comme auparavant.

## Plusieurs personnes sur un poste

Lorsqu’un poste a **plusieurs** personnes affectées, l’**info-bulle poste** affiche **un bloc par personne**, avec le même catalogue de propriétés personne pour chaque bloc.

## Afficher l’état personne

L’**état personne** (<P code="person:personState" />) est le statut métier d’une <OT code="person" />. Chaque état peut avoir un **libellé** et un **code état personne** dans le référentiel de l’organisation. Les codes ne sont pas figés : ils viennent de vos données de référence.

Ce n’est **pas** le **profil de sécurité (SST)** (<P code="person:personSecurityProfile" />).

Comme pour le **nom** et le **nom fusionné** d’un espace, l’**état personne** est proposé en **trois options indépendantes** dans la liste personne :

- <P code="person:personState" /> — le **libellé** de l’état ;
- **code état personne** — le code de l’état ;
- **libellé complet** — libellé et code ensemble, sous la forme `libellé (code)`.

Ces options s’appliquent aux **textes plan postes** et à l’**info-bulle poste**. Lorsque vous les activez, le libellé, le code ou le libellé complet apparaît sur le plan et au survol du poste.

## Limites

- Ces options d’**état personne** ne s’étendent **pas** ici aux personnes affichées dans un **espace** (labels ou info-bulle des personnes dans un espace).
- Ne confondez pas **état personne** et **profil de sécurité (SST)** : ce sont deux informations distinctes.

## Voir aussi

- [Aperçu 3D d’un espace](/entities/user-guide/floor-plan/room-3d-preview)
- [Arêtes visuelles sur un type d’objet](/entities/user-guide/floor-plan/item-type-visual-edges)
- [Pathfinding](/entities/user-guide/floor-plan/pathfinding-campus)
