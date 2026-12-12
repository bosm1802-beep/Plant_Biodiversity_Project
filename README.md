# Plant_Biodiversity_Project

TP1 – Recherche reproductible avec Git, GitHub et Jupyter.

## Description
Analyse de 240 mesures de 5 espèces végétales (Olea europaea, Quercus ilex, Cedrus atlantica, Juniperus oxycedrus, Pinus halepensis) sur 4 sites (A à D).

Variables : Species, Site, Temperature, Rainfall, Height, Leaf_area, Biomass.

## Structure
- data : données brutes et nettoyées (CSV)
- notebooks : analyse.ipynb
- results : tableaux de résultats (CSV)
- figures : graphiques (PNG)

## Principaux résultats
- Nettoyage : 240 lignes puis 237 (3 biomasses manquantes), aucun doublon ni valeur aberrante.
- La biomasse est très liée à la hauteur (r = 0,91) et à la surface foliaire (r = 0,86).
- La biomasse diffère selon l'espèce et selon le site (ANOVA, p < 0,001).
- L'effet du climat dépend de l'espèce : Cedrus et Juniperus préfèrent le frais et humide ; Olea et Pinus le chaud et sec ; Quercus ilex a une réponse en cloche (optimum vers 14–16 °C).