# Référentiel commun TechLogis

> **Ce fichier fait foi.** L'UML (Olivier), le MERISE (Mardin), l'analyse (Benoit) et la partie salles utilisent **exactement** ces noms.
> Une modification ? On prévient le groupe d'abord.

Statut : ⬜ en cours de rédaction / ✅ validé par les 4 (remplacer quand c'est validé)

---

## 1. Acteurs (proposés par Benoit)

### Internes
| Acteur | Effectif | Rôle dans le SI |
|---|---|---|
| Commercial | 10 | … |
| Magasinier | 20 | … |
| Livreur | 15 | … |
| Employé administratif | 15 | … |
| Direction | ? | … |
| … | | |

### Externes
| Acteur | Rôle dans le SI |
|---|---|
| Client | … |
| Fournisseur | … |
| … | |

---

## 2. Entités / classes (proposées par Olivier + Mardin)

Pour chaque entité : nom au singulier avec une majuscule, identifiant, principaux attributs.

| Entité | Identifiant | Attributs principaux | Remarques |
|---|---|---|---|
| Client | idClient | … | |
| Commande | idCommande | … | |
| LigneCommande | … | … | entre Commande et Produit ? à décider |
| Produit | idProduit | … | |
| Stock | … | … | entité à part ou attribut de Produit ? à décider |
| Livraison | idLivraison | … | |
| Vehicule | idVehicule | … | |
| Employe | idEmploye | … | |
| Salle | idSalle | … | |
| Reservation | idReservation | … | |
| … | | | |

---

## 3. Relations principales

| Relation | Entités | Cardinalités | Remarques |
|---|---|---|---|
| passe | Client — Commande | 1,n / 1,1 | exemple, à vérifier |
| … | | | |

---

## 4. Décisions prises

Notez ici chaque choix du groupe avec la raison. C'est utile pour justifier les choix dans le rapport.

- _ex. : « On sépare Stock de Produit parce que… » (date, qui)_
