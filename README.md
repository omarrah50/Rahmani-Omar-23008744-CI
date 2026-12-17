# CI02 — Prévision des importations de fruits du Maroc (FAOSTAT, 2014–2024)

**ENCG Settat · S7 Commerce international · Module BD & DS · Enseignant : A. Larhlimi · 2026–2027**
Étudiant : QABLI Ismail · Code Apogée : [À COMPLÉTER] · Groupe : [À COMPLÉTER]

> **Adaptation du sujet :** le sujet CI02 de l'enseignant porte sur les céréales et le sucre. Ce projet applique la même démarche aux **fruits importés par le Maroc**.

## Problématique
« Dans quelle mesure les données historiques et l'évolution des indices de valeur et de valeur unitaire permettent-elles de prévoir l'évolution de l'indice des quantités de fruits importées par le Maroc entre 2014 et 2024 ? »

## Résultat en bref
| Méthode | MAE log — validation 2021–22 | MAE log — test 2023–24 |
|---|---:|---:|
| Référence naïve (persistance) | 0,630 | 0,716 |
| Régression Ridge (p = 1, λ = 0,01) | 0,515 | 0,722 |

Le gain obtenu en validation ne se confirme pas sur le test : l'objectif (≥ 10 % de gain sur les deux périodes) n'est **pas atteint**. Les indices de valeur et de valeur unitaire de la même année ne sont pas utilisés : ils reconstituent la quantité (V ≈ Q × UV / 100), ce qui serait une fuite d'information.

## Arborescence
```
CodeApogee-Nom-Groupe/
├── README.md
├── requirements.txt
├── .gitignore
├── DECLARATION_IA.md
├── data/raw/            # extraction FAOSTAT + procédure de téléchargement
├── docs/                # fiche du sujet et références
├── notebooks/projet_CI02.ipynb
├── figures/             # figures PNG + SVG produites par le notebook
├── rapport/rapport.pdf  # export PDF du notebook (+ compte_rendu_CI02.md)
└── presentation/        # presentation.pptx (6 diapositives) + presentation.pdf
```

## Reproduire
```bash
pip install -r requirements.txt
jupyter notebook notebooks/projet_CI02.ipynb   # puis « Exécuter tout »
```
Dans **Google Colab** : ouvrir le notebook et tout exécuter. Si le CSV n'est pas trouvé, une fenêtre de téléversement s'ouvre ; choisir `data/raw/FAOSTAT_data_en_11-19-2026.csv`.

## Données
FAO — FAOSTAT, *Trade Indices* (TI), Maroc, importations, extraction du 19/11/2026 — https://www.fao.org/faostat/en/#data/TI — licence CC BY 4.0 (FAO). Voir `data/raw/README.md`.

## Usage de l'IA
Voir `DECLARATION_IA.md`.
