---
description: "Choisissez comment une intervention abandonnée est traitée dans NFS, et si l'application peut la redémarrer."
---

# Configuration des missions abandonnées

## Vue d'ensemble

Dans NFS Mobile, l'utilisateur appuie sur **Abandonner**. Dans le back-office, la même intervention porte un autre nom : **Supprimé** (annulé) ou **Suspendu** (en attente). Un paramètre détermine lequel des deux elle reçoit, et seules les interventions supprimées sont renvoyées à l'application. L'utilisateur peut alors les redémarrer.

| Statut dans NFS | Comportement |
| --------------- | ------------ |
| **Suspendu** (en attente) | Le rendez-vous est en attente. Il n'est pas disponible dans le planning et n'est pas envoyé à l'application. |
| **Supprimé** (annulé) | Le rendez-vous est annulé. NFS l'envoie à l'application, où il est affiché comme **Abandonnée**, et l'utilisateur peut le redémarrer. |

## Choisir le statut d'une intervention abandonnée

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Ouvrez **OTMobile**, puis **otmobile.settings**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
3. Recherchez le paramètre qui commence par **cancelledStatus**. Sa description est **When OTMobile mission is CANCELLED ('Abandon' button), OTGS status is SUSPENDED (instead of usual REMOVED status)**.
4. Activez-le pour attribuer le statut **Suspendu**, ou désactivez-le pour attribuer le statut **Supprimé**.
5. Appuyez sur **Enregistrer** en haut à droite de la page.

Pour permettre à l'utilisateur de redémarrer les interventions abandonnées, l'intervention doit être **Supprimée** : ce paramètre doit donc être désactivé.

## Envoyer les interventions abandonnées à l'application

Les interventions annulées s'affichent dans l'agenda de l'application uniquement lorsque l'envoi des rendez-vous annulés est activé dans NFS. Activez-le, puis demandez à vos utilisateurs d'actualiser leurs données.

## Trouver un rendez-vous abandonné dans NFS

1. Ouvrez les rendez-vous ou l'agenda du module **Planning**.
2. Filtrez la liste sur les rendez-vous abandonnés.
3. Cochez le rendez-vous à redémarrer.

<!-- REVIEW: la démo explique ces règles dans les questions de fin. Donner le nom exact du paramètre qui envoie les rendez-vous annulés à l'application, le nom complet du paramètre cancelledStatus, et l'écran permettant de filtrer les rendez-vous abandonnés dans NFS. -->

## Rubriques associées

* [Redémarrer une intervention abandonnée](../intervention/restart-an-abandoned-intervention.md)
* [Abandonner une intervention](../intervention/abandon-an-intervention.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
