# Mise en production

## Compte DPD France

DPD France ne fournit pas de compte de test public. Les identifiants
e-Station reçus avec votre contrat fonctionnent sur l'environnement de test
(`e-station-testenv.cargonet.software`) et en production. Cochez
**Environnement de test** sur le transporteur pendant la validation.

La clé du web service Pickup est fournie avec l'offre DPD Relais.

## Checklist

- [ ] `make init && make up`, vérifier que les transporteurs de démo se chargent.
- [ ] Saisir les identifiants e-Station, le numéro client et le code agence,
      cocher **Environnement de test**.
- [ ] Coller la clé Pickup, cliquer sur **Tester la connexion**.
- [ ] Remplacer les grilles de démo par vos tarifs contractuels, ajuster les
      zones Europe.
- [ ] Générer une étiquette de test de bout en bout, vérifier le PDF et le
      numéro de colis.
- [ ] Tester une sélection de relais avec la vraie clé, puis une étiquette
      DPD Relais avec ce relais.
- [ ] Pour DPD Predict, vérifier le mobile du destinataire.
- [ ] Décocher **Environnement de test**.

Le détail technique est dans
[DEVELOPMENT.md](https://github.com/roekish-org/odoo-delivery-dpd/blob/19.0/DEVELOPMENT.md).
