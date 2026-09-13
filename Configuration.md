# Configuration

Allez dans *Inventaire > Configuration > Méthodes d'expédition* et créez une
méthode avec le fournisseur **DPD France**.

## Onglet DPD

- **Identifiants e-Station** : login et mot de passe du web service, numéro
  client (6 chiffres) et code agence (3 chiffres) figurant sur votre contrat.
  Le login et le mot de passe ne sont lisibles que par le groupe
  *Administrateur DPD*.
- **Environnement de test** : envoie les demandes d'étiquette sur
  l'environnement de test e-Station. Cochez-le pendant la validation.
- **Clé de recherche Pickup** : clé du web service MyPudo fournie avec l'offre
  DPD Relais. Le code transporteur reste `EXA` pour DPD France.
- **Produit DPD** : CLASSIC, Predict ou Relais.
- **Notification du destinataire** : aucune, SMS ou email automatique. Predict
  utilise toujours le SMS Predict.
- **Format d'étiquette** : PDF, PDF A6, ZPL ou PNG selon votre imprimante.
- **Méthode de tarification** : grille DPD ou règles Odoo.

Cliquez sur **Tester la connexion** : le module interroge le web service
Pickup avec votre clé sur l'adresse de la société. Une clé absente ou
invalide renvoie le code 327.

## Niveau d'intégration

Réglez le niveau d'intégration sur **Calculer le tarif et créer l'expédition**
pour que l'étiquette se génère à la validation du bon de livraison.

## Adresse expéditeur

L'expéditeur est votre société. Renseignez une adresse complète (rue, code
postal, ville, pays) et un **téléphone** : e-Station l'exige.

## Données destinataire

- DPD Predict exige un numéro de portable français sur le client (06, 07,
  +336 ou +337).
- DPD Relais exige un relais Pickup choisi sur le bon de livraison (voir
  [[Relais Pickup|Relais-Pickup]]).
