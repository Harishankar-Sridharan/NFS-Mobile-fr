---
description: "Définissez les produits et les prix utilisés par la page Articles d'une intervention."
---

# Configuration du calcul des prix

## Vue d'ensemble

La page **Articles** d'une intervention liste des produits et calcule un prix total. Chaque produit est défini dans le back-office, avec son prix unitaire et son stock. L'application multiplie le prix unitaire par la quantité choisie par l'utilisateur.

Il existe deux façons de calculer le prix :

| Méthode | Description |
| ------- | ----------- |
| **Catalogue de produits** | L'application utilise le prix unitaire de chaque produit, défini dans le back-office. |
| **Service externe personnalisé** | L'application envoie les articles à une adresse web que vous définissez, et le service renvoie les prix. |

## Créer ou modifier un produit

1. Dans le module **Administration**, ouvrez **Données de l'entreprise**, puis **Produit**.
2. Ouvrez un produit, par exemple **Aigostar Adam 30GOM**.

<figure><img src="../.gitbook/assets/nfs-mobile-config-product-form.png" alt="Formulaire de produit" width="600"><figcaption><p>Formulaire de produit</p></figcaption></figure>

3. Renseignez les champs du produit.

| Champ                  | Description                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Nom**                | Le nom affiché dans l'application. Ce champ est obligatoire.                                                                    |
| **Référence externe**  | La référence du produit dans un autre système, par exemple **Adam**.                                                            |
| **Zone**               | La zone où le produit est disponible, par exemple **Toutes les zones**. Ce champ est obligatoire.                               |
| **Famille**            | La famille du produit, par exemple **Chaudière**. Ce champ est obligatoire. Les familles de produits sont définies dans **Famille de produits**. |
| **Prix unitaire**      | Le prix d'une unité, par exemple **50.0**. L'application l'utilise pour calculer le prix.                                       |
| **Stock**              | La quantité en stock, par exemple **50.0**.                                                                                     |
| **Durée**              | La durée du produit.                                                                                                            |

4. Enregistrez le produit.

## Utiliser un service externe personnalisé

1. Dans **Paramètres de l'application**, ouvrez **OTMobile**, puis **otmobile.settings**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
2. Trouvez les paramètres du calcul des prix, et saisissez l'adresse de votre service dans l'URL personnalisée.
3. Cliquez sur **Enregistrer**.

Le service renvoie désormais le détail de chaque article : le prix hors taxes, le montant de la taxe et le prix toutes taxes comprises, et pour l'ensemble de l'intervention le taux de taxe et le total. Auparavant, il ne renvoyait que le total.

{% hint style="warning" %}
Le nouveau comportement utilise une autre méthode de service web. Remplacez la valeur du paramètre personnalisé par la nouvelle. Elle figure dans le document de configuration du calcul des prix que votre équipe a partagé.
{% endhint %}

### Ajouter les champs pour le détail de chaque article

NFS Mobile enregistre les trois montants de chaque article dans les détails de commande de produit du rendez-vous. L'ensemble de détails **productOrder** doit comporter ces trois champs, associés à **quantity5**, **quantity6** et **quantity7** :

| Champ | Contenu |
| ----- | ------- |
| **quantity5** | Le total hors taxes de l'article. |
| **quantity6** | Le montant de la taxe de l'article. |
| **quantity7** | Le total toutes taxes comprises de l'article. |

Sans ces champs, l'application ne peut pas envoyer les prix des articles à NFS.

{% hint style="info" %}
Cette fonctionnalité nécessite une version récente de NFS dans le back-office et la dernière version de l'application.
{% endhint %}

<!-- REVIEW : la démo explique les champs et la nouvelle méthode de service web mais ne montre pas les noms exacts du paramètre personnalisé et de la nouvelle valeur. Indiquez-les, et confirmez l'ordre des trois champs. -->

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, ouvrez une intervention et appuyez sur **Articles**. Le produit est listé avec son prix unitaire, par exemple **Boiler - UP ET : €50.00**.
2. Choisissez une quantité, puis appuyez sur le bouton calculatrice. La page **Résultat** affiche le prix. Voir [Calculer le prix des articles](../intervention/calculate-item-prices.md).

## Rubriques associées

* [Ajouter des articles à une intervention](../intervention/add-items-to-an-intervention.md)
* [Calculer le prix des articles](../intervention/calculate-item-prices.md)
* [Configuration mobile](README.md)

