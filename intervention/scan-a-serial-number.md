---
description: "Associez un code-barres, un QR code ou un numéro que vous saisissez à un article de l'intervention."
---

# Scanner ou saisir un numéro de série

## Vue d'ensemble

Pour chaque article d'une intervention, vous pouvez enregistrer un numéro de série. Vous pouvez scanner un code-barres ou un QR code avec la caméra de votre appareil, ou saisir le numéro à la main lorsque le code ne peut pas être scanné. Le numéro de série est enregistré avec l'article et envoyé à NFS lorsque vous terminez l'intervention.

Le numéro de série appartient à la ligne d'article de l'intervention, pas au produit lui-même. Il ne modifie pas le produit dans le catalogue. Une ligne d'article a un seul numéro de série, même lorsque sa quantité est supérieure à un.

## Avant de commencer

* L'intervention est démarrée. Son statut est **En cours**. Consultez [Démarrer une intervention](start-an-intervention.md). Avant le démarrage, le champ **Numéro de série** n'est pas disponible.
* L'application est autorisée à utiliser la caméra de votre appareil.
* Le back-office est configuré pour stocker le numéro de série. Consultez [Configuration du numéro de série](../configuration/serial-number-setup.md).

## Ouvrir le numéro de série d'un article

1. Sur la page **Intervention**, appuyez sur **Articles**.
2. Appuyez sur le nom ou la photo d'un article, par exemple **Classic Water Boiler**.
3. Sur la page **Détails**, vérifiez le champ **Numéro de série**. Lorsqu'aucun code n'est enregistré, il affiche **À définir**.

<figure><img src="../.gitbook/assets/nfs-mobile-item-details-to-define.png" alt="Numéro de série à définir" width="300"><figcaption><p>Numéro de série à définir</p></figcaption></figure>

## Scanner un code

1. À droite du champ **Numéro de série**, appuyez sur le bouton de scan.
2. La vue de scan s'ouvre avec le nom de l'article, par exemple **Scan : Stainless steel hexagon head screw M6x20**.

<figure><img src="../.gitbook/assets/nfs-mobile-item-scan-view.png" alt="Vue de scan" width="300"><figcaption><p>Vue de scan</p></figcaption></figure>

3. Pointez la caméra vers le code-barres ou le QR code. Gardez le code à l'intérieur des quatre coins du cadre.
4. Pour éclairer le code, appuyez sur le bouton de la lampe torche en haut de l'écran.
5. Lorsque le code est lu, la page **Détails** s'ouvre de nouveau. Le numéro scanné s'affiche dans le champ **Numéro de série**, par exemple **1599877**.

<figure><img src="../.gitbook/assets/nfs-mobile-item-scan-camera.png" alt="Scan d'un code" width="300"><figcaption><p>Scan d'un code avec la caméra</p></figcaption></figure>

Pour quitter la vue de scan sans code, appuyez sur la croix bleue en haut.

## Saisir un code à la main

Saisissez le numéro lorsque le code est abîmé ou ne peut pas être scanné.

1. Dans la vue de scan, appuyez sur le bouton clavier en bas de l'écran.
2. La page **Saisir un numéro de série** s'ouvre, avec le nom de l'article. Le clavier s'affiche et le curseur est prêt, vous pouvez donc taper immédiatement.

<figure><img src="../.gitbook/assets/nfs-mobile-item-serial-entry.png" alt="Saisir un numéro de série" width="300"><figcaption><p>Page Saisir un numéro de série</p></figcaption></figure>

3. Saisissez le numéro, par exemple **12345**.

<figure><img src="../.gitbook/assets/nfs-mobile-item-serial-typed.png" alt="Numéro de série saisi" width="300"><figcaption><p>Numéro de série saisi</p></figcaption></figure>

4. Appuyez sur la coche en bas à droite du clavier pour l'enregistrer.
5. La page **Détails** s'ouvre. Le champ **Numéro de série** affiche le numéro que vous avez saisi.

<figure><img src="../.gitbook/assets/nfs-mobile-item-serial-saved.png" alt="Numéro de série enregistré" width="300"><figcaption><p>Numéro de série enregistré sur la page Détails</p></figcaption></figure>

## Remplacer un numéro de série

1. Ouvrez la page **Détails** de l'article.
2. Appuyez sur le bouton de scan, puis scannez un autre code ou appuyez sur le bouton clavier pour saisir un numéro.
3. Le nouveau numéro remplace le précédent. Dans la vidéo, le numéro scanné **1599877** est remplacé par le numéro saisi **12345**.

## Vérifier quels articles ont un numéro de série

1. Fermez la page **Détails** pour revenir à la page **Articles**.
2. Regardez sous la photo de chaque article. Une petite icône de code-barres indique qu'un numéro de série est enregistré pour l'article.

<figure><img src="../.gitbook/assets/nfs-mobile-items-list-serial-icon.png" alt="Icône de code-barres sous la photo d'un article" width="300"><figcaption><p>Icône de code-barres sous la photo d'un article</p></figcaption></figure>

Un article sans icône n'a pas encore de numéro de série. Dans l'exemple, le troisième article reste vide, et aucune icône ne s'affiche pour lui.

## Envoyer les numéros de série

1. Terminez l'intervention. Consultez [Terminer une intervention](finish-an-intervention.md).
2. Renseignez les champs obligatoires du rapport si l'application les demande, puis signez et confirmez.
3. Attendez le message de réussite. Les numéros de série sont envoyés à NFS avec l'intervention.

Dans NFS, le numéro de série de chaque article s'affiche dans le champ des détails du rendez-vous auquel il est associé. Actualisez la fiche du rendez-vous pour le voir. Un article sans numéro de série a un champ vide.

{% hint style="info" %}
Vous pouvez aussi scanner un code pour trouver un produit dans le catalogue, et pour trouver une tâche. Le numéro de série est une fonctionnalité différente : il est enregistré pour l'article d'une seule intervention.
{% endhint %}

<!-- REVIEW: le présentateur confirme que le numéro de série est stocké dans le détail du rendez-vous (Detail filler5 dans la démo), et non dans le produit, et qu'il s'agit d'un attribut d'une ligne de la commande de produit. Confirmer la formulation pour les utilisateurs, et si le numéro de série est envoyé uniquement à la fin de l'intervention ou plus tôt. -->
<!-- REVIEW: pour les articles qui sont des pièces uniques (par exemple une chaudière), un projet peut exiger une ligne par article avec une quantité de un, et masquer le bouton plus. Confirmer si cela sera proposé comme paramètre. -->

## Rubriques associées

* [Scanner les numéros de série obligatoires](mandatory-serial-number.md)
* [Accepter uniquement les codes de scan valides](valid-scan-codes.md)
* [Ajouter des articles à une intervention](add-items-to-an-intervention.md)
* [Consulter les détails d'un article](view-item-details.md)
* [Configuration du numéro de série](../configuration/serial-number-setup.md)
* [Terminer une intervention](finish-an-intervention.md)
