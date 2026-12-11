---
description: "Autorisez les utilisateurs terrain à déplacer une intervention, et affichez-leur les raisons lorsqu'un déplacement est refusé."
---

# Configuration du déplacement d'intervention

## Vue d'ensemble

Deux paramètres de **otmobile.settings** contrôlent le déplacement d'une intervention.

| Paramètre | Description dans le back-office | Effet |
| ------- | ------------------------------ | ------ |
| **canMoveAppointment** | Is it possible to move an appointment? | **true** : les actions rapides d'une intervention proposent **Déplacer l'intervention**. |
| **canImposeEvent** | Is it possible to call the imposeEvent WS to force an appointment with violated constraints? | **true** : lorsqu'un déplacement est refusé, l'application liste les raisons et propose **Forcer** et **Ignorer**. **false** : l'application indique seulement qu'aucun créneau n'est disponible et propose de rechercher les créneaux disponibles. |

{% hint style="info" %}
**canImposeEvent** n'a d'effet que lorsque **canMoveAppointment** vaut **true**. Tant que **canImposeEvent** est désactivé, l'ancien déplacement est utilisé.
{% endhint %}

Voir [Déplacer une intervention](../main-actions/move-an-intervention.md).

## Avant de commencer

* Vous avez accès au module **Administration**. Voir [Paramètres d'application pour NFS Mobile](application-settings.md).
* Vous savez que les paramètres s'appliquent à tous les utilisateurs de l'application.

## Activer le déplacement

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres d'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**.
3. Recherchez **canMoveAppointment** et activez l'interrupteur.
4. Pour afficher les raisons et le choix **Forcer**, recherchez **canImposeEvent** et activez l'interrupteur.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-settings.png" alt="Paramètres canImposeEvent et canMoveAppointment" width="500"><figcaption><p><strong>canImposeEvent</strong> et <strong>canMoveAppointment</strong></p></figcaption></figure>

5. Cliquez sur **Enregistrer**, puis demandez aux utilisateurs de se déconnecter et de se reconnecter.

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, ouvrez l'**Agenda**.
2. Appuyez longuement sur une intervention.
3. Vérifiez que **Déplacer l'intervention** figure dans les actions rapides.
4. Choisissez une date et une heure que le planning n'autorise pas. Vérifiez que **Déplacement refusé** liste les raisons, avec **Forcer** et **Ignorer**.

<!-- REVIEW : confirmer si les utilisateurs doivent se déconnecter et se reconnecter après la modification, et quel service du back-office (imposeEvent) l'application appelle lorsque l'utilisateur appuie sur Forcer. -->

## Rubriques associées

* [Déplacer une intervention](../main-actions/move-an-intervention.md)
* [Configuration de l'échange](swap-interventions-setup.md)
* [Paramètres d'application pour NFS Mobile](application-settings.md)
* [Paramètres de planification et d'indisponibilité](planning-and-unavailability-settings.md)
