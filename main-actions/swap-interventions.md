---
description: "Échangez les créneaux de deux interventions de votre agenda et gérez les trois réponses possibles du back-office."
---

# Échanger deux interventions

## Vue d'ensemble

Vous pouvez échanger deux interventions de votre agenda depuis l'**Agenda**. L'application demande au back-office si l'échange est possible. Il y a trois réponses possibles :

| Réponse | Ce qui se passe |
| ------- | --------------- |
| **L'échange est possible** | Le back-office échange les deux interventions. L'application actualise votre agenda. |
| **L'échange n'est possible que si vous le forcez** | L'application affiche les raisons. Vous choisissez **Forcer** ou **Ignorer**. |
| **L'échange n'est pas possible** | Un message rouge vous indique que l'échange est impossible. Rien ne change. |

## Avant de commencer

* Votre administrateur a activé l'échange. Voir [Configuration de l'échange](../configuration/swap-interventions-setup.md). Sans cela, **Sélectionner pour échanger** n'est pas proposé.
* Les deux interventions sont **Confirmées** ou **Acceptées**. Vous ne pouvez pas échanger une intervention dans un autre statut.
* Vous avez actualisé votre agenda. Voir [Actualiser vos données](refresh-your-data.md).

## Sélectionner la première intervention

1. Dans l'**Agenda**, appuyez longuement sur une intervention. Les actions rapides s'ouvrent : **Appeler le contact**, **Itinéraire**, **En route vers l'intervention**, **Accepter l'intervention** et **Sélectionner pour échanger**.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-options.png" alt="Actions rapides avec Sélectionner pour échanger" width="300"><figcaption><p>Actions rapides avec <strong>Sélectionner pour échanger</strong></p></figcaption></figure>

2. Appuyez sur **Sélectionner pour échanger**. La carte de l'intervention reçoit une bordure foncée, et une barre apparaît en bas : **Sélectionner une autre intervention**.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-selected.png" alt="Première intervention sélectionnée" width="300"><figcaption><p>Première intervention sélectionnée</p></figcaption></figure>

La barre comporte deux boutons :

* Le bouton agenda bascule l'agenda entre l'affichage **Semaine** et l'affichage **Liste**, pour que vous atteigniez plus facilement la seconde intervention.
* La croix efface votre sélection et quitte le mode échange.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-week-mode.png" alt="Affichage Semaine en mode échange" width="300"><figcaption><p>Affichage Semaine en mode échange</p></figcaption></figure>

## Sélectionner la seconde intervention

1. Allez au jour de l'autre intervention. Vous pouvez sélectionner n'importe quelle intervention que votre agenda affiche. La limite est le nombre de jours que l'application charge : les semaines de l'agenda et la profondeur de planification.
2. Appuyez longuement sur la seconde intervention, puis appuyez sur **Sélectionner pour échanger**, ou appuyez sur sa carte.
3. Un bouton **Échanger deux interventions** apparaît en bas de l'écran.

Vous pouvez désélectionner une intervention en appuyant de nouveau dessus. Pour changer de jour, allez à un autre jour et sélectionnez-y l'intervention.

### Interventions liées

Une intervention qui porte une icône de lien appartient à une paire d'interventions liées, par exemple un enlèvement et sa livraison. Les règles sont les suivantes :

* Vous ne pouvez échanger un enlèvement qu'avec un autre enlèvement.
* Vous ne pouvez pas sélectionner une livraison avec un enlèvement, ni deux livraisons.

Si vous appuyez sur une intervention que les règles n'autorisent pas, elle n'est pas sélectionnée.

## Confirmer l'échange

1. Appuyez sur **Échanger deux interventions**.
2. Dans **Échange de 2 missions**, vérifiez les deux interventions, avec leurs dates et leurs heures.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-confirm.png" alt="Échange de 2 missions" width="300"><figcaption><p>Échange de 2 missions</p></figcaption></figure>

3. Appuyez sur **Confirmer**. Pour laisser les interventions telles quelles, appuyez sur **Annuler**.
4. Patientez pendant que **Échange des interventions en cours – Veuillez patienter** s'affiche. L'application envoie la demande au back-office.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-in-progress.png" alt="Échange des interventions en cours" width="300"><figcaption><p>Échange des interventions en cours</p></figcaption></figure>

## Lire la réponse

### L'échange est possible

Un message vert **Échange effectué avec succès** s'affiche. L'application actualise votre agenda, et les deux interventions ont échangé leurs places.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-success.png" alt="Échange effectué avec succès" width="300"><figcaption><p>Échange effectué avec succès</p></figcaption></figure>

### L'échange n'est pas possible

Un message rouge **Impossible d'échanger les interventions sélectionnées** s'affiche. Votre agenda ne change pas.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-impossible.png" alt="Impossible d'échanger les interventions sélectionnées" width="300"><figcaption><p>Impossible d'échanger les interventions sélectionnées</p></figcaption></figure>

### L'échange n'est possible que si vous le forcez

La page **Échange impossible** explique pourquoi l'échange nécessite une décision de votre part. Elle énumère les raisons, par exemple un trajet plus long que prévu, ou un créneau trop tardif pour la contrainte du soir.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-force.png" alt="Échange impossible avec le bouton Forcer" width="300"><figcaption><p>Échange impossible : <strong>Forcer</strong> ou <strong>Ignorer</strong></p></figcaption></figure>

* Appuyez sur **Forcer** pour échanger malgré tout. L'application confirme avec **Échange effectué avec succès** et actualise votre agenda.
* Appuyez sur **Ignorer** pour annuler l'échange. Rien ne change.

<figure><img src="../.gitbook/assets/nfs-mobile-swap-forced-done.png" alt="Échange effectué après Forcer" width="300"><figcaption><p>Échange effectué après <strong>Forcer</strong></p></figcaption></figure>

{% hint style="warning" %}
**Forcer** applique l'échange alors que le back-office vous avertit. Lisez d'abord les raisons. Une intervention qui enfreint une contrainte peut allonger votre journée.
{% endhint %}

<!-- REVIEW: l'équipe a demandé si l'application pourrait regrouper les interventions qui ne peuvent pas être échangées, afin que l'utilisateur n'essaie pas plusieurs échanges en vain. Cela nécessite des informations du back-office et n'est pas réalisé. Confirmer ce que signifie Forcer pour le planificateur dans NFS (les raisons indiquent que la solution est forcée). Confirmer si un échange est limité à un jour ou à une semaine. Dans la démo, il n'y a pas d'autre limite que les jours chargés par l'application. -->

## Rubriques associées

* [Agenda](calendar.md)
* [Actions rapides sur une intervention](long-press-an-intervention.md)
* [Vue Semaine de l'agenda](calendar-week-view.md)
* [Configuration de l'échange](../configuration/swap-interventions-setup.md)
