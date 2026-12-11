---
description: "Choisissez si le motif d'un scan manuel remplace le commentaire d'une tâche ou est enregistré dans un champ distinct."
---

# Configuration du commentaire de tâche

## Vue d'ensemble

Lorsqu'un technicien termine une tâche de scan à la main, l'application demande un motif. Un paramètre détermine où va ce motif. Voir [Conserver le commentaire de la tâche lors d'un scan manuel](../intervention/task-comment-and-manual-scan.md).

| Paramètre | Commentaire de la tâche | Motif du scan manuel |
| ------- | ------------------- | ------------------------- |
| Non écrasé (activé) | Conservé dans son filler, par exemple **filler 3** | Enregistré dans un filler distinct de la tâche |
| Écrasé (désactivé) | Remplacé par le motif | Écrit dans le filler du commentaire |

## Avant de commencer

* Vous avez accès au module **Administration**. Voir [Paramètres d'application pour NFS Mobile](application-settings.md).
* Vous savez dans quels fillers de la tâche votre entreprise stocke le commentaire et le motif. Voir [Configuration des tâches de scan](scan-task-setup.md).

## Conserver le commentaire

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres d'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**.
3. Recherchez le paramètre qui conserve le commentaire de la tâche lorsque l'utilisateur ne scanne pas ou scanne à la main, et activez-le.
4. Cliquez sur **Enregistrer**, puis demandez aux utilisateurs de se déconnecter et de se reconnecter.

## Vérifier le résultat dans NFS

1. Dans NFS, ouvrez un rendez-vous et créez une tâche de statut, par exemple **Task 01**, pour la période **Avant le démarrage**. Saisissez un commentaire.
2. Dans NFS Mobile, commencez l'intervention et indiquez un motif pour le scan manuel.
3. Actualisez le rendez-vous dans NFS. Dans **Détails de statusTasks**, vérifiez les fillers :
   * Le commentaire est toujours dans son filler.
   * Le motif est dans le filler distinct.
4. Désactivez le paramètre, déconnectez-vous puis reconnectez-vous, et répétez le test. Le motif remplace maintenant le commentaire.

<!-- REVIEW : la démonstration ne montre pas l'écran du paramètre. Indiquer son nom exact, ainsi que les numéros des fillers (l'audio parle du filler 3 pour le commentaire et du filler 5 ou 6 pour le motif). L'équipe prévoit d'ajouter des cas de test pour ces scénarios. -->

## Rubriques associées

* [Conserver le commentaire de la tâche lors d'un scan manuel](../intervention/task-comment-and-manual-scan.md)
* [Configuration des tâches de scan](scan-task-setup.md)
* [Paramètres d'intervention et de rapport](intervention-and-report-settings.md)
