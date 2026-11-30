# Partie 6 — Les ERP et Odoo

**Responsable : Noam**
**Dépend de :** rien, peut commencer tout de suite
**Alimente :** Partie 4 (capture du rapport de CA)

Livrables :
- `partie6_ERP_Odoo.docx`
- `captures/` : captures d'écran Odoo numérotées dans l'ordre (`odoo_01_…png`, `odoo_02_…png`…)

## Tâches

### Avant J0 (dim. 6 déc.)
- [ ] Installer **Odoo Community** en local (l'essai en ligne sur odoo.com est la version Enterprise ; si on l'utilise, le préciser dans le rapport)
- [ ] Installer les applications : Contacts, Ventes, Inventaire, Facturation

### Partie théorique
- [ ] Qu'est-ce qu'un ERP, et ses modules (avec nos mots, appliqué à TechLogis)
- [ ] Tableau comparatif des ERP propriétaires (SAP, Oracle NetSuite, Microsoft Dynamics 365) et open source (Odoo Community, ERPNext, Dolibarr, Tryton) : coût, cible, modules, facilité, personnalisation, hébergement
- [ ] Recommandation argumentée : quel ERP pour TechLogis (60 employés, 15 M€ de CA) et pourquoi
- [ ] Correspondance acteurs TechLogis ↔ modules Odoo (commerciaux → Ventes, magasiniers → Inventaire…)

### Manipulations Odoo (une capture à chaque étape)
- [ ] `odoo_01` : vue d'ensemble des applications installées
- [ ] `odoo_02` : création d'un nouveau client dans Contacts
- [ ] Préparer le produit « Ordinateur portable » à 800 €, **suivi en stock** (produit stockable), avec une quantité en stock > 0. Sinon rien ne sera réservé.
- [ ] `odoo_03` : devis puis commande client de 5 ordinateurs portables à 800 € (confirmée)
- [ ] `odoo_04` : dans Inventaire, le bon de livraison montre les articles **réservés**
- [ ] `odoo_05` : facture générée depuis la commande (si la politique de facturation est « quantités livrées », valider la livraison avant)
- [ ] `odoo_06` : facture enregistrée comme **payée**
- [ ] `odoo_07` : rapport du chiffre d'affaires du mois (Ventes → Rapports, ou Facturation → Analyse)
- [ ] Envoyer `odoo_07` à Olivier pour la Partie 4
- [ ] Texte : décrire chaque étape et expliquer **comment Odoo relie les modules** (une seule commande → stock réservé → facture → CA, sans ressaisie)

### Fin
- [ ] Corrections après la relecture de Mardin
- [ ] Fichiers poussés sur GitHub
