FinanceCore Project
 ***  Contexte

Projet de base de données bancaire normalisée (3NF) avec analyse SQL sur données nettoyées.

*** Objectifs
Concevoir un modèle relationnel (Clients, Comptes, Transactions, Produits, Agences, Temps, Segments)
Créer les tables avec contraintes (PK, FK, CHECK)
Charger les données depuis CSV via Python
Exécuter des requêtes SQL analytiques
Créer des vues pour dashboard
  ***   Base de données
PostgreSQL : financecore_db
Tables principales :
segments
clients
comptes
agences
produits
temps
transactions
 ETL (Chargement des données)
Lecture CSV avec pandas
Séparation des données par entités
Insertion avec SQLAlchemy
Gestion des doublons (drop / upsert)
 *** Requêtes SQL
 *** Agrégations
total & moyenne des transactions par agence / mois / produit
*** Sous-requête
clients avec solde inférieur à la moyenne
  ***CASE WHEN
calcul du taux de défaut par segment
 JOIN multi-tables
analyse globale des transactions
 ** Vues SQL
v_transactions_clients
v_transactions_temps
v_bank_analysis
* Vérification
intégrité des clés étrangères
absence de données orphelines
 *** Tech

Python · SQLAlchemy · PostgreSQL · Pandas
