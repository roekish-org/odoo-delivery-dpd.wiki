# Tarification

Le prix de livraison se calcule dans cet ordre :

1. Un point d'extension `_dpd_get_live_price` (vide par défaut, car DPD France
   n'expose pas d'API de cotation en temps réel).
2. Si la méthode est **grille**, le prix vient de la grille tarifaire du
   transporteur, par zone et tranche de poids.
3. Si la méthode est **règles Odoo**, le moteur `base_on_rule` s'applique.

Le prix est exprimé dans la devise de la société.

## Zones

La zone de destination est déduite du pays :

| Zone | Contenu |
|---|---|
| FR | France métropolitaine, Monaco |
| EU1 | Europe zone 1 : Allemagne, Belgique, Luxembourg, Pays-Bas |
| EU2 | Europe zone 2 : reste de l'Europe, Royaume-Uni, Suisse |
| INT | Intercontinental : reste du monde |

## Éditer la grille

La grille est éditable directement sur le transporteur (onglet DPD, tableau
des tarifs). Les données de démo contiennent des tarifs indicatifs 2026
relevés sur des comparateurs : DPD France ne publie pas de grille publique,
les tarifs sont négociés par contrat. Remplacez-les par les vôtres.

Une ligne = une zone + un poids maximum + un prix. La recherche prend la
première ligne dont le poids maximum couvre le colis.

## Découpage Europe

Le découpage Europe 1 / Europe 2 est représentatif. Alignez-le sur le zonage
de votre contrat DPD CLASSIC Europe avant de figer vos prix internationaux.
Le mapping est dans `models/delivery_carrier.py`.
