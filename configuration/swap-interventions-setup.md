---
description: "Autorisez les utilisateurs terrain à échanger deux interventions de leur agenda."
---

# Configuration de l'échange

## Vue d'ensemble

Le paramètre **canSwapMissions** de **otmobile.settings** active ou désactive l'échange. Sa description est **Is it possible to swap two missions planned for the same technician?**

| Valeur | Effet |
| ------ | ----- |
| **true** | Les actions rapides d'une intervention proposent **Sélectionner pour l'échange**. |
| **false** | L'échange n'est pas proposé. |

Le back-office décide si un échange est possible. Il répond possible, possible avec un forçage, ou impossible. Consultez [Échanger deux interventions](../main-actions/swap-interventions.md).

## Avant de commencer

* Vous avez accès au module **Administration**. Consultez [Paramètres de l'application pour NFS Mobile](application-settings.md).
* Vous savez que l'échange s'applique à tous les utilisateurs de l'application.

## Activer l'échange

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**.
3. Trouvez **canSwapMissions** et activez l'interrupteur.
4. Cliquez sur **Enregistrer**, puis demandez aux utilisateurs de se déconnecter et de se reconnecter.

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, ouvrez l'**Agenda**.
2. Appuyez longuement sur une intervention **Confirmée** ou **Acceptée**.
3. Vérifiez que **Sélectionner pour l'échange** figure dans les actions rapides.

{% hint style="info" %}
Seules les interventions **Confirmées** ou **Acceptées** peuvent être échangées.
{% endhint %}

<!-- REVIEW: la démonstration ne montre que ce paramètre. Confirmer si d'autres paramètres du back-office changent lorsqu'un échange nécessite un forçage, et quels motifs le back-office peut renvoyer. -->

## Rubriques associées

* [Échanger deux interventions](../main-actions/swap-interventions.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Paramètres du planning et des indisponibilités](planning-and-unavailability-settings.md)
