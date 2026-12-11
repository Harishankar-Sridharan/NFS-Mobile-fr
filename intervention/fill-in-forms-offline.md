---
description: "Ouvrez, remplissez et mettez à jour des formulaires d'enquête à tout moment de l'intervention, même lorsque votre appareil n'a pas de réseau."
---

# Remplir des formulaires d'enquête hors ligne

## Vue d'ensemble

Certains rapports d'une intervention sont des formulaires d'enquête. Ils comportent plusieurs pages et types de champs, tels que des choix, un envoi de fichier, une liste, une date et une signature. Deux améliorations les rendent plus faciles à utiliser sur le terrain :

* Vous pouvez ouvrir et remplir les formulaires d'enquête **avant de démarrer** l'intervention. Auparavant, vous deviez d'abord la démarrer.
* Les formulaires fonctionnent **hors ligne**. Vous pouvez les ouvrir, les remplir et les terminer sans réseau. Les données sont envoyées lors de la synchronisation.

Vous pouvez aussi rouvrir un formulaire que vous avez terminé et modifier ses valeurs.

## Avant de commencer

* Vos rapports sont dans votre appareil. Actualisez vos données lorsque vous avez un réseau. Voir [Actualiser vos données](../main-actions/refresh-your-data.md).
* L'application est autorisée à accéder aux photos de votre appareil, si un formulaire comporte un champ d'envoi de fichier.

## Ouvrir les formulaires d'enquête

Lorsque votre appareil est hors ligne, l'application affiche un bandeau jaune : **Vous êtes hors ligne. Aucune interaction ne sera perdue**.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-intervention-waiting.png" alt="Intervention ouverte hors ligne" width="300"><figcaption><p>Intervention ouverte hors ligne</p></figcaption></figure>

1. Ouvrez l'intervention. Elle peut être **En attente**, **Acceptée** ou **En cours**.
2. Appuyez sur **Rapports**.
3. Dans **Sélectionnez le rapport**, appuyez sur un formulaire d'enquête, par exemple **SurveyJs report 1**.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-reports-list.png" alt="Liste des rapports" width="300"><figcaption><p>Liste des rapports</p></figcaption></figure>

## Remplir un formulaire d'enquête

1. Répondez aux questions. Un astérisque rouge indique une question obligatoire.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-survey-form.png" alt="Formulaire d'enquête" width="300"><figcaption><p>Formulaire d'enquête</p></figcaption></figure>

2. Pour un champ d'envoi de fichier, appuyez sur **Sélectionner un fichier**, puis choisissez une image dans votre galerie. Si l'application demande l'accès, appuyez sur **Autoriser**.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-survey-file.png" alt="Formulaire d'enquête avec un envoi de fichier" width="300"><figcaption><p>Champ d'envoi de fichier</p></figcaption></figure>

3. Pour une liste ou une date, appuyez sur le champ et choisissez une valeur.
4. Appuyez sur **Terminer** ou **Suivant** à la fin du formulaire.
5. Le message **Merci d'avoir répondu à l'enquête** s'affiche. Appuyez sur le bouton en forme de flèche verte pour continuer.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-survey-thanks.png" alt="Merci d'avoir répondu à l'enquête" width="300"><figcaption><p>Enquête terminée</p></figcaption></figure>

6. Le formulaire suivant s'ouvre. Répétez les étapes pour chaque formulaire. Pour quitter un formulaire, appuyez sur la flèche de retour.

Lorsqu'un formulaire est terminé, une coche apparaît à côté de lui dans la liste des rapports.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-reports-done.png" alt="Rapports terminés" width="300"><figcaption><p>Rapports avec une coche</p></figcaption></figure>

## Terminer les formulaires à tout moment

Vous pouvez réaliser les étapes de l'intervention dans l'ordre qui vous convient. Dans la démo, deux formulaires sont terminés avant d'accepter l'intervention, deux avant de la démarrer, et le dernier avant de la terminer.

1. Terminez certains formulaires pendant que l'intervention est **En attente**.
2. Acceptez l'intervention. Voir [Accepter une intervention](../main-actions/calendar.md#accepter-une-intervention).

<figure><img src="../.gitbook/assets/nfs-mobile-offline-accept-confirm.png" alt="Accepter l'intervention" width="300"><figcaption><p>Accepter l'intervention, hors ligne</p></figcaption></figure>

3. Terminez d'autres formulaires.
4. Démarrez l'intervention. Voir [Démarrer une intervention](start-an-intervention.md).
5. Terminez le dernier formulaire, puis terminez l'intervention.

## Modifier un formulaire terminé

1. Dans la liste des rapports, appuyez sur un formulaire doté d'une coche.
2. Modifiez les valeurs.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-survey-modify.png" alt="Formulaire rouvert pour le modifier" width="300"><figcaption><p>Formulaire rouvert pour le modifier</p></figcaption></figure>

3. Appuyez sur **Terminer**.

Les nouvelles valeurs remplacent les précédentes.

## Terminer l'intervention hors ligne

1. Remplissez le rapport, prenez les photos et faites signer l'intervention, comme d'habitude. Voir [Remplir le rapport](report.md) et [Faire signer une intervention](sign-an-intervention/README.md).
2. Appuyez sur **Terminer**, puis sur **Confirmer**.
3. Le message **En attente d'une connexion réseau** s'affiche. L'intervention est **Terminée** dans l'application, et les données sont conservées dans votre appareil.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-completed.png" alt="Intervention terminée hors ligne" width="300"><figcaption><p>Intervention terminée hors ligne</p></figcaption></figure>

## Envoyer les données lorsque vous avez un réseau

1. Lorsque votre appareil est de nouveau connecté, revenez au tableau de bord.
2. Appuyez sur l'icône de synchronisation. Le message **Synchronisation en cours** s'affiche.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-sync-progress.png" alt="Synchronisation en cours" width="300"><figcaption><p>Synchronisation en cours</p></figcaption></figure>

3. Attendez le message **Synchronisation réussie**.

<figure><img src="../.gitbook/assets/nfs-mobile-offline-sync-success.png" alt="Synchronisation réussie" width="300"><figcaption><p>Synchronisation réussie</p></figcaption></figure>

{% hint style="warning" %}
Les données que vous avez saisies hors ligne ne sont envoyées à NFS que lorsque vous synchronisez. Ne videz pas le cache avant de synchroniser. Voir [Actualiser vos données](../main-actions/refresh-your-data.md).
{% endhint %}

Dans NFS, le rendez-vous est **Terminé** et les réponses de chaque formulaire d'enquête sont enregistrées, avec les dernières valeurs que vous avez saisies.

<!-- REVIEW : l'équipe a demandé de revenir directement à la liste des rapports après la fin d'un formulaire, sans la page de remerciement. Confirmez si cela a été fait. L'indicateur d'obligation des questions n'est pas encore envoyé à l'application, selon le présentateur. Confirmez le comportement de la synchronisation après une longue période hors ligne et si la liste des interventions est également mise à jour. -->

## Rubriques associées

* [Remplir le rapport](report.md)
* [Démarrer une intervention](start-an-intervention.md)
* [Actualiser vos données](../main-actions/refresh-your-data.md)
* [Terminer une intervention](finish-an-intervention.md)
