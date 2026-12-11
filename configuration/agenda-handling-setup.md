---
description: "Choisissez quels champs supplémentaires d'un rendez-vous apparaissent sur les interventions de l'agenda."
---

# Configuration de l'affichage dans l'agenda

## Vue d'ensemble

La fiche de rendez-vous de NFS Mobile affiche les éléments de données du rendez-vous, tels que les fillers, les quantités, les champs logiques et les dates, selon leur valeur **informationHandling**. La valeur **agendaHandling** d'un élément de données fait de même pour l'agenda : lorsqu'elle est différente de invisible, l'élément apparaît sur les interventions de l'agenda. Voir [Voir les champs supplémentaires dans l'agenda](../main-actions/extra-fields-in-the-agenda.md).

| agendaHandling | Dans l'agenda |
| -------------- | ------------- |
| **unvisible** | L'élément n'est pas affiché. |
| **writable** | L'élément est affiché. |
| **readonly** | L'élément est affiché. |
| **mandatory** | L'élément est affiché. |

## Avant de commencer

* Vous avez accès au module **Administration**. Voir [Paramètres d'application pour NFS Mobile](application-settings.md).

## Afficher un champ dans l'agenda

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres d'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings.dataItems**.
3. Recherchez l'élément de données que vous voulez afficher, par exemple le filler de date.
4. Définissez **agendaHandling** sur **writable**, **readonly** ou **mandatory**. Pour masquer de nouveau l'élément, définissez-le sur **unvisible**.
5. Répétez l'opération pour chaque élément de données que vous voulez afficher, puis cliquez sur **Enregistrer**.
6. Dans NFS Mobile, actualisez vos données. Voir [Actualiser vos données](../main-actions/refresh-your-data.md).

{% hint style="info" %}
Les valeurs **unvisible**, **writable**, **readonly** et **mandatory** sont celles que NFS utilise déjà pour les autres paramètres de gestion. Leurs noms sont conservés pour la compatibilité avec les configurations existantes.
{% endhint %}

<!-- REVIEW : la démonstration ne montre que brièvement l'écran des éléments de données. Confirmer le chemin exact dans le module Administration et le nom exact de chaque élément de données. -->

## Rubriques associées

* [Voir les champs supplémentaires dans l'agenda](../main-actions/extra-fields-in-the-agenda.md)
* [Paramètres de planification et d'indisponibilité](planning-and-unavailability-settings.md)
* [Paramètres d'application pour NFS Mobile](application-settings.md)