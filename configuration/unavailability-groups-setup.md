---
description: "Regroupez les types d'indisponibilité, afin que les utilisateurs choisissent un groupe avant le type."
---

# Configuration des groupes d'indisponibilité

## Vue d'ensemble

Chaque type d'indisponibilité a un **Nom du groupe**. NFS Mobile lit les noms de groupe de tous les types et construit la liste **Groupe concerné** dans le formulaire de demande. Lorsqu'un utilisateur sélectionne un groupe, l'application ne liste que les types de ce groupe. Les types dont le nom de groupe est vide sont listés sous **Non affecté**. Voir [Choisir le type d'indisponibilité par groupe](../menu/unavailabilities/choose-the-unavailability-type-by-group.md).

## Définir le groupe d'un type

1. Dans le module **Administration**, ouvrez **Type d'indisponibilité**.
2. Ouvrez un type, ou cliquez sur **Créer un type d'indisponibilité**.
3. Dans **Nom du groupe**, saisissez le nom du groupe, par exemple **Absence**, **Personal** ou **Internal Operation**. Utilisez exactement la même orthographe pour les types du même groupe.
4. Enregistrez.

La liste des types d'indisponibilité affiche le **Nom du groupe** de chaque type.

| Type | Nom du groupe |
| ---- | ------------- |
| Congés payés | Absence |
| Unscheduled Absence | Absence |
| Réunion, Formation | Internal Operation |
| Medical appointment, Family Emergency | Personal |
| Types dont le nom de groupe est vide | Apparaissent sous **Non affecté** dans l'application |

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, actualisez vos données. Voir [Actualiser vos données](../main-actions/refresh-your-data.md).
2. Ouvrez **Menu**, puis **Indisponibilités**, puis appuyez sur le bouton plus.
3. Ouvrez **Groupe concerné**. Les groupes que vous avez définis sont listés, et **Non affecté** est ajouté lorsque certains types n'ont pas de groupe.

{% hint style="info" %}
Cette fonctionnalité est prévue dans la prochaine version de l'application. Elle nécessite l'évolution du back-office qui ajoute le nom du groupe.
{% endhint %}

<!-- REVIEW : confirmez le nom du champ dans le back-office (Nom du groupe), la version qui comporte l'évolution, et l'effet d'un type qui nécessite une validation. -->

## Rubriques associées

* [Choisir le type d'indisponibilité par groupe](../menu/unavailabilities/choose-the-unavailability-type-by-group.md)
* [Configuration des jours d'indisponibilité](unavailability-days-setup.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
