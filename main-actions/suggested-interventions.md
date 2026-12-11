---
description: "Recevez un message qui vous suggère la prochaine intervention lorsque vous êtes près de son adresse et que son heure approche."
---

# Recevoir des suggestions d'interventions près de vous

## Vue d'ensemble

Lorsque vous arrivez près de l'adresse d'une intervention, l'application vous la suggère. Vous pouvez l'ouvrir en un appui, sans la chercher dans votre agenda. L'application le fait toute seule, à partir de votre position et de l'heure.

## Avant de commencer

* Votre administrateur a activé la géolocalisation par zone (geofencing). Consultez [Configuration de la suggestion automatique](../configuration/automatic-suggestion-setup.md).
* Le mode confidentialité est **désactivé**. Lorsque le mode confidentialité est activé, l'application ne suggère rien. Consultez [Mode confidentialité](../menu/coworkers/privacy-mode.md).
* L'application est autorisée à utiliser la localisation de votre appareil et à envoyer des notifications.

## Quand l'application suggère une intervention

L'application suggère une intervention lorsque toutes ces conditions sont réunies :

| Condition | Règle |
| --------- | ----- |
| **Lieu** | Vous êtes à moins de **500 mètres** de l'adresse de l'intervention. |
| **Heure** | L'intervention commence dans les 30 minutes qui précèdent ou qui suivent l'heure actuelle. |
| **Statut** | L'intervention est **Acceptée** ou vous l'avez commencée. |
| **Votre action** | Vous n'avez pas encore démarré l'intervention. |

L'application vérifie de nouveau environ toutes les deux minutes, tant que vous restez dans la zone.

{% hint style="info" %}
Si vous avez déjà démarré l'intervention, l'application ne la suggère pas, même si vous êtes dans la zone.
{% endhint %}

## Quand l'application est ouverte

L'application affiche le message **Prêt pour la prochaine mission ?** par-dessus l'écran. Il indique que vous êtes près du lieu prévu de votre prochaine mission, et donne son nom, son heure et son adresse.

<figure><img src="../.gitbook/assets/nfs-mobile-suggest-popup.png" alt="Prêt pour la prochaine mission" width="300"><figcaption><p>Prêt pour la prochaine mission ?</p></figcaption></figure>

Vous avez deux choix :

* Appuyez sur **Accéder à une intervention** pour ouvrir l'intervention.

<figure><img src="../.gitbook/assets/nfs-mobile-suggest-opened.png" alt="Intervention ouverte depuis la suggestion" width="300"><figcaption><p>Intervention ouverte depuis la suggestion</p></figcaption></figure>

* Appuyez sur **Ignorer** pour fermer le message. L'application ne suggère plus cette intervention pendant 10 minutes. Après ce délai, elle peut la suggérer de nouveau si vous êtes toujours près.

Vous pouvez voir la suggestion lorsque vous vous déplacez sur la carte de l'agenda.

<figure><img src="../.gitbook/assets/nfs-mobile-suggest-map.png" alt="Carte de l'agenda" width="300"><figcaption><p>Carte de l'agenda avec l'intervention près de vous</p></figcaption></figure>

## Quand l'application est en arrière-plan

L'application envoie une notification **Mission à proximité** : **Vous êtes près de votre prochaine mission** suivi de son nom et de son heure.

<figure><img src="../.gitbook/assets/nfs-mobile-suggest-notification.png" alt="Notification Mission à proximité" width="300"><figcaption><p>Notification : Mission à proximité</p></figcaption></figure>

1. Développez la notification pour lire les détails. Vos notifications précédentes sont listées en dessous.
2. Appuyez sur **Voir la mission**. L'intervention s'ouvre.

<figure><img src="../.gitbook/assets/nfs-mobile-suggest-notification-expanded.png" alt="Notification développée" width="300"><figcaption><p>Notification développée avec <strong>Voir la mission</strong></p></figcaption></figure>

## Quand l'application utilise la caméra

Lorsque vous prenez une photo, scannez un code-barres, utilisez la reconnaissance de texte ou la détection vocale, l'application n'affiche pas le message par-dessus l'écran, afin de ne pas vous déranger. Elle vous envoie une notification à la place, même si l'application est au premier plan.

<!-- REVIEW: le présentateur a dit que l'application n'informe pas le serveur lorsque vous entrez dans la zone ou démarrez une intervention. L'ancienne application OT Mobile disposait d'un web service pour cela, et l'équipe pourrait l'ajouter. Confirmer le rayon (500 mètres), la fenêtre de temps (30 minutes) et le délai de l'option Ignorer (10 minutes), qui proviennent de la démo. -->

## Rubriques associées

* [Actions rapides sur une intervention](long-press-an-intervention.md)
* [Mode confidentialité](../menu/coworkers/privacy-mode.md)
* [Agenda](calendar.md)
* [Configuration de la suggestion automatique](../configuration/automatic-suggestion-setup.md)
