---
description: "Redémarrez une intervention qui a été abandonnée."
---

# Redémarrer une intervention abandonnée

## Vue d'ensemble

Les interventions abandonnées sont désormais affichées dans votre agenda. Vous pouvez en ouvrir une et la redémarrer depuis l'application. Lorsque vous la redémarrez, son statut passe de **Abandonnée** à **En cours**.

## Avant de commencer

* L'intervention a été abandonnée. Voir [Abandonner une intervention](abandon-an-intervention.md).
* Votre administrateur a configuré le back-office pour envoyer les interventions abandonnées à l'application. Voir [Configuration des missions abandonnées](../configuration/abandoned-missions-setup.md).
* Vos données sont à jour. Voir [Actualiser vos données](../main-actions/refresh-your-data.md).

## Trouver l'intervention abandonnée

1. Dans la barre de navigation en bas de l'écran, appuyez sur l'icône d'agenda.
2. Sélectionnez le jour de l'intervention.
3. Dans la liste du jour, appuyez sur l'intervention abandonnée.

<figure><img src="../.gitbook/assets/nfs-mobile-abandoned-agenda.png" alt="Agenda avec les interventions du jour" width="300"><figcaption><p>Agenda avec les interventions du jour</p></figcaption></figure>

Vous pouvez aussi l'ouvrir depuis la liste **Interventions** du [tableau de bord](../main-actions/main-actions.md).

## Redémarrer l'intervention

1. Sur la page **Intervention**, vérifiez le statut **Abandonnée**. Un bouton vert **Redémarrer** s'affiche en bas de l'écran, à la place de **Commencer** et **Abandonner**.

<figure><img src="../.gitbook/assets/nfs-mobile-abandoned-restart.png" alt="Intervention abandonnée avec le bouton Redémarrer" width="300"><figcaption><p>Intervention abandonnée avec le bouton Redémarrer</p></figcaption></figure>

2. Appuyez sur **Redémarrer**.
3. Si vous avez déjà deux interventions en cours ou plus, un message **Avertissement** les liste et demande **Voulez-vous continuer ?** Appuyez sur **Continuer** pour redémarrer l'intervention, ou sur **Annuler** pour la laisser abandonnée.

<figure><img src="../.gitbook/assets/nfs-mobile-restart-warning.png" alt="Avertissement sur les interventions en cours" width="300"><figcaption><p>Avertissement sur les interventions en cours</p></figcaption></figure>

4. Attendez le message **Intervention démarrée avec succès**. Le statut passe à **En cours**, un chronomètre démarre, et les boutons **Terminer** et **Annuler** s'affichent.

<figure><img src="../.gitbook/assets/nfs-mobile-restart-started.png" alt="Intervention redémarrée" width="300"><figcaption><p>Intervention redémarrée</p></figcaption></figure>

Dans NFS, le statut du rendez-vous passe de **En attente** à **En cours**.

## Terminer l'intervention

Réalisez l'intervention comme d'habitude. Prenez les photos requises, remplissez le rapport, faites-le signer et terminez l'intervention. Voir [Prendre les photos requises](required-photos.md), [Remplir le rapport](report.md), [Faire signer une intervention](sign-an-intervention/README.md) et [Terminer une intervention](finish-an-intervention.md).

Après l'avoir terminée, actualisez vos données. Le statut du rendez-vous passe à **Réalisé / Terminé**.

## Actualiser quand rien ne change

Si vous actualisez vos données et que l'application affiche **Échec de la requête**, il se peut qu'aucune nouvelle donnée ne soit disponible. Réessayez plus tard.

<!-- REVIEW : pendant la démo, le message Échec de la requête est apparu lorsque l'actualisation n'a rien trouvé de nouveau. L'équipe a suggéré de le remplacer par un message plus clair tel que « aucun nouvel enregistrement ». Confirmez la formulation finale. Confirmez aussi ce que le planificateur voit dans NFS pendant que l'intervention est redémarrée, et si les notes de bordereau d'abandon sont conservées. -->

## Rubriques associées

* [Libellés personnalisés des boutons de rendez-vous](customized-button-labels.md)
* [Abandonner une intervention](abandon-an-intervention.md)
* [Démarrer une intervention](start-an-intervention.md)
* [Configuration des missions abandonnées](../configuration/abandoned-missions-setup.md)
* [Agenda](../main-actions/calendar.md)
