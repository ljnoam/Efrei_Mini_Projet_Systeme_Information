# Partie 5 — Problème concret : la réservation des salles

**Responsable : Mardin**
**Dépend de :** MCD/MLD de la Partie 3 (les tables doivent être les mêmes)

Problème : plusieurs équipes réservent parfois la même salle au même moment.

Livrables :
- `partie5_gestion_salles.docx`
- `schemas/` : organigramme de la solution + schéma des tables (source + PNG)

## Tâches
- [ ] Q1 — Acteurs : employés, chefs d'équipe, administratif/gestionnaire des salles…
- [ ] Q2 — Besoins : réserver, annuler, modifier, consulter les disponibilités, être notifié…
- [ ] Q3 — Stratégie : réservation centralisée, contrôle automatique des chevauchements de créneaux, règles de priorité…
- [ ] Q4 — Organigramme (logigramme) du processus de réservation dans draw.io
  - demande → salle libre sur le créneau ? → oui : réserver + confirmer / non : proposer une autre salle ou un autre créneau
  - export : `schemas/organigramme_reservation.png`
- [ ] Q5 — Tables de la base (reprises du MLD) : SALLE, RESERVATION, EMPLOYE, éventuellement EQUIPE. Écrire la règle d'absence de chevauchement (bonus : requête SQL qui vérifie qu'une salle est libre)
  - export : `schemas/tables_salles.png`
- [ ] Q6 — Lien avec le SI global : même table EMPLOYE que les RH, agenda partagé, module équivalent dans un ERP…

### Fin
- [ ] Corrections après la relecture de Noam
- [ ] Fichiers poussés sur GitHub
