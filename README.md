# Projet 4 — Classifiez automatiquement des informations

Projet n°4 du parcours AI Engineer d'Openclassrooms consacré à l'anticipation du départ des employés à partir de données fournies par l'entreprise.

## Objectif

Identifier les facteurs clés associés au départ des collaborateurs et construire un modèle de classification capable d'estimer le risque de départ à partir d'indicateurs RH (ancienneté, rémunération, satisfaction, etc.).

## Stack technique principale
    - Python
    - Sickit-learn
    - Pandas
    - SHAP


## Contenu du projet

Le projet s'articule autour de deux notebooks principaux :

1. **Analyse exploratoire** 
    - Jointures entre les différents fichiers de données fournis
    - Analyse univarié et bivarié à travers différents graphique
    - Feature Engineering
    - Encodage des données pour les préparer à la modélisation

2. **Modélisation**
    - Tests de 3 modèles différents (Dummy, Regression logistique et Random Forest Classifier)
    - Optimisation du Random Forest Classifier
    - Choix d'un nouveau seuil
    - Interprétation du modèle avec le package SHAP
