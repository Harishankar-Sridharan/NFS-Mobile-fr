---
description: "Sachez quels codes scannés l'application accepte pour un article, et ce qui se passe lorsqu'un code est rejeté."
---

# Accepter uniquement les codes de scan valides

## Vue d'ensemble

Lorsque vous scannez le numéro de série d'un article, votre entreprise peut limiter les codes que l'application accepte. La limite est un motif auquel le code doit correspondre. Un code qui correspond est enregistré. Un code qui ne correspond pas est rejeté, et l'application affiche **Article inconnu**.

Cette vérification s'applique uniquement au numéro de série d'un article. Les autres scans de l'application, comme le code d'une tâche ou le code d'une intervention, ne l'utilisent pas.

## Avant de commencer

* Vous êtes sur la page **Détails** d'un article, et l'intervention est démarrée. Voir [Scanner ou saisir un numéro de série](scan-a-serial-number.md).
* Votre administrateur a défini le motif. Voir [Configuration des règles des codes de scan](../configuration/scan-code-rules-setup.md). Sans motif, l'application accepte tous les codes.

## Scanner un code valide

1. Appuyez sur le bouton de scan à droite du champ **Numéro de série**.
2. Pointez la caméra vers le code.

<figure><img src="../.gitbook/assets/nfs-mobile-rx-camera-valid.png" alt="Scanner un code qui respecte le motif" width="300"><figcaption><p>Scanner un code qui respecte le motif</p></figcaption></figure>

3. L'application accepte le code, et la page **Détails** l'affiche dans le champ **Numéro de série**.

<figure><img src="../.gitbook/assets/nfs-mobile-rx-accepted.png" alt="Code accepté" width="300"><figcaption><p>Code accepté</p></figcaption></figure>

## Si le code est rejeté

1. Scannez un code qui ne correspond pas au motif de votre entreprise.
2. Un message bleu en bas de l'écran indique **Article inconnu**.

<figure><img src="../.gitbook/assets/nfs-mobile-rx-unknown-item.png" alt="Article inconnu" width="300"><figcaption><p>Article inconnu : le code est rejeté</p></figcaption></figure>

3. Le code n'est pas enregistré. Scannez le bon code, ou demandez à votre administrateur quels codes votre entreprise accepte.

{% hint style="info" %}
Le motif est vérifié sur le contenu du code, pas sur son type. Un code QR et un code-barres sont acceptés si leur contenu correspond.
{% endhint %}

<!-- REVIEW: dans la démo, le message de rejet est une barre bleue qui indique "Unknown item". L'équipe a suggéré de l'afficher en rouge, ce qui n'est pas encore fait. Confirmer la couleur et le libellé définitifs. Confirmer aussi si un code saisi au clavier est vérifié de la même façon. -->

## Rubriques associées

* [Scanner ou saisir un numéro de série](scan-a-serial-number.md)
* [Scanner les numéros de série obligatoires](mandatory-serial-number.md)
* [Configuration des règles des codes de scan](../configuration/scan-code-rules-setup.md)
