---
description: "Donnez à un rendez-vous un code que les utilisateurs peuvent scanner pour l'ouvrir dans NFS Mobile."
---

# Configuration du code de scan d'une intervention

## Vue d'ensemble

Dans la démonstration, le code d'un rendez-vous est enregistré dans un champ supplémentaire du rendez-vous, par exemple **Extra filler 1**, avec la valeur **scan_APPT_1738**. Lorsqu'un utilisateur scanne un code-barres ou un code QR portant cette valeur, l'application ouvre le rendez-vous. Consultez [Ouvrir une intervention par un scan](../main-actions/open-an-intervention-with-a-scan.md).

## Définir le code d'un rendez-vous

1. Dans NFS, ouvrez le rendez-vous.
2. Dans **Champs supplémentaires**, saisissez le code dans le champ prévu à cet effet, par exemple **Extra filler 1**. Saisissez **scan_APPT_1738** dans la démonstration.
3. Enregistrez le rendez-vous.

## Créer le code-barres

1. Utilisez un générateur de codes-barres ou de codes QR.
2. Saisissez la même valeur que le code du rendez-vous.
3. Choisissez **Code QR**, ou un autre type que l'application peut lire, puis imprimez-le ou affichez-le.

## Vérifier le résultat dans l'application

1. Actualisez vos données dans NFS Mobile.
2. Dans les options de l'agenda, appuyez sur **Accéder à une intervention** et scannez le code.
3. Le rendez-vous s'ouvre.

<!-- REVIEW: la démonstration montre le code dans le champ supplémentaire du rendez-vous et le code QR généré, mais pas le paramètre qui associe ce champ. Donner le nom du champ ou du paramètre que l'application utilise, ainsi que la liste des types de codes-barres qu'elle lit. -->

## Rubriques associées

* [Ouvrir une intervention par un scan](../main-actions/open-an-intervention-with-a-scan.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
