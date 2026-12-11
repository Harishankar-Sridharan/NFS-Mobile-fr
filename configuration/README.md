---
description: "Configurez NFS Mobile depuis le back-office."
---

# Configuration mobile

## Vue d'ensemble

Cette section s'adresse aux administrateurs. Elle décrit les paramètres du back-office qui modifient le comportement de NFS Mobile pour les utilisateurs terrain : les actions qu'ils peuvent effectuer, le fonctionnement des signatures et des prix, et le comportement de la recherche autour d'une position.

Les sujets sont regroupés en sous-sections :

| Sous-section | Ce qu'elle couvre |
| ------------ | ----------------- |
| [Paramètres de l'application et de l'affichage](application-and-display-settings.md) | Les paramètres généraux, l'unité des distances, la recherche autour d'une position, l'onglet Remarques et les journaux de localisation. |
| [Paramètres des interventions et des rapports](intervention-and-report-settings.md) | Les signatures, les photos, les rapports, les interventions abandonnées et les codes de scan. |
| [Paramètres des articles et des prix](item-and-price-settings.md) | Les produits, les prix, les numéros de série et les champs supplémentaires des articles. |
| [Paramètres de planification et d'indisponibilité](planning-and-unavailability-settings.md) | Les nuits d'hôtel et les indisponibilités de l'agenda. |

Cette section couvre :

| Sujet | Description |
| ----- | ----------- |
| [Paramètres de l'application pour NFS Mobile](application-settings.md) | Trouvez et lisez les paramètres **otmobile.settings**. |
| [Paramètres de signature](signature-settings.md) | Définissez si les signatures sont possibles, obligatoires et électroniques. |
| [Paramètres de recherche à proximité](search-around-settings.md) | Définissez les limites de la recherche de sites et de prospects autour d'une position. |
| [Configuration du calcul des prix](price-calculation-setup.md) | Définissez les produits et les prix utilisés par la page Articles d'une intervention. |
| [Configuration du numéro de série obligatoire](mandatory-serial-number-setup.md) | Rendez obligatoire le numéro de série de certains articles. |
| [Configuration des règles des codes de scan](scan-code-rules-setup.md) | Limitez les codes que l'application accepte pour un numéro de série. |
| [Configuration du numéro de série](serial-number-setup.md) | Choisissez où NFS enregistre le numéro de série scanné dans l'application. |
| [Configuration des photos requises](required-photos-setup.md) | Exigez un nombre minimum de photos avant qu'une intervention soit terminée. |
| [Configuration de l'onglet Remarques](remarks-tab-setup.md) | Affichez ou masquez le raccourci Remarques. |
| [Configuration des missions abandonnées](abandoned-missions-setup.md) | Choisissez comment les interventions abandonnées sont gérées et redémarrées. |
| [Configuration des journaux de localisation](location-logs-setup.md) | Trouvez les journaux de localisation et définissez le suivi. |
| [Configuration de l'unité de mesure](measurement-unit-setup.md) | Choisissez les kilomètres ou les miles dans le back-office. |
| [Configuration des champs supplémentaires des articles](extra-item-fields-setup.md) | Ajoutez des champs supplémentaires aux articles d'une intervention. |
| [Configuration des rapports obligatoires](mandatory-reports-setup.md) | Rendez les rapports d'enquête obligatoires avant qu'une intervention soit terminée. |
| [Configuration des tâches de scan](scan-task-setup.md) | Créez des tâches de scan, y compris des tâches dont le code est enregistré lors du premier scan. |
| [Configuration du code de scan d'intervention](intervention-scan-code-setup.md) | Donnez à un rendez-vous un code que les utilisateurs peuvent scanner. |
| [Configuration de l'échange](swap-interventions-setup.md) | Permettez aux utilisateurs d'échanger deux interventions. |
| [Configuration du déplacement d'intervention](move-intervention-setup.md) | Permettez aux utilisateurs de déplacer une intervention et de voir les raisons d'un refus. |
| [Configuration de l'historique](history-setup.md) | Activez l'historique des interventions et définissez le nombre maximum de résultats et les jours passés. |
| [Configuration de la suggestion automatique](automatic-suggestion-setup.md) | Activez la suggestion de la prochaine intervention près du technicien. |
| [Configuration des journaux de l'application](app-logs-setup.md) | Trouvez les journaux de l'application envoyés par les utilisateurs. |
| [Configuration du commentaire de tâche](task-comment-setup.md) | Choisissez où la raison d'un scan manuel est enregistrée. |
| [Configuration des libellés de boutons](button-labels-setup.md) | Renommez les boutons d'une intervention. |
| [Configuration du trajet de mission](mission-travel-setup.md) | Permettez aux utilisateurs terrain d'enregistrer leur trajet. |
| [Configuration de la vérification photo par IA](ai-photo-verification-setup.md) | Proposez ou exigez la vérification photo par IA avant qu'une intervention soit terminée. |
| [Configuration de la condition de validation avant clôture](pre-ending-validation-setup.md) | Rédigez la condition qui détermine si une intervention peut être terminée. |
| [Configuration des nuits d'hôtel](hotel-nights-setup.md) | Attribuez un hôtel à un technicien et affichez les repos. |
| [Configuration de la gestion de l'agenda](agenda-handling-setup.md) | Choisissez les champs supplémentaires qui apparaissent dans l'agenda. |
| [Configuration des groupes d'indisponibilité](unavailability-groups-setup.md) | Regroupez les types d'indisponibilité pour que les utilisateurs choisissent d'abord un groupe. |
| [Configuration des jours d'indisponibilité](unavailability-days-setup.md) | Autorisez les indisponibilités et définissez combien de jours passés les utilisateurs peuvent déclarer. |

## Avant de commencer

* Vous avez accès au module **Administration** de NFS. Voir Personnalisation > Paramètres de l'application.
* Vous savez quel comportement vous voulez modifier. Un paramètre modifie l'application pour tous ses utilisateurs, une fois qu'ils ont actualisé leurs données.

{% hint style="warning" %}
Testez une modification sur un environnement de test avant de l'appliquer en production.
{% endhint %}

<!-- REVIEW: la vidéo de la revue de sprint montre ces écrans mais ne nomme pas le profil ou le droit d'accès nécessaire pour les ouvrir. Confirmer ce point, et remplacer le lien de la première puce par la bonne page de la documentation du back-office. -->

## Rubriques associées

* [Paramètres](../main-actions/settings.md)
* [Faire signer une intervention](../intervention/sign-an-intervention/README.md)
* [Ajouter des articles à une intervention](../intervention/add-items-to-an-intervention.md)
