 F3 — Prévision de l’inflation américaine à 12 mois

**Auteur :** Toure Adja Myriam  et Edjang Alene Maria Princesa
**Code Apogée :** 20227276 _23009441 
**Groupe :** G3-Fin3 — S7 FIN  
**Établissement :** ENCG Settat  
**Module :** BD & DS — Science des données appliquée à la finance

## 1. Présentation et objectif

Ce projet étudie la capacité du taux de chômage et du taux effectif des fonds fédéraux à améliorer la prévision de l’inflation américaine en glissement annuel à un horizon de 12 mois. Il repose sur une régression Ridge, comparée à une méthode naïve et à une régression Ridge utilisant uniquement l’inflation passée. L’objectif initial est de réduire la RMSE du modèle complet d’au moins 10 % par rapport à la référence naïve.

## 2. Données

Les données mensuelles proviennent de FRED (Federal Reserve Bank of St. Louis).

| Série | Description | Producteur |
| --- | --- | --- |
| [CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL) | Indice des prix à la consommation | U.S. Bureau of Labor Statistics |
| [UNRATE](https://fred.stlouisfed.org/series/UNRATE) | Taux de chômage | U.S. Bureau of Labor Statistics |
| [FEDFUNDS](https://fred.stlouisfed.org/series/FEDFUNDS) | Taux effectif des fonds fédéraux | Board of Governors of the Federal Reserve System |

Après fusion, le jeu de données contient 868 observations mensuelles (juillet 1954 à octobre 2026), dont 851 exploitables après préparation. Les fichiers attendus par le notebook sont `CPIAUCSL.csv`, `UNRATE.csv` et `FEDFUNDS.csv` dans `data/raw/`.

Dates d’extraction : consulter `docs/references.md`. Les séries sont publiques et doivent être attribuées à leurs producteurs et à FRED ; consulter les [conditions d’utilisation de FRED](https://fred.stlouisfed.org/legal/).

## 3. Installation

### Prérequis

- Python 3.10 ou supérieur (environnement enregistré dans le notebook : Python 3.13.18).
- Git et Jupyter Notebook, ou un compte Google Colab.
- Bibliothèques : NumPy, pandas, Matplotlib et scikit-learn. Les versions utilisées sont consignées dans le notebook et le fichier de dépendances du dépôt.

### Installation locale

Cloner le dépôt puis se placer à sa racine :

```bash
git clone https://github.com/Myr732/20227276-ToureAdjaMyriam-G3-Fin3.git
cd 20227276-ToureAdjaMyriam-G3-Fin3
```

Créer un environnement virtuel (recommandé) :

```bash
python -m venv .venv
```

Sous Windows (PowerShell) :

```powershell
.\.venv\Scripts\Activate.ps1
```

Sous macOS/Linux :

```bash
source .venv/bin/activate
```

Installer les dépendances et Jupyter :

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
```

## 4. Exécution du projet

### Avec Jupyter Notebook

Depuis la racine du dépôt :

```bash
jupyter notebook
```

Ouvrir `notebooks/projet_F3.ipynb`, redémarrer le noyau et exécuter toutes les cellules dans l’ordre (Restart Kernel and Run All Cells). Le notebook charge les fichiers CSV du dépôt, prépare les données, entraîne les modèles, calcule les métriques et enregistre les graphiques dans `figures/`.

### Avec Google Colab

1. Ouvrir [Google Colab](https://colab.research.google.com/).
2. Choisir **Fichier > Ouvrir un notebook > GitHub** et saisir `Myr732/20227276-ToureAdjaMyriam-G3-Fin3`.
3. Sélectionner `notebooks/projet_F3.ipynb`.
4. Exécuter les cellules dans l’ordre, via **Exécution > Tout exécuter**. La cellule de configuration du notebook clone le dépôt si les données ne sont pas déjà disponibles.
5. Vérifier les tableaux de résultats et les graphiques générés.

La graine aléatoire est fixée à 42. Les chemins sont relatifs au projet. La durée d’exécution dépend de l’environnement ; elle est de l’ordre de quelques minutes pour ce volume de données (estimation, non chronométrée).

## 5. Méthodologie

- Fusion des trois séries par mois, contrôle de qualité et calcul de l’inflation annuelle.
- Création des retards d’inflation à 1 et 3 mois, ainsi que des retards du chômage et du taux à 1 mois.
- Construction de la cible : inflation annuelle à la date t + 12.
- Découpage chronologique : 667 observations d’apprentissage, 13 observations d’écart de sécurité et 171 observations de test.
- Standardisation dans un pipeline, validation croisée temporelle à 5 plis (`TimeSeriesSplit`, `gap=13`) et recherche d’alpha par `GridSearchCV`.
- Comparaison d’une référence naïve, d’un Ridge réduit et d’un Ridge complet. Alpha retenu pour le Ridge complet : 10.

## 6. Résultats

| Modèle | RMSE validation | RMSE test | MAE test | R² test |
| --- | ---: | ---: | ---: | ---: |
| Méthode naïve | 2,0328 | 2,1777 | 1,5336 | -0,2060 |
| Ridge réduit | 2,2740 | **1,9556** | **1,4431** | **0,0275** |
| Ridge complet | 2,4711 | 2,1182 | 1,4892 | -0,1410 |

La RMSE et la MAE sont exprimées en points de pourcentage. Le modèle Ridge complet réduit la RMSE de test de 2,73 % par rapport à la référence naïve, sans atteindre l’objectif de 10 %. Le Ridge réduit obtient une réduction de 10,20 % sur le test. La méthode naïve reste meilleure en validation.

**Conclusion :** dans le cadre du protocole retenu, l’ajout du chômage et du taux effectif des fonds fédéraux n’améliore pas les prévisions par rapport au Ridge réduit. L’inflation passée domine les coefficients standardisés du modèle complet.

Les principales limites sont les révisions historiques des séries, les changements de régime économique, le nombre restreint de variables et le caractère linéaire du modèle.

## 7. Organisation du dépôt

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── DECLARATION_IA.md
├── data/
│   ├── raw/              # Séries FRED au format CSV
│   └── processed/        # Données préparées, si enregistrées
├── docs/
│   ├── fiche_sujet_F3.md
│   └── references.md
├── notebooks/
│   └── projet_F3.ipynb
├── figures/              # Graphiques du projet
├── rapport/              # Compte rendu
└── presentation/         # Diapositives
```

## 8. Références et transparence

- [FRED](https://fred.stlouisfed.org/) — données économiques.
- [ALFRED](https://alfred.stlouisfed.org/) — versions historiques des séries.
- [Documentation pandas](https://pandas.pydata.org/docs/).
- [Documentation scikit-learn](https://scikit-learn.org/stable/).
- [Documentation Matplotlib](https://matplotlib.org/stable/).
- Support de cours `Tp_ML.ipynb` et fiche F3.
- [Déclaration d’utilisation de l’IA](DECLARATION_IA.md).

Ce projet est réalisé à des fins pédagogiques.
