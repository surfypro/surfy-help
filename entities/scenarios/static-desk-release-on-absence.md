---
sidebar_position: 9
sidebar_label: Libérer son poste
---

# Libérer son poste

Partage d’un poste fixe pour une journée : configuration entreprise et poste, libération depuis Mon planning, réservation par un collègue, reprise bloquée tant que cette réservation existe.

## Prérequis

- Droits d’édition **entreprise** et **postes de travail** pour la configuration.
- <P code="company:enableStaticDeskReleaseOnAbsence" /> activé.
- <P code="workplace:isReleasable" /> coché sur au moins un poste à affectation fixe (non flex).
- Titulaire(s) avec affectation sur ce poste ; collègue avec droit de réservation dans le bâtiment.

## Étapes

### 1) Activer la libération (entreprise + poste)

1. Ouvrez les propriétés de l’**entreprise** et activez <P code="company:enableStaticDeskReleaseOnAbsence" />.
2. Éditez le **poste de travail** concerné et cochez <P code="workplace:isReleasable" />.

Les deux réglages sont obligatoires.

### 2) Libérer le poste (titulaire)

1. Ouvrez <LIV code="personWorkingLocation:my-planning" />.
2. Sur le jour voulu, restez en **journée entière**.
3. Dans **Libérer votre poste de travail**, choisissez **Libérer**.

Le lieu de travail déclaré ne change pas. Déclarer un télétravail, un congé ou un hors site ne libère pas le poste.

Si plusieurs personnes sont affectées au même poste, chacune doit le libérer pour que les collègues puissent le réserver.

### 3) Réserver un poste libéré (collègue)

1. Le collègue ouvre <LIV code="personWorkingLocation:my-planning" /> pour le même jour.
2. Dans le bâtiment, il choisit **Réserver un poste de travail** puis un **étage**.
3. Sur la carte, il repère les postes libérés : **teinte de vert différente** des postes flex libres (sans légende sur la carte).
4. Il réserve le poste pour la journée.

### 4) Reprendre, ou attendre l’annulation (titulaire)

1. Tant qu’aucun collègue n’a réservé, **Reprendre** retire la libération.
2. Si un collègue a réservé, **Libérer** et **Reprendre** disparaissent. La note indique qui a réservé et qu’il faut annuler cette réservation.

## Limites

- Pas de demi-journée ; pas de conversion flex permanente ; pas de relocalisation auto du collègue.
- Ne pas confondre avec la [Vue sécurité réservation](/entities/user-guide/booking-system/booking-security-day-view).

## Voir aussi

- Guide : [Libérer son poste de travail](/entities/user-guide/booking-system/static-desk-release-on-absence)
