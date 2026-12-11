---
description: "Autorisez les utilisateurs terrain à déclarer des indisponibilités, et définissez de combien de jours dans le passé ils peuvent remonter."
---

# Configuration des jours d'indisponibilité

## Vue d'ensemble

Deux paramètres de **otmobile.settings** contrôlent les indisponibilités de NFS Mobile.

| Paramètre | Description |
| --------- | ----------- |
| **canAskUnavailabilities** | Est-il possible de demander des indisponibilités ? Lorsqu'il vaut **true**, l'option **Indisponibilités** est disponible. |
| **numberAllowedDaysAgoToCreateUnavailabilities** | Sur combien de jours dans le passé est-il possible de créer des indisponibilités ? C'est aussi le nombre de jours passés que l'agenda affiche. |

## Définir le nombre de jours passés

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
3. Trouvez **canAskUnavailabilities** et vérifiez que l'interrupteur est sur **true**.
4. Trouvez **numberAllowedDaysAgoToCreateUnavailabilities** et saisissez le nombre de jours, par exemple **21**.

<figure><img src="../.gitbook/assets/nfs-mobile-config-unavailability-days.png" alt="Paramètres d'indisponibilité" width="600"><figcaption><p>Paramètres d'indisponibilité</p></figcaption></figure>

5. Cliquez sur **Enregistrer** en haut à droite de la page.

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, déconnectez-vous puis reconnectez-vous.
2. Ouvrez **Menu**, puis **Indisponibilités**, et appuyez sur le bouton plus.
3. Dans **Période de dates**, ouvrez le calendrier. Vous pouvez sélectionner un jour jusqu'au nombre de jours que vous avez défini, par exemple le 15 janvier si nous sommes le 5 février, avec 21 jours.

Voir [Déclarer une indisponibilité](../menu/unavailabilities/declare-an-unavailability.md).

{% hint style="info" %}
Le même nombre de jours définit jusqu'où l'agenda affiche vos interventions et vos indisponibilités dans le passé. Voir [Voir vos indisponibilités dans l'agenda](../menu/unavailabilities/see-unavailabilities-in-the-agenda.md).
{% endhint %}

<!-- REVIEW: confirmer la valeur par défaut et que la valeur 0 n'autorise que le jour même et le futur. Confirmer le paramètre qui permet à un utilisateur de déclarer une indisponibilité en même temps qu'un rendez-vous, que le présentateur mentionne. -->

## Rubriques associées

* [Déclarer une indisponibilité](../menu/unavailabilities/declare-an-unavailability.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
