---
description: "Déplacez une intervention de votre agenda à une autre date et heure, voyez pourquoi un déplacement est impossible, et forcez-le ou ignorez-le."
---

# Déplacer une intervention

## Vue d'ensemble

Vous pouvez déplacer une intervention de votre agenda à une autre date et heure depuis l'**Agenda**. L'application demande au back-office si le déplacement est possible.

La réponse dépend d'un paramètre de votre administrateur :

| Paramètre | Ce qui se passe lorsque le déplacement est impossible |
| --------- | ----------------------------------------------------- |
| Raisons **désactivées** | Un message vous indique qu'aucun créneau n'est disponible. Vous pouvez rechercher un autre créneau. |
| Raisons **activées** | Une page liste les raisons pour lesquelles le déplacement est refusé. Vous choisissez **Forcer** ou **Ignorer**. |

## Avant de commencer

* Votre administrateur a activé le déplacement. Voir [Configuration du déplacement d'intervention](../configuration/move-intervention-setup.md). Sans cela, **Déplacer l'intervention** n'est pas proposé.
* Vous avez actualisé votre agenda. Voir [Actualiser vos données](refresh-your-data.md).

## Choisir la nouvelle date et la nouvelle heure

1. Dans l'**Agenda**, dans l'affichage **Jour** ou **Semaine**, appuyez longuement sur une intervention. Les actions rapides s'ouvrent.
2. Appuyez sur **Déplacer l'intervention**, en bas de la liste.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-quick.png" alt="Actions rapides avec Déplacer l'intervention" width="300"><figcaption><p>Actions rapides avec <strong>Déplacer l'intervention</strong></p></figcaption></figure>

3. Le panneau **Déplacer l'intervention** s'ouvre, avec la date et l'heure de l'intervention et une coche verte.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-bar.png" alt="Panneau Déplacer l'intervention" width="300"><figcaption><p>Panneau Déplacer l'intervention</p></figcaption></figure>

4. Appuyez sur le champ de date. Choisissez le nouveau jour, puis appuyez sur **OK**.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-date.png" alt="Choisir la nouvelle date" width="300"><figcaption><p>Choisir la nouvelle date</p></figcaption></figure>

5. Appuyez sur le champ d'heure. Choisissez l'heure, puis les minutes, et appuyez sur **OK**.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-time.png" alt="Choisir la nouvelle heure" width="300"><figcaption><p>Choisir la nouvelle heure</p></figcaption></figure>

6. Appuyez sur la coche verte. Le message **Déplacement de l'intervention en cours – Veuillez patienter** s'affiche pendant que l'application envoie la demande au back-office.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-progress.png" alt="Déplacement de l'intervention en cours" width="300"><figcaption><p>Déplacement de l'intervention en cours</p></figcaption></figure>

Si le déplacement est possible, l'intervention passe à la nouvelle date et à la nouvelle heure, et l'application affiche **Intervention déplacée avec succès**.

## Si le déplacement est impossible

### Lorsque les raisons sont désactivées

La page **Déplacement impossible** indique **Aucun créneau trouvé pour cette intervention à la date et à l'heure demandées**.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-impossible.png" alt="Déplacement impossible" width="300"><figcaption><p>Déplacement impossible</p></figcaption></figure>

* Appuyez sur **Rechercher des créneaux disponibles**. L'application effectue la recherche, puis **Choisir un créneau disponible** liste les créneaux qui conviennent, avec leur date, leur plage horaire et une note en étoiles. Appuyez sur le créneau que vous souhaitez.
* Appuyez sur **Fermer** pour laisser l'intervention où elle est.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-slots.png" alt="Choisir un créneau disponible" width="300"><figcaption><p>Choisir un créneau disponible</p></figcaption></figure>

### Lorsque les raisons sont activées

La page **Déplacement refusé** explique pourquoi l'intervention ne peut pas être déplacée à la date et à l'heure que vous avez choisies. Elle liste les raisons, par exemple :

* Le trajet que crée la solution forcée, avec sa distance et sa durée.
* Une autre intervention qui sera annulée dans le planning.
* Une partie d'intervention plus courte que la durée minimale.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-reasons.png" alt="Déplacement refusé avec Forcer et Ignorer" width="300"><figcaption><p>Déplacement refusé : <strong>Forcer</strong> ou <strong>Ignorer</strong></p></figcaption></figure>

* Appuyez sur **Forcer** pour déplacer quand même l'intervention. L'application se synchronise, puis affiche **Intervention déplacée avec succès**, et votre agenda affiche l'intervention à sa nouvelle place.
* Appuyez sur **Ignorer** pour annuler le déplacement. Rien ne change.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-success.png" alt="Intervention déplacée avec succès" width="300"><figcaption><p>Intervention déplacée avec succès</p></figcaption></figure>

{% hint style="warning" %}
**Forcer** applique le déplacement bien que le back-office vous avertisse. Lisez d'abord les raisons. Lorsqu'une raison indique qu'une autre intervention sera annulée, cette intervention devient non planifiée dans le back-office, et le planificateur n'en est pas informé. Utilisez **Forcer** avec précaution.
{% endhint %}

<!-- REVIEW: l'équipe a demandé une alerte, ou un message au planificateur, lorsqu'un déplacement forcé rend une autre intervention non planifiée, car de nombreux déplacements forcés pourraient laisser des interventions non planifiées que le planificateur ne peut pas expliquer. Ce n'est pas fait. Confirmer si cela sera ajouté, quels statuts d'intervention peuvent être déplacés, et si un déplacement est limité en nombre de jours. La démo déplace une intervention d'un jour au lendemain uniquement. -->

## Rubriques associées

* [Agenda](calendar.md)
* [Actions rapides sur une intervention](long-press-an-intervention.md)
* [Échanger deux interventions](swap-interventions.md)
* [Configuration du déplacement d'intervention](../configuration/move-intervention-setup.md)
