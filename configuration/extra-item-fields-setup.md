---
description: "Ajoutez des champs supplémentaires aux articles d'une intervention, afin que les techniciens puissent voir et modifier plus d'informations."
---

# Configuration des champs supplémentaires des articles

## Vue d'ensemble

Les articles d'une intervention utilisent les **détails de commande de produit** de NFS. Ils comportent des champs fixes que l'application connaît déjà, tels que la référence de l'article, la quantité commandée et le prix unitaire. Vous pouvez ajouter jusqu'à six **champs supplémentaires** de différents types. NFS Mobile les affiche sur la page **Détails** de chaque article, et le technicien peut les modifier. Voir [Afficher et modifier les champs supplémentaires d'un article](../intervention/edit-extra-item-fields.md).

## Avant de commencer

* Vous avez accès au module **Administration**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
* Vous savez quelles informations vous voulez afficher : un texte, un lien, une case à cocher, un nombre ou une date.

## Configurer les champs supplémentaires

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings.detailSets**.
3. Trouvez l'ensemble **productOrder**.

<figure><img src="../.gitbook/assets/nfs-mobile-config-product-order-fields.png" alt="Ensemble de détails productOrder" width="600"><figcaption><p>Ensemble de détails productOrder</p></figcaption></figure>

4. Ajoutez vos champs supplémentaires à la fin de chacun de ces paramètres, dans le même ordre pour tous. Séparez les valeurs par des virgules.

| Paramètre | Description |
| --------- | ----------- |
| **detailSetFieldName** | Le nom du champ dans le modèle d'échange. Il relie le champ à un champ des détails de commande de produit, par exemple **filler8**, **filler13**, **logical3**, **quantity5**, **date1**. |
| **detailSetFieldDatatype** | Le type du champ : **filler** (texte), **url** (lien), **logical** (case à cocher), **quantity** (nombre) ou **date**. |
| **detailSetFieldLabel** | Le libellé affiché sous la valeur. Saisissez un texte simple, ou le nom d'une clé de ressource de l'application, par exemple **otmobile.detailsetfield.productOrder.filler8**. |
| **detailSetFieldId** | L'identifiant du champ, par exemple **FILLER8**, **LOGICAL3**, **QUANTITY5**, **DATETIME1**. |
| **detailSetFieldAccess** | L'accès du technicien : **readonly**, **writable** ou **mandatory**. |
| **detailSetFieldPossibleValues** | Les valeurs possibles du champ. Laissez-le vide s'il n'y a pas de liste. |

5. Cliquez sur **Enregistrer** en haut à droite de la page.

### Exemple

La démo ajoute six champs :

| Champ | Type | Accès | Libellé |
| ----- | ---- | ----- | ------- |
| filler8 | Texte | Lecture seule | Test label 8 |
| filler13 | Texte | Modifiable | Filler 13 |
| filler15 | Lien (URL) | Modifiable | Filler 15 |
| logical3 | Case à cocher | Modifiable | Logical 3 |
| quantity5 | Nombre | Modifiable | Quantity 5 |
| date1 | Date | Modifiable | Date 1 |

## Listes déroulantes et champs obligatoires

Vous pouvez proposer une liste de valeurs pour un champ texte, et rendre des champs obligatoires.

1. Dans **detailSetFieldPossibleValues**, saisissez les valeurs de la liste pour le champ. Séparez les valeurs d'une liste par des points-virgules, et les champs par des virgules. Conservez la même position que le champ, et laissez les autres positions vides. Par exemple, **Option 1;Option 2;Option 3** pour le champ **Filler 9**.
2. Dans **detailSetFieldAccess**, définissez l'accès d'un champ sur **mandatory** au lieu de **writable**.
3. Cliquez sur **Enregistrer**.

| Paramètre | Résultat dans l'application |
| --------- | --------------------------- |
| Un champ texte avec des valeurs possibles | Le champ est une liste déroulante. L'utilisateur appuie sur **Choisir une valeur** et sélectionne une valeur. |
| Accès **mandatory** | Un astérisque rouge s'affiche après le libellé. L'utilisateur doit renseigner le champ avant de terminer l'intervention. |

Le contrôle ne s'applique qu'aux articles que le technicien a utilisés, c'est-à-dire dont la quantité n'est pas nulle. Voir [Champs obligatoires et listes déroulantes sur les articles](../intervention/mandatory-and-list-item-fields.md).

## Afficher les champs dans NFS

Dans NFS, les détails de commande de produit d'un rendez-vous affichent les champs standard et vos champs supplémentaires dans la **Liste des produits**. Vous pouvez aussi ajouter d'autres champs non prévus.

1. Ouvrez le rendez-vous.
2. Dans la **Liste des produits**, trouvez les colonnes de vos champs supplémentaires, par exemple **logical3**, **quantity5**, **date1**, **filler8** et **filler13**.
3. Saisissez les valeurs prévues pour chaque produit.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-backoffice-after.png" alt="Liste des produits dans NFS" width="600"><figcaption><p>Liste des produits d'un rendez-vous dans NFS</p></figcaption></figure>

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, actualisez vos données. Voir [Actualiser vos données](../main-actions/refresh-your-data.md).
2. Ouvrez une intervention, appuyez sur **Articles**, puis ouvrez un article.
3. Vérifiez que les champs supplémentaires s'affichent, avec une icône en forme de crayon sur les champs modifiables une fois l'intervention démarrée.

{% hint style="info" %}
Les champs supplémentaires utilisent les champs filler, logical, quantity et date de la commande de produit. Utilisez des champs que votre entreprise n'utilise pas déjà à une autre fin.
{% endhint %}

<!-- REVIEW : la démo présente ces paramètres rapidement et mentionne que jusqu'à six champs supplémentaires peuvent être configurés. Confirmez la limite exacte, la façon de nommer la clé de ressource d'un libellé, et l'identifiant à utiliser pour chaque type. La note du helpdesk sur cette fonctionnalité liste les valeurs utilisées ici. -->

## Rubriques associées

* [Afficher et modifier les champs supplémentaires d'un article](../intervention/edit-extra-item-fields.md)
* [Champs obligatoires et listes déroulantes sur les articles](../intervention/mandatory-and-list-item-fields.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Configuration du calcul des prix](price-calculation-setup.md)
