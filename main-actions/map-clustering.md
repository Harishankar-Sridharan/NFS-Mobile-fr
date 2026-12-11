---
description: "Lisez une carte chargée : les marqueurs proches sont regroupés dans un cercle numéroté qui s'ouvre lorsque vous zoomez."
---

# Marqueurs regroupés sur les cartes

## Vue d'ensemble

Les deux cartes principales de l'application regroupent désormais les marqueurs proches les uns des autres :

* La **Carte** de l'**Agenda**, qui affiche vos interventions.
* La **Carte** des **Contacts**, qui affiche les sites autour de vous.

Auparavant, chaque intervention ou chaque site était un marqueur distinct, et la carte était difficile à lire lorsqu'il y en avait beaucoup. Désormais, un cercle bleu numéroté représente un groupe, et le nombre indique combien de marqueurs il contient.

## Avant de commencer

* Vous êtes connecté, et votre agenda ou votre liste de sites contient des résultats. Consultez [Agenda](calendar.md) et [Parcourir la liste des sites](../customer-directory/browse-the-sites-list.md).

## Lire les groupes sur la carte de l'agenda

1. Dans la barre de navigation, appuyez sur l'icône **Agenda**.
2. Sélectionnez un jour, puis appuyez sur **Carte** dans la barre supérieure.
3. Regardez les cercles bleus. Un cercle avec un nombre regroupe autant d'interventions proches les unes des autres. Dans l'exemple, un cercle avec **5** regroupe les cinq interventions du jour.

<figure><img src="../.gitbook/assets/nfs-mobile-cluster-agenda-map.png" alt="Groupe de cinq interventions" width="300"><figcaption><p>Un groupe rassemble cinq interventions</p></figcaption></figure>

### Zoomer pour diviser un groupe

1. Zoomez sur la carte. Pincez avec deux doigts, ou appuyez deux fois sur la carte.
2. Le groupe se divise en groupes plus petits, puis en marqueurs individuels.

<figure><img src="../.gitbook/assets/nfs-mobile-cluster-agenda-zoom.png" alt="Groupe divisé en deux groupes" width="300"><figcaption><p>Le groupe se divise en deux groupes lorsque vous zoomez</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-cluster-agenda-zoom-more.png" alt="Groupes plus petits" width="300"><figcaption><p>Zoom plus poussé</p></figcaption></figure>

3. Dézoomez. Les marqueurs se regroupent à nouveau.

{% hint style="info" %}
Deux interventions à la même adresse, par exemple deux interventions pour le même client le même jour, partagent une seule position. Elles restent dans un seul groupe de **2**, même au zoom maximal, car leurs marqueurs se superposent.
{% endhint %}

### Ouvrir une intervention

1. Zoomez jusqu'à ce que l'intervention soit un marqueur individuel.
2. Appuyez sur le marqueur. La carte de l'intervention s'ouvre en bas de l'écran, puis la page **Intervention** lorsque vous appuyez dessus.

Appuyer sur un groupe ne fait rien. Zoomez pour accéder aux marqueurs.

## Lire les groupes sur la carte des sites

1. Dans la barre de navigation, appuyez sur l'icône **Contacts**, puis sur l'onglet **Sites**.
2. Appuyez sur le bouton de carte en bas à droite de la liste. La carte s'ouvre avec les sites.

<figure><img src="../.gitbook/assets/nfs-mobile-cluster-sites-list.png" alt="Liste des sites" width="300"><figcaption><p>Liste des sites</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-cluster-sites-map.png" alt="Carte des sites avec un groupe" width="300"><figcaption><p>Carte des sites avec un groupe</p></figcaption></figure>

3. Un cercle avec un nombre regroupe autant de sites. Dans l'exemple, **16** sites sont regroupés près de Montpellier, et un site est affiché à Paris.
4. Zoomez. Les groupes se divisent en groupes plus petits et en marqueurs individuels.

<figure><img src="../.gitbook/assets/nfs-mobile-cluster-sites-zoom.png" alt="Carte des sites zoomée" width="300"><figcaption><p>Carte des sites zoomée</p></figcaption></figure>

5. Appuyez sur un marqueur individuel. La carte du site s'ouvre en bas, avec son nom, son adresse, son contact et sa distance. Consultez [Consulter un site](../customer-directory/view-a-site.md).

<figure><img src="../.gitbook/assets/nfs-mobile-cluster-sites-detail.png" alt="Carte d'un site" width="300"><figcaption><p>Carte du site sélectionné</p></figcaption></figure>

### Rechercher autour de vous

Lorsque vous utilisez **Autour de moi**, la carte affiche davantage de sites, par exemple **20 résultats**. Les groupes gardent la carte lisible et rapide, même avec 30 marqueurs ou plus.

<figure><img src="../.gitbook/assets/nfs-mobile-cluster-sites-around.png" alt="Sites autour de moi avec des groupes" width="300"><figcaption><p>20 résultats autour de moi</p></figcaption></figure>

<!-- REVIEW: l'équipe a demandé si un appui sur un groupe pourrait zoomer dessus. Aujourd'hui, seuls le pincement et le double appui zooment. Confirmer si un appui sur un groupe sera ajouté, et si les listes des Contacts et des Prospects utilisent toutes deux les groupes. -->

## Rubriques associées

* [Agenda](calendar.md#afficher-vos-interventions-sur-la-carte)
* [Parcourir la liste des sites](../customer-directory/browse-the-sites-list.md)
* [Couleurs des marqueurs de la carte de l'agenda](calendar-map-marker-colors.md)
