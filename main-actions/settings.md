---
description: "Videz le cache de l'application, lisez les conditions d'utilisation, envoyez vos journaux et définissez vos préférences d'affichage."
---

# Paramètres

## Vue d'ensemble

La page **Paramètres** regroupe les actions et les préférences de l'application NFS Mobile. Elle est organisée en trois sections :

| Section | Description |
| ------- | ----------- |
| [Actions](settings.md#actions) | Vider le cache, lire les conditions générales d'utilisation et envoyer vos journaux. |
| [Mes paramètres](settings.md#mes-parametres) | Choisir l'unité de mesure et le format de date. |
| [À propos de l'application](settings.md#a-propos-de-lapplication) | Voir le nom de l'application, le serveur, la version et l'éditeur. |

<figure><img src="../.gitbook/assets/nfs-mobile-settings.png" alt="Page Paramètres de NFS Mobile" width="300"><figcaption><p>Page Paramètres</p></figcaption></figure>

## Ouvrir la page Paramètres

1. Dans la barre de navigation en bas de l'écran, appuyez sur l'icône **Paramètres** (engrenage).
2. La page **Paramètres** s'ouvre. L'icône en forme d'engrenage est surlignée en bleu.

Pour revenir à la page précédente, appuyez sur la flèche de retour en haut à gauche.

## Actions

La section **Actions** contient trois options. Appuyez sur une option pour l'exécuter.

| Option | Description |
| ------ | ----------- |
| **Vider le cache** | Vider le cache de l'application. |
| **Conditions générales d'utilisation** | Afficher les mentions légales et les conditions générales d'utilisation. |
| **Envoyer les journaux** | Envoyer le journal de l'application au back-office. Voir [Envoyer les journaux de l'application](send-app-logs.md). |
| **Envoyer les journaux de localisation** | Envoyer le fichier journal du suivi de position au back-office. Voir [Envoyer vos journaux de localisation](send-location-logs.md). |

{% hint style="info" %}
Selon la version de l'application, la section **Actions** affiche **Envoyer les journaux**, **Envoyer les journaux de localisation**, ou les deux.
{% endhint %}

### Vider le cache

1. Sur la page **Paramètres**, appuyez sur **Vider le cache**.
2. Dans le message **Vider le cache**, lisez la question **Voulez-vous vraiment vider le cache de votre application ?**
3. Appuyez sur **Confirmer** pour vider le cache, ou sur **Annuler** pour fermer le message sans le vider.

<figure><img src="../.gitbook/assets/nfs-mobile-settings-clear-cache.png" alt="Message de confirmation Vider le cache" width="300"><figcaption><p>Message de confirmation Vider le cache</p></figcaption></figure>

Après votre confirmation, l'application recharge ses données.

<!-- REVIEW: confirmer ce que contient le cache et ce qu'il advient des données non encore synchronisées. La vidéo montre un écran de chargement vide après Confirmer. -->

### Lire les conditions générales d'utilisation

1. Sur la page **Paramètres**, appuyez sur **Conditions générales d'utilisation**.
2. La page **Mentions légales et conditions générales d'utilisation** s'ouvre. Elle indique la date de la dernière mise à jour, par exemple **Dernière mise à jour : 10/30/2023**.
3. Faites défiler vers le bas pour lire le document.
4. Pour revenir à la page **Paramètres**, appuyez sur la flèche de retour en haut à gauche.

Le document est organisé en sections numérotées, telles que **1. DÉFINITION** et **2. CHAMP D'APPLICATION**.

<figure><img src="../.gitbook/assets/nfs-mobile-settings-conditions.png" alt="Page Mentions légales et conditions générales d'utilisation" width="300"><figcaption><p>Mentions légales et conditions générales d'utilisation</p></figcaption></figure>

### Envoyer vos journaux

1. Sur la page **Paramètres**, appuyez sur **Envoyer les journaux**.
2. Attendez le message **Envoyé avec succès** en bas de l'écran.

<figure><img src="../.gitbook/assets/nfs-mobile-settings-send-logs.png" alt="Message Envoyé avec succès" width="300"><figcaption><p>Message affiché après l'envoi des journaux</p></figcaption></figure>

{% hint style="info" %}
Envoyez vos journaux lorsque votre équipe d'assistance vous le demande, par exemple pour analyser un problème de l'application.
{% endhint %}

<!-- REVIEW: confirmer qui reçoit les journaux et quand un utilisateur doit les envoyer. La vidéo montre uniquement le message Envoyé avec succès. -->

## Mes paramètres

La section **Mes paramètres** vous permet de choisir comment l'application affiche les distances et les dates. Appuyez sur une valeur pour la sélectionner. La valeur sélectionnée est surlignée en bleu foncé.

| Paramètre | Valeurs | Description |
| --------- | ------- | ----------- |
| **Unité de mesure** | **Km**, **Miles** | L'unité utilisée pour afficher les distances, par exemple la valeur **Distance** sur le [tableau de bord](main-actions.md). |
| **Format de date** | **yyyy-MM-dd**, **yyyy-dd-MM** | L'ordre dans lequel l'année, le mois et le jour sont affichés. |

L'**Unité de mesure** s'applique à toutes les distances de l'application : le tableau de bord, la liste des sites, le détail d'une intervention et les collègues. Voir [Modifier l'unité de mesure](change-the-measurement-unit.md).

<!-- REVIEW: confirmer que le Format de date s'applique à toutes les pages de l'application. -->

## Mode confidentialité

Dans **Données personnelles**, le commutateur **Mode confidentialité** arrête le partage de votre position et masque les positions de vos collègues. Voir [Mode confidentialité](../menu/coworkers/privacy-mode.md).

<!-- REVIEW: les sections Données personnelles et Configuration (Mode confidentialité, Politique de confidentialité, Distance maximale de recherche, Temps de trajet maximal de recherche, Nombre maximal de résultats) apparaissent dans la version 1.6.0 de l'application. Confirmer si elles existent dans la version actuelle et ajouter leurs étapes. -->

## À propos de l'application

La section **À propos de l'application** affiche des informations sur l'application. Ces informations sont en lecture seule.

| Champ | Description |
| ----- | ----------- |
| **Nom de l'application** | Le nom de l'application : **Nomadia Field Service**. |
| **Serveur** | L'adresse du serveur NFS auquel l'application est connectée. |
| **Version** | La version de l'application, par exemple **1.9.3**. |
| **Éditeur** | L'éditeur de l'application : **Nomadia**. |
| **Site web** | Le site web de l'éditeur. Appuyez sur le lien pour l'ouvrir. |

{% hint style="info" %}
Communiquez le numéro de **Version** à l'administrateur de votre site ou à l'équipe d'assistance lorsque vous signalez un problème.
{% endhint %}

## Rubriques associées

* [Tableau de bord](main-actions.md)
* [Connexion](../app-launch/app-launch.md)
