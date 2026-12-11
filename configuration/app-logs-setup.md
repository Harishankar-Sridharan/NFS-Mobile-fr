---
description: "Retrouvez les journaux de l'application envoyés par les utilisateurs, et lisez leur en-tête et leurs lignes."
---

# Configuration des journaux de l'application

## Vue d'ensemble

Lorsqu'un utilisateur envoie les journaux de l'application, le fichier est stocké sur le serveur, dans le dossier de l'utilisateur, à côté des journaux de suivi. Vous l'ouvrez pour voir ce que l'application a fait avant une erreur. Voir [Envoyer les journaux de l'application](../main-actions/send-app-logs.md).

## Trouver les fichiers de journaux

1. Sur le serveur NFS, ouvrez le dossier **Multimedia** de l'installation.
2. Ouvrez le dossier **HumanResources**, puis le dossier de l'utilisateur, nommé avec la référence externe, par exemple **HR_002**.
3. Ouvrez le dossier **Logs**.

<figure><img src="../.gitbook/assets/nfs-mobile-logs-server-folder.png" alt="Dossier de l'utilisateur avec Logs" width="600"><figcaption><p>Dossier de l'utilisateur, avec <strong>Logs</strong></p></figcaption></figure>

4. Ouvrez le fichier qui commence par **app_log**, suivi de la date et de l'heure, par exemple **01-app_log_2026129_135427.txt**.

## Lire un fichier de journal

<figure><img src="../.gitbook/assets/nfs-mobile-logs-file-content.png" alt="Contenu d'un fichier de journal de l'application" width="600"><figcaption><p>Contenu d'un fichier de journal de l'application</p></figcaption></figure>

Chaque fichier commence par un en-tête :

| Ligne | Signification |
| ----- | ------------- |
| **App version** | La version de l'application, par exemple **1.8.0-94**. |
| **Upload time** | La date et l'heure de l'envoi, avec le fuseau horaire. |
| **Device** | Le système et sa version, le modèle, et s'il s'agit d'un appareil physique. |

Les lignes suivantes comportent une heure, un niveau, tel que **INFO** ou **ERROR**, et l'événement. Pour une erreur de requête, le fichier affiche la requête et la réponse. Les données d'authentification ne sont pas écrites.

## À savoir

* Les fichiers sont envoyés uniquement à la demande. Il n'y a pas d'envoi automatique.
* Le journal de l'application est limité à 2 Mo et le journal de suivi à 4 Mo. Chaque journal conserve un fichier courant et un fichier précédent.
* Il n'est pas encore possible de choisir le niveau de journalisation.

<!-- REVIEW: confirmer le nom exact du dossier et le modèle de nom de fichier sur votre serveur. Le dossier dans la démo est E:\Installation\Opti-Time\webapps\otgsCharter\Multimedia\HumanResources\HR_002\Logs. -->

## Rubriques associées

* [Envoyer les journaux de l'application](../main-actions/send-app-logs.md)
* [Configuration des journaux de localisation](location-logs-setup.md)
* [Paramètres de l'application et de l'affichage](application-and-display-settings.md)
