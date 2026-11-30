# Partie 3 — Méthode MERISE

**Responsable : Mardin**
**Dépend de :** référentiel commun validé (entités)
**À coordonner avec :** Olivier (MCD ⇔ diagramme de classes)
**Alimente :** Partie 5 (les tables des salles viennent du MLD)

> La partie est marquée « optionnelle » dans les consignes, mais **on la fait** : peu de groupes la feront, et elle réutilise le travail du référentiel.

Livrables :
- `partie3_MERISE.docx`
- `sources/` : fichiers Looping (`.loo`) ou draw.io
- `exports/` : PNG

## Tâches

### Avant J0 (dim. 6 déc.)
- [ ] Avec Olivier, proposer la liste des entités, de leurs attributs et de leurs relations dans [`../00_commun/referentiel.md`](../00_commun/referentiel.md)

### MCD
- [ ] Entités : Client, Commande, Produit, Livraison, Employé, Salle, Réservation (+ celles du référentiel)
- [ ] Associations avec cardinalités (0,1 / 1,1 / 0,n / 1,n)
- [ ] **Vérifier avec Olivier** la cohérence avec le diagramme de classes
- [ ] Export : `exports/merise_mcd.png`

### MLD (après le MCD)
- [ ] Appliquer les règles de passage MCD → MLD (tables, clés primaires soulignées, clés étrangères avec #)
- [ ] Écrire le MLD en texte, ex. `COMMANDE (idCommande, dateCommande, statut, #idClient)`
- [ ] Export : `exports/merise_mld.png` (si schéma)

### MOT — « Valider une commande »
- [ ] Identifier les acteurs/postes (commercial, magasinier, comptable…)
- [ ] Événements → opérations → résultats, avec les règles d'émission (stock OK / stock insuffisant)
- [ ] Export : `exports/merise_mot_valider_commande.png`

### Texte
- [ ] Courte présentation de MERISE (avec nos mots, pas un copier-coller des consignes)
- [ ] Explication des choix de modélisation

### Fin
- [ ] Corrections après la relecture de Noam
- [ ] Sources et exports poussés sur GitHub
