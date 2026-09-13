# Installation

## Dépendance Python

```bash
pip install roulier
```

`roulier` sert aux étiquettes DPD. La tarification et la recherche de relais
fonctionnent sans cette librairie. Si elle manque, la génération d'étiquette
renvoie un message clair au lieu de planter.

## Installer le module

1. Copiez le dossier `roekish_delivery_dpd/` dans votre `addons_path`.
2. Mettez à jour la liste des applications.
3. Installez **Delivery Carrier DPD France** depuis *Applications*.

N'utilisez pas *Applications > Importer un module* (envoi d'un zip) : ce
chemin ne charge que les données, jamais les modèles Python, et l'installation
échoue dès la première référence à un modèle. Le module se déploie via
l'`addons_path`, sur Odoo.sh ou une instance On-Premise.

À l'installation, l'administrateur principal reçoit le groupe *Administrateur
DPD*, donc la configuration est accessible tout de suite.

## Démo Docker

Pour tester sans rien installer localement :

```bash
make init   # image + base de démo avec données
make up     # http://localhost:8069  (admin / admin)
make test   # tests du module
```
