---
description: "Ouvrez directement un écran de NFS Mobile à partir d'un lien, par exemple une intervention ou un client."
---

# Ouvrir NFS Mobile avec un lien

## Vue d'ensemble

Un **lien profond** est un lien qui ouvre un écran donné de NFS Mobile. Lorsque vous appuyez dessus, dans un navigateur, un e-mail ou un message sur votre appareil, l'application s'ouvre sur l'écran vers lequel pointe le lien. Vous n'avez pas à vous connecter, à ouvrir le tableau de bord ou l'agenda, ni à rechercher vous-même l'intervention.

Un lien profond commence par **nfsmobile://**, au lieu de **https://** pour une page web. L'application enregistre ce lien auprès de votre appareil lors de son lancement.

## Avant de commencer

* NFS Mobile est installé sur votre appareil et vous l'avez lancé au moins une fois.
* Quelqu'un vous a donné le lien, par exemple dans un e-mail, un message ou une page web.

## Les liens que l'application comprend

| Lien | Écran qui s'ouvre |
| ---- | ----------------- |
| `nfsmobile://planning` | L'agenda |
| `nfsmobile://colleagues` | Les collègues |
| `nfsmobile://intervention/<number>` | L'intervention portant ce numéro, par exemple `nfsmobile://intervention/APPT_1959` |
| `nfsmobile://client/<number>` | La fiche client portant ce numéro, par exemple `nfsmobile://client/CUST_2048` |

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-links.png" alt="Liste de liens profonds dans un navigateur" width="300"><figcaption><p>Liens profonds dans une page web</p></figcaption></figure>

## Ouvrir un écran à partir d'un lien

1. Sur votre appareil, appuyez sur le lien.
2. L'application s'ouvre aussitôt. Si l'application est déjà en cours d'exécution, elle utilise l'instance qui tourne.
3. L'écran s'ouvre. Par exemple, **nfsmobile://colleagues** ouvre la carte de vos collègues.

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-colleagues.png" alt="Écran des collègues ouvert à partir d'un lien" width="300"><figcaption><p>Collègues, ouverts à partir d'un lien</p></figcaption></figure>

Un lien d'intervention ouvre l'intervention, et un lien de client ouvre la fiche client.

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-intervention.png" alt="Intervention ouverte à partir d'un lien" width="300"><figcaption><p>Intervention, ouverte à partir d'un lien</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-customer.png" alt="Fiche client ouverte à partir d'un lien" width="300"><figcaption><p>Fiche client, ouverte à partir d'un lien</p></figcaption></figure>

## Si vous êtes déconnecté

Si vous n'êtes pas connecté, le lien ouvre la page de connexion. Connectez-vous comme d'habitude. Lorsque la connexion réussit, l'application accède à l'écran du lien.

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-login.png" alt="Page de connexion après un lien" width="300"><figcaption><p>Page de connexion</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-afterlogin.png" alt="Intervention après la connexion" width="300"><figcaption><p>L'intervention s'ouvre après la connexion</p></figcaption></figure>

## Si l'application est fermée

L'application démarre, puis ouvre l'écran du lien. Le démarrage peut prendre quelques secondes.

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-coldsheet.png" alt="Intervention ouverte après le démarrage de l'application" width="300"><figcaption><p>Intervention ouverte après le démarrage de l'application</p></figcaption></figure>

## Si le lien ne fonctionne pas

| Cas | Ce qui se passe |
| --- | --------------- |
| Le numéro n'existe pas, ou l'intervention n'est pas dans l'application | Le message **L'élément demandé est introuvable** s'affiche. Appuyez sur **Accueil** pour accéder au tableau de bord. |
| Vous êtes déjà sur le tableau de bord | **Accueil** ne fait rien. |
| Le début du lien n'est pas **nfsmobile://**, ou il est mal orthographié | Il ne se passe rien. |
| Le nom de l'écran est incorrect | Il ne se passe rien. |

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-notfound.png" alt="L'élément demandé est introuvable" width="300"><figcaption><p>L'élément demandé est introuvable</p></figcaption></figure>

{% hint style="info" %}
Un lien ne contient ni mot de passe ni identifiant. Il indique seulement à l'application quel écran ouvrir. Vous devez toujours être connecté pour voir les données.
{% endhint %}

<!-- REVIEW: confirmer les noms définitifs des écrans dans les liens. Dans la démo, la page web affiche nfsmobile://collegues (mal orthographié), nfsmobile://intervention et nfsmobile://client, alors que le présentateur dit colleagues, interventions et customer. L'équipe a demandé d'utiliser des mots anglais, et de corriger "colleagues". Confirmer comment un utilisateur obtient ces liens (le premier client à les utiliser est une équipe partenaire) et si un lien planning ouvre l'agenda ou le tableau de bord. -->

## Rubriques associées

* [Tableau de bord](main-actions.md)
* [Agenda](calendar.md)
* [Consulter vos collègues](../menu/coworkers/view-your-coworkers.md)
* [Connexion](../app-launch/app-launch.md)
