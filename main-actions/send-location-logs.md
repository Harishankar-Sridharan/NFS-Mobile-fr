---
description: "Envoyez le fichier qui enregistre le suivi de votre position, afin que votre équipe support puisse diagnostiquer un problème."
---

# Envoyer vos journaux de localisation

## Vue d'ensemble

NFS Mobile tient un journal de son suivi de position : quand le suivi a démarré et s'est arrêté, quand une position a été envoyée, et si l'envoi a fonctionné. Vous pouvez envoyer ce fichier de journal de localisation au back-office depuis la page **Paramètres**. L'application l'envoyait aussi automatiquement.

Il s'agit d'une fonction de diagnostic. Utilisez-la quand votre équipe support vous le demande, ou quand vos positions n'arrivent pas à votre planificateur.

## Avant de commencer

* Vous êtes connecté. Voir [Connexion](../app-launch/app-launch.md).
* Votre appareil est connecté au réseau.
* Le suivi a enregistré des positions. Un fichier de journal vide n'est pas envoyé.

## Envoyer les journaux de localisation

1. Dans la barre de navigation en bas de l'écran, appuyez sur l'icône de menu, puis sur **Paramètres**. Vous pouvez aussi appuyer sur l'icône d'engrenage, selon votre version.

<figure><img src="../.gitbook/assets/nfs-mobile-menu-settings.png" alt="Menu avec l'option Paramètres" width="300"><figcaption><p>Menu</p></figcaption></figure>

2. Sur la page **Paramètres**, dans la section **Actions**, appuyez sur **Envoyer les journaux de localisation**.

<figure><img src="../.gitbook/assets/nfs-mobile-settings-location-logs.png" alt="Page Paramètres avec Envoyer les journaux de localisation" width="300"><figcaption><p>Page Paramètres avec Envoyer les journaux de localisation</p></figcaption></figure>

3. Attendez le message en bas de l'écran.

| Message | Signification |
| ------- | ------------- |
| **Envoi réussi** | Le fichier a atteint le back-office. |
| **Échec de la requête** | Le fichier n'a pas été envoyé, par exemple parce qu'il n'y a rien à envoyer. Réessayez plus tard. |

<figure><img src="../.gitbook/assets/nfs-mobile-location-logs-sent.png" alt="Message Envoi réussi" width="300"><figcaption><p>Journaux de localisation envoyés</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-location-logs-failed.png" alt="Message Échec de la requête" width="300"><figcaption><p>Échec de la requête</p></figcaption></figure>

Après un envoi réussi, l'application supprime le fichier envoyé de votre appareil et en démarre un nouveau.

## Envoi automatique

L'application n'envoie plus le journal de localisation d'elle-même. L'envoi toutes les 24 heures a été supprimé, car il pouvait remplir un dossier temporaire du serveur. Vous n'envoyez le fichier qu'à la demande, depuis **Paramètres**. Votre équipe support peut aussi vous demander les journaux de l'application. Voir [Envoyer les journaux de l'application](send-app-logs.md).

## Contenu du journal

Le fichier liste, avec l'heure de chaque événement :

* Quand le suivi a démarré et s'est arrêté, ainsi que le début et la fin planifiés du suivi.
* Si l'autorisation de localisation est accordée et si l'application est au premier plan.
* Chaque fois qu'une position a été acquise, et si elle était identique à la dernière position connue. Pour éviter les doublons, l'application n'envoie pas deux fois la même position.
* Si la position a été mise à jour sur le serveur avec succès.
* Quand le mode privé a été activé ou désactivé.

{% hint style="info" %}
L'option **Envoyer les journaux de localisation** est différente des journaux de l'application elle-même. Les journaux de localisation enregistrent le suivi. Votre équipe support peut aussi vous demander les journaux des échanges entre l'application et le back-office.
{% endhint %}

<!-- REVIEW: la page Paramètres de l'application montrée dans la vidéo comporte l'option Envoyer les journaux de localisation là où les versions antérieures affichent Envoyer les journaux. Confirmer si les deux options existent dans la version actuelle. Confirmer que le mode privé est écrit dans le journal (le présentateur n'a pas pu le montrer). Confirmer le chemin d'accès à Paramètres (Menu ou barre de navigation) dans votre version. -->

## Rubriques associées

* [Envoyer les journaux de l'application](send-app-logs.md)
* [Paramètres](settings.md)
* [Envoyer votre position](../menu/coworkers/send-your-position.md)
* [Mode privé](../menu/coworkers/privacy-mode.md)
* [Configuration des journaux de localisation](../configuration/location-logs-setup.md)
