---
description: "Prenez le nombre minimal de photos que votre entreprise exige avant de terminer une intervention."
---

# Prendre les photos requises

## Vue d'ensemble

Votre entreprise peut exiger un nombre minimal de photos pour chaque intervention. Dans ce cas, le raccourci **Photos** affiche une alerte, la page **Photos/Vidéos** indique combien de photos vous avez prises sur le nombre requis, et l'application bloque la fin de l'intervention tant que vous n'avez pas atteint le minimum.

Par défaut, aucune photo n'est requise. Le nombre est défini dans le back-office. Voir [Configuration des photos requises](../configuration/required-photos-setup.md).

## Avant de commencer

* L'intervention est en cours. Voir [Démarrer une intervention](start-an-intervention.md).
* Vous vous êtes déconnecté puis reconnecté après que votre administrateur a modifié le nombre de photos requises. La nouvelle valeur parvient à votre application à la connexion suivante.
* L'application est autorisée à utiliser l'appareil photo de votre appareil.

## Quand aucune photo n'est requise

Par défaut, la page **Photos/Vidéos** n'affiche pas de compteur. Vous pouvez terminer l'intervention sans photo.

<figure><img src="../.gitbook/assets/nfs-mobile-photos-no-requirement.png" alt="Page Photos/Vidéos sans photo requise" width="300"><figcaption><p>Page Photos/Vidéos quand aucune photo n'est requise</p></figcaption></figure>

## Vérifier le nombre de photos requises

1. Ouvrez l'intervention en cours. Voir [Démarrer une intervention](start-an-intervention.md#ouvrir-lintervention).
2. Sur la page **Intervention**, regardez le raccourci **Photos**. Un point d'exclamation jaune sur le raccourci vous indique que les photos sont obligatoires.

<figure><img src="../.gitbook/assets/nfs-mobile-photos-alert-icon.png" alt="Raccourci Photos avec une alerte" width="300"><figcaption><p>Alerte sur le raccourci Photos</p></figcaption></figure>

3. Appuyez sur **Photos**. La page **Photos/Vidéos** s'ouvre.
4. Lisez le compteur sous le titre, par exemple **Photos requises : 0 / 4**. Le premier nombre correspond aux photos que vous avez prises et le second aux photos requises.

<figure><img src="../.gitbook/assets/nfs-mobile-photos-required-empty.png" alt="Photos requises 0 sur 4" width="300"><figcaption><p>Photos requises : 0 / 4</p></figcaption></figure>

## Ajouter les photos

1. En bas de l'écran, appuyez sur le bouton appareil photo pour prendre une photo, ou sur le bouton galerie pour sélectionner des images de votre appareil.
2. Si vous utilisez la galerie, vous pouvez sélectionner plusieurs images à la fois. La page affiche le nombre sélectionné, par exemple **2 sélectionnées**.
3. Confirmez votre choix. Les photos apparaissent dans la liste, chacune avec son libellé, par exemple **Après**.
4. Vérifiez le compteur. Il augmente à chaque photo, par exemple **Photos requises : 3 / 4**.

<figure><img src="../.gitbook/assets/nfs-mobile-photos-required-three.png" alt="Photos requises 3 sur 4" width="300"><figcaption><p>Photos requises : 3 / 4</p></figcaption></figure>

Pour les autres actions de la page, voir [Ajouter des photos et des remarques](photos-and-remarks.md#ajouter-une-photo).

## Si vous n'avez pas pris assez de photos

1. Fermez la page **Photos/Vidéos**, puis appuyez sur **Clôturer** sur la page **Intervention**.
2. Si vous n'avez pas atteint le minimum, le message **Photos** s'affiche : **Nombre minimal de photos non atteint. Veuillez fournir 1 photo(s) de plus pour continuer.** Le nombre vous indique combien de photos manquent.

<figure><img src="../.gitbook/assets/nfs-mobile-photos-minimum-message.png" alt="Nombre minimal de photos non atteint" width="300"><figcaption><p>Nombre minimal de photos non atteint</p></figcaption></figure>

3. Appuyez sur **Ok**.
4. Ouvrez de nouveau **Photos** et ajoutez les photos manquantes.

## Terminer l'intervention

1. Une fois le compteur arrivé au nombre requis, fermez la page **Photos/Vidéos**. Le raccourci **Photos** affiche une coche verte à la place de l'alerte.
2. Appuyez sur **Clôturer**.
3. Dans le message **Terminer l'intervention**, appuyez sur **Confirmer**.

<figure><img src="../.gitbook/assets/nfs-mobile-photos-requirement-met.png" alt="Message Terminer l'intervention après la prise des photos" width="300"><figcaption><p>Message Terminer l'intervention</p></figcaption></figure>

Vous pouvez prendre plus de photos que le minimum. Dans la démo, le compteur affiche **5 / 4** et l'intervention peut être terminée.

{% hint style="info" %}
Les autres conditions s'appliquent toujours. Si la signature est obligatoire, vous devez signer l'intervention. Si le rapport comporte des champs obligatoires, vous devez les remplir. Voir [Faire signer une intervention](sign-an-intervention/README.md) et [Remplir le rapport](report.md).
{% endhint %}

<!-- REVIEW: confirmer que l'alerte et le compteur n'apparaissent que pour les interventions en cours, si les vidéos comptent comme des photos, et ce qui arrive aux photos déjà prises avant la modification du paramètre. La démo utilise une exigence de 4 photos. -->

## Étapes suivantes

* [Terminer une intervention](finish-an-intervention.md)

## Rubriques associées

* [Ajouter des photos et des remarques](photos-and-remarks.md)
* [Configuration des photos requises](../configuration/required-photos-setup.md)
