---
sidebar_position: 1
---

# Nouveautés

## 17 Décembre 2026 - v3.5.78

- <LIV code="personWorkingLocation:my-planning" /> — libérer son poste
  - En **journée entière**, une section permet de **libérer** un poste libérable pour la journée sans changer le lieu de travail déclaré. On peut rester au bureau et réserver un autre poste.
  - **Reprendre** disparaît tant qu’un collègue a réservé ce poste. Déclarer un télétravail ou une absence ne libère pas le poste.
  - Un **poste partagé** n’apparaît plus dans la section de libération et ne peut pas être libéré, même s’il est aussi marqué libérable.
  - Seuls les postes des **bâtiments de référence** sont proposés ; les postes situés dans un **scénario** sont exclus.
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

- <LIV code="personWorkingLocation:guest-planning" />
  - Si la **date de début** de l’invité est postérieure à aujourd’hui, les jours proposés commencent à cette date et s’arrêtent à la **date de fin**, au lieu de commencer aujourd’hui.

- Légendes personnalisées (export plan)
  - Pour une famille de la légende, la propriété **Nom** liste chaque élément présent sur l’étage avec son **nom** et sa **couleur**, sans indicateur chiffré.

- Copie de bâtiment et scénario
  - Lors de la **copie** d’un bâtiment, vous pouvez inclure les **connecteurs** et les **affectations de personnes au bâtiment**.
  - À la **création d’un scénario**, une option permet de **dupliquer les connecteurs**.

- Import d’un fichier RH
  - Mise à jour des personnes (identifiant, nom, e-mail, date d’arrivée), de leur responsable et des centres de coût à partir d’un fichier Excel. Les responsables absents du fichier sont signalés sans bloquer l’import.

## 18 Novembre 2026 - v3.5.75

- <LSV code="building:dashboard" />
  - Onglet **Groupes de typologie** : sur **Types de surface par service**, **Répartition des types de surface par service** et **Ratio m²/PdT par service**, **barrer un service** via l’en-tête de colonne **Service** ou par **clic graphique** sur le **libellé Service** sous le graphique (option toolbar du tableau, activée par défaut ; désactivable). Réaffichage via l’en-tête de colonne. **Filtre rapport session** — non mémorisé.
  - Vous pouvez toujours **barrer une série** (ligne) via la légende ou le tableau de données du rapport.
  - Guide détaillé : [Dashboard bâtiment — rapports Groupes de typologie](/entities/user-guide/spaces/building-dashboard-room-type-group-reports).

- Commentaire de dimension — note à la réservation
  - Sur une <OT code="dimension" />, le champ <P code="dimension:comment" /> permet d’afficher une **note informative** sous le bouton de réservation de poste (Mon planning, réservation pour une autre personne, planning des invités).
  - Vider le commentaire retire la note.
  - Guide : [Commentaire de dimension — note à la réservation](/entities/user-guide/booking-system/dimension-comment-booking-note).

- Affectation d’une <OT code="dimension" /> à une <OT code="person" />
  - Depuis la fiche personne, la fenêtre pour choisir un calque d’affectation à associer n’affichait auparavant que son **nom** : des calques homonymes (même nom, types ou bâtiments différents) étaient difficiles à distinguer.
  - Chaque ligne indique désormais le **nom du calque**, le **type de calque**, et lorsque ce type est lié à un ou plusieurs bâtiments, le **nom du bâtiment** — par exemple **Quartier Est < Quartiers < Tour Nord**.
  - Les listes et sélecteurs qui affichent un calque d’affectation utilisent la même présentation.

- Synchronisation scénario → bâtiment de référence
  - Nouvelle vue <LSV code="building:scenarioSync" /> : depuis le **bâtiment de référence**, choisissez un **scénario** lié pour lister les **écarts** (créations, suppressions, modifications, géométrie différente) sur les espaces, postes et objets.
  - Reportez ensuite les valeurs du scénario vers la référence **étape par étape** : pour les espaces correspondants, <P code="room:roomType" />, <P code="room:costCenter" /> puis <P code="room:organization" /> ; pour les postes et objets, d’abord la **position / orientation**, puis les **propriétés** (ex. type).
  - Chaque étape s’applique à **tous** les éléments concernés d’un coup. Les créations et suppressions restent visibles dans l’inventaire ; la **forme des espaces** est listée mais **non** reportée dans cette version.

- Aide des groupes de typologie (filtre carte)
  - Sur le filtre carte **Groupes de typologie**, l’aide (`?`) d’un groupe affiche un **tableau** (typologie, surface m², part %, postes) et un **camembert** de répartition des surfaces sur le périmètre courant (bâtiment ou étage).

- Vue plan **Groupes de typologies**
  - Nouveau mode d’affichage du plan d’étage pour voir les espaces selon leur **groupe de typologie**.

- Qualité des données
  - Nouvelle vue <LIV code="room:dq-room-floor-points-consistency" /> : espaces dont l’étage ne correspond pas à celui de leurs points, avec une action pour réaffecter l’étage des points.
  - Sur <LIV code="person:dq-only-associated-to-building" /> (personnes liées à un bâtiment sans autre affectation), vous pouvez **filtrer la liste par un ou plusieurs bâtiments**.

- Rapports bâtiment
  - Nouveau rapport **Objets exceptionnels** : types d’objet présents en **1 à 4** exemplaires sur les bâtiments sélectionnés, avec localisations et photo du type.
  - Le rapport d’**inventaire** inclut désormais les **noms d’affichage** des espaces.

- Sélecteur de propriétés
  - Lors du choix des colonnes d’un tableau, vous pouvez **filtrer les propriétés par nom**.

- Légendes personnalisées (export plan)
  - Une légende d’export peut commencer par un **bloc totaux étage**, puis un **bloc filtres** : choisissez une **famille** (organisations, typologies, groupes de typologie, centres de coût, ou dimension / quartier) et les **propriétés** à afficher (ex. nombre de postes, surface).
  - Pour la famille choisie, la légende liste **automatiquement** les éléments **présents sur l’étage** (sans les cocher un par un).
  - Vous pouvez ajouter des **séparateurs** et **réordonner** librement les éléments de la légende.
  - Cours : [Exporter un plan avec légende](/docs/courses/views/planexport).

- <LSV code="building:building-pathfinding" />
  - Depuis la fiche d’un <OT code="building" />, choisissez une **origine** et une **destination** (espaces du bâtiment), puis suivez le **chemin en 3D** sur la carte du bâtiment.
  - Disponible lorsque <P code="company:enablePathfinding" /> est activé pour l’entreprise.
  - **Admin** : vous pouvez **actualiser la navigation** du bâtiment pour prendre en compte les **connecteurs d’espaces** entre étages ; Surfy reste utilisable pendant le calcul.
  - **Mode connecteurs** (désactivé par défaut) met en évidence les espaces et liaisons liés aux connecteurs, avec des **traits verticaux** entre étages. Les couleurs suivent le type de connecteur (<OT code="roomConnectorType" /> et <OT code="segmentConnectorType" />) ; sans couleur définie → **gris**. Édition via les fiches types.
  - **Mode édition** : rattachez un **connecteur d’espaces** en cliquant sur un espace (tiroir dédié). Le connecteur n’est plus édité depuis la carte d’espace du plan 2D.
  - En mode étage courant (hors Mode édition), un clic sur un espace **centre la vue** sur cet espace.
  - Guide : [Pathfinding — navigation dans un bâtiment](/entities/user-guide/floor-plan/pathfinding-campus).

- <LIV code="building:3d-maplibre" />
  - Explorez d’abord les **volumes** des bâtiments (**Mode structure**), avec la **liste des noms** à gauche.
  - Un clic (ou un zoom sur un bâtiment) passe en **Mode bâtiment** : détail 3D **lecture seule**, avec les **mêmes contrôles d’étage** que sur la vue Pathfinding (sans créer d’itinéraire).
  - Un seul bâtiment à la fois en Mode bâtiment ; un **dézoom** suffit pour revenir au Mode structure.
  - Le premier passage en **Mode bâtiment** affiche un **indicateur de chargement** sur le pin / nom du bâtiment, avec un **détail des étapes** dans le chargement global lorsque le détail n’est pas encore prêt.
  - En **s’approchant** d’un bâtiment, le détail peut commencer à se préparer **avant** le clic.
  - Guide : [Carte 3D MapLibre](/entities/user-guide/floor-plan/carte-3d-maplibre).

