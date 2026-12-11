---
description: "Exigez un nombre minimum de photos avant qu'un utilisateur terrain puisse terminer une intervention."
---

# Configuration des photos requises

## Vue d'ensemble

Le paramètre **mandatoryMissionsPhotosNumber** fait deux choses à la fois : il rend les photos obligatoires et il définit le nombre minimum de photos. Il fonctionne comme les paramètres de signature **workerMustSignMissions**, qui rendent la signature obligatoire. Voir [Paramètres de signature](signature-settings.md).

| Valeur | Effet |
| ------ | ----- |
| **0** (par défaut) | Les photos ne sont pas obligatoires. L'utilisateur peut terminer une intervention sans photo. |
| Un nombre, par exemple **4** | L'utilisateur doit prendre au moins ce nombre de photos avant de terminer l'intervention. |

## Définir le nombre de photos

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Ouvrez **OTMobile**, puis **otmobile.settings**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
3. Trouvez **mandatoryMissionsPhotosNumber**, sous **canAddMissionsPhotos**. Sa description est **Nombre de photos obligatoires à prendre par mission**.

<figure><img src="../.gitbook/assets/nfs-mobile-config-mandatory-photos.png" alt="Paramètre mandatoryMissionsPhotosNumber" width="600"><figcaption><p>Paramètre mandatoryMissionsPhotosNumber</p></figcaption></figure>

4. Saisissez le nombre de photos, par exemple **4**.
5. Appuyez sur **Enregistrer** en haut à droite de la page.

{% hint style="warning" %}
Les photos ne peuvent être prises que si **canAddMissionsPhotos** est activé.
{% endhint %}

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, déconnectez-vous, puis reconnectez-vous. La nouvelle valeur est chargée à la connexion.
2. Ouvrez une intervention en cours. Le raccourci **Photos** affiche une alerte.
3. Ouvrez **Photos**. La page affiche **Photos requises : 0 / 4**.

Voir [Prendre les photos requises](../intervention/required-photos.md).

<!-- REVIEW: confirmer la position du paramètre (il est listé après canAddMissionsPhotos dans la démo), si canAddMissionsPhotos doit être activé, et si une actualisation suffit à la place d'une nouvelle connexion. -->

## Rubriques associées

* [Prendre les photos requises](../intervention/required-photos.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Paramètres de signature](signature-settings.md)
