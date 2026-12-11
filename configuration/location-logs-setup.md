---
description: "Retrouvez les journaux de localisation envoyés par NFS Mobile et les paramètres qui contrôlent le suivi."
---

# Configuration des journaux de localisation

## Vue d'ensemble

Lorsqu'un utilisateur terrain envoie les journaux de localisation, ou lorsque l'application les envoie d'elle-même, le fichier est stocké dans le back-office. Vous pouvez l'ouvrir pour vérifier quand le suivi a démarré et s'est arrêté, et si les positions ont été envoyées. Voir [Envoyer vos journaux de localisation](../main-actions/send-location-logs.md).

## Trouver les fichiers journaux

1. Sur le serveur NFS, ouvrez le dossier multimédia de l'installation NFS.
2. Ouvrez le dossier des ressources humaines, puis le dossier de l'utilisateur. Le dossier porte le nom de la référence externe de l'utilisateur, par exemple **HR_002**.
3. Ouvrez le dossier **Logs**.
4. Ouvrez le fichier nommé **tracking_log** suivi de la date et de l'heure d'envoi, par exemple **tracking_log_20250227141658.txt**.

<!-- REVIEW : confirmez le chemin et le nom de fichier exacts. La démo montre un dossier d'installation avec webapps, un dossier Multimedia, HumanResources et HR_002. -->

## Lire un fichier journal

Le fichier liste, avec l'heure de chaque événement :

* Le démarrage et l'arrêt du suivi en arrière-plan, ainsi que les heures de début et de fin planifiées.
* L'autorisation de localisation et si l'application était au premier plan.
* Chaque position acquise, si elle est identique à la dernière position connue, et si la mise à jour du serveur a réussi.
* Le mode confidentialité, activé ou désactivé.

Utilisez-le pour vérifier que les positions sont envoyées à l'intervalle que vous avez configuré, et pour comprendre pourquoi une position est manquante.

## Définir l'intervalle de suivi

L'intervalle entre deux positions est défini dans le back-office, par exemple toutes les une ou deux minutes. Les paramètres de suivi se trouvent avec le filtre **tracking** dans les **Paramètres de l'application**. Ils indiquent notamment si le suivi est activé, si l'utilisateur peut le désactiver, l'heure de la journée à laquelle il démarre, et les délais d'expiration.

<!-- REVIEW : la vidéo ne montre les paramètres de suivi que brièvement. Nommez chaque paramètre et sa valeur par défaut, et confirmez le paramètre de l'intervalle de suivi. -->

## Vérifier le suivi dans NFS

1. Dans le module **Suivi**, ouvrez le suivi de l'utilisateur.
2. Sélectionnez la date. La carte affiche les points de suivi avec leur heure.

## Rubriques associées

* [Configuration des journaux de l'application](app-logs-setup.md)
* [Envoyer vos journaux de localisation](../main-actions/send-location-logs.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Mode confidentialité](../menu/coworkers/privacy-mode.md)
