---
description: "Calculez le prix de chaque article et le total de l'intervention, taxe comprise."
---

# Calculer le prix des articles

## Vue d'ensemble

La page **Articles** peut calculer un prix pour chaque article de deux façons :

* À partir du **catalogue de produits** : l'application multiplie le prix unitaire de chaque produit par sa quantité.
* À partir d'un **service externe personnalisé** : l'application envoie les articles à une adresse web que définit votre entreprise, et récupère les prix. Pour chaque article, le service renvoie désormais le prix hors taxe, le montant de la taxe et le prix toutes taxes comprises, et pour l'intervention le taux de taxe et le total. Auparavant, il ne renvoyait que le total.

Le calcul ne démarre plus automatiquement à l'ouverture de l'intervention. Il démarre uniquement lorsque vous appuyez sur le bouton calculatrice.

## Avant de commencer

* L'intervention est en cours. Le bouton calculatrice apparaît une fois l'intervention démarrée. Voir [Démarrer une intervention](start-an-intervention.md).
* L'intervention contient des articles. Voir [Ajouter des articles à une intervention](add-items-to-an-intervention.md).
* Votre administrateur a configuré le calcul des prix. Voir [Configuration du calcul des prix](../configuration/price-calculation-setup.md).

## Ouvrir les articles

1. Sur la page **Intervention**, appuyez sur **Articles**.
2. La page **Articles** liste les articles, avec le nombre d'articles et le prix total en haut.

<figure><img src="../.gitbook/assets/nfs-mobile-price-articles.png" alt="Page Articles" width="300"><figcaption><p>Page Articles d'une intervention en cours</p></figcaption></figure>

## Calculer le prix

1. En bas de l'écran, appuyez sur le bouton calculatrice.
2. Patientez pendant que **Calcul du prix** s'affiche. L'application envoie la demande à votre service de prix.

<figure><img src="../.gitbook/assets/nfs-mobile-price-calculating.png" alt="Calcul du prix" width="300"><figcaption><p>Calcul du prix</p></figcaption></figure>

3. La page **Résultat** s'ouvre. Pour chaque article, elle affiche la quantité, le nom et les prix : le prix hors taxe (**HT**), la taxe (**TVA**) et le prix toutes taxes comprises (**TTC**). Les libellés suivent la langue de votre appareil.

<figure><img src="../.gitbook/assets/nfs-mobile-price-result.png" alt="Page Résultat" width="300"><figcaption><p>Page Résultat avec le détail de chaque article</p></figcaption></figure>

En bas de la page, vérifiez :

| Champ | Description |
| ----- | ----------- |
| **TVA** | Le taux de taxe, par exemple **20 %**. |
| **Nombre d'articles** | Le nombre total d'articles, par exemple **12**. |
| **Prix total** | Le prix total toutes taxes comprises. |

4. Appuyez sur **Fermer** pour revenir à la page **Articles**. Le prix total est affiché en haut.

## Recalculer après une modification

Lorsque vous modifiez les articles, le prix que vous avez calculé n'est plus valide, et l'application l'affiche barré.

1. Ajoutez ou supprimez des articles, ou modifiez une quantité.

<figure><img src="../.gitbook/assets/nfs-mobile-price-invalid.png" alt="Prix barré" width="300"><figcaption><p>Le prix est barré après une modification</p></figcaption></figure>

2. Appuyez de nouveau sur le bouton calculatrice.

<figure><img src="../.gitbook/assets/nfs-mobile-price-result-two.png" alt="Nouveau résultat" width="300"><figcaption><p>Nouveau résultat avec 13 articles</p></figcaption></figure>

3. Pour ajouter un article qui n'était pas planifié, appuyez sur le bouton panier, filtrez par famille de produits, puis choisissez le produit. Voir [Ajouter des articles à une intervention](add-items-to-an-intervention.md#rechercher-dans-le-catalogue).

<figure><img src="../.gitbook/assets/nfs-mobile-price-families.png" alt="Familles de produits" width="300"><figcaption><p>Familles de produits</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-price-catalogue-loading.png" alt="Chargement des produits" width="300"><figcaption><p>Chargement des produits</p></figcaption></figure>

4. Appuyez encore une fois sur le bouton calculatrice. Dans l'exemple, l'intervention prévoyait 12 articles et le technicien en a ajouté deux, donc le résultat affiche 14 articles.

<figure><img src="../.gitbook/assets/nfs-mobile-price-articles-added.png" alt="Articles ajoutés" width="300"><figcaption><p>Articles ajoutés à l'intervention</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-price-result-fourteen.png" alt="Résultat avec 14 articles" width="300"><figcaption><p>Résultat avec 14 articles</p></figcaption></figure>

{% hint style="warning" %}
Si vous terminez l'intervention avec un prix barré, l'application n'envoie aucun prix à NFS, car le prix n'est pas valide. Recalculez toujours après une modification, et avant de terminer.
{% endhint %}

## Terminer l'intervention

1. Faites signer l'intervention et ajoutez les photos, si votre entreprise les exige. Voir [Faire signer une intervention](sign-an-intervention/README.md).

<figure><img src="../.gitbook/assets/nfs-mobile-price-signature.png" alt="Signature" width="300"><figcaption><p>Signature</p></figcaption></figure>

2. Appuyez sur **Terminer**, puis sur **Confirmer**.

<figure><img src="../.gitbook/assets/nfs-mobile-price-finish.png" alt="Terminer l'intervention" width="300"><figcaption><p>Terminer l'intervention</p></figcaption></figure>

3. Attendez le message qui confirme que l'intervention est terminée.

<figure><img src="../.gitbook/assets/nfs-mobile-price-completed.png" alt="Intervention terminée" width="300"><figcaption><p>Intervention terminée</p></figcaption></figure>

## Ce que NFS reçoit

Lorsque vous terminez l'intervention, l'application envoie les prix à NFS :

* Le **total toutes taxes comprises** et le **total hors taxe** du rendez-vous.
* Pour chaque article qui a un prix, trois montants, enregistrés dans les détails de sa commande de produit : le total hors taxe, le montant de la taxe et le total toutes taxes comprises.

Un article pour lequel le service n'a renvoyé aucun prix, par exemple un article ajouté dans l'application, contient **0** dans ces champs.

Le calcul fonctionne hors ligne comme les autres données de l'intervention. S'il n'y a pas de réseau lorsque vous terminez, les données sont conservées et envoyées au retour du réseau.

<!-- REVIEW: la démo vérifie les valeurs dans NFS dans la liste des produits, et les trois montants de chaque article sont associés aux champs quantity5, quantity6 et quantity7. Confirmer la signification de chacun (hors taxe, montant de la taxe, toutes taxes comprises), et si le prix est aussi recalculé automatiquement lorsque vous supprimez un article. L'équipe a dit que ce n'est pas le cas aujourd'hui. -->

## Rubriques associées

* [Ajouter des articles à une intervention](add-items-to-an-intervention.md)
* [Configuration du calcul des prix](../configuration/price-calculation-setup.md)
* [Terminer une intervention](finish-an-intervention.md)
