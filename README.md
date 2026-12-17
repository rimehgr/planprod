# PlanProd : planification de production de bout en bout

Application web qui enchaîne les 5 étapes de la planification d'un atelier de fabrication, de la prévision de la demande jusqu'au diagramme de Gantt. Chaque paramètre modifié (stocks, tailles de lot, machines, équipes) recalcule toute la chaîne.

**Démo en ligne :** _ajoutez ici le lien GitHub Pages_

![Capture de l'application](capture.png)

## Le cas étudié

Un atelier fictif de pièces automobiles fabrique 3 références (support moteur, bride, carter) sur 5 postes (découpe laser, pliage, usinage CNC, assemblage, contrôle qualité), à partir de 6 composants achetés. Les données de demande sont simulées : 24 mois d'historique, avec tendance, saisonnalité et bruit.

## Les 5 étapes

| Étape | Méthode | Résultat |
|---|---|---|
| 1. Prévision de la demande | Moyenne mobile, lissage exponentiel, Holt, Holt-Winters ; coefficients optimisés par recherche en grille sur le MAPE | Prévision à 6 mois, avec la méthode la plus précise par produit |
| 2. Plan directeur (PDP) | Demande = max(prévision, commandes fermes) ; lancement par lots entiers avec stock de sécurité | Lancements et stock projeté par mois |
| 3. Calcul des besoins (MRP) | Explosion des nomenclatures, calcul des besoins nets, lot fournisseur, décalage du délai | Ordres d'achat et alertes de commandes en retard |
| 4. Charge / capacité | Charge = Σ quantités × temps de gamme ; capacité = machines × équipes × 7,5 h × 21 j × 85 % ; lissage par anticipation des lots | Carte de charge par poste et suggestions (équipes, lissage) |
| 5. Ordonnancement | Job-shop, algorithme de Giffler-Thompson ; règles FIFO, SPT, EDD et recherche exhaustive des 720 ordres de priorité | Diagramme de Gantt, makespan, retard total, taux d'utilisation |

## Utiliser vos données

Dans la section « Méthode », collez 24 mois de demande (3 colonnes) : toute la chaîne se recalcule avec vos chiffres.

## Technique

- Un seul fichier `index.html`, en HTML, CSS et JavaScript, sans bibliothèque ni serveur.
- Tous les calculs tournent dans le navigateur.
- Pour le publier : mettez `index.html` dans un dépôt GitHub, puis activez GitHub Pages (Settings → Pages → branche `main`).

## Limites et suites possibles

- Les postes à plusieurs machines sont modélisés comme une seule ressource plus rapide.
- Le temps est découpé en mois (PDP, MRP) et en heures (ordonnancement) ; il n'y a pas de calendrier réel.
- Suites possibles : prévision par machine learning, temps de réglage (SMED), version Python avec une base de données.

---

**English summary.** PlanProd is a single-file web app covering the full production planning chain for a fictional automotive parts workshop: demand forecasting (moving average, exponential smoothing, Holt, Holt-Winters), master production schedule, MRP, capacity requirements planning with load levelling, and job-shop scheduling (Giffler-Thompson with FIFO/SPT/EDD and exhaustive priority search), shown on a Gantt chart.

Auteure : Rimeh Grissiaa, ingénieure en génie industriel.
