---
description: "Affectez un hôtel à un technicien pour une période, et choisissez si l'application affiche les périodes de repos et les nuits d'hôtel."
---

# Configuration des nuits d'hôtel

## Vue d'ensemble

Une nuit d'hôtel est un lieu exceptionnel d'une ressource mobile. Le planificateur la crée dans NFS, et NFS Mobile l'affiche dans l'agenda. Voir [Nuits d'hôtel dans l'agenda](../main-actions/calendar-hotel-nights.md).

## Affecter un hôtel à un technicien

1. Dans NFS, ouvrez **Planning**, puis **Lieux exceptionnels**.
2. Sélectionnez la **Ressource mobile**, puis cliquez sur **Nouveau**.
3. Sélectionnez l'hôtel que le technicien utilise comme adresse. L'hôtel est un lieu que vous avez créé auparavant.
4. Sélectionnez la **Période** : la date de début et la date de fin.
5. Si vous le souhaitez, définissez les heures du jour de début et du jour de fin.
6. Enregistrez.

Dans le planning de NFS, les nuits s'affichent comme la pause déjeuner et le repos.

## Afficher ou masquer les repos et les nuits d'hôtel

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
3. Trouvez **displayRests** et activez-le ou désactivez-le.

<figure><img src="../.gitbook/assets/nfs-mobile-config-display-rests.png" alt="Paramètre displayRests" width="600"><figcaption><p>Paramètre displayRests</p></figcaption></figure>

4. Cliquez sur **Enregistrer**, puis demandez à l'utilisateur de se déconnecter et de se reconnecter.

| displayRests | Agenda |
| ------------ | ------ |
| **true** | L'agenda affiche les périodes de repos et les nuits d'hôtel. |
| **false** | L'agenda n'affiche ni les périodes de repos ni les nuits d'hôtel. |

<!-- REVIEW: la démo montre rapidement la création de la nuit d'hôtel. Confirmer les étapes et les noms des champs dans Lieux exceptionnels, et confirmer que displayRests contrôle à la fois les repos et les nuits d'hôtel. -->

## Rubriques associées

* [Nuits d'hôtel dans l'agenda](../main-actions/calendar-hotel-nights.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
