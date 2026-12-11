---
description: "Scannez le numéro de série de chaque article que votre entreprise rend obligatoire, avant de terminer l'intervention."
---

# Scanner les numéros de série obligatoires

## Vue d'ensemble

Votre entreprise peut décider que le numéro de série d'un article est **obligatoire**. L'application marque le champ d'un astérisque rouge (*). Elle ne vous laisse pas terminer l'intervention tant que le numéro de série de chaque article obligatoire n'est pas enregistré. La règle peut être différente pour chaque produit : un produit peut exiger un numéro de série alors qu'un autre non.

## Avant de commencer

* Vous avez démarré l'intervention. Consultez [Démarrer une intervention](start-an-intervention.md).
* Votre administrateur a rendu les numéros de série obligatoires. Consultez [Configuration du numéro de série obligatoire](../configuration/mandatory-serial-number-setup.md).
* Vous vous êtes déconnecté puis reconnecté après que votre administrateur a modifié le paramètre.
* L'application est autorisée à utiliser la caméra de votre appareil.

## Reconnaître un numéro de série obligatoire

1. Sur la page **Intervention**, appuyez sur **Articles**, puis appuyez sur un article.
2. Sur la page **Détails**, regardez le champ **Numéro de série**.
   * Un astérisque rouge (*) après le libellé signifie que le numéro de série est obligatoire.
   * Aucun astérisque signifie que vous pouvez terminer l'intervention sans lui.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-serial-required.png" alt="Numéro de série obligatoire" width="300"><figcaption><p>Numéro de série avec un astérisque : obligatoire</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-serial-optional.png" alt="Numéro de série facultatif" width="300"><figcaption><p>Numéro de série sans astérisque : facultatif</p></figcaption></figure>

## Enregistrer le numéro de série

1. Appuyez sur le bouton de scan à droite du champ **Numéro de série**.
2. Pointez la caméra vers le code-barres ou le QR code. Le titre de la caméra affiche le nom de l'article, par exemple **Scan : Hammer**.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-camera.png" alt="Scanner le numéro de série" width="300"><figcaption><p>Scanner le numéro de série</p></figcaption></figure>

3. Lorsque le code est lu, la page **Détails** l'affiche dans le champ **Numéro de série**, avec un bouton rouge de suppression à sa droite.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-scanned.png" alt="Numéro de série enregistré" width="300"><figcaption><p>Numéro de série enregistré</p></figcaption></figure>

Pour saisir le numéro à la place, ou pour scanner un code restreint, consultez [Scanner ou saisir un numéro de série](scan-a-serial-number.md) et [Accepter uniquement les codes de scan valides](valid-scan-codes.md).

## Si un numéro de série est manquant

1. Sur la page **Intervention**, appuyez sur **Terminer**.
2. Si un numéro de série est manquant, le message **Articles – Veuillez renseigner le numéro de série pour :** s'affiche. Il liste les articles qui en ont encore besoin, par exemple **Copy of VOLVO**.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-alert-one.png" alt="Veuillez renseigner le numéro de série pour" width="300"><figcaption><p>Message qui liste les articles à scanner</p></figcaption></figure>

3. Appuyez sur **OK**.
4. Ouvrez chaque article listé et enregistrez son numéro de série. Puis appuyez de nouveau sur **Terminer**.

Si plusieurs articles sont manquants, le message les liste tous.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-alert-renault.png" alt="Numéro de série manquant pour Renault" width="300"><figcaption><p>Message pour un autre article</p></figcaption></figure>

## Articles que vous ajoutez vous-même

Un article que vous ajoutez depuis le catalogue suit la règle du paramètre du champ numéro de série. Si son champ numéro de série est obligatoire, l'application le demande aussi.

La règle suit aussi le produit. Un produit que votre administrateur a marqué comme obligatoire affiche l'astérisque rouge, même lorsque vous l'ajoutez vous-même. Un produit qui n'est pas marqué n'affiche aucun astérisque.

<figure><img src="../.gitbook/assets/nfs-mobile-unplannedscan-details.png" alt="Numéro de série obligatoire sur un article que vous avez ajouté" width="300"><figcaption><p>Numéro de série d'un article que vous avez ajouté : obligatoire</p></figcaption></figure>

Si vous essayez de terminer sans lui, le message **Articles – Veuillez renseigner tous les champs obligatoires des articles utilisés** nomme le produit, par exemple **VOLVO**.

<figure><img src="../.gitbook/assets/nfs-mobile-unplannedscan-alert.png" alt="Message qui nomme le produit" width="300"><figcaption><p>Message qui nomme le produit</p></figcaption></figure>

## Articles commandés par le planificateur

Pour un article qui était prévu, votre administrateur peut ajouter une condition, par exemple une quantité supérieure à 3. Le scan n'est obligatoire que tant que la condition est vraie. Lorsque vous modifiez la quantité d'un article, le scan peut devenir obligatoire ou facultatif.

<figure><img src="../.gitbook/assets/nfs-mobile-plannedscan-items.png" alt="Articles d'une intervention" width="300"><figcaption><p>Articles d'une intervention</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-plannedscan-details.png" alt="Détails d'un article avec sa quantité" width="300"><figcaption><p>Quantité d'un article</p></figcaption></figure>

Si rien n'est défini pour la condition, l'application conserve son comportement précédent. Consultez [Configuration de la condition de validation avant clôture](../configuration/pre-ending-validation-setup.md).

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-added-item.png" alt="Article ajouté depuis le catalogue" width="300"><figcaption><p>Article ajouté depuis le catalogue</p></figcaption></figure>

Si un autre champ obligatoire d'un article que vous avez utilisé est vide, le message **Articles – Veuillez renseigner tous les champs obligatoires des articles utilisés** s'affiche. Consultez [Champs obligatoires et listes déroulantes sur les articles](mandatory-and-list-item-fields.md).

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-alert-items.png" alt="Veuillez renseigner tous les champs obligatoires" width="300"><figcaption><p>Message lorsque d'autres champs obligatoires sont vides</p></figcaption></figure>

{% hint style="info" %}
La vérification porte sur les articles que vous avez utilisés. Un article avec une quantité de **0** n'est pas vérifié. Consultez [Champs obligatoires et listes déroulantes sur les articles](mandatory-and-list-item-fields.md#seuls-les-articles-que-vous-avez-utilises-sont-controles).
{% endhint %}

<!-- REVIEW: l'équipe a convenu d'améliorer le message « Veuillez renseigner tous les champs obligatoires des articles utilisés » pour qu'il nomme le produit et le champ manquants, comme le fait le message du numéro de série. Mettre à jour cette page lorsque ce sera fait. Confirmer aussi si un produit que vous avez ajouté depuis le catalogue suit la règle du numéro de série ou seulement la règle du filler dédié. -->

## Rubriques associées

* [Scanner ou saisir un numéro de série](scan-a-serial-number.md)
* [Champs obligatoires et listes déroulantes sur les articles](mandatory-and-list-item-fields.md)
* [Accepter uniquement les codes de scan valides](valid-scan-codes.md)
* [Configuration du numéro de série obligatoire](../configuration/mandatory-serial-number-setup.md)
* [Configuration de la condition de validation avant clôture](../configuration/pre-ending-validation-setup.md)
* [Terminer une intervention](finish-an-intervention.md)
