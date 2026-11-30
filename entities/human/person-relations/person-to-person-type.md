---
search_rank: 0.5
sidebar_key: person-to-person-type
sidebar_label: "Type de relation entre personnes"
---

# Type de relation entre personnes
<ObjectTypeMenuBreadcrumb code="personToPersonType" />
<!--- THIS FILE IS GENERATED PLEASE DO NOT EDIT IT DIRECTLY --->

Un type de relation entre personnes définit les différents types de liens qui peuvent exister entre les personnes

<OH code="personToPersonType"/>




## Propriétés obligatoires {#properties-mandatory}
    
### Relation inverse {#label-backward}

La définition de la relation dans le sens inverse du sens naturel, par exemple entre un père et son fils, la définition inverse du sens naturel est 'est le fils de'

*Nom technique:* ```labelBackward```
<PH code="personToPersonType:labelBackward"/>

### Relation naturelle [en avant] {#label-forward}

La définition de la relation dans le sens naturel, par exemple entre un père et son fils, la définition naturelle est 'est le père de'

*Nom technique:* ```labelForward```
<PH code="personToPersonType:labelForward"/>

    


## Propriétés de base {#properties-base}
    
### Code {#code}



*Nom technique:* ```code```
<PH code="personToPersonType:code"/>

### Orientation hiérarchique {#hierarchy-orientation}

Indique si ce type de relation forme une hiérarchie managériale et dans quel sens se trouve le supérieur (source ou cible).

*Nom technique:* ```hierarchyOrientation```
<PH code="personToPersonType:hierarchyOrientation"/>

    



## Entités associées (liste) {#properties-has-many}

### Relations personne à personne {#person-to-people}

Une relation personne à personne permet de définir les liens hiérarchiques ou organisationnels entre les personnes

*Nom technique:* ```personToPeople```
<PH code="personToPersonType:personToPeople"/>




