# Accidentalité routière en France : entrepôt de données et tableau de bord décisionnel

Projet tutoré (120 h) réalisé en binôme par **Samy** et **Mathis**.
Enseignante référente : **Nada MIMOUNI**.

## Contexte

L'Observatoire National Interministériel de la Sécurité Routière (ONISR) publie chaque année en Open Data la base BAAC (Bulletins d'Analyse des Accidents Corporels de la circulation). Ces données sont riches, mais diffusées en fichiers bruts répartis sur plusieurs tables par millésime. Elles doivent être structurées, nettoyées et croisées avant d'être exploitables.

## Problématique

> Comment concevoir un entrepôt de données décisionnel fiable et un tableau de bord interactif permettant d'analyser les facteurs aggravants, la répartition spatio-temporelle et l'évolution pluriannuelle des accidents corporels de la route en France ?

L'outil s'adresse à un décideur public ou à un analyste en sécurité routière, pour répondre à ces questions :

- Quelles périodes (mois, jours, tranches horaires) et conditions (luminosité, météo, type de voie) sont les plus accidentogènes ?
- Quelles catégories d'usagers et de véhicules sont les plus exposées aux accidents graves ou mortels ?
- Comment évoluent l'accidentalité et la gravité dans le temps et selon les territoires ?

## Sources de données

Les jeux de données officiels proviennent de [data.gouv.fr](https://www.data.gouv.fr).

**Base BAAC** (période envisagée : 2019-2024), quatre tables par année :

| Table | Contenu |
|---|---|
| `caract` | Identifiant de l'accident (`Num_Acc`), date, heure, luminosité, météo, département, commune, GPS |
| `lieux` | Catégorie de route, régime de circulation, profil en long, état de la surface, infrastructure |
| `vehicules` | Catégorie de véhicule, manœuvre, point de choc |
| `usagers` | Catégorie d'usager, gravité, sexe, année de naissance, équipement de sécurité |

**Référentiels complémentaires (INSEE / IGN)** : Code Officiel Géographique (COG) pour normaliser les codes communes et départements, et données de population pour les indicateurs par habitant.

## Architecture

```mermaid
flowchart LR
    A[CSV bruts BAAC + référentiels] --> B[Staging]
    B --> C[Data Warehouse<br>modèle en étoile]
    C --> D[Restitution BI]
```

### 1. Staging

Ingestion des CSV, contrôle de schéma, gestion des encodages, traitement des valeurs manquantes et dédoublonnage.

### 2. Data Warehouse (modèle en étoile)

**Table de faits `fact_accidents_usagers`**, au grain « usager impliqué dans un accident » :

- clés étrangères vers les dimensions ;
- mesures : `nb_usagers`, `nb_blesses_legers`, `nb_blesses_hospitalises`, `nb_tues` ;
- identifiant d'accident, pour le comptage distinct `nb_accidents`.

| Dimension | Attributs |
|---|---|
| `dim_temps` | Date, année, mois, trimestre, jour de la semaine, week-end, tranche horaire |
| `dim_lieu` | Département, région, commune, code INSEE, catégorie de route, météo, luminosité, GPS |
| `dim_vehicule` | Catégorie de véhicule, type d'obstacle, manœuvre principale |
| `dim_usager` | Rôle, gravité, tranche d'âge, sexe |

### 3. Restitution

Vues analytiques et tableau de bord multipages avec filtres croisés dynamiques.

## Stack technique envisagée

| Besoin | Outil | Alternatives |
|---|---|---|
| ETL et nettoyage | Python (Pandas), SQL | Talend, SSIS |
| Entrepôt de données | PostgreSQL | SQL Server, DuckDB |
| Visualisation | Power BI | Metabase, Superset |
| Versionnement | Git, GitHub | |

## Tableau de bord

1. **Vue d'ensemble nationale** : accidents corporels, usagers impliqués, blessés hospitalisés, tués, taux de gravité (tués et hospitalisés rapportés aux accidents), évolution annuelle.
2. **Analyse temporelle** : saisonnalité mensuelle, répartition par jour, carte thermique des plages horaires critiques (trajets domicile-travail et nuits de week-end).
3. **Analyse territoriale** : classement des départements en volume et pour 100 000 habitants, cartographie des zones accidentogènes, typologie des routes.
4. **Profils d'usagers et de véhicules** : vulnérabilité comparée (piétons, deux-roues motorisés, cyclistes, automobilistes) et répartition par âge.

## Livrables

- [ ] Code source documenté des pipelines ETL et scripts SQL (dépôt Git structuré)
- [ ] Base de données en étoile alimentée sur plusieurs millésimes
- [ ] Tableau de bord interactif et guide d'utilisation
- [ ] Rapport de projet : choix d'architecture, dictionnaire de données, règles de nettoyage, limites méthodologiques
