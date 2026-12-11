---
description: "Trouvez plus vite le bon type d'indisponibilité, en choisissant d'abord son groupe."
---

# Choisir le type d'indisponibilité par groupe

## Vue d'ensemble

Lorsque vous déclarez une indisponibilité, la liste des types peut être longue. Le formulaire de demande demande désormais d'abord un **Groupe concerné**. La liste des types n'affiche alors que les types de ce groupe. Les groupes proviennent du back-office.

## Avant de commencer

* Votre administrateur a défini le groupe de chaque type d'indisponibilité. Consultez [Configuration des groupes d'indisponibilités](../../configuration/unavailability-groups-setup.md).
* Vous savez comment ouvrir vos indisponibilités. Consultez [Indisponibilités](README.md).

## Déclarer une indisponibilité avec un groupe

1. Dans la barre de navigation, appuyez sur l'icône **Menu**, puis appuyez sur **Indisponibilités**.

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-menu.png" alt="Menu" width="300"><figcaption><p>Menu</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-list-empty.png" alt="Liste des indisponibilités" width="300"><figcaption><p>Page Indisponibilités</p></figcaption></figure>

2. Appuyez sur le bouton plus en bas à droite. La page **Nouvelle demande** s'ouvre.

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-new-request.png" alt="Nouvelle demande" width="300"><figcaption><p>Nouvelle demande</p></figcaption></figure>

3. Appuyez sur **Groupe concerné**. La liste affiche les groupes, par exemple **Absence**, **Personnel**, **Opération interne** et **Non affecté**.

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-groups.png" alt="Groupes" width="300"><figcaption><p>Liste des groupes</p></figcaption></figure>

4. Sélectionnez un groupe. Un champ **Type d'indisponibilité** apparaît en dessous.
5. Appuyez sur **Type d'indisponibilité**. La liste n'affiche que les types du groupe que vous avez sélectionné.

| Groupe | Types dans l'exemple |
| ------ | -------------------- |
| **Absence** | Congés payés, Unscheduled Absence |
| **Opération interne** | Formation, Réunion |
| **Personnel** | Family Emergency, Medical appointment |
| **Non affecté** | Les types qui n'ont pas de groupe, par exemple No Default location but Location required, Passage au dépôt et RTT |

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-absence-types.png" alt="Types du groupe Absence" width="300"><figcaption><p>Types du groupe Absence</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-internal-types.png" alt="Types du groupe Opération interne" width="300"><figcaption><p>Types du groupe Opération interne</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-personal-types.png" alt="Types du groupe Personnel" width="300"><figcaption><p>Types du groupe Personnel</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-unassigned-types.png" alt="Types sans groupe" width="300"><figcaption><p>Types du groupe Non affecté</p></figcaption></figure>

6. Sélectionnez le type, par exemple **Congés payés**.
7. Renseignez la date, les heures et le commentaire, comme décrit dans [Déclarer une indisponibilité](declare-an-unavailability.md).

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-filled.png" alt="Demande renseignée" width="300"><figcaption><p>Demande renseignée</p></figcaption></figure>

8. Appuyez sur **Déclarer**. Attendez **Envoi de la demande en cours**, puis **Envoyée avec succès**.

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-sending.png" alt="Envoi de la demande en cours" width="300"><figcaption><p>Envoi de la demande en cours</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nfs-mobile-unavcat-sent.png" alt="Envoyée avec succès" width="300"><figcaption><p>Envoyée avec succès</p></figcaption></figure>

Pour changer le groupe, appuyez de nouveau sur **Groupe concerné** et sélectionnez-en un autre. La liste des types change en conséquence, et vous devez sélectionner de nouveau un type.

{% hint style="info" %}
Le bouton est **Déclarer** pour un type qui ne nécessite aucune validation. Pour un type que votre planificateur doit valider, le bouton est **Envoyer la demande**, et l'indisponibilité est créée avec le statut **Demandée**.
{% endhint %}

<!-- REVIEW: cette fonctionnalité est prévue pour la prochaine version de l'application. Confirmer la version, et confirmer le libellé du bouton pour un type qui nécessite une validation. -->

## Rubriques associées

* [Déclarer une indisponibilité](declare-an-unavailability.md)
* [Indisponibilités](README.md)
* [Configuration des groupes d'indisponibilités](../../configuration/unavailability-groups-setup.md)
