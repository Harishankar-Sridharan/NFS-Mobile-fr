---
description: "Consultez les interventions passées, les vôtres ou celles de vos collègues, et ouvrez leurs détails, leurs rapports et leur fiche en lecture seule."
---

# Consulter l'historique des interventions

## Vue d'ensemble

**Historique** vous permet de rechercher les interventions terminées, avec des filtres sur la période, le statut et la personne qui les a réalisées. Pour chaque intervention, vous voyez ses dates, qui l'a réalisée et ses rapports, et vous pouvez ouvrir sa fiche en lecture seule.

Vous pouvez ouvrir l'historique depuis trois endroits :

| Point d'entrée | Ce que l'historique affiche |
| -------------- | --------------------------- |
| Le menu, **Historique** | Les interventions passées de tous les clients |
| Le menu d'un client, **Historique des interventions** | Les interventions passées de ce client uniquement |
| Le menu d'une intervention, **Historique du client** | Les interventions passées du client de cette intervention, sans l'intervention que vous avez ouverte |

## Avant de commencer

* Vous êtes connecté.
* Votre administrateur a activé l'historique. Si l'entrée est absente des menus, consultez [Configuration de l'historique](../configuration/history-setup.md).

## Ouvrir l'historique

1. Dans la barre de navigation, appuyez sur l'icône du menu.
2. Appuyez sur **Historique**.

<figure><img src="../.gitbook/assets/nfs-mobile-history-menu.png" alt="Menu avec Historique" width="300"><figcaption><p>Historique dans le menu</p></figcaption></figure>

La liste affiche les interventions que vous avez réalisées au cours des 7 derniers jours. L'application construit cette première liste à partir de votre planning ; elle s'affiche donc immédiatement et fonctionne aussi sans réseau.

<figure><img src="../.gitbook/assets/nfs-mobile-history-list.png" alt="Écran Historique" width="300"><figcaption><p>Historique</p></figcaption></figure>

Depuis un client ou une intervention, appuyez sur **Historique des interventions** ou **Historique du client** dans son menu. L'écran est le même, avec les mêmes filtres. Il est intitulé **Historique du client** et affiche le nom du client.

<figure><img src="../.gitbook/assets/nfs-mobile-history-customer-menu.png" alt="Menu d'une intervention avec Historique du client" width="300"><figcaption><p>Historique du client dans le menu d'une intervention</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-history-customer-list.png" alt="Historique du client" width="300"><figcaption><p>Historique du client</p></figcaption></figure>

## Rechercher dans l'historique

Choisissez les filtres, puis appuyez sur **Rechercher**. L'application n'interroge le back-office que lorsque vous appuyez sur **Rechercher**. Jusque-là, la liste affiche ce que l'application connaît déjà.

1. Saisissez dans le champ de recherche un nom de client, une adresse, un numéro d'intervention ou le nom d'un technicien.
2. Choisissez **Mes interventions** ou **Toutes**. **Toutes** affiche aussi les interventions de vos collègues, avec le nom de la personne qui a réalisé chacune d'elles.

<figure><img src="../.gitbook/assets/nfs-mobile-history-alltab.png" alt="Historique de tous les techniciens" width="300"><figcaption><p>Historique de tous les techniciens</p></figcaption></figure>

3. Appuyez sur la période (par exemple **7 derniers jours**). Appuyez sur **Aujourd'hui**, **7 derniers jours** ou **30 derniers jours**, ou choisissez les dates **Du** et **Au**. Vous ne pouvez pas dépasser la date du jour.

<figure><img src="../.gitbook/assets/nfs-mobile-history-period.png" alt="Période" width="300"><figcaption><p>Période</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-history-datepicker.png" alt="Sélecteur de date" width="300"><figcaption><p>Sélecteur de date</p></figcaption></figure>

4. Appuyez sur **Statut**, puis cochez **Terminée**, **Partiellement terminée** ou **Arbitrage**. Si aucun statut n'est coché, la recherche prend les trois.

<figure><img src="../.gitbook/assets/nfs-mobile-history-status.png" alt="Statut" width="300"><figcaption><p>Statut</p></figcaption></figure>

5. Appuyez sur **Rechercher**. Un indicateur de chargement s'affiche, puis la liste et le nombre d'interventions.

Chaque ligne de la liste indique le client, l'adresse, l'heure, le statut et le numéro d'intervention. Avec **Toutes**, elle indique aussi qui a réalisé l'intervention.

{% hint style="info" %}
Pour le moment, le back-office ne gère que le statut **Terminée**. La recherche avec **Partiellement terminée** ou **Arbitrage** ne trouve rien, sauf si vos données contiennent ces statuts.
{% endhint %}

{% hint style="info" %}
Les dates que vous pouvez choisir dépendent du paramétrage de votre administrateur. Si vous ne pouvez pas choisir une date éloignée dans le passé, ou si **30 derniers jours** est absent, consultez [Configuration de l'historique](../configuration/history-setup.md).
{% endhint %}

### Si rien n'est trouvé

Le message **Aucune intervention trouvée** s'affiche. Modifiez la recherche ou les filtres, ou appuyez sur **Réinitialiser les filtres**. Les filtres reviennent à **Mes interventions** et **7 derniers jours**, et les statuts sont décochés.

<figure><img src="../.gitbook/assets/nfs-mobile-history-none.png" alt="Aucune intervention trouvée" width="300"><figcaption><p>Aucune intervention trouvée</p></figcaption></figure>

Dans l'historique d'un client, le message est **Aucune autre intervention trouvée pour ce client**.

<figure><img src="../.gitbook/assets/nfs-mobile-history-none-customer.png" alt="Aucune autre intervention trouvée pour ce client" width="300"><figcaption><p>Aucune autre intervention trouvée pour ce client</p></figcaption></figure>

## Voir les détails d'une intervention

Appuyez sur une intervention dans la liste. Les détails n'affichent que ce qui concerne sa réalisation :

* Le début prévu et réalisé, la fin réalisée, le temps passé sur site et l'écart avec le planning.
* Les personnes qui l'ont réalisée, une par une.
* Le client, l'adresse, le résumé et la remarque.

<figure><img src="../.gitbook/assets/nfs-mobile-history-detail.png" alt="Détails de l'historique" width="300"><figcaption><p>Détails de l'historique</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-history-detail-times.png" alt="Horaires prévus et réalisés" width="300"><figcaption><p>Horaires prévus et réalisés</p></figcaption></figure>

En bas de l'écran, deux boutons sont disponibles : **Rapport** et **Ouvrir l'intervention**.

## Télécharger ou consulter un rapport

1. Appuyez sur **Rapport**.
2. Si l'intervention comporte plusieurs rapports, choisissez-en un dans la liste.

<figure><img src="../.gitbook/assets/nfs-mobile-history-reports.png" alt="Liste des rapports" width="300"><figcaption><p>Rapports de l'intervention</p></figcaption></figure>

3. Pour chaque fichier de l'intervention (par exemple PDF, XHTML ou DOCX), avec sa taille, appuyez sur **Afficher** pour l'ouvrir, ou sur **Télécharger** pour l'enregistrer sur votre appareil.

<figure><img src="../.gitbook/assets/nfs-mobile-history-reportfiles.png" alt="Afficher ou télécharger un rapport" width="300"><figcaption><p>Afficher ou télécharger un rapport</p></figcaption></figure>

Un PDF s'ouvre dans l'application. Pour un autre type de fichier, l'appareil propose les applications qui peuvent l'ouvrir, par exemple un traitement de texte. Si aucune application ne peut ouvrir le fichier, le navigateur s'ouvre et le télécharge.

## Ouvrir l'intervention en lecture seule

1. Dans les détails, appuyez sur **Ouvrir l'intervention**.
2. La fiche de l'intervention s'ouvre, avec les mêmes écrans qu'une intervention de votre agenda.

<figure><img src="../.gitbook/assets/nfs-mobile-history-readonly.png" alt="Intervention ouverte depuis l'historique" width="300"><figcaption><p>Intervention ouverte depuis l'historique</p></figcaption></figure>

Vous pouvez consulter les documents, les photos, les rapports, les articles consommés, les remarques et les sections du rapport. Vous ne pouvez rien modifier : ni statut, ni document, ni article, ni rapport.

<figure><img src="../.gitbook/assets/nfs-mobile-history-documents.png" alt="Documents de l'intervention" width="300"><figcaption><p>Documents</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-history-items.png" alt="Articles de l'intervention" width="300"><figcaption><p>Articles</p></figcaption></figure>

<!-- REVIEW: confirmer les libellés exacts des entrées de menu (Historique, Historique des interventions, Historique du client), si Historique du client depuis une intervention masque aussi l'intervention que vous avez ouverte, et le nombre de résultats conservés. L'équipe prévoit d'ajouter les interventions à venir d'un client dans une prochaine version. -->

## Rubriques associées

* [Configuration de l'historique](../configuration/history-setup.md)
* [Agenda](calendar.md)
* [Actions rapides sur une intervention](long-press-an-intervention.md)
* [Répertoire clients](../customer-directory/README.md)
