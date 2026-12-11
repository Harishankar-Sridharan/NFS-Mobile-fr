---
description: "Terminez une tâche en scannant son code, y compris une tâche dont le code est enregistré lors du scan."
---

# Scanner le code d'une tâche

## Vue d'ensemble

Une intervention peut avoir une liste de tâches à accomplir à certaines étapes : avant d'accepter, avant de démarrer, et pendant l'intervention. Vous terminez une tâche de trois façons : en appuyant dessus, en lisant son badge NFC, ou en scannant son code-barres ou son code QR.

Une tâche de scan a normalement son code défini dans le back-office. Une tâche peut désormais **ne pas avoir encore de code** : le premier scan enregistre le code et l'envoie au back-office.

## Avant de commencer

* Vous avez ouvert l'intervention. Voir [Démarrer une intervention](start-an-intervention.md).
* L'application est autorisée à utiliser l'appareil photo de votre appareil.
* Les tâches sont configurées dans le back-office. Voir [Configuration des tâches de scan](../configuration/scan-task-setup.md).

## Ouvrir les tâches

1. Sur la page **Intervention**, appuyez sur **Tâches**.
2. La page **Tâches** liste les tâches en trois groupes : **Avant d'accepter**, **Avant de démarrer** et **Pendant l'intervention**. Une barre indique combien de tâches sont terminées, par exemple **3 / 5**.

<figure><img src="../.gitbook/assets/nfs-mobile-scantask-list.png" alt="Page Tâches" width="300"><figcaption><p>Page Tâches</p></figcaption></figure>

Une tâche avec une icône de scan à droite est une tâche de scan.

## Terminer une tâche normale

1. Ouvrez le groupe qui contient la tâche, par exemple **Pendant l'intervention**.
2. Appuyez sur la tâche. Une coche verte apparaît.

## Terminer une tâche de scan

1. Appuyez sur la tâche de scan, par exemple **Tâche de scan 4**.
2. L'appareil photo s'ouvre avec le message **Scannez le code**.
3. Dirigez l'appareil photo vers le code-barres ou le code QR, à l'intérieur des coins du cadre.

<figure><img src="../.gitbook/assets/nfs-mobile-scantask-camera.png" alt="Scannez le code" width="300"><figcaption><p>Scannez le code</p></figcaption></figure>

4. Quand le code correspond à celui de la tâche, la tâche est terminée et le compteur augmente.

<figure><img src="../.gitbook/assets/nfs-mobile-scantask-done.png" alt="Tâches terminées" width="300"><figcaption><p>Tâches terminées</p></figcaption></figure>

## Enregistrer le code d'une tâche en le scannant

Quand le code d'une tâche n'est pas connu, la tâche n'a pas encore de code.

1. Appuyez sur la tâche, par exemple **Tâche de scan 5**.
2. Scannez n'importe quel code-barres ou code QR.
3. La tâche est terminée, et le code que vous avez scanné est enregistré avec la tâche.

Dans NFS, le code apparaît dans le champ de la tâche, avec la date et l'heure auxquelles vous l'avez terminée. Actualisez le rendez-vous pour le voir.

{% hint style="info" %}
L'application ne vérifie pas le contenu du code. Elle enregistre exactement ce qu'elle lit. L'équipe étudie des contrôles de base, comme une longueur maximale, mais la bonne règle dépend de votre entreprise.
{% endhint %}

<!-- REVIEW: confirmer le comportement du message de l'appareil photo et de l'étape de fin quand le code scanné ne correspond pas au code d'une tâche qui en a déjà un. La démo ne montre que des codes correspondants et la tâche vide. Confirmer si des contrôles sur la valeur scannée seront ajoutés. -->

## Rubriques associées

* [Modifier, réinitialiser ou supprimer une tâche](edit-reset-or-delete-a-task.md)
* [Conserver le commentaire de la tâche lors d'un scan manuel](task-comment-and-manual-scan.md)
* [Démarrer une intervention](start-an-intervention.md)
* [Scanner ou saisir un numéro de série](scan-a-serial-number.md)
* [Configuration des tâches de scan](../configuration/scan-task-setup.md)
