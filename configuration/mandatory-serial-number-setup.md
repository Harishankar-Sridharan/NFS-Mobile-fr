---
description: "Rendez obligatoire le numéro de série d'articles sélectionnés, avec un champ logique sur le produit ou avec le type d'accès du filler."
---

# Configuration du numéro de série obligatoire

## Vue d'ensemble

Le numéro de série d'un article peut être rendu obligatoire de deux façons. Les deux fonctionnent pour les articles que votre planificateur ajoute dans NFS, et la seconde couvre aussi les articles que le technicien ajoute dans l'application.

| Méthode | Où la définir | Articles concernés |
| ------- | ------------- | ------------------ |
| **Un champ logique sur la ligne de produit** | Le projet du client, dans la liste des produits | Les produits issus du projet, un par un |
| **Le type d'accès du filler** | Le jeu de détails **productOrder** des paramètres personnalisés | Tous les articles qui utilisent ce champ, y compris les articles ajoutés dans l'application |

Un numéro de série obligatoire affiche un astérisque rouge (*) dans l'application et empêche de terminer l'intervention tant qu'il n'est pas enregistré. Voir [Scanner les numéros de série obligatoires](../intervention/mandatory-serial-number.md).

## Avant de commencer

* Le numéro de série est stocké dans un filler dédié, associé au code-barres de l'article. Voir [Configuration du numéro de série](serial-number-setup.md).
* Vous avez accès au module **Administration** et aux projets des clients.

## Rendre obligatoire le numéro de série d'un produit

1. Dans NFS, ouvrez la fiche **client**, puis l'onglet **projet**.
2. Dans la liste des produits du projet, trouvez la ligne de produit, par exemple **Renault**.
3. Cochez le champ logique associé au scan obligatoire, par exemple **logical3**. Laissez-le décoché pour un produit qui n'a pas besoin de numéro de série.
4. Enregistrez le projet.

Le projet est copié dans les rendez-vous. Le technicien voit l'astérisque sur le produit coché, et aucun astérisque sur les autres.

## Associer le champ logique dans le jeu de détails

Le champ logique doit être déclaré dans le jeu de détails afin que l'application sache qu'il signifie « scan obligatoire ».

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings.detailSets**, puis le jeu **productOrder**. Voir [Configuration des champs supplémentaires d'un article](extra-item-fields-setup.md).
3. Trouvez le nom **mandatory scan** et vérifiez qu'il est associé au champ logique que vous utilisez, par exemple **logical3**.
4. Cliquez sur **Enregistrer**.

## Rendre obligatoire le filler du numéro de série

1. Dans le même jeu **productOrder**, trouvez le filler qui contient le numéro de série, par exemple **filler5**.
2. Dans **detailSetFieldAccess**, changez son accès de **writable** à **mandatory**.
3. Cliquez sur **Enregistrer**.

Chaque article nécessite alors un numéro de série, y compris les articles que le technicien ajoute depuis le catalogue.

## Rendre le scan obligatoire pour les articles que le technicien ajoute

Les articles que le technicien ajoute depuis le catalogue sont appelés articles non planifiés. Ils suivent le champ logique de leur produit. Vous le définissez dans la fiche produit, avec une préférence.

1. Dans le module **Administration**, ouvrez **Collection de droits**, puis **Administration**. Dans **Produit**, activez **admin view product preference** et **admin update product preferences**.
2. Ouvrez **Personnalisation**, puis **Paramètres de l'application**. Sous **Administration**, sélectionnez **product preferences**. Dans **logical product**, saisissez le numéro du champ logique, par exemple **3**. C'est le même numéro que celui auquel **mandatory scan** est associé dans le jeu de détails.
3. Dans **product data items**, définissez le champ **logical3** : son libellé, par exemple **additional field.logical3**, et son type **cases à cocher**.
4. Déconnectez-vous puis reconnectez-vous au back-office.
5. Dans le module **Administration**, ouvrez **Produit**, puis un produit, par exemple **Volvo**. L'onglet **Préférences** s'affiche.
6. Cochez **logical3** pour chaque produit dont le numéro de série doit être scanné. Laissez-le décoché pour les autres.
7. Dans NFS Mobile, déconnectez-vous puis reconnectez-vous.

L'application marque comme obligatoire le numéro de série d'un produit coché, même lorsque le technicien l'ajoute. Un produit qui n'est pas coché n'est pas obligatoire. Voir [Scanner les numéros de série obligatoires](../intervention/mandatory-serial-number.md).

Lorsque rien de tout cela n'est configuré, l'application conserve son comportement précédent.

## Définir une condition pour les articles planifiés

Pour les articles que le planificateur commande dans NFS, la règle peut dépendre d'une condition. Voir [Configuration de la condition de validation avant fin](pre-ending-validation-setup.md).

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, déconnectez-vous puis reconnectez-vous. L'application charge les nouveaux paramètres à la connexion.
2. Ouvrez une intervention en cours, appuyez sur **Articles**, puis ouvrez un article.
3. Vérifiez l'astérisque sur **Numéro de série**.
4. Essayez de terminer l'intervention sans numéro de série. Le message **Articles – Veuillez renseigner le numéro de série pour :** s'affiche.

{% hint style="warning" %}
Une modification du jeu de détails s'applique à tous les utilisateurs de l'application. Testez-la d'abord sur un environnement de test.
{% endhint %}

<!-- REVIEW: la démo montre ces paramètres rapidement. Confirmer le nom du champ qui contient l'association « mandatory scan », si le champ logique l'emporte sur le type d'accès du filler pour un produit du projet, et la version de NFS nécessaire. -->

## Rubriques associées

* [Configuration de la condition de validation avant fin](pre-ending-validation-setup.md)
* [Scanner les numéros de série obligatoires](../intervention/mandatory-serial-number.md)
* [Configuration du numéro de série](serial-number-setup.md)
* [Configuration des champs supplémentaires d'un article](extra-item-fields-setup.md)
