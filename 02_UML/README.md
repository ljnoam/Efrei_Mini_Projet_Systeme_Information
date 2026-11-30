# Partie 2 — UML

**Responsable : Olivier**
**Dépend de :** référentiel commun validé (acteurs + entités)
**À coordonner avec :** Mardin (le diagramme de classes et le MCD doivent être cohérents)

Livrables :
- `partie2_UML.docx` : explications de chaque diagramme
- `sources/` : fichiers éditables (`.drawio` ou `.mdj`)
- `exports/` : images PNG à insérer dans le rapport

## Tâches

### Avant J0 (dim. 6 déc.)
- [ ] Avec Mardin, proposer la liste des entités, de leurs attributs et de leurs relations dans [`../00_commun/referentiel.md`](../00_commun/referentiel.md)

### Étape 1 — Diagramme de cas d'utilisation
- [ ] Lister les cas d'utilisation principaux (passer une commande, valider un paiement, vérifier le stock, planifier une livraison, réserver une salle…)
- [ ] Dessiner le diagramme : acteurs, frontière du système, `<<include>>` / `<<extend>>` si pertinent
- [ ] Export : `exports/uml_use_case.png`
- [ ] Texte : une courte explication du diagramme et des choix faits

### Étape 2 — Diagramme de classes
- [ ] Classes avec attributs, types, méthodes principales
- [ ] Associations avec multiplicités (1, 0..1, 1..*, *)
- [ ] **Vérifier avec Mardin** que les noms et les liens sont les mêmes que dans son MCD
- [ ] Export : `exports/uml_classes.png`
- [ ] Texte : explication des classes principales et des choix (ex. pourquoi une classe LigneCommande)

### Étape 3 — Diagramme de séquence (après le diagramme de classes)
- [ ] Scénario : commande client, de la saisie jusqu'à la livraison
- [ ] Objets/acteurs : Client, Commercial, Système, Stock, Livraison, Livreur…
- [ ] Prévoir au moins un cas alternatif (`alt`) : stock insuffisant
- [ ] Export : `exports/uml_sequence_commande.png`
- [ ] Texte : description étape par étape

### Fin
- [ ] Corrections après la relecture de Benoit
- [ ] Sources et exports poussés sur GitHub
