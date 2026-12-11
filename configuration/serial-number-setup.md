---
description: "Choisissez où NFS stocke le numéro de série scanné dans NFS Mobile."
---

# Configuration du numéro de série

## Vue d'ensemble

Lorsqu'un utilisateur terrain scanne ou saisit un numéro de série pour un article, NFS Mobile l'envoie à NFS avec l'intervention. Le back-office décide dans quel champ des détails du rendez-vous le numéro est stocké. Par configuration, le numéro de série est associé à un champ filler du détail de la commande de produit. Dans la démo, il est stocké dans **Detail filler5**.

Le numéro appartient à la ligne d'article d'un seul rendez-vous. Il n'est pas stocké sur le produit. Consultez [Scanner ou saisir un numéro de série](../intervention/scan-a-serial-number.md).

## Vérifier le résultat dans NFS

1. Dans NFS Mobile, scannez ou saisissez un numéro de série pour un article, puis terminez l'intervention. Consultez [Scanner ou saisir un numéro de série](../intervention/scan-a-serial-number.md#envoyer-les-numeros-de-serie).
2. Dans NFS, actualisez la fiche du rendez-vous.
3. Dans les détails de la commande de produit, regardez la colonne filler à laquelle le numéro de série est associé, par exemple **Detail filler5**.
4. Vérifiez que chaque article affiche son numéro de série. Un article sans numéro de série a une cellule vide.

## Afficher les détails de la commande de produit avec la vue dédiée

Les détails de la commande de produit peuvent être affichés avec une présentation dédiée, avec une recherche et des champs dédiés tels que la quantité livrée et la quantité retournée. Vous pouvez aussi ajouter des champs supplémentaires qui ne sont pas prévus.

1. Dans NFS, ouvrez les paramètres CRM, puis la définition des valeurs des détails de projet.
2. Définissez à true les deux paramètres de l'affichage de la commande de produit.
3. Actualisez la page.
4. Ouvrez le rendez-vous. Les détails de la commande de produit s'affichent avec la vue dédiée et la recherche.

La vue dédiée et l'ancienne vue en tableau fonctionnent toutes deux avec NFS Mobile.

<!-- REVIEW: la démo montre ces écrans rapidement. Donner les noms exacts des paramètres (page.crm.project.details.fields...), la propriété qui associe le numéro de série au filler (le présentateur mentionne product.order.mapping.append.user... et otmobile.settings, « Define otmobile's configuration »), le bon profil d'accès, et si le filler utilisé pour le numéro de série peut être modifié. Dans la démo, la vue dédiée n'affichait pas la colonne du numéro de série tant que le filler n'était pas défini comme visible (filler5 et filler7 ont été mentionnés) ; confirmer la procédure. -->

{% hint style="warning" %}
Testez la modification sur un environnement de test avant de l'appliquer en production. Un paramètre mal défini peut bloquer l'affichage des détails du rendez-vous.
{% endhint %}

## Rubriques associées

* [Configuration du numéro de série obligatoire](mandatory-serial-number-setup.md)
* [Configuration des règles de codes de scan](scan-code-rules-setup.md)
* [Paramètres de l'application NFS Mobile](application-settings.md)
* [Scanner ou saisir un numéro de série](../intervention/scan-a-serial-number.md)
* [Configuration mobile](README.md)
