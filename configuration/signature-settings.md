---
description: "Définissez si les signatures sont possibles, obligatoires et électroniques."
---

# Paramètres de signature

## Vue d'ensemble

Les paramètres de signature déterminent ce qui se passe lorsqu'un utilisateur termine une intervention dans NFS Mobile : si l'intervention peut être signée, qui doit signer, et si la signature est électronique.

## Ouvrir les paramètres de signature

1. Ouvrez **otmobile.settings**. Consultez [Paramètres de l'application pour NFS Mobile](application-settings.md#ouvrir-les-parametres).
2. Trouvez les paramètres de signature.

<figure><img src="../.gitbook/assets/nfs-mobile-config-signature-settings.png" alt="Paramètres de signature" width="600"><figcaption><p>Paramètres de signature</p></figcaption></figure>

## Paramètres

| Paramètre | Description |
| --------- | ----------- |
| **canSignMissions** | Est-il possible de signer les missions ? |
| **customerMustSignMissions** | La signature des missions est-elle obligatoire pour les clients ? |
| **canSignMissionsByWorker** | Est-il possible de signer les missions pour les intervenants ? |
| **workerMustSignMissions** | La signature des missions est-elle obligatoire pour les intervenants ? |
| **signatureFormat** | Le format des signatures. **PNG** est la valeur par défaut. |
| **canUseElectronicSignature** | Est-il possible de signer une mission électroniquement ? |
| **mustUseElectronicSignature** | La signature électronique est-elle obligatoire ? |

Chaque paramètre est un interrupteur, réglé sur **true** ou **false**. **signatureFormat** est une liste.

## Modifier un paramètre

1. Activez ou désactivez l'interrupteur d'un paramètre.
2. Appuyez sur **Enregistrer** en haut à droite de la page.

Lorsque **canUseElectronicSignature** est activé, la page **Signer l'intervention** de l'application propose **De façon sécurisée**. Consultez [Faire signer une intervention](../intervention/sign-an-intervention/README.md).

## Champs obligatoires pour la signature électronique

Pour créer la signature électronique, le back-office a besoin que certains champs soient renseignés. L'application les vérifie avant de demander la signature, et affiche **Informations obligatoires requises** lorsqu'un champ manque.

| Personne | Champs obligatoires |
| -------- | ------------------- |
| **Contact** (contact principal du client) | Prénom, Nom, E-mail professionnel, Téléphone portable |
| **Technicien** (l'utilisateur connecté) | Prénom, Nom de famille, E-mail professionnel, Téléphone portable |

Les utilisateurs peuvent mettre à jour le contact dans l'application. Ils ne peuvent pas mettre à jour leurs propres informations de technicien dans l'application : renseignez-les donc dans la ressource de l'utilisateur dans le back-office. Le **Nom de famille** est toujours renseigné, car il est obligatoire lors de la création d'une ressource. Demandez ensuite à l'utilisateur d'actualiser ses données. Consultez [Renseigner les champs obligatoires pour la signature électronique](../intervention/sign-an-intervention/required-fields-for-electronic-signature.md).

## Vérifier les signatures

Les signatures dessinées dans l'application sont enregistrées avec l'intervention. Dans le back-office, ouvrez les images liées du rendez-vous. Chaque signature est un fichier image, par exemple **WorkerSignature.png** et **_ClientSignature.png**, listé sous le type de document **Rapport**.

<!-- REVIEW: la vidéo montre les images de signature dans le back-office mais ne montre pas comment ouvrir la page des images liées. Confirmer le chemin dans le back-office et ajouter une capture d'écran. -->

## Rubriques associées

* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Signer de façon sécurisée](../intervention/sign-an-intervention/sign-securely.md)
* [Renseigner les champs obligatoires pour la signature électronique](../intervention/sign-an-intervention/required-fields-for-electronic-signature.md)
