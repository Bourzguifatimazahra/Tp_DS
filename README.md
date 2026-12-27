<div align="center">

# 📊 TP : Visualisation des données — Attaques informatiques

<img src="https://cdn.simpleicons.org/python/3776AB" width="48" alt="Python" />
&nbsp;
<img src="https://cdn.simpleicons.org/jupyter/F37626" width="48" alt="Jupyter" />
&nbsp;
<img src="https://cdn.simpleicons.org/pandas/150458" width="48" alt="pandas" />
&nbsp;
<img src="https://cdn.simpleicons.org/numpy/013243" width="48" alt="NumPy" />
&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/seaborn/seaborn-original.svg" width="48" alt="seaborn" />
&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/matplotlib/matplotlib-original.svg" width="48" alt="Matplotlib" />

**Université Mohammed V de Rabat — ENSIAS**
Filière : Master Intelligence Artificielle (1re année)
Module : Data Science
Année universitaire : 2026/2027
Encadrants : Pr. M. LAZAAR et Mlle K. HASSINI

[![Python](https://img.shields.io/badge/Python-3.15-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![numpy](https://img.shields.io/badge/numpy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)](https://seaborn.pydata.org/)
[![matplotlib](https://img.shields.io/badge/matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)](https://matplotlib.org/)

</div>

---

## 📝 Description

Ce dépôt contient le travail pratique sur la visualisation d'un jeu de données
d'attaques informatiques (`security_attack_dataset.csv`).

Le jeu de données est **synthétique** : les adresses IP sont inventées et les
valeurs sont tirées au hasard. Il contient 500 attaques (une par ligne) et
5 colonnes :

| Colonne | Signification | Exemple |
|---|---|---|
| `Timestamp` | Date et heure (à l'heure près) de l'attaque | `2023-01-04 02:00:00` |
| `SourceIP` | Adresse IP d'où part l'attaque | `101.237.18.135` |
| `AttackType` | Type d'attaque (DDoS, Malware, Phishing, ...) | `DDoS` |
| `TargetIP` | Adresse IP visée | `56.151.20.145` |
| `AttackDurationHours` | Durée de l'attaque, en heures | `6.55` |

## 📁 Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `TP_Visualisation_Donnees.ipynb` | Notebook Jupyter avec le code, les figures et les commentaires |
| `security_attack_dataset.csv` | Jeu de données brut (500 lignes) |
| `tp_visualisation_ensias.pdf` | Énoncé du TP |
| `README.md` | Ce fichier |

## 🧰 Technologies utilisées

<div align="center">

| Technologie | Logo | Rôle dans le projet |
|---|---|---|
| **Python** | <img src="https://cdn.simpleicons.org/python/3776AB" width="40" alt="Python" /> | Langage de programmation |
| **Jupyter** | <img src="https://cdn.simpleicons.org/jupyter/F37626" width="40" alt="Jupyter" /> | Exécution du notebook |
| **pandas** | <img src="https://cdn.simpleicons.org/pandas/150458" width="40" alt="pandas" /> | Lecture et manipulation des données |
| **NumPy** | <img src="https://cdn.simpleicons.org/numpy/013243" width="40" alt="NumPy" /> | Calcul numérique |
| **seaborn** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/seaborn/seaborn-original.svg" width="40" alt="seaborn" /> | Graphiques statistiques |
| **Matplotlib** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/matplotlib/matplotlib-original.svg" width="40" alt="Matplotlib" /> | Affichage et personnalisation des figures |
| **Git / GitHub** | <img src="https://cdn.simpleicons.org/github/181717" width="40" alt="GitHub" /> | Versionnement et partage du code |

</div>

## ⚙️ Prérequis

- Python 3 (testé avec Python 3.15)
- Jupyter Notebook ou JupyterLab
- Bibliothèques Python : `pandas`, `numpy`, `seaborn`, `matplotlib`

Installation :

```bash
pip install pandas numpy seaborn matplotlib jupyter
```

## 🚀 Utilisation

1. Ouvrir le notebook :

   ```bash
   jupyter notebook TP_Visualisation_Donnees.ipynb
   ```

2. Exécuter les cellules dans l'ordre (`Run All` dans le menu).
   Le notebook lit le fichier `security_attack_dataset.csv` situé dans le même
   dossier. Les figures s'affichent directement dans le notebook.

## 📈 Déroulé du notebook

1. **Importer les bibliothèques** : `pandas`, `seaborn`, `matplotlib`, `numpy`.
2. **Charger les données** : lecture du CSV avec `parse_dates=["Timestamp"]` et
   affichage des 10 premières lignes.
3. **Forme, types et qualité** : dimensions `(500, 5)`, `df.info()`, recherche
   de valeurs manquantes et de doublons (aucun).
4. **Valeurs distinctes** : `df.nunique()` — `SourceIP` et `TargetIP` ont
   chacune 500 valeurs distinctes, `AttackType` en a 5.
5. **Période observée** : création des colonnes `Hour` et `Day`. Les données
   couvrent du 1er janvier 2023 00h00 au 5 janvier 2023 03h00.
6. **Nombre d'attaques par type** : diagramme en barres horizontales triées
   avec la valeur au bout de chaque barre.
7. **Attaques heure par heure** : nombre d'attaques pour chaque heure de la
   journée, puis moyenne par jour observé (les heures 0 à 3 sont observées
   5 jours, les autres 4 jours).
8. **Évolution dans le temps** : nombre d'attaques par heure et moyenne mobile
   sur 24 heures.
9. **Carte de chaleur** : tableau croisé jour × heure avec palette séquentielle.
   Les heures non observées du 5 janvier (à partir de 04h) sont notées `NaN`
   pour les distinguer des cases à zéro.
10. **Secteurs ou barres** : types d'attaques du 5 janvier 2023 en diagramme
    circulaire et en diagramme en barres.
11. **Adresses IP** : regroupement des adresses en quatre plages selon leur
    premier nombre (`0-63`, `64-127`, `128-191`, `192-255`), puis comparaison
    sources / cibles.
12. **Distribution des durées** : histogramme (12 classes) avec courbe de
    densité, moyenne et médiane.
13. **Durées selon le type** : boîtes à moustaches et violons côte à côte,
    puis règle de `1,5 × IQR` pour détecter les valeurs aberrantes.

## 🔎 Principaux résultats

- 500 attaques, 5 colonnes, aucune valeur manquante ni doublon.
- Tous les types sont proches en nombre : le Phishing est le plus fréquent
  (118 attaques, soit 23,6 %), le Brute Force le moins fréquent (85).
- Les attaques sont réparties sur toute la journée, sans séparation nette
  entre jour et nuit.
- Le 5 janvier 2023 est incomplet : seulement 12 attaques jusqu'à 03h00.
- La case la plus dense de la carte de chaleur est le 1er janvier à 18h
  (11 attaques).
- Durée des attaques : moyenne 11,87 h, médiane 11,47 h, minimum 0,54 h,
  maximum environ 24 h. Distribution presque symétrique.
- Aucune valeur aberrante de durée selon la règle de `1,5 × IQR`.

## 📦 Livrables demandés

- Un rapport PDF (`tp_visualisation_nom.pdf`) contenant, pour chaque question,
  la réponse, la figure demandée et sa phrase de conclusion.
- Le code source (notebook `.ipynb` ou script `.py`) qui produit toutes les
  figures et tous les chiffres du rapport.

## 📏 Règle du TP

Chaque figure doit avoir un titre, des axes nommés avec leur unité, et être
suivie d'une phrase de conclusion. Les barres partent de zéro. Une figure sans
commentaire n'est pas comptée comme une réponse.

---

<div align="center">

**ENSIAS — Master IA 1re année — Data Science 2026/2027**

</div>
