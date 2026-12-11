---
description: "Proposez ou exigez la vérification de photo par IA avant la fin d'une intervention, et définissez le nombre de tentatives."
---

# Configuration de la vérification de photo par IA

## Vue d'ensemble

Deux paramètres de **otmobile.settings** contrôlent la vérification de photo par IA. Voir [Vérifier votre travail avec la vérification de photo par IA](../intervention/ai-photo-verification.md).

| Paramètre | Description dans le back-office | Effet |
| --------- | ------------------------------- | ----- |
| **canUseAIVerification** | Is it possible to use the missions AI verification? | **true** : l'application propose la vérification de photo avant la fin d'une intervention. **false** : l'application ne la propose pas. |
| **needAIVerification** | Does the missions should be verified by AI? | **true** : la vérification est obligatoire. La page **Vérification de la photo** s'ouvre automatiquement quand l'utilisateur appuie sur **Terminer**. **false** : l'application demande à l'utilisateur s'il veut la lancer. |

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-settings.png" alt="Paramètres canUseAIVerification et needAIVerification" width="500"><figcaption><p><strong>canUseAIVerification</strong> et <strong>needAIVerification</strong></p></figcaption></figure>

Le nombre de tentatives avant l'examen est défini par la configuration du back-office **aiVerificationRejectionThreshold**. Quand l'application ne la reçoit pas, elle utilise **3**.

## Avant de commencer

* Vous avez accès au module **Administration**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
* Le service de vérification par IA est disponible pour votre environnement.
* Les interventions ont une photo de signalement.
* Vous savez que les paramètres s'appliquent à tous les utilisateurs de l'application.

## Activer la vérification

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**.
3. Trouvez **canUseAIVerification** et activez l'interrupteur.
4. Pour rendre la vérification obligatoire, activez **needAIVerification**. Pour laisser l'utilisateur choisir, laissez-le désactivé.
5. Cliquez sur **Enregistrer**, puis demandez aux utilisateurs de se déconnecter et de se reconnecter.

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, ouvrez une intervention en cours et appuyez sur **Terminer**.
2. Avec **needAIVerification** activé, vérifiez que la page **Vérification de la photo** s'ouvre.
3. Avec **needAIVerification** désactivé, vérifiez que le message **La vérification de photo est disponible** s'affiche, avec **Confirmer** et **Annuler**.

{% hint style="info" %}
**needAIVerification** n'a d'effet que lorsque **canUseAIVerification** vaut **true**.
{% endhint %}

<!-- REVIEW: confirmer le nom et l'emplacement des paramètres du service d'IA (son URL et sa clé) et du seuil de rejet, si la fonction est réservée à certains clients et pour quel back-office, et comment le nouveau statut Arbitrage est géré par NFS. Dans la démo, le back-office rejette la demande qui définit Arbitrage, car le statut n'est pas encore pris en charge. -->

## Rubriques associées

* [Vérifier votre travail avec la vérification de photo par IA](../intervention/ai-photo-verification.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Paramètres des interventions et des rapports](intervention-and-report-settings.md)
