---
description: "Créez des tâches qui se terminent en scannant un code, et des tâches dont le code est enregistré par le premier scan."
---

# Configuration des tâches de scan

## Vue d'ensemble

Les tâches d'un rendez-vous sont stockées comme tâches de statut du rendez-vous. Une tâche est une tâche de scan lorsque son champ de code est renseigné. Dans la démo, le code d'une tâche de scan est stocké dans un champ filler que les paramètres personnalisés associent au code de la tâche.

| Code de la tâche | Comportement dans l'application |
| ---------------- | ------------------------------- |
| Une valeur, par exemple **123456** | L'utilisateur doit scanner ce code pour terminer la tâche. |
| Un point d'interrogation (**?**) | La tâche n'a pas encore de code. Le premier scan termine la tâche et envoie le code scanné à NFS. |
| Vide | La tâche est une tâche normale sur laquelle l'utilisateur appuie, ou qu'il lit avec le NFC. |

## Créer une tâche avec un code inconnu

1. Dans NFS, ouvrez le rendez-vous.
2. Dans **Détails de statusTasks**, ajoutez la tâche et choisissez l'étape : avant d'accepter, avant de démarrer ou pendant l'intervention.
3. Dans le champ filler associé au code, saisissez **?**.
4. Enregistrez le rendez-vous.

## Vérifier le résultat

1. Dans NFS Mobile, actualisez vos données, puis ouvrez l'intervention et appuyez sur **Tâches**.
2. Scannez un code pour la tâche. Voir [Scanner le code d'une tâche](../intervention/scan-a-task-code.md).
3. Terminez l'intervention, puis actualisez le rendez-vous dans NFS. La tâche affiche le code scanné, le statut **réalisée** ainsi que la date et l'heure.

<!-- REVIEW: la démo ne montre pas l'écran de création de la tâche. Indiquer le nom exact du filler associé au code dans les paramètres personnalisés otmobile.settings.detailSets, et la page où les tâches de statut d'un rendez-vous sont créées. -->

## Rubriques associées

* [Scanner le code d'une tâche](../intervention/scan-a-task-code.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
