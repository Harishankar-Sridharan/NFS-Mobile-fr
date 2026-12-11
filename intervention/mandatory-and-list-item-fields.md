---
description: "Choisissez une valeur dans une liste déroulante et remplissez les champs obligatoires des articles que vous avez utilisés."
---

# Champs obligatoires et listes déroulantes sur les articles

## Vue d'ensemble

Les champs supplémentaires d'un article prennent désormais en charge deux comportements de plus :

* Une **liste déroulante** : le champ propose une liste de valeurs à choisir.
* Des **champs obligatoires** : un astérisque rouge signale un champ que vous devez remplir. L'application ne vous laisse pas terminer l'intervention tant que les champs des articles que vous avez utilisés ne sont pas remplis.

Votre administrateur configure ces comportements. Voir [Configuration des champs supplémentaires d'article](../configuration/extra-item-fields-setup.md#listes-deroulantes-et-champs-obligatoires). Pour les autres types de champs, voir [Consulter et modifier les champs supplémentaires d'un article](edit-extra-item-fields.md).

## Avant de commencer

* Vous avez démarré l'intervention. Vous ne pouvez modifier les champs qu'après le démarrage. Voir [Démarrer une intervention](start-an-intervention.md).
* L'intervention contient des articles, avec des champs supplémentaires. Voir [Ajouter des articles à une intervention](add-items-to-an-intervention.md).

## Reconnaître un champ obligatoire

1. Sur la page **Intervention**, appuyez sur **Articles**, puis appuyez sur un article.
2. Sur la page **Détails**, regardez les libellés des champs supplémentaires. Un astérisque rouge (*) après le libellé signale un champ obligatoire, par exemple **Logical 3***.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-mandatory-asterisks.png" alt="Champs supplémentaires obligatoires" width="300"><figcaption><p>Champs supplémentaires obligatoires</p></figcaption></figure>

Le **Numéro de série** d'un article peut aussi être obligatoire. Voir [Scanner ou saisir un numéro de série](scan-a-serial-number.md).

<figure><img src="../.gitbook/assets/nfs-mobile-extra-scan-mandatory.png" alt="Numéro de série obligatoire" width="300"><figcaption><p>Numéro de série obligatoire</p></figcaption></figure>

## Choisir une valeur dans une liste déroulante

1. Appuyez sur l'icône de crayon du champ, par exemple **Filler 9**.
2. Sur la page **Modifier l'information**, appuyez sur **Choisir une valeur**.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-dropdown-field.png" alt="Champ de liste déroulante" width="300"><figcaption><p>Champ de liste déroulante</p></figcaption></figure>

3. Sélectionnez une valeur dans la liste, par exemple **Option 2**.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-dropdown-open.png" alt="Liste de valeurs" width="300"><figcaption><p>Liste de valeurs</p></figcaption></figure>

4. Appuyez sur le bouton vert d'enregistrement.
5. La page **Détails** affiche la valeur que vous avez choisie.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-dropdown-selected.png" alt="Valeur sélectionnée" width="300"><figcaption><p>Valeur sélectionnée</p></figcaption></figure>

## Remplir les autres champs

Saisissez une valeur dans chaque champ obligatoire, comme pour les autres types de champs.

* Un champ de texte : saisissez le texte.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-text-entry.png" alt="Champ de texte" width="300"><figcaption><p>Champ de texte</p></figcaption></figure>

* Un champ de lien : saisissez l'adresse du lien.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-url-entry.png" alt="Champ de lien" width="300"><figcaption><p>Champ de lien</p></figcaption></figure>

* Un champ de date : sélectionnez la date, puis appuyez sur **Ok**.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-date-entry.png" alt="Champ de date" width="300"><figcaption><p>Champ de date</p></figcaption></figure>

* Le numéro de série : scannez un code, ou appuyez sur le bouton du clavier pour le saisir. Vous pouvez ensuite le modifier ou le supprimer.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-scan-typing.png" alt="Saisie du numéro de série" width="300"><figcaption><p>Saisie du numéro de série</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-extra-scan-saved.png" alt="Numéro de série enregistré" width="300"><figcaption><p>Numéro de série enregistré</p></figcaption></figure>

## Si un champ obligatoire est vide

1. Sur la page **Intervention**, appuyez sur **Terminer**.
2. Si un champ obligatoire d'un article que vous avez utilisé est vide, le message **Articles – Veuillez remplir tous les champs obligatoires des articles utilisés** s'affiche.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-mandatory-alert.png" alt="Veuillez remplir tous les champs obligatoires" width="300"><figcaption><p>Message lorsque des champs obligatoires sont vides</p></figcaption></figure>

3. Appuyez sur **Ok**.
4. Remplissez les champs manquants, puis appuyez de nouveau sur **Terminer**.

## Seuls les articles que vous avez utilisés sont contrôlés

Le contrôle ne s'applique qu'aux articles que vous avez **utilisés**, c'est-à-dire dont la quantité n'est pas zéro. Un article dont la quantité est **0** est prévu mais non utilisé : ses champs obligatoires peuvent donc rester vides.

Dans l'exemple, les articles prévus sont à **0**, et seul l'article qui a été utilisé est contrôlé.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-items-zero.png" alt="Articles avec une quantité de zéro" width="300"><figcaption><p>Les articles dont la quantité est 0 ne sont pas contrôlés</p></figcaption></figure>

## Terminer l'intervention

Lorsque tous les champs obligatoires des articles que vous avez utilisés sont remplis :

1. Appuyez sur **Terminer**. Prenez les photos obligatoires et signez, si votre entreprise l'exige.
2. Dans **Terminer l'intervention**, appuyez sur **Confirmer**.

<figure><img src="../.gitbook/assets/nfs-mobile-extra-complete-confirm.png" alt="Terminer l'intervention" width="300"><figcaption><p>Terminer l'intervention</p></figcaption></figure>

Dans NFS, les valeurs des champs apparaissent dans la liste des produits pour les articles que vous avez utilisés.

<!-- REVIEW : à la fin de la démonstration, la requête vers NFS a échoué pour une autre mise à jour de statut, mais les valeurs des champs obligatoires ont bien été mises à jour pour l'article utilisé. Le présentateur prévoyait de vérifier la cause. Confirmer le comportement en cas d'échec d'une requête, et si le contrôle s'applique aussi aux articles ajoutés depuis le catalogue. -->

## Rubriques associées

* [Consulter et modifier les champs supplémentaires d'un article](edit-extra-item-fields.md)
* [Scanner ou saisir un numéro de série](scan-a-serial-number.md)
* [Configuration des champs supplémentaires d'article](../configuration/extra-item-fields-setup.md)
* [Terminer une intervention](finish-an-intervention.md)
