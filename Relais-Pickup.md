# Relais Pickup

Pour les transporteurs DPD Relais, un bouton **Choisir un relais Pickup**
apparaît sur le devis et sur le bon de livraison.

## Fonctionnement

1. Le bouton ouvre un assistant, pré-rempli avec le code postal du client.
2. **Rechercher** interroge le web service Pickup (MyPudo) de DPD France.
3. L'utilisateur sélectionne un relais dans la liste.
4. Le relais est enregistré et envoyé à DPD (`pickupLocationId`) sur
   l'étiquette.

## Sans clé

Sans clé Pickup configurée, l'assistant renvoie trois relais de
démonstration. Le flux reste testable sans compte.

## Propagation devis vers livraison

Un relais choisi sur le devis est recopié sur le bon de livraison à la
confirmation de la commande, sauf si un relais y est déjà défini.
