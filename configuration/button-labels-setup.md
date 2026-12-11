---
description: "Renommez les boutons d'une intervention, en anglais, français et italien, avec les clés de libellé des propriétés mobiles."
---

# Configuration des libellés de boutons

## Vue d'ensemble

Chaque étape d'une intervention a des boutons, comme **Accepter**, **Refuser** ou **Commencer**. Vous pouvez leur donner d'autres libellés pour votre entreprise. NFS Mobile les affiche à la place des libellés par défaut. Voir [Libellés de boutons de rendez-vous personnalisés](../intervention/customized-button-labels.md).

## Les clés de libellé

Chaque libellé a une clé de ressource. Ne modifiez que la valeur après le signe égal. Ne renommez pas et ne supprimez pas la clé.

| Clé de ressource | Bouton |
| ---------------- | ------ |
| `otmobile.customizable.label.intervention_accept_button` | Accepter |
| `otmobile.customizable.label.intervention_refuse_button` | Refuser |
| `otmobile.customizable.label.intervention_begin_button` | Commencer |
| `otmobile.customizable.label.intervention_abandon_button` | Abandonner |
| `otmobile.customizable.label.intervention_finish_button` | Clôturer |
| `otmobile.customizable.label.intervention_start_undo_button` | Annuler, après le démarrage |
| `otmobile.customizable.label.intervention_start_again_button` | Redémarrer |
| `otmobile.customizable.label.intervention_plan_button` | Planifier |

## Avant de commencer

* Vous pouvez modifier les fichiers de propriétés de l'application mobile sur le serveur NFS.
* Vous connaissez les libellés que vous souhaitez, dans chaque langue.

## Modifier les libellés

1. Ouvrez le fichier `otmobile.properties`. Il contient les libellés en anglais.
2. Trouvez les clés `otmobile.customizable.label...`.
3. Remplacez la valeur, par exemple `Confirm` pour le bouton d'acceptation et `Complete` pour le bouton de fin.
4. Pour une autre langue, modifiez le fichier de cette langue de la même façon, par exemple `otmobile_fr.properties` pour le français et `otmobile_it.properties` pour l'italien, avec les mêmes clés.
5. Enregistrez les fichiers.
6. Demandez aux utilisateurs de se déconnecter et de se reconnecter.

{% hint style="info" %}
L'application reçoit les libellés dans la langue de l'appareil quand l'utilisateur se connecte. Un utilisateur qui change la langue de l'appareil doit se reconnecter pour obtenir les libellés de cette langue.
{% endhint %}

## Modifier le libellé d'un statut

La même méthode modifie le libellé d'un statut, comme **Accepté**. Utilisez la clé de localisation de ce statut à la place de la clé d'un bouton.

<!-- REVIEW: la démo montre le fichier de propriétés mais ne nomme ni le dossier ni le chemin du fichier sur le serveur, ni la clé du statut Accepté. Les indiquer, ainsi que la liste complète des libellés modifiables, que l'équipe prévoit d'extraire du code source. -->

## Rubriques associées

* [Libellés de boutons de rendez-vous personnalisés](../intervention/customized-button-labels.md)
* [Paramètres des interventions et des rapports](intervention-and-report-settings.md)