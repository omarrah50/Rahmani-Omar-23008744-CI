# Rahmani-Omar-23008744-CI

\documentclass[11pt,a4paper]{article}

\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{lmodern}
\IfFileExists{french.ldf}{\usepackage[french]{babel}}{\usepackage[english]{babel}}
\usepackage[a4paper,margin=2cm,top=2.4cm,bottom=2.2cm]{geometry}
\usepackage[table]{xcolor}
\usepackage{amssymb}
\usepackage{tabularx}
\usepackage{booktabs}
\usepackage{enumitem}
\usepackage{fancyhdr}
\usepackage{lastpage}
\usepackage{needspace}
\newcolumntype{L}[1]{>{\bfseries\raggedright\arraybackslash}p{#1}}
\usepackage{tikz}
\usepackage[most]{tcolorbox}
\usepackage[colorlinks=true,urlcolor=blue!60!black,linkcolor=black]{hyperref}

\definecolor{navy}{HTML}{1F3864}
\definecolor{lightnavy}{HTML}{E8EDF6}

\setlength{\parindent}{0pt}
\setlength{\parskip}{4pt}
\renewcommand{\arraystretch}{1.25}

% ---------- En-tete et pied de page ----------
\pagestyle{fancy}
\fancyhf{}
\lhead{\small\textcolor{navy}{Questionnaire de fin de module}}
\rhead{\small\textcolor{navy}{Développement et déploiement d'applications intelligentes}}
\cfoot{\small Page \thepage\ sur \pageref{LastPage}}
\renewcommand{\headrulewidth}{0.4pt}

% ---------- Titres de section ----------
\newcommand{\partie}[2]{%
  \Needspace{9cm}
  \vspace{8pt}
  \begin{tcolorbox}[colback=navy,colframe=navy,coltext=white,arc=2pt,boxrule=0pt,
      left=6pt,right=6pt,top=3pt,bottom=3pt,before skip=6pt,after skip=6pt]
    \textbf{\large Partie #1 : #2}
  \end{tcolorbox}%
}

% ---------- Zone de reponse : titre, consigne, hauteur ----------
% \zone{Titre}{Consigne}{Hauteur}
\newcommand{\zone}[3]{%
  \begin{tcolorbox}[enhanced,colback=white,colframe=navy!70,boxrule=0.6pt,arc=2pt,
      title={\textbf{#1}\hfill{\footnotesize\itshape #2}},
      fonttitle=\small,coltitle=navy,colbacktitle=lightnavy,
      height=#3,valign=top,nobeforeafter,before skip=4pt,after skip=8pt]
  \end{tcolorbox}\par
}

% ---------- Champ sur une ligne ----------
\newcommand{\champ}[1]{\noindent\textbf{#1}\,\dotfill\par\vspace{2pt}}

% ---------- Cases a cocher ----------
\newcommand{\case}{$\square$\,}

\begin{document}

% =====================================================
%                    PAGE DE TITRE
% =====================================================
\begin{center}
  {\Large\bfseries\color{navy} Questionnaire Projet de fin de module}\\[4pt]
  
  {\normalsize Projet DS}
\end{center}

\vspace{2pt}


\partie{0}{Identification du projet}

\champ{Titre du projet: kjkjhkhkhkhk hklj}
\champ{Membre 1 (nom, prénom, Code Apogé)}
\champ{Membre 2 (nom, prénom, Code Apogé)}
\champ{Membre 3 (nom, prénom, Code Apogé)}

\champ{Encadrant: A. Larhlimi}
\champ{Date de remise: 30 mn}
\champ{Créneau de présentation (date et heure)}

\vspace{4pt}
\textbf{Domaine d'application} (cocher) :\quad
\case Vision par ordinateur \quad
\case Traitement du langage naturel \quad
\case Données tabulaires \quad
\case Séries temporelles \quad
\case Audio / parole \quad
\case IA générative / agents \quad
\case Autre : \dotfill

% =====================================================
\partie{1}{Cahier des charges}

\textit{Recopiez le cahier des charges tel que défini au début du projet. Indiquez ensuite les écarts éventuels.}

\zone{1.1 Cahier des charges (à recopier)}{objectifs, fonctionnalités attendues, contraintes, livrables}{9.5cm}

\zone{1.2 Écarts avec la version finale}{fonctionnalités ajoutées, modifiées ou abandonnées, et pourquoi}{4cm}

% =====================================================
\partie{2}{Problématique}

\zone{2.1 Problématique (à recopier)}{formulée sous forme de question}{4.2cm}

\zone{2.2 Justification et intérêt}{à qui s'adresse la solution ? quel problème concret résout-elle ?}{4.5cm}

% =====================================================
\partie{3}{Schéma synoptique}

\textit{Insérez le schéma synoptique global de votre solution (dessin à la main, image insérée ou figure \LaTeX/TikZ). Il doit faire apparaître le trajet de la donnée, de la source jusqu'à l'utilisateur final.}

\zone{3.1 Schéma synoptique}{blocs, flèches orientées et nom des technologies}{9.5cm}

\textbf{3.2 Contenu du schéma} (cocher ce qui est représenté) :\\
\case Source(s) de données \quad
\case Prétraitement / nettoyage \quad
\case Entraînement du modèle \quad
\case Évaluation \quad
\case Modèle déployé \quad
\case API / back-end \quad
\case Interface utilisateur \quad
\case Environnement de déploiement (conteneur, cloud, etc.)

\vspace{6pt}
\textbf{3.3 Légende des blocs}

\begin{tabularx}{\linewidth}{|>{\centering\arraybackslash}p{0.9cm}|X|X|X|}
\hline
\rowcolor{lightnavy}
\textbf{N°} & \textbf{Nom du bloc} & \textbf{Rôle} & \textbf{Technologie / outil} \\ \hline
1 & & & \\[6pt] \hline
2 & & & \\[6pt] \hline
3 & & & \\[6pt] \hline
4 & & & \\[6pt] \hline
5 & & & \\[6pt] \hline
6 & & & \\[6pt] \hline
\end{tabularx}

% =====================================================
\partie{4}{Description du jeu de données (dataset)}

\begin{tabularx}{\linewidth}{|L{5.2cm}|X|}
\hline
Nom du dataset & \\[8pt] \hline
Source (URL ou producteur) & \\[8pt] \hline
Licence et droits d'usage & \\[8pt] \hline
Type de données & \\[8pt] \hline
Nombre d'échantillons & \\[8pt] \hline
Nombre de variables (features) & \\[8pt] \hline
Variable cible et classes & \\[14pt] \hline
Répartition entraînement / validation / test & \\[8pt] \hline
Taille sur disque & \\[8pt] \hline
Données personnelles ou sensibles ? & \case Non \quad \case Oui, précisez : \\[8pt] \hline
\end{tabularx}

\vspace{6pt}
\zone{4.1 Description du contenu}{nature des données, période, unités, exemple d'un échantillon}{4cm}

\zone{4.2 Prétraitement appliqué}{nettoyage, valeurs manquantes, normalisation, augmentation, encodage}{4cm}

\zone{4.3 Qualité, biais et limites du dataset}{déséquilibre des classes, représentativité, erreurs d'étiquetage}{3.8cm}

% =====================================================
\partie{5}{Ce que réalise l'application}

\zone{5.1 Résumé de l'application}{8 à 10 lignes : entrée, traitement, sortie, utilisateur visé}{5.5cm}

\textbf{5.2 Fiche technique}

\begin{tabularx}{\linewidth}{|L{5.2cm}|X|}
\hline
Modèle(s) utilisé(s) & \\[8pt] \hline
Bibliothèques et frameworks & \\[8pt] \hline
Langage(s) de programmation & \\[8pt] \hline
Métrique(s) d'évaluation & \\[8pt] \hline
Résultats obtenus (valeurs chiffrées) & \\[14pt] \hline
Mode de déploiement & \\[8pt] \hline
Environnement requis (OS, RAM, GPU) & \\[8pt] \hline
\end{tabularx}

\vspace{6pt}
\zone{5.3 Fonctionnalités démontrables}{liste de ce qui sera montré pendant la présentation}{4cm}

% =====================================================
\partie{6}{Liens à remettre}

\textit{Chaque lien doit être complet (commençant par \texttt{https://}) et accessible sans connexion.}

\begin{tabularx}{\linewidth}{|L{4.4cm}|X|}
\hline
Lien du dépôt GitHub & \\[18pt] \hline
Branche ou tag à évaluer & \\[8pt] \hline
Lien Drive public des vidéos & \\[18pt] \hline
Lien Drive Démo de l'application & \\[18pt] \hline
\end{tabularx}

\vspace{6pt}
\textbf{Autres liens} (à reporter aussi dans le planning de présentation) :

\begin{tabularx}{\linewidth}{|L{4.4cm}|X|}
\hline
Lien Drive des exécutables & \\[12pt] \hline
Lien d'installation de l'application & \\[12pt] \hline
Lien du rapport & \\[12pt] \hline
Lien de la présentation & \\[12pt] \hline
\end{tabularx}

\vspace{6pt}
\textbf{Liste de vérification avant remise} :
\begin{itemize}[leftmargin=14pt,itemsep=1pt,topsep=2pt,label=$\square$]
  \item Tous les liens s'ouvrent en navigation privée, sans demande d'autorisation.
  \item Le dépôt GitHub contient un \texttt{README} avec les étapes d'installation et d'exécution.
  \item Le dépôt GitHub contient le code source, le fichier des dépendances et la description du dataset (ou le lien pour l'obtenir).
  \item Les vidéos sont lisibles, avec un son audible, et montrent l'application en fonctionnement.
  \item Le dossier de démonstration permet de lancer l'application sans modifier le code.
\end{itemize}

% =====================================================
\partie{7}{Bilan de l'expérience}

\textbf{7.1 Atteinte des objectifs}

\begin{tabularx}{\linewidth}{|X|c|c|c|}
\hline
\rowcolor{lightnavy}
\textbf{Objectif ou fonctionnalité du cahier des charges} & \textbf{Atteint} & \textbf{Partiel} & \textbf{Non atteint} \\ \hline
\rule{0pt}{1.6em} & $\square$ & $\square$ & $\square$ \\ \hline
\rule{0pt}{1.6em} & $\square$ & $\square$ & $\square$ \\ \hline
\rule{0pt}{1.6em} & $\square$ & $\square$ & $\square$ \\ \hline
\rule{0pt}{1.6em} & $\square$ & $\square$ & $\square$ \\ \hline
\rule{0pt}{1.6em} & $\square$ & $\square$ & $\square$ \\ \hline
\end{tabularx}

\vspace{8pt}
\textbf{7.2 Répartition du travail}

\begin{tabularx}{\linewidth}{|p{4.5cm}|X|c|}
\hline
\rowcolor{lightnavy}
\textbf{Membre} & \textbf{Tâches réalisées} & \textbf{Part (\%)} \\ \hline
\rule{0pt}{2.2em} & & \\ \hline
\rule{0pt}{2.2em} & & \\ \hline
\rule{0pt}{2.2em} & & \\ \hline
\rule{0pt}{2.2em} & & \\ \hline
\end{tabularx}

\vspace{8pt}
\zone{7.3 Difficultés rencontrées et solutions}{techniques, organisationnelles, données}{5cm}

\zone{7.4 Ce qui a bien fonctionné}{choix techniques, méthode de travail, outils}{3.5cm}

\zone{7.5 Compétences acquises}{techniques et transversales}{3.8cm}

\zone{7.6 Limites de la solution et pistes d'amélioration}{ce que vous feriez avec plus de temps}{4cm}

\zone{7.7 Ce que vous feriez différemment}{si vous recommenciez le projet}{3.5cm}

\Needspace{5cm}
\textbf{7.8 Auto-évaluation} (entourer ou cocher, de 1 = très faible à 5 = excellent) :

\begin{tabularx}{\linewidth}{|X|c|c|c|c|c|}
\hline
\rowcolor{lightnavy}
\textbf{Critère} & \textbf{1} & \textbf{2} & \textbf{3} & \textbf{4} & \textbf{5} \\ \hline
Qualité technique du projet & $\square$ & $\square$ & $\square$ & $\square$ & $\square$ \\ \hline
Qualité des données et de l'évaluation & $\square$ & $\square$ & $\square$ & $\square$ & $\square$ \\ \hline
Travail d'équipe & $\square$ & $\square$ & $\square$ & $\square$ & $\square$ \\ \hline
Respect des délais & $\square$ & $\square$ & $\square$ & $\square$ & $\square$ \\ \hline
Satisfaction globale & $\square$ & $\square$ & $\square$ & $\square$ & $\square$ \\ \hline
\end{tabularx}

\vspace{8pt}
\zone{7.9 Commentaires libres}{sur le module, le projet ou l'encadrement}{3cm}

% =====================================================
\partie{8}{Déclaration}

\textbf{Sources et outils d'IA générative utilisés} (le cas échéant, préciser pour quelles tâches) :

\zone{8.1 Déclaration d'usage}{outils, tâches concernées, vérification effectuée}{2.8cm}

\case Nous certifions que les informations de ce questionnaire sont exactes et que le travail présenté est celui de notre groupe.

\vspace{14pt}
\begin{tabularx}{\linewidth}{XXX}
\textbf{Date :} \dotfill & \textbf{Nom du représentant :} \dotfill & \textbf{Signature :} \dotfill \\
\end{tabularx}

\end{document}
