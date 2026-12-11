---
description: "Envoyez le fichier journal de l'application au back-office, afin que votre équipe de support puisse trouver la cause d'un problème."
---

# Envoyer les journaux de l'application

## Vue d'ensemble

NFS Mobile conserve un fichier journal de ce que fait l'application et des erreurs qu'elle rencontre. Lorsque vous avez un problème, vous envoyez ce fichier au back-office, et votre équipe de support lit ce qui s'est passé avant l'erreur. C'est un outil de diagnostic, pas une fonction pour votre travail quotidien.

L'application contient deux fichiers journaux, avec un bouton d'envoi pour chacun :

| Option dans les **Paramètres** | Ce qu'elle envoie |
| ---------------------- | ------------- |
| **Envoyer les journaux** | Le journal de l'application : les erreurs, l'état de l'application, le réseau et les scans. |
| **Envoyer les journaux de position** | Le journal du suivi de position. Voir [Envoyer vos journaux de position](send-location-logs.md). |

## Avant de commencer

* Vous êtes connecté et votre appareil dispose d'un réseau.
* Vous connaissez la version de l'application. Elle s'affiche en bas des **Paramètres**, dans **À propos de l'application**.

## Envoyer les journaux de l'application

1. Dans la barre de navigation, appuyez sur l'icône d'engrenage pour ouvrir les **Paramètres**.
2. Dans **Actions**, appuyez sur **Envoyer les journaux**.

<figure><img src="../.gitbook/assets/nfs-mobile-logs-settings.png" alt="Paramètres avec Envoyer les journaux" width="300"><figcaption><p>Paramètres avec <strong>Envoyer les journaux</strong></p></figcaption></figure>

3. Attendez le message **Envoi réussi** en bas de l'écran.

Après un envoi réussi, l'application démarre un nouveau fichier journal. L'envoi suivant ne répète pas les lignes que vous avez déjà envoyées.

{% hint style="info" %}
L'application n'envoie pas les journaux d'elle-même. Vous les envoyez à la demande, lorsque votre équipe de support vous le demande. L'envoi automatique des journaux de position toutes les 24 heures a été supprimé.
{% endhint %}

## Ce que contient le journal de l'application

| Information | Exemple |
| ----------- | ------- |
| **Un en-tête** | La version de l'application, l'heure d'envoi, l'appareil (système, modèle, appareil physique ou émulateur). |
| **Les sessions** | Le début de la session de l'application. |
| **Le réseau** | L'appareil est connecté au wifi, aux données mobiles, ou à aucun réseau. |
| **Le cycle de vie** | L'application est au premier plan, ou passée en arrière-plan. |
| **L'actualisation automatique** | Quand l'application l'a démarrée, et si le réseau était disponible. |
| **Les erreurs d'une requête** | La requête envoyée par l'application et la réponse du back-office, lorsque la réponse est une erreur. |
| **Les erreurs des écrans et de la plateforme** | Une erreur de mise en page, ou une exception pouvant conduire à une page blanche. |
| **Les scans d'un article** | Le rendez-vous, l'article, l'heure, le statut du scan et le code scanné. |

Les données d'authentification, telles que l'identifiant de session, le login et le mot de passe, sont supprimées avant d'être écrites dans le fichier.

L'application écrit l'erreur complète, mais seulement la première ligne de la trace de pile.

## Comment les fichiers journaux sont conservés

* Chaque fichier journal a une taille fixe : **2 Mo** pour le journal de l'application et **4 Mo** pour le journal de suivi.
* L'application conserve deux fichiers pour chaque journal, le fichier courant et le fichier précédent. Lorsque le fichier courant est plein, il devient le fichier précédent et un nouveau fichier courant démarre. Vous conservez ainsi l'historique qui précède une erreur.
* L'application n'enregistre pas les requêtes qui se terminent sans erreur.

<!-- REVIEW : les tailles de 2 Mo et 4 Mo et la rotation à deux fichiers sont décrites par le développeur. Les questions-réponses indiquent que les niveaux de journalisation ne peuvent pas encore être choisis. Confirmer que l'option Envoyer les journaux existe dans votre version (les versions précédentes n'affichent que Envoyer les journaux de position). -->

## Rubriques associées

* [Envoyer vos journaux de position](send-location-logs.md)
* [Paramètres](settings.md)
* [Configuration des journaux de l'application](../configuration/app-logs-setup.md)
* [Messages et dépannage](../reference/messages-and-troubleshooting.md)
