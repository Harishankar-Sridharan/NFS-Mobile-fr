---
description: "Activez l'historique des interventions et définissez le nombre maximal de résultats et le nombre de jours passés."
---

# Configuration de l'historique

## Vue d'ensemble

Des paramètres de **otmobile.settings** contrôlent l'historique des interventions.

| Paramètre | Description dans le back-office | Effet |
| --------- | ------------------------------- | ----- |
| **canSearchMissionEvents** | Est-il possible d'appeler le WS searchMissionEvents pour rechercher les événements de mission (interventions passées) ? | **true** : **Historique**, **Historique des interventions** et **Historique client** sont proposés dans les menus. **false** : les trois entrées sont masquées. |
| Nombre maximal de résultats de la recherche | Le nombre maximal d'interventions que le back-office envoie à l'application. | Limite la taille de la liste. |
| Plage de dates de la recherche | Les jours passés et les jours futurs que le back-office peut rechercher, séparés par un point-virgule. | Définit jusqu'où un utilisateur peut remonter dans sa recherche. |

<!-- REVIEW: confirmer les noms exacts du paramètre du nombre maximal de résultats et du paramètre de la plage de dates (la démo les appelle le nombre maximal de résultats et la plage de dates de la recherche d'événements de mission). -->

La plage de dates a deux valeurs séparées par un point-virgule : le nombre de jours passés, puis le nombre de jours futurs. Par exemple, **15;0** permet à l'application de rechercher les 15 derniers jours et aucun jour futur. Une valeur telle que **-8;8** signifie 8 jours passés et 8 jours futurs.

{% hint style="info" %}
L'historique n'utilise que la première valeur, les jours passés, et ignore la seconde. Ce paramètre contrôle aussi d'autres recherches du back-office, pas seulement l'historique.
{% endhint %}

| Valeur de la plage de dates | Ce que voit l'utilisateur |
| --------------------------- | ------------------------- |
| Jours passés de 15 ou moins (par défaut **15;0**) | L'utilisateur ne peut pas choisir une date antérieure à 15 jours, et **30 derniers jours** n'est pas proposé. |
| Un nombre de jours passés plus élevé | **30 derniers jours** est proposé dès que la plage le permet. |
| Vide | L'application utilise 30 jours passés, et **30 derniers jours** est proposé. |

Voir [Consulter l'historique des interventions](../main-actions/view-history.md).

## Avant de commencer

* Vous avez accès au module **Administration**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
* Vous savez que les paramètres s'appliquent à tous les utilisateurs de l'application.

## Activer l'historique

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**.
3. Recherchez **canSearchMissionEvents** et activez le commutateur.

<figure><img src="../.gitbook/assets/nfs-mobile-history-setting.png" alt="Paramètre canSearchMissionEvents" width="500"><figcaption><p><strong>canSearchMissionEvents</strong></p></figcaption></figure>

4. Définissez le nombre maximal de résultats et la plage de dates si les valeurs par défaut ne vous conviennent pas.
5. Cliquez sur **Enregistrer**.

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, ouvrez le menu et vérifiez que **Historique** s'y trouve.
2. Ouvrez un client et vérifiez que **Historique des interventions** figure dans son menu.
3. Ouvrez **Historique**, appuyez sur la période, et vérifiez que vous ne pouvez pas choisir une date antérieure à la limite que vous avez définie.

<!-- REVIEW: confirmer si les utilisateurs doivent se déconnecter puis se reconnecter après la modification. -->

## Rubriques associées

* [Consulter l'historique des interventions](../main-actions/view-history.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Paramètres du planning et des indisponibilités](planning-and-unavailability-settings.md)
