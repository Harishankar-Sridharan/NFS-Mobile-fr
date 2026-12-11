---
description: "Créez une tâche dans l'application, et indiquez la raison lorsque vous terminez une tâche de scan à la main, sans perdre le commentaire de la tâche."
---

# Conserver le commentaire de la tâche lors d'un scan manuel

## Vue d'ensemble

Une tâche de scan est une tâche que vous terminez en scannant son code. Si vous ne pouvez pas la scanner, vous pouvez la terminer à la main. L'application demande alors **Pourquoi scannez-vous manuellement ce code optique ?**, et vous choisissez une raison.

Auparavant, la raison remplaçait le commentaire de la tâche. Désormais, votre administrateur peut conserver le commentaire et enregistrer la raison dans un champ séparé.

## Avant de commencer

* Vous êtes sur la page **Tâches** d'une intervention. Voir [Scanner le code d'une tâche](scan-a-task-code.md).
* Votre administrateur a choisi où la raison est enregistrée. Voir [Configuration du commentaire de tâche](../configuration/task-comment-setup.md).

## Créer une tâche dans l'application

1. Sur la page **Tâches**, appuyez sur le bouton plus en bas de l'écran.
2. Dans **Créer une tâche**, saisissez le **Code optique (QRCode / code-barres)**. Appuyez sur le bouton de scan pour le scanner à la place.

<figure><img src="../.gitbook/assets/nfs-mobile-taskcomment-create.png" alt="Créer une tâche" width="300"><figcaption><p>Créer une tâche</p></figcaption></figure>

3. Saisissez le **Nom de la tâche**, et une **Description** si nécessaire.
4. Dans **Période**, choisissez quand la tâche doit être réalisée : **Avant d'accepter**, **Avant de démarrer** ou **Pendant l'intervention**.

<figure><img src="../.gitbook/assets/nfs-mobile-taskcomment-period.png" alt="Période de la tâche" width="300"><figcaption><p>Période de la tâche</p></figcaption></figure>

5. Facultatif : activez **Réalisée** si la tâche est déjà faite.
6. Saisissez le **Commentaire**.

<figure><img src="../.gitbook/assets/nfs-mobile-taskcomment-comment.png" alt="Commentaire de la tâche" width="300"><figcaption><p>Commentaire de la tâche</p></figcaption></figure>

7. Appuyez sur le bouton d'enregistrement en bas de l'écran. La tâche figure dans la liste, dans sa période.

<figure><img src="../.gitbook/assets/nfs-mobile-taskcomment-tasks.png" alt="Page Tâches" width="300"><figcaption><p>Page Tâches avec la nouvelle tâche</p></figcaption></figure>

Pour modifier le commentaire d'une tâche plus tard, voir [Modifier, réinitialiser ou supprimer une tâche](edit-reset-or-delete-a-task.md).

## Terminer une tâche à la main

1. Appuyez sur **Commencer** pour démarrer l'intervention. Si une tâche n'est pas terminée, l'application vous demande de la scanner.
2. Dans l'avertissement **Tous les codes optiques correspondants doivent être scannés**, lisez la question **Pourquoi scannez-vous manuellement ce code optique ?**.

<figure><img src="../.gitbook/assets/nfs-mobile-taskcomment-reason.png" alt="Raison du scan manuel" width="300"><figcaption><p>Raison du scan manuel</p></figcaption></figure>

3. Sélectionnez une raison :
   * **Impossible d'accéder au code à cause d'un obstacle**
   * **Données inaccessibles**
   * **Données absentes**
4. La tâche est terminée et l'application continue. Une confirmation **Démarrer l'intervention** s'affiche.

<figure><img src="../.gitbook/assets/nfs-mobile-taskcomment-start.png" alt="Démarrer l'intervention" width="300"><figcaption><p>Démarrer l'intervention</p></figcaption></figure>

La même question est posée lorsqu'une tâche de la période **Pendant l'intervention** est terminée à la main.

<figure><img src="../.gitbook/assets/nfs-mobile-taskcomment-during.png" alt="Tâche pendant l'intervention" width="300"><figcaption><p>Une tâche de la période <strong>Pendant l'intervention</strong></p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-taskcomment-reason-during.png" alt="Raison demandée de nouveau" width="300"><figcaption><p>La raison est demandée de nouveau</p></figcaption></figure>

## Ce qui arrive au commentaire

Dans NFS, le commentaire de la tâche et la raison que vous avez choisie sont deux valeurs différentes.

| Paramètre de votre administrateur | Commentaire de la tâche | Raison que vous avez choisie |
| --------------------------------- | ----------------------- | ---------------------------- |
| **Ne pas écraser le commentaire** est activé | Conservé | Enregistrée dans un filler séparé de la tâche |
| **Ne pas écraser le commentaire** est désactivé | Remplacé par la raison | Écrite dans le champ de commentaire |

Ce n'est pas vous qui choisissez. Cela dépend du paramètre. Si vous devez conserver le commentaire, demandez à votre administrateur.

<!-- REVIEW: dans la démo, la raison est enregistrée dans le filler 5 ou le filler 6 lorsque le commentaire est conservé, et dans le filler 3 (le commentaire) lorsque le paramètre est désactivé. L'audio n'est pas clair sur le numéro du filler séparé. Le confirmer, ainsi que le nom du paramètre. -->

## Rubriques associées

* [Scanner le code d'une tâche](scan-a-task-code.md)
* [Démarrer une intervention](start-an-intervention.md)
* [Configuration du commentaire de tâche](../configuration/task-comment-setup.md)
