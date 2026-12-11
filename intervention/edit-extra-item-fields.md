---
description: "Consultez et mettez à jour les informations supplémentaires que votre entreprise ajoute à un article, comme un lien, une case à cocher, un nombre ou une date."
---

# Consulter et modifier les champs supplémentaires d'un article

## Vue d'ensemble

Sur la page **Détails** d'un article, l'application affiche toujours les champs standard, comme le stock, la référence et le prix unitaire. Votre administrateur peut ajouter des **champs supplémentaires** aux articles de l'intervention. Ces champs donnent plus d'informations au technicien, et le technicien peut mettre à jour la plupart d'entre eux. Chaque champ a un type, de sorte que l'application propose la bonne façon de saisir la valeur.

Les valeurs que vous saisissez sont envoyées à NFS avec l'intervention et apparaissent dans la liste des produits du rendez-vous.

## Avant de commencer

* L'intervention contient des articles. Voir [Ajouter des articles à une intervention](add-items-to-an-intervention.md).
* Votre administrateur a configuré les champs supplémentaires. Voir [Configuration des champs supplémentaires des articles](../configuration/extra-item-fields-setup.md).
* Pour modifier un champ, vous avez démarré l'intervention. Avant le démarrage, les champs sont seulement affichés. Voir [Démarrer une intervention](start-an-intervention.md).

## Consulter les champs supplémentaires

1. Sur la page **Intervention**, appuyez sur **Articles**.
2. Appuyez sur le nom ou la photo d'un article.
3. Sur la page **Détails**, faites défiler vers le bas. Les champs supplémentaires sont listés après le **Prix unitaire**, chacun avec sa valeur et son libellé sous la valeur.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-fields-readonly.png" alt="Champs supplémentaires avant le démarrage de l'intervention" width="300"><figcaption><p>Champs supplémentaires avant le démarrage : pas d'icône de modification</p></figcaption></figure>

Un champ sans valeur affiche **À définir**.

## Modifier un champ supplémentaire

Une fois l'intervention démarrée, une icône de crayon bleue apparaît à droite de chaque champ que vous pouvez modifier.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-fields-editable.png" alt="Champs supplémentaires avec l'icône de modification" width="300"><figcaption><p>Champs supplémentaires d'une intervention en cours</p></figcaption></figure>

1. Appuyez sur l'icône de crayon d'un champ.
2. La page **Modifier l'information** s'ouvre avec le libellé du champ.
3. Saisissez la valeur. La page s'adapte au type du champ :

| Type de champ | Ce que la page affiche |
| ------------- | ---------------------- |
| **Texte** | Le clavier, avec un champ de texte. |
| **Nombre** (quantité) | Le clavier numérique. |
| **Case à cocher** (logique) | Un interrupteur que vous activez ou désactivez. |
| **Date** | Un champ de date. Appuyez sur l'icône de calendrier, sélectionnez un jour, puis appuyez sur **Ok**. |
| **Lien** (URL) | Non modifié sur cette page. Voir [Ouvrir un lien](#ouvrir-un-lien). |
| **Liste déroulante** | Une liste de valeurs. Voir [Champs obligatoires et listes déroulantes sur les articles](mandatory-and-list-item-fields.md). |

<figure><img src="../.gitbook/assets/nfs-mobile-extra-edit-text.png" alt="Saisie d'un champ texte" width="300"><figcaption><p>Champ texte</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-extra-edit-logical.png" alt="Saisie d'un champ case à cocher" width="300"><figcaption><p>Champ case à cocher</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-extra-edit-number.png" alt="Saisie d'un champ nombre" width="300"><figcaption><p>Champ nombre</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-extra-edit-date.png" alt="Saisie d'un champ date" width="300"><figcaption><p>Champ date</p></figcaption></figure>

4. Appuyez sur le bouton d'enregistrement vert en bas de la page. Pour quitter sans enregistrer, appuyez sur la croix.
5. La page **Détails** affiche la nouvelle valeur.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-fields-updated.png" alt="Champs supplémentaires mis à jour" width="300"><figcaption><p>Champs supplémentaires mis à jour</p></figcaption></figure>

{% hint style="info" %}
Un champ que votre administrateur a défini en lecture seule n'a pas d'icône de crayon. Vous pouvez voir sa valeur mais pas la modifier.
{% endhint %}

## Ouvrir un lien

Un champ de type lien s'affiche en bleu.

1. Appuyez sur le lien, par exemple **Filler 15**.
2. L'application ouvre le lien dans votre navigateur externe.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-fields-link.png" alt="Lien ouvert dans le navigateur" width="300"><figcaption><p>Lien ouvert dans le navigateur</p></figcaption></figure>

## Remplir les champs supplémentaires d'un nouvel article

Les champs supplémentaires sont aussi disponibles pour un article que vous ajoutez vous-même.

1. Sur la page **Articles**, appuyez sur le bouton panier pour ouvrir le catalogue, puis ajoutez l'article. Voir [Ajouter des articles à une intervention](add-items-to-an-intervention.md#rechercher-dans-le-catalogue).

<figure><img src="../.gitbook/assets/nfs-mobile-extra-catalogue.png" alt="Catalogue de produits" width="300"><figcaption><p>Catalogue de produits</p></figcaption></figure>

2. Appuyez sur le nouvel article pour ouvrir sa page **Détails**.
3. Appuyez sur l'icône de crayon d'un champ supplémentaire, saisissez la valeur, puis enregistrez.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-new-article.png" alt="Champ supplémentaire d'un nouvel article" width="300"><figcaption><p>Champ supplémentaire d'un article ajouté dans l'application</p></figcaption></figure>

## Vérifier le résultat dans NFS

1. Terminez l'intervention. Voir [Terminer une intervention](finish-an-intervention.md).
2. Dans NFS, actualisez le rendez-vous.
3. Dans la **Liste des produits**, les colonnes des champs supplémentaires affichent les valeurs que vous avez saisies. Un article que vous avez ajouté dans l'application est une nouvelle ligne.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-backoffice-after.png" alt="Liste des produits dans NFS" width="600"><figcaption><p>Liste des produits du rendez-vous dans NFS</p></figcaption></figure>

<!-- REVIEW: confirmer que la quantité et les autres valeurs apparaissent dans Qté livrée et dans les colonnes supplémentaires après la fin de l'intervention, et si un champ de type lien peut être modifié dans l'application. Dans la démo, le lien est configuré comme du texte en lecture seule, et il s'ouvre dans le navigateur. -->

## Rubriques associées

* [Ajouter des articles à une intervention](add-items-to-an-intervention.md)
* [Consulter les détails d'un article](view-item-details.md)
* [Scanner ou saisir un numéro de série](scan-a-serial-number.md)
* [Champs obligatoires et listes déroulantes sur les articles](mandatory-and-list-item-fields.md)
* [Configuration des champs supplémentaires des articles](../configuration/extra-item-fields-setup.md)
