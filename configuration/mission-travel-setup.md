---
description: "Activez l'enregistrement du trajet vers une intervention, afin que les utilisateurs terrain voient le bouton Démarrer le trajet."
---

# Configuration du trajet de mission

## Vue d'ensemble

Un paramètre personnalisé détermine si les utilisateurs terrain peuvent enregistrer leur trajet vers une intervention. Lorsqu'il est activé, le bouton **Démarrer le trajet** apparaît après que l'utilisateur a accepté l'intervention. Voir [Enregistrer un trajet de mission](../intervention/record-a-mission-travel.md).

| Paramètre | Résultat dans NFS Mobile |
| --------- | ------------------------ |
| **canRecordTrips** activé | Le bouton **Démarrer le trajet** s'affiche après que l'utilisateur a accepté une intervention. |
| **canRecordTrips** désactivé | Le bouton ne s'affiche pas. L'utilisateur commence directement l'intervention. |

## Avant de commencer

* Vous avez accès au module **Administration**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).

## Activer l'enregistrement des trajets

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**.
3. Trouvez **canRecordTrips** : **Est-il possible d'enregistrer les trajets vers les missions ?** Activez-le.
4. Cliquez sur **Enregistrer**, puis demandez aux utilisateurs de se déconnecter et de se reconnecter.

## Vérifier le résultat

1. Dans NFS Mobile, acceptez une intervention. Le bouton **Démarrer le trajet** s'affiche.
2. Démarrez, mettez en pause, reprenez et terminez un trajet.
3. Dans NFS, ouvrez le rendez-vous et actualisez-le. La fiche affiche le statut d'avancement et la durée réelle.

{% hint style="info" %}
Pour obtenir une distance précise, les utilisateurs doivent autoriser la localisation **en permanence** et désactiver l'optimisation de la batterie pour l'application.
{% endhint %}

<!-- REVIEW: la démo montre le paramètre canRecordTrips dans la liste des paramètres de l'application. Confirmer son chemin exact, et le rôle de canPauseMissions, qui se trouve à côté, pour la pause et la reprise d'une mission. -->

## Rubriques associées

* [Enregistrer un trajet de mission](../intervention/record-a-mission-travel.md)
* [Paramètres des interventions et des rapports](intervention-and-report-settings.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
