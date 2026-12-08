# Pals Analysis · analyse des données de Palworld

🇫🇷 [Français](#français) · 🇬🇧 [English](#english)

## Français

Projet d'école réalisé en équipe à La Plateforme_ (Marseille) : nettoyer et analyser les données du jeu vidéo Palworld pour répondre à des questions concrètes de joueur.

### Démarche (`notebook.ipynb`)

1. **Compréhension des données** : 6 tables (attributs de combat, zones d'apparition, compétences de travail, boss de tour, boss ordinaires, attributs cachés).
2. **Nettoyage de chaque table** : valeurs manquantes, noms de colonnes normalisés, doublons supprimés, tables mal orientées remises dans le bon sens. Les tables propres sont sauvegardées.
3. **18 questions d'analyse** : distributions (taille, catégorie, points de vie, rareté, consommation de nourriture), les 10 Pals les plus puissants, corrélations entre attributs de combat, effet de la rareté, lien entre taille, vitesse et efficacité au combat, équipe équilibrée de 5 Pals, compétences de travail les plus et les moins répandues, Pals adaptés au travail de nuit.
4. **Base de données** : schéma SQL des tables pour MySQL (`data/palworld_database.sql`).

### Stack

Python, Pandas, Matplotlib, Seaborn, Jupyter, SQL (MySQL).

## English

School team project at La Plateforme_ (Marseille): clean and analyse data from the video game Palworld to answer concrete player questions.

### Approach (`notebook.ipynb`)

1. **Understanding the data**: 6 tables (combat attributes, spawn areas, work skills, tower bosses, regular bosses, hidden attributes).
2. **Cleaning each table**: missing values, normalised column names, duplicates removed, transposed tables put back in shape. Clean tables are saved.
3. **18 analysis questions**: distributions (size, category, hit points, rarity, food consumption), the 10 strongest Pals, correlations between combat attributes, effect of rarity, links between size, speed and combat efficiency, a balanced team of 5 Pals, most and least common work skills, Pals suited to night work.
4. **Database**: SQL schema of the tables for MySQL (`data/palworld_database.sql`).

### Stack

Python, Pandas, Matplotlib, Seaborn, Jupyter, SQL (MySQL).
