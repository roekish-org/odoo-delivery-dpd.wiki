# roekish_delivery_dpd

Module Odoo 19 pour expédier avec DPD France : DPD CLASSIC, DPD Predict et
DPD Relais (tarification, étiquettes, suivi, relais Pickup).

## Pages

- [[Installation]]
- [[Configuration]]
- [[Tarification]]
- [[Relais Pickup|Relais-Pickup]]
- [[Mise en production|Mise-en-production]]

## En bref

Le module ajoute un type de transporteur `dpd` au framework de livraison natif
d'Odoo. La tarification vient d'une grille éditable ou des règles Odoo. Les
étiquettes passent par la librairie `roulier` sur le web service e-Station de
DPD France, les relais Pickup par le web service MyPudo.

Une seule dépendance de module (`stock_delivery`). La librairie `roulier` est
optionnelle et importée à la demande.

Le dépôt : https://github.com/roekish-org/odoo-delivery-dpd

Modules frères : [odoo-delivery-laposte](https://github.com/roekish-org/odoo-delivery-laposte)
et [odoo-delivery-mondialrelay](https://github.com/roekish-org/odoo-delivery-mondialrelay).
