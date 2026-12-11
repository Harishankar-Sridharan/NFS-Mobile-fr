---
description: "Limitez les codes que l'application accepte pour le numéro de série d'un article, avec une expression régulière."
---

# Configuration des règles de code de scan

## Vue d'ensemble

Le paramètre **scanControlRegex** contient une expression régulière, c'est-à-dire un motif. Lorsqu'un technicien scanne le numéro de série d'un article, l'application n'accepte le code que si son contenu correspond au motif. Un code qui ne correspond pas est rejeté avec **Article inconnu**. Voir [N'accepter que les codes de scan valides](../intervention/valid-scan-codes.md).

Le motif s'applique uniquement au numéro de série des articles. Les scans des codes de tâche et des codes d'intervention ne sont pas contrôlés par ce motif.

| Valeur | Comportement |
| ----- | -------- |
| Vide (par défaut) | L'application accepte tous les codes. |
| Une expression régulière | L'application n'accepte que les codes qui y correspondent. |

## Avant de commencer

* Vous connaissez le format des codes utilisés par votre entreprise, par exemple leur longueur et leurs caractères. Un motif trop strict bloque des codes valides.
* Vous avez accès au module **Administration**.

## Définir le motif

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres d'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**. Voir [Paramètres d'application pour NFS Mobile](application-settings.md).
3. Recherchez **scanControlRegex**.
4. Saisissez l'expression régulière.
5. Cliquez sur **Enregistrer**, puis demandez aux utilisateurs de se déconnecter et de se reconnecter.

### Exemple

Ce motif accepte quatre formats :

* 19 chiffres, par exemple **1234567890123456789**.
* 13 chiffres, avec `\d{13}`.
* La lettre **E** suivie de 15 lettres ou chiffres, ou la lettre **Q** suivie de 8 lettres ou chiffres, par exemple **Q1A2B3C4X**.
* Un point-virgule suivi de 19 chiffres.

```
^([0-9]{19}|\d{13}|[E][0-9A-Z]{15}|[Q][0-9A-Z]{8})|[;][0-9]{19}$
```

| Code | Résultat |
| ---- | ------ |
| 1234567890123456789 | Accepté |
| Q1A2B3C4X | Accepté |
| 123453456789 | Rejeté : **Article inconnu** |
| R12345678 | Rejeté : **Article inconnu** |

## Vérifier le résultat dans l'application

1. Dans NFS Mobile, ouvrez un article d'une intervention en cours.
2. Scannez un code conforme au motif. Il est enregistré.
3. Scannez un code qui n'y est pas conforme. Le message **Article inconnu** s'affiche.

{% hint style="warning" %}
**Testez votre motif** : testez-le avec de vrais codes de votre entreprise avant de l'appliquer en production. Le motif n'est pas vérifié lors de l'enregistrement pour détecter d'éventuelles erreurs.
{% endhint %}

<!-- REVIEW : l'équipe étudie des contrôles de base sur le contenu scanné, tels qu'une longueur maximale, ainsi que la sécurité des scans. Confirmer le nom exact du paramètre (scanControlRegex), la variante d'expression régulière utilisée par l'application, et si le motif s'applique aussi aux numéros saisis au clavier. -->

## Rubriques associées

* [N'accepter que les codes de scan valides](../intervention/valid-scan-codes.md)
* [Paramètres d'application pour NFS Mobile](application-settings.md)
* [Configuration du numéro de série](serial-number-setup.md)
