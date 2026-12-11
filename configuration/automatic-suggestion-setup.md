---
description: "Activez la géolocalisation par zone qui permet à l'application de suggérer la prochaine intervention près du technicien."
---

# Configuration de la suggestion automatique

## Vue d'ensemble

Un paramètre de **otmobile.settings** relatif à la géolocalisation par zone détermine si l'application suggère les interventions d'elle-même. Lorsqu'il est à **true**, l'application suggère une intervention lorsque le technicien se trouve à moins de 500 mètres de son adresse et que son heure est dans moins de 30 minutes. Consultez [Obtenir des suggestions d'interventions près de vous](../main-actions/suggested-interventions.md).

| Valeur | Effet |
| ------ | ----- |
| **true** | L'application suggère les interventions. |
| **false** | L'application ne suggère rien. |

Ce paramètre n'est pas dédié à cette fonctionnalité. Le présentateur indique qu'il existait déjà, et que sa description est **Can use geofencing for user**.

## Avant de commencer

* Vous avez accès au module **Administration**. Consultez [Paramètres de l'application pour NFS Mobile](application-settings.md).
* Vos utilisateurs savent que l'application utilise leur position. Le mode confidentialité d'un utilisateur arrête les suggestions. Consultez [Mode confidentialité](../menu/coworkers/privacy-mode.md).

## Activer la suggestion

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**.
3. Dans le filtre, saisissez **geofenc** pour trouver le paramètre.
4. Activez l'interrupteur.
5. Cliquez sur **Enregistrer**, puis demandez aux utilisateurs de se déconnecter et de se reconnecter.

## Ce dont l'utilisateur a besoin

* L'intervention est **Acceptée**, ou le technicien l'a commencée, et elle n'a pas encore démarré.
* Le mode confidentialité est désactivé, et la localisation et les notifications sont autorisées pour l'application.

<!-- REVIEW: la démonstration ne montre pas l'écran du paramètre. Donner son nom exact dans otmobile.settings. Les règles (500 mètres, 30 minutes, 10 minutes d'ignorance, vérification toutes les deux minutes) viennent du présentateur. Confirmer si elles peuvent être modifiées. -->

## Rubriques associées

* [Obtenir des suggestions d'interventions près de vous](../main-actions/suggested-interventions.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Paramètres du planning et des indisponibilités](planning-and-unavailability-settings.md)
