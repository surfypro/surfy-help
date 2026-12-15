---
sidebar_position: 5
sidebar_label: Libérer son poste
---

# Libérer son poste de travail

Lorsqu’un poste fixe est **libérable**, son titulaire peut le **libérer pour la journée** depuis **Mon planning**. Les collègues peuvent alors le réserver **ce jour-là**, sans que l’affectation fixe change et sans que le poste devienne flex.

## À quoi sert cette fonctionnalité ?

- Laisser un collègue utiliser un poste fixe pour une journée, tout en restant au bureau.
- Réserver un autre poste le même jour, sans déclarer une absence.
- Conserver l’affectation : le lendemain, le poste redevient celui du titulaire, sauf s’il le libère à nouveau.

Ce n’est **pas** :

- un poste flex permanent ;
- la **Forme statique** du plan (magnétisme à la pose) ;
- la [Vue sécurité réservation](./booking-security-day-view) (autre carte, autre objectif).

Déclarer un **télétravail**, un **congé** ou un **hors site** ne libère **pas** le poste.

## Prérequis (administration)

**Les deux conditions** suivantes doivent être remplies. Si l’une manque, la section n’apparaît pas.

### 1) Option entreprise

Activez <P code="company:enableStaticDeskReleaseOnAbsence" /> dans les propriétés de l’entreprise.

Voir aussi la fiche [Entreprise](/entities/admin/company#enable-static-desk-release-on-absence).

### 2) Poste libérable

Sur chaque poste concerné, cochez <P code="workplace:isReleasable" /> lors de l’édition du poste.

Voir aussi la fiche [Poste de travail](/entities/things/workplace#is-releasable).

## Pour le ou les titulaire(s) — libérer son poste

1. Ouvrez <LIV code="personWorkingLocation:my-planning" />.
2. Pour le jour concerné, restez en **journée entière** (pas une demi-journée).
3. Au-dessus du lieu de travail, la section **Libérer votre poste de travail** (ou **Libérer vos postes de travail**) liste chaque poste libérable : son nom, puis l’espace, l’étage et le bâtiment.
4. Choisissez **Libérer** sur le poste à ouvrir pour la journée.

Le **lieu de travail déclaré** ne change pas. On peut rester au bureau et réserver un autre poste le même jour. Libérer un poste ne libère pas les autres.

Un poste sans nom s’affiche **Poste de travail sans nom**.

## Reprendre son poste

Le jour même, **Reprendre** retire la libération : le poste n’est plus proposé à la réservation.

Si un collègue a déjà réservé ce poste, **Libérer** et **Reprendre** disparaissent. Une note indique qui a réservé et qu’il faut d’abord annuler cette réservation. Changer le lieu de travail déclaré reste possible.

## Pour le collègue — réserver un poste libéré

1. Ouvrez <LIV code="personWorkingLocation:my-planning" /> pour le jour où vous souhaitez venir au bureau.
2. Dans le bâtiment où vous avez le droit de réserver, choisissez **Réserver un poste de travail** puis l’**étage** souhaité.
3. Sur la **carte de réservation du bâtiment**, les postes libérés s’affichent dans une **teinte de vert différente** des postes flex libres. Il n’y a **pas de légende** sur la carte.
4. Cliquez sur le poste libéré et confirmez la réservation.

Vous devez disposer du droit de réservation dans le bâtiment concerné.

## Limites (version actuelle)

- **Journée entière uniquement** : pas de libération sur une demi-journée.
- **Pas de relocalisation automatique** du collègue qui a réservé si le titulaire reprend le poste plus tard.
- **Poste flex** : si un poste est à la fois flex et libérable, le comportement flex prime.
- **Poste partagé** : un poste coché <P code="workplace:isShared" /> n’apparaît **pas** dans la section de libération et ne peut pas être libéré, même s’il est aussi libérable.
- **Bâtiment de référence uniquement** : seuls les postes des **bâtiments de référence** peuvent être libérés. Les postes situés dans un **scénario** (copie de bâtiment) ne sont pas proposés.
- **Poste sans affectation** : déjà libre en permanence — hors périmètre de cette fonctionnalité.
- L’affectation fixe **n’est pas supprimée** : seule la réservation du jour est ouverte aux collègues.

## Voir aussi

- [Confirmation des réservations de poste de travail](./workplace-booking-confirmation-window) — autre règle sur Mon planning (fenêtre de confirmation).
- Fiches propriétés : [Entreprise](/entities/admin/company#enable-static-desk-release-on-absence) · [Poste de travail](/entities/things/workplace#is-releasable).
