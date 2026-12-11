---
description: "Affichez ou masquez le raccourci Remarques sur la page Intervention de l'application."
---

# Configuration de l'onglet Remarques

## Vue d'ensemble

Par défaut, le raccourci **Remarques** s'affiche sur la page **Intervention** dès que l'intervention est démarrée, et il reste affiché après qu'elle est terminée. Le paramètre **hideRemarkTab** vous permet de le masquer. Sa description est **Hide remark tab?**

| Valeur | Effet |
| ------ | ----- |
| Désactivé (par défaut) | Le raccourci **Remarques** est affiché. Le texte saisi par l'utilisateur est envoyé à NFS avec l'intervention et apparaît dans le rapport de visite. |
| Activé (**true**) | Le raccourci **Remarques** est masqué pour l'intervention. L'utilisateur ne peut pas saisir de remarques. |

Le paramètre détermine si une intervention peut avoir un commentaire général.

## Masquer ou afficher l'onglet Remarques

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Ouvrez **OTMobile**, puis **otmobile.settings**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
3. Faites défiler jusqu'à **hideRemarkTab**.

<figure><img src="../.gitbook/assets/nfs-mobile-config-hide-remark-tab.png" alt="Paramètre hideRemarkTab" width="600"><figcaption><p>Paramètre hideRemarkTab</p></figcaption></figure>

4. Activez le commutateur pour masquer l'onglet, ou désactivez-le pour l'afficher.
5. Appuyez sur **Enregistrer** en haut à droite de la page.

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, déconnectez-vous, puis reconnectez-vous.
2. Ouvrez une intervention et démarrez-la.
3. Regardez les raccourcis en haut de la page **Intervention**. Avec le paramètre activé, **Remarques** n'est pas affiché. Avec le paramètre désactivé, il est affiché.

Voir [Ajouter des photos et des remarques](../intervention/photos-and-remarks.md#afficher-ou-masquer-longlet-remarques).

<!-- REVIEW: le présentateur montre qu'une remarque saisie lorsque l'onglet était affiché est reportée dans le rapport de visite dans NFS, et qu'une remarque saisie avant que l'onglet soit masqué n'est pas envoyée. Confirmer le champ du rendez-vous qui reçoit la remarque, et confirmer la valeur par défaut. -->

## Rubriques associées

* [Ajouter des photos et des remarques](../intervention/photos-and-remarks.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
