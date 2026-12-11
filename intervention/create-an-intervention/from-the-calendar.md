---
description: "Créez une intervention depuis l'agenda, depuis le menu d'une intervention ou depuis un client, et choisissez un site à proximité ou un prospect."
---

# Créer une intervention depuis l'agenda

## Vue d'ensemble

Vous pouvez créer une intervention à partir de trois endroits : les options de l'agenda, le menu d'une intervention et le menu d'un client. L'application vous propose d'abord les sites proches de vous, et un carnet d'adresses vous donne accès à tous vos sites et prospects.

## Avant de commencer

* Vous êtes connecté et votre agenda est ouvert. Voir [Agenda](../../main-actions/calendar.md).
* Votre appareil peut fournir sa position. Sans position, l'application ouvre directement le carnet d'adresses.

## Ouvrir la création depuis l'agenda

1. Dans la barre de navigation, appuyez sur l'icône **Agenda**.
2. Appuyez sur l'icône des options à droite de la barre supérieure.
3. Dans **Actions**, appuyez sur **Créer une intervention**.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-options.png" alt="Créer une intervention dans les options de l'agenda" width="300"><figcaption><p>Créer une intervention dans les options de l'agenda</p></figcaption></figure>

Vous pouvez aussi ouvrir la création depuis le menu d'une intervention, avec **Nouvelle intervention**, et depuis le menu d'un client. Voir [Créer une intervention](README.md) et [Créer une intervention pour un site](../../customer-directory/create-an-intervention-for-a-site.md).

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-menu.png" alt="Menu avec Nouvelle intervention" width="300"><figcaption><p>Menu avec Nouvelle intervention</p></figcaption></figure>

## Choisir un site à proximité

1. Patientez pendant que le message **Chargement des sites à proximité** s'affiche.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-loading.png" alt="Chargement des sites à proximité" width="300"><figcaption><p>Chargement des sites à proximité</p></figcaption></figure>

2. La liste **Sites à proximité** affiche les sites proches de votre position, avec leur distance.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-nearby.png" alt="Sites à proximité" width="300"><figcaption><p>Sites à proximité</p></figcaption></figure>

3. Appuyez sur le site.

La distance, le nombre de résultats et le temps de trajet de cette liste sont définis par votre administrateur. Voir [Paramètres de recherche à proximité](../../configuration/search-around-settings.md).

## Choisir un site ou un prospect dans le carnet d'adresses

1. En bas de la liste **Sites à proximité**, appuyez sur **Accéder au carnet d'adresses**.
2. Appuyez sur **Sites** ou **Prospects**.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-addressbook.png" alt="Carnet d'adresses avec l'onglet Prospects" width="300"><figcaption><p>Carnet d'adresses avec l'onglet Prospects</p></figcaption></figure>

3. Appuyez sur le client ou le prospect.

Si aucun site n'est proche de vous, le message **Aucun site à proximité** s'affiche. Appuyez sur **Accéder au carnet d'adresses** pour choisir un client.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-none.png" alt="Aucun site à proximité" width="300"><figcaption><p>Aucun site à proximité</p></figcaption></figure>

## Vérifier le site ou le prospect sélectionné

La page **Créer une intervention** affiche une carte avec la photo du site, ou une icône par défaut s'il n'en a pas, le titre **Site sélectionné** ou **Prospect sélectionné**, son nom et son adresse. Appuyez sur **MODIFIER** pour en choisir un autre.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-selected.png" alt="Site sélectionné" width="300"><figcaption><p>Site sélectionné</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-lead.png" alt="Prospect sélectionné" width="300"><figcaption><p>Prospect sélectionné</p></figcaption></figure>

## Créer l'intervention

Sous **Action requise**, choisissez comment créer l'intervention :

* **Intervenir maintenant** crée l'intervention et la démarre immédiatement. Voir [Intervenir maintenant](intervene-now.md).
* **Choisir un créneau disponible** et **Demander un créneau** planifient l'intervention sur un créneau. Voir [Demander un créneau](request-a-slot.md).

1. Appuyez sur **Intervenir maintenant**.
2. Choisissez le **Groupe d'interventions** et le **Type d'intervention**, puis appuyez sur **Continuer**.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-type.png" alt="Groupe et type de l'intervention" width="300"><figcaption><p>Groupe et type de l'intervention</p></figcaption></figure>

3. Remplissez les informations complémentaires, ajoutez des documents si nécessaire, puis appuyez sur **Envoyer la demande**.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-additional.png" alt="Informations complémentaires" width="300"><figcaption><p>Informations complémentaires</p></figcaption></figure>

4. Le message **Intervention créée et démarrée avec succès** s'affiche. L'agenda est actualisé, et la nouvelle intervention est en cours, avec ses documents et ses informations complémentaires.

<figure><img src="../../.gitbook/assets/nfs-mobile-instant-created.png" alt="Nouvelle intervention dans l'agenda" width="300"><figcaption><p>Nouvelle intervention dans l'agenda</p></figcaption></figure>

{% hint style="info" %}
L'intervention que vous créez avec **Intervenir maintenant** prend la date de l'application et l'heure actuelle. Sa durée est la durée par défaut du groupe et du type que vous choisissez, et vous pouvez la modifier. Dans le back-office, son statut est **Réalisée**, et dans l'application, il est **Démarrée**. Pour la voir dans votre agenda, votre administrateur doit ajouter **Réalisée** au filtre de statut de l'export du planning.
{% endhint %}

{% hint style="info" %}
Pour un client qui n'existe pas encore, créez d'abord un prospect, puis créez l'intervention. Le menu d'un prospect propose aussi **Nouvelle intervention**. Vous pouvez aussi créer le prospect et l'intervention en une seule chaîne. Voir [Créer un prospect et une intervention immédiate](new-lead-and-instant-intervention.md).
{% endhint %}

<!-- REVIEW: confirmer la différence entre Choisir un créneau disponible et Demander un créneau, si Intervenir maintenant est disponible pour un prospect, et le texte exact du message lorsqu'aucun site n'est proche ("Aucun site à proximité"). L'équipe a demandé de créer une intervention directement après la création d'un prospect, sans revenir à la liste. -->

## Rubriques associées

* [Créer une intervention](README.md)
* [Choisir le site](choose-the-site.md)
* [Intervenir maintenant](intervene-now.md)
* [Demander un créneau](request-a-slot.md)
* [Paramètres de recherche à proximité](../../configuration/search-around-settings.md)