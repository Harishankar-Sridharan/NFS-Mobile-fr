---
description: "Trouvez et lisez les paramètres de NFS Mobile dans le back-office."
---

# Paramètres de l'application pour NFS Mobile

## Vue d'ensemble

Les paramètres de NFS Mobile sont regroupés sous **OTMobile** dans la page **Paramètres de l'application** du module Administration. Le groupe principal est **otmobile.settings**.

## Ouvrir les paramètres

1. Dans le module **Administration**, dans le menu de gauche, ouvrez **Personnalisation**, puis appuyez sur **Paramètres de l'application**.
2. Dans le filtre en haut de la liste, saisissez **otm**. La liste n'affiche que les groupes qui contiennent ce texte.
3. Sous **Application**, ouvrez **OTMobile**, puis sélectionnez **otmobile.settings**.

<figure><img src="../.gitbook/assets/nfs-mobile-config-search-settings.png" alt="Groupes OTMobile dans les paramètres de l'application" width="600"><figcaption><p>Groupes OTMobile dans les paramètres de l'application</p></figcaption></figure>

Les paramètres du groupe sélectionné s'affichent à droite. Chaque ligne indique le nom du paramètre, sa valeur et une description.

## Groupes de paramètres

| Groupe | Description |
| ------ | ----------- |
| **otmobile.settings** | Les paramètres principaux de l'application : actions disponibles pour l'utilisateur, signatures, recherche et affichage. |
| **otmobile.settings.alertMessages** | Les messages d'alerte de l'application. |
| **otmobile.settings.customLink** | Liens personnalisés. |
| **otmobile.settings.customer.dataItems** | Éléments de données affichés pour les clients. |
| **otmobile.settings.dataItems** | Éléments de données affichés pour les interventions. |
| **otmobile.settings.detailSets** | Ensembles de détails. |
| **otmobile.settings.linkedEvents** | Événements liés. |
| **otmobile.settings.project.dataItems** | Éléments de données affichés pour les projets. |
| **otmobile.settings.splashScreen** | L'écran de démarrage de l'application. |
| **otmobile.settings.statusColors** | Les couleurs des statuts des interventions. |

<!-- REVIEW: la vidéo nomme les groupes mais ne les ouvre pas, sauf otmobile.settings. Confirmer le rôle de chaque groupe et rédiger ses paramètres. Les descriptions ci-dessus viennent uniquement des noms des groupes. -->

## Paramètres de otmobile.settings

Entre autres, le groupe contient les paramètres suivants.

| Paramètre | Description |
| --------- | ----------- |
| **canFillClientReport** | Est-il possible de remplir un rapport client ? |
| **canAddMissionsPhotos** | Est-il possible d'ajouter des photos à une mission ? |
| **canAskUnavailabilities** | Est-il possible de demander des indisponibilités ? Voir [Configuration des jours d'indisponibilité](unavailability-days-setup.md). |
| **numberAllowedDaysAgoToCreateUnavailabilities** | Jusqu'à combien de jours en arrière est-il possible de créer des indisponibilités ? Voir [Configuration des jours d'indisponibilité](unavailability-days-setup.md). |
| **canAskOptimizedMissions** | Est-il possible de demander une mission optimisée ? |
| **canAskImmediateMissionsAround** | Est-il possible de demander d'optimiser une mission autour de moi ? |
| **canReoptimizeDay** | Est-il possible de demander de ré-optimiser une journée ? |
| **useCombinedMissions** | Traiter les missions comme combinées pour un jour donné. |
| **displayRests** | Afficher les repos. Il contrôle aussi les nuits d'hôtel. Voir [Configuration des nuits d'hôtel](hotel-nights-setup.md). |
| **scanControlRegex** | Le motif auquel un numéro de série scanné doit correspondre. Voir [Configuration des règles des codes de scan](scan-code-rules-setup.md). |
| **useSurveyReports** | Remplir des rapports d'enquête. |
| **mandatoryMissionsPhotosNumber** | Nombre de photos obligatoires à prendre par mission. **0** signifie que les photos ne sont pas obligatoires. Voir [Configuration des photos requises](required-photos-setup.md). |
| **hideRemarkTab** | Masquer l'onglet **Remarques**. Voir [Configuration de l'onglet Remarques](remarks-tab-setup.md). |
| **agendaViewTime** | Comment les heures s'affichent dans la vue agenda : **SCHEDULED** (par défaut) affiche l'heure planifiée, **ANNOUNCED** l'heure annoncée. |
| **cancelledStatus...** | Lorsqu'une intervention est annulée avec **Abandonner**, son statut est **SUSPENDED** au lieu du statut habituel **REMOVED**. Voir [Configuration des missions abandonnées](abandoned-missions-setup.md). |

Pour les paramètres de signature, voir [Paramètres de signature](signature-settings.md). Pour les paramètres de recherche à proximité, voir [Paramètres de recherche à proximité](search-around-settings.md).

## Enregistrer les paramètres

1. Modifiez la valeur d'un paramètre. Un interrupteur active ou désactive un paramètre, et une liste vous permet de sélectionner une valeur.
2. Appuyez sur **Enregistrer** en haut à droite de la page. Pour annuler vos modifications, appuyez sur **Réinitialiser**.

<!-- REVIEW: la vidéo n'enregistre aucune modification dans les paramètres de l'application. Confirmer qu'un bouton Enregistrer et un bouton Réinitialiser s'appliquent, et quand les utilisateurs mobiles reçoivent les nouvelles valeurs. -->

## Rubriques associées

* [Configuration mobile](README.md)
* [Paramètres de signature](signature-settings.md)
