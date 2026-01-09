# 🏥 Prédiction du Diabète via Machine Learning

Ce projet est une initiation à la Data Science appliquée au domaine médical. L'objectif est de prédire si un patient est susceptible de développer du diabète en fonction de mesures diagnostiques (IMC, insuline, âge, etc.).

## 🎯 Objectif du Projet
Construire un modèle de Machine Learning capable de classifier les patients (Diabétique / Non-Diabétique) en utilisant un jeu de données médicales standard.

## 📊 Le Dataset
Les données proviennent du dataset public **Pima Indians Diabetes Database**.
Il contient plusieurs variables médicales prédictives (features) et une variable cible (outcome).

**Principales features utilisées :**
* **Glucose :** Concentration de glucose plasmatique.
* **BMI (IMC) :** Indice de Masse Corporelle.
* **Age :** Âge du patient.
* **Insulin :** Taux d'insuline sérique.
* **BloodPressure :** Pression artérielle diastolique.

## ⚙️ Méthodologie

### 1. Exploration et Nettoyage
* Importation des données avec **Pandas**.
* Analyse des corrélations (Matrice de corrélation) pour identifier les facteurs de risque les plus impactants.

### 2. Modélisation (Machine Learning)
* **Algorithme :** Régression Logistique (Logistic Regression) via la librairie **Scikit-Learn**.
* **Validation :** Séparation du jeu de données (Train/Test Split : 80%/20%) pour éviter le sur-apprentissage.

### 3. Itération et Amélioration
J'ai procédé par itération pour optimiser le modèle :
* **Version 1 :** Utilisation uniquement de l'Âge et de l'IMC.
    * *Précision :* ~64%
* **Version 2 (Finale) :** Ajout des variables Glucose, Pression Sanguine et Insuline.
    * *Précision :* **~74.6%**

## 🛠 Technologies Utilisées
* **Langage :** Python 3.x
* **Bibliothèques :**
    * `Pandas` (Manipulation de données)
    * `Scikit-learn` (Modélisation IA)
    * `Matplotlib / Seaborn` (Visualisation de données)

## 🚀 Comment exécuter ce projet
Le code est contenu dans un Jupyter Notebook.
1.  Cloner ce dépôt.
2.  Ouvrir le fichier `.ipynb` dans Jupyter Notebook ou Google Colab.
3.  S'assurer que le fichier `diabetes.csv` est dans le même répertoire.
4.  Exécuter toutes les cellules.

---
*Projet réalisé dans le cadre de mon apprentissage en Data Science Médicale.*