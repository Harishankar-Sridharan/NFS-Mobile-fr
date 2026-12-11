---
description: "Vérifiez votre travail avec la vérification de photo par IA avant de terminer une intervention, et sachez que faire quand la photo est rejetée."
---

# Vérifier votre travail avec la vérification de photo par IA

## Vue d'ensemble

Avant de terminer une intervention, l'application peut vérifier que le travail est réellement fait. Vous prenez une **photo de clôture**. Un service d'IA la compare à la **photo de signalement**, la photo prise lors du signalement du problème, avant la création de l'intervention.

Le résultat détermine la suite :

| Résultat | Ce qui se passe |
| -------- | --------------- |
| **Approuvée** | L'intervention est terminée automatiquement. |
| **Rejetée** | Vous pouvez prendre une autre photo. Le nombre de tentatives est limité. |
| **Rejetée à la dernière tentative** | L'intervention est envoyée au back-office pour examen. Son statut devient **Arbitrage**. |

## Avant de commencer

* Votre administrateur a activé la vérification de photo. Voir [Configuration de la vérification de photo par IA](../configuration/ai-photo-verification-setup.md).
* L'intervention est en cours. Voir [Démarrer une intervention](start-an-intervention.md).
* L'intervention a une photo de signalement. Elle est envoyée par le back-office.
* Votre appareil est en ligne pendant la vérification de la photo.

## Lancer la vérification

1. Ouvrez l'intervention en cours, puis appuyez sur **Terminer**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-complete.png" alt="Intervention en cours avec le bouton Terminer" width="300"><figcaption><p>Intervention en cours</p></figcaption></figure>

2. Répondez d'abord aux contrôles habituels, par exemple la signature et les photos obligatoires. Voir [Terminer une intervention](finish-an-intervention.md).
3. L'application lance ensuite la vérification de photo :
   * Quand la vérification est **obligatoire**, la page **Vérification de la photo** s'ouvre automatiquement.
   * Quand elle est **facultative**, un message demande **La vérification de photo est disponible. Voulez-vous la lancer avant de terminer cette intervention ?** Appuyez sur **Confirmer** pour la lancer. Appuyez sur **Annuler** pour terminer l'intervention comme d'habitude, sans la vérification.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-optional.png" alt="La vérification de photo est disponible" width="300"><figcaption><p>La vérification de photo est facultative</p></figcaption></figure>

## Prendre la photo de clôture

1. Sur la page **Vérification de la photo**, appuyez sur **Appuyer pour capturer**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-empty.png" alt="Page Vérification de la photo" width="300"><figcaption><p>Page Vérification de la photo</p></figcaption></figure>

2. Prenez une photo du travail une fois réalisé, par exemple le filtre du climatiseur après son nettoyage. Confirmez la photo.
3. Dans **Commentaire**, décrivez le travail que vous avez fait, par exemple **Filtre de climatiseur nettoyé**. Le commentaire peut contenir jusqu'à 500 caractères.
4. Pour reprendre la photo, appuyez sur l'icône de crayon sur la photo. Pour regarder de plus près, appuyez sur la photo et zoomez ou dézoomez.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-comment.png" alt="Photo de clôture et commentaire" width="300"><figcaption><p>Photo de clôture et commentaire</p></figcaption></figure>

5. Appuyez sur **Envoyer pour validation**.

L'application compresse la photo de clôture et l'envoie au service d'IA avec votre commentaire et la photo de signalement.

## Attendre la réponse

La page affiche **Analyse en cours...**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-analysis.png" alt="Analyse en cours" width="300"><figcaption><p>Analyse en cours</p></figcaption></figure>

* Appuyez sur **Annuler** pour arrêter l'analyse. Vous ne perdez pas la tentative tant qu'aucun verdict n'a été reçu.
* Vous pouvez quitter la page et travailler dans d'autres pages de l'application. Une bannière sur l'intervention indique l'état, et **Reprendre la vérification** vous ramène à la page.

## Lire la réponse

### La photo est approuvée

La page affiche **Approuvée**, le commentaire du service d'IA, et **Le statut de l'intervention passe à Terminée**. L'intervention est terminée. Vous n'appuyez pas de nouveau sur **Terminer**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-approved.png" alt="Photo approuvée" width="300"><figcaption><p>Photo approuvée</p></figcaption></figure>

### La photo est rejetée

La bannière **Photo rejetée** vous indique combien de tentatives il vous reste. La page affiche le motif donné par le service d'IA, avec la photo de signalement et votre photo de clôture.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-rejected.png" alt="Photo rejetée" width="300"><figcaption><p>Photo rejetée</p></figcaption></figure>

1. Appuyez sur **Reprendre une photo**. Votre commentaire précédent est conservé, et vous pouvez le modifier.
2. Prenez de nouveau la photo et appuyez sur **Envoyer pour validation**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-rejected-banner.png" alt="Photo rejetée, 2 tentatives restantes" width="300"><figcaption><p>Bannière sur l'intervention : 2 tentatives restantes</p></figcaption></figure>

