# Breast Cancer Diagnosis Prediction

> 🇫🇷 Une version française de ce README est disponible en bas de page.

---

## Context

This project uses the Wisconsin Breast Cancer dataset to build a binary classification model that predicts whether a tumour is **malignant (M)** or **benign (B)** based on cell nucleus measurements. It is inspired by a YouTube tutorial and served as a practical introduction to logistic regression and medical data preprocessing.

---

## Dataset

- **569 patients**, 33 columns
- Features: 30 numerical measurements of cell nuclei (radius, texture, perimeter, area, smoothness, compactness, concavity, symmetry, etc.)
- Target: `diagnosis` — M (Malignant) or B (Benign)
- One column with null values (`Unnamed: 32`) identified and removed

**Class distribution:**

| Class | Label |
|---|---|
| Benign (B) | 0 |
| Malignant (M) | 1 |

---

## Methodology

**1. Data exploration**
Used `df.info()` and `df.describe()` to understand data types and distributions. A heatmap of null values confirmed that only `Unnamed: 32` contained missing data.

**2. Preprocessing**
- Dropped `id` and `Unnamed: 32` (non-predictive columns)
- Encoded target variable: M → 1, B → 0
- Applied `StandardScaler` to normalize features

**3. Train/test split**
80/20 split with `random_state=42`.

**4. Modelling**
Trained a Logistic Regression classifier on the scaled training data.

---

## Results

| Metric | Score |
|---|---|
| Accuracy | 97.4% |
| Precision (Malignant) | 0.98 |
| Recall (Malignant) | 0.95 |
| F1-score (Malignant) | 0.96 |


---

## Tech stack

- Python
- pandas, seaborn
- scikit-learn (LogisticRegression, StandardScaler)

---
---

# Prédiction du Diagnostic de Cancer du Sein

## Contexte

Ce projet utilise le dataset Wisconsin Breast Cancer pour construire un modèle de classification binaire qui prédit si une tumeur est **maligne (M)** ou **bénigne (B)** à partir de mesures de noyaux cellulaires. Il est inspiré d'un tutoriel YouTube et a servi d'introduction pratique à la régression logistique et au prétraitement de données médicales.

---

## Données

- **569 patientes**, 33 colonnes
- Variables : 30 mesures numériques des noyaux cellulaires (rayon, texture, périmètre, aire, lissage, compacité, concavité, symétrie, etc.)
- Cible : `diagnosis` — M (Malignan) ou B (Bénigne)
- Une colonne contenant des valeurs nulles (`Unnamed: 32`) identifiée et supprimée

**Distribution des classes :**

| Classe | Label |
|---|---|
| Bénigne (B) | 0 |
| Maligne (M) | 1 |

---

## Méthodologie

**1. Exploration des données**
Utilisation de `df.info()` et `df.describe()` pour comprendre les types de données et les distributions. Une heatmap des valeurs nulles a confirmé que seule la colonne `Unnamed: 32` contenait des données manquantes.

**2. Prétraitement**
- Suppression de `id` et `Unnamed: 32` (colonnes non prédictives)
- Encodage de la variable cible : M → 1, B → 0
- Application d'un `StandardScaler` pour normaliser les variables

**3. Découpage train/test**
Split 80/20 avec `random_state=42`.

**4. Modélisation**
Entraînement d'un classificateur de régression logistique sur les données d'entraînement normalisées.

---

## Résultats

| Métrique | Score |
|---|---|
| Accuracy | 97,4% |
| Précision (Maligne) | 0,98 |
| Recall (Maligne) | 0,95 |
| F1-score (Maligne) | 0,96 |

---


## Stack technique

- Python
- pandas, seaborn
- scikit-learn (LogisticRegression, StandardScaler)