- Aperçu 3D d'un espace depuis le plan
  - Sur le plan d'un étage (<LIV code="floor:map" />), sélectionnez un <OT code="room" /> : en bas de sa carte, l'icône **Aperçu 3D de l'espace** ouvre un panneau à droite.
  - Vous voyez **cet espace seul** en 3D (forme + postes et objets à l'intérieur), **sans** les espaces voisins. Faites tourner la vue à la souris. **Lecture seule** : rien n'est modifié sur le plan.
  - Guide : [Aperçu 3D d'un espace](/entities/user-guide/floor-plan/room-3d-preview).
  <CloudinaryAsset publicId="help/changelog/v3.5.55/room-3d-preview-fr" kind="video" asGif width={640} gifFps={8} alt="Aperçu 3D d'un espace depuis le plan : icône bas de carte, panneau à droite, espace seul" />

- Stocker les nouvelles images sur Azure (France)
  - Nouvelle option entreprise <P code="company:storeNewImagesOnAzureBlobStorage" /> (fiche Entreprise). Si elle est activée, les **nouveaux** dépôts d’images produit sont hébergés en **France**. L’affichage (tailles / aperçus) reste comme aujourd’hui. Les images déjà en ligne **ne sont pas** migrées.
  - Ne pas confondre avec l’option <P code="company:proxyImages" />. Les formats acceptés à l’ajout d’une image restent **inchangés** par parcours.
  - Guide : [Stocker les nouvelles images sur Azure (France)](/entities/user-guide/company-store-new-images-on-azure-france).

- Confirmation des réservations (poste et parking)
  - La plage <P code="company:workplaceBookingConfirmationRange" /> s’applique désormais aux réservations de **poste** et de **parking** du jour (créneaux journée ou matin).
  - Une réservation créée **le jour même** (poste ou parking) est **confirmée automatiquement** : aucun bouton n’apparaît pour cette réservation.
  - Dans <LIV code="personWorkingLocation:my-planning" />, vous pouvez confirmer le **poste**, la **place de parking**, ou les **deux en un clic** lorsqu’ils restent à confirmer pour le même créneau.
  - Les e-mails de rappel et d’annulation regroupent poste et parking dans **un seul message** lorsqu’ils concernent la même personne le même jour.
  - Guide : [Confirmation des réservations de poste et de parking](/entities/user-guide/booking-system/workplace-booking-confirmation-window).

## 16 Septembre 2026 - v3.5.54

- <LIV code="personWorkingLocation:booking-maps" />
  - Les **places de parking** apparaissent sur le **même étage** que les postes de travail lorsqu’elles sont configurées pour cet étage (également dans le panneau jour de <LIV code="personWorkingLocation:booking-security-day" /> et les tiroirs de <LIV code="personWorkingLocation:my-planning" />).
  - Un **étage avec parking seulement** (sans postes) affiche la couche parking, sans couche postes vide.
  - La **recherche** de personnes prend en compte les réservations de **postes et de parking**.
  - Survol d’une place : **nom de l’espace**, **occupant** si réservé, et **créneau** ; les couleurs distinguent libre / réservé / réservé par vous.
  - L’**icône du type parking** reste visible même lorsque la place a un nom affiché.
  - Depuis <LIV code="personWorkingLocation:my-planning" />, vous pouvez réserver un **poste** ou une **place parking** sur le même plan d’étage selon la configuration.

- <LIV code="personWorkingLocation:booking-security-day" />
  - Nouvelle vue pour voir où les personnes **avec** un profil de sécurité ont réservé (si la vue est attribuée à votre rôle).
  - **Mode planning** : horizon sur plusieurs jours ouvrés, puis détail par étage ou quartier, profil, et cartes personnes.
  - **Mode jour** : date et filtres ; **plan coloré** selon le profil des réservants lorsque **exactement un** étage est sélectionné.
  - Une **carte personne** par bâtiment ; plusieurs emplacements du même bâtiment dans la même carte.
  - Guide : [Vue sécurité réservation](/entities/user-guide/booking-system/booking-security-day-view). Scénario guidé : [Du planning au jour](/entities/scenarios/booking-security-day-view).
  <CloudinaryAsset publicId="help/changelog/v3.5.25/booking-security-day-view-fr" kind="video" asGif width={640} gifFps={8} alt="Vue sécurité réservation : du planning au jour avec plan coloré" />

- **Planning et réservations — libération de poste par absence**
  - Option entreprise <P code="company:enableStaticDeskReleaseOnAbsence" /> (désactivée par défaut) et case <P code="workplace:isReleasable" /> sur chaque poste concerné : lorsque **toutes** les personnes affectées déclarent en **journée entière** un congé, hors site ou télétravail, le poste devient **réservable pour la journée** (**poste libéré par absence**) sur la carte de <LIV code="personWorkingLocation:booking-maps" />. L'affectation fixe n'est pas modifiée ; le poste n'est **pas** passé en flex permanent.
  - Sur la carte, **teinte de vert distincte** des postes flex libres pour les postes libérés par absence (**sans légende**).
  - Tant qu'un collègue a réservé le poste ce jour-là, le titulaire **ne peut pas retirer** sa déclaration d'absence ni déclarer un retour au bureau.
  - Guide : [Libération de poste par absence](/entities/user-guide/booking-system/static-desk-release-on-absence). Scénario guidé : [Libération de poste par absence](/entities/scenarios/static-desk-release-on-absence).
  <CloudinaryAsset publicId="help/changelog/v3.5.33/static-desk-release-on-absence-fr" kind="video" asGif width={640} gifFps={8} alt="Libération de poste par absence : configuration, absence, réservation et blocage" />

- <LIV code="floor:map" />
  - Rotation groupée de **postes et/ou objets** sélectionnés (et non plus les postes seuls), en conservant leur disposition relative. Scénario : [Rotation groupée sur le plan](/entities/scenarios/workplace-group-rotation).
  <CloudinaryAsset publicId="help/changelog/v3.5.23/mixed-group-rotation-fr" kind="video" asGif width={640} gifFps={8} alt="Rotation groupée de postes et d’objets en mode édition du plan" />
  - Accordion **« Répartition des surfaces sélectionnées (m²) »** également dans les filtres **Organisations**, **Typologies**, **Groupes de typologie** et **Centres de coût — onglet Espaces** (comme pour les calques d’analyse) ; pas sur les onglets **Postes** / **Personnes** des centres de coût.
  <CloudinaryAsset publicId="help/changelog/v3.5.46/map-filter-analytics-org-typo-cc-fr" kind="video" asGif width={424} gifFps={8} alt="Répartition des surfaces sélectionnées dans les filtres Organisations du plan" />
  - Modification multiple d’espaces : le panneau inclut désormais aussi la <P code="room:roomType" />. Scénario : [Modification multiple d’espaces](/entities/scenarios/rooms-bulk-edit).

- <LSV code="itemType:shape-editor" />
  - Basculez entre **« Points de forme »** et **« Arêtes visuelles »** (un seul calque actif ; par défaut : Points de forme).
  - Les **Arêtes visuelles** s’affichent sur le plan mais **ne participent pas** à la surface au sol ni aux collisions / emprise (tracées en **tirets courts**).
  - Liaison à un Point de forme uniquement lorsque les cercles se **superposent largement** et que le point **change de couleur au survol**.
  - Un sommet d’arête visuelle lié **n’est pas déplaçable** ; pour le détacher, **supprimez l’arête**.
  - **Déplacer le plan** dans cet éditeur (et dans <LSV code="workplaceType:editor" />) : glisser le fond de plan ; sans fond, le canevas se déplace quand même.
  - Guide : [Arêtes visuelles (type d’objet)](/entities/user-guide/floor-plan/item-type-visual-edges). Scénario : [Créer des arêtes visuelles](/entities/scenarios/item-type-create-visual-edges).

- <LSV code="building:dashboard" />
  - Tableau **ratio par service** : colonnes **Service**, **nombre de postes (PdT)** et **m²/PdT**, avec aide au survol des en-têtes.
  - Sur les tableaux de données des rapports : bascules **chiffres précis**, **afficher / masquer les m²**, et **recalculer les pourcentages** selon les séries encore visibles.
  - Clic dans la **légende** du graphique pour masquer ou réafficher une série ; le tableau suit la même sélection.
  - Certains rapports trient les libellés de catégories **par ordre alphabétique**.

- **Surfy SDK (intégrateurs)**
  - Embarquez un plan d’étage **2D** ou un bâtiment **3D** en lecture seule (couleurs, zoom, sélection) dans votre application.
  - Trois façons d’intégrer : **Web Component**, **API JavaScript** (`SurfySdk.mountFloor2d` / `mountBuilding3d`), et **Surfy React Web** (hooks).
  - API **données** client (bâtiments / étages / espaces) dans le même livrable, avec authentification JWT machine via votre backend (pas de secret dans le navigateur).
  - Guide : [Surfy SDK](/entities/sdk/).

## 20 Août 2026 - v3.5.32

- **Plan**
  - **Mode vue :** glisser sur une forme — même déjà sélectionnée — **déplace le plan** ; un **clic** (sans glisser) **sélectionne** la forme.
  - **Mode édition :** glisser un poste ou un objet sélectionné **déplace la forme** ; avec **Déplacer l’espace** actif, glisser une pièce **déplace l’espace**.
  - **Zoom du plan :** pendant un glisser (forme ou déplacement du plan), ou juste avant de reprendre le glisser, un changement d’échelle (molette, pinch, boutons zoom / fit) **garde la forme / le plan sous le pointeur** — le déplacement ne part plus ailleurs.
  - Sur les options du plan (boutons d’icône), un **appui long** ouvre l’aide du scénario associé (ex. focus pièce et voisins), avec le même contenu que le scénario guidé.
  - Après une **modification multiple d’espaces** qui change les dimensions, un message confirme la mise à jour.
  - Nouvelle option pour **ne voir que la pièce sélectionnée et ses voisines** (profondeur 1, 2 ou 3) afin de se concentrer sur une zone du plan. Scénario guidé : [Focus pièce et voisins](/entities/scenarios/focus-room-neighbors).
  <CloudinaryAsset publicId="help/changelog/v3.5.21/focus-room-neighbors-fr" kind="video" asGif width={640} gifFps={8} alt="Focus sur une pièce et ses voisines sur le plan" />
  - Vision **Organisations (niveau supérieur)** : le **service** des personnes affectées aux postes s’affiche sur le plan.
  - **Mode édition** : lorsque plusieurs postes de travail sont sélectionnés, une poignée de rotation sur le cadre de sélection permet de les orienter **ensemble**, en conservant leur disposition relative. Scénario guidé : [Rotation groupée des postes](/entities/scenarios/workplace-group-rotation).
  <CloudinaryAsset publicId="help/changelog/v3.5.15/workplace-group-rotation-fr" kind="video" asGif width={640} gifFps={8} alt="Rotation groupée de postes de travail en mode édition du plan" />

- **Plan — espaces**
  - En **mode édition**, lorsque **au moins deux espaces** sont sélectionnés, une action sur le cadre de sélection ouvre un panneau pour modifier en lot l'<P code="room:organization" />, le <P code="room:costCenter" />, le <P code="room:distributionCostType" />, le <P code="room:roomConnector" /> et les dimensions. Scénario guidé : [Modification multiple d’espaces](/entities/scenarios/rooms-bulk-edit).
  <CloudinaryAsset publicId="help/changelog/v3.5.15/rooms-bulk-edit-fr" kind="video" asGif width={640} gifFps={8} alt="Modification multiple d'espaces sur le plan en mode édition" />

- <OT code="itemType" />
  - Vous pouvez ajouter un **badge** (<P code="itemType:iconBadge" />) à droite **dans** le carré d’icône : texte court, couleur de fond et couleur du texte, pour distinguer des variantes qui partagent le même pictogramme. Scénario guidé : [Badge sur une icône de type d'objet](/entities/scenarios/item-type-icon-badge-create).
  <CloudinaryAsset publicId="help/changelog/v3.5.23/item-type-icon-badge-create-fr" kind="video" asGif width={640} gifFps={8} alt="Création d'un type d'objet avec badge sur l'icône" />

- <LIV code="roomPoint:dq-not-used" />
  - Lors du clonage d’un bâtiment, les points non utilisés sont supprimés automatiquement pour poursuivre la création du scénario.
  - Si des anomalies persistent, le clonage reste bloqué afin de corriger manuellement le rapport de qualité des données.

- <OT code="building" />
  - Nouvelle vue <LSV code="building:building-dxf-importer" /> pour **créer les étages** d’un bâtiment et **importer un plan DXF** (avec son image PNG) pour chaque étage.
  - L’import produit directement la **topologie des espaces** sur l’étage concerné.
  - Possibilité de **réutiliser l’image de fond** déjà enregistrée sur l’étage au lieu de déposer un nouveau PNG.
  - Option pour **créer une échelle de plan dédiée** à chaque étage lors de l’import.
  - **Détection automatique de la barre d’échelle** sur l’image PNG : l’échelle peut être calculée et enregistrée sur l’étage.
  - Messages d’erreur détaillés lorsque le cadre du plan DXF ne correspond pas au PNG ou lorsque le calque de polygones attendu est introuvable.

- <OT code="workplaceType" />
  - Dans la vue d’édition des formes (<LSV code="workplaceType:editor" />), vous pouvez définir et enregistrer la position d’affichage du libellé par défaut (<P code="workplaceType:textAnchor" />) grâce à l’option d’ancrage (raccourci **A**).
  - Lors de l’ajout d’un poste de travail sur le plan, le libellé reprend cette position définie sur le type. Scénario guidé : [Ancrage du texte (type de poste)](/entities/scenarios/workplace-type-text-anchor).
  <CloudinaryAsset publicId="help/changelog/v3.5.15/workplace-type-text-anchor-fr" kind="video" asGif width={640} gifFps={8} alt="Déplacer le point d'ancrage du texte sur un type de poste" />

## 30 Juin 2026 - v3.5.5

- <OT code="userRegistrationTenantRule" />
  - Association automatique d’un utilisateur à un tenant lorsque son jeton de connexion contient un claim personnalisé correspondant au code défini sur l’entreprise.
  - <P code="userRegistrationTenantRule:jwtTokenTenantMappingPropertyName" /> : nom du claim à lire dans le jeton.
  - <P code="company:jwtClaimCode" /> : valeur attendue dans ce claim.
  - Le mode existant via `Surfy.Tenant.{NomExactDuTenant}` dans les rôles du jeton reste disponible si le claim personnalisé n’est pas renseigné.
  - Guide : [Associer un utilisateur à un tenant via un claim JWT personnalisé](/entities/user-guide/security-model/tenant-association-via-jwt-claim).

- Connexion
  - Après authentification, la redirection peut cibler une URL précise transmise dans le lien (par exemple depuis un **QR code d’affectation de poste**).
  - Message de recherche sur l’écran de sélection de plateforme reformulé (« Aucune plateforme trouvée »).
  - Prise en charge d’une connexion **OpenID via ADFS** pour l’authentification (lorsqu’elle est configurée sur la plateforme).
  - Lors de la première connexion, la **photo de profil** peut être importée automatiquement depuis le jeton de connexion lorsque le fournisseur d’identité la fournit.

- <OT code="company" />
  - Nouvelle propriété <P code="company:prettyName" /> : **nom d’affichage** de l’entreprise, en complément de l’identifiant technique.
  - Visible sur les cartes de sélection de tenant, dans la barre de recherche (filtre sur le nom d’affichage) et dans le menu de changement de tenant.
  - Les listes de plateformes sont triées par nom d’affichage.

- <OT code="building" />
  - <P code="building:regulatoryCapacity" /> est recalculée automatiquement à partir des étages du bâtiment et affichée sur la **carte d’accueil** du bâtiment.

- Planning et réservations
  - Réservation de **parking** (Mon planning) : bouton par **étage** du bâtiment avec le nombre de places disponibles ; info-bulle détaillant les réservations en cours et la disponibilité par type de place.
  - Réservation de **poste de travail** : bouton **Libérer cette réservation** sur les postes déjà réservés dans le planning.
  - Confirmation des réservations du jour : seules les réservations **créées avant la fin** de la plage <P code="company:workplaceBookingConfirmationRange" /> peuvent recevoir un rappel ou être annulées automatiquement ; une réservation prise après cette heure (ex. sur un poste libéré en cours de journée) n’est plus concernée par ce processus.
  - <P code="company:workplaceBookingAgendaSyncEnabled" /> : à chaque réservation de **poste** ou de **parking**, une invitation est envoyée dans le calendrier du collaborateur (Outlook, Gmail, etc.) et retirée en cas d’annulation.
  - Réservation de **salles de réunion** : messages d’erreur plus explicites lors d’un échec de création de rendez-vous via le calendrier Microsoft.

- <OT code="personToRoomBooking" /> et <OT code="personToWorkplaceBooking" />
  - Fil d’Ariane et libellés plus explicites lors de la consultation d’une réservation (personne, salle ou poste concerné).

- <LIV code="person:dq-no-affectations" />
  - Case à cocher **Exclure les bâtiments scénarios** pour retirer ces bâtiments du tableau des personnes sans affectation.

- **Plan**
  - Image de fond affichée plus nettement en mode consultation.
  - **Échelle du plan** : couleurs des segments clarifiées pendant le tracé.
  - **Fusionner les sommets** : option pour réutiliser le même sommet entre espaces adjacents.
  - **Affectation d’une personne** sur un espace ou un poste : fonctionne même si la personne n’est pas encore chargée sur le plan.
  - **Liste des étages** (bandeau à droite du plan) : affichage en colonne.
  - Ouverture du plan depuis un **lien avec sélection** (poste, espace, etc.) : mise en surbrillance plus fiable.
  - Suppression d’un **espace** : les points de segment devenus orphelins sont retirés du plan et de la base.

- **Vue 3D du bâtiment**
  - Affichage des postes de travail et des objets plus fiable lors des changements de vision.
  - Les espaces sont colorés selon la **vision du plan** active (typologies, quartiers, refacturation, etc.).
  - Vision **Cloisons** : les types d’objets ne restent plus sélectionnés par erreur après un changement de vision.

- **Import Excel**
  - Gabarits téléchargeables et liste des colonnes à copier : en-têtes alignés avec l’importeur (apostrophes retirées des libellés français).

- <OT code="building" />
  - Rapport **Espaces** : export enrichi avec les identifiants des espaces, étages, bâtiments, centres de coût, organisations, types de coûts de distribution et types d’espaces.

- **Opérations du tenant**
  - Import de **personnes et d’organisations** depuis un fichier RH au format CSV (lorsque l’opération est activée sur le tenant).
  - Les lignes du fichier RH peuvent être filtrées selon le **lieu de travail autorisé** configuré pour l’import.

- **Interface générale**
  - **Listes d’entités** : message explicite lorsque la pagination dépasse le nombre d’éléments disponibles.

## 31 Mai 2026 - v3.4.207

- Confirmation des réservations de postes
  - La plage <P code="company:workplaceBookingConfirmationRange" /> doit inclure un **fuseau horaire IANA** (ex. `06:00-10:30@Europe/Paris`) pour que les rappels et annulations automatiques s’appliquent à la bonne heure locale.
  - Dans **Mon planning**, la plage affichée pour confirmer une réservation du jour inclut ce fuseau horaire.

- <OT code="itemType" />
  - Nouveau rapport <LIV code="itemType:dq-family-tenant-consistency" /> pour repérer les types d’objet rattachés à une famille incohérente, avec une action de correction en masse vers la famille **Non classé** du tenant concerné.

## 27 Mai 2026 - v3.4.202

- Réservations de postes non confirmées
  - Un premier e-mail d’avertissement est envoyé avant annulation de la réservation, puis la réservation est annulée automatiquement si elle n’est toujours pas confirmée.
  - Les e-mails liés à ce processus intègrent un lien direct vers le planning personnel, avec une URL corrigée.
  - Sur la réservation au poste, <P code="personToWorkplaceBooking:emailConfirmationWarningNotificationSentAt" /> indique si l’e-mail de rappel avant annulation a déjà été envoyé.
  - Documentation avancée : [Confirmation des réservations et plages horaires](/entities/user-guide/booking-system/workplace-booking-confirmation-window).

- E-mails de la plateforme
  - Les e-mails envoyés par Surfy peuvent intégrer un branding enrichi (logo et paramètres d’expéditeur).

- Réservation de parking
  - Nouveau type de place **moto** disponible dans les types de places de parking.

- Plans de réservation (poste de travail et parking)
  - Sur les plans ouverts depuis le planning pour réserver un poste ou choisir un quartier, les espaces affichent le **nom d’affichage** de l’espace (et non plus le nom fusionné), ainsi que les personnes des calques d’affectation concernés.
  - Lors de l’ouverture d’un plan depuis le planning, l’affichage se centre automatiquement sur la zone concernée (quartier, poste ou place de parking).
  - Sur le plan de réservation de parking, les icônes de type d’espace sont affichées et le zoom se place sur la place déjà réservée ou sur les places disponibles.

## 24 Mai 2026 - v3.4.199

- <OT code="companyWorkingLocation" />
  - Nouvelle propriété <P code="companyWorkingLocation:label" /> permettant de définir un **libellé personnalisé** pour chaque emplacement de travail de l’entreprise (au bureau, en télétravail, etc.).
  - Ce libellé remplace le libellé par défaut dans le **planning**, les **réservations** et la **recherche globale** des personnes.
  - Dans le planning, chaque choix d’emplacement de travail (bureau, télétravail, etc.) affiche une **info-bulle** rappelant ce que ce choix implique pour la réservation de poste et de parking sur site.

- Plan
  - Lors de l’affectation ou du retrait d’une personne sur un **espace** ou un **poste de travail**, les affectations et les indicateurs de l’espace concerné (occupation, comptages) se mettent à jour immédiatement sur le plan.

- <OT code="building" />
  - La propriété <P code="building:surface" /> est renommée **Surface déclarée**, avec une description précisant qu’il s’agit d’une valeur saisie manuellement, distincte de la surface qualifiée calculée à partir des espaces modélisés.

- Réservation de parking (planning)
  - Le panneau dépliable « Réserver un parking » n’apparaît que lorsqu’aucune place de parking n’est déjà réservée pour le créneau, ni dans le bâtiment courant ni dans un autre bâtiment.
  - Si une réservation de parking existe déjà dans un autre bâtiment pour le même créneau, un message l’indique et les options de nouvelle réservation dans le bâtiment courant ne sont pas proposées.
  - Lorsqu’une réservation existe déjà dans le bâtiment, les places réservées s’affichent directement, sans panneau dépliable.

## 21 Mai 2026 - v3.4.199

- <OT code="building" />
  - Nouvelle propriété <P code="building:code" /> sur la fiche bâtiment.
  - La <P code="building:surface" /> est également visible sur la carte du bâtiment lorsqu’elle est renseignée.

- <OT code="person" />
  - Nouvelle propriété <P code="person:mainLocation" /> (établissement de référence) sur la fiche personne.

- Import des personnes, organisations et centres de coût depuis Workday
  - L’import renseigne désormais <P code="person:mainLocation" /> à partir de la location Workday de la personne.
  - Lors de l’étape d’affectations aux bâtiments, les options <P code="personToBuilding:allowWorkplaceBookingInTheBuilding" /> et <P code="personToBuilding:allowParkingBookingInTheBuilding" /> sont définies en fonction du <P code="building:code" /> du bâtiment concerné.
  - L’étape d’affectation au véhicule thermique générique est bloquée avec un message explicite si le véhicule attendu (clé externe `GENERIC-THERMIC`) n’existe pas encore dans Surfy.

- Affectation d’une personne sur le plan (dialogue de liste de contrôle)
  - Lorsque vous affectez une personne à un **espace** ou à un **poste de travail**, le dialogue qui propose de retirer ses autres affectations existantes a été enrichi pour la section **bâtiments**.
  - Chaque autre bâtiment listé affiche des pictogrammes : la personne est-elle **comptabilisée** dans le bâtiment (<P code="personToBuilding:addToPeopleCount" />), peut-elle **réserver un poste** (<P code="personToBuilding:allowWorkplaceBookingInTheBuilding" />) ou **réserver un parking** (<P code="personToBuilding:allowParkingBookingInTheBuilding" />) dans ce bâtiment.
  - Par défaut, seules les affectations aux bâtiments où la personne est encore comptabilisée restent **cochées** ; les liaisons déjà exclues du comptage ne le sont plus automatiquement.
  - Si vous confirmez le retrait d’une affectation à un bâtiment où la réservation de poste ou de parking est déjà autorisée, Surfy **ne supprime plus** la liaison : la personne n’est plus comptabilisée dans ce bâtiment, mais les options de réservation associées sont conservées.
  - Les mêmes pictogrammes sont visibles dans la **fiche personne** (panneau des affectations aux bâtiments) et dans les **résultats de la recherche globale** des personnes.

- Réservation de parking (planning)
  - Les options de réservation de parking sont regroupées dans un panneau dépliable « Réserver un parking ».

- Réservation de poste de travail sur un calque d’affectation
  - Libellés du bouton de réservation clarifiés lorsqu’un étage précis est concerné pour le créneau choisi.

- Propriétés de type couleur
  - Saisie des couleurs plus fiable lors de la modification d’une propriété couleur sur une fiche.

- <OT code="userRegistrationTenantRule" />
  - Textes d’aide affinés pour les options liées aux claims OpenID et à l’association au tenant.

## 19 Mai 2026 - v3.4.197

- Statistiques dans les filtres du plan (répartition par dimension)
  - Affichage possible sous forme de **tableau** ou de **graphique**, avec un choix explicite entre les deux.
  - Graphiques circulaire et en zone polaire plus lisibles, avec des libellés plus cohérents sur le plan.

  <CloudinaryAsset publicId="help/changelog/v3.5.15/map-filter-analytics-fr" kind="video" asGif width={424} alt="Démonstration des statistiques dans les filtres du plan" />
- <LIV code="dimension:dq-missing-color" />
  - Nouveau rapport de qualité des données listant les calques d’analyse et d’affectation sans couleur utilisable sur le plan.
  - Proposition d’une couleur pour chaque calque concerné, avec possibilité d’attribuer en masse les couleurs suggérées aux calques sélectionnés.
- Recherche globale des personnes
  - Une icône indique désormais, dans les résultats, si la personne peut réserver un poste de travail dans un bâtiment grâce à <P code="personToBuilding:allowWorkplaceBookingInTheBuilding" />.
- <OT code="person" />
  - Nouvelle propriété <P code="person:workflow" /> sur la fiche personne, utilisable pour suivre des étapes d’intégration ou de traitement selon votre paramétrage.
- Import des personnes, organisations et centres de coût depuis Workday
  - Import des **organisations** et de leur **hiérarchie** en complément des personnes et des centres de coût.
  - Avant synchronisation, affichage du **périmètre** : bâtiments reconnus, personnes incluses et locations Workday sans bâtiment Surfy correspondant.
  - Rapprochement des personnes avec les bâtiments Surfy via la **clé externe** du bâtiment et la location Workday (y compris lorsque plusieurs locations sont listées dans une même clé, séparées par des virgules).
  - Étape dédiée aux **affectations aux bâtiments** du périmètre, avec activation de la réservation de poste et de parking dans le bâtiment lorsque la liaison est créée ou corrigée.
  - Affectation automatique aux **quartiers** à partir du centre de coût Workday, lorsque les quartiers du bâtiment sont correctement configurés ; l’import signale les bâtiments pour lesquels plusieurs types de quartier sont associés et bloque l’étape tant que la configuration n’est pas corrigée.
  - Gestion affinée des **véhicules** et du champ <P code="person:workflow" /> pour enchaîner les étapes d’affectation sans repasser inutilement sur des personnes déjà traitées.
- Connexion aux services tiers (plateforme)
  - Lorsqu’un seul jeu d’identifiants est disponible pour un connecteur, il est **sélectionné automatiquement**.

## 11 Mai 2026 - v3.4.194

- <LIV code="personWorkingLocation:guest-planning" />
  - Nouvelle vue de **planning pour invités** : création et suivi d’invités, choix d’un invité puis accès au planning des postes comme pour une personne habituelle.
  - Panneaux d’invitation et de liste d’invités enrichis pour guider la saisie.
  - Guide : [Gérer les invités : rôle du « Type de personne »](/entities/user-guide/guest-planning-managing-guests)
- Mise en place de l’<OT code="personType" /> dans les données de référence et le menu : les personnes peuvent être associées à un type, visible dans les fiches et les écrans de réservation concernés.
- Pour les **rôles**, possibilité de **restreindre les scénarios** auxquels un profil a accès, avec textes d’aide mis à jour sur les bâtiments et la gestion des invités.
  - Guide de configuration : [Restreindre la visibilité des scénarios par rôle](/entities/user-guide/security-model/restrict-scenario-visibility-by-role)
- **Réservations véhicules et parkings** : évolution de la configuration (liaisons types de véhicules / types d’espaces de parking, règles associées) et de l’administration du planning véhicules pour mieux refléter les règles métier sur le terrain.
  - Guide : [Réservation de parking : vue d'ensemble](/entities/user-guide/parking-booking)
- **Import des personnes et des centres de coût depuis Workday** : parcours et synchronisation affinés pour plus de clarté et de fiabilité lors des imports répétés.
- **Parcours dans l’interface** : fil de navigation rendu plus lisible sur les écrans concernés.

## 19 Avril 2026 - v3.4.186

- Dans les options d'affichage des personnes affectées aux postes de travail sur le plan, il est désormais possible d'afficher les propriétés <P code="person:personState" />, <P code="person:email" />, <P code="person:monitorReference" />, <P code="person:computerReference" />, <P code="person:cellphone" />, <P code="person:telephone" />, <P code="person:title" />, <P code="person:badgeNumber" />, <P code="person:boxNumber" />, <P code="person:badgeRestaurant" /> et <P code="person:registrationNumber" />.
- <LIV code="company:dq-reports-overview-duplicate-company" />
  - Nouvelle vue sur l'<OT code="company" /> : elle liste les contrôles qualité à valider avant d'exporter ou de dupliquer les données d'une entreprise, avec des étapes ordonnées aux intitulés visibles et la possibilité de ne passer à l'étape suivante qu'une fois la précédente traitée.
  - Chaque rapport de qualité des données affiche le nombre d'enregistrements en anomalie et un lien pour accéder directement au rapport détaillé.
  - Une fois tous les contrôles conformes, un bouton permet de télécharger le fichier JSON de l'entreprise après recalcul automatique des données, avec des messages de progression pendant le recalcul et la génération du fichier.
- Le rapport <LIV code="roomPoint:dq-uniq-position" /> affiche désormais les espaces dans lesquels chaque point est utilisé ainsi qu'un lien permettant d'ouvrir le plan directement sur le point concerné pour faciliter la correction manuelle.
- Mise en place d'une interface permettant d'importer des personnes et des centres de coût à partir d'un rapport Workday.
- Correction d'un problème où les objets placés sur le plan ne s'affichaient pas dans certains cas lors du chargement du plan.

## 1 Avril 2026 - v3.4.179

- Mise en place d’un nouveau rapport <LIV code="company:booking-reporting" /> permettant de suivre le taux d’occupation des postes de travail réservables par bâtiment et par quartier sur une période donnée, avec un tableau récapitulatif et un tableau de détails listant les jours de saturation. Les colonnes des deux tableaux sont triables en cliquant sur leur en-tête.
- Création d’un rapport de qualité des données sur les types d’objets, permettant de vérifier l’unicité du nom de chaque type d’objet.
- Dans les tableaux de qualité des données, un avertissement s’affiche lorsque toutes les lignes visibles sont sélectionnées et que d’autres enregistrements existent au-delà de la pagination — une action lancée à ce moment s’appliquera également aux objets non visibles.
- Les images sont exportables en SVG depuis l’option d’export des images du plan.
- Le rapport <LIV code="person:dq-no-affectations" /> affiche désormais les codes et noms des centres de coût des personnes sans affectation.
- Amélioration et optimisation du calibrage des plans en 3D.
- Les centres de coûts affichent désormais le code entre parenthèses à côté du nom dans les légendes du plan.
- Mise en place d'une propriété <P code="userRegistrationTenantRule:useOpenIdTokenRoleMapping"/> permettant de configurer si les rôles OpenID doivent être utilisés pour les utilisateurs créés automatiquement depuis l'annuaire Microsoft Azure Entra ID.


<!-- - Ajout d'une option d'affichage sur les personnes affectées aux postes de travail permettant de voir la photo des personnes affectées sur le plan. -->


## 22 Février 2026 - v3.4.168

- Les objets possèdent désormais une option sur le plan afin de définir quelles propriétés afficher ou non sur le plan, comme pour les espaces ou les postes de travail. L'affichage n'est disponible que quand <P code="itemType:displayItemReferenceInMap" /> est activé.
- Mise en place d'une nouvelle vision "Inventaire" permettant de visualiser sur le plan les codes des objets par défaut.
- Ajout d'une nouvelle propriété <P code="item:comment" /> permettant d'ajouter un commentaire à un objet sur le plan avec des indications complémentaires. Ce champ est visible dans l'info-bulle de l'objet sur le plan.
- Ajout d'une option disponible dans les options du plan, pour les bâtiments en 3D, permettant de faire pivoter le bâtiment à 360 degrés afin d'en visualiser toutes les faces.

## 4 Février 2026 - v3.4.159

- Réorganisation des affectations des personnes dans la page de réservation des postes de travail, l'objectif est d'offrir une vue plus claire et plus intuitive des affectations des personnes sur plusieurs bâtiments et territoires. Les bâtiments sont désormais triés par ordre d'importance d'affectation : par exemple, une affectation à un territoire est prioritaire sur une affectation à un bâtiment simple. 
- Dans la réservation pour les tiers, il est maintenant possible d’associer directement le tiers aux bâtiments auxquels la personne qui effectue la réservation est affectée.
- La copie des postes de travail copie également la position de l’ancre du texte du nom du poste de travail copié.
- Dans les options d'affichage des postes de travail sur le plan, il est désormais possible d'afficher la photo des personnes affectées directement sur le plan.



## 28 Janvier 2026 - v3.4.155

- L'info-bulle des postes de travail affiche désormais l'email des personnes affectées au poste de travail en plus de leur organisation.

## 27 Janvier 2026 - v3.4.152

- Les utilisateurs qui n'ont pas accès à un scénario ne voient plus l'option "Inclure les scénarios dans la recherche" dans la recherche globale.
- Mise en place d'une nouvelle page permettant de réserver un poste de travail pour une autre personne via la vue <LIV code="personWorkingLocation:obo-planning" />.
- Le comportement des visions est désormais le suivant :
    - Chaque bâtiment peut posséder une vision par défaut, qui sera utilisée en priorité.
    - Si la vision est changée depuis le menu du plan, elle sera appliquée sur le bâtiment pour l'utilisateur jusqu'au rafraîchissement de la page, où la vision par défaut sera à nouveau appliquée.
    - Si aucune vision n'est définie sur le bâtiment, la première vision disponible pour l'utilisateur sera appliquée.



## 4 Janvier 2026 - v3.4.147

- La matrice des rôles regroupe désormais les types d'objets en suivant l'organisation du menu.
- Les onglets du plan peuvent désormais être configurés pour chaque rôle. Lorsqu'aucun onglet n'est disponible, la navigation du plan via les onglets est désactivée.
- Toutes les options du plan, à l’exception des options de navigation (zoom et recadrage), sont désormais configurables pour chaque rôle.


## 20 Decembre 2025 - v3.4.145

- Mise en place de quatre nouvelles entités pour la gestion des véhicules et des réservations de véhicules :
    - <OT code="vehicle"/> pour la gestion des véhicules
    - <OT code="vehicleType"/> pour la gestion des types de véhicules.
    - <OT code="vehiclePropulsionType"/> pour la gestion des types de propulsion de véhicules
    - <OT code="personToVehicle"/> pour la gestion des affectations de véhicules aux personnes
- Mise en place de deux propriétés pour la configuration des réservations :
    - <P code="personToBuilding:allowWorkplaceBookingInTheBuilding"/>
    - <P code="personToBuilding:allowParkingBookingInTheBuilding"/>
- Dans la fiche de la personne, des icônes indiquent désormais si la personne peut réserver des parkings ou des postes de travail dans le bâtiment auquel elle est affectée.
- Dans les options d'affichage des espaces dans le plan, il est maintenant possible de choisir l'icone du type d'espace à afficher sur le plan.
- Dans l'éditeur de type de poste de travail
    - Il est maintenant possible de définir l'emplacement Z de la position du type d'objet dans le type de poste de travail
    - Il y a une icône qui permet de prévisualiser la forme 3D du type de poste de travail directement depuis les options de l'éditeur



## 9 Decembre 2025 - v3.4.140

- Mise en place d’un nouveau rapport des affectations de quartier par bâtiment, qui fournit toutes les informations sur les affectations de quartier par bâtiment dans un fichier Excel.
- Dans <LIV code="personToWorkplaceBooking:dashboard-index" />, les rapports sont désormais proposés par bâtiment et il est possible de sélectionner plusieurs bâtiments.
    - Un nouveau rapport « Nombre de personnes ayant réservé par bâtiment et par date » est disponible.
    - Un nouveau rapport « Taux d’occupation par quartier » est disponible.
    - Les rapports comprenant des dates peuvent désormais exclure les week-ends.
- Le nombre de postes de travail réservables est désormais aussi disponible par étage et par quartier.
- Une nouvelle propriété <P code="company:workplaceBookingConfirmationRange" /> permet de définir la période de confirmation de la réservation des postes de travail. Si une période est définie dans cette option, le jour J, le poste de travail réservé doit être validé par l’utilisateur. Sinon, dans les 5 minutes après la période de réservation, le poste de travail sera libéré automatiquement.
- Améliorations diverses de la page de réservation des salles de réunion

## 19 novembre 2025 - v3.4.128

- Sous le logo en haut à gauche, les icônes sont à présent affichées sur deux lignes : la première pour les utilisateurs finaux, la seconde pour les contributeurs.
- Le filtre sur les groupes de types d'espaces permet désormais de colorer les espaces sur le plan. Une option permet de colorer les espaces par type d'espace ou par groupe de types d'espaces.
- Mise en place d'une nouvelle entité <OT code="workplaceUsageType"/> permettant de gérer les différents usages d’un poste de travail selon les termes de l’entreprise et de les visualiser avec des couleurs différentes sur les plans.
    - Ajout d’un onglet de filtre sur le plan pour les postes de travail par type d’usage de poste de travail.
    - Possibilité d'afficher le type d'usage de poste de travail sur le plan dans les options d’affichage sur plan des postes de travail
- Le filtre sur les types d'espaces sur le plan prend désormais en compte, sans avoir besoin de recharger la page, les types d'espaces qui sont associés aux espaces, même s'ils viennent d'être ajoutés et associés.
- Les filtres de recherche sur les pages de type liste des entités nécessitent désormais une recherche précise d'au moins 2 caractères pour rechercher dans les entités associées. Cela permet d'améliorer les performances des filtres de recherche et de rechercher les utilisateurs dans la page des utilisateurs de l'entreprise.
- Le rapport de qualité des données "Erreurs sur les organisations des espaces" a été déplacé des rapports d'organisation vers les rapports de qualité des données des espaces.
- Le rechargement des données vérifie désormais les rapports de qualité des données et affiche un message d'erreur si des erreurs sont détectées. Il n'est donc plus possible d'effectuer un rechargement des données sans corriger au préalable les erreurs présentes dans les rapports de qualité des données associés au rechargement. Par exemple, les erreurs sur l'organisation des espaces bloquent le rechargement des données des étages et donc des bâtiments.
- Dans les info-bulles des espaces, en fonction de la vision choisie notamment les organisations, la refacturation et les autres entités avec des couleurs, la couleur est affichée dans l’info-bulle, ce qui permet à l'utilisateur de mieux associer l'entité à sa couleur sur le plan.
- La vision "Direction" sur le plan est maintenant simplifiée et n'affiche désormais plus le nom de la direction et du service dans les espaces sur le plan et inclut les personnes affectées aux postes de travail.
- Il est maintenant possible de changer la langue de l'application depuis la page de login.
- Dans le plan 3D, il est maintenant possible d'afficher le nom des espaces et le nom de l'étage sur le plan. 
- Surfy permet désormais de réserver les salles de réunion grâce à une intégration native avec Microsoft Outlook, Microsoft Teams et Microsoft Places.
    - Mise en place d'une opération de synchronisation des salles de réunion avec Microsoft Places.
    - Ajout d'une option permettant de consulter les réservations d'une salle depuis la page des salles de réunion <LIV code="room:meeting-rooms" /> et depuis le plan de l’étage en 2D ou 3D sur la fiche de la salle de réunion. 
- Surfy permet désormais la synchronisation des utilisateurs depuis l’annuaire Microsoft Azure Entra ID, ce qui permet de créer automatiquement les utilisateurs dans Surfy dès leur arrivée dans l’entreprise.


## 15 octobre 2025 - v3.4.122

- La page des plateformes possède désormais un moteur de recherche permettant de retrouver les plateformes par nom.
- Mise en place de la connexion à Surfy respectant le protocole SAML v2.0.
- Mise à jour des API Google Maps permettant de sélectionner les adresses d’un bâtiment ou d’un campus sur un plan Google.
- Le badge indiquant une nouvelle version est désormais aussi affiché dans le menu du profil utilisateur.
- Le calibrage des structures sur le plan Google Maps permet de mettre à jour l'emplacement de la structure en temps réel en fonction du calibrage. Le calibrage peut aussi être réalisé à l'aide de la souris, en effectuant des opérations de translation et de rotation.
- Dans la gestion des jours de réservation des postes de travail, le calcul du nombre de jours réservables par personne prend en compte uniquement les jours de la semaine et exclut les week-ends.
- Dans l'option gérer l'échelle dans les options du plan, il y a maintenant une "Zone d'actions sensibles" qui regroupe les options pour dissocier et supprimer l'échelle, ainsi que modifier la distance et le nom de l'échelle.
    - La suppression de l’échelle nécessite désormais une confirmation.
- Les calques d’affectation sur plusieurs étages du même bâtiment sont maintenant réservables.
- Le menu d’administration possède maintenant un sous-menu permettant d’accéder directement à l’entreprise de la plateforme.
- Lors de la création ou de la modification d'une entreprise, le format du nom est désormais imposé : il doit contenir uniquement des lettres minuscules, des chiffres et des tirets.


## 6 Octobre 2025 - v3.4.110


- Les options du plan pour zoomer et dézoomer avec les boutons en haut du plan effectuent désormais le zoom par rapport au centre du plan visible par l'utilisateur.
- Toutes les visions affichent désormais les noms d'affichage des espaces en plus des noms techniques des espaces (nom fusionné).
- Les calques d'affectation possèdent désormais une propriété <P code="dimension:workplacesBookableOnlyViaDimension" /> permettant de rendre les postes de travail réservables uniquement via l'affectation au quartier et non par l'étage.
- Dans la vue <LIV code="personWorkingLocation:booking-maps" /> ou les autres vues de consultation sans réservation, les postes de travail non réservés sont désormais affichés en transparence.

## 26 Septembre 2025 - v3.4.108

- Le dédoublonnage des personnes fusionne maintenant les réservations des postes de travail et les emplacements de travail.

## 21 Septembre 2025 - v3.4.103

- Ajout d'une vue sur l'entreprise permettant d'afficher la liste de tous les rapports de qualité des données.
- Création d'un rapport de qualité des données sur les postes de travail qui affiche les postes de passage avec des affectations.
- Mise à jour des icônes FontAwesome vers la version 7.0.1.
- Il est désormais possible d'ajouter des types d'objets avec un vide central dans les types de postes de travail.
- Mise en place d'une option au niveau de l'entreprise permettant d'activer la réservation par bâtiment si tous les quartiers sont surchargés. [Voir la documentation.](/entities/user-guide/booking/enable-building-booking-when-all-dimensions-are-crowded)
- Le nombre de postes de travail réservables est désormais calculé par calque d'affectation et par bâtiment, puis affiché dans la fiche du calque d'affectation. Il est nécessaire de recalculer les données du bâtiment pour voir le résultat après modification.


## 27 Août 2025 - v3.4.99

- Les plans de réservation des postes de travail affichent désormais le nom de l'espace fusionné.
- Les noms des espaces s'affichent maintenant au dessus des postes de travail dans les plans de réservation des postes de travail.

## 17 Août 2025 - v3.4.97

- Amélioration de l'affichage des propriétés des types d'objets dans la documentation.
- L'icône de rotation des objets et des postes de travail est désormais positionnée au-dessus des autres formes.
- Le rapport de qualité des données sur les affectations aux quartiers inclut désormais l'email des personnes affectées, le nom du type de calque d'affectation, l'identifiant de l'affectation ainsi que la priorité du quartier.
- Ajout de la priorité d'affectation des quartiers dans le rapport d'affectation du bâtiment.
- Dans la recherche de personnes, seules les affectations aux quartiers avec les plus petites priorités sont affichées.
- Les types pourcentages sont désormais importables depuis Excel.
- Les bâtiments dans "Voir toutes les réservations sur un plan" sont maintenant uniquement ceux avec des calques d'affectation ; il y a aussi désormais une photo et la liste des étages pour faire la sélection.


## 2 Juillet 2025 - v3.4.94
- Ajout d'une fonctionnalité de défilement infini dans la page d'affichage des salles de réunion pour permettre de voir toutes les salles du bâtiment.
- Après la sélection d'un bâtiment dans la page d'affichage des salles de réunion, l'accordéon des bâtiments se referme automatiquement.
- Ajout d'une fonctionnalité permettant de gérer la surcharge des quartiers dans la réservation des postes de travail
    - Il est possible maintenant de définir la priorité du quartier dans l'association quartier à personne
        - Les quartiers sont affichés dans l'ordre de priorité dans la réservation des postes de travail, les quartiers avec la même priorité sont affichés en même temps.
    - Il est possible de définir un seuil de surcharge pour chaque quartier
    - Il est possible d'activer la gestion de surcharge depuis l'entreprise


## 25 Mai 2025 - v3.4.91

- Les identifiants des objets associés peuvent désormais être exportés dans les exports Excel depuis les pages listes s'ils sont sélectionnés.
- Une nouvelle vision avec les occupations par Services est maintenant disponible.
- Ajout de deux nouveaux rapports dans les rapports graphiques pour les réservations des postes de travail en flex :
    - Nombre de personnes ayant réservé par date et par quartier
    - Nombre de réservations par date et par quartier
- Mise en place d'un rapport de qualité des données sur les affectations aux quartiers permettant de voir les dernières affectations aux quartiers dans les bâtiments de référence.

## 15 Mai 2025 - v3.4.88

- Amélioration du déplacement des espaces
- Amélioration de la sauvegarde en image des plans avec la possibilité de sélectionner uniquement quel type d'objets afficher sur l'image

## 12 Mai 2025 - v3.4.85

- Amélioration de la refacturation des espaces : lorsqu'un espace est distribué par poste de travail, les postes de travail peuvent désormais faire partie d'un centre de coût ventilé.
- Les objets faisant partie d'un inventaire physique d'un poste de travail changent correctement d'espace en cas de mouvement du poste de travail.
- Mise en place d'un rapport de qualité des données sur les affectations de postes de travail permettant de voir les dernières affectations de postes de travail dans les bâtiments de référence.

## 22 Avril 2025 - v3.4.82

- Amélioration de l'interface de réservation des postes de travail.
    - Mise en place d'une entité <OT code="companyWorkingLocation"/> dans le menu "planning"/"administration des plannings", permettant d'ajouter un emplacement de travail par entreprise. Pour utiliser uniquement certains emplacements de travail pour la réservation des postes de travail en flex, l'entreprise doit posséder des emplacements de travail. Sinon, tous les emplacements de travail seront utilisés pour la réservation.
    - Mise en place d'une vue dans "planning"/"emplacement de travail des personnes" pour voir les réservations sur un plan, permettant de visualiser où se trouvent les personnes ayant réservé un poste de travail avec une navigation par date et par étage.
    - Mise en place d'un moteur de recherche dans cette page permettant de localiser un collègue sur le plan et voir son planning. Cette fonctionnalité est aussi accessible depuis l'application Teams.
    - Ajout de l'icone du profil de sécurité des personnes sur les info-bulles des personnes sur les plans des réservations.
    - Lors de l'affichage du poste de travail réservé par une personne dans le planning, tous les postes de travail réservables sont affichés au lieu de seulement les postes de travail de l'espace du poste de travail.
- Ajout d'icônes supplémentaires pour les équipements audio/vidéo des salles de réunion.
- Ajout d'une nouvelle propriété <P code="person:notAffectableEndDate"/>
- Ajout d'un nouveau rapport de qualité des données permettant de lister les personnes dont la date de fin d'affectabilité est expirée 

<!-- ## 31 Janvier 2025 - v3.4.61
- Introduction de Surfy Copilot en version Beta pour aider à la création des plans
-->

## 2 Avril 2025 - v3.4.70

- Amélioration de l'affichage des bâtiments sur le plan google maps
- Les uilisateurs ne peuvent être recherchés que par email
- Il est maintenant possible d'importer des campus via Excel

## 20 Mars 2025 - v3.4.67

- Amélioration de l'interface avec SAP pour l'import des personnes

## 6 Mars 2025 - v3.4.64

- Ajout des traductions en allemand

## 2 Mars 2025 - v3.4.63

- Les prix sont maintenant affichés avec 2 décimales après la virgule et en info-bulle la valeur exacte est disponible.

## 20 Février 2025 - v3.4.62

- Les types d'objets peuvent être exclus de la création du graphe d'orientation via une option dans les propriétés du type d'objet
- Les icônes sont toutes exclues de la création du graphe d'orientation 


## 23 Janvier 2025 - v3.4.59

- Les objets sont colorés par défaut en fonction de la couleur du type d'objet dans toutes les visions, sauf dans la vision des occupations où ils sont blancs.

## 22 Janvier 2025 - v3.4.58

- Amélioration des performances de l'application

## 12 Janvier 2025 - v3.4.52

- Améliorations dans la gestion des erreurs lors de l'importation
- Mise en place d'une option permettant de savoir si un type d'objet est affecté ou non à une personne
    - Il est nécessaire de cocher cette propriété pour les casiers et les types d'objets affectables avant cette version
- Les tableaux de bord graphiques par dates peuvent être groupés par jour, semaine, mois, trimestre ou année
- Dans les pages d'édition et de visualisation des entités, les associations sous les propriétés sont maintenant séparées en 3 parties : les associations de base, les associations de reporting et les associations de sécurité. De plus, au lieu d'être ouvertes et affichées directement, il faut maintenant déplier l'association que vous souhaitez voir pour en avoir le détail. Cette modification permet de charger plus rapidement la page, de présenter moins d'informations non pertinentes à l'utilisateur et d'offrir plus d'espace pour les tableaux. Les associations sont triées par ordre alphabétique.
- Amélioration de l'API permettant l'utilisation des plans dans un contexte extérieur, par exemple intégrer des plans Surfy dans un autre logiciel pour choisir un poste de travail libre à affecter.


## 27 Decembre 2024 - v3.4.49

- La palette des couleurs possède maintenant le blanc et le noir.
- Dans la sélection des types d'espace il y a maintenant l'icone de la typologie
- Mise en place des sélections en couleur pour les centres de coût, les organisations et les profils de sécurité


## 14 Decembre 2024 - v3.4.47 ##

- Amélioration du zoom sur les plans sur les écrans tactiles et mobiles
- Mise en place d'une entité "Légende" permettant de créer des légendes personnalisées pour les plans à sortir en image
    - Les légendes doivent être configurées et peuvent être utilisées dans les exports en image
- Les ouvertures de plans lors de la réservation des postes de travail utilisent maintenant la même fenêtre de droite
- Tableaux de bord pour avoir en fonction de la période choisie :
    - Les réservations des postes de travail par jour de la semaine
    - Les réservations des postes de travail par date
- Synchronisation mise en place avec le logiciel de gestion RH Lucca
- Le choix de la langue est conservé même après la déconnexion à Surfy
- La fenêtre de sauvegarde en image prend en compte le changement d'étage
- Les plans en 3D peuvent maintenant être sauvegardés en image


## 3 Decembre 2024  - v3.4.44 ## 

- Amélioration globale de la vitesse de déplacement des objets
    - Amélioration du déplacement des points des espaces en mode édition du plan
    - Amélioration du déplacement des points de l'échelle
    - Amélioration du déplacement de la navigation dans le plan en 2D
- Les quartiers sont maintenant affichables sur les zones de texte des espaces sur le plan en 2D et dans leur info-bulle


## 30 Novembre 2024  - v3.4.43 ## 

- Les tailles des icônes de type cercle, triangle et rectangle sont maintenant uniformisées
- La taille des icônes dans les types de poste de travail est maintenant statique et fait 30cm quelque soit la taille des icônes dans l'échelle du plan 
- Les réservations des postes de travail en flex peuvent maintenant être réalisées sur tout un bâtiment, il faut affecter les personnes directement sur le bâtiment et mettre les postes de travail en flex et réservables
- Le nombre de jours réservables dans le planning est maintenant paramètrable depuis les propriétés de l'entreprise


## 20 Novembre 2024  - v3.4.40 ## 

- Une icône avertit de la configuration en mode Quartier (Dans la barre de couleur du bâtiment au dessus du plan, à la suite du nom de la vision en cours). Cliquer sur cette icône sort du mode Quartier.
- Mise en place de la réservation des parkings dans le bâtiment d'affectation, sur la page du planning. Les codes à utiliser sur les types d'espaces sont PARKING-CAR, PARKING-ELECTRIC-CAR et PARKING-PRM.

## 13 Novembre 2024  - v3.4.38 ## 

- Amélioration du moteur 3d cuby.
    - Possibilité d'activer ou non l'affichage des étages fantômes depuis les plans 3d.
    - Le plan 3D du bâtiment sur le plan se centre mieux et possède une meilleure luminosité
    - Les espaces entre les étages prennent en compte maintenant la hauteur sous plafond de l'étage et il est possible d'avoir 0m d'écart à l'affichage entre les étages 
- Les rapports de qualité des données des personnes ont été modifiés
    - Le rapport des personnes sans affectation exclut maintenant les espaces, les postes de travail, les bâtiments et les quartiers
    - Le rapport des personnes sans affectation mais affectées à un bâtiment, exclut maintenant les affectations aux espaces, postes de travail et quartiers

## 5 Novembre 2024  - v3.4.36 ## 

- Affichage en couleurs dans la boite de sélection des typologies d'espaces

## 29 Octobre 2024  - v3.4.32 ## 
- Modification des palettes de choix des couleurs
- Ajout des couleurs dans la page de la "hiérarchie des organisations"
- La vision du plan "Directions" affiche maintenant le nom de la Direction et celui du service sur le plan
- Ajout d'un "nom d'affichage" pour les espaces, utile pour afficher le nom usuel des salles de réunion par exemple
    - Ce nom peut être recherché ou affiché sur la plan
- Mise en place de la page "Salles de réunion" permettant de visualiser toutes les salles de réunions du bâtiment rapidement
    - Les salles de réunions affichées sont les types d'espace regroupés dans un groupe de type d'espace avec le code MEETING
- Lors de la création d'une entité il y a maintenant un mode permettant de "modifier après la création". Le mode "modifier la fiche après la création" est le mode par defaut. Il vient se rajouter aux modes "continuer à créer" ou "ouvrir après la création".
- Mise en place des icones de fontawesome en version 6.6.0

## 3 Octobre 2024  - v3.4.22 ## 
- Les bâtiments peuvent être maintenant recherchés dans la barre de recherche globale
- Mise en place des campus permettant de regrouper plusieurs bâtiments
    - Ajout d'une icône permettant d'avoir la vue groupée des bâtiments dans les raccourcis du haut du menu
- Ajout de la politique de confidentialité dans la page de login
- Dans le mode plan en 2d, les info bulles apparaissent maintenant à gauche des formes pour éviter l'effet de tremblement de l'écran
- Dans l'association automatique à une plateforme via les règles d'authentification, seule le type de connection de la règle permet l'association avec la plateforme 
- Les regroupements de typologies d'espaces ont maintenant, depuis l'onglet du plan, une aide qui rappelle les typologies incluses ou non dans le regroupement.

## 6 Septembre 2024  - v3.4.13 ## 

- Mise en place des icones de fontawesome en version 6.5.2
- Mise en place d'un mode avancé pour la visualisation des types d'objet en 3D afin de les prévisualiser sans les axes et la zone d'occupation au sol
- La page de connexion comporte maintenant un lien d'inscription et un lien vers le site internet de Surfy
- Amélioration des visualisations en 3D pour retirer l'effet de l'écran qui tremble
- Mise a jour des systemes de connexions a Surfy en utilisant openid connect
- La vision centre de coûts ouvre sur les centre de coûts des espaces par default
- Amélioration des imports automatiques en créant des couleurs automatiquement pour les nouvelles entités
- Ajout du nom de la vision en cours sur le texte d'info bulle pour changer les visions sur la vue du plan
- Ajout du nom de la vision en cours en haut de la page du plan entre parenthèses après le nom du l'étage en 2D en 3D et sur le bâtiment en 3D
- Ajout de l'adresse du bâtiment dans la légende de l'image du plan
- Ajout d'une option depuis le téléchargement des images du plan pour prévisualiser la légende avant la sortie en image
- Amélioration de la navigation des étages en 3D


## 5 Juin 2024  - v3.3.233 ## 

- La tuile de l'entreprise possède maintenant un lien vers le tableau de bord de l'entreprise
- Une personne peut réserver des postes de travail en flex dans plusieurs quartiers 
- L'icône de vision des plans est maintenant la première de la liste des icones verticales
- Les portes sont maintenant prises en compte dans les scenarios et exports d'images 2d
- Les cases à cocher pour sélectionner les objets ou dimensions sur le plan sont plus lisibles.

## 30 Avril 2024  - v3.3.232 ## 

- Depuis le plan en édition, le raccourci pour fusionner des sommets est maintenant shift + w
- L'entreprise des personnes se nomme maintenant entreprise prestataire.
    - Il est possible d'associer une entreprise prestataire à un type d'objet et d'y associer un prestation (Par exemple : Extincteurs en gestion par Dubernard)
    - Il est possible d'associer une entreprise prestataire à un type d'espace (par exemple Otis pour l'entretien des ascenseurs)
- Il est possible de créer une intervention sur un objet par un prestataire avec une date et une description
- Les prestataires sont visibles sur le plan sur la fiche des objets et des espaces
- Création d'un rapport de qualité des données sur les objets, permettant de trouver les objets de l'inventaire physique qui ne sont pas dans le même espace que le poste de travail auquel ils sont rattachés
- Création d'un rapport de qualité des données sur les espaces permettant de trouver les espaces qui ont la capacité hors assises égale au nombre de places assises afin de régulariser la situation et remettre la capacité hors assises à 0 et avoir une capacité totale correcte

## 15 Avril 2024  - v3.3.229 ## 

- La propriété sur l'espace Capacité se nomme maintenant Capacité hors assises
- Des nouvelles propriétés calculées sont maintenant disponible
    - La capacité totale qui est la somme des capacités hors assises des espaces et des places assises (attention à bien supprimer les capacités hors assises des espaces qui font doublons avec les places assises pour avoir une capacité totale correcte)
    - Le taux de places assises par postes de travail
- Mise en place des groupes de types d'espace permettant de grouper des types d'espace et donc de grouper les indicateurs par groupe de types d'espace. Le groupement prend en compte une inclusion de type d'espace ou une exclusion. Par exemple :
    - Surface totale hors parking
    - Nombre de places de parking (pmr, vélo, moto, éléctrique, ...)
    - Capacité totale hors restauration
    - Capacité totale des espaces de réunion


## 10 Avril 2024  - v3.3.228 ## 

- Il est maintenant possible de recalculer les données du bâtiment directement depuis la carte de selection d'un calque d'affectation
- Dans la réservation des postes de travail seuls les postes de travail cochés "réservables" sont réservables. Les postes de travail non réservables sont transparents, inertes et n'ont pas texte d'affichage
- Il est possible de réserver des postes de travail en étant présent dans plusieurs quartiers
- Dans la recherche globale, les liens des vues nons disponibles en fonction des rôles ne sont plus cliquables


## 4 Avril 2024  - v3.3.224 ## 

- Il est maintenant possible de rentrer le nombre d'affectations dans un quartier manuellement sans devoir créer et associer des personnes réelles dans Surfy

## 25 Mars 2024  - v3.3.223 ## 

- Double confirmation lors de la suppression des échelles du plan
- Ajout du prix sur les objets en plus des types d'objets
- Ajout du jour courant dans le planning des réservations des espaces pour la réservation des postes de travail en flex
- Voir les affectations aux bâtiments depuis le moteur de recherche quand une personne est recherchée
- Le rapport de qualité des données des personnes "Personnes affectées à un bâtiment sans affectation de poste de travail" exclu maintenant les personnes "non affectables"
- Mise en place d'un rapport de qualité des données sur les espaces permettant de trouver les espaces sans points ou avec 1 ou 2 points uniquement
- Fixes
    - Amélioration des info-bulles avec plusieurs points qui étaient tronqués

## 7 Mars 2024  - v3.3.219 ##

- Ajout d'un lien pour aller sur Surfy Academy depuis le menu du profil

## 27 Février 2024 - v3.3.217 ##

- Mise en place d'une option permettant de changer la qualité de l'export de l'image du plan en 2D.

<!-- 
- Mise en place d'un export des images en PDF
** mise en place du vault pour la gestion des secrets **
-->


## 15 Février 2024 - v3.3.211 ##

- Amélioration de la navigation dans les plans via les appareils tactiles
    - Activation du zoom via les gestes tactiles
    - Amélioration de la sélection des formes
    - Désactivation des infos-bulles 
- Possiblité de voir les icônes de sécurité (Surfy2) dans l'export en PDF de l'inventaire   
- Sur le plan, cliquer sur le texte des espaces, des postes de travail ou des objets n'a pas d'incidence
- Amélioration du menu de gauche
    - Rajout d'icones pour les options du premier niveau
    - Il est maintenant possible de réduire le menu de gauche pour avoir plus d'espace sur le reste de la page
- Amélioration des authentifications
    - La connexion via google ouvre directement la page de connexion google via le popup
    - Amélioration de la gestion de certificats pour la connexion via Microsoft 365
- Harmonisation de l'affichage de la vue photos des bâtiments en fonction du type de bâtiment (vertical, horizontal ou sans images)
- L'icône en haut à gauche pour voir le tableau de bord de l'entreprise n'est plus directement disponible, il faut passer par le menu administration > entreprises pour y accèder


## 13 Janvier 2024 - v3.3.208 ##

- Il n'est plus possible d'affecter une personne sur un poste de travail en flex ou de passage via l'interface du plan
- Il est maintenant possible de zoomer sur le quartier d'affectation sélectionné
- Rajout d'une option "est réservable" sur les postes de travail permettant d'indiquer à un outil de réservation que le poste de travail est réservable


## 2 Decembre 2023 - v3.3.205 ##

- Mise en place d'une option sur l'entreprise permettant d'activer les foncionnalités de recherche de chemin (beta) 
    - Mise place du calcul de temps et de distance entre deux formes 
- La vue 3d par defaut de l'étage est maintenant la vue zénithale
- Mise en place de deux nouveaux types de segment 
    - pour les portes coulissantes
    - pour les cloisons vides

Les nouveautés de novembre 2023 :

<Youtube code="yXREgUBb_vQ"/>

 ## 17 Novembre 2023 - v3.3.204 ##

- Mise en page d'une section permettant en cas d'erreur de rafraichir la page, de se déconnecter ou de nous contacter 
- Activation de la recherche des icônes fontawesome pour les types d'objets en majuscule ou minuscule
- Harmonisation de l'affichage des icônes qui sont representés sur le plan (forme, couleur de fond, couleur de bordure)
     - Dans la sélection des objets pour mettre sur le plan
     - Dans la recherche globale des objets 
     - Lors de l'ajout sur le plan


## 13 Novembre 2023 - v3.3.203 ##

- Les centres de coût possèdent à la fin de leur nom : 
    - une * quand ils sont distribués par bâtiment
    - deux ** quand ils sont distribués par étage
- Mise en place d'une option permettant de rechercher dans les listes les champs sans valeur    
    - par exemple lister les personnes sans matricule, email ou centre de coût
- La liste des nouveautés est maintenant disponible depuis le site https://help.surfy.pro
- En mode édition du plan les segments anciennement en pointillés sont maintenant en trait plein violet pour pouvoir facilement rajouter des points dessus


## 10 Novembre 2023 - v3.3.202 ##

- Amélioration du rapport de dédoublonnage des personnes en rajoutant toutes les propriétés des personnes
- Rajout d'un type de segment afin de pouvoir créer une cloison simple sans épaisseur, utile pour les limites des open spaces par exemple ou le contour du bâtiment
- Changement de l'affichage des types boolean en lecture seule de la forme d'une case à cocher à "Oui" ou "Non"
    - Par exemple dans les comparaisons des imports
- Rajout du nombre de postes de travail par centre de coût dans le rapport de distribution des coûts
- Amélioration du rapport excel des centres de coût ventilés en rajoutant un onglet qui précise les surfaces à ventiler par centre de coût

---

## 6 Novembre 2023 - v3.3.201 ##

- Amélioration des synchronisations avec les applications partenaires
- Mise en place des portes dans les plans 2d et 3d via la qualification du segment de séparation entre 2 espaces
    - Les portes sont maintenant matérialisées dans les cloisons en 3d
    - Possiblité d'afficher la porte des deux côtés du segment pour les portes avec ouverture dans les deux sens
- Amélioration des cloisons dans les plans en 3d
- Les segments appartenant à plusieurs espaces sont coloriés en rouge et sont un peu plus larges dans le mode édition du plan
    - L'objectif est de les repérer visuellement dans les phases de modélisation
- Les rapports de qualité des données possèdent maintenant une pagination

## 27 Octobre 2023 - v3.3.199 ##

<Youtube code="0ES_njXDAec"/>

- Mise en place d'un rapport de qualité des données sur les personnes permettant de trouver les doublons en fonction des emails, des matricules ou du couple prénom et nom

## 20 Octobre 2023 - v3.3.197 ##

- Mise en place de filtres sur les listes par poste de travail, pièce, étage ou bâtiment quand il existe un lien
- Harmonisation des fenêtres d'ouverture des options à droite
- Mise en place d'une propriété "dépôt de garantie" sur le bâtiment
- Mise en place d'une propriété "numéro de cylindre" pour les espaces

<Youtube code="WP2wDykMBiY"/>


## 18 Septembre 2023 - v3.3.194 ##

- Rajout d'une icone sur les types d'objets dans l'option rajouter un objet dans un espace permettant de voir si le type d'objet possède un modèle 3D
- Mise à jour des icônes Fontawesome à la version 6.4.2
- Tri defaut des modèles 3D par nom
- Mise en place d'une aide contextuelle dans les imports
- Les personnes avec la propriété "non affectable" cochée ne peuvent plus être associé à des espaces, postes de travail ou calque d'affectations depuis les options du plan

<Youtube code="wdVhXVFKapU"/>

## 6 Septembre 2023 - v3.3.192 ##

- Amélioration des imports de fichiers

## 4 Septembre 2023 - v3.3.191 ##

- Mise en place de nouveaux rapports de qualité des données sur les échelles du plan
    - Permettant de détécter et de supprimer les échelles du plan non utilisées
    - Permettant de donner des noms uniques aux échelles du plan avec le nom des étages et des bâtiments utilisés par les échelles
- Mise en place de nouveaux rapports de qualité des données sur les espaces permettant de détecter les noms d'espaces vides ou les noms d'espaces identiques dans le même étage

## 25 Août 2023 - v3.3.188 ##

<Youtube code="M34PFhnWlj0"/>

- Mise en place d'une vision dédiée aux calques d'affectation avec une navigation de la sélection par calque
    - Le premier calque disponible est sélectionné par défaut
- Les visions doivent maintentant être incluses dans les rôles des personnes pour être visibles
    - Un bâtiment peut avoir une vision par défaut qui sera utilisée lors de la connexion la première fois à l'ouverture du plan
    - En fonction des rôles de l'utilisateur seules les visions qui lui sont autorisées seront disponibles
        - Cette fonctionnalité est désactivée pour le moment en attendant la configuration des rôles adéquats sur les plateformes et la formation des administrateurs
    - Si la personne n'a aucune vision d'associée via ces rôles; la vision typologie des espaces lui est quand même proposée
- Tri des affectations aux calques d'analyse et aux espaces par ordre alphabétique des noms de famille puis des prénoms
- Mise en place d'une option permettant de créer des étages fantômes quand tous les étages ne sont pas modélisés dans le bâtiment dans les plans 3d sur le plan
- L'étage le plus bas au dessus du RDC est utilisé maintenant pour la structure de référence pour les plans 3d sur le plan  
- Ajout d'une aide pour les opérations de synchronisation avec les autres applications
- La liste de l'inventaire des espaces ou la liste de affectations sur le plan restent accessibles quelque soit la longueur du nom de l'espace
    - Egalement pour les dimensions sélectionnées 
- Ajout des sauts de ligne dans les descriptions des types d'objet dans l'inventaire en PDF
- Ajout du fabricant des types d'objet dans l'inventaire en PDF
- Mise en place d'icônes de type Avertissement et Conditions de sureté de la norme ISO 7010 dans les icônes Surfy
- Mise en place d'icônes triangle
    - Possiblité de configurer la couleur de fond des icônes
    - Possiblité de configurer la couleur de la bordure des icônes
- Les icones de sécurité possèdent maintenant des valeurs de couleur, de couleur de fond, de couleur de bordure et de forme par défaut
- Une seconde confirmation est demandée à la suppression des familles de types d'objet
- Mise en place d'un rapport de qualité des données permettant de trouver les problèmes sur la hiérarchie des organisations associées aux espaces
- Filtres mis en place sur les organisations
    - Depuis le plan, dans l'édition des espaces, seuls les services sont associables à l'espace
    - Depuis la page de l'édition de l'organisation, seules les directions peuvent être associées en tant qu'organisation mère
- Les calques d'affectation doivent maintenant être associés à au moins un bâtiment pour être utilisés entant que calque d'affectation via l'association "calque d'affectation à un bâtiment" depuis la page de l'édition du calque d'affectation
    - Les scenarios seront associés à ce calque si la coche "Associer les calques d'analyses et d'affectations aux espaces" est cochée
    - Il n'est plus possible d'associer des personnes aux calques d'analyse
- Séparation des rapports graphiques des surfaces et des postes de travail dans des onglets distincts pour plus de lisibilité dans la page des rapports du bâtiment et de l'entreprise
- Amélioration des rapports Excel
    - Rajout des calques d'affectation ou d'analyse des espaces pour chaque objet physique ou virtuel dans le rapport de l'inventaire
    - Rajout des organisations et des centres de coût des espaces pour les affectations au postes de travail ou des espaces dans le rapport des personnes du batiment
- Les personnes affectées uniquement à des scenarios sont maintenant correctement affichées dans la barre de recherche globale

## 14 Juin 2023 - v3.3.184 ##

- Proposition de suppression des affectations d'une personne sur les postes de travail ou les espaces lors de l'affection à un espace de la personne
    - Les affectations dans le même bâtiment sont cochées par défaut

## 9 Juin 2023 - v3.3.183 ##

- Possiblité de rafraichir toutes les données d'une entité depuis la page de l'import
    - Pratique par exemple pour rafraichir les noms complets des personnes après un import ce qui va améliorer la recherche des personnes

## 6 Juin 2023 - v3.3.182 ##

- Ajout de la famille des types d'objets, du nombre de places assises et de l'empreinte carbone dans le rapport fusionné de l'inventaire du bâtiment
- Mise en place d'une icône permettant d'optimiser l'espace pour le plan et cachant le menu de navigation du plan
- Mise en place d'une option permettant d'inclure ou non les scenarios dans la recherche globale
- Réutilisation d'un sommet sur plusieurs espaces
    - Mise en place d'une option permettant de séparer un sommet sur plusieurs espaces
    - Mise en place d'une option pemettant de fusionner des sommets sur plusieurs espaces en un sommet unique
- Possibilité de faire tourner les icônes en 2d, la rotation n'est appliquée qu'en 3d et en mode édition du 2d.

## 25 Mai 2023 - v3.3.180 ##

- Ajout d'un graphique sur le bâtiment représentant la surface qualifiée par typologie d'espaces
- Mise en place de cartes de chaleur en 2d. Les cartes de chaleur ne sont pas exportable en image pour le moment. N'hésitez pas à nous contacter si vous souhaitez rajouter d'autres cartes de chaleur. Les cartes suivantes sont disponibles pour le moment :
    - La densité des affectations de poste de travail
    - La densité des places assises
    - La densité des postes de travail
    - La densité de l'empreinte carbone du mobilier
- Possibilité de faire des recherches sur les types entiers et décimaux dans les champs de recherche à droite des listes

## 23 Mai 2023 - v3.3.179 ##

- Rajout du nom de l'entreprise et du nom du bâtiment dans les exports en image

## 16 Mai 2023 - v3.3.177 ##

- Amélioration de l'experience de navigation avec les barres de défilement du navigateur
- Remplacement des icones dans les affichages des données calculés depuis le plan par une liste des propriétés plus lisible
- Au rechargement de la page le mode édition du plan n'est plus sauvegardé et doit être remis via l'option ou le raccourci clavier "e".
    - Les utilisateurs avaient tendance à le laisser activé sans faire de modification sur le plan ce qui réduit les performances de navigation et impact l'experience utilisateur
    - Le mode edition doit être uniquement activé pour faire des modifications sur le plan
- Mise en place de la transparence sur les couleurs des espaces dans l'export en image

## 15 Mai 2023 - v3.3.176 ##

- Rajout d'un champ photo sur un espace
- Rajout des champs direction et service dans le rapport "Lister les personnes n'ayant pas d'affectations de poste de travail"

## 2 Mai 2023 - v3.3.175 ##

- Mise en place d'une option pour voir les couleurs des espaces avec de la transparence

## 28 Avril 2023 - v3.3.174 ##

- Ajout d'un onglet dans le rapport des personnes du bâtiment avec les affectations aux quartiers du bâtiment

## 27 Avril 2023 - v3.3.173 ##

- Ajout du matricule et de l'email comme filtre dans la recherche des personnes pour les affectations
- Ajout d'une option permettant de changer le mode d'affichage des cloisons dans le plan en 3d
- Mise en place du mécanisme permettant d'affecter les personnes aux postes de travail en fonction des jours de la semaine
- Ajout de la gestion de l'empreinte carbone en kilogramme de CO2
    - Empreinte carbone par type d'objet
    - Empreinte carbone par calque d'analyse par mètre carré
- Regroupement des profils de sécurité affectés aux postes de travail ou aux espaces de l'étage dans un onglet unique 
- Harmonisation de la navigation et de la coloration des plans en 2d et en 3d
- Rajout des icônes dans les types de postes de travail
- Introduction des icones rouge de sécurité de la norme ISO 7071
- Possibilité d'avoir des icones carré
- Ajout d'une option permettant de choisir la distance du segment à créer et le point de la souris sera utilisé pour la direction
    - Cette option permet de créer des carrés ou des rectangles
- Ajouter de la famille des types d'objets dans le rapport de l'inventaire du bâtiment
- Mise en place d'un champs de texte libre sur le poste de travail nommé "Commentaire" 
- La coloration des postes de travail sur le plan possède mainteant un onglet dédiée à gauche du plan : Colorier les postes de travail par rapport à leur état
- Suite à une affectation sur le poste de travail ou à un espace, une fenêtre détecte les autres affectations de la personne sur des postes de travail, des espaces ou des bâtiments et propose de les supprimer
    - Par defaut pour la suppression uniquement les affectations dans le même bâtiment sont cochés
    - Si le poste de travail est de passage, la même fenêtre propose de supprimer le type de passage du poste de travail
    - Les affectations dans les scenarios ne sont pas proposés pour la suppression
- Ajout d'une option permettant d'affecter les personnes sur les postes de travail en fonction des jours de présence dans la semaine
    - Possibilité de voir les postes de travail libres en fonction des jours de la semaine
- Ajouter des utilisateurs de l'entreprise nécessite d'utiliser un filtre avec l'email ou le nom exact de la personne afin de le trouver
- Les couleurs des calques d'analyses et des typologies sur le plan sont maintenant les vraies couleurs definies et ne sont plus "adoucis" par Surfy, ce qui permet d'avoir des plans en respectant exactement la charte graphique de l'entreprise

## 30 Mars 2023 - v3.3.168 ##

- Vérification des associations aux entreprises à chaque connexion
- Ajout d'une option permettant d'ouvrir directement une page après une connexion via les comptes Microsoft
- Augmentation de l'espace autour des objets et postes de travail après un zoom

## 26 Mars 2023 - v3.3.167 ##

- Ajout des affectations aux calques d'affectation dans la fiche des personnes
- Ajout des calques d'affectation dans la barre de recherche
    - Pour trouver une personne affectée à un calque
    - Pour trouver un calque d'affectation

## 27 Février 2023 - v3.3.164 ##

- Possibilité de voir depuis le plan les profils de sécurité des personnes affectées aux espaces dans l'onglet des personnes
- Possibilité d'afficher sur le plan les profils de sécurité des personnes affectées aux espaces
    - La configuration est disponible depuis l'onglet de gestion des textes d'affichage des espaces dans l'onglet Personnes
- Possiblité de définir le nombre de personnes à afficher sur le plan par ligne
    - La configuration est disponible depuis l'onglet de gestion des textes d'affichage des espaces dans l'onglet Personnes
- Possiblité de d'afficher sur les plans uniquement les personnes avec des profils de sécurité
    - Option disponible depuis l'onglet des visions
- Mise en place d'une nouvelle vision "Conformité de la sécurité"
    - Permet d'analyser rapidement les personnes affectées aux postes de travail ou aux espaces avec des profils de sécurité.


## 21 Février 2023 - v3.3.163 ##

- La page de l'inventaire du bâtiment, ainsi que l'export de l'inventaire en PDF, présente maintenant l'ensemble des objets de l'inventaire physique et virtuel

## 16 Février 2023 - v3.3.162 ##

- Les étages des scenarios ont maintenant la bonne échelle directement après la création sans besoin de rafraichir la page

## 6 Février 2023 - v3.3.161 ##

- Réorganisation des options en icone du plan en 2d en regroupant les options contextuels à droite de la liste
    - L'option ajouter une pièce n'est disponible que lorsque rien n'est sélectionné sur le plan
- Possiblité de réutiliser un sommet lors de la création d'un espace
    - Option pour fuisonner plusieurs espaces en un seul via les options des sommets
- La couleur par defaut des types d'objets est maintenant blanc
- Remise en place des matrices de transfert

## 25 Janvier 2023 - v3.3.160 ##

- Prise en compte des identifiants complexe dans la synchronisation avec l'application zbre.
- L'email des utilisateurs ne dépasse plus du menu en connexion avec les comptes Surfy

## 12 Janvier 2023 - v3.3.157 ##

- Mise en place du nouveau menu pour tous les utilisateurs
- Possibilité de choisir des couleurs via un mode avancé
- Mise en place d'un certificat pour la connexion avec SAP Success Factors (Amélioration de la sécurité)
- Renommage des places flex et places libres en postes flex et postes libres afin de dissocier les postes de travail et places assises libres
- Erreur sur le calcul des surfaces des organisations de type direction
- Calcul des surfaces dans l'info bulle en 3d

## 9 Janvier 2023 - v3.3.152 ##

- Création d'une vue pour la hiérarchie des organisations
    - Une mise à jour des rôles est nécessaire pour voir cette vue par Surfy
- Affichage sur le plan des centres de coût associés aux personnes affectées aux postes de travail
    - Accessible via l'onglet centre de coût du plan
    - Utilisation de coloration multiple (hachures) du poste de travail en cas d'affectations de personnes avec des centres de coût de couleurs différentes
        - Mise en place des hachures pour les profils de sécurité des personnes
- Les types d'espace avec l'option "ne pas afficher les murs" ont maintenant des polygones en pointillé dans l'image du plan en 2D comme contour.
- Mise en place d'un chargement et d'une blocage de la création de sommet pendant que des sommets sont en cours de création
- Mise en place d'une option permettant de réinitialiser l'angle de rotation des postes de travail et des objets sur le plan en 2d
- Mise en place du nom complet dans la fiche de la personne
    - Le nom complet est calculé après l'enregistrement depuis la fiche de la personne. Il faut recharger les données suite à un import via excel.
    - Il est possible de rechercher le nom complet depuis la barre de recherche
    - Le nom complet peut être utilisé comme clé dans l'import excel

## 1 Décembre 2022 - v3.3.145 ##

- Mise en place des nouveaux plans 3d (étage et bâtiment)
    - Ajustement des rôles nécessaire
- Mise en place du calcul automatique du nombre d'heures mensuel de travail dans le rapport de des prestations de nettoyage
- Utilisation de la bonne image de fond dans les exports de tout le bâtiment en zip

## 28 Novembre 2022 - v3.3.142 ##

- Mise en place du fabricant des types d'objet pour les types d'objets afin d'identifier la marque ou le fabricant
- Possibilié de voir le nombre de places assises sur le plan et en info-bulle

## 24 Novembre 2022 - v3.3.139 ##

- Copie dans le panier
    - Protection des copies de type d'entité par une option dans les rôles
    - Possibilité de copier dans le panier depuis la liste des entités (types d'objets et types de poste de travail)
- Mise en place d'une navigation dédiée sur les icônes du plan pour les calques d'affectations dans le plan en 2d
- Possiblité de rajouter des vidéos dans la liste des nouveautés
- Ajout des places assises disponible par type d'objets
    - Calcul des ratios de places assises pour les dimensions d'analyse
    - Mise à jour possible des places assises par type d'objets depuis la page d'edition du type de poste de travail
    - Affichage du nombre de place assise et du taux de place assise par personne dans l'ensemble des dimensions
- Mise en place des champs 
    - "Créé par l'utilisateur" qui précise le nom de l'utilisateur qui a crée l'entité
    - "Mis à jour par l'utilisateur" qui précise le nom de l'utilisateur qui a modifié l'entité en dernier
- Ajout de la navigation par pagination sur les pages des bâtiments (carte, 3d, ...)
- Limitation intiale de l'affichage des bâtiments en 3d à 10, car impossible d'afficher plus de 16 bâtiments en 3D en même temps
- Introduction d'une fonctionnalité permettant de séparer un espace en 2 espaces en sélectionnant deux sommets
    - Un configuration des rôles est nécessaire pour bénéficier de cette fonctionnalité
<Youtube code="7tGXPZaw3c0"/>
- Mise à jour de l'authentification via Microsoft 365 afin de supporter les connexions via tous les téléphones mobiles et tablettes
    - Extension automatique du token Micorosft 365 à partir de 35 minutes avant la fin.
        - La durée du token reste d'une heure
- Mise en place de la propriété "Utilisateur propriétaire du bâtiment" sur les bâtiments
    - L'utilisateur propriétaire d'un bâtiment voit toujours le bâtiment et les étages du bâtiment même s'il y a des rôles de contenu en place. 
    - Le propriétaire peut être modifié ou retiré sur le bâtiment
    - Lors de la création d'un scénario, l'utilisateur qui fait la création du scénario devient le propriétaire du bâtiment
- Problème de chargement des tableaux de bord


## 7 Novembre 2022 - v3.3.124 ##

- Possibilité de copier un bâtiment dans le panier via la page des scénarios
    - Les échelles des plans doivent avoir des noms uniques dans la plateforme source et cible
    - Les structures des plans doivent avoir des noms uniques dans la plateforme source et cible
    - Les pièces et les postes de travail doivent tous avoir un nom
    - Les types d'objet doivent avoir un nom unique dans la plateforme source et cible
- Rafraîchissement des données des scénarios d'un bâtiment depuis une icône dans la page des scénarios

## 5 Novembre 2022 - v3.3.123 ##

- La navigation entre les étages à droite occupe son propre espace à la place d'être au dessus du plan
- Déplacement des types d'objets et des types de poste de travail à travers plusieurs plateformes via le panier
- L'import des fichiers permet d'importer plusieurs types d'entités 
    - Un par onglet excel
    - Les noms des onglets peuvent être les noms techniques des types d'entités

## 23 Octobre 2022 - v3.3.109 ##

- Gestion des quartiers dans les environnements Flex
    - Sélection groupée via le plan d'un calque d'analyse
    - Affectation directe d'une personne à un calque d'analyse
    - Association d'un calque d'analyse à un bâtiment pour calculer les affectations par calque d'analyse
    - Liste des affectations d'un calque d'analyse
    - Liste de l'inventaire d'un calque d'analyse

## 18 Octobre 2022 - v3.3.108  ##

- Export des images de plusieurs étages en png dans un fichier zip depuis l'onglet d'export des images du plan 2d

## 14 Octobre 2022 - v3.3.106  ##

- Les pièces avec des icônes via l'affichage des icônes sur le plan ont un fond blanc par defaut.
- Ajout du nombre d'objets dans la liste des types d'objets sur le plan
- Ajout de la famille du type d'objet et de la forme dans la carte de l'objet sur le plan
- Ajout d'une icone sur les profils de sécurité des personnes
    - Affichage de l'icone dans la liste des personnes affectées
    - Affichage de l'icone dans l'info-bulle des postes de travail affectés
- Ajout du genre des personnes
    - Nécessite une mise à jour des vues et du contenu
- Proxy des images de fond de plan
- L'option centrer sur le plan ne tient plus compte de l'ancrage des pièces quand afficher la ligne n'est pas coché (aligment cuby)
- Le rapport de qualité des données de types d'objets non utilisés supprime les type d'objets correctement

## 14 Septembre 2022 - v3.3.99  ##

- Ajout d'un onglet de l'inventaire complet (physique et virtuel fusionné) dans le rapport de l'inventaire du bâtiment
- Mise à jour de la présentation des informations sur la gauche du plan
    - Déplacement des icones de navigation sur la gauche
    - Les dimensions et indicateurs sont disponible via l'accordéon sous l'élément
    - Possiblité de les ouvrir ou refermer tous en même temps
- Réajustement des taux et ratios sur les dimensions des bâtiments

## 18 Août 2022 - v3.3.96  ##

- Ajout d'une aide pour les rôles dans Surfy permettant de faire un rappel des rôles et des fonctionnalités associés
- Ajout du rapport des calques d'analyse des espaces par bâtiment
- Ouverture du fichier de sauvegarde global

## 13 Août 2022 - v3.3.92  ##

- Mise à jour de l'interface avec Z#bre permettant la synchronisation de plusieurs bâtiments
- Rajout de nouvelles icônes de sécurité

## 26 Juillet 2022 - v3.3.90  ##

- Ajout des affectations de pièce dans la matrice de transfert dans son onglet dédié et import des affectations de pièces depuis la matrice dans la page d'import de la matrice des transfert des espaces depuis les affectations de pièces

## 25 Juillet 2022 - v3.3.89  ##

- Amélioration de la qualité des rendus de l'option "Copie d'écran sans légende"

## 23 Juillet 2022 - v3.3.88  ##

- Améliorations de la navigation du plan 3D de l'étage et du bâtiment
- Introduction d'un nouveau menu de navigation disponible depuis la photo de l'utilisateur
- Tri des scenarios par ordre de création (dérnier crée en premier dans la liste)
- Ajout d'un filtre sur les noms pour la sélection des postes de travail depuis le dialogue de sélection des postes de travail
- Ajout d'animations dans les zooms du plan 2d
- Quadrillage du plan uniquement disponible en mode edition du plan 2d
- Conservation de la vision du plan dans les plans en 2d.
    - Les modifications effectuées après avoir changer la vision du plan ne sont pas sauvegardées
- Ajout d'une option permettant de déplacer une personne affecté à un poste de travail à la pièce du poste de travail depuis la vue des affectations d'une pièce
    - Nécessite un rafraichissement de la page
- Simplification et agrandissement de l'info-bulle des postes de travail pour lire plus facilement les affectations
- Copie des identifiants des objets identique à la comparaison dans l'import
- Affichage via une icone quand une personne est affecté à un bâtiment sans être comptabilisé dans la fiche de la personne
- Mise à jour de la fiche des postes de travail
    - Ouverture de la fiche des personnes en cliquant sur la photo depuis le plan
    - Zoom sur le poste de travail sur le plan depuis la liste des postes de travail
- Rajout des ratios des postes de travail en flex comme indicateur
- Remise en place du zoom au chargement de l'editeur de type d'objets et de type de postes de travail

## 26 Juin 2022 - v3.3.81  ##

- Création de l'export des données et des images vers Sharingcloud
- Remplacement de l'affichage en 3D de l'étage incluant les formes 3d
- Ajout d'une option permettant de voir les informations d'une personne depuis la barre latérale accessible depuis les options d'une personne
- Recentrage des positions des postes de travail en fonction du centre de l'espace occupé au sol
- Inventaire
    - Ajout d'un onglet contenant l'inventaire virtuel dans le rapport de l'inventaire du bâtiment
    - Tri par ordre des niveaux des étages dans l'inventaire en PDF
- Changement du comportement du zoom in/out dans le plan pour rester centrer sur les formes selectionnées
- Amélioration de la rotation des postes de travail et objets depuis le plan 2d
- Réajustement des taux de foisonnement des dimensions d'analyse, organisations et types de pièces

## 12 Mai 2022 - v3.3.73  ##

- Ajout du service et de la direction dans le rapport de qualité des données des personnes non affecté à un poste de travail mais étant dans un bâtiment

## 05 Mai 2022 - v3.3.70  ##

- Ajout de la structure du bâtiment
- Intégration de la structure du bâtiment dans les plans 3d
- Amélioration de l'ergonomie de la création des pièces et des types d'objets
- Chargement des modèles 3D des types d'objets

## 23 Avril 2022 - v3.3.67 ##

- Ajout de l'entreprise de la personne pour la gestion de l'occupation des prestataires de service

## 19 Avril 2022 - v3.3.63 ##

- Utilisation d'une taille relative pour les textes et cercles dans la création de polygones

## 17 Avril 2022 - v3.3.62 ##

- La mise à jour des calques d'analyse de l'espace depuis le plan nécessite que les données de l'espace soient au préalable sauvegardées.
- Les scénarios ne copient plus les clés externes des bâtiments
- Copier l'url d'une image dans les listes et la vue simple
- Qualité des données
    - Export en excel de la selection des tableaux de qualité des données
    - Rapport de qualité des données des personnes pour les personnes qui ont une date de fin de contrat après aujourd'hui et qui sont affectées à un poste de travail
- Ajout de la suppression dans entités dans le cadre d'import des données RH depuis SAP SF et Talentsoft

## 22 Mars 2022 - v3.3.58 ##

- Ajout de la liste des nouveautés depuis le profil de l'utilisateur

## 22 Mars 2022 - v3.3.57 ##

- Fermeture de la barre de recherche quand on clique en dehors de la zone de recherche
- Mise à jour des textes pour associer des entités
    - Par exemple "Créer et associer une affectation au poste de travail" devient "Créer une affectation au poste de travail"
    - Suppression de l'onglet "Associer une affectation au poste de travail" quand ce n'est pas pertinent
- Fix du comportement de la rotation en 3D (Arrêt et rafraichissement)

## 20 Mars 2022 - v3.3.55 ##

- Rajout d'une options permettant de supprimer les couleurs des objets sur le plan
- Rajout d'une option de filtre permettant de colorier les postes de travail en fonction du profil de sécurité de la personne sur le plan 2d
- Possiblité de rajouter en texte sur le plan :
    - Organisations des personnes
    - Centre de coût des personnes
    - Statut de sécurité des personnes
    - Organisations des postes de travail


## 13 Mars 2022 - v3.3.54 ##

- Mise à jour du comportement de la barre de recherche globale
    - Conserve la recherche, mais ferme la fenêtre des résultats

## 10 Mars 2022 - v3.3.50 ##

- Création de la fiche de la personne, lien via la recherche
- Ajout du nombre d'affectations au batiment dans la somme des affectations du batiment
- Message explicite dans les entity dialog quand aucune entité n'est trouvée
- Remise en place de la légende dans les exports en image

## 5 Mars 2022 - v3.3.43 ##

- Afficher les images via le serveur de Surfy en option par plateforme. Configurable depuis la page de l'entreprise.
- Ajouter une option permettant d'effacer les filtres enregistrés
- Les distances et nombre decimaux peuvent être enregistrés avec des valeurs de décimale contenant des 0 comme 5,0004
- Mise en place de tooltips sur la carte google pour les emplacements avec plusieurs batiments
- Ajout de l'authentification entreprise via OKTA
- Redirection automatique de la page avec la liste des entreprises si il y a seulement une entreprise
- Possibilité de mettre en place des règles pour l'authentification (automatiquement associer des utilisateurs à une plateforme avec des rôles et des rôles de contenu lors de l'inscription)
- Gestion du déplacement des textes dans les options des rôles
- Sauvegarde des filtres sur les entités associées depuis les pages d'édition (par exemple organisations des pièces)
- Export des icones surfy dans les images
- Supprimer ou retirer l'échelle depuis le plan

## 26 Février 2022 - v3.3.38 ##

- Les formats d'import excel acceptent maintenant les noms du schema dans les titre par exemple "person:code" à la place de "Matricule (person)"
- Ajout de l'italien comme langue
- Mise en place d'un menu dédié aux qualités de données et un nouveau rapport de qualité des données pour les personnes affectées uniquement à un bâtiment
- Mise en place de la sélection des propriétés dans les tableaux (pages de type liste)
- Import des personnes à bâtiment dans import sap sf
- Il est maintenant possible de naviguer à plus de 5 entités pour les objets associés depuis une page de visualisation d'entité par défaut

## 13 Février 2022 - v3.3.38 ##

- Mise en place d’un onglet dédié aux qualités de données afin de filtrer :
    - les Personnes affectées uniquement à un bâtiment
    - les Types de postes de travail non utilisés
    - les Types d’objets non utilisés
- Sélection des champs dans les filtres des listes et sorties Excel correspondantes.
- Mémorisation des filtres dans les listes.
- Possibilité d’associer une personne à un bâtiment.
- Ajout d’une 2eme confirmation pour la suppression des bâtiments, étages et pièces.
- La hauteur des objets est maintenant respectée dans la vue 3D Etage.
- Mémorisation de la recherche pour l’ajout de postes de travail ou d’objets.