Par défaut, vous avez **3** tentatives. Le nombre de tentatives est défini par votre administrateur.

### La dernière tentative

À la deuxième tentative sur trois, un avertissement jaune indique **Ceci est votre dernière tentative. Un nouveau rejet enverra cette intervention au back-office pour examen.**

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-last-attempt.png" alt="Avertissement de dernière tentative" width="300"><figcaption><p>Avertissement de dernière tentative</p></figcaption></figure>

Si la dernière tentative est rejetée, la page affiche **Envoyée pour examen** et **Le statut de l'intervention passe à Arbitrage**. Vous ne pouvez pas terminer l'intervention vous-même. Le back-office l'examine.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-review.png" alt="Envoyée pour examen" width="300"><figcaption><p>Envoyée pour examen</p></figcaption></figure>

Sur l'intervention, le bouton **Terminer** est remplacé par **Envoyer pour examen**, et une ligne **Envoyée pour examen · 3 tentatives** s'affiche.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-send-review.png" alt="Intervention avec Envoyer pour examen" width="300"><figcaption><p>Intervention avec <strong>Envoyer pour examen</strong></p></figcaption></figure>

## Consulter l'historique des vérifications

1. Sur la page **Vérification de la photo**, appuyez sur l'icône d'historique à côté de la croix bleue.
2. **Historique des vérifications** liste chaque tentative avec son résultat, son numéro, par exemple **Tentative 1 sur 3**, et ses date et heure.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-history.png" alt="Historique des vérifications" width="300"><figcaption><p>Historique des vérifications</p></figcaption></figure>

3. Appuyez sur une tentative. **Détails de la vérification** affiche le résultat avec son pourcentage de fiabilité, le commentaire du service d'IA, la photo de signalement et la photo de clôture, votre commentaire et votre nom. Appuyez sur une photo pour zoomer.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-details.png" alt="Détails de la vérification" width="300"><figcaption><p>Détails de la vérification</p></figcaption></figure>

## En cas de problème

### Connexion perdue

Si le réseau est perdu pendant l'envoi de la photo par l'application, la page affiche **Connexion perdue – Le dernier envoi n'a pas pu atteindre le service de vérification. Veuillez réessayer pour renvoyer la même tentative.** Le bouton **Réessayer** est désactivé tant que votre appareil est hors ligne. Quand l'appareil est de nouveau en ligne, appuyez sur **Réessayer**. L'application envoie la même tentative, vous ne la perdez donc pas.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-connection.png" alt="Connexion perdue, Réessayer désactivé" width="300"><figcaption><p>Connexion perdue</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-retry.png" alt="Connexion perdue, Réessayer activé" width="300"><figcaption><p>Réessayer est disponible quand l'appareil est en ligne</p></figcaption></figure>

La même page s'affiche en cas de délai dépassé ou de service injoignable.

### Validation interrompue

Si vous fermez l'application pendant l'analyse, une bannière **Validation interrompue** s'affiche sur l'intervention. Appuyez sur **Reprendre la vérification**, puis sur **Réessayer** pour renvoyer la même tentative.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-interrupted-banner.png" alt="Bannière Validation interrompue" width="300"><figcaption><p>Bannière sur l'intervention</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-interrupted.png" alt="Page Validation interrompue" width="300"><figcaption><p>Validation interrompue</p></figcaption></figure>

{% hint style="info" %}
La vérification et ses tentatives sont conservées dans l'application pour l'instant. Elles ne sont pas encore envoyées au back-office. Si vous videz le cache avant la fin de l'intervention, les tentatives sont supprimées.
{% endhint %}

{% hint style="warning" %}
Le service d'IA est encore en préproduction et n'a pas toujours raison. La même photo peut être rejetée, puis approuvée. Prenez une photo nette du travail, au même endroit que la photo de signalement.
{% endhint %}

<!-- REVIEW: confirmer le statut Arbitrage, qui est nouveau et n'est pas encore géré par les back-offices (la demande d'envoi de l'intervention pour examen échoue dans la démo), et ce que l'utilisateur terrain voit alors. Confirmer le message « Qualité insuffisante – La photo que vous avez envoyée est floue, de qualité insuffisante, ou ne répond pas aux critères requis » qui apparaît dans la vidéo pendant la prise de photo, et quand il apparaît. L'équipe a demandé si le technicien devrait aussi prendre une photo avant le travail ; pour la première version, la photo de signalement est la seule photo « avant ». L'équipe a aussi estimé que la vérification ne conviendra pas à tous les clients. -->

## Rubriques associées

* [Terminer une intervention](finish-an-intervention.md)
* [Ajouter des photos et des remarques](photos-and-remarks.md)
* [Prendre les photos requises](required-photos.md)
* [Configuration de la vérification de photo par IA](../configuration/ai-photo-verification-setup.md)
