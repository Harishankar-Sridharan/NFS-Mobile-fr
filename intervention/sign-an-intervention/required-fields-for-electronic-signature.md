---
description: "Complétez les coordonnées du contact et du technicien dont la signature électronique a besoin, avant de signer de façon sécurisée."
---

# Renseigner les champs requis pour la signature électronique

## Vue d'ensemble

Le back-office ne peut créer la signature électronique que si certains champs sont renseignés, pour le contact principal du client et pour le technicien. NFS Mobile vérifie désormais ces champs pour vous. Auparavant, l'application ne pouvait afficher que l'erreur **Impossible de récupérer la signature électronique**. Désormais, elle vous indique quels champs sont manquants et ouvre la fiche du contact afin que vous puissiez les renseigner.

## Avant de commencer

* L'intervention est en cours. La signature n'est disponible qu'après son démarrage. Consultez [Démarrer une intervention](../start-an-intervention.md).
* Votre entreprise utilise la signature sécurisée. Consultez [Signer de façon sécurisée](sign-securely.md).

## Champs requis

| Personne | Champs requis |
| -------- | ------------- |
| **Contact** (contact principal du client) | **Prénom**, **Nom**, **E-mail professionnel**, **Téléphone portable** |
| **Technicien** (vous) | **Prénom**, **Nom de famille**, **E-mail professionnel**, **Téléphone portable** |

## Trouver les champs manquants

1. Sur la page **Intervention**, appuyez sur **Terminer**.
2. Sur la page **Signer l'intervention**, appuyez sur **De façon sécurisée**.
3. Si un champ requis est vide, le message **Informations obligatoires requises** s'affiche. Il liste les champs manquants pour le **Contact** et pour le **Technicien**.

<figure><img src="../../.gitbook/assets/nfs-mobile-esign-missing-fields.png" alt="Informations obligatoires requises" width="300"><figcaption><p>Informations obligatoires requises</p></figcaption></figure>

4. Appuyez sur **OK**.

## Mettre à jour le contact

Lorsqu'il manque des informations au contact, l'application ouvre la fiche **Contact principal**.

1. Vérifiez les coordonnées du contact. Les champs vides, tels que l'e-mail et le téléphone portable, ne sont pas affichés.

<figure><img src="../../.gitbook/assets/nfs-mobile-esign-contact-sheet.png" alt="Fiche du contact principal" width="300"><figcaption><p>Fiche du contact principal</p></figcaption></figure>

2. Appuyez sur l'icône de crayon en haut à droite. La page **Modifier le contact** s'ouvre.
3. Renseignez **Nom**, **Prénom**, **E-mail professionnel**, **Téléphone professionnel** si nécessaire, et **Téléphone portable**.

<figure><img src="../../.gitbook/assets/nfs-mobile-esign-contact-email.png" alt="Page Modifier le contact" width="300"><figcaption><p>Page Modifier le contact</p></figcaption></figure>

4. Appuyez sur le bouton d'enregistrement. Le message **Mise à jour des coordonnées du contact du site** s'affiche, puis **Contact du site mis à jour avec succès**.

<figure><img src="../../.gitbook/assets/nfs-mobile-esign-contact-saved.png" alt="Contact du site mis à jour avec succès" width="300"><figcaption><p>Contact du site mis à jour</p></figcaption></figure>

5. Revenez à la page **Signer l'intervention** et appuyez de nouveau sur **De façon sécurisée**.

## Mettre à jour les coordonnées du technicien

Si les coordonnées du technicien sont incomplètes, le message ne liste que les champs du **Technicien**.

<figure><img src="../../.gitbook/assets/nfs-mobile-esign-technician-fields.png" alt="Champs du technicien manquants" width="300"><figcaption><p>Champs du technicien manquants</p></figcaption></figure>

L'application n'a pas d'écran pour modifier vos propres coordonnées. Demandez à votre administrateur de les renseigner, dans le back-office. Puis actualisez vos données. Consultez [Actualiser vos données](../../main-actions/refresh-your-data.md).

{% hint style="info" %}
Votre nom de famille est déjà renseigné, car il est obligatoire lors de la création de la ressource dans le back-office. Les champs qui peuvent encore manquer sont le prénom, l'e-mail professionnel et le téléphone portable.
{% endhint %}

## Poursuivre avec la signature

1. Lorsque tous les champs sont renseignés, appuyez sur **De façon sécurisée**. Cette option est maintenant sélectionnée.
2. Le message **Une demande de signature électronique sera envoyée dès que l'intervention sera terminée** s'affiche.

<figure><img src="../../.gitbook/assets/nfs-mobile-esign-securely-selected.png" alt="De façon sécurisée sélectionné" width="300"><figcaption><p>De façon sécurisée sélectionné</p></figcaption></figure>

3. Terminez l'intervention. Si votre entreprise exige des photos, prenez-les d'abord. Consultez [Prendre les photos requises](../required-photos.md).
4. Dans **Terminer l'intervention**, appuyez sur **Confirmer**.
5. Attendez **Envoi des données en cours**. La page **Signature électronique** s'ouvre et charge le document. Cela peut prendre du temps.
6. Lisez le message **Comment signer mon document ?**, puis poursuivez comme dans [Signer de façon sécurisée](sign-securely.md).

<figure><img src="../../.gitbook/assets/nfs-mobile-esign-how-to-sign.png" alt="Comment signer mon document" width="300"><figcaption><p>Comment signer mon document</p></figcaption></figure>

{% hint style="info" %}
Vous pouvez toujours passer de la signature sécurisée à la signature à la main. La nouvelle vérification ne s'applique qu'à la signature sécurisée. Consultez [Signer à la main](sign-by-hand.md).
{% endhint %}

<!-- REVIEW: confirmer la liste exacte des champs requis (le message dans la vidéo montre Prénom, Nom, E-mail professionnel et Téléphone portable pour le contact, et Prénom, E-mail professionnel et Téléphone portable pour le technicien) et si la vérification s'applique lorsqu'un utilisateur bloqué par un champ manquant choisit de signer à la main. -->

## Rubriques associées

* [Signer de façon sécurisée](sign-securely.md)
* [Signer à la main](sign-by-hand.md)
* [Paramètres de signature](../../configuration/signature-settings.md)
* [Actualiser vos données](../../main-actions/refresh-your-data.md)
