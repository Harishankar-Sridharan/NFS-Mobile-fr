---
description: "Enregistrez le trajet vers une intervention : démarrez-le, mettez-le en pause, reprenez-le et terminez-le, avec la distance et le temps parcourus."
---

# Enregistrer le trajet d'une mission

## Vue d'ensemble

Après avoir accepté une intervention, vous pouvez enregistrer votre trajet pour vous y rendre. L'application mesure la durée et la distance du trajet, pendant que vous naviguez avec une autre application telle que Google Maps ou Waze. Le trajet, avec ses pauses, est envoyé au back-office.

## Avant de commencer

* Vous avez accepté l'intervention.
* Votre administrateur a activé l'enregistrement des trajets. Sinon, le bouton **Démarrer le trajet** n'est pas affiché. Voir [Configuration du trajet de mission](../configuration/mission-travel-setup.md).
* Une application de navigation est installée sur votre appareil.

## Démarrer le trajet

1. Ouvrez l'intervention et acceptez-la. Voir [Démarrer une intervention](start-an-intervention.md).
2. Appuyez sur **Démarrer le trajet**, le bouton en bas de l'écran.

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-start.png" alt="Bouton Démarrer le trajet" width="300"><figcaption><p>Bouton Démarrer le trajet</p></figcaption></figure>

3. L'application demande l'accès à votre position en arrière-plan. Appuyez sur **Changer pour « Toujours autoriser »**.

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-permission.png" alt="Message d'autorisation de localisation" width="300"><figcaption><p>Message d'autorisation de localisation</p></figcaption></figure>

4. Dans les paramètres de votre appareil, choisissez **Toujours autoriser**, puis revenez à l'application.

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-location-all.png" alt="Toujours autoriser" width="300"><figcaption><p>Toujours autoriser</p></figcaption></figure>

5. Si l'application demande à vous envoyer des notifications, appuyez sur **Autoriser**.
6. Lorsque la question **Arrêter d'optimiser l'utilisation de la batterie ?** s'affiche, appuyez sur **Autoriser**. L'application peut alors mesurer votre trajet lorsqu'elle est en arrière-plan.

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-battery.png" alt="Question sur l'optimisation de la batterie" width="300"><figcaption><p>Question sur l'optimisation de la batterie</p></figcaption></figure>

7. Choisissez l'application de navigation, par exemple **Google Maps** ou **Waze**.

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-apps.png" alt="Applications de navigation" width="300"><figcaption><p>Applications de navigation</p></figcaption></figure>

8. L'application de navigation s'ouvre. Démarrez-y votre navigation.

{% hint style="info" %}
Le trajet ne démarre que lorsque vous choisissez une application de navigation. Si vous fermez la liste sans faire de choix, rien ne se passe. L'application ne peut pas lire la distance et la durée depuis l'application de navigation. Elle les mesure donc elle-même avec la position de votre appareil.
{% endhint %}

## Suivre le trajet

Revenez dans NFS Mobile. L'intervention affiche le statut **Trajet en cours**, le temps parcouru, la distance parcourue et l'estimation, par exemple **4.89 km en 14min**. Si l'estimation échoue, un tiret s'affiche.

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-progress.png" alt="Trajet en cours" width="300"><figcaption><p>Trajet en cours</p></figcaption></figure>

Vous pouvez utiliser les autres onglets de l'application et revenir à la page d'accueil pendant votre trajet.

## Mettre le trajet en pause et le reprendre

1. Appuyez sur le bouton de pause, à droite de **Terminer le trajet**. Le statut devient **Trajet en pause**.
2. Lorsque vous voulez continuer, appuyez sur **Reprendre le trajet**. Le statut devient **Trajet repris**.

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-hold.png" alt="Bouton Reprendre le trajet" width="300"><figcaption><p>Bouton Reprendre le trajet</p></figcaption></figure>

Vous pouvez mettre en pause et reprendre autant de fois que nécessaire.

## Terminer le trajet

1. À votre arrivée, revenez dans NFS Mobile.
2. Appuyez sur **Terminer le trajet**. Le statut devient **Trajet terminé**, et les boutons de l'intervention, par exemple **Commencer** et **Abandonner**, s'affichent.

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-completed.png" alt="Trajet terminé" width="300"><figcaption><p>Trajet terminé</p></figcaption></figure>

3. Faites défiler jusqu'aux informations de **Trajet** :

| Information | Description |
| ----------- | ----------- |
| **Durée réelle** | La durée du trajet, hors pauses. |
| **Distance réelle** | La distance que vous avez parcourue. |
| **Vitesse moyenne** | La vitesse moyenne du trajet. |
| **Départ - Arrivée** | Les heures de début et de fin du trajet. |

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-info.png" alt="Informations sur le trajet" width="300"><figcaption><p>Informations sur le trajet</p></figcaption></figure>

{% hint style="warning" %}
Vous ne pouvez pas commencer l'intervention avant d'avoir terminé le trajet. Les boutons **Commencer** et **Abandonner** restent masqués tant que le trajet est en cours, en pause ou repris.
{% endhint %}

## Faire le trajet de plusieurs interventions

Vous pouvez démarrer un trajet pour une autre intervention pendant que le premier trajet est en cours, par exemple lorsque deux interventions concernent le même client. Chaque intervention a son propre statut.

## Statuts du trajet

La légende de l'agenda explique les quatre statuts d'un trajet :

<figure><img src="../.gitbook/assets/nfs-mobile-missiontravel-legend.png" alt="Légende de l'agenda" width="300"><figcaption><p>Légende de l'agenda</p></figcaption></figure>

| Statut | Description |
| ------ | ----------- |
| **Trajet en cours** | Le trajet a démarré. |
| **Trajet en pause** | Vous avez mis le trajet en pause. |
| **Trajet repris** | Vous avez repris un trajet en pause. |
| **Trajet terminé** | Vous avez terminé le trajet. |

## Dans le back-office

Le statut et la durée du trajet sont mis à jour dans le back-office lorsque vous démarrez, mettez en pause, reprenez et terminez le trajet. La fiche du rendez-vous affiche la durée réelle, arrondie à la minute supérieure, et la distance en mètres. Chaque partie du trajet, entre un démarrage ou une reprise et une pause ou une fin, est enregistrée avec ses heures.

<!-- REVIEW : confirmez les noms des boutons et des statuts dans chaque langue, ce qui se passe pour un trajet non terminé lorsque l'intervention est clôturée, et comment la distance est affichée en miles. Dans la démo, l'itinéraire est simulé, la distance de la démo peut donc varier fortement. L'équipe note qu'un utilisateur qui ne choisit pas d'application de navigation n'obtient aucune distance, et qu'un trajet sans navigation pourrait tout de même enregistrer les heures dans une version ultérieure. -->

## Étapes suivantes

* [Démarrer une intervention](start-an-intervention.md)

## Rubriques associées

* [Démarrer une intervention](start-an-intervention.md)
* [Agenda](../main-actions/calendar.md)
* [Envoyer vos journaux de localisation](../main-actions/send-location-logs.md)
* [Configuration du trajet de mission](../configuration/mission-travel-setup.md)