# Mini-projet SI — TechLogis

Projet d'Introduction aux Systèmes d'Information (EFREI, Dr. Fadel).
Groupe : **Benoit · Noam · Olivier · Mardin**

> **Dépôt Moodle : dimanche 24 janvier 2027 à minuit.**
> Notre objectif : avoir déposé le **dimanche 17 janvier**, pour garder une semaine de marge.

Les consignes complètes sont dans [`00_commun/consignes_projet.pdf`](00_commun/consignes_projet.pdf). Lisez-les au moins une fois en entier.

---

## Le projet en bref

TechLogis est une entreprise fictive de logistique (60 employés, 12 000 articles, 15 véhicules, 15 M€ de CA). Elle gère tout avec Excel, du papier et le téléphone, et ça marche mal. On doit :

1. analyser son système d'information ;
2. le modéliser en UML et en MERISE ;
3. analyser son chiffre d'affaires ;
4. résoudre le problème des salles de réunion réservées en double ;
5. comparer les ERP et faire des manipulations dans Odoo.

**Livrable final : un seul rapport PDF**, soigné et coloré (couleurs préférées du prof : jaune, pistache, bleu ciel).

---

## Qui fait quoi

| Qui | Parties des consignes | Dossier(s) |
|---|---|---|
| **Olivier** | Partie 1 (Analyse du SI) + Partie 4 (Chiffre d'affaires) + Introduction du rapport | [`01_analyse_SI/`](01_analyse_SI/) · [`04_chiffre_affaires/`](04_chiffre_affaires/) |
| **Benoit** | Partie 2 (UML : cas d'utilisation, classes, séquence) | [`02_UML/`](02_UML/) |
| **Mardin** | Partie 3 (MERISE : MCD, MLD, MOT) + Partie 5 (Gestion des salles) | [`03_MERISE/`](03_MERISE/) · [`05_gestion_salles/`](05_gestion_salles/) |
| **Noam** | Partie 6 (ERP + Odoo) + modèle Word, page de garde et assemblage du rapport final | [`06_ERP_Odoo/`](06_ERP_Odoo/) · [`rapport/`](rapport/) |
| **Tout le monde** | Référentiel commun, relecture croisée, conclusion, section « Répartition du travail » | [`00_commun/`](00_commun/) |

Chaque dossier contient un `README.md` avec **la checklist détaillée des tâches**. Cochez les cases (`- [x]`) au fur et à mesure : ça permet à tout le monde de voir où on en est.

**Quand toutes les cases de tous les README sont cochées, le projet est fini.**

---

## Ordre des tâches et dépendances

Certaines tâches bloquent les autres. Respectez cet ordre :

```mermaid
flowchart LR
    R["Étape 0 — TOUS<br/>Référentiel commun<br/>(acteurs, entités)"]
    T["Noam<br/>Modèle Word + charte"]
    O["Noam<br/>Odoo installé"]

    R --> P1["Olivier<br/>Partie 1"]
    R --> UC["Benoit<br/>Use case"]
    R --> CL["Benoit<br/>Classes"]
    R --> MCD["Mardin<br/>MCD"]
    CL <-.mêmes entités.-> MCD
    CL --> SEQ["Benoit<br/>Séquence"]
    MCD --> MLD["Mardin<br/>MLD + MOT"]
    MLD --> P5["Mardin<br/>Partie 5 (tables salles)"]
    P1 --> P4["Olivier<br/>Partie 4"]
    O --> P6["Noam<br/>Manips Odoo"]
    P6 -.capture du CA.-> P4

    P4 --> REL["Relecture croisée"]
    SEQ --> REL
    P5 --> REL
    P6 --> REL
    T --> ASM
    REL --> ASM["Noam<br/>Assemblage final"]
    ASM --> DEP["Dépôt Moodle"]
```

En clair :

- **Personne ne commence ses diagrammes avant que le référentiel commun soit validé** ([`00_commun/referentiel.md`](00_commun/referentiel.md)). Sinon on se retrouve avec « Commande » dans l'UML et « BonDeCommande » dans le MCD.
- **Benoit et Mardin** doivent garder le diagramme de classes et le MCD cohérents : mêmes entités, mêmes noms, mêmes liens. Parlez-vous !
- **Mardin** fait le MCD/MLD **avant** les tables de la Partie 5 : ce sont les mêmes tables.
- **Olivier** peut reprendre la capture du rapport de CA d'Odoo (Noam) dans la Partie 4, question 4.
- **Noam** fournit le modèle Word **dès la semaine 1**, pour que tout le monde écrive directement avec la bonne mise en page.

---

## Planning

| Jalon | Date | Ce qui doit être fait |
|---|---|---|
| **J0 — Lancement** | dim. 6 déc. | Tout le monde a lu les consignes. Référentiel commun rempli et validé. Modèle Word prêt (Noam). Odoo installé (Noam). |
| **J1 — Brouillons** | dim. 13 déc. | Chaque partie existe en brouillon : premiers diagrammes, premières réponses rédigées. |
| **J2 — Parties terminées** | dim. 20 déc. | Toutes les parties sont finies (avant les vacances). |
| **J3 — Relecture croisée** | dim. 3 janv. | Chacun a relu la partie d'un autre et corrigé la sienne. |
| **J4 — Rapport assemblé** | dim. 10 janv. | Noam a assemblé le rapport complet. Tout le monde le relit en entier. |
| **Dépôt** | **dim. 17 janv.** | PDF final déposé sur Moodle (deadline réelle : 24 janv.). |

**Relecture croisée :** Olivier ↔ Benoit, Mardin ↔ Noam.

---

## Organisation du dépôt

```
00_commun/            Consignes, référentiel commun, hypothèses, charte graphique
01_analyse_SI/        Partie 1 — Olivier
02_UML/               Partie 2 — Benoit
   sources/             fichiers éditables (.drawio, .mdj…)
   exports/             images PNG à insérer dans le rapport
03_MERISE/            Partie 3 — Mardin
   sources/  exports/
04_chiffre_affaires/  Partie 4 — Olivier
05_gestion_salles/    Partie 5 — Mardin
   schemas/             organigramme + schéma des tables
06_ERP_Odoo/          Partie 6 — Noam
   captures/            captures d'écran Odoo
rapport/              Modèle Word, rapport final assemblé — Noam
   export_pdf/          PDF final à déposer
```

**Règle d'or : chacun ne modifie que les fichiers de ses dossiers.** Pour [`00_commun/`](00_commun/) et le rapport final, on prévient le groupe avant de toucher.

### Conventions de nommage

- Texte de chaque partie : `partieX_nom.docx`, rédigé avec le modèle Word (`rapport/modele_TechLogis.dotx`).
- Images : `exports/` ou `captures/`, en PNG, avec un nom clair : `uml_classes.png`, `odoo_03_stock_reserve.png`…
- Toujours garder **la source éditable** du schéma (`.drawio`, `.mdj`, `.loo`…) à côté de l'export PNG.

---

## Git : le minimum à savoir

Avant de travailler, récupérez le travail des autres :

```bash
git pull
```

Après avoir travaillé, envoyez vos fichiers :

```bash
git add .
git commit -m "Partie 2 : diagramme de classes v1"
git push
```

- Faites des commits **petits et souvent**, avec un message qui dit ce que vous avez fait.
- Si `git push` est refusé : faites `git pull`, puis recommencez le `push`.
- Les fichiers Word ne se fusionnent pas : **deux personnes ne modifient jamais le même .docx en même temps.** C'est pour ça que chaque partie a son propre fichier.
- Si vous ne voulez pas taper de commandes, utilisez **GitHub Desktop** (gratuit, avec boutons Pull / Commit / Push).

---

## Outils conseillés

| Besoin | Outil |
|---|---|
| Diagrammes UML | [draw.io / diagrams.net](https://app.diagrams.net) (gratuit, fichiers `.drawio`) ou StarUML |
| MCD / MLD | Looping (gratuit, très utilisé en France) ou draw.io |
| Organigramme / logigramme | draw.io |
| Calculs | Excel |
| ERP | Odoo Community (installé sur le PC de Noam) |
| Rédaction | Word, avec le modèle du groupe |

---

## Pour que le rapport fasse « vrai travail de groupe »

- Utilisez les **noms exacts** du référentiel commun partout.
- Écrivez avec **vos mots**, des phrases simples, le vocabulaire du cours.
- **Justifiez vos choix** (« on a choisi X plutôt que Y parce que… »). Notez aussi les difficultés rencontrées : elles servent pour la section « Répartition du travail ».
- Vos **hypothèses chiffrées** vont dans [`00_commun/hypotheses.md`](00_commun/hypotheses.md), pour que tout le monde utilise les mêmes chiffres.
- Les schémas sont faits par vous dans de vrais outils, et les captures Odoo sont de vraies captures.
