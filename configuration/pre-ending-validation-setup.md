---
description: "Rédigez la condition qui détermine si une intervention peut être terminée, par exemple lorsqu'un scan est obligatoire pour les articles prévus."
---

# Configuration de la condition de validation avant clôture

## Vue d'ensemble

Le paramètre **preEndingValidationConditions** de **otmobile.settings** contient une expression JavaScript. L'application l'évalue avant qu'une intervention puisse être terminée. Sa description est **Javascript expression evaluated by the mobile before a mission can be completed**. Si l'expression est fausse, l'intervention ne peut pas être clôturée.

Vous pouvez l'utiliser pour rendre le scan obligatoire pour les articles prévus sous une condition, par exemple uniquement lorsque la quantité est supérieure à 3. Voir [Scanner les numéros de série obligatoires](../intervention/mandatory-serial-number.md).

<figure><img src="../.gitbook/assets/nfs-mobile-plannedscan-setting.png" alt="Paramètre preEndingValidationConditions" width="500"><figcaption><p><strong>preEndingValidationConditions</strong> avec son exemple</p></figcaption></figure>

## Avant de commencer

* Vous avez accès au module **Administration**. Voir [Paramètres de l'application pour NFS Mobile](application-settings.md).
* Vous avez associé le **scan obligatoire** à un champ logique du produit, et vous l'avez coché sur les produits concernés. Voir [Configuration du numéro de série obligatoire](mandatory-serial-number-setup.md).
* Vous connaissez les noms des champs que vous voulez utiliser.

## Rédiger la condition

1. Dans le module **Administration**, ouvrez **Personnalisation**, puis **Paramètres de l'application**.
2. Sous **OTMobile**, sélectionnez **otmobile.settings**.
3. Trouvez **preEndingValidationConditions** et saisissez l'expression.

L'expression peut utiliser les champs de l'article et de la commande de produit. Par exemple :

```
dataItem['EXTRAFILLER8'].value == 'OK' && productOrder.mandatoryScan && (productOrder.deliveredQuantity > 3)
```

| Partie | Signification |
| ------ | ------------- |
| `productOrder.mandatoryScan` | Le champ logique du produit est coché. |
| `productOrder.deliveredQuantity > 3` | La quantité est supérieure à 3. |
| `dataItem['EXTRAFILLER8'].value == 'OK'` | Un champ de l'intervention a la valeur **OK**. |

4. Si vous utilisez un champ des éléments de données, tel que **EXTRAFILLER8**, ajoutez-le dans les **dataItems** avec sa valeur, **OK** dans l'exemple. Vérifiez l'orthographe exacte, car la valeur est sensible à la casse.
5. Cliquez sur **Enregistrer**, puis demandez aux utilisateurs de se déconnecter et de se reconnecter.

## Vérifier le résultat dans l'application

1. Ouvrez une intervention en cours avec un article prévu dont le champ logique est coché, puis appuyez sur **Articles** et sur l'article.
2. Avec une quantité de 4 ou plus, vérifiez que le scan est obligatoire.
3. Réduisez la quantité à 3 ou moins. Vérifiez que le scan n'est pas obligatoire.
4. Pour un article dont le champ logique n'est pas coché, vérifiez que le scan n'est jamais obligatoire, quelle que soit sa quantité.

Lorsque le paramètre est vide, l'application suit l'ancienne règle : un article prévu nécessite un scan uniquement lorsque son champ logique est coché.

<!-- REVIEW : la démo montre la règle appliquée à partir de la quantité de l'article. Confirmez la syntaxe exacte et les champs que l'expression peut utiliser, la façon dont l'application lit la condition lorsqu'elle porte sur plusieurs articles, et si la règle est la même pour toutes les interventions. L'équipe a confirmé que les règles sont globales, et qu'une condition peut utiliser les articles. -->

## Rubriques associées

* [Configuration du numéro de série obligatoire](mandatory-serial-number-setup.md)
* [Scanner les numéros de série obligatoires](../intervention/mandatory-serial-number.md)
* [Paramètres de l'application pour NFS Mobile](application-settings.md)
* [Paramètres des interventions et des rapports](intervention-and-report-settings.md)
