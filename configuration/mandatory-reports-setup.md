---
description: "Décidez quels rapports de questionnaire un utilisateur terrain doit compléter avant de terminer une intervention."
---

# Configuration des rapports obligatoires

## Vue d'ensemble

Dans le back-office, chaque rapport de questionnaire possède une colonne **Obligatoire**. Lorsqu'elle vaut **Oui**, l'application marque le rapport comme obligatoire et bloque la fin de l'intervention tant que l'utilisateur ne l'a pas complété. Voir [Compléter les rapports de questionnaire obligatoires](../intervention/mandatory-survey-reports.md).

Cela fonctionne comme la signature obligatoire et les photos obligatoires. Voir [Paramètres de signature](signature-settings.md) et [Configuration des photos obligatoires](required-photos-setup.md).

## Avant de commencer

* Vous avez accès à la page **Rapport** du back-office.
* Les rapports de questionnaire existent dans **Modèle de formulaire**. Vous pouvez en créer un nouveau ou ouvrir un rapport existant.

## Rendre un rapport obligatoire

1. Dans le back-office, ouvrez **Rapport**, puis l'onglet **Modèle de formulaire**.
2. Dans la liste, recherchez le rapport, par exemple **SurveyJs report 2**.
3. Dans la colonne **Obligatoire**, sélectionnez **Oui**. Sélectionnez **Non** si le rapport est facultatif.

<figure><img src="../.gitbook/assets/nfs-mobile-config-report-mandatory.png" alt="Modèle de formulaire avec la colonne Obligatoire" width="600"><figcaption><p>Modèle de formulaire avec la colonne Obligatoire</p></figcaption></figure>

| Colonne | Description |
| ------ | ----------- |
| **Nom du rapport** | Le nom du rapport de questionnaire. |
| **Statut** | **Actif** ou non. Seuls les rapports actifs sont disponibles. |
| **Obligatoire** | **Oui** lorsque l'utilisateur doit compléter le rapport avant de terminer l'intervention. |
| **Groupe d'interventions** | Le groupe d'interventions auquel le rapport s'applique, par exemple **Installation**. Laissez-le vide pour l'appliquer à toutes. |
| **Type d'intervention** | Le type de tâche auquel le rapport s'applique. |

4. Appuyez ou cliquez ailleurs pour enregistrer la valeur.

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, actualisez vos données. Voir [Actualiser vos données](../main-actions/refresh-your-data.md).
2. Ouvrez une intervention et appuyez sur **Rapports**. Les rapports obligatoires sont marqués d'un cercle orange.
3. Essayez de terminer l'intervention sans les compléter. Le message **Veuillez remplir les champs obligatoires du rapport pour continuer** s'affiche.

{% hint style="info" %}
Un rapport n'apparaît dans une intervention que si son groupe d'interventions ou son type de tâche correspond. Un rapport sans groupe et sans type apparaît dans toutes les interventions.
{% endhint %}

<!-- REVIEW : confirmer que la valeur Obligatoire est enregistrée lorsque vous la sélectionnez (il n'y a pas de bouton d'enregistrement dans la vidéo), et quand les utilisateurs reçoivent la modification (à la prochaine actualisation ou à la prochaine connexion). Confirmer aussi l'effet du groupe d'interventions et du type d'intervention. -->

## Rubriques associées

* [Compléter les rapports de questionnaire obligatoires](../intervention/mandatory-survey-reports.md)
* [Configuration des photos obligatoires](required-photos-setup.md)
* [Paramètres de signature](signature-settings.md)
