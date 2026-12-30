---
sidebar_position: 2
---

# Nouveautés (version alpha)

Cette page décrit les **changements visibles** déjà **déployés** sur l’**application Surfy alpha** ([app-alpha.surfy.pro](https://app-alpha.surfy.pro)), avant leur diffusion sur l’application habituelle en production.

**Pour essayer ces évolutions** : [https://app-alpha.surfy.pro](https://app-alpha.surfy.pro)

L’application utilisée au quotidien par la plupart des organisations reste sur [https://app.surfy.pro](https://app.surfy.pro)

Lors d’une mise en production, seules les **nouveautés** sont reprises dans la page [Nouveautés](./app.md) ; les sections **Bugs résolus** ne sont **pas** reportées en production (elles servent à la vérification de l’équipe de test pendant le cycle alpha). Cette page est ensuite masquée en la renommant `_app-alpha.md`.

## 30 Décembre 2026 - v3.5.80

- Mise en place d'une interface permettant d'importer des collaborateurs depuis Lucca.
  - Le comparatif affiche la <P code="person:picture" /> du collaborateur.
  - Un écart de présence de photo apparaît dans les mises à jour.

- Plan · Textes postes et info-bulles
  - Les **textes postes** proposent désormais deux onglets : **Plan** (libellés sur le plan) et **Info-bulle** (contenu au **survol** d’un poste), sur le même modèle que les textes des espaces.
  - Vous activez et ordonnez les propriétés de **poste** et de **personne** affichées dans l’**info-bulle poste** ; en cas de plusieurs personnes sur le poste, **un bloc par personne**.
  - Pour l’**état personne** (<P code="person:personState" />), trois options de liste indépendantes (comme le nom et le nom fusionné des espaces) permettent d’afficher le **libellé**, le **code état personne**, ou le **libellé complet** (`libellé (code)`) — sur les **textes plan postes** et dans l’**info-bulle poste**.
  - Les codes viennent du référentiel de l’organisation ; l’**état personne** n’est pas le **profil de sécurité (SST)**.
  - Sans changement de configuration, le survol et les labels restent comme aujourd’hui.
  - Guide détaillé : [Textes plan et info-bulles des postes](/entities/user-guide/floor-plan/workplace-plan-texts-and-tooltips).

