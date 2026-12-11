---
description: "Choisissez si NFS affiche les distances et les vitesses en kilomètres ou en miles."
---

# Configuration de l'unité de mesure

## Vue d'ensemble

Le paramètre **metricMode** du back-office détermine l'unité de la distance et de la durée de trajet estimées qu'affiche NFS. NFS Mobile dispose de son propre choix **Unité de mesure**, que chaque utilisateur définit dans l'application. Voir [Changer l'unité de mesure](../main-actions/change-the-measurement-unit.md).

## Choisir l'unité dans le back-office

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Dans le filtre en haut de la liste, saisissez **metric**.
3. Sous **Application**, ouvrez **Paramètres**, puis sélectionnez **metricMode**. La description est **Le mode métrique est en km et km/h ou en miles et miles/h**.

<figure><img src="../.gitbook/assets/nfs-mobile-config-metric-mode.png" alt="Paramètre metricMode" width="600"><figcaption><p>Paramètre metricMode</p></figcaption></figure>

4. Dans la liste **mode**, sélectionnez l'unité :

| Valeur | Description |
| ------ | ----------- |
| **km et km/h** (par défaut) | Distances en kilomètres et vitesses en kilomètres par heure. |
| **miles et miles/h** | Distances en miles et vitesses en miles par heure. |

5. Cliquez sur **Enregistrer** en haut à droite de la page.

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, ouvrez les **Paramètres**.
2. Dans **Mes paramètres**, vérifiez **Unité de mesure**. **Km** est la valeur par défaut.
3. Sélectionnez **Miles** pour voir les distances de l'application en miles.

<!-- REVIEW: la démo montre que le paramètre du back-office existait auparavant et que l'application mobile dispose désormais de sa propre Unité de mesure. Confirmer si la valeur du back-office définit la valeur par défaut de l'application, et si le choix de l'utilisateur la remplace. -->

## Rubriques associées

* [Changer l'unité de mesure](../main-actions/change-the-measurement-unit.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
